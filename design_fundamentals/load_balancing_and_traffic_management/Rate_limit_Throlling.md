# Rate Limiting and Throttling

---

## 1. Core Concepts & Definitions

In distributed systems, controlling the flow of traffic is essential to ensure availability, prevent cascading failures, mitigate Distributed Denial of Service (DDoS) attacks, and enforce business tiers (e.g., Free vs. Enterprise plans).

### Rate Limiting vs. Throttling vs. Load Shedding

| Mechanism | Primary Objective | Behavior When Limit Exceeded | Typical HTTP Status / Action |
| :--- | :--- | :--- | :--- |
| **Rate Limiting** | Enforce strict usage quotas per client/tenant over a time window. | **Rejects** excess requests immediately. | `429 Too Many Requests` + `Retry-After` header. |
| **Throttling** | Smooth out traffic bursts and protect downstream resource utilization. | **Delays/Queues** requests or degrades quality of service (QoS) before rejecting. | Intentional latency injection, queuing, or `429` / `503`. |
| **Load Shedding** | Protect overall system health based on server-side metrics (CPU, memory, queue depth). | **Drops** low-priority traffic globally regardless of client quota. | `503 Service Unavailable` |

### Standard HTTP Response Headers (IETF Draft / Industry Standard)
When building an API rate limiter, returning clear metadata prevents aggressive client retry storms:
* `HTTP/1.1 429 Too Many Requests`
* `X-RateLimit-Limit`: Maximum requests allowed in the current window (e.g., `1000`).
* `X-RateLimit-Remaining`: Number of requests left in the current window (e.g., `0`).
* `X-RateLimit-Reset`: UTC epoch timestamp when the window resets (e.g., `1733700000`).
* `Retry-After`: Seconds the client should wait before making a follow-up request (e.g., `30`).

---

## 2. Rate Limiting Algorithms (Deep Dive & Trade-offs)

### 2.1 Token Bucket
* **Mechanism:** A bucket holds up to $B$ tokens. A refiller adds tokens at a constant rate $r$ tokens/sec. Each incoming request consumes $1$ (or $k$ weighted) tokens. If the bucket has $< 1$ token, the request is rejected/throttled.
* **Math:**
  $$\text{Tokens}_{\text{new}} = \min\left(B, \text{Tokens}_{\text{old}} + (t_{\text{now}} - t_{\text{last}}) \times r\right)$$
* **Memory per Key:** $O(1)$ — stores only `tokens` (float/int) and `last_refill_timestamp` (64-bit int) $\approx 16\text{ bytes}$.
* **Pros:** Allows controlled bursts up to capacity $B$; memory efficient; easy to implement with lazy refill (no background cron job needed).
* **Cons:** Tuning two parameters ($B$ and $r$) can be tricky; bursts can still temporarily spike downstream load.

### 2.2 Leaky Bucket (as a Meter / Queue)
* **Mechanism:** Requests enter a FIFO queue of fixed capacity $B$. Requests are processed (leaked) at a constant rate $r$. If the queue is full, new requests are dropped.
* **Memory per Key:** $O(B)$ if queuing actual payloads; $O(1)$ if implemented as a virtual queue (Generic Cell Rate Algorithm - GCRA).
* **Pros:** Guarantees a strictly smooth, uniform outflow rate; ideal for protecting downstream databases or legacy services with zero burst tolerance.
* **Cons:** Introduces queuing latency; bursts of old requests can starve newer requests.

### 2.3 Fixed Window Counter
* **Mechanism:** Time is divided into discrete windows (e.g., `10:00:00` to `10:00:59`). A counter increments for each request in the current window.
* **Memory per Key:** $O(1)$ — stores only `counter` (int) and `window_key` $\approx 8\text{–}16\text{ bytes}$.
* **Pros:** Extremely simple; minimal memory footprint; fast atomic `INCR` + `EXPIRE` in Redis.
* **Cons:** **Boundary Spike Problem:** If the limit is $100\text{ req/min}$, a user can send $100$ requests at `10:00:59` and $100$ requests at `10:01:00`, resulting in $200$ requests in $2$ seconds ($2\times$ the intended rate).

