# System Design: Credit Card Payment Collection Using Mandates (Recurring Billing)

## Overview & Problem Statement

In recurring billing models (subscriptions, SaaS plans, utility bills, installment collections, or loan repayments), merchants and financial platforms need to collect funds periodically from a customer's credit card **without requiring active user intervention on every billing cycle**. This is achieved using a **Payment Mandate** (also known as recurring authorization / card-on-file / standing instruction / network token mandate).

A robust **Credit Card Payment Collection System Using Mandates** must solve several critical challenges:
1. **Mandate Lifecycle Management:** Creating, verifying (e.g., $\text{\$0}$ or $\text{\$1}$ authorization / OTP / 3DS step-up), pausing, modifying, revoking, and expiring mandates securely.
2. **Schedule & Trigger Precision:** Evaluating millions of due mandates accurately across time zones without double-charging or skipping cycles.
3. **Network & Issuer Integration:** Communicating reliably with card networks (Visa, Mastercard, RuPay, Amex) and acquiring/issuing banks, handling soft declines vs. hard declines, retry windows, and network token refresh.
4. **Idempotency & Financial Integrity:** Guaranteeing *at-most-once* execution per billing attempt and strict double-entry ledger reconciliation.
5. **High Throughput & Resilience:** Handling traffic spikes (e.g., 1st and 5th of every month, renewal surges) while isolating failures from external bank/network slowdowns.

---

## 1. High-Level Design (HLD) & Architectural Decision Making

### End-to-End Architecture Diagram (White Theme, Light Shaded Components)

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'background': '#FFFFFF',
    'mainBkg': '#F8FAFC',
    'primaryColor': '#E0F2FE',
    'primaryTextColor': '#0F172A',
    'primaryBorderColor': '#0284C7',
    'secondaryColor': '#DCFCE7',
    'secondaryTextColor': '#0F172A',
    'secondaryBorderColor': '#16A34A',
    'tertiaryColor': '#FEF3C7',
    'tertiaryTextColor': '#0F172A',
    'tertiaryBorderColor': '#D97706',
    'lineColor': '#475569',
    'textColor': '#0F172A',
    'clusterBkg': '#F8FAFC',
    'clusterBorder': '#94A3B8',
    'edgeLabelBackground': '#FFFFFF'
  }
}}%%
flowchart TB
    subgraph ClientLayer["Client & Merchant Layer"]
        Merchant["Merchant / Customer App"]
        APIGW["API Gateway & Auth / Rate Limiter"]
    end

    subgraph ControlPlane["Mandate & Scheduling Control Plane"]
        MandateSvc["Mandate Service<br/>(Lifecycle & Vault Ref)"]
        Scheduler["Distributed Mandate Scheduler<br/>(Time-Bucket / Partitioned Poller)"]
        Queue["Durable Execution Queue<br/>(Kafka / SQS + Dead Letter Queue)"]
    end

    subgraph ExecutionPlane["Collection & Payment Execution Plane"]
        Orch["Collection Orchestrator<br/>(Idempotency, Rules, Retry Policy)"]
        TokenVault["Card & Network Token Vault<br/>(PCI-DSS Isolated Zone)"]
        ConnAdapter["Card Network / Acquirer Adapter<br/>(Circuit Breakers & Rate Limiters)"]
        LedgerSvc["Double-Entry Ledger & Billing State"]
    end

    subgraph DataPlane["Persistence & Observability"]
        MandateDB[("Mandate & Schedule DB<br/>(Sharded Relational)")]
        LedgerDB[("Ledger & Audit Store<br/>(ACID + Immutable Log)")]
        Redis[("Redis Cluster<br/>(Locks, Rate Limit, Hot State)")]
        Obs["Metrics, Tracing & Alerts"]
    end

    subgraph External["External Financial Rails"]
        Network["Card Networks & Issuing Banks"]
        WebhookSvc["Webhook Delivery Worker"]
    end

    Merchant --> APIGW
    APIGW --> MandateSvc
    APIGW --> Orch

    MandateSvc --> MandateDB
    MandateSvc --> TokenVault
    MandateSvc --> Redis

    Scheduler --> MandateDB
    Scheduler --> Queue
    Queue --> Orch

    Orch --> Redis
    Orch --> LedgerSvc
    Orch --> TokenVault
    Orch --> ConnAdapter

    LedgerSvc --> LedgerDB
    ConnAdapter --> Network
    Network --> ConnAdapter
    Orch --> WebhookSvc
    WebhookSvc --> Merchant

    MandateSvc -.-> Obs
    Scheduler -.-> Obs
    Orch -.-> Obs
    ConnAdapter -.-> Obs
