# Strong Consistency vs. Eventual Consistency

---

## 1. Core Concepts & Theoretical Foundations

### 1.1 Definitions
* **Strong Consistency (Linearizability):** Once a write completes, *any* subsequent read from *any* node in the distributed system returns that most recent write (or an error/timeout). The system behaves as if there is only a single copy of the data and all operations execute atomically in real-time order.
* **Eventual Consistency:** If no new updates are made to a given data item, eventually all accesses to that item will return the last updated value. Between the write and convergence, nodes may return stale data.

### 1.2 The Consistency Spectrum (Weakest to Strongest)
1. **Eventual Consistency:** Guarantees convergence over time; no ordering guarantees.
2. **Causal Consistency:** Operations that are causally related must be seen by every node in the same order. Concurrent (unrelated) operations may be seen in different orders.
3. **Read-Your-Writes (Session Consistency):** A user always sees their own updates immediately, even if other users see stale data.
4. **Monotonic Reads:** If a user reads value $V_2$, any subsequent read by that user will never return an older value $V_1$.
5. **Sequential Consistency:** All nodes see the same order of operations, though that order does not necessarily match real-time wall-clock order.
6. **Linearizability (Strong Consistency):** All operations appear to execute atomically at a single point in time between their invocation and completion.

### 1.3 CAP & PACELC Theorems
* **CAP Theorem:** In the presence of a **Network Partition (P)**, a distributed system must choose between **Consistency (C)** (rejecting requests to avoid stale data) and **Availability (A)** (serving potentially stale data).
* **PACELC Theorem (The Modern Interview Standard):**
    * **If there is a Partition (P):** Choose between **A** and **C**.
    * **Else (E) — Normal Operation:** Choose between **Latency (L)** and **Consistency (C)**.
    * *Takeaway:* Even when the network is healthy, strong consistency imposes a **latency penalty** due to cross-node coordination.

---

## 2. Architecture Diagrams

### 2.1 Strong Consistency Architecture (Synchronous Quorum / Raft)
```
Client                      Leader Node                 Follower 1                 Follower 2
  |                              |                           |                          |
  |--- 1. Write (X = 5) -------->|                           |                          |
  |                              |--- 2. Replicate (X=5) --->|                          |
  |                              |--- 2. Replicate (X=5) ------------------------------>|
  |                              |                           |                          |
  |                              |<-- 3. ACK ----------------|                          |
  |                              |    (Quorum Reached: 2/3)  |                          |
  |                              |                           |--- (Slow/Delayed ACK) -->|
  |<-- 4. Write Success ---------|                           |                          |
  |                              |                           |                          |
  |--- 5. Read (X) ------------->| (or Quorum Read)          |                          |
  |<-- 6. Return X = 5 ----------|                           |                          |
```

### 2.2 Eventual Consistency Architecture (Asynchronous Replication + Anti-Entropy)
```
Client A                    Primary / Coordinator           Replica 1                 Replica 2
  |                                |                            |                         |
  |--- 1. Write (X = 5) ---------->|                            |                         |
  |<-- 2. Write Success (Fast) ----|                            |                         |
  |                                |--- 3. Async Replicate ---->|                         |
  |                                |--- 3. Async Replicate ------------------------------>|
  |                                |                            |                         |
Client B                           |                            |                         |
  |--- 4. Read (X) -------------------------------------------->|                         |
  |<-- 5. Return X = 4 (STALE) ---------------------------------|                         |
  |                                |                            |                         |
  |                                |      [Background Anti-Entropy / Read Repair]         |
  |                                |                            |<=== Sync (X = 5) ======>|
```

---

## 3. Numerical Calculations & Quantitative Design Choices

In system design interviews, justifying consistency choices requires back-of-the-envelope math.

### 3.1 Quorum Math (Dynamo-Style Systems)
Let:
* $N$ = Total replication factor (number of nodes storing a copy)
* $W$ = Number of nodes that must acknowledge a write before it succeeds
* $R$ = Number of nodes queried during a read operation

**Strong Consistency Formula:**
$$R + W > N$$
*Because the read set and write set must overlap by at least $1$ node, at least one node in the read quorum holds the latest write.*

**Configuration Trade-offs for $N = 3$:**