### 2.4 Sliding Window Log
* **Mechanism:** Stores a sorted set (e.g., Redis `ZSET`) of Unix timestamps for every request made by the user. On a new request, remove all timestamps $\le (t_{\text{now}} - W)$, count remaining items, and accept if count $< L$.
* **Memory per Key:** $O(L)$, where $L$ is the max requests per window. For $L = 10,000$, memory is significant.
* **Pros:** $100\%$ precision; completely eliminates boundary spikes.
* **Cons:** High memory consumption; $O(\log L)$ time complexity per request due to sorted set operations.

### 2.5 Sliding Window Counter (Hybrid)
* **Mechanism:** Combines Fixed Window Counter efficiency with Sliding Window accuracy using a weighted average of the previous window and current window.
* **Math:** Let $W$ be window size, $C_{\text{prev}}$ be count in previous window, $C_{\text{curr}}$ be count in current window, and $p \in [0, 1)$ be the elapsed fraction of the current window:
  $$\text{Estimated Count} = C_{\text{prev}} \times (1 - p) + C_{\text{curr}}$$
* **Memory per Key:** $O(1)$ — stores just two counters (`prev` and `curr`).
* **Pros:** Smooths out boundary spikes with $O(1)$ memory; approximation error is negligible ($< 0.003\%$ in Cloudflare production benchmarks).
* **Cons:** Assumes requests in the previous window were evenly distributed (an approximation, though highly accurate in practice).

---

## 3. Critical Architectural Choices (Questions, Answers & Trade-offs)

In a system design interview, proactively raising and resolving these architectural choices demonstrates senior-level depth.

### Choice 1: Where should the Rate Limiter live?
* **Options:**
    1. **Edge / API Gateway** (e.g., Cloudflare, Envoy, AWS API Gateway, Kong)
    2. **Service Mesh Sidecar** (e.g., Envoy proxy alongside each microservice)
    3. **Application Middleware** (e.g., Express/Spring/Go middleware inside the service)
* **Decision:** **Two-Tier Hybrid (Edge Gateway + Application/Service Mesh).**
    * Put coarse-grained, IP/API-key rate limiting at the **Edge/API Gateway** to block malicious traffic and DDoS before it consumes internal bandwidth or compute.
    * Put fine-grained, business-logic rate limiting (e.g., "max 5 password resets per account" or cost-based GraphQL query limiting) in **Application Middleware / Service Mesh** where user context and payload cost are known.
* **Pros & Cons:**
    * *Edge Only:* (+) Protects internal network; language-agnostic. (-) Lacks deep domain/payload awareness.
    * *App Middleware Only:* (+) Full access to user/business context. (-) Bad traffic already traversed load balancers and deserialization layers.

### Choice 2: Centralized Distributed State vs. Local In-Memory State?
* **Options:**
    1. **Centralized In-Memory Store** (e.g., Redis Cluster)
    2. **Local In-Memory State** (Sticky sessions or local counters with async gossip sync)
* **Decision:** **Centralized Redis Cluster for strict global quotas; Local In-Memory + Async Sync for ultra-low-latency high-throughput endpoints.**
* **Pros & Cons:**
    * *Centralized Redis:*
        * (+) Global accuracy across all stateless API servers.
        * (-) Adds $0.5\text{ ms} - 2\text{ ms}$ network RTT per request; Redis becomes a critical dependency.
    * *Local In-Memory:*
        * (+) Zero network latency ($\approx 100\text{ ns}$); scales linearly with app nodes.
        * (-) If $N$ nodes exist and load balancer distributes evenly, each node enforces $L / N$. Uneven traffic distribution leads to premature rejections or quota overruns.

