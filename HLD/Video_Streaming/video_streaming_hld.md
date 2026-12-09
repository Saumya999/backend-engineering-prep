# System Design: Video Streaming Platform (Netflix / YouTube / Amazon Prime)

## 1. High-Level Design (HLD) & Architectural Decision Making

Designing a global video streaming platform requires decoupling the **Control Plane** (metadata, user authentication, recommendations, search, billing) from the **Data Plane** (video ingestion, transcoding, storage, and global content delivery).

### Core Architecture Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#ffffff', 'primaryColor': '#dbeafe', 'primaryTextColor': '#1e3a8a', 'primaryBorderColor': '#3b82f6', 'lineColor': '#334155', 'secondaryColor': '#fae8ff', 'tertiaryColor': '#dcfce7'}}}%%
flowchart TD
    subgraph Client_Layer ["Client Layer (Web, Mobile, Smart TV)"]
        C1[Video Player - Adaptive Bitrate]
        C2[Browse / Search UI]
    end

    subgraph Edge_Network ["Edge & CDN Layer"]
        CDN[Open Connect / Global CDN Edge Nodes]
        APIGW[API Gateway / Load Balancer]
    end

    subgraph Control_Plane ["Control Plane (Microservices)"]
        Auth[Auth & Subscription Service]
        Meta[Video Metadata Service]
        Search[Search & Discovery Service]
        Rec[Recommendation Engine]
    end

    subgraph Data_Plane ["Data Plane (Ingestion & Processing)"]
        Upload[Upload Service]
        RawStore[(Raw Video Object Storage - S3)]
        Queue[[Kafka / Message Broker]]
        Transcode[Distributed Transcoding Workers]
        ProcessedStore[(Processed Chunks & Manifests - S3)]
    end

    subgraph Databases ["Persistence Layer"]
        SQL[(Relational DB - Users/Billing)]
        NoSQL[(NoSQL DB - Video Metadata)]
        Elastic[(Elasticsearch - Search Index)]
        Cache[(Redis Cluster - Hot Metadata)]
    end

    C2 -->|HTTPS / GraphQL| APIGW
    C1 -->|HLS / DASH Stream| CDN
    APIGW --> Auth & Meta & Search & Rec

    Auth --> SQL
    Meta --> Cache --> NoSQL
    Search --> Elastic
    Rec --> NoSQL

    Upload --> RawStore
    Upload --> Queue
    Queue --> Transcode
    Transcode --> ProcessedStore
    ProcessedStore -.->|Origin Pull / Push| CDN

    style Client_Layer fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#0f172a
    style Edge_Network fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#134e4a
    style Control_Plane fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
    style Data_Plane fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    style Databases fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d

    style C1 fill:#ffffff,stroke:#3b82f6,color:#1e3a8a
    style C2 fill:#ffffff,stroke:#3b82f6,color:#1e3a8a
    style CDN fill:#ffffff,stroke:#0d9488,color:#115e59
    style APIGW fill:#ffffff,stroke:#0d9488,color:#115e59
    style Auth fill:#ffffff,stroke:#7c3aed,color:#4c1d95
    style Meta fill:#ffffff,stroke:#7c3aed,color:#4c1d95
    style Search fill:#ffffff,stroke:#7c3aed,color:#4c1d95
    style Rec fill:#ffffff,stroke:#7c3aed,color:#4c1d95
    style Upload fill:#ffffff,stroke:#ea580c,color:#7c2d12
    style RawStore fill:#ffffff,stroke:#ea580c,color:#7c2d12
    style Queue fill:#ffffff,stroke:#ea580c,color:#7c2d12
    style Transcode fill:#ffffff,stroke:#ea580c,color:#7c2d12
    style ProcessedStore fill:#ffffff,stroke:#ea580c,color:#7c2d12
    style SQL fill:#ffffff,stroke:#16a34a,color:#14532d
    style NoSQL fill:#ffffff,stroke:#16a34a,color:#14532d
    style Elastic fill:#ffffff,stroke:#16a34a,color:#14532d
    style Cache fill:#ffffff,stroke:#16a34a,color:#14532d
