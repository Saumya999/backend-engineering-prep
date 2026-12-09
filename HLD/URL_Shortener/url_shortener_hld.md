# High-Level Design (HLD): Distributed URL Shortener (TinyURL / Bitly)

A comprehensive, interview-ready architectural blueprint covering system design decisions, capacity estimations, traffic management, database selection, horizontal scaling, and fault resilience.

---

## 1. Concept of HLD, Decision Making & Architectural Choices

### 1.1 System Requirements

#### Functional Requirements
* **URL Shortening:** Given a long URL, generate a unique, shorter alias (e.g., `https://short.ly/a1B2c3D`).
* **URL Redirection:** When a user accesses a short link, redirect them to the original long URL with minimal latency.
* **Custom Aliases (Optional):** Users can specify a custom short link (e.g., `https://short.ly/my-brand`).
* **Expiration (TTL):** Links can expire after a default timespan or a user-specified duration.
* **Analytics (Async):** Track click counts, referrer, geographic location, and device types without slowing down redirection.

#### Non-Functional Requirements
* **High Availability:** The system must remain operational ($99.99\%$ uptime). If the redirection service goes down, millions of links break across the internet.
* **Low Latency:** Redirection must happen in near real-time ($< 10\text{ ms}$ p99 latency).
* **Read-Heavy Workload:** Typical read-to-write ratio is **$100:1$** (100 redirects for every 1 URL created).
* **Unpredictability:** Short URLs should not be easily guessable (sequential IDs pose scraping/security risks).

---

### 1.2 High-Level Architecture Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#FF0000', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#3730A3', 'lineColor': '#64748B', 'secondaryColor': '#10B981', 'tertiaryColor': '#F59E0B'}}}%%
flowchart TB
    Client([🌐 Client / Browser / Mobile])
    CDN[⚡ Cloudflare / Fastly Edge CDN]
    LB[⚖️ Load Balancer / API Gateway]
    
    subgraph WritePath ["✍️ Write Path (URL Creation)"]
        WriteSvc[Write Service]
        KGS[🔑 Key Generation Service / KGS]
        KGS_DB[(KGS Key Store)]
    end
    
    subgraph ReadPath ["📖 Read Path (URL Redirection)"]
        ReadSvc[Read / Redirect Service]
        Cache[(🚀 Redis Cluster Cache)]
    end
    
    subgraph Storage ["💾 Persistent Storage & Analytics"]
        PrimaryDB[(🗄️ Distributed NoSQL DB\ne.g., Cassandra / DynamoDB)]
        Kafka[[📨 Apache Kafka]]
        Analytics[📊 Analytics Consumers]
    end

    Client -->|1. GET /abc1234| CDN
    CDN -->|Cache Hit: 302 Redirect| Client
    CDN -->|Cache Miss| LB
    
    Client -->|POST /api/v1/shorten| LB
    LB -->|Route Read| ReadSvc
    LB -->|Route Write| WriteSvc
    
    ReadSvc -->|2. Check Cache| Cache
    Cache -.->|Cache Miss| PrimaryDB
    
    WriteSvc -->|Fetch Unused Key| KGS
    KGS <--> KGS_DB
    WriteSvc -->|3. Persist Mapping| PrimaryDB
    WriteSvc -->|4. Warm Cache| Cache
    
    ReadSvc -.->|5. Async Click Event| Kafka
    Kafka --> Analytics

    style Client fill:#0EA5E9,stroke:#0284C7,color:#fff
    style CDN fill:#8B5CF6,stroke:#6D28D9,color:#fff
    style LB fill:#F59E0B,stroke:#D97706,color:#fff
    style WriteSvc fill:#10B981,stroke:#059669,color:#fff
    style KGS fill:#EC4899,stroke:#DB2777,color:#fff
    style ReadSvc fill:#3B82F6,stroke:#2563EB,color:#fff
    style Cache fill:#EF4444,stroke:#DC2626,color:#fff
    style PrimaryDB fill:#1E293B,stroke:#0F172A,color:#fff
    style Kafka fill:#F97316,stroke:#EA580C,color:#fff
    style Analytics fill:#14B8A6,stroke:#0D9488,color:#fff