### Choice 3: Failure Mode — Fail-Open vs. Fail-Closed?
* **Question:** *What happens if the Redis rate-limiter cluster goes down or experiences a network partition?*
* **Decision:** **Fail-Open for core user traffic; Fail-Closed for high-cost/security-sensitive endpoints.**
    * For standard read/browse APIs, **Fail-Open** (allow requests through, optionally falling back to a conservative local in-memory rate limiter) so an outage in the rate limiter does not cause a total platform outage.
    * For login/OTP endpoints (brute-force protection) or expensive AI/compute endpoints, **Fail-Closed** (reject with `503`) to prevent account takeovers or runaway infrastructure bills.

### Choice 4: How to Handle Concurrency & Race Conditions in Distributed Stores?
* **Problem:** A naive `GET` followed by `SET` in Redis suffers from race conditions under high concurrency (two threads read `count = 9` simultaneously, both increment to `10`, allowing $11$ requests).
* **Decision:** **Atomic Redis Lua Scripts** or **Redis Cell (`CL.THROTTLE` module)**.
    * Redis executes Lua scripts single-threadedly and atomically, eliminating read-modify-write race conditions in a single network round-trip.
    * Alternatively, use the **GCRA (Generic Cell Rate Algorithm)** via Redis Cell, which implements a virtual leaky/token bucket using just one integer (`TAT` — Theoretical Arrival Time) via atomic Compare-And-Swap (`CAS`).

---

## 4. Numerical & Back-of-the-Envelope Calculations

Let's design a distributed rate limiter for a global API platform with the following specifications:
* **Total Active Users (DAU):** $50\text{ Million}$ ($5 \times 10^7$)
* **Peak Traffic:** $100,000\text{ QPS}$ (Queries Per Second)
* **Rate Limit Rule:** Max $100\text{ requests/minute}$ per user (Sliding Window Counter or Token Bucket)
* **Latency SLA Budget:** Rate limiter overhead must be $< 2\text{ ms}$ at $p99$.

### 4.1 Memory Estimation
Let's calculate the memory required in Redis to store rate-limiting state for all $50\text{M}$ users:

1. **Key Size:** `rl:user:{user_id}` $\rightarrow$ e.g., `rl:user:123456789012` $\approx 22\text{ bytes}$.
2. **Value Size (Token Bucket):**
    * `tokens` (64-bit float): $8\text{ bytes}$
    * `last_updated` (64-bit Unix timestamp): $8\text{ bytes}$
    * Redis key-value object overhead (dictEntry, robj, SDS header, TTL pointer): $\approx 64\text{ bytes}$
    * **Total per user:** $22 + 8 + 8 + 64 \approx 102\text{ bytes}$ (round up to **$128\text{ bytes}$** for safety).
3. **Total Memory for $50\text{M}$ Concurrent Active Users:**
   $$\text{Total Memory} = 50 \times 10^6 \text{ users} \times 128 \text{ bytes/user} = 6.4 \times 10^9 \text{ bytes} \approx 6.4\text{ GB}$$
   *Note: Because TTLs expire inactive keys after $60\text{ seconds}$, only users active within the last minute are stored! Even at $100,000\text{ QPS}$, at most $100,000 \times 60 = 6\text{M}$ distinct user keys exist at any instant:*
   $$\text{Active Working Set} = 6 \times 10^6 \times 128\text{ bytes} \approx 768\text{ MB}$$
    * **Conclusion:** A single Redis shard with $16\text{ GB}$ RAM easily holds the entire dataset, though we will shard across multiple nodes for **QPS/CPU throughput** and **High Availability**, not memory!

*(Comparison: If we used **Sliding Window Log** for $100\text{ req/min}$, storing $100 \times 8\text{ bytes} = 800\text{ bytes}$ of timestamps + ZSET skiplist overhead $\approx 6\text{ KB/user} \implies 36\text{ GB}$ for $6\text{M}$ active users — nearly $50\times$ more memory!)*

