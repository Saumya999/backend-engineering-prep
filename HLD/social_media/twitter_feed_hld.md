# Twitter Feed High-Level Design (HLD)

## 1. HLD Concepts, Architecture & Decision Making

High-Level Design (HLD) defines the macro-architecture of a system: how major components communicate, where state lives, how data flows across read and write paths, and which trade-offs are accepted to meet non-functional requirements (latency, availability, consistency, and cost).

For a **Twitter-like Home Timeline (Feed)**, the core challenge is **asymmetric read/write traffic** and the **fan-out problem** (users following hundreds or thousands of accounts, while high-follower accounts—celebrities or breaking news outlets—have tens of millions of followers).

### Core Architectural Decisions & Trade-offs

1. **Fan-out-on-Write (Push) vs. Fan-out-on-Read (Pull) vs. Hybrid**
    * **Fan-out-on-Write (Push):** When User $A$ posts a tweet, a background worker pushes the tweet ID to the precomputed feed cache/list of every follower of $A$.
        * *Pros:* Ultra-fast reads ($O(1)$ or $O(\log N)$ lookup from a prebuilt timeline cache).
        * *Cons:* Heavy write amplification when a celebrity with $50\text{M}$ followers tweets ("celebrity / hotkey problem"), plus wasted work for inactive followers.
    * **Fan-out-on-Read (Pull):** When User $B$ opens their timeline, the service queries all followed users' recent tweets, merges/ranks them on the fly, and returns the page.
        * *Pros:* Zero write amplification; no wasted fan-out for inactive users.
        * *Cons:* High read latency and heavy scatter-gather load if a user follows $2,000$ accounts.
    * **Decision — Hybrid Fan-out:** Use **Fan-out-on-Write** for regular users (e.g., $< 100\text{k}$ followers) and **Fan-out-on-Read** for celebrity/high-follower accounts. At read time, fetch the precomputed push timeline and merge recent tweets from followed celebrities.

2. **Eventual Consistency vs. Strong Consistency**
    * **Decision — Eventual Consistency for Home Timelines:** Seeing a followed user's tweet $200\text{ ms}$ to $2\text{ s}$ later is acceptable for a social feed. However, **strong consistency** (or read-your-own-writes consistency) is desirable for a user's *own* newly created tweet so they immediately see their post go live.

3. **Synchronous Write Path vs. Asynchronous Fan-out Pipeline**
    * **Decision:** Persist the tweet and metadata synchronously to durable storage (returning `201 Created` quickly), then publish a `TweetCreated` event to a distributed message broker (e.g., Kafka) so asynchronous workers handle fan-out, search indexing, notifications, and analytics without blocking the user's post request.

4. **Stateless API Tier vs. Stateful Storage & Cache Tier**
    * **Decision:** Keep API gateways, feed aggregators, and write services stateless behind load balancers so they scale horizontally with zero session affinity issues.