```

---

### 1.3 Key Architectural Decisions & Trade-offs

#### Decision 1: HTTP 301 vs. HTTP 302 Redirection
* **HTTP 301 (Moved Permanently):** The browser caches the redirect. Subsequent requests go directly to the long URL, bypassing our servers.
    * *Pros:* Reduces server load and bandwidth costs.
    * *Cons:* We lose visibility into click analytics, and updating/expiring the destination URL becomes impossible until browser cache clears.
* **HTTP 302 (Found / Temporary Redirect):** The browser hits our server every time before redirecting.
    * *Pros:* Accurate real-time analytics, ability to revoke/update links, A/B testing, and geo-routing.
    * *Cons:* Higher read load on our infrastructure.
* **Verdict:** Use **HTTP 302** (or **307**) for systems requiring analytics and link management; use **HTTP 301** only for static, unmonitored links.

#### Decision 2: Short Key Generation Strategy
1. **Hashing (MD5 / SHA-256) + Base62 Encoding:**
    * Hash the long URL and take the first 7 characters.
    * *Problem:* Hash collisions! Two different URLs might produce the same 7-character prefix, requiring DB lookups and salt-appending retries on every write. Also, two users shortening the same URL get the same hash (bad for user-specific analytics).
2. **Auto-Incrementing DB ID + Base62:**
    * Use a sequence ID ($1, 2, 3...$) and convert to Base62 (`[a-z, A-Z, 0-9]`).
    * *Problem:* Single point of failure on the DB counter; sequential IDs are easily enumerable/guessable.
3. **Offline Key Generation Service (KGS) — *Chosen Approach*:**
    * Pre-generate random 7-character Base62 keys offline and store them in a `KeysDB` (split into `Unused_Keys` and `Used_Keys`).
    * Application servers fetch batches of keys into local memory.
    * *Pros:* Zero collisions, $O(1)$ write latency, non-sequential (unpredictable), and decoupled from the main database.

---

### 1.4 Follow-Up Questions & Answers (Section 1)

> **Q1: If an application server crashes while holding a batch of 1,000 pre-fetched keys from KGS in its RAM, what happens to those keys?**
> **Answer:** Those 1,000 keys are simply lost/wasted. Since a 7-character Base62 keyspace yields $62^7 \approx 3.5 \text{ trillion}$ unique keys, losing a few thousand keys during rare server crashes is completely negligible and worth the massive performance boost of avoiding database locks per request.

> **Q2: How do you prevent two KGS instances from handing out the same key concurrently?**
> **Answer:** KGS keeps a synchronized in-memory queue protected by a mutex/lock. When moving keys from the `Unused_Keys` table to the `Used_Keys` table in the KGS database, it uses atomic transactions (`SELECT ... FOR UPDATE SKIP LOCKED` in SQL or atomic batch pops in Redis/DynamoDB) so no two KGS nodes ever claim the same batch.

---

## 2. Back-of-the-Envelope Calculations

### 2.1 Traffic & Throughput Estimations
Assume our service handles **100 Million new URLs created per month** and has a **$100:1$ Read-to-Write ratio**.

* **Write Traffic (New URLs):**
  $$\text{Writes/month} = 100 \times 10^6$$
  $$\text{Seconds/month} \approx 30 \text{ days} \times 24 \text{ hrs} \times 3600 \text{ secs} = 2.592 \times 10^6 \approx 2.5 \times 10^6 \text{ seconds}$$
  $$\text{Average Write RPS} = \frac{100 \times 10^6}{2.5 \times 10^6} = \mathbf{40 \text{ Writes/sec}}$$
  $$\text{Peak Write RPS (3x)} = \mathbf{120 \text{ Writes/sec}}$$

* **Read Traffic (Redirections):**
  $$\text{Reads/month} = 100 \times 10^6 \times 100 = 10 \text{ Billion reads/month}$$
  $$\text{Average Read RPS} = 40 \times 100 = \mathbf{4,000 \text{ Reads/sec}}$$
  $$\text{Peak Read RPS (3x)} = \mathbf{12,000 \text{ Reads/sec}}$$

---

### 2.2 Storage Estimations (5-Year Horizon)
* **Total URLs stored over 5 years:**
  $$100 \times 10^6 \text{ URLs/month} \times 12 \text{ months} \times 5 \text{ years} = \mathbf{6 \text{ Billion URLs}}$$

* **Size per Database Record:**
    * `short_key`: $7 \text{ bytes}$
    * `long_url`: $\approx 500 \text{ bytes}$ (average)
    * `created_at` & `expires_at`: $16 \text{ bytes}$
    * `user_id` & metadata: $\approx 77 \text{ bytes}$
    * **Total per record:** $\approx \mathbf{600 \text{ bytes}}$

* **Total Storage Needed:**
  $$6 \times 10^9 \text{ records} \times 600 \text{ bytes} = 3.6 \times 10^{12} \text{ bytes} = \mathbf{3.6 \text{ TB}}$$
  *(With a $3\times$ replication factor for durability: **$10.8 \text{ TB}$**).*

---

### 2.3 Bandwidth & Cache Memory Estimations
* **Incoming Write Bandwidth:** $40 \text{ writes/sec} \times 600 \text{ bytes} = 24 \text{ KB/sec}$ (Negligible).
* **Outgoing Read Bandwidth:** $4,000 \text{ reads/sec} \times 600 \text{ bytes} = \mathbf{2.4 \text{ MB/sec}}$ (Peak: $\sim 7.2 \text{ MB/sec}$).
* **Cache Memory (80-20 Rule):**
    * $20\%$ of daily traffic generates $80\%$ of reads.
    * Daily read requests = $4,000 \text{ reads/sec} \times 86,400 \text{ secs/day} \approx 345.6 \text{ Million reads/day}$.
    * To cache the hottest $20\%$ of daily URLs:
      $$0.20 \times 345.6 \times 10^6 \times 600 \text{ bytes} \approx 41.4 \text{ GB}$$
    * A single modern **64 GB Redis node** (or a 3-node cluster with replication) easily holds the entire hot dataset in RAM!

---

### 2.4 Key Length Calculation (Base62)
Using Base62 (`[a-z]` = 26, `[A-Z]` = 26, `[0-9]` = 10 $\rightarrow 62$ characters):
* $62^5 \approx 916 \text{ Million}$ (Too small for 6 Billion URLs)
* $62^6 \approx 56.8 \text{ Billion}$ (Sufficient, but gets tight with key wastage)
* **$62^7 \approx 3.52 \text{ Trillion}$** (**Optimal**: comfortably supports 6 Billion URLs for decades with $<0.2\%$ keyspace saturation).

---

### 2.5 Follow-Up Questions & Answers (Section 2)

> **Q1: Why did we multiply average RPS by 3x for Peak RPS? What if a celebrity tweets a short link causing a sudden 100x spike?**
> **Answer:** The $3\times$ multiplier accounts for normal diurnal (day/night) traffic cycles. For viral spikes (celebrity tweets), auto-scaling compute alone isn't fast enough. Instead, **CDN Edge Caching** and **Redis Read Replicas** absorb the viral spike for that single hot key without ever touching the primary database.

> **Q2: If we only need 3.6 TB of storage over 5 years, why not just use a single vertical PostgreSQL server?**
> **Answer:** While 3.6 TB fits on a single modern NVMe drive, a single database node introduces a **Single Point of Failure (SPOF)**, limits write IOPS during traffic bursts, and creates a network bandwidth bottleneck. Distributed storage guarantees multi-AZ high availability and seamless horizontal scaling.

---

## 3. Latency, Throttling, Rate Limiting, TPS & RPS

### 3.1 Understanding RPS vs. TPS in URL Shortener
* **RPS (Requests Per Second):** Measures raw HTTP requests hitting the Load Balancer/API Gateway. In our design:
    * **Read RPS:** $4,000 \text{ avg}$ / $12,000 \text{ peak}$ (Lightweight `GET` requests).
    * **Write RPS:** $40 \text{ avg}$ / $120 \text{ peak}$ (`POST` requests).
* **TPS (Transactions Per Second):** Measures complete end-to-end business operations involving state mutations, cache updates, and database commits.
    * For **Writes**, $1 \text{ RPS} = 1 \text{ TPS}$ (Key fetch + DB insert + Cache write).
    * For **Reads**, if $90\%$ of requests hit the CDN or Redis cache, $12,000 \text{ Read RPS}$ translates to only **$1,200 \text{ Database Read TPS}$**.

---

### 3.2 Latency Breakdown & Optimization Budget

Target **p99 Read Latency: $< 15\text{ ms}$** (excluding client-to-edge network transit).

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#0284C7', 'lineColor': '#475569'}}}%%
gantt
    title Read Path Latency Budget (Cache Hit vs Cache Miss)
    dateFormat X
    axisFormat %L ms
    
    section Cache Hit (95% Traffic - Total: ~5ms)
    API Gateway & Rate Limit (1ms)   :done, a1, 0, 1
    Read Service Routing (1ms)       :done, a2, 1, 2
    Redis Cluster Lookup (2ms)       :active, a3, 2, 4
    Async Kafka Push + 302 Resp (1ms):done, a4, 4, 5

    section Cache Miss (5% Traffic - Total: ~18ms)
    API Gateway & Rate Limit (1ms)   :done, b1, 0, 1
    Redis Miss Check (2ms)           :done, b2, 1, 3
    NoSQL Primary Key Lookup (10ms)  :crit, b3, 3, 13
    Async Cache Populate (3ms)       :active, b4, 13, 16
    HTTP 302 Response (2ms)          :done, b5, 16, 18
```

