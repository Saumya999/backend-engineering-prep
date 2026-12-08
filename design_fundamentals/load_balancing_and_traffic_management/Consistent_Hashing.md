# Consistent Hashing

## 1. The Core Problem: Why Standard Hashing Fails

In distributed storage and caching systems, data must be partitioned across $N$ servers. The naive approach uses modular hashing:

$$\text{server_index} = \text{hash}(\text{key}) \pmod N$$

### The Rebalancing Catastrophe
Suppose we have $N = 4$ cache nodes and $10,000,000$ keys.
*   If Node 3 crashes ($N$ becomes $3$), the formula changes to $\text{hash}(\text{key}) \pmod 3$.
*   **Mathematical Impact:** Almost every key shifts its destination. Specifically, the fraction of keys that remain on the same node is roughly $\frac{1}{N}$ (or $\frac{1}{\max(N_{\text{old}}, N_{\text{new}})}$).
*   In our example, $\approx 75\%$ to $90\%$ of keys remap to different servers.
*   **System Impact (Cache Stampede / Thundering Herd):** $7.5\text{M+}$ cache misses occur instantaneously, routing massive read traffic directly to the underlying database, causing cascading failures.

### The Consistent Hashing Guarantee
Consistent hashing decouples the hash space from the number of physical nodes $N$. When a node is added or removed, **only $\frac{K}{N}$ keys need to be remapped on average**, where $K$ is the total number of keys and $N$ is the total number of nodes.

---

## 2. How Consistent Hashing Works: The Hash Ring

Consistent hashing maps both **servers (nodes)** and **data keys** onto a fixed circular hash space (the **Hash Ring**), typically ranging from $0$ to $2^{32} - 1$ (using a 32-bit hash function like MurmurHash3) or $0$ to $2^{128} - 1$ (using MD5).

### Step-by-Step Mechanics
1.  **Ring Construction:** Imagine a circle representing integers $[0, 2^{32}-1]$, wrapping around so $2^{32}-1$ meets $0$.
2.  **Node Placement:** Each server is hashed using its IP address or unique identifier (`hash(Server_IP)`) and placed at that position on the ring.
3.  **Key Placement & Routing:** Each data key is hashed (`hash(Key)`) to a position on the ring. To find which server owns the key, walk **clockwise** around the ring until encountering the first server.

```
                        0 / 2^32 - 1
                       _.-""""""-._
                     .'   (Key A)  '.
                    /        |       \
                   |         v        |
       (Server 3)  |       [ S0 ]     |  (Server 0)
           *       |                  |       *
          / \      |                  |      / \
         |   |     |                  |     |   |
          \ /      |                  |      \ /
           *        \                /        *
      (Key C) -----> '._          _.' <----- (Key B)
                        '-......-'
                            *
                        (Server 1)

* Key A hashes just before Server 0 -> Routes clockwise to Server 0.
* Key B hashes between Server 0 & Server 1 -> Routes clockwise to Server 1.
* Key C hashes between Server 1 & Server 3 -> Routes clockwise to Server 3.
```

### Handling Topology Changes
*   **Node Addition (e.g., adding Server 2 between Server 1 and Server 3):** Only keys falling in the arc `(Server 1, Server 2]` are reassigned from Server 3 to Server 2. All other keys on the ring remain untouched.
*   **Node Removal (e.g., Server 1 crashes):** Only keys falling in the arc `(Server 0, Server 1]` are reassigned clockwise to Server 3.

---

## 3. Virtual Nodes (Vnodes) & Data Skew

### The Two Fatal Flaws of Basic Hash Rings
1.  **Non-Uniform Partitioning:** With a small number of physical nodes (e.g., $N = 4$), random hashing creates uneven arc lengths. One node might own $60\%$ of the ring while another owns $5\%$.
2.  **Heterogeneous Hardware:** A server with $256\text{ GB}$ RAM and a server with $32\text{ GB}$ RAM receive equal statistical probability of ring ownership, leading to Out-Of-Memory (OOM) crashes on weaker nodes.

### The Solution: Virtual Nodes (Vnodes)
Instead of mapping a physical server to a single point on the ring, we map each physical server to $V$ **virtual nodes** (e.g., `ServerA#0`, `ServerA#1`, ..., `ServerA#V`).

```
   Basic Ring (Uneven Load)             Ring with Virtual Nodes (Balanced)
         _.-""""""-._                             _.-""""""-._
       .'     S0     '.                         .' S0#1  S1#2 '.
      /                \                       /                \
     |                  |                     | S2#1        S0#2 |
     |                  |                     |                  |
     |                  |                     | S1#1        S2#2 |
      \                /                       \                /
       '._ S1      S2.'                         '._ S0#3  S1#3.'
          '-......-'                               '-......-'
  S0 owns ~65% of the keyspace!             Each server owns ~33.3% evenly.
```

