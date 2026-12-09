# Payment Gateway High-Level Design (HLD) Guide

## Table of Contents
1. [HLD Concepts, Architecture & Decision-Making](#1-hld-concepts-architecture--decision-making)
2. [Back-of-the-Envelope Calculations](#2-back-of-the-envelope-calculations)
3. [Latency, Throttling, Rate Limiting, TPS & RPS](#3-latency-throttling-rate-limiting-tps--rps)
4. [Database Choices & Ledger Architecture](#4-database-choices--ledger-architecture)
5. [Scaling Strategies](#5-scaling-strategies)
6. [Resiliency, Fault Tolerance & Recovery](#6-resiliency-fault-tolerance--recovery)

---

## 1. HLD Concepts, Architecture & Decision-Making

### What is High-Level Design (HLD)?
**High-Level Design (HLD)** defines the macroscopic blueprint of a software system before diving into low-level implementation details. For a **Payment Gateway**, HLD focuses on:
- **System Boundaries & Trust Zones:** Separating public merchant/customer traffic from PCI-DSS regulated card data and internal financial ledgers.
- **Core Data Flows:** How a payment intent is created, authorized, captured, settled, and reconciled asynchronously via webhooks.
- **State Machine & Consistency Guarantees:** Ensuring a charge is never double-applied or silently lost across network partitions.
- **Trade-offs & Architectural Decisions:** Choosing consistency over availability for money movement, idempotency over naive retries, and event-driven decoupling for downstream side effects (notifications, analytics, payouts).

### Lucrative Color Palette for Diagrams
To keep every diagram crisp, legible, and visually engaging, we use a high-contrast modern fintech palette:
- **Ingress / Edge / API Gateway:** Deep Sapphire (`#0F4C81` fill, `#FFFFFF` text, `#092C4C` stroke)
- **Core Payment & Ledger Services:** Emerald Mint (`#0E7C66` fill, `#FFFFFF` text, `#064E3B` stroke)
- **Async Messaging / Queues / Events:** Warm Amber Gold (`#D97706` fill, `#FFFFFF` text, `#78350F` stroke)
- **Databases / Immutable Ledgers:** Royal Indigo (`#4338CA` fill, `#FFFFFF` text, `#1E1B4B` stroke)
- **External Acquirers / Card Networks / Banks:** Coral Crimson (`#BE123C` fill, `#FFFFFF` text, `#4C0519` stroke)
- **Observability / Cache / Security:** Teal Cyan (`#0284C7` fill, `#FFFFFF` text, `#0C4A6E` stroke)

### End-to-End Payment Gateway HLD Architecture

```mermaid
flowchart LR
    classDef edge fill:#0F4C81,stroke:#092C4C,stroke-width:2px,color:#FFFFFF
    classDef core fill:#0E7C66,stroke:#064E3B,stroke-width:2px,color:#FFFFFF
    classDef queue fill:#D97706,stroke:#78350F,stroke-width:2px,color:#FFFFFF
    classDef db fill:#4338CA,stroke:#1E1B4B,stroke-width:2px,color:#FFFFFF
    classDef ext fill:#BE123C,stroke:#4C0519,stroke-width:2px,color:#FFFFFF
    classDef infra fill:#0284C7,stroke:#0C4A6E,stroke-width:2px,color:#FFFFFF

    Merchant["Merchant Checkout / Backend"]:::edge --> WAF["WAF & DDoS Shield"]:::edge
    WAF --> APIGW["API Gateway\n(Auth, Rate Limit, Idempotency)"]:::edge

    APIGW --> PaySvc["Payment Orchestrator Service\n(State Machine)"]:::core
    APIGW --> Vault["PCI Tokenization Vault\n(PAN / Card Encryption)"]:::infra

    PaySvc <--> Redis[("Redis Cluster\nIdempotency & Locks")]:::infra
    PaySvc <--> LedgerDB[("Distributed SQL / Ledger DB\nACID Transactions")]:::db

    PaySvc --> Adapter["Acquirer / PSP Router\n(Circuit Breaker & Failover)"]:::core
    Adapter <--> Bank["Card Networks / Acquiring Banks\n(ISO 8583 / REST)"]:::ext

    PaySvc --> Kafka[["Kafka Event Bus\nPayment Events"]]:::queue
    Kafka --> WebhookSvc["Webhook Delivery Worker"]:::core
    Kafka --> ReconSvc["Reconciliation & Settlement"]:::core
    Kafka --> FraudSvc["Risk & Fraud Scoring"]:::core
    Kafka --> AnalyticsDB[("OLAP / Data Lake\nReporting & Audit")]:::db

    WebhookSvc --> Merchant
```

### Payment Lifecycle & State Machine Flow

```mermaid
stateDiagram-v2
    direction LR
    classDef init fill:#0284C7,stroke:#0C4A6E,stroke-width:2px,color:#FFFFFF
    classDef active fill:#0F4C81,stroke:#092C4C,stroke-width:2px,color:#FFFFFF
    classDef success fill:#0E7C66,stroke:#064E3B,stroke-width:2px,color:#FFFFFF
    classDef warn fill:#D97706,stroke:#78350F,stroke-width:2px,color:#FFFFFF
    classDef fail fill:#BE123C,stroke:#4C0519,stroke-width:2px,color:#FFFFFF

    [*] --> CREATED : Create Payment Intent
    CREATED --> AUTHENTICATING : 3DS / OTP Challenge
    CREATED --> AUTHORIZED : Direct Auth Success
    AUTHENTICATING --> AUTHORIZED : Challenge Passed
    AUTHENTICATING --> FAILED : Challenge Failed / Timeout

    AUTHORIZED --> CAPTURING : Capture Request
    AUTHORIZED --> VOIDED : Cancel / Release Hold
    CAPTURING --> CAPTURED : Settlement Hold Confirmed
    CAPTURING --> FAILED : Capture Rejected

    CAPTURED --> SETTLED : Bank Batch Settlement
    CAPTURED --> REFUND_PENDING : Refund Initiated
    SETTLED --> REFUND_PENDING : Refund Initiated
    REFUND_PENDING --> REFUNDED : Issuer Refund Confirmed
    FAILED --> [*]
    VOIDED --> [*]
    REFUNDED --> [*]
```

### Key Architectural Decisions & Trade-Offs

1. **Idempotency Keys on All Mutating Endpoints**
    - **Decision:** Require a client-generated `Idempotency-Key` header on `POST /payments`, `POST /captures`, and `POST /refunds`.
    - **Why:** Mobile apps, browsers, and merchant servers frequently retry requests on timeouts. Without idempotency, a timeout after a successful bank authorization could charge the customer twice.
    - **Trade-off:** Requires storing request fingerprints, status, and response payloads in Redis + persistent DB with TTLs, adding slight read/write overhead.

2. **Synchronous Authorization vs. Asynchronous Post-Processing**
    - **Decision:** Keep the core **Authorize** path synchronous (calling the acquirer/bank and updating payment state), while pushing webhooks, ledger analytics, fraud enrichment, and settlement jobs to **Kafka**.
    - **Why:** The checkout experience needs an immediate approval or decline, whereas sending a webhook to a slow merchant server or running analytics should never block payment latency.
    - **Trade-off:** Introduces eventual consistency for downstream consumers and requires outbox/retry mechanisms so no events are dropped.

3. **Tokenization Vault Isolation (PCI-DSS Scope Reduction)**
    - **Decision:** Isolate raw Primary Account Numbers (PANs) and CVVs inside a dedicated **Tokenization Vault** using envelope encryption / HSMs; all other microservices only handle opaque tokens (`tok_...`).
    - **Why:** Restricts strict PCI-DSS compliance scope to a small, heavily hardened boundary instead of every microservice in the platform.
    - **Trade-off:** Adds an extra network hop during card collection/detokenization and requires strict key rotation and access auditing.

4. **Multi-Acquirer Routing & Dynamic Failover**
    - **Decision:** Abstract bank/acquirer integrations behind a **Payment Router** with health checks, circuit breakers, and configurable routing rules (cost, approval rate, geography).
    - **Why:** Single acquirers experience regional outages, maintenance windows, or issuer-specific decline spikes. Multi-acquirer routing improves authorization rates and uptime.
    - **Trade-off:** Normalizing disparate error codes, settlement formats, and webhook payloads across multiple acquirers increases integration complexity.

---

### Section 1: Follow-Up Questions & Detailed Answers

#### Q1.1: Why can't we simply use database unique constraints instead of a dedicated Idempotency Key mechanism?
- **Answer:** Unique constraints only protect against duplicate rows in a single table once a write reaches that specific constraint. In a payment gateway, a single logical payment operation may span an idempotency check, a call to an external payment network, state transitions across multiple tables, and a formatted API response. Furthermore, if a request arrives while an earlier identical request is *still in flight*, a unique constraint alone doesn't coordinate waiting or returning a consistent status without race conditions. A dedicated idempotency layer tracks `IN_FLIGHT`, `COMPLETED`, and `FAILED` states along with the request payload hash so concurrent duplicates can either wait/conflict cleanly or return the exact cached result.

#### Q1.2: How do you prevent a "split-brain" state where the external bank approves a charge, but our service crashes before recording it?
- **Answer:** We combine **state machine transitions**, **reconciliation**, and **safe retry semantics**:
    1. Before calling the acquirer, we transition the payment intent to an intermediate state (e.g., `AUTHORIZING`) with an external attempt ID (`attempt_id`).
    2. If a timeout or crash occurs, we do **not** blindly assume failure; we either query the acquirer's status API (`GET /transaction/{attempt_id}`) or enqueue a reconciliation check.
    3. Daily/hourly **batch reconciliation** matches acquirer settlement/clearing reports against our internal ledger to detect and resolve any discrepancies (`MISMATCH_FOUND` -> automated or human-assisted adjustment).

#### Q1.3: When should a Payment Gateway use synchronous REST/gRPC vs. asynchronous event-driven messaging?
- **Answer:** Use **synchronous** calls when the caller requires an immediate, deterministic outcome to proceed in the user journey—such as creating a payment intent, authenticating (3DS), or authorizing a card transaction. Use **asynchronous** event-driven messaging (Kafka/SQS) for decoupling side effects and long-running workflows—such as delivering merchant webhooks, updating analytics/reporting, triggering settlement batches, sending receipts, or retrying transient downstream tasks.

---

## 2. Back-of-the-Envelope Calculations

### Baseline Assumptions (Scale Target)
Let's design for a high-growth global/regional payment gateway handling:
- **Daily Active Payment Volume:** $50\text{ million}$ transactions/day ($5 \times 10^7$ txns/day).
- **Peak Traffic Multiplier:** $5\times$ average traffic during flash sales / festival peaks.
- **Seconds per Day:** $86,400\text{ seconds}$ ($\approx 10^5\text{ seconds}$ for clean mental math).
- **Average Payment Record Size:** $\approx 2\text{ KB}$ per transaction (including metadata, status history, acquirer references, and audit attributes).
- **Ledger Entries per Transaction:** $\approx 4$ double-entry rows $\times 250\text{ bytes} \approx 1\text{ KB}$ per transaction.
- **Retention Policy:**
    - Hot operational database: $90\text{ days}$ of high-frequency transactional data.
    - Warm/Cold archive & compliance ledger: $7\text{ years}$ ($2,555\text{ days}$, standard financial/tax retention).

### Throughput Calculations (TPS / QPS)
$$\text{Average TPS} = \frac{50,000,000}{86,400} \approx 578.7\text{ TPS} \approx 600\text{ TPS}$$

$$\text{Peak TPS} = 5 \times 578.7 \approx 2,893.5\text{ TPS} \approx 3,000\text{ TPS}$$

If we also account for read-heavy status polls, dashboard queries, and webhook retries at roughly $3\times$ write TPS:
- **Peak Write TPS:** $\sim 3,000\text{ TPS}$
- **Peak Read QPS:** $\sim 9,000\text{ QPS}$
- **Total Peak RPS at API Gateway:** $\sim 12,000\text{ RPS}$

### Storage Calculations

#### 1. Payment & Transaction Metadata Storage
- **Daily Raw Data:**
  $$5 \times 10^7\text{ txns/day} \times 2\text{ KB} = 100 \times 10^9\text{ bytes/day} = 100\text{ GB/day}$$
- **With Replication ($3\times$ across AZs) & Indexes ($\sim 30\%$ overhead):**
  $$\text{Effective Daily Cluster Footprint} \approx 100\text{ GB} \times 3 \times 1.3 = 390\text{ GB/day} \approx 400\text{ GB/day}$$
- **90-Day Hot Storage:**
  $$100\text{ GB/day} \times 90\text{ days} = 9\text{ TB raw} \quad (\approx 35\text{ TB with } 3\times \text{ replication + indexes})$$
- **7-Year ($2,555\text{ days}$) Archive Storage:**
  $$100\text{ GB/day} \times 2,555\text{ days} = 255,500\text{ GB} \approx 255.5\text{ TB raw}$$
  With columnar compression (e.g., Parquet/Zstandard at $\sim 4\times$ compression ratio):
  $$\text{Compressed 7-Year Object Storage} \approx \frac{255.5\text{ TB}}{4} \approx 64\text{ TB}$$

#### 2. Double-Entry Ledger Storage
- **Daily Ledger Data:**
  $$5 \times 10^7\text{ txns/day} \times 1\text{ KB} = 50\text{ GB/day raw}$$
- **Annual Ledger Growth (Raw):**
  $$50\text{ GB/day} \times 365\text{ days} \approx 18.25\text{ TB/year raw}$$

### Network Bandwidth Calculations
- **Average Ingress/Egress Payload:** Assume $\sim 4\text{ KB}$ combined request/response payload per API call at $12,000\text{ peak RPS}$:
  $$\text{Peak Bandwidth} = 12,000\text{ req/s} \times 4\text{ KB} = 48,000\text{ KB/s} \approx 48\text{ MB/s} = 384\text{ Mbps}$$
- Including TLS overhead, internal microservice chatter, Kafka replication, and acquirer traffic, plan for **$\sim 1.5\text{ Gbps}$ to $2\text{ Gbps}$** sustained peak network capacity per region.

---

### Section 2: Follow-Up Questions & Detailed Answers

#### Q2.1: Why do we use Peak TPS rather than Average TPS to size databases and compute pools?
- **Answer:** Payment systems experience sharp traffic spikes—such as flash sales, paydays, tax deadlines, or holiday shopping—where traffic can jump $5\times$ to $10\times$ above daily averages within minutes. Sizing only for average TPS leads to connection pool exhaustion, queue buildup, tail-latency spikes, and dropped payments during peaks. We provision compute and database capacity around peak bursts (plus headroom for failover) and use autoscaling for sustained shifts.

#### Q2.2: Why separate 90-day hot storage from 7-year archival storage?
- **Answer:** Keeping $7\text{ years}$ ($\sim 255\text{ TB}$ raw) of transactional data in low-latency OLTP databases drives up hardware costs, slows down index maintenance and backups, and increases blast radius during schema migrations or recovery. By keeping recent operational data (`last 90 days`) in fast transactional storage and asynchronously archiving older immutable records into compressed object storage (e.g., S3/GCS with Parquet + partition pruning), we maintain fast p99 query performance while keeping multi-year audit compliance cost-effective.

#### Q2.3: How does replication factor affect both storage and write latency?
- **Answer:** A replication factor of $3$ (typically across 3 Availability Zones) triples raw disk footprint and adds index overhead, while requiring synchronous or quorum writes across replicas increases commit latency compared to a single-node write. However, it protects against single-AZ outages and disk corruption without data loss. We mitigate latency impact using fast NVMe SSDs, batched WAL/commit flushing, and careful index selection (avoiding over-indexing write-heavy tables).

---

## 3. Latency, Throttling, Rate Limiting, TPS & RPS

### Core Definitions & How They Differ
- **RPS (Requests Per Second) / QPS (Queries Per Second):** Total HTTP/gRPC requests hitting the API or service per second (includes reads, status checks, webhooks, retries, and invalid requests).
- **TPS (Transactions Per Second):** Business/financial transactions completed or attempted per second (e.g., payment authorizations/captures). One payment flow might generate $3\text{--}6$ RPS across status checks, 3DS steps, and retries.
- **Latency vs. Throughput:** Latency is the time taken for a single request to complete (measured at **p50**, **p95**, **p99**, **p99.9**), while throughput is total completed work per unit time. Under high load, queueing delays cause **tail latency (p99/p99.9)** to spike long before average latency looks alarming.
- **Rate Limiting vs. Throttling:**
    - **Rate Limiting:** Enforces a strict quota/allowance per client/key/IP over a time window (e.g., $500\text{ req/min}$ per merchant) and rejects excess calls with `HTTP 429 Too Many Requests`.
    - **Throttling:** Dynamically shapes, queues, or sheds traffic when downstream systems (databases, acquirers, or specific banks) reach saturation or elevated latency, protecting overall system stability.

### Latency Budget Breakdown (Target Synchronous Card Auth: ~250–350 ms p99)

```mermaid
xychart-beta
    title "Target Synchronous Payment Auth Latency Budget (p99 in ms)"
    x-axis ["WAF & Edge TLS", "API Auth & RateLimit", "Idempotency & Ledger", "Acquirer / Bank Call", "Response & Audit"]
    y-axis "Milliseconds (ms)" 0 --> 250
    bar [20, 25, 45, 180, 30]
```

### Rate Limiting & Throttling Architecture

```mermaid
flowchart TB
    classDef edge fill:#0F4C81,stroke:#092C4C,stroke-width:2px,color:#FFFFFF
    classDef limit fill:#0284C7,stroke:#0C4A6E,stroke-width:2px,color:#FFFFFF
    classDef core fill:#0E7C66,stroke:#064E3B,stroke-width:2px,color:#FFFFFF
    classDef drop fill:#BE123C,stroke:#4C0519,stroke-width:2px,color:#FFFFFF
    classDef warn fill:#D97706,stroke:#78350F,stroke-width:2px,color:#FFFFFF

    Req["Incoming Merchant / Client Request"]:::edge --> EdgeLimit["Edge Rate Limiter\n(IP / Burst / DDoS Protection)"]:::limit
    EdgeLimit -->|Exceeded| R429Edge["HTTP 429\nRetry-After Header"]:::drop
    EdgeLimit -->|Allowed| APILimit["API Gateway Token Bucket\n(Per Merchant Tier & Endpoint)"]:::limit
    APILimit -->|Quota Exceeded| R429API["HTTP 429 + Quota Headers"]:::drop
    APILimit -->|Allowed| LoadShed{"System & Acquirer\nHealth / Queue Depth"}:::warn
    LoadShed -->|Overloaded / Circuit Open| R503["HTTP 503 / Graceful Deferral\nNo Double Charge"]:::drop
    LoadShed -->|Healthy| Orchestrator["Payment Orchestrator\n+ Bounded Concurrency Pool"]:::core
```

### Algorithms & Strategies in Practice
- **Token Bucket / Leaky Bucket (Redis + Lua Scripts):** Great for allowing short bursts (e.g., flash sale start) while enforcing a steady average rate per merchant API key. Using atomic Lua scripts in Redis prevents race conditions under high concurrency.
- **Sliding Window Counter:** Smooths boundary burst problems seen in fixed windows without storing every individual timestamp.
- **Per-Acquirer / Per-Bank Concurrency Caps:** Even if our gateway can handle $3,000\text{ TPS}$, a specific acquiring bank might only handle $400\text{ TPS}$ before timing out. Applying per-acquirer semaphores/throttles prevents one slow bank from exhausting our worker threads and connection pools.

---

### Section 3: Follow-Up Questions & Detailed Answers

#### Q3.1: Why is p99 latency more important than average (p50) latency in a payment gateway?
- **Answer:** Average latency hides outliers. If $99\%$ of payment authorizations take $120\text{ ms}$ and $1\%$ take $4,000\text{ ms}$, the average is still $\sim 158\text{ ms}$, yet $1\text{ in }100$ customers experiences a multi-second checkout hang or timeout. At $3,000\text{ peak TPS}$, $1\%$ of traffic equals **$30\text{ failing or slow payments every second**—leading to cart abandonment, duplicate retry storms, and lost revenue.

#### Q3.2: What happens if a client retries aggressively after receiving an `HTTP 429 Too Many Requests`?
- **Answer:** Uncoordinated retries create a **retry storm** that keeps load high even while the system is trying to recover. To prevent this:
    1. Return a `Retry-After` header so well-behaved clients back off until the window resets.
    2. Recommend **exponential backoff with jitter** in client SDKs so retries don't synchronize into periodic spikes.
    3. Keep the rate-limiter evaluation lightweight and fast (e.g., in-memory local cache fallback if Redis has a blip, trading slight accuracy for availability).

#### Q3.3: How do you throttle traffic to a specific slow bank without rejecting traffic meant for healthy banks?
- **Answer:** Implement **bulkheads and per-downstream concurrency/rate limiters** inside the Acquirer Router. Each acquirer adapter gets its own isolated connection pool, timeout budget, and circuit breaker/throttler. If `Bank A` degrades, requests routed to `Bank A` can be throttled, queued up to a tight bound, or failed over to `Bank B` (if merchant/bin rules allow), while `Bank B` continues operating at full capacity.

---

## 4. Database Choices & Ledger Architecture

### Why One Database Rarely Fits All Workloads in Payments
A payment gateway handles fundamentally different data shapes and consistency requirements:
1. **Transactional Payment State & Double-Entry Ledger:** Requires strict **ACID** properties, serializable/repeatable-read isolation, zero lost updates, and auditability.
2. **Idempotency & Distributed Locking:** Requires sub-millisecond reads/writes and atomic compare-and-set / TTL expiration.
3. **High-Volume Event Stream:** Requires ordered, durable, replayable append-only logs for decoupled consumers.
4. **Reporting, Settlement Reconciliation & Analytics:** Requires heavy aggregations, joins, and historical scans that would hurt OLTP performance if run directly on the primary database.

### Database & Storage Selection Matrix

| Component / Workload | Recommended Choice | Why This Choice Fits | Key Trade-Offs & Mitigations |
| :--- | :--- | :--- | :--- |
| **Core Ledger & Payment State** | **Distributed Relational SQL** (e.g., PostgreSQL with strong HA/sharding or CockroachDB/Spanner) | Strict ACID guarantees, relational integrity, atomic double-entry balance updates, mature tooling. | Sharding across multiple keys requires careful design (e.g., shard by `merchant_id` or `account_id`); cross-shard joins are avoided. |
| **Idempotency Store & Hot Locks** | **Redis Cluster** (persisted with AOF/snapshots + backing DB fallback) | Ultra-low latency ($<2\text{ ms}$), atomic Lua scripts, built-in TTLs for idempotency keys. | In-memory cost and potential eviction if misconfigured; pair critical state transitions with durable DB records. |
| **Card Tokenization Vault** | **Hardened Encrypted DB + HSM / KMS** | Strict access isolation, envelope encryption, immutable audit logs for PAN/token mappings. | Extra latency hop and strict operational/compliance controls; never store raw CVV post-auth. |
| **Asynchronous Event Backbone** | **Apache Kafka** | Durable partitioned log, high throughput, consumer group isolation, replay capability for incident recovery. | Operational complexity of brokers/partitions; requires idempotent consumers (`at-least-once` delivery). |
| **Analytics & Reconciliation Warehouse** | **Columnar OLAP / Data Lakehouse** (e.g., ClickHouse, Snowflake, or Iceberg on Object Storage) | Fast aggregations over billions of rows and multi-year history without impacting OLTP TPS. | Near-real-time or batch lag (seconds to minutes) rather than instant transactional read-after-write. |

### Double-Entry Ledger Model

```mermaid
erDiagram
    ACCOUNTS {
        string account_id PK
        string owner_type "MERCHANT | PLATFORM | BANK_CLEARING | CUSTOMER_WALLET"
        string owner_id
        string currency
        string status
        timestamp created_at
    }

    JOURNAL_ENTRIES {
        string journal_id PK
        string idempotency_key UK
        string reference_type "PAYMENT | REFUND | PAYOUT | FEE"
        string reference_id
        string currency
        timestamp posted_at
    }

    POSTINGS {
        string posting_id PK
        string journal_id FK
        string account_id FK
        string direction "DEBIT | CREDIT"
        bigint amount_minor "Smallest currency unit e.g. cents/paise"
        timestamp created_at
    }

    JOURNAL_ENTRIES ||--|{ POSTINGS : "contains balanced legs (sum = 0)"
    ACCOUNTS ||--|{ POSTINGS : "records movements"
```

### Golden Rules of a Financial Ledger
- **Double-Entry Invariant:** Every financial event creates balanced postings where $\sum \text{DEBITS} = \sum \text{CREDITS}$ within the same atomic transaction.
- **Append-Only Postings:** Never mutate or delete historical ledger postings; represent corrections or refunds as new offsetting entries.
- **Minor Currency Units (`bigint`):** Always store amounts as integer minor units (e.g., paise/cents) alongside an ISO-4217 currency code—never floating-point numbers (`float`/`double`), which suffer from binary representation rounding errors.

---

### Section 4: Follow-Up Questions & Detailed Answers

#### Q4.1: Why use a double-entry ledger instead of simply updating a `balance` column on a merchant row?
- **Answer:** Updating a single `balance` column provides no verifiable audit trail of *how* or *why* the balance changed, makes concurrent updates prone to race conditions or partial updates if an error occurs, and makes reconciling discrepancies against bank statements difficult. A double-entry ledger records every movement as paired `DEBIT` and `CREDIT` postings in an immutable journal, allowing you to derive balances deterministically, audit every cent/paise, and prove conservation of money ($\text{Total Debits} = \text{Total Credits}$).

#### Q4.2: Why should money amounts never be stored as floating-point numbers (`float` or `double`)?
- **Answer:** Binary floating-point types (IEEE 754) cannot represent many decimal fractions accurately (for example, $0.1 + 0.2 \neq 0.3$ in binary floating point). Over millions of transactions, rounding drift causes financial discrepancies and reconciliation failures. Storing amounts as exact integers in the smallest currency unit (e.g., `1999` for `$19.99`) or exact decimal types in SQL avoids binary rounding errors completely.

#### Q4.3: How do you handle hot-spot accounts (like a platform settlement or fee account) in a sharded database?
- **Answer:** High-volume platform accounts (e.g., `PLATFORM_FEES_USD` or `CLEARING_POOL`) can become write hot-spots if every transaction locks the same account row to update a running balance. Solutions include:
    1. **Append-only postings** where balance updates are either computed asynchronously/periodically or maintained via bucketed/sharded sub-accounts (`CLEARING_01`..`CLEARING_16`) aggregated at read/settlement time.
    2. Keeping write transactions short and avoiding long-held locks across external network calls.

---

## 5. Scaling Strategies

### Horizontal vs. Vertical Scaling Across Tiers
- **Stateless Microservices (API Gateway, Payment Orchestrator, Acquirer Router, Webhook Workers):** Scale horizontally behind load balancers using Kubernetes/containers with auto-scaling driven by CPU, memory, queue lag, and p99 latency.
- **Stateful Stores (Databases, Redis, Kafka):** Scale using a combination of **read replicas** (for read queries), **sharding/partitioning** (for write throughput and storage growth), **tiered storage**, and **multi-region active-active / active-passive** topologies.

### Scaling & Multi-Region Architecture

```mermaid
flowchart TB
    classDef edge fill:#0F4C81,stroke:#092C4C,stroke-width:2px,color:#FFFFFF
    classDef regA fill:#0E7C66,stroke:#064E3B,stroke-width:2px,color:#FFFFFF
    classDef regB fill:#4338CA,stroke:#1E1B4B,stroke-width:2px,color:#FFFFFF
    classDef async fill:#D97706,stroke:#78350F,stroke-width:2px,color:#FFFFFF

    Clients["Global Merchants & Customers"]:::edge --> GeoDNS["GeoDNS / Anycast Edge"]:::edge

    subgraph RegionA["Primary Active Region (Region A)"]
        GW_A["API Gateway & Auth"]:::regA
        Pay_A["Payment & Ledger Services\n(Sharded by Merchant/Account)"]:::regA
        DB_A[("Primary Sharded DB + Redis")]:::regA
        K_A[["Local Kafka Cluster"]]:::async
        GW_A --> Pay_A --> DB_A
        Pay_A --> K_A
    end

    subgraph RegionB["Secondary / DR Region (Region B)"]
        GW_B["API Gateway & Auth"]:::regB
        Pay_B["Payment & Ledger Services"]:::regB
        DB_B[("Async Replica / Standby Shards")]:::regB
        K_B[["Replicated Kafka Cluster"]]:::async
        GW_B --> Pay_B --> DB_B
        Pay_B --> K_B
    end

    GeoDNS -->|"Primary Traffic"| RegionA
    GeoDNS -.->|"Failover / Regional Traffic"| RegionB
    DB_A -.->|"Async Replication"| DB_B
    K_A -.->|"MirrorMaker / Cross-Region Sync"| K_B
```

### Practical Scaling Techniques for Payment Systems
1. **Functional & Data Sharding:** Partition transactional tables and Redis keys by a high-cardinality tenant/entity key (such as `merchant_id` or `account_id`) so writes distribute evenly across shards while keeping related ledger operations local.
2. **Connection Pooling (PgBouncer / Proxy Pools):** Payment services with many container replicas can easily overwhelm PostgreSQL/SQL connection limits. Use connection poolers and bound concurrency per worker pod.
3. **Async Queue Buffering & Consumer Scaling:** Absorb traffic spikes in Kafka topics and scale consumer groups independently based on consumer lag—for example, scaling webhook workers separately during merchant endpoint slowdowns.
4. **Pagination & Payload Discipline:** Enforce cursor-based keyset pagination (avoiding expensive `OFFSET` scans on huge tables) and return concise summaries on list endpoints.

---

### Section 5: Follow-Up Questions & Detailed Answers

#### Q5.1: Why is keyset (cursor) pagination preferred over `OFFSET/LIMIT` for payment history APIs?
- **Answer:** With `OFFSET 1000000 LIMIT 50`, the database still has to scan and discard $1,000,000$ rows before returning $50$, making deep pagination slow and CPU-heavy—and rows can shift or duplicate if new payments arrive concurrently. Keyset pagination (e.g., `WHERE created_at < :cursor_ts AND payment_id < :cursor_id ORDER BY created_at DESC, payment_id DESC LIMIT 50`) uses an indexed seek operation that stays fast regardless of page depth.

#### Q5.2: What challenges arise when doing active-active multi-region writes for financial ledgers?
- **Answer:** Active-active multi-region writes across distant regions introduce cross-region network latency (often $50\text{--}200+\text{ ms}$), distributed consensus/locking overhead, and potential write conflicts on shared accounts or idempotency keys. Many payment platforms use **regional affinity / home-region routing** (pinning a merchant or currency ledger to a primary region for writes while maintaining a warm/failover region) so local writes stay fast and conflict-free while still supporting disaster recovery.

#### Q5.3: How do you prevent a noisy-neighbor merchant from degrading performance for all other merchants?
- **Answer:** Combine **per-merchant rate limits**, **per-merchant concurrency/queue caps**, and **tiered resource isolation**. If one merchant launches a massive flash sale or sends malformed/retry traffic, their token bucket and queue limits cap their blast radius without starving other merchants' API calls or shared database connections.

---

## 6. Resiliency, Fault Tolerance & Recovery

### Designing for Failure in Every Layer
In a payment gateway, partial failures are normal: an acquirer times out, a bank returns `503`, a merchant's webhook URL is down, an Availability Zone degrades, or a network partition occurs. Resiliency ensures the system degrades gracefully, protects money integrity, and recovers automatically.

### Resiliency Patterns in Action

```mermaid
flowchart LR
    classDef svc fill:#0F4C81,stroke:#092C4C,stroke-width:2px,color:#FFFFFF
    classDef cb fill:#D97706,stroke:#78350F,stroke-width:2px,color:#FFFFFF
    classDef ok fill:#0E7C66,stroke:#064E3B,stroke-width:2px,color:#FFFFFF
    classDef bad fill:#BE123C,stroke:#4C0519,stroke-width:2px,color:#FFFFFF
    classDef dlq fill:#4338CA,stroke:#1E1B4B,stroke-width:2px,color:#FFFFFF

    Caller["Payment Orchestrator"]:::svc --> CB["Circuit Breaker\n(Closed -> Open -> Half-Open)"]:::cb
    CB -->|"Closed / Trial"| Acq1["Acquirer Primary"]:::ok
    Acq1 -->|"Timeout / 5xx Spike"| CB
    CB -->|"Open (Fast Fail)"| Fallback["Acquirer Secondary / Fallback"]:::ok

    Worker["Webhook Delivery Worker"]:::svc --> Dest["Merchant Webhook Endpoint"]:::bad
    Dest -->|"Timeout / 5xx / 429"| Retry["Exponential Backoff + Jitter\n(e.g. 1m, 5m, 30m, 2h, 12h)"]:::cb
    Retry -->|"Max Attempts Exhausted"| DLQ[("Dead Letter Queue + Alert\nManual / Replay Console")]:::dlq
```

### Key Resiliency Mechanisms
1. **Strict Timeouts & Deadline Propagation:** Every outbound call (to databases, Redis, acquirers, or internal gRPC services) must have an explicit timeout shorter than the upstream caller's timeout so threads don't hang indefinitely.
2. **Circuit Breakers & Graceful Failover:** When an acquirer's error or timeout rate crosses a threshold, the circuit breaker opens to fail fast rather than waiting on timeouts, optionally routing eligible transactions to a healthy backup acquirer.
3. **Exponential Backoff with Jitter:** Used for transient retries (such as webhook delivery and async reconciliation jobs) to avoid synchronized thundering herds.
4. **Dead Letter Queues (DLQs) & Replay Tooling:** Events or webhook deliveries that repeatedly fail after max retries move to a DLQ with full context and alerting—never silently dropped—so engineers can inspect root causes and replay once fixed.
5. **Automated Reconciliation Jobs:** Periodically compare internal payment/ledger states against external bank/acquirer settlement files to catch silent drops, partial network failures, or disputed statuses early.
6. **Chaos Engineering & GameDays:** Regularly test AZ failovers, high latency injection, Redis/queue slowdowns, and acquirer outages in staging and controlled production drills.

---

### Section 6: Follow-Up Questions & Detailed Answers

#### Q6.1: Why is adding "jitter" to exponential backoff essential?
- **Answer:** Without jitter, if $10,000$ failed requests or webhook retries all back off for the exact same schedule (e.g., $10\text{s}$, $20\text{s}$, $40\text{s}$), they will all hit the recovering service at the exact same instant—creating recurring traffic spikes that can knock the system back down. Adding random jitter spreads retries evenly over a time window, smoothing recovery load.

#### Q6.2: When should you NOT automatically retry a failed payment request?
- **Answer:** Never blindly retry a payment authorization without an idempotency key—and do not retry **business/hard declines** such as `INSUFFICIENT_FUNDS`, `STOLEN_CARD`, `INVALID_CARD_NUMBER`, or `FRAUD_BLOCKED`. Retrying hard declines wastes quota, can trigger issuer velocity blocks or fraud penalties, and won't succeed without user intervention. Retries (with idempotency or status verification) apply to transient network timeouts or `5xx` errors where the outcome is uncertain.

#### Q6.3: How does reconciliation complement real-time resiliency?
- **Answer:** Real-time resiliency (timeouts, circuit breakers, idempotency, retries) minimizes failures during live traffic, while **reconciliation** acts as the independent safety net afterward. By matching internal ledger records against external bank/network settlement reports, reconciliation detects edge cases—such as a charge settled by a bank whose webhook/response was lost—and drives audited corrective entries.