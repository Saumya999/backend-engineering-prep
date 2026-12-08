# Idempotency & Exactly-Once Processing

---

## 1. Core Concepts & Definitions

### Delivery Guarantees
* **At-Most-Once:** Fire-and-forget. Messages/requests are sent once; if a failure occurs, they are lost (e.g., UDP, non-critical metrics).
* **At-Least-Once:** Sender retries until an acknowledgment (`ACK`) is received. Prevents data loss, **introduces duplicates** when an `ACK` is lost or delayed in transit.
* **Effectively-Once (Practically Exactly-Once):** True physical exactly-once delivery across an unreliable distributed network is mathematically impossible (Two Generals' Problem). Instead, systems achieve **Effectively-Once Processing** via:
  $$\text{At-Least-Once Delivery} + \text{Idempotent Consumer / State Mutation} = \text{Effectively-Once Processing}$$

### Idempotency vs. Deduplication
* **Idempotency ($f(f(x)) = f(x)$):** Applying an operation multiple times produces the exact same system state as applying it once.
    * *Naturally Idempotent:* `SET balance = 100`, `DELETE FROM users WHERE id = 5`.
    * *Non-Idempotent (Requires Engineering):* `UPDATE balance = balance - 50`, `POST /payments`.
* **Deduplication:** Identifying and dropping duplicate messages before execution. Deduplication is a specific mechanism used to achieve idempotency.

### Idempotency Key Anatomy
A client-generated unique token (UUIDv4 or ULID) passed via HTTP header (`Idempotency-Key: <token>`) or event metadata.
* **Composite Scope:** `(tenant_id, user_id, idempotency_key)` to prevent cross-tenant collisions or malicious key squatting.
* **Payload Fingerprinting:** Store a SHA-256 hash of the canonicalized request payload alongside the key. If the same key arrives with a *different* payload hash, immediately reject with `422 Unprocessable Entity` or `409 Conflict`.

---

## 2. End-to-End Architecture Diagram

```
+--------+       1. POST /pay (Key: ULID-1)        +-------------------+
| Client | --------------------------------------> |    API Gateway    |
+--------+                                         | (Rate Limit/Auth) |
    ^                                              +-------------------+
    |                                                        |
    | 7. Return Cached/Fresh Response                        v
    |                                              +-------------------+
    +--------------------------------------------- |  Payment Service  |
                                                   +-------------------+
                                                      |             |
                      2. SETNX Key:ULID-1             |             | 4. Local ACID TX:
                         State=IN_PROGRESS            |             |    - Debit Ledger
                         (TTL: 60s)                   v             |    - Insert Outbox
                                             +--------------+       |    - Update Key=COMPLETED
                                             |    Redis     |       v
                                             | (Fast Guard) |  +------------------------+
                                             +--------------+  |   Primary SQL DB       |
                                                               | (ACID + Outbox Table)  |
                                                               +------------------------+
                                                                            |
                                                                            | 5. CDC (Debezium)
                                                                            v
+-------------------+     6. Idempotent Consume    +------------------------+
| Downstream Ledger | <--------------------------- |   Kafka (Idempotent    |
|  (Deduplicates    |     (Checks event_id in      |   Producer + EOS)      |
|   via event_id)   |      processed_events tbl)   +------------------------+
+-------------------+
```

---

## 3. Critical System Design Choices (Trade-offs & Decisions)

### Choice 1: Where to Store Idempotency State?
**Decision:** **Hybrid Architecture (Redis as Fast Guard + Primary Relational DB for ACID Commit).**

| Option | Pros | Cons | Verdict |
| :--- | :--- | :--- | :--- |
| **Redis Only** | Sub-millisecond latency ($\sim 1\text{ms}$); high write throughput; native TTL eviction. | Risk of data loss on failover (async replication); split-brain between Redis state and DB transaction. | **Rejected** for financial/critical mutations. |
| **RDBMS Only** | Full ACID guarantees; commits in the exact same transaction as business data. | High row-lock contention under concurrent retries; slower read/write ($\sim 5\text{–}15\text{ms}$); requires batch TTL cleanup jobs. | **Acceptable** for low-to-medium QPS ($<2,000\text{ TPS}$). |
| **Hybrid (Redis + RDBMS)** | Redis absorbs concurrent duplicate bursts at $\sim 1\text{ms}$; RDBMS guarantees durable ACID persistence. | Higher operational complexity; requires handling Redis cache misses/evictions gracefully via DB fallback. | **Chosen** for high-scale production systems. |

---

### Choice 2: Handling Concurrent Duplicate Requests (Race Conditions)
**Scenario:** A client retries at $t = 50\text{ms}$ while the original request is still executing (takes $200\text{ms}$).

**Decision:** **Pessimistic Lease (`IN_PROGRESS` State) + `409 Conflict` (with `Retry-After` header) & Fencing Tokens.**

* **Execution Flow:**
    1. Execute atomic `SET key "IN_PROGRESS:<fencing_token>" NX EX 60` in Redis.
    2. If key exists and status is `COMPLETED`, return stored HTTP status code and response payload immediately.
    3. If key exists and status is `IN_PROGRESS`, reject immediately with `409 Conflict` and header `Retry-After: 1` (prevents thread exhaustion from holding connections open).
* **Pros:** Prevents double execution during in-flight processing; protects primary DB from connection pool exhaustion.
* **Cons:** Requires a lease timeout (`EX 60`) in case the worker crashes mid-flight. If a paused/GC-stalled worker wakes up after $60\text{s}$, a **fencing token** (monotonically increasing epoch/version checked on DB write) prevents zombie overwrites.

---

### Choice 3: Dual-Write Problem (DB Mutation + Event Publishing)
**Scenario:** Service commits payment to DB, then crashes before publishing `PaymentSucceeded` to Kafka.

**Decision:** **Transactional Outbox Pattern + Change Data Capture (CDC via Debezium).**

| Option | Pros | Cons | Verdict |
| :--- | :--- | :--- | :--- |
| **Two-Phase Commit (2PC / XA)** | Strong consistency across DB and broker. | Blocks locks across network; poor throughput; Kafka does not natively participate in XA transactions with SQL DBs. | **Rejected** |
| **Publish-then-Commit** | Simple implementation. | Ghost events published if DB transaction rolls back. | **Rejected** |
| **Transactional Outbox + CDC** | Atomic local DB write (`ledger` + `outbox`); zero message loss; decouples broker availability. | At-least-once delivery to Kafka (requires downstream consumer idempotency); slight CDC lag ($\sim 10\text{–}50\text{ms}$). | **Chosen** |

---

### Choice 4: Kafka Producer & Stream Processing Guarantees
**Decision:** **Idempotent Producer (`enable.idempotence=true`) + Transactional API (`isolation.level=read_committed`) for Stream-to-Stream; Consumer-Side DB Deduplication for External Sinks.**

* **Broker Deduplication Mechanism:** Kafka assigns each producer a `Producer ID (PID)` and monotonically increasing `Sequence Number (SeqNum)` per partition. The broker drops duplicates if $\text{SeqNum} \le \text{last\_committed\_seq}$.
* **External Sink Rule:** Kafka transactions **cannot** span external systems (e.g., PostgreSQL, Stripe API). Therefore, the consumer must insert `(event_id, processed_at)` into a `processed_events` table inside the **same local ACID DB transaction** as the business mutation.

---

### Choice 5: Key Generation Strategy & TTL Retention
**Decision:** **Client-Generated ULID with a 24-to-72 Hour Retention Window.**

* **Why Client-Generated?** If the server generates the key, a network timeout during the initial `POST` leaves the client without a key to retry safely.
* **Why ULID over UUIDv4 for DB Primary Keys?** UUIDv4 is completely random, causing severe B-Tree index fragmentation and page splits in MySQL/PostgreSQL. ULID is 128-bit and lexicographically sortable by timestamp, preserving sequential B-Tree inserts.
* **Retention Window:** **24 hours** for standard APIs; **72 hours to 7 days** for payment gateways (to accommodate weekend/bank batch retries). Requests reusing an expired key are treated as new requests (or rejected if the client sends an explicit `X-Request-Timestamp` older than the TTL).

---

## 4. Back-of-the-Envelope Calculations & Numerical Sizing

Assume a high-scale payment processing platform with the following traffic profile:
* **Peak Write Traffic:** $10,000\text{ TPS}$ (Transactions Per Second)
* **Retry / Duplicate Rate:** $5\%$ under normal conditions ($500\text{ dup TPS}$), spiking to $30\%$ during downstream degradation ($3,000\text{ dup TPS}$)
* **Idempotency Retention Window (TTL):** $24\text{ hours}$ ($86,400\text{ seconds}$)

### 1. Storage Capacity Calculation (24-Hour Window)
* **Total Unique Keys per Day:**
  $$10,000\text{ req/s} \times 86,400\text{ s/day} = 8.64 \times 10^8\text{ keys/day (864 Million keys)}$$
* **Record Size Breakdown:**
    * `idempotency_key` (ULID): $16\text{ bytes}$ (binary) or $26\text{ bytes}$ (string)
    * `tenant_id` + `user_id`: $16\text{ bytes}$
    * `payload_hash` (SHA-256): $32\text{ bytes}$
    * `status` + `http_code` + `fencing_token`: $16\text{ bytes}$
    * `cached_response_body` (compressed JSON): $\sim 512\text{ bytes}$
    * DB/Redis metadata & index overhead: $\sim 128\text{ bytes}$
    * **Total Size per Record:** $\approx 720\text{ bytes}$
* **Total Storage Required:**
  $$8.64 \times 10^8\text{ keys} \times 720\text{ bytes} \approx 622\text{ GB/day}$$
    * *Optimization:* Store only lightweight state (`status`, `hash`, `fencing_token` $\approx 128\text{ bytes}$) in Redis ($\sim 110\text{ GB}$ RAM across a sharded Redis cluster), and store the full $512\text{ byte}$ response payload in partitioned SQL tables (dropped hourly via `DROP TABLE` / partition truncation to avoid `VACUUM` overhead).

### 2. Throughput & IOPS Calculation
* **Redis Operations (Normal vs. Storm):**
    * Normal: $10,000\text{ SETNX} + 10,000\text{ SET (update)} + 500\text{ GET (dups)} = 20,500\text{ IOPS}$.
    * Retry Storm ($30\%$ dups): $10,000\text{ SETNX} + 10,000\text{ SET} + 3,000\text{ GET} = 23,000\text{ IOPS}$.
    * *Sizing:* A single Redis shard handles $\sim 80,000\text{–}100,000\text{ OPS}$. A **6-shard Redis Cluster** (3 primaries + 3 replicas) easily absorbs $300,000+\text{ OPS}$ with $< 1\text{ms}$ latency.
* **Primary SQL Database Writes:**
    * Only unique requests ($10,000\text{ TPS}$) hit the primary SQL DB; all $3,000\text{ duplicate TPS}$ are short-circuited at Redis, saving **$23\%$ of primary DB write IOPS** during an outage.

### 3. Latency Budget Breakdown
Target end-to-end `p99` write latency: **$\le 50\text{ms}$**
* API Gateway (TLS + Auth + Rate Limit): $5\text{ms}$
* Redis `SETNX` (Fast Guard Check): $1.5\text{ms}$
* Primary SQL DB Local ACID Transaction (Ledger + Idempotency + Outbox): $18\text{ms}$
* Redis `SET` (Cache Final Response): $1.5\text{ms}$
* Network Hops & Serialization Overhead: $8\text{ms}$
* **Total `p99` Latency:** **$34\text{ms}$** (leaves $16\text{ms}$ buffer).
* **Duplicate Request `p99` Latency:** $5\text{ms (GW)} + 1.5\text{ms (Redis GET)} + 2\text{ms (Network)} = \mathbf{8.5\text{ms}}$ ($4\times$ faster than fresh writes).

---

## 5. Resilience, Throttling, Latency & Robustness Patterns

### 1. Throttling & Retry Storm Mitigation
Blind client retries amplify outages (thundering herd). Enforce strict retry hygiene:
* **Exponential Backoff with Full Jitter:**
  $$\text{sleep} = \text{random}(0, \min(\text{cap}, \text{base} \times 2^{\text{attempt}}))$$
* **Retry Budgets (Client & Gateway Side):** Cap retries at **$10\%$ of total active request volume** (inspired by Google SRE / Envoy). If retry ratio exceeds $10\%$, fail fast locally to prevent cascading collapse.
* **Token Bucket Rate Limiting per Tenant:** Apply rate limits *before* hitting the idempotency store, exempting `GET` checks on already-completed idempotency keys or giving them a separate, higher quota.

### 2. Robustness Against Edge Cases
* **Partial Failure (DB Commits, Redis Update Fails):**
    * If the SQL transaction commits (`COMPLETED`) but the subsequent Redis update fails, a retry hits Redis, sees `IN_PROGRESS` (or cache miss), and falls back to querying the SQL `idempotency_keys` table. The SQL table acts as the **Source of Truth**, self-healing Redis on read.
* **Non-Deterministic Side Effects (External Calls):**
    * Never hold a DB transaction open while calling a 3rd-party API (e.g., Visa/Mastercard).
    * **Pattern:**
        1. Commit state `PENDING_EXTERNAL` in DB + insert into Outbox.
        2. Asynchronous worker picks up task, sends **our** `idempotency_key` to the external provider.
        3. Reconcile external response in a separate ACID transaction (`COMPLETED` or `FAILED`).
* **Deterministic Error Caching vs. Transient Errors:**
    * **Cache (`COMPLETED`):** `2xx` success responses and deterministic `4xx` business errors (e.g., `402 Insufficient Funds`, `400 Invalid Currency`). Retrying these will never succeed.
    * **Do Not Cache (Delete Key / Rollback):** `5xx` internal server errors, DB deadlocks, or network timeouts. Delete the `IN_PROGRESS` key so the client's retry can cleanly execute the transaction.

### 3. Partitioning & Data Lifecycle Management
* **Time-Series Partitioning:** Partition the SQL `idempotency_keys` and `outbox` tables by **hourly or daily ranges** (`idempotency_keys_2026_12_08`).
* **Zero-Cost Expiration:** Instead of running `DELETE FROM idempotency_keys WHERE created_at < NOW() - INTERVAL '24 hours'` (which causes massive disk I/O, replication lag, and table bloat), execute `DROP TABLE idempotency_keys_2026_12_06`—an $O(1)$ metadata operation.

---

## 6. Real-World Industry Implementations

### 1. Stripe (Payment Intents API)
* **Mechanism:** Uses client-provided `Idempotency-Key` headers (UUIDv4) scoped to the merchant's API key, retained for **24 hours**.
* **Atomic Recovery Points:** Stripe breaks complex multi-step payment flows into atomic phases, saving recovery points in the DB. If a request crashes midway through charging a card, a retry resumes from the last committed atomic phase rather than restarting from scratch.
* **Concurrency:** Returns `409 Conflict` if an identical key is currently in flight.

### 2. Uber (Distributed Ledger & Trip Billing)
* **Mechanism:** Uses **Kafka + Apache Flink** with checkpointing (Chandy-Lamport algorithm) and a **Transactional Outbox** backed by MySQL/Schemaless.
* **Consumer Deduplication:** Every trip event carries a deterministic UUID (`trip_id + event_type + sequence_num`). Downstream billing consumers maintain a deduplication table in the same database shard as the rider/driver wallet balance.

### 3. Apache Kafka (Exactly-Once Semantics - EOS)
* **Mechanism:** Combines **Idempotent Producers** (`PID` + `SeqNum` per partition) with a **Two-Phase Commit Transaction Coordinator** (`__transaction_state` internal topic).
* **Read Isolation:** Consumers configure `isolation.level=read_committed`, ensuring they only read messages whose transaction markers have been committed, ignoring aborted/uncommitted offsets from crashed producers.