### 4.2 Throughput & Redis Cluster Sizing
* A single Redis primary node comfortably handles $\approx 80,000 - 100,000\text{ ops/sec}$ for simple Lua scripts.
* To handle $100,000\text{ QPS}$ at $< 50\%$ CPU utilization (leaving headroom for failover and spikes) plus $2\times$ traffic bursts ($200,000\text{ QPS}$):
  $$\text{Number of Primary Shards} = \frac{200,000\text{ QPS}}{50,000\text{ ops/shard}} = 4\text{ Primary Shards}$$
* With $1$ Replica per Primary for High Availability: **4 Primaries + 4 Replicas = 8 Redis Nodes** (e.g., `cache.r6g.large`).

### 4.3 Network Bandwidth Calculation
* Request payload to Redis (Lua `EVALSHA` + key + args): $\approx 150\text{ bytes}$.
* Response payload from Redis (`[allowed, remaining, reset_time]`): $\approx 50\text{ bytes}$.
* Total bandwidth per request: $200\text{ bytes}$.
* At $100,000\text{ QPS}$:
  $$\text{Bandwidth} = 100,000 \times 200\text{ bytes/sec} = 20\text{ MB/sec} = 160\text{ Mbps}$$
* Easily handled by standard $10\text{ Gbps}$ network interfaces.

### 4.4 Latency Optimization Math (Local Batching / Pipelining)
If $100,000\text{ QPS}$ is still too expensive on Redis RTT, API nodes can cache tokens locally and sync with Redis every $\Delta t = 100\text{ ms}$ (or every $K = 10$ requests):
* Redis QPS drops by $10\times$: $100,000 \rightarrow 10,000\text{ QPS}$.
* $p99$ latency drops from $\approx 1.5\text{ ms}$ to $\approx 0.01\text{ ms}$ (local memory hit).
* Trade-off: A user might exceed their limit by up to $N_{\text{nodes}} \times K$ requests during a sudden burst.

---

## 5. Architecture Diagrams

### 5.1 High-Level Distributed Rate Limiting & Throttling Architecture

```text
                                 [ Clients / Mobile / Web ]
                                             |
                                             v
+-----------------------------------------------------------------------------------------+
| TIER 1: EDGE / CDN (Cloudflare / Envoy)                                                 |
|  - DDoS Protection & IP-level Sliding Window Counter (Local In-Memory + Gossip)         |
|  - Rejects obvious abuse immediately before entering VPC                                |
+-----------------------------------------------------------------------------------------+
                                             |
                                             v
+-----------------------------------------------------------------------------------------+
| TIER 2: API GATEWAY / RATE LIMITER MIDDLEWARE                                           |
|                                                                                         |
|   [ Incoming Request ] ---> ( Extract Key: UserID / API_Key / Tier / Route )            |
|                                     |                                                   |
|                                     v                                                   |
|                        +-------------------------+                                      |
|                        |  Rate Limiter Client    | <---- ( Config Store: etcd/Consul )  |
|                        | (Circuit Breaker + L1)  |       ( Dynamic Rules & Tiers )      |
|                        +-------------------------+                                      |
|                           /                   \                                         |
|         (Normal Path)    /                     \ (Redis Timeout / Circuit Open)         |
|                         v                       v                                       |
|        +---------------------------------+   +-----------------------------------+      |
|        |   Redis Cluster (Sharded)       |   |  Fallback: Local Token Bucket     |      |
|        |  - Atomic Lua Token Bucket      |   |  (Fail-Open with conservative cap)|      |
|        |  - Shard 1 | Shard 2 | Shard 3  |   +-----------------------------------+      |
|        +---------------------------------+                     |                        |
|                         \                                     /                         |
|                          +-----------------+-----------------+                          |
|                                            |                                            |
|                         +------------------+------------------+                         |
|                         |                                     |                         |
|                 (Quota Exceeded)                      (Quota Available)                 |
|                         |                                     |                         |
|                         v                                     v                         |
|           [ Throttling / Rejection ]              [ Upstream Microservices ]            |
|           - Option A: HTTP 429 + Retry-After      - Adaptive Concurrency Limiter        |
|           - Option B: Delay Queue (Kafka/SQS)       (AIMD / Little's Law protection)    |
+-----------------------------------------------------------------------------------------+
```

