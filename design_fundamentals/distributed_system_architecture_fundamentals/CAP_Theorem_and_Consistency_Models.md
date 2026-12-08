# CAP Theorem, PACELC, and Consistency Models: System Design Reference

---

## 1. The CAP Theorem & The PACELC Extension

### The CAP Theorem (Brewer's Theorem)
In a distributed data store, you can simultaneously provide at most two of the following three guarantees:
1. **Consistency ($C$):** Every read receives the most recent write or an error (specifically **Linearizability**, not ACID consistency).
2. **Availability ($A$):** Every non-failing node returns a non-error response for every request, without guaranteeing it contains the most recent write.
3. **Partition Tolerance ($P$):** The system continues to operate despite arbitrary message loss or network failure between nodes.

### Why $P$ is Mandatory
Network partitions are an unavoidable physical reality (fiber cuts, switch failures, GC pauses, asymmetric routing). Therefore, a distributed system cannot "choose" CA in production; it must choose between **CP** and **AP** when a partition occurs.

```text
                  [ Client Request ]
                          │
                 (Network Partition?)
                    /            \
                  YES             NO
                  /                \
         [ CP vs AP ]        [ PACELC: EL vs EC ]
          /        \             /          \
   Reject/Error   Serve Stale   Low Latency  Strong Consistency
```

### The PACELC Theorem (Abadi)
CAP only describes behavior *during* a partition. **PACELC** models normal operation as well:
* **If Partition ($P$):** How does the system trade off **Availability ($A$)** vs. **Consistency ($C$)**?
* **Else ($E$ - Normal Operation):** How does the system trade off **Latency ($L$)** vs. **Consistency ($C$)**?

| System | P-Tradeoff | E-Tradeoff | Classification | Real-World Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| **Amazon DynamoDB** | $A$ | $L$ | **PA/EL** (Default) | Async replication; optional strong reads (`PC/EC` per request). |
| **Apache Cassandra** | $A$ | $L$ | **PA/EL** | Tunable quorum; defaults to `LOCAL_ONE` for speed. |
| **Google Spanner** | $C$ | $C$ | **PC/EC** | Paxos + TrueTime GPS/Atomic clocks to bound clock drift. |
| **MongoDB** | $C$ | $C$ | **PC/EC** | Single-primary Raft-like consensus; rejects writes if majority lost. |
| **PostgreSQL (Sync)**| $C$ | $C$ | **PC/EC** | Blocks commit until standby confirms WAL flush. |

---

## 2. Consistency Models Spectrum (Strongest to Weakest)

In interviews, avoid saying simply "strong vs. eventual." Name the exact guarantee required by the business logic.

```text
Strongest (High Latency, Low Availability) ───────────────────────► Weakest (Low Latency, High Availability)

[Strict / Linearizable] ──► [Sequential] ──► [Causal] ──► [Session Guarantees] ──► [Eventual]
```

### A. Linearizability (Strong Consistency)
* **Definition:** Operations appear to execute atomically at a single point in real-world wall-clock time between their invocation and response. Once a write completes, *all* subsequent reads by *any* client see that value.
* **Use Case:** Distributed locks, leader election, bank account balances, inventory reservation (preventing overselling).
* **Cost:** Requires cross-node coordination (Paxos, Raft, 2PC) on the critical path.

### B. Sequential Consistency
* **Definition:** All nodes see all operations in the *exact same order*, though that order does not have to match real-world physical timestamps.
* **Use Case:** Publishing messages to a single Kafka partition; single-leader replication where replicas apply the Write-Ahead Log (WAL) in exact log order.

### C. Causal Consistency
* **Definition:** Operations that are causally related (e.g., a reply to a comment) must be seen by every node in the same order. Concurrent, unrelated operations may be seen in different orders.
* **Mechanism:** Tracked using **Vector Clocks** or **Lamport Timestamps**.
* **Use Case:** Social media comment threads, collaborative document editing.

