# System Design: Enterprise Distributed Notification System

A scalable, resilient, multi-channel notification platform (Push, Email, SMS, In-App) capable of handling millions of notifications per second with strict delivery guarantees, prioritization, and user preference enforcement.

---

## 1. High-Level Design (HLD) & Architectural Decision Making

### Core Requirements
* **Functional:** Multi-channel delivery (iOS/Android Push, Email, SMS, Webhooks), template management, user opt-in/opt-out preferences, priority queues (OTP vs. Promotional), scheduling, and delivery status tracking.
* **Non-Functional:** High availability ($99.99\%$), low latency for high-priority alerts ($< 1\text{s}$), at-least-once delivery with idempotency, and horizontal scalability.

### High-Level Architecture Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#1e293b', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#38bdf8', 'lineColor': '#94a3b8', 'secondaryColor': '#0f172a', 'tertiaryColor': '#1e1b4b'}}}%%
flowchart TD
    classDef client fill:#3b82f6,stroke:#1d4ed8,stroke-width:2px,color:#fff,font-weight:bold
    classDef gateway fill:#8b5cf6,stroke:#6d28d9,stroke-width:2px,color:#fff,font-weight:bold
    classDef service fill:#10b981,stroke:#047857,stroke-width:2px,color:#fff,font-weight:bold
    classDef queue fill:#f59e0b,stroke:#b45309,stroke-width:2px,color:#fff,font-weight:bold
    classDef db fill:#ec4899,stroke:#be185d,stroke-width:2px,color:#fff,font-weight:bold
    classDef external fill:#64748b,stroke:#334155,stroke-width:2px,color:#fff,font-weight:bold

    Producers["Upstream Services<br/>(Order, Auth, Marketing)"]:::client
    APIGW["API Gateway & Rate Limiter<br/>(Auth, Quota, Validation)"]:::gateway
    NotifCore["Notification Core Service<br/>(Enrichment, Prefs, Routing)"]:::service
    
    subgraph CacheAndDB ["Metadata & State Layer"]
        Redis[("Redis Cluster<br/>(User Prefs, Rate Counters, Dedup)")]:::db
        Cassandra[("Cassandra / DynamoDB<br/>(Notification Logs & State)")]:::db
        Postgres[("PostgreSQL<br/>(Templates & Metadata)")]:::db
    end

    subgraph MessageBus ["Prioritized Event Streaming (Kafka)"]
        HighPrio["Topic: High-Priority<br/>(OTPs, Fraud Alerts)"]:::queue
        MedPrio["Topic: Medium-Priority<br/>(Order Updates)"]:::queue
        LowPrio["Topic: Low-Priority<br/>(Marketing, Digests)"]:::queue
    end

    subgraph Workers ["Channel Dispatch Workers"]
        PushW["Push Worker Pool"]:::service
        EmailW["Email Worker Pool"]:::service
        SMSW["SMS Worker Pool"]:::service
    end

    subgraph Providers ["3rd Party Gateways"]
        APNS["APNs / FCM"]:::external
        SES["AWS SES / SendGrid"]:::external
        Twilio["Twilio / Vonage"]:::external
    end

    Producers -->|"REST / gRPC"| APIGW
    APIGW --> NotifCore
    NotifCore <--> Redis
    NotifCore <--> Postgres
    NotifCore --> Cassandra
    
    NotifCore --> HighPrio
    NotifCore --> MedPrio
    NotifCore --> LowPrio

    HighPrio & MedPrio & LowPrio --> PushW & EmailW & SMSW

    PushW --> APNS
    EmailW --> SES
    SMSW --> Twilio

    PushW & EmailW & SMSW -.->|"Async Status Update"| Cassandra