```

### Key Architectural Decisions & Trade-offs

1. **Adaptive Bitrate Streaming (ABR) via HLS / MPEG-DASH vs. Progressive Download:**
    * **Decision:** Use chunked streaming protocols (Apple HLS and MPEG-DASH) where videos are split into $2\text{–}10$ second segments across multiple resolutions ($480\text{p}$, $720\text{p}$, $1080\text{p}$, $4\text{K}$) and bitrates.
    * **Why:** Progressive download wastes bandwidth if a user abandons a video early and causes buffering on fluctuating mobile networks. ABR allows the client player to dynamically switch quality per chunk based on real-time network throughput and CPU capacity.

2. **DAG-Based Distributed Transcoding Pipeline vs. Monolithic Encoding:**
    * **Decision:** Split raw uploaded video files into smaller temporal chunks (Scenes/GOPs - Group of Pictures), encode them in parallel across spot/worker instances, and stitch/package them into manifest files (`.m3u8` / `.mpd`).
    * **Why:** Encoding a 2-hour $4\text{K}$ movie sequentially takes hours. Parallelizing chunks reduces turnaround time from hours to minutes.

3. **Custom CDN (e.g., Netflix Open Connect) / Multi-CDN Strategy vs. Single Origin:**
    * **Decision:** Deploy ISP-embedded edge appliances for static/popular catalog items and leverage multi-CDN routing for dynamic/long-tail content.
    * **Why:** Serving petabytes of video from centralized cloud data centers incurs prohibitive egress costs and high cross-continental latency.

4. **Decoupled Control Plane vs. Data Plane:**
    * **Decision:** Keep heavy media processing and delivery completely isolated from lightweight API metadata calls.
    * **Why:** Prevents traffic spikes in video playback from starving API threads responsible for login, search, or billing.

### Follow-Up Questions (HLD & Decisions)

* **Q1: How does the video player know which CDN edge server to connect to?**
    * **Answer:** When the client clicks "Play," the **Playback Service** (Control Plane) checks user entitlements, DRM licenses, and client telemetry (ISP, ASN, geo-location, network health). It returns a manifest file containing signed URLs pointing to the optimal CDN edge nodes (e.g., 3 prioritized URLs for fallback).
* **Q2: Why do platforms support both HLS and MPEG-DASH instead of picking just one?**
    * **Answer:** Device fragmentation. Apple ecosystems (iOS, Safari, tvOS) natively mandate HLS (`.m3u8`), whereas Android, Chrome, Windows, and many Smart TVs natively favor MPEG-DASH (`.mpd`). Using CMAF (Common Media Application Format) allows storing a single set of fragmented MP4 (`.fmp4`) media segments referenced by both HLS and DASH manifests, halving storage costs.
* **Q3: How is Digital Rights Management (DRM) enforced without slowing down CDN delivery?**
    * **Answer:** Video segments are encrypted *once* at rest during transcoding using Common Encryption (CENC) and cached normally on public/edge CDNs. Only the decryption key is fetched securely by the client from a dedicated **DRM License Server** (Widevine, FairPlay, PlayReady) over a lightweight, authenticated TLS handshake.

---

## 2. Back-of-the-Envelope Calculations (Capacity Estimation)

Let us size a platform at the scale of **Netflix / YouTube** (focusing on global streaming consumption + creator/studio uploads).

### Assumptions
* **Total Users:** $500\text{ Million}$
* **Daily Active Users (DAU):** $200\text{ Million}$ ($40\%$ DAU/MAU ratio)
* **Average Watch Time per DAU:** $1.5\text{ hours/day}$ ($90\text{ minutes}$)
* **Average Video Bitrate (blended across SD, HD, 4K):** $3\text{ Mbps}$ ($0.375\text{ MB/s}$)
* **New Content Uploaded per Day:** $10,000\text{ hours/day}$ as a hybrid benchmark between studio and creator platforms.
* **Transcoding Amplification Factor:** Each raw video is encoded into ~10 codec/resolution variants (H.264, H.265/HEVC, AV1 across multiple bitrates), resulting in an effective storage multiplier of $3\times$ **the raw size**.

### 1. Storage Estimation
* **Raw Video Size per Hour (1080p/4K master):** $\approx 5\text{ GB/hour}$
* **Daily Raw Storage:**
  $$10,000\text{ hours} \times 5\text{ GB/hour} = 50,000\text{ GB/day} = 50\text{ TB/day}$$
* **Daily Processed Storage (with $3\times$ variants):**
  $$50\text{ TB/day} \times 3 = 150\text{ TB/day}$$
* **Total Daily Storage Added:** $200\text{ TB/day}$
* **5-Year Storage Requirement:**
  $$200\text{ TB/day} \times 365\text{ days} \times 5\text{ years} \approx 365,000\text{ TB} = 365\text{ PB}$$

### 2. Bandwidth Estimation (Egress)
* **Total Daily Data Streamed:**
  $$\text{Watch seconds/day} = 200 \times 10^6\text{ users} \times 5,400\text{ seconds} = 1.08 \times 10^{12}\text{ seconds}$$
  $$\text{Total Data} = 1.08 \times 10^{12}\text{ sec} \times 0.375\text{ MB/sec} = 4.05 \times 10^{11}\text{ MB} \approx 405\text{ PB/day}$$
* **Average Egress Bandwidth:**
  $$\frac{405\text{ PB} \times 8\text{ bits}}{86,400\text{ seconds}} \approx \frac{3.24 \times 10^{18}\text{ bits}}{8.64 \times 10^4\text{ sec}} \approx 37.5\text{ Tbps}$$
* **Peak Egress Bandwidth (Assuming $2.5\times$ peak-to-average ratio during evening prime time):**
  $$37.5\text{ Tbps} \times 2.5 \approx 93.75\text{ Tbps}$$

### 3. Traffic / Request Estimation (Control Plane vs. Data Plane)
* **Control Plane RPS (Browsing, Search, Home Feed, Heartbeats):**
    * Assume each DAU makes an average of $50$ API calls per day (browsing, metadata fetches, playback heartbeats every 30s).
    * $$\text{Total Daily API Requests} = 200 \times 10^6 \times 50 = 10^{10}\text{ requests/day}$$
    * $$\text{Average RPS} = \frac{10^{10}}{86,400} \approx 115,740\text{ RPS}$$
    * $$\text{Peak RPS (3x)} \approx 350,000\text{ RPS}$$
* **Data Plane Chunk Requests (CDN):**
    * With $4\text{-second}$ video chunks, $5,400\text{ seconds}$ of watch time equals $1,350\text{ chunks/user/day}$.
    * $$\text{Total Daily Chunk Requests} = 200 \times 10^6 \times 1,350 = 2.7 \times 10^{11}\text{ requests/day}$$
    * $$\text{Average Chunk RPS} = \frac{2.7 \times 10^{11}}{86,400} \approx 3.125\text{ Million RPS}$$
    * $$\text{Peak Chunk RPS (2.5x)} \approx 7.8\text{ Million RPS}$$

### Follow-Up Questions (Calculations)

* **Q1: How much of that $93.75\text{ Tbps}$ peak bandwidth actually hits our cloud origin servers?**
    * **Answer:** Less than $2\text{–}5\%$. Video workloads follow a Zipf (80/20) distribution where a small fraction of popular shows/videos generate the vast majority of traffic. A well-tuned CDN achieves a $95\%\text{–}98\%$ cache hit ratio, meaning origin servers only handle roughly $2\text{–}4\text{ Tbps}$ for long-tail cache misses.
* **Q2: Why did you calculate chunk requests separately from API requests?**
    * **Answer:** Chunk requests are stateless HTTP `GET` requests for immutable byte ranges served directly from CDN memory/NVMe caches. API requests hit compute-heavy microservices, caches, and databases, requiring drastically different hardware provisioning and auto-scaling policies.

---

## 3. Latency, Throttling, Rate Limiting, TPS & RPS

### Latency Targets & Optimization
* **Video Startup Time (Time to First Frame - TTFF):** Target $< 500\text{ ms}$ (and $< 200\text{ ms}$ for short-form/auto-play previews).
    * *Optimization:* Pre-fetch the first 2 chunks of top-recommended videos on hover/idle; use HTTP/3 (QUIC) to eliminate TCP + TLS handshake round trips ($0\text{-RTT}$ connection resumption).
* **Control Plane API Latency:** $p99 < 100\text{ ms}$ for browse/metadata; $p99 < 250\text{ ms}$ for personalized recommendations.
* **Rebuffering Ratio:** Target $< 0.1\%$ of total playback hours.

### RPS vs. TPS Breakdown
* **RPS (Requests Per Second):** Read-heavy operations—fetching thumbnails, manifests, video chunks, and home page feeds ($\sim 350\text{k}$ API RPS + $\sim 7.8\text{M}$ CDN RPS at peak).
* **TPS (Transactions Per Second):** ACID-compliant state mutations—user signups, subscription renewals, pay-per-view purchases, and video upload commits ($\sim 5,000\text{–}15,000\text{ TPS}$ at peak, spiking during live sports events or major season drops).

### Rate Limiting & Throttling Architecture

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#ffffff', 'primaryColor': '#fef9c3', 'primaryTextColor': '#713f12', 'primaryBorderColor': '#eab308', 'lineColor': '#334155'}}}%%
flowchart LR
    Client([Client Request]) --> EdgeRL[Edge WAF / IP Rate Limiter]
    EdgeRL -->|Allowed| GW[API Gateway]
    EdgeRL -->|429 Too Many Requests| Reject1([Drop at Edge])
    
    GW --> RedisRL[(Redis Token Bucket / Sliding Window)]
    RedisRL -->|Tokens Available| Service[Backend Microservice]
    RedisRL -->|Quota Exceeded| TierCheck{Is Request Critical?}
    
    TierCheck -->|Critical: Play / Billing| Queue[Priority Queue / Shed Non-Critical]
    TierCheck -->|Non-Critical: Reviews / Analytics| Reject2([Graceful Degradation / 429])

    style Client fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#0f172a
    style EdgeRL fill:#ffe4e6,stroke:#e11d48,stroke-width:2px,color:#881337
    style GW fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style Reject1 fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    style RedisRL fill:#fae8ff,stroke:#c026d3,stroke-width:2px,color:#701a75
    style Service fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style TierCheck fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style Queue fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#115e59
    style Reject2 fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
```