### D. Client-Centric (Session) Guarantees
Applied on top of eventually consistent stores to prevent user-facing anomalies:
* **Read-Your-Writes (RYW):** After user $U$ updates their profile, user $U$ always sees the update (routed to leader or pinned replica), even if other users see stale data.
* **Monotonic Reads:** If user $U$ reads version $v_2$, they will never subsequently read an older version $v_1$ (achieved via sticky sessions).
* **Monotonic Writes:** Writes by the same client are serialized in the exact order they were issued.

### E. Eventual Consistency
* **Definition:** If new updates stop, all replicas will *eventually* converge to the last written value.
* **Conflict Resolution:** Last-Write-Wins (LWW using NTP timestamps—prone to clock skew data loss) or **CRDTs** (Conflict-Free Replicated Data Types, e.g., G-Counter, OR-Set).
* **Use Case:** DNS, view/like counters, shopping cart additions (Amazon Dynamo paper).

---

## 3. Quantitative Calculations & Quorum Math

Interviews require concrete math to justify replication factors, quorum sizes, latency budgets, and availability SLAs.

### A. Quorum Formula ($R + W > N$)
* $N$ = Total number of replicas
* $W$ = Write quorum (minimum nodes acknowledging a write)
* $R$ = Read quorum (minimum nodes queried for a read)

**Strict Overlap Rule:** To guarantee at least one node in the read quorum holds the latest write:
$$R + W > N$$

**Fault Tolerance Limits:**
* Max write node failures tolerated: $N - W$
* Max read node failures tolerated: $N - R$

#### Configuration Trade-off Matrix (for $N = 3$)

| Configuration | Math Check | Write Fault Tolerance | Read Fault Tolerance | Consistency & Latency Profile |
| :--- | :--- | :--- | :--- | :--- |
| **$W=2, R=2$** | $2 + 2 > 3$ (True) | 1 node | 1 node | **Balanced Quorum.** Tolerates 1 node failure for both R/W. |
| **$W=3, R=1$** | $3 + 1 > 3$ (True) | **0 nodes** | 2 nodes | **Read-Heavy.** Ultra-fast reads; *any* single node failure halts all writes. |
| **$W=1, R=3$** | $1 + 3 > 3$ (True) | 2 nodes | **0 nodes** | **Write-Heavy.** Fast writes; *any* single node failure halts all reads. |
| **$W=1, R=1$** | $1 + 1 \ngtr 3$ (False)| 2 nodes | 2 nodes | **Eventual (AP/EL).** Lowest latency, high availability, stale reads likely. |

> **Interview Trap:** Even with $R + W > N$ in a leaderless Dynamo-style system, **strict linearizability is NOT guaranteed** during concurrent writes or sloppy quorums unless **Read Repair** (synchronous) is enabled and clocks are synchronized. For true linearizability, use consensus (**Raft/Paxos**) where $Q = \lfloor \frac{N}{2} \rfloor + 1$.

---

### B. Availability SLA & Tail Latency Math

#### 1. Compound Availability Calculation
If a system relies sequentially on 3 independent microservices, each with $99.9\%$ ("three nines") availability:
$$A_{\text{serial}} = 0.999 \times 0.999 \times 0.999 = 0.997002999 \approx 99.7\%$$
* **Downtime impact:** $99.9\%$ allows $8.76\text{ hours/year}$ downtime; $99.7\%$ increases downtime to **$26.28\text{ hours/year}$**.

If you add a redundant failover replica ($99.9\%$ each) in parallel:
$$A_{\text{parallel}} = 1 - (1 - 0.999)^2 = 1 - (0.001)^2 = 0.999999 \text{ (Six Nines)}$$

#### 2. Tail Latency Amplification (Fan-out & Quorum)
When a coordinator sends parallel requests to $N$ replicas and waits for all $N$ (e.g., $W=3, N=3$), the coordinator's latency is dictated by the **slowest** replica.
If each node has a $p99$ latency of $100\text{ ms}$ (meaning a $1\%$ chance a request takes $\ge 100\text{ ms}$):
$$P(\text{at least 1 of } N \text{ nodes is slow}) = 1 - (0.99)^N$$
* For $N = 3$: $1 - (0.99)^3 = 2.97\%$ of requests hit $\ge 100\text{ ms}$.
* For $N = 50$ (fan-out microservice): $1 - (0.99)^{50} = \mathbf{39.5\%}$ of user requests experience $p99$ latency!
* **Mitigation:** Use quorum ($W=2$ of $3$) so the fastest 2 nodes determine latency, dropping the slow-request probability to $3 \times (0.01)^2 \times 0.99 \approx 0.03\%$.