| Configuration ($N, W, R$) | Overlap ($R+W > N$) | Consistency | Write Latency | Read Latency | Fault Tolerance |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **$N=3, W=2, R=2$** | $2 + 2 > 3$ (Yes) | **Strong** | Medium (2nd fastest node) | Medium (2nd fastest node) | Tolerates $1$ node failure for R & W |
| **$N=3, W=3, R=1$** | $1 + 3 > 3$ (Yes) | **Strong** | High (Slowest node) | Very Low (1 node) | Tolerates $0$ node failures for W |
| **$N=3, W=1, R=3$** | $3 + 1 > 3$ (Yes) | **Strong** | Very Low (1 node) | High (Slowest node) | Tolerates $0$ node failures for R |
| **$N=3, W=1, R=1$** | $1 + 1 \ngtr 3$ (No) | **Eventual** | Very Low | Very Low | Tolerates $2$ node failures |

> **Interview Edge Case:** Even with $R + W > N$, sloppy quorums or network partitions during leader election can still cause temporary stale reads unless paired with consensus (Raft/Paxos) or read-repair + monotonic read tokens.

### 3.2 Latency Math (Cross-Region Round-Trip Time)
Assume speed of light in fiber $\approx 200,000\text{ km/s}$ ($200\text{ km/ms}$).
* **US-East (Virginia) to US-West (Oregon):** $\approx 4,000\text{ km}$ one-way.
    * Physical minimum RTT = $\frac{8,000\text{ km}}{200\text{ km/ms}} = 40\text{ ms}$.
    * Real-world network routing + TLS overhead $\approx 65\text{--}75\text{ ms}$.
* **US-East to Europe (Frankfurt):** $\approx 6,500\text{ km}$ one-way $\rightarrow$ Real-world RTT $\approx 85\text{--}95\text{ ms}$.
* **US-East to Asia (Tokyo):** $\approx 11,000\text{ km}$ one-way $\rightarrow$ Real-world RTT $\approx 160\text{--}180\text{ ms}$.

**Impact on Write Throughput per Connection:**
* **Eventual Consistency (Local Write):** Local AZ RTT $\approx 1\text{ ms}$. One thread handles $\frac{1000\text{ ms}}{1\text{ ms}} = 1,000\text{ writes/sec}$.
* **Strong Consistency (Multi-Region Quorum: US-East + EU + US-West):** Quorum requires the 2nd fastest region (EU at $90\text{ ms}$). One thread handles $\frac{1000\text{ ms}}{90\text{ ms}} \approx 11.1\text{ writes/sec}$ (**90x reduction in single-thread throughput**).

### 3.3 Replication Lag & Stale Read Window Calculation
Suppose a primary database processes $W_{rate} = 10,000\text{ writes/sec}$, and async replication lag is $T_{lag} = 50\text{ ms}$.
* **In-flight un-replicated writes:**
  $$\text{Unreplicated Writes} = 10,000\text{ writes/sec} \times 0.05\text{ s} = 500\text{ writes}$$
* **Stale Read Probability:** If reads are distributed uniformly across $1$ primary and $4$ read replicas ($5$ nodes total), and a read occurs within $50\text{ ms}$ of a write:
  $$P(\text{Stale Read}) = \frac{4\text{ replicas}}{5\text{ total nodes}} = 80\%$$

### 3.4 Availability Math (Serial vs. Parallel Dependencies)
Suppose each node has an availability of $A_{node} = 99.9\%$ ($0.999$).
* **Strong Consistency ($W=3, N=3$ — All nodes required):**
  $$A_{system} = 0.999^3 = 99.70\% \quad (\approx 26.2\text{ hours downtime/year})$$
* **Quorum Consistency ($W=2, N=3$ — At least 2 of 3 nodes required):**
  $$A_{system} = \binom{3}{2}(0.999)^2(0.001) + \binom{3}{3}(0.999)^3 = 99.9997\% \quad (\approx 1.5\text{ minutes downtime/year})$$
* **Eventual Consistency ($W=1, N=3$ — At least 1 of 3 nodes required):**
  $$A_{system} = 1 - (1 - 0.999)^3 = 99.9999999\% \quad (\approx 31\text{ milliseconds downtime/year})$$

---

## 4. Operational Pillars: Latency, Throttling, Robustness & Resiliency

### 4.1 Latency & Tail Latency Amplification
* **Strong Consistency:** Suffers from **Tail Latency Amplification**. If $p99$ latency of a single node is $10\text{ ms}$, waiting for all $N=3$ nodes makes the $p99$ latency:
  $$1 - (0.99)^3 \approx 3\%\text{ chance of hitting } \ge 10\text{ ms}$$
  Using quorums ($W=2$ of $3$) mitigates this by ignoring the slowest straggler node.