### High-Level Architecture Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#FFFFFF', 'primaryColor': '#E3F2FD', 'primaryTextColor': '#0D47A1', 'primaryBorderColor': '#64B5F6', 'secondaryColor': '#E8F5E9', 'secondaryTextColor': '#1B5E20', 'secondaryBorderColor': '#81C784', 'tertiaryColor': '#FFF3E0', 'tertiaryTextColor': '#E65100', 'tertiaryBorderColor': '#FFB74D', 'lineColor': '#546E7A', 'textColor': '#263238'}}}%%
flowchart TB
    classDef client fill:#E3F2FD,stroke:#42A5F5,stroke-width:2px,color:#0D47A1
    classDef edge fill:#E0F7FA,stroke:#26C6DA,stroke-width:2px,color:#006064
    classDef compute fill:#E8F5E9,stroke:#66BB6A,stroke-width:2px,color:#1B5E20
    classDef broker fill:#FFF3E0,stroke:#FFA726,stroke-width:2px,color:#E65100
    classDef storage fill:#F3E5F5,stroke:#AB47BC,stroke-width:2px,color:#4A148C
    classDef cache fill:#FCE4EC,stroke:#EC407A,stroke-width:2px,color:#880E4F

    Client["Mobile / Web Client"]:::client
    CDN["CDN (Media & Static Assets)"]:::edge
    LB["API Gateway & Load Balancer"]:::edge

    WriteSvc["Tweet Write Service"]:::compute
    FeedSvc["Timeline Read / Aggregator Service"]:::compute
    SocialSvc["Social Graph Service (Follows)"]:::compute

    Kafka["Event Bus (Kafka: TweetEvents)"]:::broker
    FanoutWorker["Async Fan-out Workers"]:::compute

    TweetDB[("Tweet Store (Sharded NoSQL/SQL)")]:::storage
    GraphDB[("Social Graph Store")]:::storage
    FeedCache[("Home Timeline Cache (Redis)")]:::cache
    TweetCache[("Tweet Object Cache (Redis)")]:::cache
    ObjStore[("Object Storage (S3 - Images/Video)")]:::storage

    Client -->|Media Upload/Fetch| CDN
    CDN -->|Cache Miss| ObjStore
    Client -->|POST Tweet / GET Feed| LB

    LB --> WriteSvc
    LB --> FeedSvc
    LB --> SocialSvc

    WriteSvc -->|Persist Tweet| TweetDB
    WriteSvc -->|Publish TweetCreated| Kafka
    WriteSvc -->|Upload Media Ref| ObjStore

    Kafka --> FanoutWorker
    FanoutWorker -->|Read Followers| SocialSvc
    FanoutWorker -->|Push Tweet IDs Normal Users| FeedCache

    FeedSvc -->|Read Precomputed Feed| FeedCache
    FeedSvc -->|Pull Celebrity Tweets| TweetDB
    FeedSvc -->|Hydrate Tweet Details| TweetCache
    TweetCache -->|Cache Miss| TweetDB
    SocialSvc --> GraphDB