#### How We Minimize Latency:
1. **Edge Caching (CDN):** Popular links are cached at Cloudflare/CloudFront PoPs globally, returning `302` in $< 5\text{ ms}$ without reaching our origin servers.
2. **Connection Pooling:** Persistent TCP/HTTP2 connections between API Gateway, microservices, Redis, and DB eliminate TLS handshake overhead.
3. **Fire-and-Forget Analytics:** Click events are pushed asynchronously to a local memory buffer and flushed in batches to Kafka—never blocking the `302` response.

---

### 3.3 Rate Limiting & Throttling Architecture

To prevent abuse (e.g., bots scraping short URLs, DDoS attacks, or spam link creation), we enforce multi-tiered rate limiting at the **API Gateway** backed by **Redis**.

#### Rate Limiting Algorithms Comparison
| Algorithm | How It Works | Pros | Cons | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Token Bucket** | Tokens refill at fixed rate $r$; bucket holds max $b$ tokens. Each request consumes 1 token. | Allows controlled bursts; memory efficient ($O(1)$ per user). | Two parameters ($r, b$) require tuning. | **API Write/Read endpoints** (Chosen). |
| **Leaky Bucket** | Requests enter a FIFO queue and process at a constant rate. | Smooths out spiky traffic downstream. | Bursts cause queuing delays or dropped requests. | Background analytics ingestion. |
| **Sliding Window Log** | Stores timestamp of every request in a sorted set. | Highly accurate; no boundary spike issues. | High memory usage for high-RPS users. | Strict login/auth endpoints. |

