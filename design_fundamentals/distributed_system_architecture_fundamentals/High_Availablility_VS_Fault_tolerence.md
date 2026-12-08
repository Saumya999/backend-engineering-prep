# High Availability (HA) & Fault Tolerance (FT)

## 1. Core Definitions & Foundational Metrics

In distributed systems, failures are not exceptions; they are the norm. Understanding the distinction between High Availability and Fault Tolerance is the first critical step in any system design interview.

*   **High Availability (HA):** The ability of a system to remain operational and accessible for a high percentage of time over a given period. HA systems minimize downtime through redundancy and failover mechanisms, though brief interruptions (seconds to minutes) may occur during recovery.
*   **Fault Tolerance (FT):** The ability of a system to continue operating uninterrupted *without any loss of data or state* even when one or more of its components fail. FT requires zero downtime and instantaneous failover.
*   **Resiliency:** The ability of a system to recover gracefully from failures and return to its normal operating state.
*   **Robustness:** The ability of a system to cope with erroneous inputs, unexpected traffic spikes, and environmental anomalies without crashing.

### The Mathematics of Availability ("The Nines")

Availability is mathematically expressed as:
$$\text{Availability} = \frac{\text{MTTF}}{\text{MTTF} + \text{MTTR}}$$

*   **MTTF (Mean Time To Failure):** Average time a component operates before failing.
*   **MTTR (Mean Time To Recovery):** Average time taken to detect, diagnose, and fix a failed component.
*   **MTBF (Mean Time Between Failures):** $\text{MTTF} + \text{MTTR}$ (for repairable systems).

| Availability % | Downtime per Year | Downtime per Month | Downtime per Week | System Tier |
| :--- | :--- | :--- | :--- | :--- |
| **99%** (Two 9s) | 3.65 days | 7.31 hours | 1.68 hours | Internal tools, batch jobs |
| **99.9%** (Three 9s) | 8.77 hours | 43.83 minutes | 10.08 minutes | Standard web apps, e-commerce |
| **99.95%** | 4.38 hours | 21.92 minutes | 5.04 minutes | Enterprise SaaS |
| **99.99%** (Four 9s) | 52.60 minutes | 4.38 minutes | 1.01 minutes | Mission-critical APIs, fintech |
| **99.999%** (Five 9s) | 5.26 minutes | 26.30 seconds | 6.05 seconds | Telecom, core banking, healthcare |

### Composite Availability Calculations

In an interview, you must calculate the end-to-end availability of your architecture.

#### 1. Components in Series (Sequential Dependencies)
If Service A depends on Service B, and Service B depends on Database C, the total availability is the **product** of their individual availabilities.
$$A_{\text{total}} = A_1 \times A_2 \times \dots \times A_n$$

*   **Example:** An API Gateway ($99.99\%$) calls an Auth Service ($99.9\%$) which queries a Primary DB ($99.9\%$).
    $$A_{\text{total}} = 0.9999 \times 0.999 \times 0.999 = 0.9979 \text{ (or } 99.79\% \text{)}$$
    *Takeaway:* Adding sequential microservices degrades overall system availability!

#### 2. Components in Parallel (Redundancy)
If you deploy $N$ redundant instances of a component where only 1 needs to survive for the system to work, the total availability is $1$ minus the probability that **all** components fail simultaneously.
$$A_{\text{total}} = 1 - (1 - A)^N$$

*   **Example:** A single server has an availability of $99\%$ ($0.99$). What happens if we put 3 of them behind a load balancer?
    $$A_{\text{total}} = 1 - (1 - 0.99)^3 = 1 - (0.01)^3 = 1 - 0.000001 = 0.999999 \text{ (Six 9s!)}$$
    *Note:* This assumes failures are statistically independent (e.g., placed in different Availability Zones).

---

## 2. Architecture Diagram: Multi-Region Active-Active HA/FT System