```

### Mandate Lifecycle & Collection State Flow

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'background': '#FFFFFF',
    'mainBkg': '#F8FAFC',
    'primaryColor': '#EDE9FE',
    'primaryTextColor': '#0F172A',
    'primaryBorderColor': '#7C3AED',
    'secondaryColor': '#FCE7F3',
    'secondaryTextColor': '#0F172A',
    'secondaryBorderColor': '#DB2777',
    'tertiaryColor': '#E0F2FE',
    'tertiaryTextColor': '#0F172A',
    'tertiaryBorderColor': '#0284C7',
    'lineColor': '#475569',
    'textColor': '#0F172A',
    'edgeLabelBackground': '#FFFFFF'
  }
}}%%
stateDiagram-v2
    [*] --> PendingVerification : Create Mandate Request
    PendingVerification --> Active : Auth / 3DS / Token Verified
    PendingVerification --> Rejected : Verification Failed / Declined

    Active --> Paused : Customer / Merchant Pause
    Paused --> Active : Resume Mandate
    Active --> Revoked : Customer / Merchant Cancel
    Paused --> Revoked : Cancel While Paused
    Active --> Expired : End Date / Max Cycles Reached

    state Active {
        [*] --> ScheduledDue
        ScheduledDue --> Collecting : Dequeued by Worker
        Collecting --> Settled : Issuer Approved
        Collecting --> SoftDeclined : Temporary Decline (Retryable)
        SoftDeclined --> ScheduledDue : Backoff Retry (< Max Retries)
        SoftDeclined --> SuspendedOrFailed : Retry Exhausted
        Collecting --> HardDeclined : Invalid Card / Closed / Revoked
    }
```

### Key Architectural Decisions & Trade-offs

1. **Decoupling Mandate Scheduling from Payment Execution (Scheduler + Queue + Orchestrator):**
    - *Decision:* Use a time-partitioned scheduler that scans due mandates and pushes collection jobs onto a durable message queue consumed by stateless Collection Orchestrator workers.
    - *Why:* Scanning millions of records and synchronously calling external banks inside a single cron job creates head-of-line blocking, timeout cascades, and uneven load. Decoupling lets workers scale independently, absorb bank slowdowns via queue backpressure, and isolate retry traffic from fresh due traffic.

2. **Network Tokens + PCI Isolation Over Raw PAN Storage:**
    - *Decision:* Store network tokens (or vault token references) rather than raw Primary Account Numbers (PANs) in core application databases, and isolate sensitive cryptographic/token operations inside a dedicated PCI-DSS compliant token vault boundary.
    - *Why:* Network tokens improve authorization rates, automatically update upon card expiry/reissuance in many schemes, and dramatically shrink PCI-DSS scope across microservices.

3. **Asynchronous Collection with Idempotency Keys & Double-Entry Ledger:**
    - *Decision:* Every collection attempt generates a deterministic `idempotency_key` (e.g., `mandate_id + billing_cycle_id + attempt_no`) and records financial state transitions in a double-entry ledger.
    - *Why:* Network timeouts between our adapter and the card network/acquirer are ambiguous—a timeout does not prove the bank did or did not charge the card. Idempotency + reconciliation prevents duplicate debits and guarantees auditable balances.