#### Throttling Tiers (HTTP `429 Too Many Requests`)
* **Anonymous Users (by IP):** Max $10 \text{ writes/min}$, $100 \text{ reads/min}$.
* **Free Authenticated Users (by API Key):** Max $100 \text{ writes/min}$, $1,000 \text{ reads/min}$.
* **Enterprise Users:** Custom SLA limits (e.g., $10,000 \text{ writes/min}$).
* **Response Headers:** Return `X-RateLimit-Remaining` and `Retry-After` so well-behaved clients back off gracefully.

---

### 3.4 Follow-Up Questions & Answers (Section 3)

> **Q1: How do you implement an atomic Token Bucket rate limiter in Redis without race conditions under high concurrency?**
> **Answer:** Use a **Redis Lua Script**. Because Redis executes Lua scripts single-threadedly and atomically, checking the current token count, calculating refilled tokens based on `TIME`, decrementing by 1, and updating the TTL happen as one indivisible operation—preventing two concurrent requests from reading the same remaining token.

> **Q2: What happens if a malicious bot sends 50,000 requests/sec for non-existent short URLs (Cache Penetration Attack)?**
> **Answer:** Because the keys don't exist, every request misses Redis and hits the database! To prevent this:
> 1. **Bloom Filter:** Place an in-memory Bloom Filter in front of Redis/DB. If the Bloom Filter says a key *definitely does not exist*, immediately return `HTTP 404` in $< 0.1\text{ ms}$.
> 2. **Cache Null Values:** Cache non-existent keys in Redis with a short TTL (e.g., `key -> NULL`, TTL = 60s).