```
                                   [ Global DNS (Route53 / Cloudflare) ]
                                    (Geo-Routing + Health Checks + Anycast)
                                                      |
                        +-----------------------------+-----------------------------+
                        | (50% Traffic)                                             | (50% Traffic)
                        v                                                           v
          [ Region A: US-East (Primary) ]                             [ Region B: EU-West (Primary) ]
                        |                                                           |
                        v                                                           v
        [ L4/L7 Load Balancer (HA Pair) ]                           [ L4/L7 Load Balancer (HA Pair) ]
          (Rate Limiting / Token Bucket)                              (Rate Limiting / Token Bucket)
                        |                                                           |
         +--------------+--------------+                             +--------------+--------------+
         |                             |                             |                             |
         v                             v                             v                             v
   [ App Node 1 ]                [ App Node 2 ]                [ App Node 3 ]                [ App Node 4 ]
   (AZ-1, Stateless)             (AZ-2, Stateless)             (AZ-1, Stateless)             (AZ-2, Stateless)
   - Circuit Breaker             - Circuit Breaker             - Circuit Breaker             - Circuit Breaker
   - Bulkhead Pattern            - Bulkhead Pattern            - Bulkhead Pattern            - Bulkhead Pattern
         |                             |                             |                             |
         +--------------+--------------+                             +--------------+--------------+
                        |                                                           |
                        v                                                           v
         [ Distributed Cache (Redis) ]                               [ Distributed Cache (Redis) ]
          (Cluster Mode + Replicas)                                   (Cluster Mode + Replicas)
                        |                                                           |
                        v                                                           v
    [ Distributed SQL / NoSQL (Quorum) ] <===== Async/Sync Replication =====> [ Distributed SQL / NoSQL (Quorum) ]
    (Node 1: AZ-1, Node 2: AZ-2, Node 3: AZ-3)                                (Node 1: AZ-1, Node 2: AZ-2, Node 3: AZ-3)
                        |                                                           |
                        +------------------------> [ Dead Letter Queue (Kafka) ] <--+
                                                    (For Failed Async Writes)
```

---

## 3. Critical Architectural Choices & Trade-offs

During a system design interview, you must make decisive trade-offs and justify them mathematically and architecturally.

### Choice 1: Replication Topology (Active-Passive vs. Active-Active)

*   **The Decision:** For a global payment ledger, choose **Active-Passive (Multi-AZ) with Synchronous Replication** locally, and **Active-Passive (Cross-Region) with Asynchronous Replication** for Disaster Recovery (DR). For a social media feed, choose **Active-Active (Multi-Region)**.

| Approach | How it Works | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Active-Passive** | Primary handles all writes. Standby stays warm/hot and takes over upon failure via heartbeat timeout. | • Zero write conflicts.<br>• Simpler consistency model.<br>• Lower infrastructure cost (standby can be smaller). | • Underutilized hardware.<br>• Failover causes brief downtime (RTO > 0).<br>• Primary can become a bottleneck. |
| **Active-Active** | All nodes/regions accept reads and writes simultaneously. Data is synced bi-directionally. | • Maximum throughput.<br>• Near-zero RTO (instant failover).<br>• Low latency for global users. | • Write conflicts (requires Last-Write-Wins, Vector Clocks, or CRDTs).<br>• Complex distributed transactions.<br>• High operational overhead. |

### Choice 2: Consistency vs. Availability (CAP & PACELC Theorems)

*   **The Decision:** Network partitions ($P$) are inevitable in distributed systems. You must choose between Consistency ($C$) and Availability ($A$) during a partition, and between Latency ($L$) and Consistency ($C$) during normal operation (PACELC).
    *   *Banking / Inventory:* Choose **CP / PC** (Reject requests if quorum cannot be reached).
    *   *Shopping Cart / User Profiles:* Choose **AP / EL** (Accept writes locally, resolve conflicts asynchronously).