* **Eventual Consistency:** Decouples user-facing response latency from disk/network replication latency via write-ahead logs (WAL) and memory buffers.

### 4.2 Throttling & Backpressure
* **Strong Consistency:**
    * **Natural Backpressure:** Because synchronous writes block until quorum is achieved, slow followers automatically slow down the leader's commit rate, preventing unbounded memory growth.
    * **Lock Contention:** High concurrency on hot keys (e.g., flash sale inventory) causes queue buildup and lock timeouts. Requires **token-bucket rate limiting** or **request coalescing (batching)** at the leader.
* **Eventual Consistency:**
    * **Replication Lag Explosion:** If writes are accepted locally at $100\text{k QPS}$ while network bandwidth to replicas only supports $60\text{k QPS}$, the replication buffer grows by $40\text{k ops/sec}$ until OOM (Out of Memory) or disk exhaustion.
    * **Mitigation:** Monitor replication lag; apply **adaptive throttling** (HTTP `429 Too Many Requests`) on writes when replication lag exceeds a threshold (e.g., $> 500\text{ ms}$).

### 4.3 Robustness (Handling Edge Cases & Conflicts)
* **Strong Consistency:**
    * **Split-Brain Prevention:** Uses **Fencing Tokens** (monotonically increasing epoch numbers) and **Lease Mechanisms** so an old, partitioned leader cannot overwrite data committed by a newly elected leader.
* **Eventual Consistency:**
    * **Conflict Resolution Strategies:**
        1. **Last-Write-Wins (LWW):** Uses timestamps. *Flaw:* Clock skew (NTP drift) can silently drop valid writes.
        2. **Vector Clocks / Version Vectors:** Tracks causal history `[NodeA: 2, NodeB: 1]` to detect concurrent conflicts and surface siblings to the application.
        3. **CRDTs (Conflict-Free Replicated Data Types):** Mathematically guaranteed to merge without conflicts (e.g., G-Counter, PN-Counter, OR-Set).

### 4.4 Resiliency (Failure Recovery & Healing)
* **Strong Consistency:**
    * **Failover:** Requires leader election (Raft/Paxos), causing a brief **unavailability window** (typically $1\text{--}10\text{ seconds}$) while heartbeats time out and votes are cast.
* **Eventual Consistency:**
    * **Hinted Handoff:** If Node B is down, Node A stores the write with a "hint" and replays it when Node B recovers.
    * **Read Repair:** When a client reads from multiple replicas and detects a mismatch, the coordinator asynchronously updates the stale replica.
    * **Anti-Entropy (Merkle Trees):** Background processes exchange cryptographic hash trees of key ranges to identify and sync missing data with minimal network transfer.

---

## 5. Critical Interview Choices: Pros, Cons & Answers

### Choice 1: Global Account Balance / Double-Spend Prevention
* **Scenario:** Designing a payment wallet or banking ledger.
* **Decision:** **Strong Consistency** (e.g., CockroachDB, Google Spanner, or single-primary PostgreSQL with synchronous standby).
* **Why:** Allowing two concurrent withdrawals of $\$100$ from a $\$100$ balance due to stale reads results in direct financial loss (double-spend).
* **Pros:** Zero overdrafts; ACID serializability; simple application logic without compensating transactions.
* **Cons:** Higher write latency ($50\text{--}150\text{ ms}$ cross-region); writes fail if majority quorum is unreachable.

### Choice 2: Social Media Feed, Likes & View Counters
* **Scenario:** Designing Instagram likes or YouTube view counts at $1\text{M writes/sec}$.
* **Decision:** **Eventual Consistency** using CRDTs (PN-Counters) or async Kafka aggregation pipelines.
* **Why:** Users do not care if a video shows $1,000,412$ views instead of $1,000,415$ views for 2 seconds. Availability and sub-$10\text{ ms}$ latency are paramount.
* **Pros:** Massive horizontal write scalability; survives full region outages without dropping writes.
* **Cons:** Temporary count discrepancies; requires background reconciliation and deduplication (idempotency keys).