```

### Probable Follow-up Questions & Explanations (Section 1)

* **Q1: Why not use pure Fan-out-on-Write for everyone?**
    * *Explanation:* If a user with $50\text{M}$ followers posts a tweet, writing $50\text{M}$ entries into Redis lists takes significant time and memory, causing fan-out lag ("hot partition" / "celebrity problem"). Hybrid routing bypasses push amplification for high-follower accounts and pulls their recent tweets on read instead.
* **Q2: Why not use pure Fan-out-on-Read?**
    * *Explanation:* If an active user follows $1,500$ accounts, assembling a timeline on every refresh requires querying $1,500$ sources, filtering muted/blocked users, sorting by timestamp/relevance, and hydrating tweet payloads—pushing P99 latency well above acceptable thresholds.
* **Q3: How do we handle "read-your-own-writes" if the timeline is eventually consistent?**
    * *Explanation:* After a user creates a tweet, the client or feed service can also inject the newly created tweet ID directly into that author's own timeline view (or write it immediately to the author's local view/cache) while background fan-out propagates it to followers.

---

## 2. Back-of-the-Envelope Calculation

Let's establish realistic scale assumptions for a large-scale Twitter-like platform:

* **Total Registered Users:** $1\text{ billion}$
* **Daily Active Users (DAU):** $250\text{ million}$ ($25\%$ of registered users)
* **Read-to-Write Ratio:** $100:1$ (heavy timeline refreshes, scrolling, and profile views compared to posting)

### Traffic Calculations (RPS / QPS)

1. **Daily Tweet Writes:**
    * Suppose each DAU posts an average of $2$ tweets/day (including retweets/quotes, while most users lurk and a minority post frequently):
      $$\text{Tweets/day} = 250 \times 10^6 \times 2 = 500 \times 10^6 \text{ tweets/day} \approx 5.79\text{k tweets/sec (average)}$$
    * Applying a peak-to-average multiplier of $3\times$ (major events, breaking news, sports):
      $$\text{Peak Write QPS} \approx 5.79\text{k} \times 3 \approx 17.4\text{k writes/sec (say } \sim 20\text{k peak writes/sec)}$$

2. **Daily Timeline Reads:**
    * With a $100:1$ read-to-write ratio:
      $$\text{Timeline Reads/day} = 500 \times 10^6 \times 100 = 50 \times 10^{9} \text{ reads/day} \approx 578.7\text{k reads/sec (average)}$$
    * At $3\times$ peak:
      $$\text{Peak Read QPS} \approx 578.7\text{k} \times 3 \approx 1.74\text{M reads/sec (say } \sim 1.8\text{M–}2\text{M peak reads/sec)}$$

3. **Fan-out Write Amplification:**
    * Suppose an average tweet reaches an average of $200$ active followers via push fan-out:
      $$\text{Average Fan-out Ops/sec} = 5.79\text{k} \times 200 \approx 1.16\text{M cache/DB writes/sec}$$
    * Peak fan-out ops/sec (at $3\times$): $\approx 3.5\text{M ops/sec}$ (bounded by celebrity threshold rules).

### Storage Calculations

1. **Tweet Metadata Storage (per day):**
    * Text ($280$ chars $\approx 560\text{ bytes}$ in UTF-8) + IDs (`tweet_id`, `user_id`, `reply_to_id`), timestamps, flags, counters, JSON metadata $\approx 1\text{ KB}$ per tweet.
      $$\text{Daily Text/Metadata Storage} = 500 \times 10^6 \times 1\text{ KB} = 500\text{ GB/day}$$
      $$\text{Yearly Text/Metadata Storage (before replication/indexes)} \approx 500\text{ GB} \times 365 \approx 182.5\text{ TB/year}$$
    * With $3\times$ replication and indexes: $\approx 550\text{ TB/year}$.

2. **Media Storage (Images & Video):**
    * Suppose $20\%$ of tweets include media ($100\text{M}$ media items/day), averaging $500\text{ KB}$ per media item:
      $$\text{Daily Media Storage} = 100 \times 10^6 \times 500\text{ KB} = 50\text{ TB/day}$$
      $$\text{Yearly Media Storage} \approx 50\text{ TB} \times 365 \approx 18.25\text{ PB/year}$$

3. **Timeline Cache Memory Footprint:**
    * Suppose we store the top $800$ tweet IDs ($8\text{ bytes}$ per `tweet_id` $\implies 6.4\text{ KB}$ + metadata $\approx 8\text{ KB}$ per user timeline) for active users ($100\text{M}$ hot/active users in Redis):
      $$\text{Timeline Cache Memory} = 100 \times 10^6 \times 8\text{ KB} = 800\text{ GB}$$
    * With replication, overhead, and headroom ($\sim 2\times$): $\approx 1.6\text{ TB–}2\text{ TB}$ of distributed RAM.

### Probable Follow-up Questions & Explanations (Section 2)

* **Q1: Why use a $3\times$ peak-to-average ratio instead of $10\times$?**
    * *Explanation:* For a global consumer platform with $250\text{M}$ DAU across multiple time zones, traffic is naturally smoothed across regions. A $3\times$ peak captures viral events and regional prime time, while auto-scaling and rate limiting protect against unexpected spikes.
* **Q2: Why store only ~800 tweet IDs per user in the timeline cache instead of full tweet JSON objects?**
    * *Explanation:* Storing full JSON payloads in every follower's timeline duplicates the same tweet $200\times$ in memory, wasting gigabytes of RAM and making updates/deletions harder. Storing lightweight `tweet_id` (and author/score metadata) in the timeline cache and hydrating full tweet objects from a shared **Tweet Object Cache** saves massive memory and improves cache hit ratios.

---

## 3. Latency, Throttling, Rate Limiting, TPS & RPS

### Target Latency Budgets (End-to-End)

* **Home Timeline Read (`GET /v1/timeline/home`):**
    * P50: $< 50\text{ ms}$
    * P99: $< 150\text{–}200\text{ ms}$
* **Tweet Creation (`POST /v1/tweets`):**
    * P50: $< 80\text{ ms}$
    * P99: $< 250\text{ ms}$ (synchronous write + event publish; fan-out completes asynchronously within a few seconds).
* **Media Upload (`POST /v1/media`):** Handled via pre-signed URLs directly to object storage + CDN, keeping API latency low.

### RPS vs. TPS

* **RPS / QPS (Requests / Queries Per Second):** Measures incoming HTTP/gRPC requests to the API layer (e.g., a single `GET /timeline` request might fan out internally into multiple cache/DB queries).
* **TPS (Transactions Per Second):** Measures atomic state transitions or database/ledger commits per second (e.g., committing a tweet record and incrementing a counter). In high-read systems, **RPS is much higher than TPS** (and internal cache/DB ops per second can be several multiples of external RPS).

### Throttling & Rate Limiting

Rate limiting protects downstream databases, caches, and fan-out pipelines from abusive clients, runaway retries, or scraping storms.

* **Algorithms:**
    * **Token Bucket / Leaky Bucket:** Ideal for API rate limiting because it allows controlled short bursts while enforcing a steady average rate.
    * **Sliding Window Counter (in Redis):** Accurate across window boundaries with low memory overhead.
* **Key Dimensions:**
    * Per `user_id` (authenticated traffic): e.g., $300\text{ tweets}/3\text{ hours}$ or $10\text{ tweets/min}$, and $180\text{ timeline refreshes}/15\text{ min}$ (tunable by tier).
    * Per `IP` / `device_id` / `api_key` (unauthenticated or anti-abuse layer).
* **Throttling vs. Rate Limiting:**
    * *Rate limiting* enforces quotas per identity/client (returning `429 Too Many Requests` with `Retry-After`).
    * *Throttling* dynamically sheds or slows traffic at the system/service level when internal resources (CPU, DB connections, queue lag) approach saturation.

### Rate Limiting & Request Flow Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#FFFFFF', 'primaryColor': '#E3F2FD', 'primaryTextColor': '#0D47A1', 'primaryBorderColor': '#64B5F6', 'secondaryColor': '#E8F5E9', 'secondaryTextColor': '#1B5E20', 'secondaryBorderColor': '#81C784', 'tertiaryColor': '#FFF3E0', 'tertiaryTextColor': '#E65100', 'tertiaryBorderColor': '#FFB74D', 'lineColor': '#546E7A', 'textColor': '#263238'}}}%%
flowchart LR
    classDef client fill:#E3F2FD,stroke:#42A5F5,stroke-width:2px,color:#0D47A1
    classDef gateway fill:#E0F7FA,stroke:#26C6DA,stroke-width:2px,color:#006064
    classDef limiter fill:#FFF3E0,stroke:#FFA726,stroke-width:2px,color:#E65100
    classDef reject fill:#FFEBEE,stroke:#EF5350,stroke-width:2px,color:#B71C1C
    classDef service fill:#E8F5E9,stroke:#66BB6A,stroke-width:2px,color:#1B5E20

    Req["Incoming Request"]:::client
    GW["API Gateway"]:::gateway
    RL["Rate Limiter (Redis Token Bucket)"]:::limiter
    Drop["HTTP 429 Too Many Requests + Retry-After"]:::reject
    LoadGuard["Adaptive Load Shedder / Throttler"]:::limiter
    App["Core Feed / Tweet Service"]:::service

    Req --> GW
    GW --> RL
    RL -->|Quota Exceeded| Drop
    RL -->|Allowed| LoadGuard
    LoadGuard -->|System Overloaded| Drop
    LoadGuard -->|Healthy| App
```