```

### Key Architectural Decisions & Trade-offs

| Decision Area | Chosen Approach | Alternative Considered | Rationale & Explanation |
| :--- | :--- | :--- | :--- |
| **Communication Model** | **Async Event-Driven (Kafka)** | Synchronous REST calls to workers | Decouples ingestion from slow 3rd-party providers (APNs, Twilio). Prevents cascading failures and absorbs massive traffic spikes (e.g., Black Friday sales). |
| **Queue Isolation** | **Separate Topics by Priority & Channel** | Single shared queue | Prevents "Head-of-Line Blocking." A 10-million marketing blast must never delay a 2FA OTP by even a millisecond. |
| **Template Rendering** | **Pre-worker / Worker-side Hydration** | Upstream service sends full HTML/Text | Keeps network payloads tiny, centralizes branding/localization, and allows non-engineers to update copy without code deployments. |
| **Delivery Guarantee** | **At-Least-Once + Idempotency Keys** | Exactly-Once (2PC) | Distributed 2PC across external vendors (Twilio/FCM) is impossible. At-least-once with Redis deduplication guarantees delivery while preventing double-texting. |

### Follow-Up Questions (HLD & Decision Making)

**Q1: Why not let upstream services call Twilio/FCM directly instead of building a centralized Notification Service?**
> **Answer:** Calling vendors directly creates tight coupling, duplicates rate-limiting/retry logic across dozens of microservices, makes global user preference enforcement (e.g., "Do Not Disturb" hours or global unsubscribe) nearly impossible, and prevents unified analytics/auditing.

**Q2: How do you handle bulk/broadcast notifications (e.g., sending a push notification to 50 million users simultaneously) without overwhelming the ingestion API?**
> **Answer:** Instead of passing 50 million individual user IDs through the standard ingestion API, we introduce a **Batch/Campaign Service**. The upstream system passes a `segment_id` (e.g., `ALL_US_USERS`). A dedicated Fan-out Worker reads user IDs in paginated chunks (e.g., 10,000 per batch) from an analytical store/read-replica and publishes them smoothly into the Low-Priority Kafka topic, respecting downstream throughput limits.

---

## 2. Back-of-the-Envelope (BOTE) Calculations

### Assumptions
* **Daily Active Users (DAU):** $50\text{ Million}$ ($5 \times 10^7$)
* **Average Notifications per User/Day:** $6$ (2 Push, 2 Email, 1 SMS, 1 In-App)
* **Total Daily Volume:** $50\text{M} \times 6 = 300\text{ Million}$ notifications/day
* **Peak Multiplier:** $5\times$ average traffic (during flash sales or breaking news)
* **Average Payload Size:** $1\text{ KB}$ (Metadata + rendered text)
* **Retention Period:** $90\text{ days}$ in hot/warm storage before archiving to S3/Cold Storage.

### Traffic & Throughput Estimations
1. **Average QPS (Queries Per Second):**
   $$\text{Average QPS} = \frac{300,000,000\text{ notifications}}{86,400\text{ seconds/day}} \approx 3,472\text{ QPS}$$
2. **Peak QPS:**
   $$\text{Peak QPS} = 3,472 \times 5 \approx 17,360\text{ QPS} \quad (\text{Design target: } 20,000\text{ QPS})$$
3. **Channel Breakdown at Peak ($20\text{k QPS}$):**
    * Push ($40\%$): $8,000\text{ QPS}$
    * Email ($30\%$): $6,000\text{ QPS}$
    * SMS ($15\%$): $3,000\text{ QPS}$
    * In-App ($15\%$): $3,000\text{ QPS}$

### Storage & Bandwidth Estimations
1. **Daily Storage Growth:**
   $$\text{Daily Storage} = 300\text{M} \times 1\text{ KB} = 300\text{ GB/day}$$
2. **90-Day Hot/Warm Storage:**
   $$\text{90-Day Storage} = 300\text{ GB} \times 90 = 27\text{ TB}$$
   *(With a replication factor of 3 in Cassandra, total disk footprint $\approx 81\text{ TB}$).*
3. **Cache Memory (User Preferences & Device Tokens):**
    * $50\text{M}$ active users $\times 500\text{ bytes}$ (device tokens + opt-in bitmask) $= 25\text{ GB}$ RAM.
    * Easily fits inside a modest 3-node Redis cluster (e.g., `r6g.xlarge` with $32\text{ GB}$ RAM each).
4. **Ingress/Egress Bandwidth at Peak:**
   $$\text{Peak Bandwidth} = 20,000\text{ QPS} \times 1\text{ KB} = 20\text{ MB/s} = 160\text{ Mbps}$$

### Follow-Up Questions (BOTE)

**Q1: Your calculation assumes $1\text{ KB}$ per notification. What changes if emails contain rich HTML templates and inline attachments?**
> **Answer:** Storing large HTML blobs directly in Kafka and Cassandra will degrade throughput and spike storage costs. Instead, we store the **template ID and dynamic JSON variables** ($\sim 300\text{ bytes}$) in Kafka/Cassandra, and store heavy assets/attachments in **AWS S3 / CDN**, passing only signed URLs to the Email Worker.

**Q2: How many Kafka partitions do you need to sustain $20,000\text{ QPS}$?**
> **Answer:** A single well-tuned Kafka partition can easily handle $1,000$ to $5,000\text{ messages/sec}$ depending on message size and acknowledgment settings (`acks=all`). For $20,000\text{ QPS}$ with room for consumer parallelism, provisioning **32 to 64 partitions** across the topics allows up to 64 parallel consumer worker instances per channel, ensuring near-zero consumer lag.

---

## 3. Latency, Throttling, Rate Limiting, TPS & RPS

### Performance Metrics & SLA Targets
* **Ingestion RPS (Requests Per Second):** $20,000\text{ RPS}$ peak at the API Gateway.
* **Processing TPS (Transactions Per Second):** $20,000\text{ TPS}$ end-to-end state transitions (Queued $\rightarrow$ Dispatched $\rightarrow$ Delivered).
* **End-to-End Latency SLAs:**
    * **P0 (Critical - OTP/2FA):** $p99 < 500\text{ ms}$
    * **P1 (Transactional - Receipts/Alerts):** $p99 < 3\text{ seconds}$
    * **P2 (Promotional - Marketing):** $p99 < 5\text{ minutes}$ (Best effort)

### Multi-Layered Rate Limiting & Throttling Architecture

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#1e293b', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#f43f5e', 'lineColor': '#94a3b8'}}}%%
sequenceDiagram
    autonumber
    participant Client as Upstream Service
    participant GW as API Gateway (Token Bucket)
    participant Core as Notification Core
    participant Redis as Redis (Sliding Window)
    participant Worker as SMS Worker
    participant Vendor as Twilio API (100 RPS Limit)

    Client->>GW: POST /v1/notify (tenant: "Marketing")
    GW->>GW: Check Tenant Quota (Token Bucket)
    alt Quota Exceeded
        GW-->>Client: 429 Too Many Requests (Retry-After: 5s)
    else Quota OK
        GW->>Core: Forward Request
        Core->>Redis: Check User Frequency Cap (Max 3 promos/day)
        alt User Fatigued
            Redis-->>Core: Cap Reached
            Core-->>Client: 202 Accepted (Dropped: Frequency Cap)
        else Allowed
            Redis-->>Core: Increment Counter & Allow
            Core->>Worker: Enqueue to Kafka
            Worker->>Worker: Local Rate Limiter (Leaky Bucket @ 100 RPS)
            Worker->>Vendor: Send SMS
            Vendor-->>Worker: 200 OK
        end
    end
```