#### 3. Cross-Region Latency Budget (Speed of Light)
* Optical fiber refractive index slows light to $\approx 200,000\text{ km/s}$ ($200\text{ km/ms}$).
* **US-East (Virginia) to EU-West (Ireland):** $\approx 5,500\text{ km}$ one-way $\implies \approx 27.5\text{ ms}$ theoretical minimum, **$\approx 70\text{--}85\text{ ms}$ real-world Round-Trip Time (RTT)**.
* **US-West (Oregon) to AP-South (Mumbai):** $\approx 13,500\text{ km}$ $\implies$ **$\approx 220\text{--}250\text{ ms}$ RTT**.
* **Design Implication:** If an SLA requires $< 50\text{ ms}$ write latency globally, cross-region synchronous quorum (**PC/EC**) is physically impossible. You *must* use local-region acknowledgment with async cross-region replication (**PA/EL**).

---

## 4. Resilience, Throttling & Traffic Protection

When a partition or replica slowdown occurs, retries and thread exhaustion can trigger **cascading failures** (retry storms).

```text
[Client] ──(1. Retry)──► [API Gateway: Token Bucket] ──► [Circuit Breaker] ──► [DB Quorum]
                                │                               │
                         (429 Too Many Reqs)             (Fail-Fast / Fallback)
```

### 1. Throttling & Rate Limiting
* **Token Bucket / Leaky Bucket:** Protects storage nodes from sudden write spikes during partition healing (anti-entropy/hinted handoff replay).
* **Load Shedding (LIFO Queues):** Under extreme overload, drop oldest requests first (Last-In-First-Out) because the client has likely already timed out on the oldest requests.

### 2. Retry Policies with Exponential Backoff & Jitter
Never use fixed-interval retries—they synchronize client spikes (Thundering Herd).
$$\text{Sleep} = \min\left(\text{Cap}, \text{Base} \times 2^{\text{attempt}}\right) + \text{Random}(0, \text{Jitter})$$
* **Retry Budget:** Cap retries at $\le 10\%$ of total outgoing requests. If the system is already degraded, unrestricted retries double or triple load.

### 3. Circuit Breakers & Bulkheads
* **Circuit Breaker:** Tracks error rate/timeouts. Transitions `Closed` $\rightarrow$ `Open` (fails fast in $0\text{ ms}$ without hitting the partitioned DB) $\rightarrow$ `Half-Open` (probes recovery).
* **Bulkhead Isolation:** Separate thread pools/connection pools per downstream dependency or tenant so a slow follower replica doesn't exhaust all application threads.

### 4. Hedged Requests (Tail Latency Reduction)
* If a read request to Replica A exceeds its $p95$ latency (e.g., $15\text{ ms}$), immediately send a duplicate ("hedged") request to Replica B and accept whichever responds first, canceling the other.
* **Cost:** Adds only $\approx 5\%$ extra load while slashing $p99$ tail latency by up to $50\%$.

---

## 5. Critical Architectural Choices: Pros, Cons & Real-World Patterns

### Choice 1: Replication Topology

| Topology | Mechanism | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Single-Leader** (Postgres, MySQL, MongoDB) | All writes go to 1 Primary; replicated to Followers. | Simple conflict resolution; easy Read-Your-Writes; supports strong consistency. | Primary is a write bottleneck; failover takes $5\text{--}30\text{ s}$ (brief write unavailability). |
| **Multi-Leader** (CockroachDB multi-region, CouchDB) | Writes accepted by multiple regional leaders; synced async. | Low local write latency across regions; survives entire datacenter outage. | **Write-write conflicts** require complex resolution (CRDTs, LWW, custom merge). |
| **Leaderless** (Cassandra, DynamoDB, Riak) | Client sends writes to $W$ nodes and reads from $R$ nodes directly. | Zero failover downtime; high write availability; linear horizontal scalability. | Stale reads during partitions; requires Read Repair & Anti-Entropy Merkle trees. |