* **Algorithms Used:**
    1. **Token Bucket (API Gateway):** Allows short bursts of traffic (e.g., when a user rapidly scrolls through rows on a Smart TV, firing 15 thumbnail/metadata calls at once) while enforcing a steady average rate.
    2. **Sliding Window Log/Counter (Auth & Search):** Prevents credential stuffing on `/login` and expensive wildcard queries on `/search`.
* **Adaptive Load Shedding (Throttling):**
    * During extreme spikes (e.g., *Stranger Things* season premiere), backend services monitor CPU, queue depth, and downstream latency. Using **Concurrency Limiters (AIMD - Additive Increase, Multiplicative Decrease)**, services shed low-priority traffic (e.g., "People Also Watched" widgets, watch-history sync) to preserve capacity for `Play` and `Auth` requests.

### Follow-Up Questions (Latency & Rate Limiting)

* **Q1: If a user's playback heartbeat API gets rate-limited (HTTP 429), should the video stop playing?**
    * **Answer:** **Never.** Playback heartbeats (used for "Continue Watching" bookmarks and analytics) are non-blocking asynchronous background calls. If throttled, the client caches the timestamp locally and retries with exponential backoff + jitter, while uninterrupted video chunk streaming continues via the CDN.
* **Q2: How do you prevent a single user account from sharing passwords and streaming on 50 devices simultaneously?**
    * **Answer:** Enforce **Distributed Concurrency Limiting** in Redis. When playback starts, the client acquires a lease key `stream:{account_id}:{device_id}` with a short TTL (e.g., $60\text{ seconds}$). Heartbeats renew the TTL. If `SCARD active_streams:{account_id}` exceeds the subscription tier limit (e.g., 4 screens), the Playback Service denies issuing the manifest/DRM token.