### Three Levels of Traffic Control
1. **Upstream Tenant Rate Limiting (API Gateway - Token Bucket):** Prevents a noisy internal microservice (e.g., a buggy cron job) from exhausting shared infrastructure. Returns `HTTP 429` with `Retry-After` headers.
2. **User-Level Frequency Capping (Redis - Sliding Window Log/Counter):** Protects users from notification fatigue (e.g., *"Max 3 promotional pushes per user per 24 hours"*). Critical alerts (OTP) bypass this check.
3. **Downstream Vendor Throttling (Worker Pool - Leaky Bucket / Smooth Bursty):** External providers enforce strict TPS limits (e.g., Twilio shortcodes allow $100\text{ SMS/sec}$). Workers use distributed rate limiters (via Redis Lua scripts or Envoy egress proxies) to smooth out bursts so we don't get HTTP 429s or banned by vendors.

### Follow-Up Questions (Latency & Rate Limiting)

**Q1: Why use Token Bucket at the API Gateway, but Leaky Bucket at the Worker egress?**
> **Answer:** **Token Bucket** allows controlled bursts of traffic (good for internal services sending batches of alerts quickly), whereas **Leaky Bucket** enforces a strict, constant outflow rate, which is mandatory when talking to 3rd-party telecom/SMTP APIs that enforce rigid per-second TPS caps.