#### Quorum Math Calculation
To guarantee strong consistency in a replicated database with $N$ replicas, you must configure Read Quorum ($R$) and Write Quorum ($W$) such that:
$$R + W > N$$

*   **Example ($N = 3$):**
    *   **Balanced ($W = 2, R = 2$):** $2 + 2 > 3$. Can tolerate $1$ node failure for both reads and writes.
    *   **Write-Heavy ($W = 1, R = 3$):** Fast writes, slow reads. Tolerates $2$ node failures for writes, $0$ for reads.
    *   **Read-Heavy ($W = 3, R = 1$):** Fast reads, slow writes. Tolerates $0$ node failures for writes, $2$ for reads.

### Choice 3: Disaster Recovery Metrics (RPO vs. RTO)

*   **RPO (Recovery Point Objective):** Maximum acceptable amount of data loss measured in time (e.g., "We can lose at most 5 minutes of data"). Dictates **backup/replication frequency**.
*   **RTO (Recovery Time Objective):** Maximum acceptable downtime after a disaster (e.g., "System must be back online within 10 minutes"). Dictates **failover automation**.

| DR Strategy | RPO | RTO | Cost | Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| **Backup & Restore** | Hours | Hours - Days | `$` | Nightly snapshots to S3/Blob storage. |
| **Pilot Light** | Minutes | 10s of Minutes | `$$` | Core DB replicates continuously; app servers are off and spun up on disaster. |
| **Warm Standby** | Seconds | Minutes | `$$$` | Scaled-down version of full stack runs continuously; auto-scales on failover. |
| **Multi-Site Active-Active** | Zero | Zero (Milliseconds) | `$$$$` | Full capacity running in multiple regions simultaneously. |

---

## 4. Resiliency, Robustness, Throttling & Latency Control

A fault-tolerant system must protect itself from cascading failures caused by traffic spikes, slow downstream dependencies, and noisy neighbors.

### 1. Throttling & Rate Limiting Algorithms

*   **Token Bucket (Chosen for API Gateways):**
    *   *Mechanism:* A bucket holds $B$ tokens, refilling at rate $r$ tokens/sec. Each request consumes 1 token.
    *   *Pros:* Allows controlled bursts of traffic (up to $B$); memory efficient ($O(1)$ space per user).
    *   *Cons:* Tuning bucket size and refill rate requires empirical testing.
*   **Leaky Bucket (Chosen for Background Workers/Traffic Shaping):**
    *   *Mechanism:* Requests enter a FIFO queue of size $Q$ and are processed at a constant rate $r$.
    *   *Pros:* Smooths out bursty traffic into a predictable, steady stream for fragile downstream databases.
    *   *Cons:* Bursts cause queue overflow and dropped requests; older requests suffer high tail latency.
*   **Sliding Window Log/Counter:**
    *   *Pros:* Prevents the "boundary spike" issue of Fixed Window counters (where $2\times$ limit can pass at the minute mark).
    *   *Cons:* Higher memory footprint (Log) or slight approximation error (Counter).

### 2. Resiliency Patterns

*   **Circuit Breaker:**
    *   *States:* **Closed** (normal traffic) $\rightarrow$ **Open** (failure threshold exceeded; fail fast without calling downstream) $\rightarrow$ **Half-Open** (allow test requests after cooldown; reset if successful).
    *   *Why it matters:* Prevents thread-pool exhaustion when a downstream service hangs.
*   **Bulkhead Pattern:**
    *   *Mechanism:* Isolate resources (thread pools, connection pools, CPU/memory) per downstream dependency or tenant.
    *   *Why it matters:* If the "Recommendations Service" hangs and consumes all its 20 allocated threads, the "Checkout Service" (with its own 50 threads) remains completely unaffected.
*   **Retries with Exponential Backoff & Jitter:**
    *   *Formula:* $\text{Wait Time} = \min(\text{Max\_Backoff}, \text{Base} \times 2^{\text{attempt}}) + \text{Random\_Jitter}$
    *   *Why Jitter is critical:* Without jitter, all failed clients retry at the exact same millisecond ($2\text{s}, 4\text{s}, 8\text{s}$), creating a **Thundering Herd** that keeps the recovering service dead.