### Choice 3: E-Commerce Inventory (High Contention Flash Sale)
* **Scenario:** $100$ concert tickets or limited-edition sneakers with $500,000$ concurrent buyers.
* **Decision:** **Hybrid Approach** — **Strong Consistency** for the final reservation/checkout lock (e.g., Redis Lua script / single-partition leader with pessimistic/optimistic locking) + **Eventual Consistency** for displaying catalog browse counts.
* **Why:** Browsing "In Stock" can be slightly stale (cached), while decrementing `inventory > 0` must be strictly serialized to prevent overselling.
* **Pros:** Protects the database from read-heavy browse traffic while guaranteeing exact inventory accuracy at checkout.
* **Cons:** Checkout bottleneck on hot partition keys; requires queue-based load leveling (virtual waiting room).

### Choice 4: User Profile & Password Updates
* **Scenario:** User updates their password or profile bio and immediately refreshes the page.
* **Decision:** **Read-Your-Writes Consistency** (Causal/Session Consistency).
* **Why:** Full global strong consistency is unnecessary (other users can see the new bio 5 seconds later), but the user who made the edit must see it immediately, and old passwords must be invalidated on auth servers.
* **Pros:** Low latency for global readers; avoids user confusion ("Why didn't my save work?").
* **Cons:** Requires sticky sessions, routing writes/recent reads to the primary for a TTL window (e.g., $10\text{ seconds}$), or passing causal version tokens (`LSN` - Log Sequence Number) in client cookies.

### Choice 5: Collaborative Document Editing (Google Docs / Figma)
* **Scenario:** Multiple users typing in the same document simultaneously offline and online.
* **Decision:** **Eventual Consistency** via **CRDTs** or **Operational Transformation (OT)**.
* **Why:** Waiting for a global consensus lock on every keystroke would ruin typing latency ($>100\text{ ms}$ lag per character) and break offline editing.
* **Pros:** $0\text{ ms}$ local keystroke latency; seamless offline-first support; automatic conflict-free merging.
* **Cons:** High algorithmic complexity; metadata overhead for tombstones (deleted characters).

---

## 6. Real-World System Examples

| System / Company | Consistency Model | Underlying Mechanism | Real-World Justification |
| :--- | :--- | :--- | :--- |
| **Google Spanner** | External Consistency (Strict Serializability) | Paxos + **TrueTime API** (Atomic clocks & GPS receivers) | Bounding clock uncertainty ($\epsilon < 7\text{ ms}$) allows global transactions without cross-datacenter read locks. |
| **Amazon DynamoDB** | Tunable (Eventual by default; Strong on demand) | Leader-based replication per partition; `ConsistentRead=true` routes to leader | Lets developers pay extra Read Capacity Units (RCUs) and latency *only* when strong consistency is needed. |
| **Apache Cassandra** | Tunable Eventual Consistency | Leaderless ring; configurable `CL` (`ONE`, `QUORUM`, `LOCAL_QUORUM`, `ALL`) | Optimized for write-heavy time-series/IoT workloads across multiple datacenters with zero single point of failure. |
| **etcd / ZooKeeper** | Strong Consistency (Linearizable) | Raft (etcd) / ZAB (ZooKeeper) | Used for distributed locks, leader election, and Kubernetes cluster state where split-brain would destroy the cluster. |
| **Amazon Shopping Cart** | Eventual Consistency (Historically) $\rightarrow$ Hybrid | Dynamo paper (Vector clocks + Add-wins merge) | Better to let a user add items during a network partition and merge duplicates at checkout than to show an error page. |

---

## 7. Quick-Reference Interview Cheat Sheet

```
                         [ Is data loss or double-spend unacceptable? ]
                                   /                       \
                                 YES                        NO
                                 /                           \
                [ Is cross-region write latency ]      [ Does the user need to ]
                [      acceptable (>50ms)?      ]      [  see their own edit?  ]
                       /                \                    /           \
                     YES                 NO                YES            NO
                     /                    \                /               \
            Strong Consistency     Partition/Shard    Read-Your-      Eventual
            (Spanner, Raft,        by User/Region     Writes          Consistency
             R + W > N)            (Local Strong)     (LSN / Sticky)  (CRDTs, Async)
```

### Key Phrases to Drop in Your Interview
1. *"Under PACELC, even without network partitions, strong consistency trades away latency."*
2. *"To avoid global strong consistency bottlenecks, we can shard by tenant/region so consensus happens within a single availability zone ($<2\text{ ms}$ RTT)."*
3. *"Instead of full linearizability, Read-Your-Writes consistency via Log Sequence Number (LSN) tracking gives us 90% of the UX benefit at a fraction of the latency cost."*
4. *"With $N=3, W=2, R=2$, we achieve quorum overlap while masking the $p99$ tail latency of the slowest replica."*