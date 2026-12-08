# Load Balancing Algorithms & Architecture

A comprehensive, interview-ready engineering guide covering load balancing algorithms, Layer 4 vs. Layer 7 trade-offs, capacity math, resiliency, throttling, and real-world architectures.

---

## 1. High-Level Architecture & Placement

In modern distributed systems, load balancing is rarely a single box; it is a **tiered funnel** designed to absorb volumetric attacks, terminate TLS, route efficiently, and distribute load across stateless and stateful compute tiers.

```
[Client / Mobile / Web]
         │
         ▼
┌───────────────────────────────────────────────────────────┐
│ Tier 1: Global Traffic Management (DNS / Anycast BGP)     │
│ - Geo-routing, DDoS Absorption (Cloudflare / Route53)     │
└────────────────────────┬──────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────────┐
│ Tier 2: Layer 4 Load Balancer (Transport Layer - TCP/UDP) │
│ - Packet-level DSR / Maglev / IPVS (NLB / HAProxy TCP)    │
│ - High throughput, millions of PPS, no TLS termination    │
└────────────────────────┬──────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────────┐
│ Tier 3: Layer 7 Load Balancer / API Gateway (HTTP/gRPC)   │
│ - TLS Termination, Path Routing, Rate Limiting (Envoy)    │
└───────────┬───────────────────────────┬───────────────────┘
            │                           │
            ▼                           ▼
┌───────────────────────┐   ┌───────────────────────────────┐
│ Stateless App Servers │   │ Stateful Cache / DB Shards    │
│ (Least Connections /  │   │ (Consistent Hashing / Ring)   │
│  Power of Two Choices)│   │                               │
└───────────────────────┘   └───────────────────────────────┘
```

---

## 2. Core Load Balancing Algorithms (Deep Dive)

Load balancing algorithms split into **Static** (no state awareness of backend load) and **Dynamic** (real-time awareness of connections, latency, or resource utilization).

### 2.1 Static Algorithms

#### A. Round Robin (RR) & Weighted Round Robin (WRR)
* **Mechanism:** Sequential distribution across a circular list of servers. WRR assigns an integer weight $W_i$ proportional to server capacity (e.g., CPU cores).
* **Time Complexity:** $O(1)$ per request.
* **Pros:** Zero state overhead; trivial to implement; deterministic distribution.
* **Cons:** Fails catastrophically when request execution times vary wildly (e.g., fast cache hit vs. slow DB aggregation) or when a server degrades without failing health checks ("gray failure").
* **Real-World Use Case:** Homogeneous stateless microservices with uniform request latency (e.g., static asset edge nodes).

#### B. IP Hash / Modulo Hashing
* **Mechanism:** $\text{Server Index} = \text{Hash}(\text{Client\_IP}) \pmod N$, where $N$ is the number of servers.
* **Pros:** Provides sticky sessions without storing session state in the load balancer.
* **Cons:**
    1. **NAT Skew:** Corporate proxies or mobile carrier gateways mask thousands of users behind one IP, causing massive hot-spotting.
    2. **Rehashing Storm:** Adding or removing 1 server changes $N$, remapping $\frac{N-1}{N}$ (nearly $100\%$) of all keys/sessions.

#### C. Consistent Hashing (with Virtual Nodes)
* **Mechanism:** Maps both servers and request keys onto a $32$-bit or $64$-bit hash ring $[0, 2^{32}-1]$. A key routes clockwise to the nearest server node. **Virtual Nodes (vNodes)** place $K$ replicas of each physical server onto the ring to prevent uneven partition arcs.
* **Time Complexity:** $O(\log(N \cdot K))$ using binary search over a sorted array/tree of ring positions.
* **Pros:** Adding/removing a node only remaps $\frac{1}{N}$ of total keys. Essential for stateful routing.
* **Cons:** Requires memory to store the hash ring; uneven load if vNode count $K$ is too small (typically $K \in [100, 256]$).
* **Real-World Use Case:** Distributed caches (Memcached, Redis Cluster), Dynamo-style storage engines, stateful WebSocket gateways.

---

### 2.2 Dynamic Algorithms

