# High-Level Design (HLD): UPI Payment System (GPay / PhonePe / Paytm Architecture)

> **Design Scope & Context:** This document presents an end-to-end High-Level Design of a consumer-facing **UPI Payment Application & Payment Service Provider (PSP) Orchestration Platform** (modeled after Google Pay, PhonePe, and Paytm) integrating with the **National Payments Corporation of India (NPCI) UPI Switch** and **Remitter / Beneficiary Core Banking Systems (CBS)**. All figures are calibrated to real-world UPI scale (over **24–25 billion monthly transactions** and **800+ million daily transactions** in late 2026, with micro-payments driving high TPS and bursty traffic).

---

## Visual Design Palette for Mermaid Diagrams

All Mermaid diagrams in this specification use a curated, high-contrast, color-accessible palette designed for clear visual hierarchy:

| Role / Layer | Fill Color | Border / Stroke | Text Color | Usage |
| :--- | :--- | :--- | :--- | :--- |
| **Client / Edge / Gateway** | `#E0F2FE` (Sky Tint) | `#0284C7` (Deep Azure) | `#0F172A` (Slate Ink) | Mobile clients, API Gateways, WAF, Rate Limiters |
| **Orchestration & Core Services** | `#EEF2FF` (Indigo Tint) | `#4F46E5` (Royal Indigo) | `#1E1B4B` (Deep Indigo) | Payment Orchestrator, Idempotency, Ledger/State |
| **Async / Queues / Streaming** | `#FEF3C7` (Amber Tint) | `#D97706` (Warm Amber) | `#451A03` (Dark Espresso) | Kafka, DLQs, Reconciliation & Webhook Workers |
| **Databases & Caching** | `#DCFCE7` (Emerald Tint) | `#059669` (Emerald Green) | `#064E3B` (Forest Dark) | Sharded SQL/NewSQL Ledger, Redis Cluster, KV Stores |
| **External / Bank / NPCI** | `#FCE7F3` (Rose Tint) | `#DB2777` (Magenta Rose) | `#500724` (Berry Dark) | NPCI Switch, Remitter CBS, Beneficiary CBS |
| **Failure / Circuit Breaker / Alert** | `#FEE2E2` (Coral Tint) | `#DC2626` (Crimson Red) | `#450A0A` (Dark Crimson) | Degraded paths, Fallbacks, Circuit Open states |

---

## Table of Contents

