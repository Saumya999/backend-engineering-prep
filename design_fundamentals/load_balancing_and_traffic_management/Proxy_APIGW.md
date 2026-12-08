# Reverse Proxy & API Gateway

---

## 1. Core Concepts & Architectural Foundations

### 1.1 Forward Proxy vs. Reverse Proxy vs. API Gateway

| Dimension | Forward Proxy | Reverse Proxy | API Gateway |
| :--- | :--- | :--- | :--- |
| **Protects / Represents** | The **Client** (hides client identity from servers). | The **Origin Servers** (hides server topology from clients). | **Microservices / Backend APIs** (exposes unified business capabilities). |
| **OSI Layer** | Layer 4 (TCP) or Layer 7 (HTTP/S). | Primarily Layer 4 (L4) or Layer 7 (L7). | Strictly Layer 7 (Application-aware: HTTP, gRPC, GraphQL, WebSockets). |
| **Primary Responsibilities** | Content filtering, anonymity, client-side caching, bypassing geo-restrictions. | Load balancing, SSL/TLS termination, static caching, compression, DDoS mitigation. | Authentication/Authorization (OAuth/JWT), rate limiting, request/response transformation, protocol translation, API aggregation, billing/metering. |
| **Awareness of Business Logic** | None. | Minimal (URL paths, host headers). | High (Inspects headers, payloads, JWT claims, API versions, tenant tiers). |
| **Popular Implementations** | Squid, Tor, Corporate VPN proxies. | NGINX, HAProxy, Envoy, Cloudflare CDN, AWS ALB/NLB. | Kong, AWS API Gateway, Apigee, KrakenD, Netflix Zuul / Spring Cloud Gateway. |

---

### 1.2 Master System Architecture Diagram

Below is a production-grade edge topology combining an **L4/L7 Reverse Proxy** (for raw network defense, TLS offloading, and load distribution) with an **API Gateway** (for application governance and microservice orchestration).

```
                                     [ External Clients ]
                             (Mobile Apps, Web SPAs, 3rd-Party B2B)
                                              |
                                              v (HTTPS / HTTP/3 / TLS 1.3)
                            +-----------------------------------+
                            |      Edge CDN / Anycast DNS       |  <-- Geo-routing, Static Assets, Edge DDoS
                            +-----------------------------------+
                                              |
                                              v
                            +-----------------------------------+
                            |    L4 Network Load Balancer       |  <-- DSR / IPVS / Maglev (TCP/UDP, ~0.1ms)
                            +-----------------------------------+
                                     /                 \
                                    v                   v
                    +-----------------------+   +-----------------------+
                    |   Reverse Proxy (L7)  |   |   Reverse Proxy (L7)  | <-- NGINX / Envoy: TLS Termination,
                    |  (WAF, TLS, Caching)  |   |  (WAF, TLS, Caching)  |     Gzip/Brotli, Connection Pooling
                    +-----------------------+   +-----------------------+
                                    \                   /
                                     v                 v
                +-----------------------------------------------------------+
                |                     API Gateway Cluster                   |
                |  +-------------------+  +--------------+  +------------+  |
                |  | AuthN / AuthZ     |  | Rate Limiter |  | Protocol   |  |
                |  | (JWT / OAuth2)    |  | (Token Bucket|  | Translator |  |
                |  +-------------------+  +--------------+  +------------+  |
                |  +-------------------+  +--------------+  +------------+  |
                |  | Request/Response  |  | Circuit      |  | Telemetry  |  |
                |  | Transformation    |  | Breaker      |  | & Tracing  |  |
                |  +-------------------+  +--------------+  +------------+  |
                +-----------------------------------------------------------+
                        |                     |                     |
             (Redis Cluster for         (gRPC / HTTP/2)      (REST / GraphQL)
              Distributed Rate Limits)        |                     |
                        |                     v                     v
                        |          +--------------------+  +--------------------+
                        +--------->|   User Service     |  |   Order Service    |
                                   +--------------------+  +--------------------+
```

---

## 2. Deep Dive: Key Mechanisms