#### A. Least Connections & Weighted Least Connections
* **Mechanism:** Routes new requests to the server with the fewest active concurrent TCP/HTTP connections. Weighted version selects $\min\left(\frac{\text{Active\_Connections}_i}{\text{Weight}_i}\right)$.
* **Time Complexity:** $O(\log N)$ using a min-heap, or $O(N)$ linear scan for small pools.
* **Pros:** Adapts naturally to variable request processing times (long-lived requests keep connection count elevated, shielding that node).
* **Cons:**
    * **Herd Behavior:** When a fresh server joins with $0$ connections, all load balancers immediately flood it simultaneously before its connection count updates.
    * Requires shared state or local tracking across LB instances.

#### B. Power of Two Random Choices ($P2C$)
* **Mechanism:** Instead of scanning all $N$ servers (expensive and prone to herd effects), the LB randomly picks **two** servers ($S_1, S_2$), compares their active load (connections or latency), and routes to the better one.
* **Mathematical Guarantee (Mitzenmacher's Theorem):** Reduces maximum queue length from $\Theta\left(\frac{\ln N}{\ln \ln N}\right)$ (pure random) down to $\Theta(\ln \ln N)$—an exponential improvement with $O(1)$ complexity and zero global coordination.
* **Pros:** $O(1)$ time; completely eliminates herd behavior across distributed, stateless LB fleets (like Envoy); requires no cross-LB state synchronization.
* **Cons:** Slightly sub-optimal compared to global Least Connections under low-concurrency bursts.
* **Real-World Use Case:** **NGINX**, **Envoy Proxy**, **Linkerd**, and hyperscale microservice meshes.

#### C. Least Response Time / Peak EWMA (Exponentially Weighted Moving Average)
* **Mechanism:** Combines active connections with historical latency using an exponential decay factor to penalize slow servers immediately while allowing rapid recovery.
  $$\text{EWMA}_t = \alpha \cdot \text{Latency}_{\text{current}} + (1 - \alpha) \cdot \text{EWMA}_{t-1}$$
  $$\text{Score}_i = \text{EWMA}_i \times (\text{Active\_Connections}_i + 1)$$
* **Pros:** Best-in-class tail latency ($P_{99}$) protection. Detects garbage collection (GC) pauses, noisy neighbors, and thermal throttling within milliseconds.
* **Cons:** Complex tuning of decay window $\tau$; can oscillate if timeouts aren't paired with circuit breakers.
* **Real-World Use Case:** **Twitter/Finagle**, **Cloudflare**, **Envoy** (`least_request` with latency awareness).

---

## 3. Critical Design Choices & Interview Answers

In a system design interview, you must explicitly justify **why** you chose a specific architecture over alternatives.

### Choice 1: Layer 4 (Transport) vs. Layer 7 (Application) Load Balancing
* **The Decision:** Use a **two-tier hybrid** (L4 in front of L7) for large-scale internet traffic; use **L4 alone** for ultra-low-latency internal TCP/UDP streams; use **L7** when routing requires HTTP inspection.
* **Why:**
    * **L4 (e.g., AWS NLB, IPVS, Google Maglev)** operates on `(SrcIP, SrcPort, DstIP, DstPort)`. Using **Direct Server Return (DSR)**, response packets bypass the LB entirely, sending heavy payloads (video/files) straight from backend to client.
    * **L7 (e.g., Envoy, AWS ALB, HAProxy)** terminates TCP and TLS, enabling HTTP header routing, JWT auth, WAF inspection, and gRPC multiplexing (HTTP/2 connection coalescing).

### Choice 2: Stateful vs. Stateless Load Balancers
* **The Decision:** Always design **Stateless Load Balancers** backed by distributed consensus/consistent hashing (like Google Maglev) rather than shared-memory stateful LBs.
* **Why:** If an LB node crashes, stateful connection tables are lost, severing millions of active TCP connections. Stateless LBs use consistent hashing on the 5-tuple so any surviving LB node routes packets of an existing TCP flow to the exact same backend server.

### Choice 3: Load Shedding & Rate Limiting Strategy (At the LB)
* **The Decision:** Implement **Token Bucket** at the edge L7 LB for per-user/API-key fairness, paired with **Adaptive Concurrency Limiting (Little's Law / Vegas)** at the backend ingress.
* **Why:** Static rate limits fail when backend capacity fluctuates (e.g., DB slowdown). Adaptive concurrency dynamically shrinks the inflight request window when latency rises above baseline.

---

## 4. Numerical Capacity & Sizing Calculations

Interviewers test whether you can back architectural choices with back-of-the-envelope math.

### 4.1 Throughput, Bandwidth & TLS Handshake Math
**Scenario:** Design an L7 LB tier for a platform handling **$100,000\text{ RPS}$** peak traffic.
* Average HTTP Request size: $2\text{ KB}$
* Average HTTP Response size: $18\text{ KB}$
* Total payload per request: $20\text{ KB}$

1. **Network Bandwidth Calculation:**
   $$\text{Bandwidth} = 100,000\text{ req/s} \times 20\text{ KB} = 2,000,000\text{ KB/s} = 2\text{ GB/s} = 16\text{ Gbps}$$
   *Design Impact:* A single $10\text{ Gbps}$ NIC will saturate and drop packets. You need at least **3–4 LB nodes** with $10\text{ Gbps}$ NICs (targeting $\le 50\%$ utilization for burst headroom) or $25\text{ Gbps}$ NICs.

2. **CPU Sizing for TLS Termination:**
    * Modern ECDHE-RSA/ECDSA TLS 1.3 handshake costs roughly $\approx 0.5\text{ ms}$ to $1.0\text{ ms}$ of single-core CPU time.
    * Assume $10\%$ of requests establish new TLS connections ($10,000\text{ handshakes/sec}$) and $90\%$ reuse keep-alive sessions.
      $$\text{CPU Cores for TLS} = 10,000\text{ handshakes/s} \times 0.001\text{ s/handshake} = 10\text{ full CPU cores}$$
    * Adding HTTP parsing, header routing, and symmetric AES-GCM encryption ($\approx 15\text{ cores}$ for $16\text{ Gbps}$), you need **~32 vCPUs** aggregate across the LB fleet.

### 4.2 Connection Concurrency via Little's Law
**Formula:** $L = \lambda \times W$
* $L$: Average concurrent active connections
* $\lambda$: Arrival rate ($100,000\text{ RPS}$)
* $W$: Average response latency ($50\text{ ms} = 0.05\text{ s}$)

$$L = 100,000 \times 0.05 = 5,000\text{ concurrent active requests}$$

* **Ephemeral Port Exhaustion Check:** Each TCP connection from an LB to a backend consumes 1 ephemeral port (default Linux range: `32768–60999` $\approx 28,232$ ports per `(LB_IP, Backend_IP, Backend_Port)` tuple).
* With $5,000$ concurrent connections spread across $50$ backend servers, each LB-to-Backend pair only uses $\approx 100$ ports—well below the $28,232$ limit.
* *Warning:* If latency spikes from $50\text{ ms}$ to $2\text{ seconds}$ during a DB outage, $L$ jumps to $100,000 \times 2 = 200,000$ connections—causing port exhaustion unless timeouts and circuit breakers trip first!

### 4.3 Consistent Hashing Virtual Node Math
* With $N = 10$ cache servers and $K = 1$ virtual node per server, standard deviation of key distribution is $\sigma \approx \frac{1}{\sqrt{K}} = 100\%$ (one server might get $3\times$ average traffic).
* Increasing to $K = 100$ virtual nodes per physical server reduces standard deviation to:
  $$\sigma \approx \frac{1}{\sqrt{100}} = 10\%$$
* Memory footprint for $10 \times 100 = 1,000$ entries (8-byte hash + 4-byte node ID) = **$12\text{ KB}$**—easily fitting inside L1 CPU cache!

---

## 5. Resiliency, Latency Optimization & Throttling

### 5.1 Health Checks: Active vs. Passive
* **Active Health Checks:** LB periodically pings `/healthz` every $T$ seconds (e.g., $T = 5\text{s}$, failure threshold = 3).
    * *Trap:* If `/healthz` queries the database and the DB goes down, every backend fails its health check simultaneously, causing the LB to drop **all** servers from rotation (Cascading Total Outage).
    * *Fix:* `/healthz` should only verify process liveness; use **Passive Health Checks** (Outlier Detection) for downstream failures.
* **Passive Health Checks (Outlier Detection):** LB monitors live traffic status codes (`502`, `503`, `504`) and timeouts. If a node exceeds $5\%$ error rate over 10 seconds, it is ejected from the pool for an exponentially increasing quarantine period ($30\text{s} \rightarrow 60\text{s} \rightarrow 120\text{s}$).

### 5.2 Throttling & Load Shedding Patterns
1. **Connection Draining (Graceful Shutdown):**
    * Before deploying new code or scaling down, LB stops sending *new* requests to the node while allowing inflight requests up to `drain_timeout` (e.g., $30\text{s}$) to complete.
2. **Retry Storms & Retry Budgets:**
    * If 3 microservices are chained ($A \rightarrow B \rightarrow C$) and each retries $3\times$ on failure, a single user request amplifies into $3 \times 3 \times 3 = 27\text{ requests}$ at Service C, turning a minor hiccup into a self-inflicted DDoS.
    * **Solution:** Enforce a **Retry Budget** at the LB/mesh layer: allow retries only if retry traffic is $< 10\%$ of total active requests, and always use **Exponential Backoff with Full Jitter**:
      $$\text{Sleep} = \text{random}\left(0, \min(\text{Cap}, \text{Base} \times 2^{\text{attempt}})\right)$$
3. **Request Hedging (Tail Latency Reduction):**
    * If a request hasn't completed by the $P_{95}$ latency mark (e.g., $40\text{ms}$), the LB dispatches a duplicate request to a second server and returns whichever responds first (canceling the slower one). Cuts $P_{99.9}$ latency by $>50\%$ at the cost of only $\sim 5\%$ extra compute.

---

## 6. Comprehensive Trade-Off Matrix

| Algorithm | Time Complexity | State Required | Best Use Case | Primary Failure Mode |
| :--- | :--- | :--- | :--- | :--- |
| **Round Robin** | $O(1)$ | None (Counter) | Uniform, stateless tasks | Heterogeneous request costs cause queue buildup |
| **Weighted RR** | $O(1)$ | Static Weights | Mixed hardware generations | Blind to runtime CPU/GC degradation |
| **Least Connections** | $O(\log N)$ | Connection Counts | Long-lived HTTP/DB streams | Herd effect on newly added cold nodes |
| **Power of Two ($P2C$)** | $O(1)$ | Local node counts | Distributed L7 meshes (Envoy) | Slightly sub-optimal at very low QPS |
| **Peak EWMA** | $O(1)$ w/ $P2C$ | Latency moving avg | Strict $P_{99}$ latency SLAs | Needs careful decay tuning to prevent oscillation |
| **Consistent Hashing** | $O(\log(N \cdot K))$ | Hash Ring ($K$ vNodes) | Distributed caches, stateful sessions | Hot keys ("celebrity problem") still overload 1 shard |

---

## 7. Real-World Production Architectures

1. **Google Maglev (L4 Distributed Load Balancer):**
    * Uses **Consistent Hashing with a fixed-size lookup table** ($M = 65,537$, a prime number) generated via permutation arrays so every backend receives an almost identical number of slots ($\pm 1$ slot).
    * Eliminates shared connection state across Maglev routers while guaranteeing minimal disruption when backend pools resize.
2. **Netflix Zuul / Envoy Edge Architecture:**
    * Uses **Adaptive Concurrency Limits** inspired by TCP Vegas congestion control. Instead of static thread pools, the LB continuously probes minimum latency ($\text{RTT}_{\text{min}}$) and shrinks concurrent inflight limits whenever queue wait times rise.
3. **Cloudflare Anycast + Unimog (L4/L7):**
    * Announces the same IP prefix from $300+$ global edge cities via **BGP Anycast**.
    * Within each data center, **Unimog** (an eBPF/XDP-based L4 LB) uses **Power of Two Choices** combined with real-time server CPU/memory telemetry to balance load across heterogeneous servers without packet encapsulation overhead.