4. **Smart Retry Classification (Soft Decline vs. Hard Decline):**
    - *Decision:* Classify issuer response codes into *Hard Declines* (e.g., lost/stolen card, closed account, mandate revoked—stop retrying immediately) and *Soft Declines* (e.g., insufficient funds, temporary issuer timeout—retry with exponential backoff + jitter within allowed rules).
    - *Why:* Retrying hard declines wastes quota, hurts merchant/issuer reputation, and can trigger fraud flags; failing to retry soft declines loses recoverable revenue.

---

### Follow-Up Questions & Answers — Section 1 (HLD & Decision Making)

**Q1.1: Why not use a standard distributed cron job (like Kubernetes CronJob or Quartz) to directly trigger all mandate charges at midnight?**
- **Answer:** A single monolithic cron job has poor fault tolerance, limited horizontal parallelism, and difficulty handling uneven burstiness. If $5\text{ million}$ mandates fall due on the 1st of the month in UTC, a single cron trigger can create a massive thundering herd against card networks and databases. Instead, a partitioned scheduler buckets mandates by time windows (e.g., 1-minute or 5-minute buckets), leases partitions with fencing tokens, and enqueues work into a partitioned message broker so workers process items smoothly at controlled concurrency.

**Q1.2: What happens if a payment gateway or card network times out after we send an authorization request for a mandate?**
- **Answer:** A timeout means the outcome is **uncertain** (indeterminate), not necessarily failed. We must transition the attempt to an `IN_FLIGHT` / `UNKNOWN` state rather than immediately marking it `FAILED` and retrying blindly without checking. We reconcile via:
    1. Re-sending the exact same `idempotency_key` / network transaction reference if supported by the acquirer/gateway.
    2. Calling a transaction status/inquiry API (`GET /payments/{attempt_id}`) after a short backoff.
    3. Running an end-of-day batch settlement/reconciliation job against network/acquirer settlement files to resolve any remaining ambiguous states.

**Q1.3: How should we handle time zones when customers and merchants are global?**
- **Answer:** Store all timestamps and schedule cutoffs internally in **UTC**, while storing the customer's/merchant's preferred billing time zone (e.g., `America/New_York`, `Asia/Kolkata`) and local billing rule (e.g., "charge at 09:00 AM local time on the 1st of each month"). When computing `next_run_at_utc`, convert the local schedule into UTC (accounting for Daylight Saving Time transitions). Never rely on local server clocks without NTP synchronization.

---

## 2. Back-of-the-Envelope Calculation

Let's model a large-scale global subscription and recurring billing platform with realistic assumptions:

### Assumptions
- **Active Mandates:** $120\text{ million}$ active credit card mandates.
- **Billing Frequency Mix:**
    - $70\%$ monthly ($84\text{M}$/month)
    - $20\%$ weekly ($24\text{M}$ $\times 4 \approx 96\text{M}$/month)
    - $10\%$ daily/high-frequency or quarterly blended $\rightarrow$ average $\approx 200\text{ million}$ scheduled mandate collections per month.
- **Peak Concentration (Spike Factor):** Many subscriptions renew on the 1st–5th of the month, and many users schedule morning collections. Suppose $15\%$ of monthly volume ($30\text{M}$ collections) occurs on peak day, with a $4\times$ intra-day burst over a $2\text{-hour}$ window.
- **Retry Overhead:** Average $1.25\times$ total attempts per scheduled collection due to soft-decline retries ($250\text{M}$ total attempts/month; $37.5\text{M}$ on peak day).
- **Mandate API Traffic (Creates/Updates/Cancels/Reads):** $5\text{M}$ write/state-change events/day and $50\text{M}$ read lookups/day.