*   **Load Shedding:**
    *   *Mechanism:* When CPU > $85\%$ or queue wait time > $200\text{ms}$, intentionally drop low-priority requests (e.g., analytics, background sync) using HTTP `503 Service Unavailable` to preserve capacity for critical requests (e.g., checkout).

### 3. Latency & Tail Latency Optimization

*   **Tail Latency (p99, p99.9):** Average latency hides system degradation. In a microservices architecture where 1 user request fans out to 20 internal services, if each service has a $1\%$ chance of being slow (p99), the probability that the user experiences a slow response is:
    $$P(\text{slow}) = 1 - (0.99)^{20} \approx 18.2\%$$
*   **Mitigation Techniques:**
    *   **Request Hedging:** If a read request takes longer than the p95 latency (e.g., $15\text{ms}$), send the exact same request to a secondary replica and take whichever responds first. (Costs ~5% extra load, drastically slashes p99 latency).
    *   **Timeouts Everywhere:** Never make an unbounded network call. Set aggressive timeouts based on downstream SLAs.

---

## 5. Deep-Dive Numerical Calculations for Interviews

Use these back-of-the-envelope calculations to size your fault-tolerant infrastructure.

### Calculation 1: Connection Pool & Thread Sizing (Little's Law)
$$L = \lambda \times W$$
*   $L$: Number of concurrent requests (Threads/Connections needed).
*   $\lambda$: Arrival rate (Requests per second).
*   $W$: Average latency (Response time in seconds).

**Scenario:** An API receives $\lambda = 2,000\text{ RPS}$. Average latency $W = 50\text{ms}$ ($0.05\text{s}$).
*   **Normal load:** $L = 2,000 \times 0.05 = 100$ concurrent threads needed.
*   **Degraded load (Downstream DB slows down to $W = 500\text{ms}$):**
    $$L = 2,000 \times 0.5 = 1,000 \text{ concurrent threads needed!}$$
*   *Interview Insight:* If your server max thread pool is $200$, a $10\times$ latency spike causes $800\text{ RPS}$ to queue or fail immediately. This proves why **Timeouts** and **Circuit Breakers** are mandatory.

### Calculation 2: Failover Capacity Planning ($N + 1$ vs. $N + 2$)
**Scenario:** Peak traffic is $100,000\text{ RPS}$. Each stateless app server can safely handle $10,000\text{ RPS}$ at $70\%$ CPU utilization.
*   **Baseline ($N$):** $\frac{100,000}{10,000} = 10$ servers.
*   **Multi-AZ Requirement (3 AZs):** If 1 entire AZ goes down, the remaining 2 AZs must handle $100\%$ of the load ($50,000\text{ RPS}$ per AZ) without exceeding $80\%$ CPU.
*   **Calculation:** Each surviving AZ needs at least $5$ servers ($5 \times 10,000 = 50,000\text{ RPS}$).
*   **Total Provisioned:** Deploy **$5$ servers per AZ $\times 3$ AZs $= 15$ servers total** ($50\%$ over-provisioning for zero-degradation AZ failover).

### Calculation 3: Rate Limiter Memory Footprint
**Scenario:** Rate limit $10\text{ million}$ active users using a Token Bucket in Redis.
*   Each user key (`user_id`: 8 bytes) stores `tokens` (4 bytes) + `last_refill_timestamp` (8 bytes) + Redis hash overhead (~50 bytes) $\approx 70\text{ bytes}$.
*   **Total Memory:** $10,000,000 \times 70\text{ bytes} = 700\text{ MB}$.
*   *Interview Insight:* $700\text{ MB}$ easily fits in a single Redis instance's RAM, though you should shard across a 3-node Redis cluster for High Availability!

---

## 6. Real-World Case Studies