---

## 4. Database Choices & Data Modeling

### 4.1 SQL vs. NoSQL Analysis

| Criteria | Relational DB (PostgreSQL / MySQL) | Wide-Column / Key-Value NoSQL (DynamoDB / Cassandra) |
| :--- | :--- | :--- |
| **Access Pattern** | Complex joins, ad-hoc queries | Simple Key-Value lookup (`short_key` $\rightarrow$ `long_url`) |
| **Scalability** | Vertical first; manual sharding is complex | Native horizontal partitioning (auto-sharding via consistent hashing) |
| **Write Throughput** | Moderate (B-Tree index overhead) | Ultra-high (LSM-Tree append-only writes) |
| **ACID Guarantees** | Full ACID compliance | Tunable consistency (Eventual or Quorum) |
| **Verdict** | Good for **User & Billing data** | **Winner for URL Mappings** |

#### Why NoSQL (Amazon DynamoDB or Apache Cassandra) Wins:
1. **Zero Joins Needed:** We only ever query by `short_key` (for redirects) or `user_id` (for dashboard listing).
2. **Write-Optimized Engine:** LSM-Trees handle bursty URL creation writes effortlessly.
3. **Built-in TTL:** Both DynamoDB and Cassandra support native row-level **Time-To-Live (TTL)**, automatically purging expired links in the background without expensive `DELETE` cron jobs.

---

### 4.2 Database Schema Design

#### 1. `URL_Mappings` Table (DynamoDB / Cassandra)
* **Partition Key:** `short_key` (String, 7 chars) — *Ensures uniform distribution across shards.*
* **Attributes:**
    * `long_url` (String)
    * `user_id` (UUID, indexed via GSI for "My Links" dashboard)
    * `created_at` (Timestamp)
    * `expires_at` (Epoch Timestamp — *Configured as DB TTL attribute*)
    * `is_active` (Boolean)

#### 2. `Users` Table (PostgreSQL)
* **Primary Key:** `user_id` (UUID)
* **Attributes:** `email`, `api_key_hash`, `plan_tier`, `created_at`.

---

### 4.3 Follow-Up Questions & Answers (Section 4)

> **Q1: In Cassandra/DynamoDB, if two users try to register the exact same custom alias (e.g., `short.ly/sale`) at the exact same millisecond, how do you prevent overwriting?**
> **Answer:** Use **Conditional Writes / Lightweight Transactions (LWT)**:
> * In **DynamoDB:** `PutItem` with `ConditionExpression: "attribute_not_exists(short_key)"`.
> * In **Cassandra:** `INSERT INTO url_mappings (...) VALUES (...) IF NOT EXISTS;` (uses Paxos consensus under the hood).
    > Since custom aliases are rare compared to auto-generated keys, the slight consensus latency overhead is completely acceptable.

> **Q2: How do you efficiently support a user viewing all their shortened URLs ("My Links" page) if `short_key` is the Partition Key?**
> **Answer:** Create a **Global Secondary Index (GSI)** on `user_id` with `created_at` as the Sort Key. This allows fast paginated queries (`SELECT * FROM url_mappings WHERE user_id = ? ORDER BY created_at DESC LIMIT 20`) without scanning the main table.

---

## 5. Horizontal Scaling Strategy