### Throughput Calculations (QPS / TPS)
- **Average Monthly Collection TPS:**
  $$\text{Avg TPS}_{\text{monthly}} = \frac{200 \times 10^6}{30 \times 86,400} = \frac{2 \times 10^8}{2.592 \times 10^6} \approx 77.2\text{ TPS}$$
- **Peak Day Average TPS (including retries):**
  $$\text{Peak Day Avg TPS} = \frac{37.5 \times 10^6}{86,400} \approx 434\text{ TPS}$$
- **Peak Burst TPS (over a $2\text{-hour}$ surge window = $7,200\text{ s}$, carrying $40\%$ of peak day volume):**
  $$\text{Peak Burst TPS} = \frac{0.40 \times 37.5 \times 10^6}{7,200} = \frac{15 \times 10^6}{7,200} \approx 2,083\text{ TPS}$$
  *(Provisioning for $5,000\text{ TPS}$ burst capacity gives comfortable headroom for flash sales/billing spikes.)*
- **Mandate Read QPS (average vs. peak $3\times$):**
  $$\text{Avg Read QPS} = \frac{50 \times 10^6}{86,400} \approx 579\text{ QPS} \implies \text{Peak Read QPS} \approx 1,750\text{ QPS}$$

### Storage Calculations
- **Mandate Record Size:** $\approx 1.5\text{ KB}$ (IDs, schedule rules, status, retry counters, token reference, currency, max amount, metadata).
    - $120\text{M}$ mandates $\times 1.5\text{ KB} \approx 180\text{ GB}$ raw data ($\approx 300\text{ GB}$ with indexes and overhead).
- **Collection Attempt & Ledger Records:** $\approx 2\text{ KB}$ per attempt across attempt log + double-entry ledger entries.
    - Monthly new records: $250\text{M} \times 2\text{ KB} = 500\text{ GB/month}$ ($\approx 6\text{ TB/year}$).
- **Audit Logs & Webhook Event Logs:** $\approx 1\text{ KB}$ per event $\times 250\text{M/month} \approx 250\text{ GB/month}$ ($\approx 3\text{ TB/year}$).

### Network Bandwidth Calculations
- Assume average request/response payload (including TLS, headers, JSON/ISO payloads) is $\approx 4\text{ KB}$ per collection execution across internal hops and external gateway calls.
- At $2,083\text{ TPS}$ peak burst:
  $$\text{Bandwidth} \approx 2,083 \times 4\text{ KB} \approx 8.33\text{ MB/s} \approx 66.7\text{ Mbps}$$
  Including replication, logging, and telemetry fan-out ($\sim 3\times$), peak internal network traffic is around $\sim 200\text{ Mbps}$—easily handled by modern cloud networking, though external per-acquirer/per-network rate limits are the real bottleneck.

---

### Follow-Up Questions & Answers — Section 2 (Back-of-the-Envelope)

**Q2.1: In payment systems, why is peak burst TPS often much more dangerous than average TPS?**
- **Answer:** Recurring billing has strong temporal clustering (e.g., 1st of the month, payday dates, top-of-the-hour schedules). Even if average TPS looks modest ($\sim 77\text{ TPS}$), a $25\times$–$65\times$ surge during billing peaks can saturate database connection pools, exhaust worker threads, or trigger upstream acquirer/issuer rate limits (`429 Too Many Requests`). Designing for burst windows and using smooth rate pacing prevents cascading failures.

**Q2.2: How do retries affect your capacity calculations during a bank outage?**
- **Answer:** If a major issuing bank or payment gateway experiences a $30\text{-minute}$ outage and millions of scheduled charges fail with soft declines, scheduled retry logic can re-inject those failed charges back into the queue on top of new due mandates. Without a retry budget/cap and exponential backoff with jitter, retry traffic can create a **retry storm** that multiplies load by $2\times$–$3\times$ right when downstream capacity is degraded.

---

## 3. Latency, Throttling, Rate Limiting, TPS & RPS