---

### Choice 2: Partition Healing Mechanisms (AP Systems)

```text
[Node A] ──X── (Partition) ──X── [Node B]
   │                                │
(Stores Hinted Handoff)       (Offline during write)
   │                                │
   └───► (Replays Hint on Recovery) ┘
```

1. **Hinted Handoff:**
    * *How:* If Node B is unreachable during a write, Node A temporarily stores a "hint" and replays it to Node B when B recovers.
    * *Pro:* Preserves write availability during transient outages.
    * *Con:* If Node B is dead for hours, hints fill up Node A's disk (requires a max hint window, e.g., 3 hours).
2. **Read Repair:**
    * *How:* On a read quorum ($R=2$), if Node A returns `v2` and Node B returns `v1`, the coordinator returns `v2` to the client and asynchronously updates Node B.
    * *Pro:* Self-heals hot keys without background overhead.
    * *Con:* Cold keys (rarely read) remain stale indefinitely.
3. **Anti-Entropy via Merkle Trees:**
    * *How:* Background daemon compares cryptographic hash trees (Merkle Trees) of key ranges between replicas to pinpoint exact divergent keys.
    * *Pro:* Minimizes network bandwidth transferred during full replica sync.
    * *Con:* Tree recalculation consumes CPU/disk I/O on large datasets.

---

## 6. Real-World System Design Case Studies (Interview Cheat Sheet)

| Domain / System | Chosen Model | Replication & Quorum | Why This Choice? |
| :--- | :--- | :--- | :--- |
| **Banking / Ledger / Payments** (Stripe, Core Banking) | **CP / PC-EC** (Linearizable) | Single-leader or Raft consensus ($N=3, Q=2$). | Double-spending or negative balances are unacceptable. Better to return a `503 Service Unavailable` during a partition than corrupt money. |
| **E-Commerce Inventory** (Flash Sales / Ticketmaster) | **CP** (with Redis/Lua or DB locking) | Pessimistic locking or CAS (Compare-And-Swap) on primary. | Overselling 1,000 concert tickets to 1,200 users causes severe legal/refund fallout. |
| **Shopping Cart** (Amazon Dynamo) | **AP / PA-EL** (Eventual + CRDTs) | Leaderless ($N=3, W=1, R=1$). | Users must *always* be able to add items to their cart. Merging two concurrent carts (OR-Set CRDT) is harmless; losing a sale is costly. |
| **Social Media Feed / Likes** (Instagram, X) | **AP / PA-EL** (Causal / Session) | Leaderless / Async fan-out + Read-Your-Writes for author. | Seeing 10,402 vs. 10,405 likes has zero business impact. High read/write throughput and low latency ($<50\text{ ms}$) are paramount. |
| **Distributed Lock / Service Discovery** (ZooKeeper, etcd) | **CP / PC-EC** (Linearizable) | Raft / ZAB consensus ($N=5, Q=3$). | Two nodes believing they hold the same distributed lock causes split-brain data corruption. |

---

## 7. Quick Interview Decision Framework

When asked *"Which consistency model should we use?"* in an interview, structure your answer in 4 steps:
1. **Classify the Data:** Split the system into **Core Transactional State** (payments, inventory $\rightarrow$ **CP/Linearizable**) vs. **Metadata/Engagement State** (views, logs, feeds $\rightarrow$ **AP/Eventual**).
2. **State the PACELC Trade-off:** Explicitly calculate latency vs. consistency using cross-region RTT and $R + W > N$.
3. **Mitigate Anomalies:** If choosing AP, specify **Read-Your-Writes** (for user profile updates) and **CRDTs** (for concurrent counters/sets) so the UX stays clean.
4. **Protect the System:** Add **exponential backoff + jitter**, **circuit breakers**, and **rate limiting** so a network partition does not trigger a retry storm.