---

## 4. Database Choices (Polyglot Persistence)

No single database can efficiently store petabytes of binary video, billions of watch-history events, strict financial transactions, and sub-millisecond session states. We use **Polyglot Persistence**:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#ffffff', 'primaryColor': '#e0e7ff', 'primaryTextColor': '#1e1b4b', 'primaryBorderColor': '#4f46e5', 'lineColor': '#334155'}}}%%
flowchart TD
    App[Microservices Layer]
    
    App -->|ACID / Billing / Plans| RDBMS[(PostgreSQL / CockroachDB)]
    App -->|Video Metadata / Watch History| NoSQL[(Apache Cassandra / DynamoDB)]
    App -->|Raw & Encoded Video Blobs| Obj[(Amazon S3 / GCS Object Store)]
    App -->|Hot Metadata / Session / Rate Limits| Cache[(Redis Enterprise Cluster)]
    App -->|Full-Text Search / Autocomplete| Search[(Elasticsearch / OpenSearch)]
    App -->|Clickstream / Playback Telemetry| OLAP[(ClickHouse / Apache Pinot)]

    style App fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
    style RDBMS fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style NoSQL fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
    style Obj fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    style Cache fill:#ffe4e6,stroke:#e11d48,stroke-width:2px,color:#881337
    style Search fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#115e59
    style OLAP fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