*   **Weighted Capacity:** If Server A has $2\times$ the CPU/RAM of Server B, assign Server A $2V$ virtual nodes and Server B $V$ virtual nodes.
*   **Parallel Recovery:** When Server A dies, its keys are scattered across *all* remaining physical servers rather than dumping $100\%$ of its load onto a single clockwise neighbor (preventing cascading overload).

---

## 4. Numerical Calculations & Sizing Formulas

In a system design interview, justifying your numbers sets you apart. Use these formulas during capacity estimation.

### 1. Virtual Nodes ($V$) vs. Standard Deviation ($\sigma$)
How many vnodes do we need per physical server to guarantee balanced load?
By the Law of Large Numbers, the standard deviation of load distribution across nodes is inversely proportional to $\sqrt{V}$:

$$\text{Load Standard Deviation } (\sigma) \approx \frac{1}{\sqrt{V}}$$

*   **$V = 1$ (No Vnodes):** $\sigma \approx 100\%$ (Massive skew; nodes frequently hold $2\times$ to $3\times$ average load).
*   **$V = 100$:** $\sigma \approx \frac{1}{\sqrt{100}} = 10\%$ load variance.
*   **$V = 256$:** $\sigma \approx \frac{1}{\sqrt{256}} = 6.25\%$ load variance (Industry standard default in Apache Cassandra / DynamoDB).
*   **$V = 1000$:** $\sigma \approx \frac{1}{\sqrt{1000}} = 3.16\%$ load variance.

### 2. Routing Table Memory Footprint
Each client or coordinator node stores the hash ring in RAM as a sorted array/tree of `(ring_token, physical_node_id)` pairs.

$$\text{Memory} = N_{\text{physical}} \times V_{\text{per\_node}} \times \text{Bytes\_per\_entry}$$

**Example Calculation:**
*   Cluster size: $N = 1,000$ physical nodes.
*   Vnodes per node: $V = 256$.
*   Total ring entries: $1,000 \times 256 = 256,000$ entries.
*   Entry size: $8\text{ bytes}$ (64-bit hash token) $+ 8\text{ bytes}$ (node pointer/ID) $= 16\text{ bytes}$.
*   **Total RAM required:** $256,000 \times 16\text{ bytes} = 4.096\text{ MB}$.
*   **Lookup Time Complexity:** Binary search over $256,000$ entries takes $\lceil \log_2(256,000) \rceil = 18$ comparisons ($\approx 50\text{ nanoseconds}$ in L2/L3 CPU cache).

### 3. Rebalancing Bandwidth & Time Calculation
Suppose a $100$-node cluster holds $10\text{ TB}$ of data ($100\text{ GB}$ per node) with Replication Factor $RF = 3$ (total $30\text{ TB}$ stored, $300\text{ GB}$ per node).
*   **Scenario:** We add $1$ new physical node ($N = 100 \rightarrow 101$).
*   **Data moved:** $\frac{30\text{ TB}}{101} \approx 297\text{ GB}$ streams into the new node from existing nodes.
*   **Network Throttling:** If inter-node replication bandwidth is capped at $100\text{ MB/s}$ to protect production latency:
    $$\text{Rebalance Time} = \frac{297,000\text{ MB}}{100\text{ MB/s}} = 2,970\text{ seconds} \approx 49.5\text{ minutes}$$

---

## 5. Critical Design Choices & Trade-offs

During an interview, explicitly state the options, make a decisive choice, and defend it with pros and cons.

### Choice 1: Hash Function Selection
*   **Options:** Cryptographic (SHA-256, MD5) vs. Non-Cryptographic (MurmurHash3, xxHash, CityHash).
*   **Interview Decision:** **Choose MurmurHash3 (128-bit) or xxHash (64-bit).**
*   **Why:** Consistent hashing requires uniform distribution (avalanche effect) and extreme speed, *not* cryptographic collision resistance against malicious attackers.

| Hash Function | Throughput (Single Core) | Output Size | Pros | Cons |
| :--- | :--- | :--- | :--- | :--- |
| **xxHash64 / MurmurHash3** | $\sim 3 - 10\text{ GB/s}$ | $64\text{-bit}$ / $128\text{-bit}$ | Ultra-low CPU overhead ($<10\text{ ns}$); excellent avalanche distribution. | Not cryptographically secure (vulnerable to intentional hash-flooding DoS if exposed raw). |
| **MD5 / SHA-256** | $\sim 0.3 - 0.6\text{ GB/s}$ | $128\text{-bit}$ / $256\text{-bit}$ | Collision-resistant; built into standard libraries. | $10\times - 20\times$ slower; burns CPU cycles on high-QPS routing gateways. |