### Probable Follow-up Questions & Explanations (Section 3)

* **Q1: Where should rate limiting live—in-memory per app node or centralized in Redis?**
    * *Explanation:* Centralized Redis (using atomic Lua scripts) enforces accurate global limits across all stateless API instances. However, to avoid a single point of failure or extra network hops on every read, a hybrid approach can use a short-TTL local cache or fail-open policy if Redis has a brief hiccup.
* **Q2: How do you prevent a "retry storm" when a downstream service slows down?**
    * *Explanation:* Clients should use **exponential backoff with jitter** so retries don't synchronize into periodic spikes, while servers enforce **request deadlines/timeouts**, **circuit breakers**, and **adaptive load shedding**.

---

## 4. Database Choices

Different data access patterns in a Twitter feed map naturally to specialized storage engines rather than a single monolithic database:

### 1. Tweet Store (Primary Persistent Store for Tweets)
* **Access Pattern:** High-volume writes ($20\text{k}$ peak/sec), point lookups by `tweet_id`, and range scans by `(user_id, tweet_id)` for a user's profile timeline. Billions/trillions of rows over time.
* **Choice:** **Distributed Sharded NoSQL (e.g., Apache Cassandra / ScyllaDB) or Horizontally Sharded Relational DB (e.g., Vitess / PostgreSQL with Citus)**.
    * *Why:* Cassandra/ScyllaDB excels at high write throughput, linear horizontal scaling, and time-ordered partition slices (`PARTITION KEY: user_id`, `CLUSTERING KEY: tweet_id DESC`), while a separate index/table keyed by `tweet_id` supports direct lookups.