```

### Detailed Justification Matrix

| Data Domain | Database Choice | Data Model | Why This Choice? |
| :--- | :--- | :--- | :--- |
| **Video Files & Thumbnails** | **Object Storage (AWS S3 / GCS)** | Blob / Object | Virtually infinite scalability, $99.999999999\%$ (11 nines) durability, tiered cold storage (Glacier) for rarely watched older videos, native HTTP range requests. |
| **User Accounts, Subscriptions & Billing** | **PostgreSQL / CockroachDB** | Relational (SQL) | Requires strict **ACID** transactions, foreign key integrity, and complex joins for invoicing, tax compliance, and subscription state transitions. |
| **Video Metadata (Titles, Cast, Manifest URLs)** | **DynamoDB / Cassandra** | Wide-Column / Document | High read-to-write ratio ($100:1$), schema flexibility for evolving attributes (audio tracks, subtitles), single-digit millisecond latency at massive scale. |
| **Watch History & Progress Bookmarks** | **Apache Cassandra** | Wide-Column (LSM-Tree) | Extremely write-heavy (millions of heartbeats per second). Cassandra's append-only commit log + MemTable handles massive write throughput effortlessly. Partitioned by `(user_id, video_id)`. |
| **Search & Discovery** | **Elasticsearch** | Inverted Index | Supports fuzzy matching, typo tolerance, multi-language tokenization, and faceted filtering (genre, release year, actor). |
| **Hot Cache & Concurrency** | **Redis Cluster** | In-Memory Key-Value | Sub-millisecond reads for homepage rows, user profiles, DRM session tokens, and distributed rate limiting. |

### Follow-Up Questions (Databases)

* **Q1: Why choose Cassandra over PostgreSQL for storing "Continue Watching" timestamps?**
    * **Answer:** "Continue Watching" receives millions of updates per minute as users watch videos. PostgreSQL uses B-Trees and MVCC, which suffer from heavy disk I/O amplification and vacuuming overhead under massive continuous `UPDATE` workloads. Cassandra uses Log-Structured Merge-trees (LSM), turning random writes into fast sequential disk appends, and scales linearly by adding nodes without complex manual sharding.
* **Q2: How do you keep Elasticsearch and the primary Video Metadata database in sync?**
    * **Answer:** Use **Change Data Capture (CDC)** (e.g., Debezium + Kafka). When a creator or studio updates a video's title or tags in the primary DB, the transaction log is captured by Debezium, published to a Kafka topic, transformed, and indexed into Elasticsearch asynchronously—guaranteeing eventual consistency without dual-write failure risks.

---

## 5. Scaling Strategies

Scaling a global streaming platform requires addressing compute, storage, and network bottlenecks independently.

### 1. Caching Hierarchy (Multi-Tiered)
1. **Client-Side Cache:** Player caches downloaded video segments in local RAM/disk buffer ($30\text{–}60\text{ seconds}$ ahead) and caches API responses using HTTP `Cache-Control` / `ETag` headers.
2. **CDN Edge Cache (ISP Level):** Stores popular video chunks and static thumbnails inside ISP data centers.
3. **Regional Shield / Mid-Tier CDN Cache:** Absorbs cache misses from multiple edge POPs before hitting cloud origin storage.
4. **Application Distributed Cache (Redis / EVCache):** Caches serialized user homepages, metadata objects, and recommendation lists to shield NoSQL/SQL databases.

### 2. Database Sharding & Partitioning
* **User & Watch History Data:** Sharded by `user_id` using consistent hashing. Since user interactions (watch history, watchlist, profiles) are isolated per user, queries never require cross-shard joins.
* **Video Metadata:** Sharded by `video_id`. To prevent **Hot Partition** issues when a viral video or blockbuster premieres, front the database with a read-through Redis cluster with randomized TTL jitter (preventing cache stampedes).

### 3. Asynchronous Processing & Event-Driven Ingestion
* Uploading and transcoding cannot block user requests.
* **Workflow:** Client uploads directly to S3 via **Multipart Pre-signed URLs** (bypassing application servers). An S3 Event Notification triggers an event in **Apache Kafka**, which feeds a fleet of auto-scaling Kubernetes/Spot worker nodes running FFmpeg for parallel transcoding.

### 4. Global Geo-Routing & Edge Compute
* **Anycast DNS / GeoDNS:** Routes users to the geographically closest API Gateway region (e.g., `ap-south-1` for Mumbai users, `us-east-1` for New York users).
* **Active-Active Multi-Region Deployment:** Control plane services run statelessly across multiple AWS regions with cross-region asynchronous database replication (DynamoDB Global Tables / Cassandra Multi-DC).

### Follow-Up Questions (Scaling)

* **Q1: How do you prevent the "Thundering Herd" (Cache Stampede) problem when a popular show's metadata expires in Redis?**
    * **Answer:** Combine three techniques:
        1. **TTL Jitter:** Add a random offset (e.g., $\pm 15\%$) to cache expiration times so keys don't expire simultaneously.
        2. **Request Coalescing (Singleflight):** If 10,000 requests miss the cache concurrently for the same `video_id`, only 1 thread queries the database while the other 9,999 wait on an in-memory promise/lock for that result.
        3. **Stale-While-Revalidate:** Serve slightly stale cached data immediately while refreshing the cache asynchronously in the background.
* **Q2: How does Multipart Upload handle a user losing Wi-Fi halfway through uploading a 10 GB 4K video?**
    * **Answer:** The client splits the 10 GB file into $10\text{ MB}$ chunks (1,000 parts) and uploads them concurrently using S3 pre-signed URLs, receiving an `ETag` for each completed part. If the connection drops at chunk 600, the client queries the Upload Service for already-uploaded part numbers and resumes strictly from chunk 601 without re-uploading the first 6 GB.

---

## 6. Resiliency & Fault Tolerance

At massive scale, hardware failures, regional cloud outages, and third-party CDN degradations are daily occurrences. The system is designed to **degrade gracefully** rather than fail catastrophically.

### Fault Tolerance & Failover Flow

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#ffffff', 'primaryColor': '#fce7f3', 'primaryTextColor': '#831843', 'primaryBorderColor': '#db2777', 'lineColor': '#334155'}}}%%
flowchart TD
    User([User Presses Play]) --> APIGW[API Gateway]
    APIGW --> Playback[Playback Service]
    
    Playback --> RecSvc{Recommendation Service}
    RecSvc -->|Healthy| PersList[Personalized Rows]
    RecSvc -->|Timeout / Circuit Open| FallbackCache[(Pre-computed Popular List)]
    
    Playback --> Manifest[Generate Multi-CDN Manifest]
    Manifest --> PrimaryCDN[Primary CDN Edge]
    PrimaryCDN -->|Packet Loss / 5xx| PlayerSwitch[Client Player ABR Controller]
    PlayerSwitch -->|Auto-Switch on Next Chunk| BackupCDN[Secondary / Backup CDN]

    style User fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
    style APIGW fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style Playback fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style RecSvc fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style PersList fill:#e0e7ff,stroke:#4f46e5,stroke-width:2px,color:#1e1b4b
    style FallbackCache fill:#fae8ff,stroke:#c026d3,stroke-width:2px,color:#701a75
    style Manifest fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    style PrimaryCDN fill:#ffe4e6,stroke:#e11d48,stroke-width:2px,color:#881337
    style PlayerSwitch fill:#fef9c3,stroke:#eab308,stroke-width:2px,color:#713f12
    style BackupCDN fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#115e59
```