### 2.1 Reverse Proxy Mechanics
1. **TLS/SSL Termination (Offloading):**
    - Decrypts incoming HTTPS traffic at the edge and forwards plain HTTP (or re-encrypted mTLS) over an internal private network.
    - **Why it matters:** Asymmetric RSA/ECDSA handshakes are CPU-intensive. Offloading saves backend compute and centralizes certificate management (e.g., Let's Encrypt automation).
2. **Connection Pooling & Multiplexing:**
    - Clients open thousands of short-lived, high-latency TCP connections over mobile/public networks.
    - The reverse proxy maintains persistent, warm **HTTP/1.1 Keep-Alive** or **HTTP/2** connections to upstream backends, eliminating the 3-way TCP handshake ($1 \times \text{RTT}$) and TLS handshake ($1\text{--}2 \times \text{RTT}$) per backend call.
3. **Static Caching & Compression:**
    - Serves cacheable `GET` responses directly from memory/SSD (`Cache-Control`, `ETag`), reducing origin load by 60–90%.
    - Compresses outbound payloads using **Brotli** (static/text) or **Gzip** (dynamic JSON), trading ~1–2 ms of proxy CPU to save 70–80% bandwidth.
4. **Load Balancing Algorithms:**
    - **Round Robin / Weighted Round Robin:** Best for stateless, homogeneous servers.
    - **Least Connections:** Best when request processing times vary significantly (e.g., heavy search queries vs. lightweight health checks).
    - **Consistent Hashing (IP Hash / Header Hash):** Required for stateful routing or maximizing local L1/L2 cache hit rates on upstream nodes.
    - **Power of Two Choices (P2C):** Picks two random servers and routes to the one with fewer active connections/lower latency. Avoids herd behavior without $O(N)$ cluster scanning.

### 2.2 API Gateway Mechanics
1. **Authentication & Authorization Offloading:**
    - Validates API keys, OAuth 2.0 opaque tokens, or verifies JWT signatures locally using cached JWKS (JSON Web Key Sets).
    - Injects verified identity headers (`X-User-Id`, `X-Tenant-Tier`, `X-Scopes`) into downstream requests so internal microservices trust the perimeter.
2. **Protocol Translation:**
    - Exposes external **REST/JSON** or **GraphQL** over HTTP/2 to clients while communicating with internal services via high-performance **gRPC (Protobuf)**, **Thrift**, or asynchronous **Kafka** producers.
3. **API Aggregation (Backend for Frontend - BFF pattern):**
    - Combines multiple coarse-grained or fine-grained microservice calls into a single round-trip for mobile clients (e.g., `/mobile/home` fans out in parallel to `/user`, `/recommendations`, and `/cart`), drastically cutting mobile cellular latency and battery drain.
4. **Canary Releases & Shadow Traffic (Traffic Mirroring):**
    - Routes 1% of traffic matching `X-Beta-User: true` to `Service-v2`.
    - **Traffic Mirroring:** Asynchronously duplicates live production requests to a staging service (`v2`) and discards the staging response, testing production load safely without impacting user latency.

---

## 3. Resiliency, Throttling & Robustness

### 3.1 Rate Limiting & Throttling Algorithms

| Algorithm | How It Works | Memory Footprint | Burst Handling | Pros & Cons |
| :--- | :--- | :--- | :--- | :--- |
| **Token Bucket** | Tokens added at fixed rate $r$ up to capacity $b$. Each request consumes 1 token. | **Very Low** ($O(1)$ per user: `tokens`, `last_refill_ts`). | **Allows controlled bursts** up to bucket size $b$. | **Pros:** Industry standard (AWS, Stripe); smooths average rate while allowing natural UX bursts.<br>**Cons:** Tuning $b$ vs. $r$ requires traffic profiling. |
| **Leaky Bucket (Queue)** | Requests enter a FIFO queue of size $b$ and are processed at a constant outflow rate $r$. | **Moderate** ($O(b)$ queue state). | **Smooths bursts** into strict constant rate; drops excess. | **Pros:** Protects fragile legacy backends from sudden spikes.<br>**Cons:** Adds queuing latency during bursts; recent requests wait behind older ones. |
| **Fixed Window Counter** | Increments counter for key `user_id:current_minute`. Rejects if $> N$. | **Minimal** ($O(1)$ integer). | **Severe boundary spike** (up to $2\times N$ at window edge). | **Pros:** Trivial to implement in Redis (`INCR` + `EXPIRE`).<br>**Cons:** 100 reqs at `00:59` + 100 reqs at `01:01` = 200 reqs in 2 seconds. |
| **Sliding Window Log** | Stores exact timestamps of every request in a sorted set (`ZSET`); counts entries in $[t - W, t]$. | **High** ($O(N)$ timestamps per user). | **Strict enforcement**; zero boundary spikes. | **Pros:** 100% mathematically accurate.<br>**Cons:** Expensive RAM & CPU at high QPS ($10^5$ req/s = millions of timestamps). |
| **Sliding Window Counter** | Weighted average of previous window count and current window count. | **Very Low** ($O(1)$: 2 counters). | **Near-strict** (~99.997% accuracy per Cloudflare). | **Pros:** Best balance of memory efficiency and accuracy.<br>**Cons:** Slight approximation assuming uniform distribution in prior window. |

### 3.2 Circuit Breaker, Bulkheads & Timeouts
1. **Circuit Breaker Pattern (State Machine):**
    - **Closed:** Requests flow normally. Tracks failure rate (e.g., `5xx` or timeouts $> 50\%$ over a 10-second rolling window with minimum 20 requests).
    - **Open:** Trips immediately; fails fast (`HTTP 503 Service Unavailable` or returns cached fallback) without touching the struggling downstream service.
    - **Half-Open:** After a `sleepWindow` (e.g., 30s), lets a small probe (e.g., 3 requests) through. If they succeed, resets to **Closed**; if any fail, reverts to **Open**.
2. **Bulkhead Isolation:**
    - Partitions connection pools and thread/worker quotas per upstream service (e.g., `PaymentService` gets max 200 connections; `RecommendationService` gets max 100 connections). If `RecommendationService` hangs, it cannot exhaust the Gateway's connection pool and take down `PaymentService`.
3. **Timeouts & Cascading Retry Storms:**
    - **Strict Timeout Hierarchy:** $\text{Timeout}_{\text{Client}} > \text{Timeout}_{\text{Gateway}} > \text{Timeout}_{\text{Service A}} > \text{Timeout}_{\text{DB}}$.
    - **Exponential Backoff with Full Jitter:** Never retry immediately! Formula:
      $$\text{Sleep} = \text{random}(0, \min(\text{Cap}, \text{Base} \times 2^{\text{attempt}}))$$
    - **Retry Budgets:** Limit retries to $\le 10\%$ of total active requests so a degraded service isn't hit with $3\times$ traffic amplification.

---

## 4. Capacity Planning & Numerical Calculations (Interview Scenarios)

Always anchor your architectural choices with back-of-the-envelope math.

### Scenario: Designing the Edge Layer for a High-Scale Platform
**Assumptions:**
- **Daily Active Users (DAU):** $50\text{ Million}$
- **Average Requests per User per Day:** $20\text{ requests}$
- **Peak-to-Average Multiplier:** $3\times$ (during evening prime time or flash sales)
- **Average Request Payload:** $2\text{ KB}$ | **Average Response Payload:** $10\text{ KB}$
- **Rate Limiting Keys:** $50\text{M}$ active users + $10\text{M}$ IP buckets = $60\text{M}$ keys

#### 4.1 Throughput (QPS) & Bandwidth Calculation
1. **Total Daily Requests:**
   $$\text{Total Requests} = 50 \times 10^6 \times 20 = 10^9 \text{ requests/day}$$
2. **Average QPS:**
   $$\text{Avg QPS} = \frac{10^9}{86,400 \text{ s}} \approx 11,574 \text{ QPS}$$
3. **Peak QPS (Design Target):**
   $$\text{Peak QPS} = 11,574 \times 3 \approx 35,000 \text{ QPS}$$
   *(With a 50% safety headroom for sudden spikes: design for **$50,000\text{ QPS}$**).*
4. **Ingress & Egress Bandwidth at Peak:**
    - **Ingress:** $50,000 \text{ req/s} \times 2 \text{ KB} = 100 \text{ MB/s} = 800 \text{ Mbps}$
    - **Egress:** $50,000 \text{ req/s} \times 10 \text{ KB} = 500 \text{ MB/s} = 4 \text{ Gbps}$

#### 4.2 Gateway Compute Sizing (CPU & Memory)
- **Benchmark:** A modern non-blocking event-driven proxy/gateway node (e.g., Envoy or NGINX on an 8-vCPU, 16 GB RAM instance) comfortably handles **$\sim 8,000\text{ to }10,000\text{ QPS}$** with TLS termination, JWT verification, and JSON routing at $< 60\%$ CPU utilization.
- **Required Active Nodes:**
  $$\text{Nodes}_{\text{active}} = \frac{50,000 \text{ QPS}}{8,000 \text{ QPS/node}} \approx 7 \text{ nodes}$$
- **High Availability ($N+2$ across 3 Availability Zones):**
  $$\text{Total Cluster Size} = 9 \text{ nodes (3 per AZ)}$$
  *(If 1 entire AZ fails, remaining 6 nodes handle $6 \times 8,000 = 48,000\text{ QPS}$, maintaining near-full capacity).*

#### 4.3 Distributed Rate Limiter (Redis) Memory & Latency Math
Using **Token Bucket** stored in Redis via an atomic Lua script:
- **Memory per Key:**
    - Key string (`rl:usr:123456789`): $\sim 24\text{ bytes}$
    - Hash fields (`tokens`: 8 bytes, `ts`: 8 bytes) + Redis dict/metadata overhead ($\sim 64\text{ bytes}$) = **$\sim 100\text{ bytes/key}$**.
- **Total RAM for $60\text{M}$ Keys:**
  $$\text{Total Memory} = 60 \times 10^6 \times 100 \text{ bytes} = 6 \times 10^9 \text{ bytes} \approx 6 \text{ GB}$$
  *(Easily fits inside a single `r6g.large` 13 GB RAM Redis node, though we deploy a **3-shard Redis Cluster with replicas** to handle $50,000\text{ write OPS}$ at $< 0.5\text{ ms}$ p99 latency).*

#### 4.4 End-to-End Latency Budget Analysis
Suppose our SLA requires **p99 API Gateway overhead $< 10\text{ ms}$**:
- L4 Load Balancer forwarding: **$0.2\text{ ms}$**
- TLS 1.3 session resumption (0-RTT / 1-RTT): **$0.5\text{ ms}$** (amortized over persistent HTTP/2 connections)
- Local JWT cryptographic verification (RS256/ES256 via cached public key): **$0.3\text{ ms}$**
- Redis distributed rate limit check (same-AZ VPC peering): **$0.8\text{ ms}$**
- Header transformation + Upstream routing + Gzip compression: **$1.2\text{ ms}$**
- **Total Gateway Overhead:** **$\approx 3.0\text{ ms}$** (leaves $7\text{ ms}$ buffer for garbage collection or cross-AZ hops).

---

## 5. Critical Architectural Choices & Trade-Offs (Interview Q&A)

In a system design interview, stating *what* you choose is only 30% of the score; explaining *why* and quantifying the trade-offs is the remaining 70%.

### Choice 1: Layer 4 (Transport) vs. Layer 7 (Application) Load Balancing at the Edge
- **Decision:** Use **L4 Load Balancers (e.g., AWS NLB / Maglev)** at the outermost entry point, terminating into a fleet of **L7 Reverse Proxies / API Gateways (Envoy / NGINX)**.
- **Why:** L4 operates at the packet level (TCP/UDP) without inspecting payloads or decrypting TLS, scaling to millions of packets per second with sub-millisecond latency. Placing L7 behind L4 gives us horizontal scalability for CPU-heavy L7 operations (TLS termination, JWT parsing, WAF inspection).
- **Pros & Cons:**
    - *L4 Pros:* Ultra-high throughput, minimal latency ($<0.2\text{ ms}$), preserves client source IP via DSR (Direct Server Return) or PROXY protocol.
    - *L4 Cons:* Cannot route based on HTTP URLs, cookies, or headers; cannot do smart retries on HTTP `502/503`.
    - *L7 Pros:* Content-based routing, header injection, caching, WAF, gRPC/HTTP2 multiplexing.
    - *L7 Cons:* Higher CPU/memory cost due to buffering and TLS decryption.

### Choice 2: Monolithic All-in-One Gateway vs. Edge Proxy + Micro-Gateway Split
- **Decision:** Keep the **API Gateway thin and stateless** (focused purely on cross-cutting concerns: AuthN, Rate Limiting, Routing, Telemetry). Avoid embedding complex business logic or heavy response orchestration inside the Gateway.
- **Why:** If you put domain logic inside the API Gateway, it becomes a **distributed monolith**—every microservice team has to deploy changes to the central gateway, creating release bottlenecks and blast-radius risks.
- **Pros & Cons:**
    - *Thin Gateway Pros:* Independent deployments, predictable sub-5ms latency, zero business coupling.
    - *Thin Gateway Cons:* Complex mobile data aggregation must be pushed to a separate **BFF (Backend-for-Frontend)** service owned by the client team.

### Choice 3: Synchronous Distributed Rate Limiting (Redis) vs. Local In-Memory + Async Sync
- **Decision:**
    - Use **Local In-Memory Rate Limiting** (with periodic async sync every 100–500 ms) for **DDoS protection and coarse-grained per-IP protection** (100,000+ QPS).
    - Use **Centralized Redis (Token Bucket)** for **strict per-tenant / billing-tier API quotas** (e.g., Free tier = 100 req/min).
    - **Failure Mode:** Configure the gateway to **Fail-Open** if Redis times out ($> 2\text{ ms}$), falling back to a conservative local in-memory rate limit rather than taking down the entire platform.
- **Pros & Cons:**
    - *Centralized Redis Pros:* Globally accurate across all gateway nodes; prevents users from bypassing limits by hitting different AZs.
    - *Centralized Redis Cons:* Adds ~0.8–1.5 ms network hop; creates a shared dependency.
    - *Local In-Memory Pros:* Zero network latency ($0.001\text{ ms}$), immune to Redis outages.
    - *Local In-Memory Cons:* Inaccurate by a factor of $N$ (number of gateway nodes) without gossip/sync.

### Choice 4: Thread-Per-Request (Blocking I/O) vs. Event-Driven Non-Blocking I/O
- **Decision:** Always choose an **Event-Driven, Non-Blocking Architecture** (NGINX, Envoy, Netty/Spring WebFlux) over thread-per-request (legacy Tomcat/Apache).
- **Why:** An API Gateway is **I/O-bound** (waiting 95% of the time on Redis and downstream microservices). With 50,000 concurrent connections, a thread-per-request model consumes $50,000 \times 1\text{ MB stack} = 50\text{ GB RAM}$ just for thread stacks and suffers severe OS context-switching overhead (the **C10K / C10M problem**). An event-loop architecture uses 1 worker thread per CPU core (e.g., 8 threads total) via `epoll` (Linux) / `kqueue` (BSD), handling 50k connections in $< 500\text{ MB RAM}$.

### Choice 5: Authentication — Opaque Reference Tokens vs. Self-Contained JWTs
- **Decision:** Issue **short-lived JWTs (5–15 min TTL)** verified locally at the API Gateway using cached public keys (JWKS), paired with **long-lived Refresh Tokens** stored securely in an Auth database.
- **Why:** Validating an opaque session token on every single API request requires a synchronous database/Redis lookup at $50,000\text{ QPS}$. Local JWT signature verification takes $\sim 0.3\text{ ms}$ of CPU with zero network calls.
- **Pros & Cons:**
    - *JWT Pros:* Stateless verification, massive horizontal scalability, carries user claims/roles natively.
    - *JWT Cons:* Cannot be instantly revoked before expiry unless you maintain a small Redis **Denylist/Revocation Bloom Filter** for compromised tokens.

### Choice 6: API Gateway vs. Service Mesh (North-South vs. East-West Traffic)
- **Decision:** Use an **API Gateway** for **North-South traffic** (external clients entering your data center) and a **Service Mesh (e.g., Istio + Envoy sidecars)** for **East-West traffic** (internal microservice-to-microservice communication).
- **Why:** Do not route internal service-to-service calls back out through the central API Gateway—this causes "hairpinning" (double network hops, artificial bottlenecks, and a single point of failure).

---

## 6. Real-World Industry Case Studies

### 6.1 Netflix: Zuul 1 $\rightarrow$ Zuul 2 Migration
- **Challenge:** Netflix handles massive streaming bursts across thousands of device types. Zuul 1 was built on Java Servlet 2.5 (blocking, thread-per-connection). During traffic spikes or downstream latency degradation, threads piled up waiting on upstream I/O, causing cascading Out-Of-Memory (OOM) crashes and extreme context-switching overhead.
- **Architectural Solution:** Netflix re-engineered **Zuul 2** on top of **Netty** (asynchronous, non-blocking event loops).
- **Impact:** Achieved a **~20–25% increase in throughput** per instance while significantly reducing CPU utilization and tail latencies (p99), while enabling persistent WebSocket/Push connections to millions of TVs and mobile devices.

### 6.2 Stripe: High-Reliability API Gateway & Load Shedding
- **Challenge:** As a financial infrastructure provider, Stripe cannot drop payment requests lightly, nor can a noisy tenant degrade checkout latency for other merchants.
- **Architectural Solution:**
    - Built an Envoy-based edge layer with **4 distinct tiers of rate limiters**: Request Rate Limiter, Concurrent Request Limiter (prevents slow queries from hogging workers), Fleet Usage Load Shedder (sheds low-priority traffic like dashboard analytics when core capacity hits 80%), and Worker Utilization Shedder.
    - **Idempotency Keys:** Every mutating `POST` request passes through an edge idempotency layer backed by distributed storage, ensuring safe client retries without double-charging customers.

### 6.3 Cloudflare: Pingora (Replacing NGINX with Rust)
- **Challenge:** Handling over **50+ million HTTP requests per second** globally, Cloudflare hit architectural limits with NGINX's multi-process model (where worker processes could not share connection pools, causing suboptimal upstream connection reuse and memory duplication).
- **Architectural Solution:** Built **Pingora**, an async multi-threaded Rust proxy framework.
- **Impact:** Shared connection pools across all threads on a machine boosted upstream connection reuse from **87% to 99.92%** (saving thousands of TLS handshakes per second), reduced CPU usage by **70%**, and cut memory footprint by **67%** compared to NGINX, all with Rust's memory-safety guarantees against buffer overflows.

### 6.4 Uber: Edge Gateway & Protocol Translation
- **Challenge:** Mobile drivers on spotty 3G/4G cellular networks needed low-overhead, resilient communication with hundreds of internal microservices running Thrift/gRPC.
- **Architectural Solution:** Uber's API Gateway terminates mobile HTTP/2 (QUIC/HTTP/3 for lossy networks), performs dynamic payload compression and authentication, and translates external JSON/Protobuf payloads into internal **TChannel / gRPC** calls with strict deadline propagation.

---

## 7. Quick Interview Checklist (60-Second Cheat Sheet)

When asked to design or defend an edge architecture in an interview, run through this checklist out loud:
1. **Clarify Traffic Profile:** Read-heavy vs. write-heavy? Payload sizes? External public APIs vs. internal mobile BFF?
2. **Edge Defense:** Mention **Anycast DNS + CDN** for static content & DDoS absorption, followed by **L4 NLB $\rightarrow$ L7 Reverse Proxy/Gateway**.
3. **Security:** Mention **TLS 1.3 termination**, **WAF** (OWASP Top 10), **JWT verification** via cached JWKS, and **mTLS** inside the VPC.
4. **Resiliency:** Explicitly name **Token Bucket** rate limiting (Redis Lua + Fail-Open local fallback), **Circuit Breakers**, **Bulkheads**, and **Exponential Backoff + Jitter**.
5. **Observability:** Inject a unique **`X-Request-Id` / `Traceparent` (W3C OpenTelemetry)** at the gateway edge so every downstream microservice log and span can be correlated end-to-end.