* **Tweet ID Generation:** Use **Snowflake-like 64-bit IDs** (timestamp + worker/datacenter ID + sequence). These are roughly time-sortable, globally unique without coordination on every write, and fit compactly in $8\text{ bytes}$.

### 2. Social Graph Store (Followers & Following)
* **Access Pattern:** Fetch follower list of a user during fan-out (`user_id -> [follower_ids]`), fetch following list for pull/profile (`user_id -> [followee_ids]`), and check follow relationships.
* **Choice:** **Sharded Key-Value / Wide-Column Store (e.g., RocksDB-backed KV / Cassandra / MySQL sharded by `user_id`)**.
    * *Why:* At $1\text{B}$ users and billions of edges, a general-purpose graph database can struggle with hot super-nodes and memory cost unless carefully sharded. Partitioning adjacency lists by `user_id` with pagination supports fast fan-out reads.

### 3. Timeline Cache & Tweet Object Cache
* **Access Pattern:** Sub-$10\text{ ms}$ reads/writes for precomputed home feeds and hot tweet payloads.
* **Choice:** **Redis Cluster**.
    * *Why:* Redis Sorted Sets (`ZSET` scored by timestamp or Snowflake `tweet_id`) or Lists allow trimming to the latest $N$ (e.g., $800$) entries, while String/Hash keys store serialized `tweet_id -> tweet_payload` with TTLs.

### 4. Media & Static Assets
* **Access Pattern:** Large binary blobs (images, video segments) written once and read millions of times globally.
* **Choice:** **Object Storage (Amazon S3 / GCS) + CDN**.
    * *Why:* Keeps binary payloads out of primary databases and serves cached media from edge POPs close to users.

### Probable Follow-up Questions & Explanations (Section 4)

* **Q1: How do you shard the Tweet Store?**
    * *Explanation:* Shard by `tweet_id` (or `user_id` for user-timeline queries, with a `tweet_id` lookup mapping). Using consistent hashing or range/directory sharding allows adding shards smoothly as storage grows without resharding the entire dataset.
* **Q2: What happens when a user deletes a tweet or blocks/mutes someone?**
    * *Explanation:*
        * *Delete Tweet:* Mark the tweet as deleted in the Tweet Store, invalidate/evict it from the Tweet Object Cache, and emit a `TweetDeleted` event so timeline workers prune it asynchronously (and filter deleted IDs at read time if needed).
        * *Mute/Block:* Filter muted/blocked author IDs during timeline read/ranking (and optionally suppress future fan-out).

---

## 5. Scaling

Scaling a Twitter feed from thousands to millions of requests per second requires addressing **compute**, **data partitions**, **fan-out spikes**, and **hot keys**.

### Key Scaling Strategies

1. **Horizontal Scaling of Stateless Services**
    * Place API Gateways, Tweet Write Services, and Feed Aggregator Services behind L7/L4 load balancers with auto-scaling based on CPU, memory, and queue/request latency.
2. **Sharding & Consistent Hashing**
    * Partition Tweet Store, Social Graph, and Redis clusters using consistent hashing (with virtual nodes) so rebalancing moves only a small fraction of keys when nodes are added.