### Latency Budget & Targets
- **Synchronous Mandate APIs (Create / Get / Pause / Cancel):**
    - Target `p50`: $< 50\text{ ms}$, `p95`: $< 120\text{ ms}$, `p99`: $< 250\text{ ms}$ (excluding external 3DS/OTP user redirect time during initial mandate verification).
- **Asynchronous Collection Execution (Queue Pickup to Ledger Commit):**
    - Internal orchestration + DB/Redis/Ledger overhead: target `p99 < 150\text{ ms}`.
    - External card network / acquirer authorization round-trip: typically $300\text{ ms}$ to $2,000\text{ ms}$ (`p99` can spike to $3\text{ s}$–$5\text{ s}$). Therefore, **collection execution must be asynchronous** with generous external HTTP/ISO timeouts (e.g., $5\text{ s}$–$8\text{ s}$) so worker threads are never starved.

### TPS vs. RPS Distinction in Mandate Collection
- **RPS (Requests Per Second):** Total HTTP/RPC/event requests hitting our APIs, queues, and internal services (e.g., API gateway checks, status polls, webhook deliveries, health/metrics traffic).
- **TPS (Transactions Per Second):** Financial state-changing transactions—specifically **mandate creations/updates** and **card charge authorizations/ledger postings**. One user action or one scheduled mandate might generate multiple internal RPS (auth check, idempotency check, token fetch, ledger write) for a single financial TPS.

### Rate Limiting & Throttling Strategy
We apply rate limiting at **three distinct layers**:
1. **Ingress / Merchant API Rate Limiting (Token Bucket / Sliding Window in Redis):**
    - Prevents a single merchant or abusive caller from flooding mandate creation or on-demand collection APIs (`429 Too Many Requests` with `Retry-After` header).
2. **Per-Card / Per-Mandate Velocity & Anti-Abuse Throttling:**
    - Caps how many collection attempts can be made against the same card/mandate per hour/day to prevent card-testing, accidental duplicate scheduling, or aggressive retry loops.
3. **Outbound Acquirer / Card Network Rate Limiter (Leaky Bucket / Token Bucket per Gateway & BIN/Issuer):**
    - Card networks and acquirers enforce strict TPS/burst caps and penalize excessive declines or bursts. Our outbound adapter paces requests per acquirer/route so we stay within negotiated limits and shed/defer excess load cleanly into delayed retry queues rather than getting hard-banned or throttled upstream.

### Throttling & Rate Limiting Flow

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'background': '#FFFFFF',
    'mainBkg': '#F8FAFC',
    'primaryColor': '#FEF3C7',
    'primaryTextColor': '#0F172A',
    'primaryBorderColor': '#D97706',
    'secondaryColor': '#E0F2FE',
    'secondaryTextColor': '#0F172A',
    'secondaryBorderColor': '#0284C7',
    'tertiaryColor': '#DCFCE7',
    'tertiaryTextColor': '#0F172A',
    'tertiaryBorderColor': '#16A34A',
    'lineColor': '#475569',
    'textColor': '#0F172A',
    'edgeLabelBackground': '#FFFFFF'
  }
}}%%
flowchart LR
    Req["Incoming Request /<br/>Queued Charge"] --> IngressRL{"Ingress Rate Limit<br/>(Merchant / IP)"}
    IngressRL -- "Exceeded (429)" --> Reject["Return 429 +<br/>Retry-After"]
    IngressRL -- "Allowed" --> VelCheck{"Mandate / Card<br/>Velocity Check"}
    VelCheck -- "Too Frequent" --> Defer["Defer / Reject<br/>Velocity Exceeded"]
    VelCheck -- "Allowed" --> OutRL{"Outbound Acquirer<br/>Pacer (Token Bucket)"}
    OutRL -- "Quota Full" --> DelayQ["Hold / Requeue with<br/>Short Jitter Delay"]
    OutRL -- "Token Acquired" --> Acquirer["Call Card Network /<br/>Acquirer Gateway"]