### 1. Netflix: Chaos Engineering & Regional Evacuation
*   **Challenge:** Hosting on AWS means dealing with occasional EC2 instance terminations and full AWS Region outages.
*   **Solution:**
    *   **Chaos Monkey / Chaos Kong:** Continuously terminates production instances and simulates entire AWS region failures during business hours to force engineers to build resilient services.
    *   **Zuul & Hystrix (Resilience4j):** Implements adaptive load shedding, concurrency limits, and circuit breakers at the edge.
    *   **Regional Evacuation:** Using DNS (Route53) and UltraDNS, Netflix can evacuate traffic from a failing AWS region (e.g., `us-east-1`) to healthy regions (`us-west-2`, `eu-west-1`) in under **6 minutes** using pre-provisioned buffer capacity and stateless microservices.

### 2. Amazon DynamoDB: Sloppy Quorums & Hinted Handoff
*   **Challenge:** Amazon's shopping cart must *always* be writable ("Always-On" availability), even during network partitions or multi-node failures.
*   **Solution:**
    *   **Consistent Hashing:** Distributes data across a ring of nodes.
    *   **Sloppy Quorum:** If the designated primary nodes for a key are unreachable, DynamoDB writes the data to healthy temporary nodes elsewhere in the ring rather than rejecting the write.
    *   **Hinted Handoff:** The temporary node stores a "hint" in metadata and pushes the data back to the original primary node once it recovers.
    *   **Read Repair & Merkle Trees:** Background anti-entropy processes use Merkle trees to rapidly detect and synchronize divergent replicas without transferring entire datasets.

### 3. Cloudflare: Anycast & Unmetered DDoS Mitigation
*   **Challenge:** Absorbing massive Layer 3/4/7 DDoS attacks (tens of millions of RPS) without dropping legitimate user traffic or introducing latency.
*   **Solution:**
    *   **BGP Anycast:** Announces the exact same IP address range from 300+ data centers globally. Border Gateway Protocol (BGP) automatically routes traffic to the topologically nearest data center. If a data center fails or is overwhelmed, BGP withdraws the route and traffic seamlessly shifts to the next closest location within seconds.
    *   **Local Mitigation:** Every single server runs the full stack (WAF, Rate Limiter, Load Balancer) locally, avoiding centralized bottlenecks.

---

## 7. Interview Cheat Sheet: Step-by-Step Checklist

When asked to make your design "Highly Available and Fault Tolerant" in the last 10 minutes of an interview, walk through this exact checklist:

1.  **Eliminate Single Points of Failure (SPOFs):**
    *   DNS $\rightarrow$ Multi-provider / Health-checked.
    *   Load Balancers $\rightarrow$ Active-Passive L4 (keepalived/VRRP) + Auto-scaling L7.
    *   App Servers $\rightarrow$ Stateless, deployed across $\ge 3$ Availability Zones.
    *   Databases $\rightarrow$ Primary-Replica with automated failover (e.g., Patroni/Raft) or Multi-leader distributed DB.
2.  **Protect the Edges:**
    *   Add Token Bucket rate limiting at the API Gateway (per user/IP/tenant).
    *   Implement Load Shedding based on CPU/Queue depth.
3.  **Isolate Internal Failures:**
    *   Wrap all synchronous inter-service calls in **Timeouts + Circuit Breakers + Bulkheads**.
    *   Replace non-critical synchronous calls with **Asynchronous Message Queues (Kafka/SQS)** + **Dead Letter Queues (DLQ)** for replayability.
4.  **Handle Data & State:**
    *   Ensure all write APIs accept an **`Idempotency-Key`** (UUID) so client retries don't duplicate payments/orders.
    *   State your **RPO/RTO** targets and match them to your backup/replication strategy.
5.  **Observability:**
    *   Mention distributed tracing (OpenTelemetry), RED metrics (**R**ate, **E**rrors, **D**uration), and automated alerting on p99 latency spikes.