3. **Solving the Celebrity / Hotkey Problem**
    * **Hybrid Fan-out:** Bypass push fan-out for accounts above a follower threshold (e.g., $> 100\text{k}$ followers); pull their recent tweets at timeline read time.
    * **Hotkey Caching & Local Cache / Request Coalescing:** For ultra-viral tweets or hot keys, use request coalescing (single-flight) so concurrent cache misses for the same `tweet_id` issue only one DB query, and add jittered TTLs to prevent cache stampedes.
4. **Read Replicas & Multi-Region Deployment**
    * Deploy active-active or primary-secondary regional clusters with geo-DNS routing so users hit nearby edge/regional services, while replicating social graph and tweet events across regions.
5. **Backpressure & Queue Partitioning in Kafka**
    * Partition Kafka topics (e.g., by `author_id` or `follower_id` batch) and scale consumer groups horizontally. If consumer lag rises, prioritize active/online users over inactive users.

### Scaling & Hybrid Fan-out Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#FFFFFF', 'primaryColor': '#E3F2FD', 'primaryTextColor': '#0D47A1', 'primaryBorderColor': '#64B5F6', 'secondaryColor': '#E8F5E9', 'secondaryTextColor': '#1B5E20', 'secondaryBorderColor': '#81C784', 'tertiaryColor': '#FFF3E0', 'tertiaryTextColor': '#E65100', 'tertiaryBorderColor': '#FFB74D', 'lineColor': '#546E7A', 'textColor': '#263238'}}}%%
flowchart TB
    classDef author fill:#E3F2FD,stroke:#42A5F5,stroke-width:2px,color:#0D47A1
    classDef router fill:#FFF3E0,stroke:#FFA726,stroke-width:2px,color:#E65100
    classDef normal fill:#E8F5E9,stroke:#66BB6A,stroke-width:2px,color:#1B5E20
    classDef celeb fill:#F3E5F5,stroke:#AB47BC,stroke-width:2px,color:#4A148C
    classDef reader fill:#FCE4EC,stroke:#EC407A,stroke-width:2px,color:#880E4F

    NewTweet["New Tweet Event (author_id, tweet_id)"]:::author
    Router{"Follower Count > Threshold?"}:::router

    PushQ["Push Fan-out Workers"]:::normal
    FollowerCache[("Follower Home Timelines (Redis Cluster)")]:::normal

    CelebStore[("Celebrity Recent Tweets (DB / Hot Cache)")]:::celeb

    FeedReq["User Requests Home Timeline"]:::reader
    Merger["Timeline Merger & Ranker"]:::normal
    FinalFeed["Merged + Hydrated Feed"]:::reader

    NewTweet --> Router
    Router -->|No Normal User| PushQ
    PushQ -->|Append tweet_id| FollowerCache

    Router -->|Yes Celebrity| CelebStore

    FeedReq --> Merger
    FollowerCache -->|Fetch Precomputed List| Merger
    CelebStore -->|Pull Latest Celebrity Tweets| Merger
    Merger --> FinalFeed