### Choice 2: Ring Topology & Routing Architecture
*   **Options:** Client-Side Routing (Smart Client) vs. Proxy/Coordinator Routing (Stateless Load Balancer) vs. Gossip/Peer-to-Peer Ring.
*   **Interview Decision:**
    *   For **ultra-low latency caching** (e.g., Memcached): **Smart Client** with centralized config service (ZooKeeper/etcd).
    *   For **distributed databases** (e.g., Cassandra/Dynamo): **Peer-to-Peer Gossip** where any node acts as a coordinator.

| Architecture | Latency Impact | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Smart Client** | **0 extra hops** (Direct to target node) | Lowest possible latency; no proxy bottleneck. | Fat client SDKs across multiple languages; stale ring views during network partitions. |
| **Proxy / Gateway** | **+1 network hop** ($\sim 0.5 - 1\text{ ms}$) | Thin clients; centralized connection pooling, rate limiting, and ring updates. | Proxies must scale horizontally; potential single point of failure if unclustered. |
| **P2P Gossip** | **0 to 1 extra hop** | Zero external dependencies (no ZooKeeper needed); high availability. | Eventual consistency in ring metadata; split-brain risks during network partitions. |

### Choice 3: Consistent Hashing vs. Rendezvous (HRW) Hashing vs. Jump Consistent Hash
*   **Interview Decision:**
    *   Use **Ring + Vnodes** when nodes are frequently added/removed arbitrarily and hardware is heterogeneous.
    *   Use **Jump Consistent Hash** when nodes are numbered $0 \dots N-1$ sequentially and never removed from the middle (e.g., sharded SQL databases).

| Algorithm | Lookup Time | Memory Footprint | Pros | Cons |
| :--- | :--- | :--- | :--- | :--- |
| **Hash Ring + Vnodes** | $O(\log(N \cdot V))$ | $O(N \cdot V)$ ($\sim\text{MBs}$) | Arbitrary node additions/removals; supports heterogeneous node weights. | High memory if $N$ is huge ($>100,000$); requires vnode tuning. |
| **Rendezvous (HRW)** | $O(N)$ | $O(N)$ ($\sim\text{KBs}$) | Zero ring metadata; inherently uniform distribution without vnodes. | $O(N)$ hash evaluations per lookup becomes slow when $N > 1,000$. |
| **Jump Consistent Hash** | $O(\ln N)$ | $O(1)$ (**Zero memory**) | Fastest execution; zero memory; perfect uniform distribution. | Cannot remove an arbitrary middle node (only shrinks from $N-1 \rightarrow N-2$). |

---

## 6. Resiliency, Latency, Throttling & Edge Cases

### 1. Replication Strategy (High Availability)
To prevent data loss when a node crashes, replicate each key to $RF$ (Replication Factor, typically $RF = 3$) distinct **physical** servers.
*   **Critical Rule:** Walk clockwise from the key's primary node and pick the next $RF - 1$ *unique physical nodes*. **Skip** virtual nodes belonging to a physical server already selected for that key!
*   **Rack / Availability Zone (AZ) Awareness:** Ensure replicas are placed on physical nodes across different AZs/racks so a single power or switch failure doesn't wipe out all $RF$ copies.

### 2. Mitigating Hot Keys (Celebrity Problem)
Consistent hashing distributes *keys* uniformly, **not *traffic* (QPS)**. If Justin Bieber posts a photo, `key_123` receives $500,000\text{ QPS}$, melting the single physical node owning that ring slice.
*   **Solution A (Key Salting / Write-Sharding):** Append a random suffix `0..K-1` to hot keys: `hash("key_123#" + rand(0, 9))`. This spreads the read load across $10$ different nodes on the ring. (Trade-off: Writes/invalidations must update all $10$ salted keys).
*   **Solution B (Local L1 Cache):** Cache ultra-hot keys directly in the application/gateway RAM for $1-5\text{ seconds}$, absorbing $99\%$ of reads before hitting the consistent hash ring.

### 3. Handling Cascading Failures & Node Flapping
*   **Symptom (Flapping):** A node experiences GC pauses, appears dead to health checks, triggers massive data rebalancing, then comes back online—causing repeated ring thrashing.
*   **Mitigation (Phi Accrual Failure Detector):** Instead of binary UP/DOWN timeouts, compute a continuous suspicion level $\Phi$ based on historical heartbeat arrival distributions. Only declare a node dead when $\Phi > 8$ (or after a grace window like $30\text{ seconds}$).
*   **Mitigation (Hinted Handoff):** For temporary outages ($< 3\text{ hours}$), accept writes on a healthy neighbor node with a metadata "hint." Once the downed node recovers, replay the hints back to it—avoiding expensive full-ring streaming.