### 5.1 Multi-Tier Scaling Architecture

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#2563EB', 'lineColor': '#64748B'}}}%%
flowchart LR
    Users([🌍 Global Users]) --> DNS[🌐 GeoDNS / Anycast]
    
    subgraph Region1 ["🇺🇸 US-East Region"]
        LB1[L7 Load Balancer]
        App1[Stateless App Cluster\nAuto-Scaling Group]
        Redis1[(Redis Cluster\nSharded + Replicas)]
        DB1[(Cassandra / DynamoDB\nGlobal Table Node)]
    end
    
    subgraph Region2 ["🇪🇺 EU-Central Region"]
        LB2[L7 Load Balancer]
        App2[Stateless App Cluster\nAuto-Scaling Group]
        Redis2[(Redis Cluster\nSharded + Replicas)]
        DB2[(Cassandra / DynamoDB\nGlobal Table Node)]
    end

    DNS -->|Low Latency Route| LB1
    DNS -->|Low Latency Route| LB2
    
    LB1 --> App1 --> Redis1 --> DB1
    LB2 --> App2 --> Redis2 --> DB2
    
    DB1 <==>|Active-Active\nCross-Region Replication| DB2

    style Users fill:#0EA5E9,stroke:#0284C7,color:#fff
    style DNS fill:#8B5CF6,stroke:#6D28D9,color:#fff
    style LB1 fill:#F59E0B,stroke:#D97706,color:#fff
    style LB2 fill:#F59E0B,stroke:#D97706,color:#fff
    style App1 fill:#10B981,stroke:#059669,color:#fff
    style App2 fill:#10B981,stroke:#059669,color:#fff
    style Redis1 fill:#EF4444,stroke:#DC2626,color:#fff
    style Redis2 fill:#EF4444,stroke:#DC2626,color:#fff
    style DB1 fill:#1E293B,stroke:#0F172A,color:#fff
    style DB2 fill:#1E293B,stroke:#0F172A,color:#fff
```

---

### 5.2 Layer-by-Layer Scaling Techniques

1. **Compute Tier (Stateless Microservices):**
    * Separate **Read Service** and **Write Service** into independent auto-scaling groups. Because reads outnumber writes $100:1$, we can scale Read pods to 50 instances while keeping Write pods at 5 instances.
    * Zero session state stored on app nodes; any node can handle any request.

2. **Cache Tier (Consistent Hashing):**
    * Partition Redis using **Consistent Hashing** (Redis Cluster with 16,384 hash slots).
    * Adding or removing a Redis node only remaps $\frac{1}{N}$ of the keys, preventing a catastrophic **Cache Stampede** (thundering herd on the DB).
    * Attach 2 **Read Replicas** per Redis master shard to absorb extreme read traffic.

3. **Database Tier (Partitioning & Replication):**
    * **Sharding Key:** `short_key` is already uniformly random (generated by KGS), guaranteeing even data distribution across all partitions with zero shard hotspots.
    * **Multi-Region Active-Active:** Use DynamoDB Global Tables or Multi-DC Cassandra so users in Europe read/write from `eu-central` while users in Asia read/write from `ap-south`.

4. **Database Cleanup (Data Archival):**
    * Links older than 5 years or expired via TTL are automatically purged from hot storage and archived to **Amazon S3 / Cold Storage** for compliance/analytics.

---

### 5.3 Follow-Up Questions & Answers (Section 5)

> **Q1: What is the "Hot Key" problem in Redis, and how do you solve it when one specific short link gets 100,000 requests/sec?**
> **Answer:** Even with consistent hashing, a single viral key lives on *one* Redis shard, potentially overwhelming that node's network interface.
> **Solutions:**
> 1. **Local In-Memory L1 Cache:** App servers maintain a tiny LRU cache (e.g., top 1,000 hottest keys with a 5-second TTL) in local RAM, absorbing viral spikes before hitting Redis.
> 2. **Key Salting / Read Replicas:** Append a random suffix (`abc1234#1` to `abc1234#10`) for known viral links to spread reads across 10 different Redis shards.

> **Q2: Why separate Read and Write services instead of deploying a single monolithic URL service?**
> **Answer:** **Fault isolation and asymmetric scaling.** If a sudden surge of bulk URL creation requests or a bug in KGS exhausts thread pools in the Write service, the Read service remains completely unaffected—ensuring existing short links continue redirecting with zero downtime.