1. [Concept of HLD, Architectural Decision-Making & Choices](#1-concept-of-hld-architectural-decision-making--choices)
2. [Back-of-the-Envelope Calculations](#2-back-of-the-envelope-calculations)
3. [Latency, Throttling, Rate Limiting, TPS & RPS](#3-latency-throttling-rate-limiting-tps--rps)
4. [Database Choices & Storage Architecture](#4-database-choices--storage-architecture)
5. [Scaling Strategy](#5-scaling-strategy)
6. [Resilience, Fault Tolerance & Reconciliation](#6-resilience-fault-tolerance--reconciliation)

---

## 1. Concept of HLD, Architectural Decision-Making & Choices

### 1.1 What HLD Solves in a UPI Payment System
**High-Level Design (HLD)** defines the macroscopic system boundaries, component responsibilities, communication protocols, state transitions, data ownership, and failure isolation strategies *before* writing low-level class or schema code. In a UPI ecosystem, the consumer app + PSP backend sits between **unreliable mobile networks** and **strictly consistent financial rails (NPCI & Core Banking Systems)**.

Key architectural responsibilities:
1. **Intent & VPA Resolution:** Translating human-readable Virtual Payment Addresses (e.g., `alice@okaxis` or QR payloads) into routable bank account metadata and PSP endpoints.
2. **Cryptographic & Device Trust:** Enforcing device binding, SIM binding, biometric/MPIN authentication, and encrypted payload transport so the backend never sees raw MPINs in plaintext.
3. **State Machine & Idempotency:** Tracking every transaction through deterministic states (`INITIATED` $\rightarrow$ `PENDING_NPCI` $\rightarrow$ `DEBIT_SUCCESS` / `CREDIT_PENDING` $\rightarrow$ `SUCCESS` / `FAILED` / `DEEMED_SUCCESS`) while preventing duplicate charges on retries.
4. **Decoupled Side Effects:** Keeping the synchronous payment path lean while pushing notifications, cashback/rewards, merchant webhooks, analytics, and EOD/intraday settlement reconciliation to asynchronous pipelines.

### 1.2 End-to-End HLD Architecture Diagram

```mermaid
flowchart TB
    classDef client fill:#E0F2FE,stroke:#0284C7,stroke-width:2px,color:#0F172A
    classDef orch fill:#EEF2FF,stroke:#4F46E5,stroke-width:2px,color:#1E1B4B
    classDef queue fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#451A03
    classDef db fill:#DCFCE7,stroke:#059669,stroke-width:2px,color:#064E3B
    classDef ext fill:#FCE7F3,stroke:#DB2777,stroke-width:2px,color:#500724
    classDef alert fill:#FEE2E2,stroke:#DC2626,stroke-width:2px,color:#450A0A

    subgraph EDGE["Client & Edge Layer"]
        APP["UPI Mobile App<br/>(Device Binding, QR, Intent)"]:::client
        GW["API Gateway & WAF<br/>(mTLS, Auth, Rate Limiter)"]:::client
    end

    subgraph CORE["PSP & Payment Orchestration Layer"]
        VPA["VPA & Mandate<br/>Service"]:::orch
        ORCH["Payment Orchestrator<br/>(State Machine & Saga)"]:::orch
        IDEMP["Idempotency &<br/>Lock Guard"]:::orch
        RISK["Real-Time Risk &<br/>Fraud Engine"]:::orch
    end

    subgraph DATA["Data & Cache Layer"]
        REDIS[("Redis Cluster<br/>(Rate Limit, Idempotency,<br/>Hot VPA Cache)")]:::db
        TXN_DB[("Sharded NewSQL / SQL<br/>(Transaction State &<br/>Audit Journal)")]:::db
        OLAP[("Data Lake / Analytics<br/>(Recon, BI, ML Features)")]:::db
    end

    subgraph ASYNC["Async Event & Worker Layer"]
        KAFKA["Kafka Event Bus<br/>(Partitioned by TxnID)"]:::queue
        RECON["Recon & Status<br/>Poller Workers"]:::queue
        NOTIF["Rewards, Alerts &<br/>Webhook Workers"]:::queue
        DLQ["Dead Letter Queue<br/>& Manual Ops"]:::alert
    end

    subgraph RAILS["External Payment Rails"]
        NPCI["NPCI UPI Switch"]:::ext
        CBS["Remitter & Beneficiary<br/>Core Banking (CBS)"]:::ext
    end

    APP -->|"HTTPS / JSON"| GW
    GW --> VPA
    GW --> ORCH
    ORCH --> IDEMP
    IDEMP <-->|"Atomic Set/Get"| REDIS
    ORCH --> RISK
    RISK <-->|"Velocity Counters"| REDIS
    VPA <-->|"Cached Lookup"| REDIS
    VPA <--> TXN_DB
    ORCH <-->|"ACID State Transitions"| TXN_DB
    ORCH -->|"ISO / UPI XML-JSON over TLS"| NPCI
    NPCI <-->|"Clearing & Settlement"| CBS
    ORCH -.->|"Publish Txn Events"| KAFKA
    KAFKA --> RECON
    KAFKA --> NOTIF
    RECON -->|"CheckTxn Status"| NPCI
    RECON -.->|"Exhausted Retries"| DLQ
    KAFKA -.->|"CDC / Batch Stream"| OLAP
```

### 1.3 Key Architectural Decisions & Trade-Offs

| Decision Area | Chosen Approach | Alternatives Considered | Why This Choice Wins & Trade-Offs |
| :--- | :--- | :--- | :--- |
| **Orchestration Pattern** | **Centralized Payment Orchestrator (State Machine + Saga)** | Pure Choreography (event-driven ping-pong across services) | Payment flows require strict step ordering (`Validate` $\rightarrow$ `Risk Check` $\rightarrow$ `Persist INITIATED` $\rightarrow$ `Call NPCI` $\rightarrow$ `Update Terminal State`) and clear timeout handling. Orchestration gives single-place visibility; trade-off is careful scaling of the orchestrator tier. |
| **Sync vs. Async Split** | **Synchronous critical path** for user intent-to-NPCI response; **Asynchronous** for receipts, cashback, webhooks, and reconciliation | Fully synchronous end-to-end including rewards/webhooks | Keeps p99 user latency low and isolates downstream delays (e.g., a slow merchant webhook or rewards engine cannot stall a payment). Trade-off: eventual consistency for secondary perks/notifications. |
| **Idempotency Enforcement** | **Client-generated `idempotency_key` (`txn_id`)** checked atomically in Redis + unique constraint in DB | Server-generated IDs only | Mobile apps retry aggressively over flaky cellular networks. A client-supplied `idempotency_key` guarantees retries return the exact prior outcome without double-charging. |
| **External Call Isolation** | **Bulkheads, Circuit Breakers & Bounded Timeouts** per bank/API type | Shared thread pools & unbounded retries | A single slow issuer bank or NPCI API degradation would exhaust threads across the entire PSP if unisolated. Bulkheads contain blast radius; trade-off is extra configuration and monitoring overhead. |
| **Unknown / Timeout Outcome Handling** | **Explicit `PENDING` / `DEEMED` state + asynchronous status polling (`ChkTxn`) + EOD/intraday settlement recon** | Auto-failing or auto-retrying immediately on timeout | Retrying a timed-out payment blindly risks double debit if NPCI actually processed it. Marking `PENDING` and polling preserves financial correctness while surfacing honest UX status. |

### 1.4 Section 1 Follow-Up Questions & Answers

1. **Q: Why not use two-phase commit (2PC / XA transactions) across the PSP database, NPCI, and Core Banking Systems?**
    * **A:** 2PC requires holding locks across network boundaries and external systems you do not control (NPCI and banks), which destroys throughput, increases lock contention, and blocks progress if any participant coordinator fails. Financial systems use **local ACID transactions + state machines + compensating/reconciliation workflows** instead.
2. **Q: What is the difference between a UPI App (TPAP), a PSP (Payment Service Provider), and an Issuer/Remitter Bank?**
    * **A:** A **TPAP** (like GPay/PhonePe/Paytm in many flows) provides the consumer interface and manages user experience; a **PSP** connects to the NPCI UPI switch, handles VPA/mandate/transaction routing, and onboard merchants/users; **Issuer/Remitter Banks** hold the actual customer accounts, verify MPINs via cryptographic keys, and debit/credit balances in their Core Banking System (CBS).
3. **Q: Why does a UPI payment app never store or log the user's MPIN in clear text or even hash it on the PSP backend?**
    * **A:** MPIN entry happens inside a secure UI/key-exchange flow using NPCI/bank public keys so the credential block is encrypted for the issuer/NPCI cryptographic domain. Avoiding MPIN exposure on PSP servers dramatically reduces PCI/security compliance blast radius and credential-theft risk.

---

## 2. Back-of-the-Envelope Calculations

### 2.1 Workload Assumptions (Calibrated to Real-World Scale)
Using real-world UPI benchmarks (over **24–25 billion monthly transactions** and **~800+ million daily transactions** in late 2026, with micro-payments keeping average ticket size modest around `₹1,200–₹1,300`):
* **Total Daily Transactions (System-wide UPI):** $800\text{ million/day}$ ($8 \times 10^8$)
* **Target PSP Market Share (e.g., a major consumer UPI app/PSP):** $25\%$ of total volume
  $$\text{PSP Daily Txns} = 0.25 \times 8 \times 10^8 = 2 \times 10^8\text{ txns/day (200M/day)}$$
* **Average PSP TPS (over $86,400\text{ seconds/day}$):**
  $$\text{Avg TPS} = \frac{2 \times 10^8}{86,400} \approx 2,315\text{ TPS}$$
* **Peak-to-Average Multiplier:** UPI exhibits sharp spikes during lunch/evening commutes, salary days, festivals, and flash sales. Assuming a **$5\times$ burst factor** over daily average (and accounting for sub-second micro-bursts):
  $$\text{Sustained Peak TPS} = 5 \times 2,315 \approx 11,575\text{ TPS (design target: } 12,000\text{–}15,000\text{ TPS)}$$
  *(System-wide UPI peak capacity targets are commonly engineered in the **10,000+ TPS** range across ecosystem participants during burst windows.)*

### 2.2 Storage & Bandwidth Estimates
Let's estimate storage for the **PSP's Transaction & Audit Record** (assuming a rich JSON/protobuf/row record with `txn_id`, `payer_vpa`, `payee_vpa`, `amount`, `currency`, `status`, `npci_rrn`, `timestamps`, `device_id`, `metadata` $\approx 2\text{ KB}$ per transaction):

* **Daily Transaction Log Growth (PSP):**
  $$2 \times 10^8\text{ txns/day} \times 2\text{ KB} = 4 \times 10^8\text{ KB/day} = 400\text{ GB/day}$$
* **Annual Hot/Warm Transaction Storage:**
  $$400\text{ GB/day} \times 365\text{ days} \approx 146\text{ TB/year}$$
* **With Indexes & Replication ($2.5\times$ amplification for secondary indexes + HA replicas):**
  $$146\text{ TB} \times 2.5 \approx 365\text{ TB/year}$$
* **Cold Archival Storage (Regulatory / Audit Retention, e.g., 5–10 years in object storage):**
  $$\approx 0.73\text{ PB (5 years)} \text{ to } 1.46\text{ PB (10 years)} \text{ raw, or } \sim 250\text{–}500\text{ TB compressed (Parquet/Zstd)}$$

### 2.3 Network Bandwidth Estimates
* **Ingress & Egress Payload per Transaction:** Request + response JSON/TLS overhead $\approx 4\text{ KB}$ total per transaction.
* **At Peak ($12,000\text{ TPS}$):**
  $$\text{Peak Bandwidth} = 12,000 \times 4\text{ KB/s} = 48,000\text{ KB/s} \approx 48\text{ MB/s} \approx 384\text{ Mbps (before TLS/HTTP framing)}$$
  With TLS overhead, burst headroom, and internal service-to-service hops (typically $3\times$–$4\times$ internal fan-out), provision **2–5 Gbps** per availability zone with comfortable burst margin.

### 2.4 Summary Sizing Table

| Metric | Formula / Basis | Estimated Value |
| :--- | :--- | :--- |
| **PSP Daily Transactions** | $25\%$ of $800\text{M/day}$ UPI volume | **200 Million / day** |
| **Average PSP TPS** | $200\text{M} / 86,400\text{s}$ | **~2,315 TPS** |
| **Peak PSP TPS (Design Target)** | $5\times$ average + burst headroom | **12,000 – 15,000 TPS** |
| **Raw Daily Transaction Data** | $200\text{M} \times 2\text{ KB}$ | **~400 GB / day** |
| **Yearly Raw / Replicated Storage** | $400\text{ GB} \times 365$ ($\times 2.5$ w/ indexes & replicas) | **~146 TB raw / ~365 TB replicated** |
| **Peak Edge Throughput** | $12,000\text{ TPS} \times 4\text{ KB}$ | **~48 MB/s (~384 Mbps+ w/ TLS)** |

### 2.5 Section 2 Follow-Up Questions & Answers

1. **Q: Why do we size for peak burst TPS rather than average TPS in UPI?**
    * **A:** Average TPS hides sharp concentration during peak windows (such as evening commute/merchant hours, month-end/salary days, and major sales/festivals). During a burst, queues fill up and tail latency spikes; sizing for peak + headroom prevents cascading timeouts.
2. **Q: Why does micro-payment growth (`₹10`–`₹500` everyday purchases) hurt infrastructure cost efficiency?**
    * **A:** Every transaction—whether for `₹15` tea or `₹50,000` rent—consumes roughly the same compute, network, cryptographic, database write, and monitoring overhead. When average ticket size drops while transaction count rises, cost per rupee moved increases unless per-transaction unit cost is tightly engineered.
3. **Q: How do you separate "hot" operational data from "cold" compliance data in your storage math?**
    * **A:** Recent transactions (e.g., last 30–90 days) stay in low-latency sharded OLTP storage for user history, dispute lookup, and active reconciliation; older records are partitioned/archived to compressed object storage (e.g., S3/GCS) while preserving immutable auditability.

---

## 3. Latency, Throttling, Rate Limiting, TPS & RPS

### 3.1 Clarifying TPS vs. RPS and Latency Budgets
* **RPS (Requests Per Second):** All HTTP/gRPC requests hitting the edge/API layer—including app opens, home screen feeds, balance checks, VPA lookups, transaction status polls, and payment initiations. A single payment journey can generate **3 to 8 RPS** of supporting/status/lookup calls per actual financial transaction!
* **TPS (Transactions Per Second):** Actual financial payment state transitions/executions processed through the orchestration/payment rail.
* **Latency Targets (PSP Orchestration Layer, excluding external bank/NPCI delays):**
    * **p50:** $30\text{–}60\text{ ms}$
    * **p95:** $100\text{–}180\text{ ms}$
    * **p99:** $< 250\text{–}350\text{ ms}$ (internal orchestration overhead; end-to-end user perceived latency also depends on NPCI and remitter/beneficiary CBS response times, often around $0.5\text{–}2.5\text{s}$ in healthy conditions).

### 3.2 Throttling vs. Rate Limiting
* **Rate Limiting (Client / User / Key Quota):** Caps how fast a specific caller (user ID, device ID, IP, merchant API key, or VPA) can make requests over a window (e.g., max 10 payment attempts/minute per user, or burst limit of 20 req/sec per IP). Protects against abuse, bot loops, brute-force/spam attempts, and accidental client retry storms. Returns `429 Too Many Requests` with `Retry-After`.
* **Throttling (System / Downstream Protection):** Dynamically slows down or sheds load when *internal services or external dependencies* (such as a specific bank CBS or NPCI API tier) approach saturation or enforce regulatory/operational pacing caps. Protects system stability and prevents cascading failures.

### 3.3 Rate Limiting & Throttling Pipeline Diagram

```mermaid
flowchart LR
    classDef client fill:#E0F2FE,stroke:#0284C7,stroke-width:2px,color:#0F172A
    classDef orch fill:#EEF2FF,stroke:#4F46E5,stroke-width:2px,color:#1E1B4B
    classDef db fill:#DCFCE7,stroke:#059669,stroke-width:2px,color:#064E3B
    classDef queue fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#451A03
    classDef alert fill:#FEE2E2,stroke:#DC2626,stroke-width:2px,color:#450A0A
    classDef ext fill:#FCE7F3,stroke:#DB2777,stroke-width:2px,color:#500724

    REQ["Incoming Request<br/>(User / Device / Merchant)"]:::client
    EDGE_RL["Edge Rate Limiter<br/>(Token Bucket / Sliding Window)"]:::orch
    REDIS_LUA[("Redis Cluster<br/>(Atomic Lua Script)")]:::db
    DROP["429 Too Many Requests<br/>+ Retry-After Header"]:::alert
    APP_THROTTLE["Service & Bank Throttler<br/>(Concurrency Cap & Queue)"]:::queue
    EXT_RAIL["NPCI / Bank CBS Rail"]:::ext

    REQ --> EDGE_RL
    EDGE_RL <-->|"Check & Decrement"| REDIS_LUA
    EDGE_RL -->|"Quota Exceeded"| DROP
    EDGE_RL -->|"Allowed"| APP_THROTTLE
    APP_THROTTLE -->|"Within Capacity"| EXT_RAIL
    APP_THROTTLE -->|"Bank/Rail Saturated"| DROP
```

### 3.4 Practical Throttling & Rate-Limiting Rules in UPI
1. **Per-User & Per-Device Velocity Limits:** Limit payment initiation bursts and repeated failed attempts to curb fraud, account probing, and UI double-tap loops.
2. **Non-Payment / Auxiliary API Pacing:** Non-financial or auxiliary actions (such as balance enquiries, status checks, or bulk/automated lookups) must be strictly rate-limited and spaced out so they do not crowd out real-time payment execution during peak hours.
3. **Per-Bank / Per-Downstream Concurrency Limits:** If Bank A's CBS slows from $150\text{ ms}$ to $3,000\text{ ms}$, throttle concurrent outbound calls to Bank A (or open a circuit breaker) while keeping traffic to healthy banks flowing.
4. **Jittered Exponential Backoff on Retries:** Clients and background pollers must add randomized jitter to backoff intervals so thousands of devices do not retry in lockstep (`thundering herd`) after a brief network blip.

### 3.5 Section 3 Follow-Up Questions & Answers

1. **Q: Why is RPS typically much higher than TPS in a consumer payment app?**
    * **A:** Users open the app, browse history, scan QRs, resolve VPAs, check balances, or poll pending transactions without completing a financial debit every time. Designing infrastructure only for TPS under-provisions API gateways, caches, and read paths.
2. **Q: Why use a Redis Lua script for distributed rate limiting instead of separate `GET` and `SET` calls?**
    * **A:** Separate `GET` and `SET` calls suffer from race conditions under high concurrency where multiple workers read the same counter before incrementing. A Redis Lua script executes atomically on the single-threaded command execution path, ensuring accurate token/window counters.
3. **Q: What happens if you apply a hard global rate limit when a single issuer bank is slow?**
    * **A:** A coarse global limit unnecessarily rejects payments for users of *healthy* banks. Instead, isolate limits and circuit breakers **per downstream bank/rail** so only the degraded path is throttled or shed.

---

## 4. Database Choices & Storage Architecture

### 4.1 Polyglot Persistence: Matching Data Types to Storage Engines
A single database rarely excels at every workload in a high-TPS payment system. We separate storage by access pattern and consistency requirement:

1. **Transactional Ledger / State Store (`Sharded NewSQL` or `Sharded PostgreSQL` with synchronous replication):**
    * **Stores:** Transaction master records (`txn_id`, `idempotency_key`, `status`, `amount`, `payer_vpa`, `payee_vpa`, `npci_rrn`, `version`), state transition audit history, and internal wallet/escrow/fee ledger entries (if applicable).
    * **Why:** Financial state transitions demand **ACID guarantees**, strong consistency on balance/state updates, unique constraints on `idempotency_key` / `txn_id`, and durable point-in-time recovery. Sharding by `txn_id` (or `user_id` for user-centric queries, with deterministic routing) distributes write throughput horizontally.
2. **Low-Latency Cache & Ephemeral State (`Redis Cluster`):**
    * **Stores:** Rate-limit counters, active idempotency keys/responses, hot VPA-to-PSP resolution mappings, device/session trust flags, and short-lived risk velocity counters.
    * **Why:** Sub-millisecond reads/writes and atomic operations absorb high-RPS bursts before hitting primary SQL shards.
3. **User Profile, Linked Accounts & Mandates (`Relational DB / NewSQL`):**
    * **Stores:** Masked account references, bank handle metadata, Autopay mandates, and user preferences.
    * **Why:** Structured relational integrity with manageable write volume compared to raw transactions.
4. **Analytics, ML Fraud Features & Reconciliation Warehouse (`Object Storage + Columnar/Analytical Engine`, e.g., Iceberg/Parquet + Trino/BigQuery/Snowflake):**
    * **Stores:** Historical transaction streams, bank settlement files, dispute/chargeback records, and telemetry.
    * **Why:** Heavy analytical scans, ML training, and multi-million-row reconciliation joins should never compete for IOPS or locks with live payment transactions.

### 4.2 Database & Data Flow Architecture

```mermaid
flowchart TB
    classDef orch fill:#EEF2FF,stroke:#4F46E5,stroke-width:2px,color:#1E1B4B
    classDef db fill:#DCFCE7,stroke:#059669,stroke-width:2px,color:#064E3B
    classDef queue fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#451A03

    ORCH["Payment Orchestrator"]:::orch
    REDIS[("Redis Cluster<br/>(Idempotency, Rate Limits,<br/>Hot VPA Cache)")]:::db

    subgraph SHARDS["Sharded Transactional DB (ACID)"]
        S1[("Shard 1<br/>(Primary + Sync Replica)")]:::db
        S2[("Shard 2<br/>(Primary + Sync Replica)")]:::db
        SN[("Shard N<br/>(Primary + Sync Replica)")]:::db
    end

    KAFKA["Kafka CDC / Event Stream"]:::queue
    LAKE[("Data Lakehouse<br/>(Parquet / Iceberg)<br/>Recon & Analytics")]:::db

    ORCH <-->|"Sub-ms Lookup / Lock"| REDIS
    ORCH -->|"Hash(txn_id) % N"| S1
    ORCH -->|"Hash(txn_id) % N"| S2
    ORCH -->|"Hash(txn_id) % N"| SN
    S1 -.->|"WAL / CDC Stream"| KAFKA
    S2 -.->|"WAL / CDC Stream"| KAFKA
    SN -.->|"WAL / CDC Stream"| KAFKA
    KAFKA --> LAKE
```

### 4.3 Double-Entry Ledger & State Machine Principles
* **Append-Only Immutable Entries:** Never overwrite historical financial entries silently; record state transitions and balance movements as immutable events/rows with timestamps and correlation IDs (`txn_id`, `npci_rrn`).
* **Optimistic Concurrency Control (`version` / CAS) or Conditional Updates:** Prevent lost updates when concurrent callbacks, timeouts, or status pollers try to transition a `PENDING` transaction. Only valid state transitions (e.g., `PENDING` $\rightarrow$ `SUCCESS` or `PENDING` $\rightarrow$ `FAILED`) are allowed; once terminal (`SUCCESS` or `FAILED`), transitions are guarded against accidental reversal outside explicit refund/reversal workflows.

### 4.4 Section 4 Follow-Up Questions & Answers

1. **Q: Why shard the primary transaction store by `txn_id` (or a hash of `txn_id`) instead of `timestamp`?**
    * **A:** Sharding by `timestamp` concentrates all live writes onto the newest shard ("hot shard"), causing write bottlenecks and lock contention. Hashing `txn_id` spreads live writes evenly across all shards.
2. **Q: How do you fetch "My Recent Transactions" for a user if transactions are sharded by `txn_id`?**
    * **A:** Maintain a secondary lookup index or user-transaction timeline/projection (sharded by `user_id` or served via an indexed read view/search/timeline store) updated asynchronously from transaction events, while using `txn_id` for authoritative single-transaction state lookups.
3. **Q: What happens if Redis goes down—does the entire payment system stop?**
    * **A:** Payment initiation should **not** hard-fail solely because a cache is unreachable if a safe fallback exists. You can fall back to database idempotency checks (with unique constraints) and degrade non-critical caches gracefully, while accepting slightly higher latency or tighter concurrency caps until Redis recovers.

---

## 5. Scaling Strategy

### 5.1 Stateless Horizontal Scaling vs. Stateful Bottlenecks
* **Stateless Tiers (API Gateway, Orchestrator Workers, Risk Evaluators, Notification Workers):** Scale horizontally via auto-scaling groups / Kubernetes based on CPU, memory, queue lag, and p99 latency. Keep no session state in local RAM so any instance can serve any request.
* **Stateful Tiers (Sharded Databases, Kafka, Redis):** Scale via **partitioning/sharding**, **read replicas**, **partition count expansion**, and **dedicated hardware/memory tiers**—always accompanied by load testing before peak events.

### 5.2 Multi-Region & Multi-AZ Topology
* **Active-Active Across Availability Zones (AZs):** Deploy stateless services, Redis clusters (with AZ-aware replicas), Kafka brokers, and DB nodes across at least 3 AZs within a primary region so a single AZ failure causes zero or minimal disruption.
* **Disaster Recovery (Active-Passive or Warm Standby Region):** Replicate critical state and event streams asynchronously to a secondary region with automated failover runbooks and defined **RPO** (Recovery Point Objective) and **RTO** (Recovery Time Objective).

### 5.3 Partitioning & Queue Scaling
* Partition Kafka topics by `txn_id` so all events for a single transaction arrive in strict order at the same consumer partition.
* Size consumer groups so partition count $\ge$ peak consumer worker count, and monitor **consumer lag** continuously as a primary scaling signal.

### 5.4 Section 5 Follow-Up Questions & Answers

1. **Q: Why is auto-scaling purely on average CPU utilization risky for a payment system?**
    * **A:** Payment services often become bottlenecked by **downstream I/O wait time, thread/connection pool exhaustion, lock contention, or queue lag** long before CPU hits 80%. Combine CPU metrics with p99 latency, active connections, and queue lag.
2. **Q: How do you handle sudden traffic spikes (e.g., festival or flash sale) when auto-scaling takes 1–2 minutes to spin up new pods?**
    * **A:** Keep **pre-warmed baseline capacity** above normal traffic, use predictive/scheduled scaling ahead of known peaks (festivals, salary days, evening hours), and rely on edge rate limiting and queues to absorb sudden bursts without dropping healthy requests.
3. **Q: Why partition Kafka by `txn_id` instead of round-robin?**
    * **A:** Round-robin scatters events of the same transaction across partitions, allowing a downstream consumer to process a `COMPLETED` event before an `INITIATED` event. Partitioning by `txn_id` guarantees per-transaction ordering.

---

## 6. Resilience, Fault Tolerance & Reconciliation

### 6.1 Failure Modes & How the System Survives Them
In real-world UPI operations, failures rarely happen in isolation—they often stem from **bank CBS slowdowns/outages, network partitions, timeout ambiguity, lock contention, and retry storms**.

1. **Timeout Ambiguity (`PENDING` State):**
    * If the PSP sends a debit/payment request to NPCI and the network times out before receiving a response, the PSP **cannot** immediately tell the user `FAILED` or `SUCCESS` with certainty.
    * It records `PENDING`, schedules asynchronous status checks (`ChkTxn` / status polling with backoff), and displays a clear in-progress/pending status.
2. **Circuit Breakers & Bulkheads:**
    * Wrap calls to external rails/banks in **circuit breakers** (Closed $\rightarrow$ Open $\rightarrow$ Half-Open). When a bank's error rate or latency crosses a threshold, open the circuit fast and return a clear temporary bank-unavailable message instead of waiting for timeout exhaustion.
    * Use **bulkheads** (isolated connection pools/semaphores per bank/endpoint) so one slow bank never starves threads needed for other banks.
3. **Idempotent Retries & Deduplication:**
    * Every external call and internal retry carries a deterministic reference (`txn_id` / `idempotency_key`). If a bank/NPCI returns a duplicate or late response after a timeout, the orchestrator reconciles it idempotently against the current state machine.
4. **Reconciliation Engine (Near-Real-Time + Daily Settlement Recon):**
    * Even with status polling, edge cases occur (dropped callbacks, partial batches, network splits).
    * A dedicated **Reconciliation Engine** compares PSP transaction logs against NPCI/bank settlement & status records, flags discrepancies (`DEEMED_SUCCESS`, missing credits/debits, stuck `PENDING` items), triggers automated resolution/refund/credit workflows where permitted, and routes anomalies to a **Dead Letter Queue (DLQ)** and human ops dashboards.

### 6.2 Payment State Machine & Reconciliation Flow

```mermaid
stateDiagram-v2
    direction LR
    classDef init fill:#E0F2FE,stroke:#0284C7,stroke-width:2px,color:#0F172A
    classDef pend fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#451A03
    classDef ok fill:#DCFCE7,stroke:#059669,stroke-width:2px,color:#064E3B
    classDef fail fill:#FEE2E2,stroke:#DC2626,stroke-width:2px,color:#450A0A

    [*] --> INITIATED: Validate & Persist Idempotency
    INITIATED --> PENDING: Dispatched to NPCI / Bank Rail
    INITIATED --> FAILED: Pre-Rail Validation / Risk Reject

    PENDING --> SUCCESS: Confirmed Credit / Success Ack
    PENDING --> FAILED: Confirmed Reject / Insufficient Funds
    PENDING --> PENDING: Timeout -> Backoff Status Poll (ChkTxn)

    SUCCESS --> RECONCILED: Settlement & Ledger Matched
    FAILED --> RECONCILED: Settlement & Ledger Matched
    PENDING --> RECONCILED: Recon Resolves Deemed / Refund
```

### 6.3 Observability & Chaos / GameDay Readiness
* **End-to-End Traceability:** Propagate a unique `trace_id` and `txn_id` across mobile client, gateway, orchestrator, Redis, DB, Kafka, and status pollers.
* **Golden Signals & Business SLIs:** Track payment success rate *by bank and VPA handle*, p50/p95/p99 latency per stage, `PENDING` rate, timeout rate, retry storm ratio, and Kafka consumer lag.
* **Chaos Testing / GameDays:** Regularly simulate single-AZ loss, injected bank latency spikes, Redis failover, and queue backpressure in staging/controlled drills to validate alerts and runbooks before major traffic events.

### 6.4 Section 6 Follow-Up Questions & Answers

1. **Q: Why is a "retry storm" dangerous during a partial bank or network outage?**
    * **A:** When requests start timing out, clients and services retry immediately, multiplying incoming load on already stressed or recovering components. Without rate limiting, concurrency caps, and jittered backoff, retries turn a minor slowdown into a full outage.
2. **Q: How does a reconciliation job work safely without mutating live transactions unpredictably?**
    * **A:** Reconciliation reads immutable transaction logs and settlement statements, computes state diffs in an isolated pipeline, and applies state updates or refund/adjustment actions through the **same idempotent state-machine/ledger commands** with full audit trails—never via ad-hoc manual SQL edits in production.
3. **Q: If a payment is `PENDING` and the user hits "Pay Again" on the app, what should happen?**
    * **A:** A *new* payment attempt should generate a *new* `idempotency_key` / `txn_id` (only after warning/showing the prior pending transaction so the user doesn't accidentally pay twice), while any *network retry of the original request* reuses the *original* `idempotency_key` so the original request is never double-executed.

---

## Quick Interview & Architecture Checklist

* **Start with clarity:** Separate user app/TPAP, PSP orchestration, NPCI switch, and remitter/beneficiary banks.
* **Quantify early:** State daily volume, average vs. peak TPS, storage growth, and p99 latency targets.
* **Protect the core path:** Keep payment orchestration synchronous and lean; push notifications, rewards, analytics, and reconciliation to async queues/pipelines.
* **Embrace ambiguity:** Treat network timeouts as `PENDING`, enforce idempotency everywhere, isolate downstream bank failures with circuit breakers/bulkheads, and back everything with reconciliation.