```

### Probable Follow-up Questions & Explanations (Section 5)

* **Q1: What happens if a normal user crosses the celebrity follower threshold over time?**
    * *Explanation:* Maintain follower counts in the Social Graph/User profile service. Once a user crosses the threshold (e.g., $100\text{k}$ followers), the fan-out router switches to pull mode for new tweets, while previously pushed tweets naturally age out of followers' timelines.
* **Q2: How do you handle pagination (infinite scroll) in a fast-changing feed?**
    * *Explanation:* Avoid offset-based pagination (`OFFSET 100 LIMIT 20`), which causes duplicate or skipped posts as new tweets arrive. Use **cursor-based pagination** (e.g., `max_id` or `cursor` representing the last seen Snowflake `tweet_id` / rank score) to fetch older items deterministically.

---

## 6. Resilience

Resilience ensures the feed degrades gracefully under partial failures rather than suffering cascading outages.

### Failure Modes & Mitigations

1. **Redis Timeline Cache Outage or Partial Shard Loss**
    * *Mitigation:* Deploy Redis Cluster with master-replica replication and automatic failover. If a timeline cache shard is unavailable, the Feed Service can fall back to pulling recent tweets from followed accounts' recent tweet stores/DB (with a tighter limit, e.g., top $50$ followed accounts, to protect latency) and return a partial/degraded feed rather than failing the entire page.
2. **Fan-out Worker Lag or Kafka Backlog**
    * *Mitigation:* Because fan-out is asynchronous, queue delays don't immediately break `POST /tweets`. Scale worker pods, batch Redis pipeline writes, and prioritize active users so recent posts surface quickly.
3. **Downstream Service Timeouts / Cascading Failures**
    * *Mitigation:* Configure strict connection/read timeouts on every RPC/HTTP hop, use **Circuit Breakers** (Open / Half-Open / Closed) around dependencies like recommendation/ranking or user-profile services, and serve fallback defaults (e.g., chronological order if ML ranking times out).
4. **Data Durability & Disaster Recovery**
    * *Mitigation:* Synchronous or quorum writes across availability zones for durable stores, regular snapshots/backups, and multi-region failover runbooks with chaos/load testing.
5. **Observability & Alerting**
    * *Mitigation:* Instrument distributed tracing (OpenTelemetry), RED metrics (Rate, Errors, Duration) per endpoint, cache hit ratio, Kafka consumer lag, and shard saturation with automated alerts and SLO burn-rate tracking.

### Resilience & Graceful Degradation Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#FFFFFF', 'primaryColor': '#E3F2FD', 'primaryTextColor': '#0D47A1', 'primaryBorderColor': '#64B5F6', 'secondaryColor': '#E8F5E9', 'secondaryTextColor': '#1B5E20', 'secondaryBorderColor': '#81C784', 'tertiaryColor': '#FFF3E0', 'tertiaryTextColor': '#E65100', 'tertiaryBorderColor': '#FFB74D', 'lineColor': '#546E7A', 'textColor': '#263238'}}}%%
flowchart LR
    classDef svc fill:#E3F2FD,stroke:#42A5F5,stroke-width:2px,color:#0D47A1
    classDef cb fill:#FFF3E0,stroke:#FFA726,stroke-width:2px,color:#E65100
    classDef ok fill:#E8F5E9,stroke:#66BB6A,stroke-width:2px,color:#1B5E20
    classDef fallback fill:#F3E5F5,stroke:#AB47BC,stroke-width:2px,color:#4A148C

    Feed["Feed Service"]:::svc
    CB1{"Circuit Breaker: Timeline Cache"}:::cb
    Cache["Redis Timeline Cache"]:::ok
    FallbackPull["Fallback: Pull Recent Tweets from DB"]:::fallback

    CB2{"Circuit Breaker: Ranking ML Service"}:::cb
    Ranker["ML Ranker"]:::ok
    Chrono["Fallback: Reverse-Chronological Sort"]:::fallback

    Resp["Assemble & Return Timeline"]:::ok

    Feed --> CB1
    CB1 -->|Closed / Healthy| Cache
    CB1 -->|Open / Timeout| FallbackPull

    Cache --> CB2
    FallbackPull --> CB2
    CB2 -->|Closed / Healthy| Ranker
    CB2 -->|Open / Timeout| Chrono

    Ranker --> Resp
    Chrono --> Resp
```

### Probable Follow-up Questions & Explanations (Section 6)

* **Q1: How do you test resilience before a real incident happens?**
    * *Explanation:* Run game days and chaos experiments (injecting network latency, killing a cache/worker node, or simulating a celebrity spike in staging/canary) while verifying SLOs, circuit breaker trips, fallback paths, and alert routing.
* **Q2: How do you prevent retries from overwhelming a recovering dependency?**
    * *Explanation:* Combine **exponential backoff with jitter**, **retry budgets** (capping the percentage of requests that can retry), and **half-open circuit breaker probing** so traffic ramps up gradually as the dependency recovers.