**Q2: How do you prevent a Redis network hop from adding latency to every single rate-limit check?**
> **Answer:** We use **Local In-Memory Token Buckets** inside each worker/gateway node that periodically sync quotas from Redis in batches (e.g., reserving 50 tokens at a time from Redis). This eliminates 98% of network round-trips while keeping global accuracy within acceptable bounds.

---

## 4. Database Choices & Data Modeling

### Polyglot Persistence Strategy

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#0f172a', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#14b8a6', 'lineColor': '#94a3b8'}}}%%
erDiagram
    USER_PREFERENCES ||--o{ DEVICE_TOKENS : owns
    NOTIFICATION_TEMPLATES ||--o{ NOTIFICATION_LOGS : generates

    USER_PREFERENCES {
        uuid user_id PK
        boolean push_enabled
        boolean email_enabled
        boolean sms_enabled
        jsonb category_opt_outs
        string quiet_hours_tz
    }

    DEVICE_TOKENS {
        uuid token_id PK
        uuid user_id FK
        string platform "iOS | Android | Web"
        string push_token
        timestamp last_active
    }

    NOTIFICATION_TEMPLATES {
        string template_id PK
        string locale
        string channel
        text subject_template
        text body_template
        int version
    }

    NOTIFICATION_LOGS {
        uuid user_id PK
        timeuuid notification_id CK
        string idempotency_key
        string channel
        string status "QUEUED | SENT | DELIVERED | FAILED"
        string vendor_msg_id
        timestamp created_at
    }
```

### Why Each Database Was Selected

1. **Apache Cassandra / Amazon DynamoDB (Notification Logs & Delivery History):**
    * **Workload:** Massive write-heavy throughput ($20,000+\text{ writes/sec}$), append-only status updates, and simple key-value / time-series range queries (e.g., *"Fetch last 50 notifications for `user_id`"*).
    * **Why:** LSM-tree storage engine optimizes sequential disk writes. Partitioning by `user_id` and clustering by `notification_id` (TimeUUID) guarantees fast, single-partition reads for user inbox feeds and automatic TTL-based data expiration after 90 days.
2. **PostgreSQL (Templates, Tenant Configs, User Preferences):**
    * **Workload:** Low write volume, high read volume, complex relational constraints, and ACID compliance (e.g., when a user clicks "Unsubscribe," it must be durably committed immediately).
    * **Why:** Strong consistency, JSONB support for flexible preference schemas, and transactional safety.
3. **Redis Cluster (Caching, Deduplication, Rate Counters):**
    * **Workload:** Sub-millisecond reads/writes for hot user preferences, device tokens, and `SETNX` idempotency locks (`TTL = 24h`).

### Follow-Up Questions (Database Choices)

**Q1: In Cassandra, updating a notification's status from `QUEUED` to `SENT` to `DELIVERED` creates tombstones/overwrites. Is that an anti-pattern?**
> **Answer:** Overwriting the same column repeatedly in Cassandra creates multiple SSTable versions before compaction. To optimize this, we either: (a) Model the log as an **immutable event table** (`PRIMARY KEY ((user_id), notification_id, status_timestamp)`) where each state change is a pure `INSERT`, or (b) Use **DynamoDB** with in-place item updates if query patterns require strict single-row state representation.

**Q2: What happens if a user updates their preferences in PostgreSQL, and Redis still holds the stale cached preference?**
> **Answer:** We use the **Cache-Aside + Write-Invalidate** pattern. When the Preference Service updates PostgreSQL, it synchronously deletes (`DEL`) the key in Redis within the same flow. As a safety net against race conditions, Redis keys also carry a short TTL (e.g., 15 minutes).

---

## 5. Scaling & Bottleneck Elimination

### Horizontal Scaling Blueprint

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#1e293b', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#a855f7', 'lineColor': '#94a3b8'}}}%%
flowchart LR
    classDef lb fill:#6366f1,stroke:#4338ca,stroke-width:2px,color:#fff
    classDef k8s fill:#0ea5e9,stroke:#0369a1,stroke-width:2px,color:#fff
    classDef kafka fill:#f59e0b,stroke:#b45309,stroke-width:2px,color:#fff
    classDef scale fill:#10b981,stroke:#047857,stroke-width:2px,color:#fff

    DNS["Geo-DNS / Anycast"] --> ALB["Layer 7 Load Balancers"]:::lb
    
    subgraph K8sCluster ["Kubernetes Auto-Scaling Cluster (HPA + KEDA)"]
        CorePods["Notification Core Pods<br/>(Scale on CPU / RPS)"]:::k8s
        PushPods["Push Workers<br/>(Scale on Kafka Lag)"]:::k8s
        EmailPods["Email Workers<br/>(Scale on Kafka Lag)"]:::k8s
    end

    subgraph PartitionedBus ["Partitioned Kafka Cluster"]
        P1["Partition 0..15"]:::kafka
        P2["Partition 16..31"]:::kafka
        P3["Partition 32..63"]:::kafka
    end

    ALB --> CorePods
    CorePods --> P1 & P2 & P3
    P1 & P2 & P3 --> PushPods & EmailPods
    
    KEDA["KEDA Autoscaler"] -.->|"Monitors Consumer Lag"| PushPods & EmailPods
```

### Key Scaling Mechanisms
1. **Stateless Compute + KEDA Event-Driven Autoscaling:**
    * API/Core pods scale via standard Kubernetes HPA based on CPU/RPS.
    * **Channel Workers** scale using **KEDA (Kubernetes Event-driven Autoscaling)** based on **Kafka Consumer Lag**. If the Low-Priority Email topic suddenly receives 5 million messages, KEDA scales Email Workers from 10 pods to 200 pods within seconds, then scales back to zero/minimum when drained.
2. **Connection Pooling & HTTP/2 Multiplexing:**
    * APNs (Apple) and FCM (Google) use HTTP/2. Workers maintain persistent, multiplexed HTTP/2 connection pools rather than opening a new TLS handshake per notification, boosting single-pod throughput by $10\times$.
3. **Database Sharding & Partition Key Design:**
    * Cassandra and Redis are partitioned by `user_id` (consistent hashing). Because notifications are naturally isolated per user, there are no cross-shard joins or distributed transactions.
4. **Hot-Partition Mitigation:**
    * If a single enterprise tenant sends millions of notifications at once, partitioning Kafka by `tenant_id` creates a hot partition. Instead, we partition Kafka by `hash(user_id)` or round-robin random keys, ensuring perfectly uniform load distribution across all brokers and consumers.

### Follow-Up Questions (Scaling)

**Q1: If you scale Email Workers to 500 pods to drain a massive queue, won't you overwhelm AWS SES / SendGrid?**
> **Answer:** Yes—scaling workers beyond vendor limits without coordination causes massive `429` throttling. We bind the worker pool's max replica count (`maxReplicas`) to the vendor's contracted TPS ceiling, and enforce a **Distributed Token Bucket in Redis** shared across all worker pods so aggregate outbound traffic never exceeds the vendor's SLA.

**Q2: How do you handle a celebrity user or a single webhook endpoint receiving thousands of events per second (Hot Key problem)?**
> **Answer:** For high-throughput webhook tenants, we isolate them onto dedicated Kafka partitions/consumer groups and batch multiple events into a single HTTP POST payload (`batch_size = 50` or `window = 500ms`), reducing outbound HTTP overhead by $50\times$.

---

## 6. Resiliency, Fault Tolerance & Disaster Recovery

### Failure Handling & Retry Pipeline

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#1e293b', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#eab308', 'lineColor': '#94a3b8'}}}%%
flowchart TD
    classDef worker fill:#10b981,stroke:#047857,stroke-width:2px,color:#fff
    classDef retry fill:#f59e0b,stroke:#b45309,stroke-width:2px,color:#fff
    classDef dlq fill:#ef4444,stroke:#b91c1c,stroke-width:2px,color:#fff
    classDef vendor fill:#6366f1,stroke:#4338ca,stroke-width:2px,color:#fff

    MainTopic["Main Channel Topic"] --> Worker["Channel Worker"]:::worker
    Worker --> CB{"Circuit Breaker<br/>(Vendor Health)"}
    
    CB -->|"Closed (Healthy)"| PrimaryVendor["Primary Vendor (e.g., Twilio)"]:::vendor
    CB -->|"Open (Vendor Down)"| FallbackVendor["Fallback Vendor (e.g., Vonage)"]:::vendor

    PrimaryVendor -->|"200 OK"| Success["Mark DELIVERED in DB"]
    PrimaryVendor -->|"5xx / Timeout"| RetryCheck{"Retry Count < 3?"}

    RetryCheck -->|"Yes"| RetryTopic["Retry Topic (Exponential Backoff + Jitter)<br/>10s -> 60s -> 300s"]:::retry
    RetryTopic --> Worker

    RetryCheck -->|"No (Max Retries) or 4xx Invalid"| DLQ["Dead Letter Queue (DLQ)"]:::dlq
    DLQ --> Alert["PagerDuty Alert & Replay Tooling"]
```

### Core Resiliency Patterns
1. **Exponential Backoff with Jitter + Non-Blocking Retry Topics:**
    * Workers never `Thread.sleep()` on failure (which blocks the Kafka consumer thread and triggers rebalance storms).
    * Instead, failed messages are published to delay topics (`retry-10s`, `retry-1m`, `retry-5m`) with randomized jitter ($\pm 20\%$) to prevent thundering herds when a vendor recovers.
2. **Circuit Breaker & Multi-Vendor Failover:**
    * Each worker tracks vendor error rates via a sliding-window Circuit Breaker. If Twilio's 5xx error rate exceeds $15\%$ over 30 seconds, the circuit trips **OPEN**, and traffic automatically fails over to **Vonage** (for SMS) or **SendGrid** (for Email).
3. **End-to-End Idempotency:**
    * Upstream services pass an `idempotency_key` (e.g., `order_12345_shipped`). Before dispatching, the worker executes `SET idemp:{key} 1 NX EX 86400` in Redis. If the key already exists (due to Kafka consumer rebalance or network retry), the duplicate is safely discarded.
4. **Dead Letter Queue (DLQ) & Replay Mechanism:**
    * Poison-pill messages (malformed payloads, permanently invalid phone numbers, or messages failing all retries) are routed to a DLQ. Operations engineers have an internal admin UI to inspect DLQ payloads, fix template bugs, and safely replay messages back into the main pipeline.
5. **Graceful Degradation (Load Shedding):**
    * During extreme infrastructure stress (e.g., a regional AWS AZ failure), the Notification Core sheds **P2 (Promotional)** traffic at the API Gateway (`503 Service Unavailable`) while reserving 100% of compute and Kafka bandwidth for **P0 (OTP/Security)** notifications.

### Follow-Up Questions (Resiliency)

**Q1: What happens if Redis goes completely down? Does your entire notification pipeline halt because idempotency and rate-limiting checks fail?**
> **Answer:** No—we design for **Fail-Open on non-critical checks**. If Redis is unreachable:
> * **Rate Limiting:** Falls back to local in-memory node counters.
> * **User Preferences:** Falls back to querying PostgreSQL read-replicas (with a circuit breaker).
> * **Idempotency:** Fails open for P0 alerts (better to risk a rare duplicate OTP than block user login completely) while logging an alert for reconciliation.

**Q2: How do you guarantee that a notification isn't lost if the Notification Core crashes right after receiving an HTTP request, before publishing to Kafka?**
> **Answer:** The Notification Core does **not** return `HTTP 202 Accepted` to the upstream caller until the Kafka producer receives an acknowledgment (`acks=all`, meaning the message is replicated across In-Sync Replicas). If the Core crashes before Kafka acknowledges, the upstream caller receives a timeout/`500` and safely retries using the same `idempotency_key`.