### 4. Throttling & Backpressure During Rebalancing
Streaming terabytes of data to a newly added node saturates disk I/O and network NICs, spiking p99 read/write latencies.
*   **Streaming Rate Limiting:** Enforce token-bucket rate limiters on background compaction/streaming traffic (e.g., cap streaming at $50\text{ MB/s}$ per node).
*   **Traffic Shedding / Warm-up:** Gradually ramp up traffic to a cold cache node (or pre-warm it asynchronously) before marking it fully active on the ring to prevent a cold-cache stampede.

---

## 7. End-to-End Production Architecture Diagram

Below is a production-grade architecture combining a **Control Plane** (ring state management) and a **Data Plane** (request routing with $RF=3$ replication and local L1 hot-key protection).

```
================================================================================
                        CONTROL PLANE (Ring Membership)
================================================================================
   +-----------------------------------------------------------------------+
   |       Configuration Service / Consensus Store (etcd / ZooKeeper)      |
   |   - Tracks healthy nodes, weights, AZs, and current Ring Epoch (v42)  |
   +-----------------------------------+-----------------------------------+
                                       | Watches / Pushes Ring Updates
                                       v
================================================================================
                         DATA PLANE (Request Routing)
================================================================================
   +------------------+       +--------------------------------------------+
   |                  |       |         Stateless Routing Gateway          |
   |   Client App     | ----> |  1. Check L1 Local Cache (Hot Key Shield)  |
   |                  |       |  2. Compute MurmurHash3(Key)               |
   +------------------+       |  3. Binary Search Ring Array (Epoch v42)  |
                              +--------+-----------------------------------+
                                       |
             +-------------------------+-------------------------+
             | Primary (Coord)         | Replica 1 (Async/Quorum)| Replica 2
             v                         v                         v
   +-------------------+     +-------------------+     +-------------------+
   |  Storage Node A   |     |  Storage Node B   |     |  Storage Node C   |
   |     (AZ - 1)      |     |     (AZ - 2)      |     |     (AZ - 3)      |
   |                   |     |                   |     |                   |
   | Vnodes: A#0..A#255|     | Vnodes: B#0..B#255|     | Vnodes: C#0..C#255|
   | Rate Limit: 50MB/s|     | Rate Limit: 50MB/s|     | Rate Limit: 50MB/s|
   +-------------------+     +-------------------+     +-------------------+
             ^                         ^                         ^
             +-------- Inter-Node Gossip & Anti-Entropy ---------+
                        (Merkle Trees + Hinted Handoff)
```

---

## 8. Real-World System Implementations

1.  **Amazon Dynamo / DynamoDB:**
    *   Uses a 128-bit MD5 hash ring with Virtual Nodes.
    *   Employs **Sloppy Quorum** ($W + R > N$) and **Hinted Handoff** to ensure writes never fail during transient node partitions.
    *   Uses **Merkle Trees** per vnode range for fast anti-entropy background synchronization between replicas.
2.  **Apache Cassandra:**
    *   Defaults to `num_tokens = 256` (or `16` in newer versions with improved token allocation algorithms to reduce gossip overhead).
    *   Uses a `NetworkTopologyStrategy` that walks the ring clockwise while skipping nodes in the same datacenter/rack to enforce multi-AZ fault tolerance.
3.  **Discord (Message Routing & Guild Processes):**
    *   Uses consistent hashing (via Elixir/Ring) to route real-time WebSocket traffic for millions of Discord servers (Guilds) to specific stateful Elixir processes.
    *   When a node deploys or crashes, only $\frac{1}{N}$ guilds reconnect, preventing platform-wide reconnection storms.
4.  **Akamai CDN (Original Co-Inventors, 1997):**
    *   Invented consistent hashing to map requested URLs to edge cache servers without needing a central directory, ensuring cache hit ratios remained $>90\%$ even as edge servers dynamically entered or left the network.

---

## 9. System Design Interview Checklist (Quick Recap)

When asked to partition/shard a system in an interview, walk through these 6 talking points:
1.  **Identify the bottleneck:** State why `hash(key) % N` fails during scaling/failures (cache stampede).
2.  **Introduce the Ring + Vnodes:** Propose a 64-bit or 128-bit ring using **MurmurHash3** with **$V = 256$ vnodes** per node ($\sigma \approx 6.25\%$ skew).
3.  **Specify Replication:** Walk clockwise selecting $RF = 3$ **distinct physical nodes across distinct Availability Zones**.
4.  **Choose Routing Topology:** Pick **Smart Client** (for lowest latency) or **Stateless Proxy** (for operational simplicity).
5.  **Address Hot Keys:** Mention **Key Salting** (`key#0..9`) or **L1 Local Caching** for skewed traffic patterns.
6.  **Protect Resiliency:** Mention **Rate-Limited Streaming** ($50-100\text{ MB/s}$) during rebalancing and **Hinted Handoff** for transient failures.