---

## 6. System Resiliency & Fault Tolerance

### 6.1 Failure Modes & Mitigation Matrix

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#DC2626', 'lineColor': '#64748B'}}}%%
flowchart TD
    Req([Incoming Read Request]) --> CB{Circuit Breaker\nRedis Health}
    
    CB -->|Closed: Healthy| Redis[(Redis Cluster)]
    CB -->|Open: Redis Down| Fallback[Bypass Cache\nDirect DB + Rate Guard]
    
    Redis -->|Hit| Success([302 Redirect])
    Redis -->|Miss| DB[(NoSQL DB\nQuorum Read)]
    Fallback --> DB
    
    DB -->|Success| Success
    DB -->|Timeout / Failure| BackupDB[(Cross-Region\nReplica DB)]
    BackupDB --> Success

    style Req fill:#0EA5E9,stroke:#0284C7,color:#fff
    style CB fill:#F59E0B,stroke:#D97706,color:#fff
    style Redis fill:#10B981,stroke:#059669,color:#fff
    style Fallback fill:#EC4899,stroke:#DB2777,color:#fff
    style DB fill:#3B82F6,stroke:#2563EB,color:#fff
    style BackupDB fill:#8B5CF6,stroke:#6D28D9,color:#fff
    style Success fill:#14B8A6,stroke:#0D9488,color:#fff
```

---

### 6.2 Core Resiliency Patterns

1. **Circuit Breakers & Graceful Degradation:**
    * Wrap calls to Redis, KGS, and Kafka in **Circuit Breakers** (e.g., Resilience4j).
    * If Kafka (Analytics) goes down, the circuit opens and drops/spools analytics events locally—**never** failing a user's `302` redirect just because analytics is down.
    * If Redis goes down, traffic falls back to the database with aggressive concurrency limits (Bulkheads) to protect the DB from overload.

2. **Preventing Cache Stampede (Thundering Herd):**
    * When a popular cached key expires, thousands of concurrent requests might simultaneously miss the cache and hammer the database.
    * **Solution — Request Coalescing (Singleflight):** Only the *first* request acquires a distributed lock/mutex to query the DB and repopulate Redis; all other concurrent threads wait a few milliseconds and read the refreshed cache value.

3. **Database Durability & Replication:**
    * Configure **Quorum Reads/Writes** ($R + W > N$, e.g., $N=3, W=2, R=2$) in Cassandra, or rely on DynamoDB's synchronous multi-AZ replication across 3 Availability Zones.
    * Even if an entire AWS Availability Zone loses power, zero data is lost and automated failover happens in seconds.

4. **Asynchronous Backpressure & Dead Letter Queues (DLQ):**
    * Analytics events go through Kafka. If the analytics database slows down, Kafka buffers hours/days of click events safely on disk. Failed consumer messages are routed to a **DLQ** for replay after bug fixes.

---

### 6.3 Follow-Up Questions & Answers (Section 6)

> **Q1: Suppose an entire AWS Region (e.g., `us-east-1`) experiences a complete outage. How does your URL shortener survive?**
> **Answer:**
> 1. **Route 53 / GeoDNS Health Checks:** Automated health probes detect `us-east-1` failure within 10–30 seconds and reroute all DNS traffic to `us-west-2`.
> 2. **Active-Active Global Database:** Because `URL_Mappings` are asynchronously replicated across regions in real time, `us-west-2` already has all links created prior to the outage (with a tiny RPO of $< 1\text{ second}$).
> 3. **Independent KGS Key Ranges:** Each region's KGS is pre-allocated disjoint key batches, so `us-west-2` continues minting new short URLs with zero collision risk.

> **Q2: How do you handle silent data corruption or accidental deletion of URL mappings?**
> **Answer:** Enable **Point-in-Time Recovery (PITR)** on the primary database (allowing restoration to any second within the last 35 days) alongside automated daily snapshots replicated to an immutable S3 bucket with Object Lock enabled.