```

---

### Follow-Up Questions & Answers — Section 3 (Latency, Throttling, Rate Limiting, TPS & RPS)

**Q3.1: Why use a Token Bucket algorithm for outbound acquirer pacing instead of a fixed window counter?**
- **Answer:** A fixed window counter allows up to $2\times$ the allowed rate right on the boundary between two windows (e.g., at the end of second 1 and start of second 2), which can trigger burst throttling at external payment gateways. A **Token Bucket** smooths traffic while still allowing controlled short bursts up to the bucket capacity, matching how downstream payment gateways enforce rate limits.

**Q3.2: What is the difference between throttling and rejecting (`429`) in a mandate collection pipeline?**
- **Answer:** For **synchronous external API callers**, rejecting with `429 Too Many Requests` (and a `Retry-After` hint) protects the service immediately. For **asynchronous scheduled mandate collections**, dropping a valid scheduled charge permanently is unacceptable—instead, throttling means **pacing/delaying** execution within the allowed billing window (or moving it to a delayed retry queue with jitter) while alerting if backlog age approaches SLA limits.

---

## 4. Database Choices

No single database fits every workload pattern in a mandate payment system cleanly. A **polyglot persistence** design aligns each data store with its consistency, access pattern, and compliance needs:

1. **Mandate & Schedule Store — Sharded Relational Database (e.g., PostgreSQL with horizontal sharding or distributed SQL like CockroachDB/Vitess):**
    - *Why:* Mandate state transitions (`ACTIVE` $\rightarrow$ `PAUSED` $\rightarrow$ `REVOKED`), schedule updates (`next_run_at`), and uniqueness constraints require **ACID transactions** and strong consistency so a cancelled mandate isn't mistakenly billed.
    - *Sharding Key:* Shard by `mandate_id` (or `merchant_id` if per-merchant queries dominate), paired with a dedicated due-schedule index/table partitioned by time bucket and shard so the scheduler can scan due items efficiently.

2. **Double-Entry Ledger & Collection Attempts — ACID Relational Database with Append-Only / Immutable Ledger Semantics:**
    - *Why:* Financial accounting requires strict atomicity (debit and credit entries commit together), serializable/repeatable-read isolation, and immutable history. Every collection attempt has a unique `idempotency_key` constraint at the database level as a final safety net against race conditions.

3. **Token Vault / Sensitive Payment Credentials — Isolated, Encrypted Vault / KMS-Backed Store:**
    - *Why:* Network tokens, cryptogram metadata, and card attributes require strict access control, envelope encryption, key rotation, and detailed audit trails separate from general business tables.

4. **Distributed Locks, Rate Limiter & Hot State — Redis Cluster (with AOF/replication):**
    - *Why:* Sub-millisecond distributed lock leases (preventing two workers from simultaneously executing the same mandate attempt), sliding/token-bucket rate limit counters, and short-lived idempotency/status caches. Because Redis is used alongside durable DB constraints and queues, cache eviction never corrupts financial truth.

5. **Analytics, Reporting & Reconciliation Warehouse — Columnar / Object-Store Lakehouse (e.g., Snowflake / BigQuery / Iceberg):**
    - *Why:* Heavy analytical queries (cohort retention, authorization rate by BIN/issuer, dunning recovery metrics, daily settlement reconciliation) are streamed via CDC (Change Data Capture) so OLTP databases remain fast and uncontended.

---

### Follow-Up Questions & Answers — Section 4 (Database Choices)

**Q4.1: Why not use NoSQL (like MongoDB or DynamoDB) as the primary store for the financial ledger?**
- **Answer:** Financial ledgers rely heavily on multi-row ACID guarantees, strict uniqueness constraints, relational integrity between mandates, invoices/cycles, attempts, and debit/credit postings, and point-in-time auditability. While some NoSQL stores support transactions, relational databases (or distributed SQL) provide mature ACID semantics, strong constraint enforcement, and straightforward transactional integrity for money movement.

**Q4.2: How do you prevent a database unique constraint or hot shard from becoming a bottleneck during peak collection hours?**
- **Answer:**
    - Avoid sequential auto-increment IDs or single monotonically increasing timestamp keys as the primary shard key—use hashed/UUID keys (`mandate_id` / `attempt_id`) to spread writes evenly across shards.
    - Keep ledger writes compact and append-only, archive old historical partitions off the hot OLTP tables periodically, and tune connection pooling (e.g., PgBouncer in transaction pooling mode) so thousands of workers don't exhaust DB backends.

---

## 5. Scaling

### Horizontal Scaling Across Components
1. **API Gateway & Stateless Microservices (Mandate Service, Collection Orchestrator, Webhook Worker):**
    - Scale horizontally behind load balancers based on CPU, memory, queue lag, and `p99` latency. Keep them stateless so any instance can serve any request.
2. **Distributed Scheduler (Partitioned Time-Bucket + Lease Model):**
    - Partition schedule slots into $N$ logical buckets/shards (e.g., `bucket_id = hash(mandate_id) % 64` or time-slice partitions). Scheduler workers acquire leases on partitions via DB/Redis with a **fencing token** (monotonically increasing lease version). If a scheduler node pauses or dies, another node takes over the partition and stale writes with older fencing tokens are rejected.
3. **Message Queue (Partitioned Topics/Queues):**
    - Partition collection jobs by `mandate_id` (or `customer_id`) when per-mandate ordering matters (e.g., ensuring an attempt and its subsequent retry or cancellation are evaluated in order), while allowing high consumer parallelism across partitions.
4. **Database Scaling:**
    - **Read Scaling:** Route read-heavy mandate lookups and status checks to read replicas (accepting minor replication lag where acceptable, or reading from primary for post-write read-your-own-writes).
    - **Write Scaling:** Shard mandate and ledger tables horizontally as row counts and write TPS grow; partition large tables by time (`created_at` / `billing_cycle_date`) to speed up index scans, vacuuming, and archival.
5. **External Acquirer / Multi-Gateway Routing:**
    - Outbound card network/acquirer capacity often caps single-endpoint TPS. Support **multi-acquirer / multi-PSP routing** (primary + secondary acquirer) dynamically weighted by health, authorization rate, cost, and current rate-limit headroom.

---

### Follow-Up Questions & Answers — Section 5 (Scaling)

**Q5.1: What is a fencing token, and why is it needed in a distributed scheduler?**
- **Answer:** When a scheduler worker acquires a lease on a schedule partition, it receives a monotonically increasing number called a **fencing token** (e.g., `lease_epoch = 42`). If a GC pause or network hiccup causes Worker A to think it still holds the lease after Worker B acquires `lease_epoch = 43`, Worker A's stale updates/enqueues are rejected by checking `epoch >= current_epoch`. This prevents split-brain duplicate scheduling.

**Q5.2: What if a single merchant or billing batch has $2\text{ million}$ mandates due at the exact same minute?**
- **Answer:** Even if $2\text{ million}$ mandates share the same due timestamp, the scheduler shouldn't dump an unpaced wall of work at once if downstream gateways can only handle $2,000\text{ TPS}$. The scheduler can spread/jitter execution across a configured billing window (e.g., a $15\text{-minute}$ or $60\text{-minute}$ window for non-time-critical subscriptions) and enforce outbound token-bucket pacing so the system sustains steady throughput without overwhelming external networks.

---

## 6. Resilience

### Failure Modes & Mitigation Strategies

1. **Issuer / Acquirer Outage or Severe Latency Degradation:**
    - *Mitigation:* Wrap outbound calls in **Circuit Breakers** (Closed $\rightarrow$ Open $\rightarrow$ Half-Open) per acquirer/BIN/network. When a circuit opens for a degraded acquirer, route eligible traffic to a backup acquirer (if permitted by mandate/network rules) or defer retryable soft-decline jobs to a delayed retry queue with exponential backoff and jitter.

2. **Duplicate Collection / Double Charge Risk:**
    - *Mitigation:* Enforce idempotency at every boundary:
        - Deterministic `idempotency_key` per collection attempt stored with a unique constraint in the DB.
        - Distributed lock with TTL during active execution + atomic state check (`status == SCHEDULED_DUE`) before charging.
        - Pass idempotency/unique transaction references to payment gateways/networks.

3. **Worker Crash Mid-Execution:**
    - *Mitigation:* Use message queue visibility timeouts / consumer offset commits *after* durable state updates. If a worker crashes before committing the outcome, the message becomes visible again (or is re-consumed) and safely resumes via idempotency and status inquiry—never silently dropping a due collection.

4. **Poison Pill Messages (Malformed Payload or Unhandled Edge Case):**
    - *Mitigation:* After a configured number of processing exceptions, route the message to a **Dead Letter Queue (DLQ)** with full diagnostic context and trigger alerts so bad records don't block partition consumers.

5. **Token Expiration / Card Reissuance:**
    - *Mitigation:* Before attempting collection, check mandate `expiry_date` and `max_amount` limits. Where card networks support **Account Updater / Network Token Lifecycle Notifications**, automatically refresh stored token metadata and notify the merchant/customer proactively when a mandate is nearing expiry or requires re-consent.

6. **Observability & Reconciliation:**
    - *Mitigation:* Track key SLIs/SLOs: schedule lag (`now - scheduled_for`), queue depth, collection success/decline rates by reason code, outbound gateway latency & error rates, DLQ size, and daily automated ledger-vs.-acquirer settlement reconciliation discrepancies.

---

### Follow-Up Questions & Answers — Section 6 (Resilience)

**Q6.1: Why should we add jitter to exponential backoff when retrying soft declines?**
- **Answer:** If $50,000$ mandates fail at the exact same second and all retry after an exact $60\text{s}$, $120\text{s}$, and $240\text{s}$ schedule, they will collide in synchronized waves—creating **thundering herds** against the issuer/gateway and our own queues. Adding randomized jitter spreads retries evenly across time, improving recovery success and keeping load predictable.

**Q6.2: How do you handle a situation where a customer cancels their mandate while a collection attempt is already in flight?**
- **Answer:** Cancellation transitions the mandate state to `REVOKED` so *no future cycles or retries* can be initiated. For an attempt *already in flight* with the card network, authorization/clearing may still complete depending on timing; we record the outcome accurately in the ledger, emit the webhook event, and—if business/regulatory rules require—initiate a refund/reversal workflow rather than corrupting the historical ledger entry.

---

## Quick Summary Checklist for System Design Interviews

| Dimension | Core Takeaway |
| :--- | :--- |
| **HLD** | Separate Mandate Lifecycle & Partitioned Scheduler from Queue-backed Collection Orchestrator, PCI-isolated Token Vault, and Double-Entry Ledger. |
| **Math** | Model monthly volume, peak-day/hour burst multipliers, retry amplification, storage growth, and outbound gateway caps. |
| **Latency & Traffic** | Keep sync APIs fast (`p99 < 250ms`), run collections asynchronously, distinguish RPS vs. TPS, and rate-limit at ingress, per-mandate/card, and per-acquirer. |
| **Databases** | Sharded ACID relational store for mandates & double-entry ledger, Redis for locks/rate limits, isolated vault for tokens, warehouse for analytics/reconciliation. |
| **Scaling** | Stateless services, partitioned scheduler leases with fencing tokens, partitioned queues, DB sharding/partitioning, and multi-acquirer routing. |
| **Resilience** | Idempotency keys everywhere, soft vs. hard decline classification, exponential backoff + jitter, circuit breakers, DLQs, and settlement reconciliation. |