### Key Resiliency Patterns

1. **Circuit Breakers & Bulkheads:**
    * Wrap calls to non-critical microservices (Recommendations, Social Reviews, A/B Testing) in **Circuit Breakers** (e.g., Resilience4j). If the Recommendation Engine's error rate exceeds $50\%$ or latency breaches $200\text{ ms}$, the circuit trips open and immediately returns a cached "Top 10 Trending Globally" list.
    * **Bulkhead Isolation:** Separate thread pools/connection pools for `Playback` vs. `Search` vs. `User Profile` so a hung database query in `Search` cannot exhaust threads needed for video playback.

2. **Client-Side Multi-CDN Failover:**
    * The manifest file embeds URLs from at least two independent CDN providers (e.g., Open Connect + Akamai/CloudFront). If chunk $N$ fails to download or throughput drops sharply on CDN-A, the client video player seamlessly fetches chunk $N+1$ from CDN-B without interrupting playback.

3. **Graceful Degradation (Tiered Experience):**
    * **Tier 0 (Critical):** Playback, Auth, Billing. Never disabled.
    * **Tier 1 (Important):** Personalized Homepage, Search. Falls back to static trending lists or keyword-only prefix search.
    * **Tier 2 (Nice-to-Have):** Auto-playing trailer previews, high-res animated thumbnails, watch-party chat. Disabled automatically under extreme load to conserve bandwidth and compute.

4. **Chaos Engineering (Simian Army):**
    * Proactively inject faults in production (terminating random instances via *Chaos Monkey*, simulating entire AWS region blackouts via *Chaos Kong*) to verify automated DNS failover and stateless recovery.

### Follow-Up Questions (Resiliency)

* **Q1: If an entire AWS region (e.g., `us-east-1`) goes down completely, how do you recover without losing user data?**
    * **Answer:** Using **Active-Active Multi-Region Failover**. DNS health checks detect the regional outage within seconds and shift traffic to `us-west-2` and `us-central-1`. Because stateless services are already running warm in those regions and databases use asynchronous multi-master/global replication (with RPO $< 1\text{ second}$), users experience at most a brief retry before resuming playback.
* **Q2: Why is "Retry with Exponential Backoff and Jitter" mandatory in distributed microservices?**
    * **Answer:** If a downstream service experiences a brief hiccup and 100,000 clients immediately retry at the exact same $1\text{-second}$ interval, the synchronized retry wave will crush the recovering service (a self-inflicted DDoS). Adding random **jitter** spreads retries uniformly over time, allowing the downstream service to recover smoothly.