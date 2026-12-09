# System Design: Google Drive (Cloud File Storage & Sync Service)

---

## 1. High-Level Design (HLD), Decision Making & Architectural Choices

### 1.1 Core Functional & Non-Functional Requirements
* **Functional:** Upload/Download files, File Versioning, Chunked Syncing (Delta Sync), File/Folder Sharing & Permissions, Offline Editing & Conflict Resolution, Real-time Notifications across devices.
* **Non-Functional:** High Availability ($99.99\%$), High Durability ($99.999999999\%$ / 11 nines—zero data loss), Low Latency for metadata operations and sync triggers, Eventual Consistency for file syncing (Strong Consistency for permissions/metadata), Bandwidth Efficiency.

### 1.2 High-Level Architecture Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#FFFFFF', 'primaryColor': '#E3F2FD', 'primaryTextColor': '#0D47A1', 'primaryBorderColor': '#64B5F6', 'lineColor': '#455A64', 'secondaryColor': '#E8F5E9', 'tertiaryColor': '#FFF3E0'}}}%%
flowchart TD
    subgraph Client_Layer["Client Devices (Desktop, Mobile, Web)"]
        C1["Client App (Watcher + Chunker + Local SQLite)"]
    end

    subgraph Edge_Layer["Edge & Traffic Management"]
        LB["Load Balancer / API Gateway<br/>(Rate Limiter & Auth)"]
        CDN["Edge CDN<br/>(Cached Static & Shared Downloads)"]
    end

    subgraph Core_Services["Core Microservices"]
        BlockSvc["Block Server<br/>(Chunking, Hashing, Compression)"]
        MetaSvc["Metadata Service<br/>(ACID Transactions, Versioning)"]
        NotifSvc["Notification Service<br/>(Long Polling / WebSockets)"]
        ShareSvc["Permissions & Sharing ACL Service"]
    end

    subgraph Storage_Infra["Storage & Messaging Infrastructure"]
        BlobStore[("Cold/Warm Cloud Object Storage<br/>(S3 / GCS - Encrypted Chunks)")]
        MetaDB[("Metadata DB<br/>(Sharded SQL / Spanner)")]
        Cache[("Distributed Cache<br/>(Redis Cluster)")]
        MQ[["Message Queue<br/>(Kafka - Sync Events)"]]
    end

    C1 <-->|"HTTPS / gRPC"| LB
    C1 <-->|"Download Popular/Shared Files"| CDN
    LB --> BlockSvc
    LB --> MetaSvc
    LB --> ShareSvc
    C1 <-->|"Persistent Connection"| NotifSvc

    BlockSvc -->|"Store/Fetch Chunks"| BlobStore
    MetaSvc <-->|"Read/Write File Tree"| MetaDB
    MetaSvc <-->|"Cache Hot Metadata"| Cache
    ShareSvc <--> MetaDB
    MetaSvc -->|"Publish File Update Event"| MQ
    MQ -->|"Consume & Fan-out"| NotifSvc
    CDN -.->|"Cache Miss Fetch"| BlobStore

    style Client_Layer fill:#F3E5F5,stroke:#BA68C8,stroke-width:2px,color:#4A148C
    style Edge_Layer fill:#E0F7FA,stroke:#4DD0E1,stroke-width:2px,color:#006064
    style Core_Services fill:#E8F5E9,stroke:#81C784,stroke-width:2px,color:#1B5E20
    style Storage_Infra fill:#FFF8E1,stroke:#FFD54F,stroke-width:2px,color:#E65100
    style C1 fill:#FFFFFF,stroke:#AB47BC,color:#4A148C
    style LB fill:#FFFFFF,stroke:#26C6DA,color:#006064
    style CDN fill:#FFFFFF,stroke:#26C6DA,color:#006064
    style BlockSvc fill:#FFFFFF,stroke:#66BB6A,color:#1B5E20
    style MetaSvc fill:#FFFFFF,stroke:#66BB6A,color:#1B5E20
    style NotifSvc fill:#FFFFFF,stroke:#66BB6A,color:#1B5E20
    style ShareSvc fill:#FFFFFF,stroke:#66BB6A,color:#1B5E20
    style BlobStore fill:#FFFFFF,stroke:#FFB300,color:#E65100
    style MetaDB fill:#FFFFFF,stroke:#FFB300,color:#E65100
    style Cache fill:#FFFFFF,stroke:#FFB300,color:#E65100
    style MQ fill:#FFFFFF,stroke:#FFB300,color:#E65100
