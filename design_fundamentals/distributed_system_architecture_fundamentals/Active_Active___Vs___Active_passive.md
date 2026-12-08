#  Active-Active vs. Active-Passive Architecture

---

## Table of Contents
1. [Executive Summary & Core Definitions](#1-executive-summary--core-definitions)
2. [Architectural Diagrams (ASCII / Mermaid)](#2-architectural-diagrams)
3. [Deep Dive: Core Mechanics & Concepts](#3-deep-dive-core-mechanics--concepts)
4. [Back-of-the-Envelope Calculations (Numbers Every Architect Must Know)](#4-back-of-the-envelope-calculations)
5. [Non-Functional Requirements: Latency, Throttling, Robustness & Resiliency](#5-non-functional-requirements-latency-throttling-robustness--resiliency)
6. [Critical Interview Choices & Answers (The Decision Matrix)](#6-critical-interview-choices--answers)
7. [Pros & Cons Breakdown](#7-pros--cons-breakdown)
8. [Real-World Case Studies](#8-real-world-case-studies)
9. [System Design Interview Cheat Sheet](#9-system-design-interview-cheat-sheet)

---

## 1. Executive Summary & Core Definitions

In distributed systems, high availability (HA) and disaster recovery (DR) rely on redundancy across multiple nodes, Availability Zones (AZs), or geographic Regions. **Active-Passive** and **Active-Active** represent the two primary operational topologies for managing traffic, state, and failover across redundant infrastructure.

### Active-Passive (Warm/Hot Standby)
* **Definition:** One primary cluster/region (Active) handles **100% of production traffic** (reads and writes). One or more secondary clusters/regions (Passive) sit idle or handle minimal non-critical workloads (e.g., analytics/backups) while continuously receiving state updates via replication.
* **Failover Mechanism:** Upon health-check failure of the Active node, DNS, Load Balancers (LBs), or Virtual IPs (VIPs) reroute traffic to the Passive node, promoting it to Active.

### Active-Active (Multi-Master / Multi-Region Active)
* **Definition:** Two or more clusters/regions simultaneously serve **live production traffic** (both reads and writes). Traffic is distributed via Geo-DNS, Anycast BGP, or Global Load Balancers based on latency, geolocation, or weighted routing.
* **Failover Mechanism:** If one region degrades or goes down, traffic is drained and redistributed across the remaining healthy active regions without needing a "cold/warm promotion" step.

---

## 2. Architectural Diagrams

### A. Active-Passive Architecture (Multi-Region)

```text
                        [ Global Users ]
                               │
                               ▼
                 ┌───────────────────────────┐
                 │  Geo-DNS / Global LB      │
                 │  (Health Checks Active)   │
                 └─────────────┬─────────────┘
                               │
          100% Live Traffic    │    0% Live Traffic (Failover Only)
         ┌─────────────────────┴─────────────────────┐
         ▼                                           ▼
┌─────────────────────┐                     ┌─────────────────────┐
│   REGION A (ACTIVE) │                     │  REGION B (PASSIVE) │
│                     │                     │                     │
│  ┌───────────────┐  │                     │  ┌───────────────┐  │
│  │  API / App    │  │                     │  │  API / App    │  │
│  │  Tier (100%)  │  │                     │  │  (Scaled Min) │  │
│  └───────┬───────┘  │                     │  └───────┬───────┘  │
│          │          │                     │          │          │
│          ▼          │                     │          ▼          │
│  ┌───────────────┐  │   Async / Semi-Sync │  ┌───────────────┐  │
│  │  Primary DB   ├──┼────────────────────►│  │  Standby DB   │  │
│  │  (Read/Write) │  │     Replication     │  │  (Read-Only)  │  │
│  └───────────────┘  │                     │  └───────────────┘  │
└─────────────────────┘                     └─────────────────────┘
```

### B. Active-Active Architecture (Multi-Region)

```text
              [ US Users ]                     [ EU Users ]
                   │                                │
                   ▼                                ▼
         ┌───────────────────────────────────────────────────┐
         │       Anycast / Latency-Based Global Routing      │
         └─────────┬────────────────────────────────┬────────┘
                   │ 50% Traffic                    │ 50% Traffic
                   ▼                                ▼
         ┌─────────────────────┐          ┌─────────────────────┐
         │  REGION US (ACTIVE) │          │  REGION EU (ACTIVE) │
         │                     │          │                     │
         │  ┌───────────────┐  │          │  ┌───────────────┐  │
         │  │  API / App    │  │          │  │  API / App    │  │
         │  │  Tier (Live)  │  │          │  │  Tier (Live)  │  │
         │  └───────┬───────┘  │          │  └───────┬───────┘  │
         │          │          │          │          │          │
         │          ▼          │          │          ▼          │
         │  ┌───────────────┐  │ Bi-Dir   │  ┌───────────────┐  │
         │  │  Local DB     │◄─┼──────────┼─►│  Local DB     │  │
         │  │  (Read/Write) │  │ Sync/CRDT│  │  (Read/Write) │  │
         │  └───────────────┘  │          │  └───────────────┘  │
         └─────────────────────┘          └─────────────────────┘
```

---

## 3. Deep Dive: Core Mechanics & Concepts

### 1. Recovery Metrics: RTO & RPO
* **RTO (Recovery Time Objective):** Maximum tolerable downtime after a failure.
    * *Active-Passive:* Typically $30\text{ seconds}$ to $15\text{ minutes}$ (DNS TTL propagation + DB promotion + auto-scaling warm-up).
    * *Active-Active:* Near-zero ($< 1\text{ second}$ to $10\text{ seconds}$), limited only by load balancer health check intervals and connection draining.
* **RPO (Recovery Point Objective):** Maximum tolerable data loss measured in time.
    * *Synchronous Replication:* $\text{RPO} = 0$ (Zero data loss, high latency penalty).
    * *Asynchronous Replication:* $\text{RPO} > 0$ (e.g., $100\text{ ms}$ to several seconds of uncommitted replication lag lost during abrupt failover).

### 2. Consistency vs. Availability (CAP & PACELC)
* **Active-Passive** leans toward **CP** (Consistency + Partition Tolerance) when using synchronous replication, or **AP** with bounded staleness during async failover. Because there is a single writer, write-write conflicts do not exist during normal operation.
* **Active-Active** fundamentally faces the **PACELC** dilemma:
    * If partitioned (**P**), do you choose Availability (**A**) or Consistency (**C**)?
    * Else (**E**), when running normally, do you choose lower Latency (**L**) or strong Consistency (**C**)?
    * *Cross-region synchronous consensus* (Paxos/Raft across US and EU) adds $70\text{ ms} - 150\text{ ms}$ per write. Thus, most Active-Active architectures opt for **Eventual Consistency** or **Causal Consistency** locally, using conflict resolution mechanisms.

### 3. Conflict Resolution in Active-Active
When two users concurrently update the same record in two different regions before replication completes:
1. **Last-Write-Wins (LWW):** Relies on synchronized clocks (NTP / Google TrueTime). *Risk:* Clock skew causes silent data overwrites.
2. **Vector Clocks / Version Vectors:** Tracks causal history; surfaces conflicts to the application layer (e.g., Amazon Dynamo shopping cart merge).
3. **CRDTs (Conflict-Free Replicated Data Types):** Mathematical data structures (G-Counter, PN-Counter, OR-Set) where concurrent updates commute and converge deterministically without coordination.
4. **User/Tenant Pinning (Cell-Based / Home-Region Routing):** Route all requests for `user_id = 123` to `Region US` via edge routing. `Region EU` only acts as a fallback if `Region US` fails. *This eliminates 99% of write conflicts while retaining Active-Active utilization!*

### 4. Split-Brain Syndrome
* **What it is:** Network partition severs the heartbeat link between Active and Passive nodes. Both nodes believe the other is dead and both accept writes independently.
* **Mitigation:**
    * **Fencing / STONITH (Shoot The Other Node In The Head):** Power-off or revoke storage/network leases of the old primary.
    * **Quorum / Witness Nodes:** Require a majority ($N/2 + 1$) across $3+$ AZs/Regions to elect a leader.

---

## 4. Back-of-the-Envelope Calculations

In an interview, backing your architectural choice with concrete math differentiates Senior/Staff candidates from mid-level ones.

### Calculation 1: Capacity Planning & Headroom (The $N+1$ / $50\%$ Rule)
Suppose peak global traffic is $100,000\text{ RPS}$ (Requests Per Second), and each app server handles $2,500\text{ RPS}$ safely at $70\%$ CPU utilization.

* **Baseline Servers Needed:**
  $$\text{Servers}_{\text{base}} = \frac{100,000}{2,500} = 40\text{ servers}$$

* **Active-Passive (2 Regions: US-East Active, US-West Passive):**
    * **Hot Standby (Instant Failover):** Region A runs $40$ servers. Region B *must* also run $40$ servers idle to absorb immediate failover without cold-start latency.
      $$\text{Total Provisioned} = 40 + 40 = 80\text{ servers (50\% fleet utilization)}$$
    * **Warm Standby (Pilot Light):** Region A runs $40$ servers; Region B runs $10$ servers ($25\%$) and auto-scales upon failover.
        * *Auto-scale time:* $3\text{ mins}$ to boot containers/VMs $\implies$ degraded service (throttling $75\%$ of traffic) for $180\text{ seconds}$.

* **Active-Active (2 Regions: 50k RPS each):**
    * During normal operation, each region handles $50,000\text{ RPS}$ ($20$ servers needed).
    * **CRITICAL TRAP:** If you provision only $20$ servers per region ($40$ total), a single region failure sends $100,000\text{ RPS}$ to the surviving region, causing a **cascading overload failure**!
    * **Safe Headroom Formula for $K$ Active Regions:**
      $$\text{Capacity per Region} \ge \frac{\text{Peak Global Load}}{K - 1}$$
    * For $K = 2$ regions: Each region must run at $\le 50\%$ steady-state capacity ($40$ servers per region = $80$ total).
    * For $K = 3$ regions: Each region runs at $\le 66.7\%$ steady-state capacity ($27$ servers per region = $81$ total, serving $33.3\text{k RPS}$ each normally, absorbing $50\text{k RPS}$ on 1 failure).

### Calculation 2: Cross-Region Replication Bandwidth & Latency
Assume $20,000\text{ Write RPS}$ globally, with an average payload/WAL (Write-Ahead Log) entry of $2\text{ KB}$.

* **Replication Bandwidth Required:**
  $$\text{Bandwidth} = 20,000\text{ writes/sec} \times 2\text{ KB} = 40,000\text{ KB/s} \approx 40\text{ MB/s} = 320\text{ Mbps}$$
  *(With TLS overhead + replication protocol metadata $\approx 1.3\times \implies \sim 420\text{ Mbps}$ dedicated inter-region pipe).*

* **Speed of Light & RTT Latency Penalty (US-East to EU-Central):**
    * Great-circle distance (Virginia to Frankfurt): $\approx 6,500\text{ km}$.
    * Speed of light in fiber ($\approx 200,000\text{ km/s}$):
      $$\text{One-way theoretical minimum} = \frac{6,500}{200,000} = 32.5\text{ ms}$$
    * Real-world fiber routing + router hops $\implies \text{RTT} \approx 85\text{ ms} - 95\text{ ms}$.
    * **Impact on Synchronous Cross-Region Writes:**
        * Local disk/AZ commit: $\sim 5\text{ ms}$.
        * Cross-region synchronous commit (2PC / Raft): $5\text{ ms} + 90\text{ ms} = 95\text{ ms}$ ($19\times$ slower writes!).
        * **Throughput limit per connection:** Without pipelining, a single thread doing synchronous cross-region writes is capped at $\frac{1000\text{ ms}}{95\text{ ms}} \approx 10.5\text{ writes/sec}$.

### Calculation 3: Availability Math (The "Nines")
If a single region has an availability of $99.9\%$ ($3\text{ nines} = 8.76\text{ hours}$ downtime/year):
* **Independent Multi-Region Availability:**
  $$A_{\text{total}} = 1 - (1 - A_{\text{region}})^K$$
  For $K = 2$ regions at $99.9\%$ each:
  $$A_{\text{total}} = 1 - (0.001)^2 = 1 - 0.000001 = 99.9999\% \text{ (6 nines = 31.5 seconds/year)}$$
  *(Note: In practice, shared control planes, bad config pushes, and DNS failures correlate failures, capping real-world multi-region availability around $99.99\%$ to $99.995\%$).*

---

## 5. Non-Functional Requirements: Latency, Throttling, Robustness & Resiliency

### 1. Latency Optimization
* **Active-Passive:** Users far from the Active region suffer high RTT.
    * *Mitigation:* Deploy **Edge Read Replicas** or **CDN Caching** in passive regions so `GET` requests terminate locally while `POST/PUT/DELETE` tunnel over private backbone (e.g., AWS Global Accelerator) to the Active region.
* **Active-Active:** Lowest possible p99 latency for both reads and writes globally because users hit the nearest regional entry point.

### 2. Throttling & Load Shedding During Failover
When a region fails in Active-Active or fails over in Active-Passive, the surviving region faces a **Thundering Herd** + **Cold Cache** problem:
* **Cache Stampede:** The passive/surviving region's Redis/Memcached may not have the failed region's hot keys. Cache hit rate drops from $98\%$ to $40\%$, multiplying DB load by $30\times$ ($\frac{1 - 0.40}{1 - 0.98} = 30$).
* **Mitigation Strategies:**
    1. **Adaptive Rate Limiting / Token Bucket:** Enforce per-tenant quotas at the API Gateway.
    2. **Priority-Based Load Shedding:** Drop low-priority traffic (e.g., analytics, background sync, non-essential recommendations) via HTTP `503 Service Unavailable` with `Retry-After` headers to preserve core checkout/auth flows.
    3. **Cache Warming / Cross-Region Cache Replication:** Stream hot-key invalidations or async cache population to standby regions.

### 3. Robustness & Resiliency Patterns
* **Health Checks & Circuit Breakers:**
    * Avoid flap-induced split-brain by requiring consecutive failures (e.g., $3$ failed checks over $15\text{s}$) before triggering failover.
    * Use **Deep Health Checks** (verifying DB connection pool + disk write capability) rather than shallow HTTP `200 OK` ping endpoints.
* **Cell-Based Architecture (Bulkheading):**
    * Instead of one giant Active-Active monolith, partition users into isolated **Cells** (e.g., 10,000 users per cell). A poison-pill request or noisy neighbor impacts only $1$ cell ($<1\%$ blast radius) rather than taking down an entire region.
* **Graceful Degradation (Degraded Mode):**
    * During cross-region partition in a banking/ledger system: allow **Read-Only** balance viewing globally, disable transfers temporarily, or allow offline/queued transfers up to a small risk threshold (e.g., $\$50$ limit).

---

## 6. Critical Interview Choices & Answers

Use these exact Q&A patterns when the interviewer challenges your design choices.

### Choice 1: "Should we make this system Active-Active or Active-Passive?"
* **Answer:** *"It depends on our RPO/RTO requirements and data consistency model. If this is a financial ledger or inventory system requiring strict ACID guarantees with zero data loss ($\text{RPO}=0$), I recommend **Active-Passive across regions** (with synchronous replication across AZs inside the primary region) to avoid cross-region consensus latency and write conflicts. However, if this is a low-latency global consumer service (like messaging, social feed, or ride-hailing) where availability and $<50\text{ms}$ latency trump immediate global consistency, I recommend **Active-Active with Home-Region User Pinning**."*

### Choice 2: "How do we handle database writes in Active-Active without data corruption?"
* **Answer:** *"We have three tiers depending on the data entity:*
    1. *For **user-owned data** (profiles, orders), we use **Home-Region Routing** via an Edge Routing Table—every user is pinned to one primary region for writes, eliminating concurrent write conflicts.*
    2. *For **counters/metrics/likes**, we use **CRDTs** (specifically PN-Counters) so increments in multiple regions merge cleanly.*
    3. *For **globally contended unique resources** (e.g., booking the last airline seat), we either route that specific SKU partition to a single leader region or use distributed consensus (Spanner/CockroachDB) and accept the $\sim 100\text{ms}$ cross-region RTT."*

### Choice 3: "How do we prevent DNS caching from ruining our RTO during failover?"
* **Answer:** *"Standard DNS TTLs (even set to $30\text{s}$) are notoriously ignored by rogue ISP resolvers and mobile OS caches, leading to $5\text{–}15\text{ minutes}$ of blackholed traffic. Instead of relying solely on DNS failover, I would place an **Anycast BGP Edge Proxy** (like Cloudflare, AWS Global Accelerator, or Google Cloud Load Balancing) in front of our regions. Anycast routes traffic to a static IP and shifts packets to healthy regions within $1\text{–}3\text{ seconds}$ at the network layer without waiting for client DNS expiration."*

### Choice 4: "In Active-Passive, how do we prevent split-brain when automating failover?"
* **Answer:** *"Automated failover between two nodes is dangerous without a tie-breaker. I would deploy a **3-node quorum control plane** across 3 separate regions/AZs (e.g., etcd or ZooKeeper). Failover only executes when a strict majority ($2/3$) agrees the primary is unreachable, combined with **epoch-based fencing tokens** on the storage layer so any late writes from a zombie primary are rejected."*

---

## 7. Pros & Cons Breakdown

| Dimension | Active-Passive | Active-Active |
| :--- | :--- | :--- |
| **Data Consistency** | **Strong Consistency** is straightforward (single writer). | **Eventual / Causal Consistency** is standard; strong consistency incurs high latency. |
| **Operational Complexity** | **Low to Moderate.** Standard single-leader DB topologies; predictable debugging. | **Very High.** Requires conflict resolution, bi-directional replication, clock sync, and distributed tracing. |
| **Failover Time (RTO)** | **Seconds to Minutes** (requires health check timeout + DB promotion + cache warm-up). | **Near-Zero ($<1\text{s}$ to a few seconds)**; surviving nodes are already warm and serving traffic. |
| **Data Loss (RPO)** | $0$ (if sync) or seconds (if async cross-region). | Near $0$, though concurrent conflicting writes may resolve via LWW/merge rules. |
| **Global Latency** | Higher for users geographically distant from the Active region. | Optimal; users always connect to their geographically closest region. |
| **Infrastructure Cost** | Standby resources sit idle (wasted compute), unless running "Pilot Light" (which increases RTO). | High baseline cost (requires $\ge 50\%$ headroom across regions to survive failover + cross-region egress fees). |
| **Testing & Confidence** | **Risky Failovers.** Passive path often suffers from "configuration drift" and fails when finally tested in an outage. | **Battle-Tested Daily.** Both regions handle live production traffic 24/7; failover is just load shifting. |

---

## 8. Real-World Case Studies

### 1. Netflix (Active-Active Multi-Region on AWS)
* **Architecture:** Netflix runs Active-Active across multiple AWS regions (`us-east-1`, `us-west-2`, `eu-west-1`).
* **Key Design Choices:**
    * Uses **Zuul** at the edge + **Route53** latency-based routing to direct clients to the nearest region.
    * Uses **Apache Cassandra** with multi-region asynchronous replication (`LOCAL_QUORUM` reads/writes) for viewing history and user state.
    * **Chaos Engineering (Chaos Kong):** Netflix periodically simulates an entire AWS region failure in production to verify that surviving regions handle the traffic spike, caches warm up gracefully, and non-critical microservices shed load.

### 2. Stripe / Financial Payment Gateways (Active-Passive / Cell-Based Strong Consistency)
* **Architecture:** Financial ledgers cannot tolerate double-spending or split-brain overwrites.
* **Key Design Choices:**
    * Uses **Active-Passive** per database shard/cell with **synchronous replication across Availability Zones** ($\text{RPO}=0$) and semi-synchronous/monitored replication to a DR region.
    * Implements strict **Idempotency Keys** on every API write request so that if a failover occurs mid-transaction, client retries safely return the original result without double-charging.

### 3. Uber (Active-Active with City/Geofence Partitioning)
* **Architecture:** Ride-hailing is inherently localized—a rider in Bengaluru does not match with a driver in San Francisco.
* **Key Design Choices:**
    * Uber shards/pins live dispatch state by **City / Geofence** to the closest active data center.
    * Both US-East and US-West data centers are **Active-Active**, each actively managing their respective cities while maintaining hot state backups for the other's cities to enable rapid city-level failover.

---

## 9. System Design Interview Cheat Sheet

When presenting your architecture in the final 10 minutes of an interview, use this checklist:

1. **State the Topology Clearly:** *"We will use an Active-Active compute tier with Home-Region Pinned Active-Active storage."*
2. **Quantify Headroom:** *"Each of our 2 regions will operate at $45\%$ steady-state capacity so either region can absorb $90\%$ of global peak traffic during a regional outage."*
3. **Address the Network Edge:** *"We will use Anycast Global Load Balancing rather than DNS-only failover to achieve a $<5\text{s}$ RTO."*
4. **Protect the Database:** *"During failover, cold caches will spike DB reads; we will enforce token-bucket rate limiting and shed non-critical read traffic at the API Gateway."*
5. **Define RPO/RTO Explicitly:** *"Cross-AZ synchronous replication guarantees $\text{RPO}=0$ for single-AZ failures; cross-region asynchronous replication yields an $\text{RPO} < 500\text{ms}$ for full-region disasters."*