### 5.2 Atomic Token Bucket Flow (Inside Redis Lua Script)

```text
Request Arrives (key = "rl:u_42", now = 1733700010.5, cost = 1)
       |
       v
[ Redis Single-Threaded Execution ]
  1. HMGET "rl:u_42" tokens last_refill
  2. If nil -> tokens = Capacity (100), last_refill = now
  3. elapsed = max(0, now - last_refill)
  4. tokens = min(Capacity, tokens + elapsed * Refill_Rate)
  5. If tokens >= cost:
       tokens = tokens - cost
       HMSET "rl:u_42" tokens last_refill=now
       EXPIRE "rl:u_42" TTL
       RETURN [1 (Allowed), floor(tokens), reset_after]
     Else:
       RETURN [0 (Denied), 0, time_until_next_token]
```

---

## 6. Resiliency, Latency, and Robustness

Static rate limits are often insufficient when downstream services degrade (e.g., a database slows down from $5\text{ ms}$ to $500\text{ ms}$). True robustness combines **Client-Quota Rate Limiting** with **Adaptive Load Shedding & Throttling**.

### 6.1 Adaptive / Dynamic Rate Limiting (AIMD & Little's Law)
Instead of hardcoding static global limits, use **Additive Increase, Multiplicative Decrease (AIMD)** (inspired by TCP Congestion Control and Netflix's `concurrency-limits` library):
* **Little's Law:** $L = \lambda \times W$ (Concurrency = Arrival Rate $\times$ Latency).
* Monitor $p95/p99$ latency of downstream services.
* When latency is healthy ($< \text{threshold}$): slowly increase allowed concurrency/RPS ($+1\text{ per second}$).
* When latency spikes or timeouts occur: sharply drop allowed concurrency ($\times 0.8$), shedding excess load via `503` or `429` before thread pools exhaust.

### 6.2 Throttling via Priority Queues & Backpressure
For asynchronous or write-heavy workloads (e.g., webhook deliveries, bulk CSV imports, email sending):
* Instead of dropping requests with `429`, place them into **Tiered Priority Queues** (e.g., Kafka topics or RabbitMQ queues partitioned by tenant tier: `Enterprise`, `Pro`, `Free`).
* Workers pull from queues using a **Weighted Fair Queuing (WFQ)** scheduler (e.g., $70\%$ capacity to Enterprise, $20\%$ to Pro, $10\%$ to Free), smoothing traffic spikes without data loss.

### 6.3 Preventing Retry Storms (Client-Side Robustness)
When a server returns `429`, poorly written clients retry immediately, creating a self-inflicted DDoS.
* **Server-side:** Always return `Retry-After` with **jitter** (randomized offset) so thousands of throttled clients do not wake up at the exact same millisecond.
* **Client-side:** Implement **Exponential Backoff with Full Jitter**:
  $$\text{sleep} = \text{random}\left(0, \min\left(\text{cap}, \text{base} \times 2^{\text{attempt}}\right)\right)$$

### 6.4 Hot-Key Mitigation in Redis
If a single viral tenant or attacker sends $500,000\text{ QPS}$ using one API key, all requests hash to a **single Redis shard**, saturating its CPU.
* **Mitigation:**
    1. **Local Pre-Filtering:** Cache "blocked/exhausted" keys in the API Gateway's local L1 cache for the remainder of `Retry-After` (e.g., $1\text{–}5\text{ seconds}$). Subsequent requests from that blocked key are rejected in-memory without touching Redis!
    2. **Key Salting (for massive enterprise limits):** Split a $100,000\text{ RPS}$ tenant key across $10$ sub-keys (`tenant_1:0` through `tenant_1:9`), each enforcing $10,000\text{ RPS}$ across different Redis shards.

---

## 7. Real-Life Industry Examples

### 1. Stripe (API Rate Limiting & Load Shedding)
* **Architecture:** Stripe uses a multi-layered rate limiter built on Redis with **Token Bucket** algorithms.
* **Key Layers:**
    1. **Request Rate Limiter:** Limits overall requests per second per API key (e.g., $100\text{ read req/s}$, $100\text{ write req/s}$ in live mode).
    2. **Concurrent Request Limiter:** Limits active in-flight requests per merchant to prevent slow queries from tying up worker threads.
    3. **Fleet Usage Load Shedder:** Categorizes traffic into Critical (e.g., payment charges) vs. Non-Critical (e.g., dashboard analytics). Under extreme load, Stripe sheds Non-Critical traffic first.

### 2. Cloudflare (Global Edge Rate Limiting)
* **Architecture:** Enforces rate limits across $300+$ edge data centers without centralizing state across continents (which would add $100+\text{ ms}$ latency).
* **Algorithm:** Pioneered the **Sliding Window Counter** algorithm to achieve sliding-window accuracy with minimal memory.
* **State Sync:** Uses local in-memory counters inside each edge data center and asynchronously gossips/replicates counts across nodes within the same PoP (Point of Presence) via UDP/memcached-like protocols, trading negligible cross-continent drift for sub-millisecond edge enforcement.

### 3. GitHub (Point-Based / Cost-Based GraphQL Rate Limiting)
* **Problem:** In GraphQL, a single HTTP request can fetch $1$ repository or $10,000$ nested commits and issues. Counting raw HTTP requests fails to protect the database.
* **Solution:** **Cost-Based Token Bucket.** GitHub analyzes the GraphQL AST (Abstract Syntax Tree) *before* execution to calculate a query complexity score (e.g., $1\text{ point}$ per $100$ nodes fetched) and deducts that exact point cost from a bucket of $5,000\text{ points/hour}$.

### 4. AWS API Gateway (Two-Stage Token Bucket)
* **Architecture:** Uses a regional Token Bucket enforcing both **Steady-State Rate ($r$)** (e.g., $10,000\text{ RPS}$) and **Burst Capacity ($B$)** (e.g., $5,000\text{ requests}$).
* **Hierarchical Quotas:** Applies limits sequentially: Account-level limit $\rightarrow$ Stage/Route-level limit $\rightarrow$ Usage Plan (API Key) limit.

---

## 8. System Design Interview Cheat Sheet

| Interview Question / Scenario | Recommended Choice & Justification |
| :--- | :--- |
| **Which algorithm should I pick by default?** | **Token Bucket** (best balance of $O(1)$ memory, burst tolerance, and simplicity) or **Sliding Window Counter** (when strict boundary-spike prevention is required). |
| **How do we store state at $100\text{k+}$ QPS?** | **Sharded Redis Cluster** using **Atomic Lua Scripts** (or GCRA via Redis Cell) to prevent race conditions in a single RTT. |
| **How do we handle a Redis outage?** | **Circuit Breaker + Fail-Open** with a conservative local in-memory fallback limiter (Fail-Closed only for auth/payment abuse endpoints). |
| **How do we stop an attacker from DDoS-ing Redis with one key?** | Cache `429` rejections in **API Gateway L1 memory** until `Retry-After` expires so blocked requests never hit Redis. |
| **How do we handle expensive vs. cheap APIs?** | **Weighted Token Bucket** (e.g., `GET /items` costs $1$ token; `POST /export-pdf` costs $20$ tokens). |
| **What if downstream DB latency spikes despite quotas?** | Add **Adaptive Concurrency Limiting (AIMD)** at the service layer to dynamically throttle traffic based on real-time latency. |