```

### 1.3 Key Architectural Decisions & Trade-offs

| Decision Area | Chosen Approach | Alternative Rejected | Reasoning & Trade-off Explanation |
| :--- | :--- | :--- | :--- |
| **File Upload Strategy** | **File Chunking (4MB–8MB blocks) + Content-Defined Chunking (CDC)** | Monolithic single-file upload | Large files fail over unstable networks. Chunking allows parallel uploads, pause/resume, and **delta sync** (only modified blocks are re-uploaded), saving up to 80% bandwidth. |
| **Deduplication** | **SHA-256 Content Hashing** | Filename/Timestamp comparison | Hashing each chunk allows global or user-level deduplication. If two users upload the exact same PDF, storage is allocated once, and metadata points to the same block IDs. |
| **Metadata vs. Blob Separation** | **Decoupled Control Plane (Metadata) & Data Plane (Block Storage)** | Storing blobs inside relational DB | Databases are expensive and scale poorly with multi-GB binary blobs. Separating them lets us scale Metadata (high IOPS, low size) independently from Object Storage (massive throughput, petabytes of data). |
| **Client Sync Notification** | **Hybrid: WebSockets (Active Web) + Long Polling (Desktop/Mobile)** | Pure Short Polling every 5 seconds | Short polling wastes massive server CPU and battery when no files change. Long polling / WebSockets pushes instant invalidation signals only when Kafka receives a mutation event. |
| **Client-Side Local State** | **Embedded SQLite DB on Client** | Scanning OS filesystem on every boot | Desktop clients maintain a local snapshot of file hashes, sync states, and chunk mappings in SQLite to quickly detect local diffs without hitting the cloud API. |

---

### 1.4 Follow-Up Questions & Answers (HLD & Decision Making)

**Q1: Why use Content-Defined Chunking (CDC) using Rabin Fingerprinting instead of fixed-size chunking (e.g., strict 4MB blocks)?**
* **Answer:** With fixed-size chunking, if a user inserts 10 bytes at the very beginning of a 1 GB file, every subsequent 4MB boundary shifts by 10 bytes. Consequently, every single chunk hash changes, forcing a full 1 GB re-upload. **Content-Defined Chunking (CDC)** determines chunk boundaries based on byte patterns (rolling hash). Inserting 10 bytes at the start only alters the very first chunk; the remaining 99.6% of chunks keep their exact byte boundaries and hashes, preserving true delta sync.

**Q2: How do you handle uploads securely so the Block Server doesn't become a bottleneck?**
* **Answer:** We use **Pre-Signed URLs** (or Direct-to-Object-Store tokens). The client asks the Metadata/Block Service for permission to upload $N$ chunks. After auth and quota checks, the server generates short-lived, cryptographically signed URLs pointing directly to Cloud Object Storage (GCS/S3). The client uploads the heavy binary chunks directly to Object Storage in parallel, bypassing our application servers' network interface cards (NICs). Once complete, Object Storage triggers an event (or the client sends a commit call) to finalize metadata.

**Q3: How do you resolve sync conflicts when two users edit the same file offline simultaneously?**
* **Answer:** We use **Optimistic Concurrency Control (OCC)** with version vectors/revision IDs.
    1. Both User A and User B download `design.docx` at `revision_id = 5`.
    2. User A goes offline, edits, comes online, and commits `revision_id = 6` (base `5` matches current `5` $\rightarrow$ succeeds).
    3. User B comes online and tries to commit their edit with `base_revision = 5`. The Metadata DB sees current revision is now `6` ($5 \neq 6$).
    4. Instead of silently overwriting User A's data, the server accepts User B's file as a conflicted copy named `design (User B's conflicted copy 2026-12-09).docx` and notifies both clients.

---

## 2. Back-of-the-Envelope Capacity Estimation

### 2.1 Assumptions
* **Total Users:** $1\text{ Billion}$ registered users.
* **Daily Active Users (DAU):** $20\% \text{ of } 1\text{B} = 200\text{ Million DAU}$.
* **Average files uploaded/modified per DAU per day:** $2\text{ files/day}$.
* **Average file size:** $500\text{ KB}$ (mix of small docs and occasional large videos/archives).
* **Read-to-Write Ratio:** $5:1$ (Users sync/download/view 5 times more than they upload).
* **Replication Factor:** $3\times$ across Availability Zones/Regions for durability.

### 2.2 Traffic (QPS / RPS) Calculations
* **Total Daily Write Operations (Uploads/Edits):**
  $$200\text{M DAU} \times 2\text{ files/day} = 400\text{ Million writes/day}$$
* **Average Write QPS:**
  $$\frac{400 \times 10^6}{86,400\text{ seconds/day}} \approx 4,630\text{ Write QPS}$$
* **Peak Write QPS (assuming $3\times$ peak spike):**
  $$4,630 \times 3 \approx 14,000\text{ Peak Write QPS}$$
* **Average Read QPS ($5:1$ ratio):**
  $$4,630 \times 5 \approx 23,150\text{ Read QPS}$$
* **Peak Read QPS:**
  $$23,150 \times 3 \approx 70,000\text{ Peak Read QPS}$$

*(Note: Metadata QPS—listing folders, heartbeats, permission checks—is typically $10\times$ higher than file blob transfers, reaching $\sim 230,000\text{ Metadata QPS}$ at peak.)*

### 2.3 Storage Estimation
* **Daily New Raw Data:**
  $$400\text{M files/day} \times 500\text{ KB} = 200 \times 10^{12}\text{ Bytes/day} = 200\text{ TB/day}$$
* **Daily Storage with $3\times$ Replication (before deduplication):**
  $$200\text{ TB/day} \times 3 = 600\text{ TB/day}$$
* **5-Year Total Storage (assuming $\sim 20\%$ savings from deduplication & compression):**
  $$600\text{ TB/day} \times 365\text{ days} \times 5\text{ years} \times 0.8 \approx 876,000\text{ TB} = 876\text{ PB} \approx 0.88\text{ Exabytes}$$

### 2.4 Bandwidth Estimation
* **Ingress (Upload) Bandwidth (Average):**
  $$\frac{200\text{ TB/day}}{86,400\text{ s}} \approx 2.31\text{ GB/s} \approx 18.5\text{ Gbps}$$
* **Egress (Download) Bandwidth ($5\times$ Read Ratio):**
  $$18.5\text{ Gbps} \times 5 \approx 92.5\text{ Gbps (Average)} \quad \longrightarrow \quad \sim 277.5\text{ Gbps (Peak)}$$

---

### 2.5 Follow-Up Questions & Answers (Estimation)

**Q1: How does chunking change our QPS numbers calculated above?**
* **Answer:** File-level QPS ($4,630$ writes/sec) is not equal to Chunk-level QPS. If a user uploads a $100\text{ MB}$ video split into $4\text{ MB}$ chunks, that $1$ logical file upload translates into $25$ parallel chunk upload requests. On average, if $10\%$ of uploads are large multi-chunk files averaging $10$ chunks, actual Block Service HTTP request QPS roughly doubles from $\sim 4.6\text{K}$ to $\sim 9\text{K–}10\text{K}$ QPS.

**Q2: Metadata is tiny compared to blobs. How much storage do we actually need for the Metadata Database over 5 years?**
* **Answer:** Over 5 years, total files created $= 400\text{M/day} \times 365 \times 5 = 730\text{ Billion files}$. If each file row (file_id, owner_id, parent_folder_id, name, permissions, list of chunk SHA-256 hashes, timestamps) takes $\sim 1\text{ KB}$ of storage:
  $$730 \times 10^9 \times 1\text{ KB} = 730\text{ TB}$$
  With $3\times$ replication and B-Tree/LSM-tree index overhead ($\sim 1.5\times$), Metadata DB storage is roughly $3.3\text{ PB}$—which easily fits on a horizontally sharded distributed SQL cluster (like Google Spanner or Vitess).

---

## 3. Latency, Throttling, Rate Limiting, TPS & RPS

### 3.1 Latency Budgets & SLAs
Because Google Drive splits operations into **Control Plane (Metadata)** and **Data Plane (Chunks)**, latency targets differ drastically:
* **Metadata Operations (List directory, rename, share, check diff):** $p99 < 100\text{ ms}$. Users expect instant folder navigation. Served via Redis Cache + Indexed SQL.
* **Sync Notification Propagation:** $p99 < 1\text{ second}$. When User A saves a file, User B sees "Syncing..." within 1 second via Kafka $\rightarrow$ Notification Service.
* **Chunk Upload/Download ($4\text{ MB}$ block):** $p95 < 500\text{ ms}$ (network-bound). Mitigated via Edge PoPs (Points of Presence) terminating TLS close to the user and routing over Google's private backbone.

### 3.2 Request Flow: Rate Limiting, Throttling & Traffic Shaping

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#FFFFFF', 'primaryColor': '#E8EAF6', 'primaryTextColor': '#1A237E', 'primaryBorderColor': '#7986CB', 'lineColor': '#37474F'}}}%%
sequenceDiagram
    autonumber
    actor Client as Desktop/Mobile Client
    participant Edge as API Gateway / Envoy Proxy
    participant Redis as Redis Rate Limiter<br/>(Token Bucket)
    participant Meta as Metadata Service
    participant Queue as Priority Task Queue

    Client->>Edge: POST /api/v1/files/sync (Batch of 500 small files)
    Edge->>Redis: Check User Quota & RPS Limit (Lua Script)
    alt Quota Exceeded (> 100 RPS/user)
        Redis-->>Edge: 0 Tokens Left (Retry-After: 2s)
        Edge-->>Client: HTTP 429 Too Many Requests
        Note over Client: Exponential Backoff + Jitter
    else Tokens Available
        Redis-->>Edge: Allowed (Remaining: 42 tokens)
        Edge->>Meta: Forward Request
        Meta->>Queue: Enqueue Background Indexing / Thumbnails
        Meta-->>Client: HTTP 200 OK (Metadata Committed)
    end
```

### 3.3 Throttling & Rate Limiting Mechanisms
1. **Token Bucket Algorithm (at API Gateway):**
    * Allows controlled bursts (e.g., a user drops a folder with 50 small documents at once) up to bucket capacity, while enforcing a steady sustained rate (e.g., $100\text{ RPS}$ per user).
    * Implemented in Redis using atomic **Lua scripts** to prevent race conditions across distributed API Gateway nodes.
2. **Client-Side Batching & Coalescing (Preventing Sync Storms):**
    * If a developer runs `npm install` inside a synced Google Drive folder, 20,000 tiny files are created in 3 seconds.
    * Instead of firing 20,000 individual RPS, the client agent uses a **debounce window (e.g., 500ms–1s)** and bundles metadata commits into a single batch RPC (`BatchCommitMetadata`), reducing RPS by $100\times$.
3. **Bandwidth Throttling (Adaptive QoS):**
    * Desktop sync clients dynamically monitor RTT (Round-Trip Time) and packet loss. If the user starts a video call, the sync engine throttles background chunk upload bandwidth so it doesn't saturate the user's home uplink.
4. **Tiered Rate Limiting (Free vs. Workspace Enterprise):**
    * Free tier users get lower concurrent upload streams (e.g., 4 parallel connections) and strict daily egress caps; Enterprise tiers get 16 parallel streams and higher API quotas.

### 3.4 TPS vs. RPS in Google Drive
* **RPS (Requests Per Second):** Measures raw HTTP/gRPC network calls hitting the load balancer (e.g., `GET /changes`, `PUT /chunk/42`, `GET /thumbnail`). Peak RPS can reach **$300,000+$ RPS**.
* **TPS (Transactions Per Second):** Measures atomic, ACID-compliant database mutations that alter state (e.g., committing a new file version, updating folder hierarchy, revoking a share ACL). Peak TPS is much lower—around **$15,000–25,000$ TPS**—because reads are absorbed by Redis/CDN and multiple chunk uploads commit in a single metadata transaction.

---

### 3.5 Follow-Up Questions & Answers (Latency & Traffic Control)

**Q1: Why is Exponential Backoff with Jitter mandatory when returning HTTP 429 (`Too Many Requests`)?**
* **Answer:** Suppose a regional network blip disconnects 500,000 clients simultaneously. When connectivity returns, all 500,000 clients retry at the exact same millisecond, creating a **Thundering Herd** that takes down the API Gateway again. Adding **Jitter** (randomness, e.g., `wait = min(cap, base * 2^attempt) + random(0, 1000ms)`) spreads the retry spikes smoothly over time.

**Q2: How do you prevent "Hot Partition" throttling when a celebrity shares a public Google Drive link with 10 million people?**
* **Answer:**
    1. **Metadata Read Caching:** The file's metadata and ACLs are cached in Redis with a short TTL and **Request Coalescing (Singleflight)**—if 10,000 requests hit a cache miss simultaneously, only 1 request queries the DB while 9,999 wait for that single result.
    2. **CDN Offloading:** Publicly shared, high-read blobs are automatically promoted to Edge CDN nodes so viral downloads never hit our origin Object Storage or Block Servers.

---

## 4. Database Choices & Data Modeling

### 4.1 Polyglot Persistence Strategy
No single database can handle petabytes of binary data, billions of hierarchical folder trees, and sub-millisecond session states. Google Drive uses a **Polyglot Persistence** architecture:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#FFFFFF', 'primaryColor': '#E0F2F1', 'primaryTextColor': '#004D40', 'primaryBorderColor': '#4DB6AC', 'lineColor': '#455A64'}}}%%
flowchart LR
    subgraph App["Application Layer"]
        MS["Metadata & Sharing Services"]
        BS["Block Service"]
        SS["Sync & Session Service"]
    end

    subgraph DBs["Specialized Storage Engines"]
        Spanner[("Distributed SQL<br/>(Google Spanner / CockroachDB)<br/>• Users, Folders, Files<br/>• Revision History & ACLs<br/>• Strong ACID Consistency")]
        GCS[("Object Storage<br/>(GCS / AWS S3)<br/>• Immutable Encrypted Chunks<br/>• 11-Nines Durability<br/>• Erasure Coded")]
        Redis[("In-Memory Store<br/>(Redis Cluster)<br/>• Hot Folder Trees<br/>• Rate Limit Tokens<br/>• Active Sync Cursors")]
        Elastic[("Search Index<br/>(Elasticsearch)<br/>• Full-Text File Search<br/>• OCR & PDF Content")]
    end

    MS -->|"ACID Transactions"| Spanner
    MS -->|"Cache-Aside"| Redis
    MS -->|"Async Indexing (Kafka)"| Elastic
    BS -->|"Read/Write Chunks"| GCS
    SS -->|"Pub/Sub & Cursors"| Redis

    style App fill:#EDE7F6,stroke:#9575CD,stroke-width:2px,color:#311B92
    style DBs fill:#FFF3E0,stroke:#FFB74D,stroke-width:2px,color:#E65100
    style MS fill:#FFFFFF,stroke:#7E57C2,color:#311B92
    style BS fill:#FFFFFF,stroke:#7E57C2,color:#311B92
    style SS fill:#FFFFFF,stroke:#7E57C2,color:#311B92
    style Spanner fill:#E8F5E9,stroke:#66BB6A,color:#1B5E20
    style GCS fill:#E3F2FD,stroke:#42A5F5,color:#0D47A1
    style Redis fill:#FFEBEE,stroke:#EF5350,color:#B71C1C
    style Elastic fill:#FFFDE7,stroke:#FBC02D,color:#F57F17
```

### 4.2 Why Distributed SQL (Spanner/Vitess) over NoSQL (DynamoDB/Cassandra) for Metadata?
1. **Strict ACID Transactions:** Moving a folder with 1,000 nested files or updating sharing permissions requires atomic multi-row updates. If a rename or permission revocation partially fails in an eventually consistent NoSQL store, unauthorized users could read confidential files.
2. **Relational Hierarchy & Joins:** Files belong to folders, folders belong to drives, and ACLs map users/groups to folder IDs. Relational schemas enforce referential integrity cleanly.
3. **External Consistency (TrueTime):** Spanner provides globally consistent snapshots, ensuring every device sees the exact same version ordering without clock-skew anomalies.

### 4.3 Core Metadata Schema (Simplified)

```sql
-- 1. Files & Folders Namespace (Adjacency List + Materialized Path)
CREATE TABLE drive_items (
    item_id         UUID PRIMARY KEY,
    owner_id        UUID NOT NULL,
    parent_id       UUID REFERENCES drive_items(item_id),
    item_type       VARCHAR(10) NOT NULL, -- 'FILE' or 'FOLDER'
    name            VARCHAR(255) NOT NULL,
    latest_rev_id   BIGINT NOT NULL,
    is_deleted      BOOLEAN DEFAULT FALSE,
    updated_at      TIMESTAMP NOT NULL,
    INDEX idx_owner_parent (owner_id, parent_id)
);

-- 2. Immutable File Revisions
CREATE TABLE file_revisions (
    rev_id          BIGINT PRIMARY KEY,
    item_id         UUID REFERENCES drive_items(item_id),
    size_bytes      BIGINT NOT NULL,
    checksum_sha256 CHAR(64) NOT NULL,
    created_by      UUID NOT NULL,
    created_at      TIMESTAMP NOT NULL
);

-- 3. Ordered Mapping of Chunks per Revision
CREATE TABLE revision_chunks (
    rev_id          BIGINT REFERENCES file_revisions(rev_id),
    chunk_index     INT NOT NULL,
    chunk_hash      CHAR(64) NOT NULL, -- Points to Object Storage key
    chunk_size      INT NOT NULL,
    PRIMARY KEY (rev_id, chunk_index)
);

-- 4. Access Control Lists (Permissions)
CREATE TABLE item_permissions (
    item_id         UUID REFERENCES drive_items(item_id),
    principal_id    UUID NOT NULL, -- User ID or Group ID
    role            VARCHAR(15) NOT NULL, -- 'OWNER', 'EDITOR', 'VIEWER'
    PRIMARY KEY (item_id, principal_id)
);
```

---

### 4.4 Follow-Up Questions & Answers (Databases)

**Q1: How do you handle permission inheritance efficiently when a root folder with 50,000 nested files is shared with a new user?**
* **Answer:** If we recursively update 50,000 rows in `item_permissions`, it causes massive write amplification and row lock contention. Instead, we only store **explicitly granted permissions** on the target folder (`item_permissions` gets 1 row for `root_folder_id`). When checking access for `deep_nested_file.pdf`, the service walks up the ancestor chain (`file -> sub_folder -> root_folder`—usually only 3–8 levels deep), fetches ACLs for those ancestor IDs in a single `WHERE item_id IN (...)` query (heavily cached in Redis), and resolves the effective permission.

**Q2: How do you avoid storing billions of old, unused file versions forever without breaking deduplication?**
* **Answer:** We run a **Garbage Collection (GC) & Lifecycle Policy** pipeline:
    1. **Reference Counting / Mark-and-Sweep:** Chunks in Object Storage are immutable and content-addressed (`chunk_hash`). A background MapReduce/Spark job periodically scans active `revision_chunks` vs. Object Storage keys. Any chunk with zero references for $>30\text{ days}$ (after trash retention expires) is deleted.
    2. **Cold Storage Tiering:** Revisions older than 90 days that haven't been accessed are automatically transitioned to **Archive/Glacier storage** (cutting storage cost by ~75%) while keeping metadata intact.

---

## 5. Scaling the Architecture (0 to 1 Billion Users)

### 5.1 Multi-Dimensional Scaling Blueprint

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#FFFFFF', 'primaryColor': '#E3F2FD', 'primaryTextColor': '#0D47A1', 'primaryBorderColor': '#64B5F6', 'lineColor': '#37474F'}}}%%
flowchart TD
    Users["1 Billion Global Users"] --> GeoDNS["GeoDNS & Anycast BGP Routing"]

    subgraph Region_US["Region: US-Central (Cell 1 & Cell 2)"]
        LB_US["Regional L7 Load Balancers"]
        App_US["Stateless Auto-Scaling Pods<br/>(K8s HPA on CPU/RPS)"]
        Shard1[("Metadata Shard A<br/>(Users 0 - 250M)")]
        Shard2[("Metadata Shard B<br/>(Users 250M - 500M)")]
        Obj_US[("Multi-AZ Object Storage")]
    end

    subgraph Region_EU["Region: EU-West (GDPR Compliant Cell)"]
        LB_EU["Regional L7 Load Balancers"]
        App_EU["Stateless Auto-Scaling Pods"]
        Shard3[("Metadata Shard C<br/>(EU Users)")]
        Obj_EU[("EU Multi-AZ Object Storage")]
    end

    GeoDNS --> LB_US
    GeoDNS --> LB_EU
    LB_US --> App_US
    App_US --> Shard1
    App_US --> Shard2
    App_US --> Obj_US

    LB_EU --> App_EU
    App_EU --> Shard3
    App_EU --> Obj_EU

    Shard1 <-->|"Async Cross-Region DR Replication"| Shard3
    Obj_US <-->|"Cross-Region Backup"| Obj_EU

    style Region_US fill:#E8F5E9,stroke:#81C784,stroke-width:2px,color:#1B5E20
    style Region_EU fill:#FFF3E0,stroke:#FFB74D,stroke-width:2px,color:#E65100
    style Users fill:#F3E5F5,stroke:#BA68C8,color:#4A148C
    style GeoDNS fill:#E0F7FA,stroke:#4DD0E1,color:#006064
    style LB_US fill:#FFFFFF,stroke:#66BB6A,color:#1B5E20
    style App_US fill:#FFFFFF,stroke:#66BB6A,color:#1B5E20
    style Shard1 fill:#FFFFFF,stroke:#66BB6A,color:#1B5E20
    style Shard2 fill:#FFFFFF,stroke:#66BB6A,color:#1B5E20
    style Obj_US fill:#FFFFFF,stroke:#66BB6A,color:#1B5E20
    style LB_EU fill:#FFFFFF,stroke:#FFB74D,color:#E65100
    style App_EU fill:#FFFFFF,stroke:#FFB74D,color:#E65100
    style Shard3 fill:#FFFFFF,stroke:#FFB74D,color:#E65100
    style Obj_EU fill:#FFFFFF,stroke:#FFB74D,color:#E65100
```

### 5.2 Key Scaling Pillars
1. **Database Sharding Strategy (Shard Key Selection):**
    * **Shard Key:** `owner_id` (or `workspace_org_id` for Enterprise accounts) using **Consistent Hashing**.
    * **Why `owner_id`?** 95% of Drive operations (listing folders, searching my drive, syncing local client changes) are scoped to a single user's drive. Sharding by `owner_id` ensures single-shard queries with zero cross-shard scatter-gather overhead.
    * **What about Shared Files?** When User A (Shard 1) shares a folder with User B (Shard 2), User B's shard stores a lightweight `shared_with_me` pointer referencing `(owner_id=A, item_id=X)`, routing reads directly to Shard 1.
2. **Scaling the Notification Service (Stateful Connections):**
    * Maintaining $200\text{M}$ concurrent long-polling/WebSocket connections requires horizontal scaling of stateful edge nodes.
    * Each Notification Server holds $\sim 100\text{K}$ open TCP sockets (requiring $\sim 2,000$ lightweight nodes globally).
    * A Redis mapping (`user_id -> notification_server_ip`) lets Kafka consumers route file-change events to the exact node holding that user's active socket.
3. **Cell-Based Architecture (Blast Radius Isolation):**
    * Instead of one monolithic global cluster, infrastructure is partitioned into independent **Cells** (each serving e.g. $50\text{M}$ users). If a bad config deploy or DB spike hits Cell 4, Cells 1–3 and 5–20 remain 100% unaffected.
4. **Data Residency & Geo-Routing:**
    * European enterprise users are pinned to EU cells via GeoDNS + User Profile Routing Metadata so their binary chunks and metadata never leave EU data centers (GDPR compliance).

---

### 5.3 Follow-Up Questions & Answers (Scaling)

**Q1: What happens when a huge Enterprise organization (e.g., 100,000 employees sharing one massive Shared Drive) causes a single `org_id` shard to become a hotspot?**
* **Answer:** We implement **Dynamic Range Splitting / Sub-Sharding** (native in Spanner/Vitess). While small users co-locate on shared partitions by `owner_id`, a massive Enterprise Shared Drive (`drive_id`) is automatically split across multiple database shards by `(drive_id, hash(item_id))` so write throughput scales horizontally across dozens of nodes.

**Q2: How does the client efficiently fetch only what changed since it was last offline for 3 days, without downloading the entire folder tree?**
* **Answer:** **Monotonic Change Logs / Sync Cursors (`change_id`)**. Every mutation in a user's drive appends an entry to a `user_change_log` table with a monotonically increasing `change_id`. The client stores its last synced `cursor = 10420`. When it reconnects, it simply calls `GET /changes?since=10420`. The server returns only the delta events (`10421` to `10435`), avoiding full tree traversals completely.

---

## 6. Resiliency, Fault Tolerance & Disaster Recovery

### 6.1 Failure Modes & Mitigation Matrix

| Failure Scenario | Impact if Unhandled | Resiliency Mechanism |
| :--- | :--- | :--- |
| **Bit Rot / Disk Corruption in Object Storage** | Silent data corruption; corrupted files downloaded | **End-to-End Checksums (SHA-256)** verified on upload, periodically scrubbed in background via erasure coding, and verified by client upon download. |
| **Entire Availability Zone (AZ) Outage** | Service downtime & data unavailability | **Synchronous Multi-AZ Replication** (Quorum writes across $\ge 3$ AZs) + Automated DNS/LB health-check failover in $<10\text{ seconds}$. |
| **Kafka / Notification Pipeline Crash** | Real-time push sync stops working | **Graceful Degradation to Fallback Polling:** Clients detect missed heartbeats and automatically fall back to low-frequency periodic polling (`every 60s`) until push recovers. |
| **Downstream Service Overload (Cascading Failure)** | Thread exhaustion across all microservices | **Circuit Breakers (Envoy / Resilience4j)** + **Load Shedding** (drop low-priority thumbnail generation & OCR indexing traffic first). |
| **Accidental Mass Deletion / Ransomware Attack** | User loses all business files | **Immutable Versioning + Soft Delete Trash (30-day retention) + Ransomware Anomaly Detection** (alerts & freezes bulk encryption patterns). |

### 6.2 Resiliency Flow: Circuit Breaking, Graceful Degradation & Self-Healing

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#FFFFFF', 'primaryColor': '#FFEBEE', 'primaryTextColor': '#B71C1C', 'primaryBorderColor': '#E57373', 'lineColor': '#37474F'}}}%%
flowchart TD
    Req["Incoming File Upload & Sync"] --> Gateway["API Gateway + Load Shedder"]
    
    Gateway -->|"Critical Path (P0)"| CoreUpload["Block Upload & Metadata Commit"]
    Gateway -->|"Async Non-Critical (P2)"| Kafka["Kafka Event Bus"]

    CoreUpload --> PrimaryDB[("Primary Spanner Shard")]
    PrimaryDB -.->|"Health Check Fails"| CB{"Circuit Breaker<br/>(Open State)"}
    CB -->|"Failover < 5s"| ReplicaDB[("Promoted Sync Replica<br/>in Healthy AZ")]

    Kafka --> ThumbSvc["Thumbnail & OCR Worker"]
    ThumbSvc -.->|"Overloaded / High CPU"| Shed["Load Shedding:<br/>Pause P2 Workers & Buffer in Kafka"]

    style Req fill:#E3F2FD,stroke:#64B5F6,color:#0D47A1
    style Gateway fill:#E8F5E9,stroke:#81C784,color:#1B5E20
    style CoreUpload fill:#E8F5E9,stroke:#66BB6A,color:#1B5E20
    style PrimaryDB fill:#FFF3E0,stroke:#FFB74D,color:#E65100
    style CB fill:#FFEBEE,stroke:#EF5350,color:#B71C1C
    style ReplicaDB fill:#E8F5E9,stroke:#66BB6A,color:#1B5E20
    style Kafka fill:#F3E5F5,stroke:#BA68C8,color:#4A148C
    style ThumbSvc fill:#FFFDE7,stroke:#FBC02D,color:#F57F17
    style Shed fill:#FFEBEE,stroke:#E57373,color:#B71C1C
```

### 6.3 Achieving 11 Nines ($99.999999999\%$) Data Durability
1. **Erasure Coding (Reed-Solomon $10+4$):** Instead of wasteful $3\times$ full copying ($200\%$ overhead), chunks are split into $10$ data fragments and $4$ parity fragments distributed across $14$ different racks/AZs. Up to $4$ simultaneous disk/rack failures can occur with zero data loss, at only $40\%$ storage overhead.
2. **Write-Ahead Verification:** A chunk upload is only acknowledged as `200 OK` to the client *after* parity fragments are durably persisted across multiple failure domains and the stored SHA-256 hash matches the client-computed hash.
3. **Cross-Region Disaster Recovery (RPO $\approx 0$, RTO $< 1\text{ min}$):** Metadata uses synchronous multi-region quorum (for critical enterprise tiers) or asynchronous replication with $<1\text{s}$ lag, ensuring regional disasters do not cause permanent data loss.

---

### 6.4 Follow-Up Questions & Answers (Resiliency)

**Q1: What if a client crashes mid-upload after uploading 18 out of 20 chunks of a large file?**
* **Answer:** Because chunks are **idempotent and content-addressed** (`chunk_hash`), the 18 uploaded chunks are already safely stored in Object Storage (and tracked in an `uncommitted_chunks` staging table with a 7-day TTL). When the client restarts, it queries `POST /uploads/resume` with the list of 20 chunk hashes. The server responds: *"I already have chunks 1–18; only upload chunks 19 and 20."* Once all 20 exist, the Metadata Service atomically creates the new `file_revision` pointing to all 20 chunks.

**Q2: How do you protect against split-brain scenarios during a network partition between two data centers?**
* **Answer:** We enforce **Consensus-Based Quorum (Paxos / Raft)** inside our Metadata Database (Spanner) and coordination services. A partition only accepts writes if it holds a strict majority of voting replicas ($\lfloor N/2 \rfloor + 1$). The minority partitioned side automatically steps down and rejects writes rather than accepting diverging metadata mutations that would corrupt folder hierarchies.