# High-Level Design (HLD): Dropbox

## 1. HLD Concepts, Architecture, and Decision Making

Designing a cloud file storage and synchronization service like **Dropbox** requires solving the fundamental challenge of reliably storing massive binary files (blobs) while keeping file states instantaneously synchronized across multiple heterogeneous devices (desktop, mobile, web) under varying network conditions.

### Core Functional & Non-Functional Requirements
* **Functional:** Upload/Download files, Auto-sync across devices, File versioning & history, Offline editing, File sharing & permissions.
* **Non-Functional:** High availability ($99.99\%$), High durability ($99.999999999\%$ / 11 nines for data), Low latency sync for small edits, Bandwidth optimization, Strong consistency for metadata.

### High-Level Architecture Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#ffffff', 'primaryColor': '#e3f2fd', 'primaryTextColor': '#0d47a1', 'primaryBorderColor': '#64b5f6', 'lineColor': '#455a64', 'secondaryColor': '#f3e5f5', 'tertiaryColor': '#e8f5e9'}}}%%
flowchart TD
    classDef client fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#01579b
    classDef edge fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#4a148c
    classDef service fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20
    classDef storage fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#e65100
    classDef queue fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f

    subgraph ClientTier [Client Tier]
        Client[Desktop / Mobile Client]:::client
        Watcher[File Watcher & Chunker]:::client
        LocalDB[(Client SQLite DB)]:::client
        Client <--> Watcher
        Client <--> LocalDB
    end

    subgraph EdgeTier [Edge & API Gateway]
        LB[Load Balancer / API Gateway]:::edge
        CDN[Edge CDN]:::edge
    end

    subgraph CoreServices [Core Microservices]
        BlockSvc[Block Service]:::service
        MetaSvc[Metadata Service]:::service
        NotifSvc[Notification / Sync Service]:::service
    end

    subgraph DataTier [Storage & Messaging]
        S3[(Object Storage / Magic Pocket)]:::storage
        MetaDB[(Sharded Metadata DB)]:::storage
        Redis[(Redis Cache)]:::storage
        Kafka{{Event Bus / Kafka}}:::queue
    end

    Client -->|1. Upload/Download Chunks| LB
    Client <-->|2. Cached Downloads| CDN
    Client <-->|3. Long-Polling / WebSockets| NotifSvc

    LB --> BlockSvc
    LB --> MetaSvc

    BlockSvc -->|Store/Fetch 4MB Chunks| S3
    MetaSvc <-->|Read/Write File Trees| MetaDB
    MetaSvc <-->|Hot Metadata| Redis
    MetaSvc -->|Publish Sync Events| Kafka
    Kafka -->|Consume Updates| NotifSvc
```

### Key Architectural Decisions & Trade-offs

| Decision Area | Chosen Approach | Alternative Considered | Reasoning & Trade-offs |
| :--- | :--- | :--- | :--- |
| **File Transfer Granularity** | **Block-level Chunking (4MB chunks)** | Whole-file transfer | **Why:** If a user edits 1 line in a 1GB video/file, re-uploading 1GB wastes bandwidth and time. Chunking allows delta-sync (uploading only modified chunks) and content-addressable deduplication via SHA-256 hashes. |
| **Control vs. Data Plane** | **Decoupled Block & Metadata Services** | Monolithic upload service | **Why:** Block uploads are bandwidth-heavy and long-lived; metadata updates are lightweight and latency-sensitive. Decoupling lets us scale compute-heavy block servers independently from IOPS-heavy metadata servers. |
| **Sync Notification** | **HTTP Long-Polling / WebSockets** | Short-Polling (every $X$ sec) | **Why:** Short-polling wastes server resources when no changes occur and introduces delay. Long-polling maintains an open connection that immediately pushes updates upon file mutation. |
| **Client-Side State** | **Embedded SQLite DB on Client** | Stateless client | **Why:** Essential for offline support, tracking local chunk hashes, and resuming interrupted uploads/downloads reliably. |

### Follow-Up Questions (Section 1)

**Q1: Why choose a fixed chunk size of 4MB instead of dynamic content-defined chunking (CDC)?**
> **Answer:** Fixed 4MB chunking is computationally cheap and maps cleanly to underlying storage blocks and network TCP windows. While Content-Defined Chunking (using Rabin fingerprinting) handles byte-insertion shifts better (preventing cascading hash changes across all subsequent blocks), it adds significant CPU overhead on mobile devices. Dropbox balances this by using fixed 4MB chunks for standard files and applying rolling hashes/binary diffs for specific document formats.

**Q2: How does deduplication work securely across different users without exposing data?**
> **Answer:** Dropbox uses **Convergent Encryption** or server-side block-level deduplication keyed by the SHA-256 hash of the plaintext chunk. However, to prevent side-channel attacks (where an attacker checks if a hash exists to infer if another user owns a specific file), deduplication is strictly scoped or requires the client to prove possession of the full plaintext block before linking the metadata pointer to an existing storage block.

---

## 2. Back-of-the-Envelope (BOTE) Calculations

Let us establish baseline metrics to size our infrastructure accurately.

### Assumptions
* **Total Registered Users:** $500 \text{ Million}$
* **Daily Active Users (DAU):** $100 \text{ Million}$ ($20\%$ of total)
* **Average files uploaded/modified per DAU per day:** $2 \text{ files}$
* **Average file size:** $500 \text{ KB}$ (skewed by many small documents and fewer large media files)
* **Read-to-Write Ratio:** $10:1$ (Files are synced/read across multiple devices far more often than written)

### 1. Traffic & Throughput Calculations
* **Total Write Operations / Day:**
  $$\text{Writes/day} = 100 \times 10^6 \text{ DAU} \times 2 \text{ files} = 200 \times 10^6 \text{ writes/day}$$
* **Average Write QPS (Queries Per Second):**
  $$\text{Write QPS} = \frac{200 \times 10^6}{86,400 \text{ seconds}} \approx 2,315 \text{ writes/sec}$$
* **Peak Write QPS (assuming $3\times$ peak factor):**
  $$\text{Peak Write QPS} = 2,315 \times 3 \approx 7,000 \text{ writes/sec}$$
* **Average & Peak Read QPS ($10:1$ ratio):**
  $$\text{Avg Read QPS} = 2,315 \times 10 = 23,150 \text{ reads/sec}$$
  $$\text{Peak Read QPS} = 7,000 \times 10 = 70,000 \text{ reads/sec}$$

### 2. Storage Calculations (5-Year Horizon)
* **Daily New Storage:**
  $$\text{Daily Storage} = 200 \times 10^6 \text{ files} \times 500 \text{ KB} = 100 \times 10^{12} \text{ Bytes} = 100 \text{ TB/day}$$
* **Yearly Storage (Raw):**
  $$\text{Yearly Storage} = 100 \text{ TB/day} \times 365 = 36.5 \text{ PB/year}$$
* **5-Year Storage (with $3\times$ replication factor, factoring in $30\%$ deduplication savings):**
  $$\text{Total 5-Year Storage} = 36.5 \text{ PB} \times 5 \times 3 \times 0.70 \approx 383 \text{ PB}$$

### 3. Bandwidth Calculations
* **Ingress (Upload) Bandwidth:**
  $$\text{Ingress} = 2,315 \text{ writes/sec} \times 500 \text{ KB} \times 8 \text{ bits} \approx 9.26 \text{ Gbps}$$
* **Egress (Download) Bandwidth:**
  $$\text{Egress} = 23,150 \text{ reads/sec} \times 500 \text{ KB} \times 8 \text{ bits} \approx 92.6 \text{ Gbps}$$

### 4. Metadata Storage Calculations
* Assuming each file metadata record (file ID, user ID, chunk list, timestamps, permissions) takes $1 \text{ KB}$:
* **Total Files over 5 years:** $200 \times 10^6 \times 365 \times 5 = 365 \text{ Billion files}$
* **Total Metadata Size:**
  $$\text{Metadata Storage} = 365 \times 10^9 \times 1 \text{ KB} = 365 \text{ TB}$$

### Follow-Up Questions (Section 2)

**Q1: Your calculation assumes an average file size of 500 KB, which fits in a single 4MB chunk. What happens to QPS if users upload 100MB videos?**
> **Answer:** A $100 \text{ MB}$ file is split into $25$ chunks of $4 \text{ MB}$ each. While file-level metadata QPS remains $1$, the Block Service QPS increases by $25\times$. This validates our architectural decision to separate the Block Service from the Metadata Service and allow clients to upload chunks in parallel using pre-signed URLs directly to Object Storage.

**Q2: How much RAM is required for caching hot metadata?**
> **Answer:** Following the 80/20 rule (Pareto principle), if $20\%$ of daily active metadata is accessed frequently: $200 \times 10^6 \text{ active files/day} \times 1 \text{ KB} \times 0.20 = 40 \text{ GB}$ of active hot metadata per day. A distributed Redis cluster with $256 \text{ GB} - 512 \text{ GB}$ of RAM can comfortably hold multiple days of hot file trees and session states with sub-millisecond latency.

---

## 3. Latency, Throttling, Rate Limiting, TPS & RPS

Managing traffic spikes and ensuring fair resource allocation across millions of syncing clients is critical to prevent cascading failures.

### Traffic & Request Flow Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#ffffff', 'primaryColor': '#e8f5e9', 'primaryTextColor': '#1b5e20', 'primaryBorderColor': '#81c784', 'lineColor': '#546e7a'}}}%%
sequenceDiagram
    autonumber
    participant Client as Client App
    participant GW as API Gateway (Rate Limiter)
    participant Meta as Metadata Service
    participant S3 as Object Storage (Block)
    participant Notif as Notification Service

    Client->>GW: POST /commit_metadata (File Hash + Chunks)
    alt Rate Limit Exceeded
        GW-->>Client: HTTP 429 Too Many Requests (Retry-After: 5s)
    else Within Quota
        GW->>Meta: Forward Request
        Meta-->>GW: Missing Chunks List + Pre-signed S3 URLs
        GW-->>Client: HTTP 200 OK (Upload Instructions)
    end

    par Parallel Chunk Uploads
        Client->>S3: PUT Chunk 1 (4MB) via Pre-signed URL
        Client->>S3: PUT Chunk 2 (4MB) via Pre-signed URL
    end

    Client->>GW: POST /finalize_file
    GW->>Meta: Commit File Version
    Meta->>Notif: Trigger Sync Event (User Namespace)
    Notif-->>Client: Push Sync Ack to Other Devices
```

### Key Metrics & Targets
* **RPS (Requests Per Second):** Total HTTP/gRPC calls hitting the edge ($~77,000 \text{ RPS}$ peak across reads/writes, plus $~500,000+$ concurrent idle long-poll connections).
* **TPS (Transactions Per Second):** ACID database commits in the Metadata DB ($~7,000 \text{ TPS}$ peak during file creation/renaming/sharing).
* **Latency SLAs:**
    * Metadata API (p99): $< 50 \text{ ms}$
    * Sync Notification Propagation (p95): $< 500 \text{ ms}$
    * Chunk Upload/Download: Bandwidth-bound (typically $100 - 300 \text{ ms}$ per 4MB chunk over broadband).

### Rate Limiting & Throttling Strategies
1. **Token Bucket Algorithm (at API Gateway):**
    * Each user/workspace is assigned a bucket with a burst capacity (e.g., $100 \text{ requests}$) and a steady refill rate (e.g., $20 \text{ req/sec}$).
    * Allows users to drop a folder of 50 small files at once (absorbing the burst) while throttling runaway sync loops.
2. **Client-Side Adaptive Throttling & Batching:**
    * If a user runs `npm install` inside a synced Dropbox folder (creating $30,000$ tiny files in 5 seconds), the client daemon buffers filesystem events over a $500\text{ms}$ sliding window and batches metadata commits into single bulk RPC calls (`batch_commit`), reducing RPS by up to $100\times$.
3. **Bandwidth Throttling:**
    * TCP window scaling and application-level token buckets limit upload/download speeds so Dropbox doesn't saturate the user's home internet connection.

### Follow-Up Questions (Section 3)

**Q1: How do you handle the "Thundering Herd" problem when a massive shared folder (e.g., 10,000 team members) is updated?**
> **Answer:** Instead of immediately notifying all $10,000$ connected clients simultaneously, the Notification Service applies **jittered fan-out** (spreading notifications over a randomized $1-5$ second window) and leverages Edge CDNs for popular shared blocks so the origin storage isn't overwhelmed by $10,000$ simultaneous chunk downloads.

**Q2: Where should rate-limiting state be stored, and how do you avoid adding latency to every request?**
> **Answer:** Rate-limiting counters are stored in a distributed, in-memory **Redis Cluster** co-located with the API Gateways using Lua scripts for atomic check-and-decrement operations ($< 1\text{ms}$ overhead). For ultra-high-throughput protection, API Gateways also maintain local in-memory approximate counters synced asynchronously with Redis.

---

## 4. Database Choices & Data Modeling

Dropbox separates storage into **two distinct persistence paradigms**: structured relational data for file hierarchies/permissions, and unstructured immutable blob storage for file chunks.

### Database Architecture Overview

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#ffffff', 'primaryColor': '#fff3e0', 'primaryTextColor': '#e65100', 'primaryBorderColor': '#ffb74d', 'lineColor': '#455a64'}}}%%
erDiagram
    USERS ||--o{ NAMESPACES : owns
    NAMESPACES ||--o{ FILE_METADATA : contains
    FILE_METADATA ||--o{ FILE_VERSIONS : tracks
    FILE_VERSIONS ||--|{ BLOCK_MANIFEST : maps_to

    USERS {
        bigint user_id PK
        string email
        bigint storage_quota
        bigint storage_used
    }

    NAMESPACES {
        bigint namespace_id PK
        bigint owner_id FK
        boolean is_shared
        timestamp created_at
    }

    FILE_METADATA {
        bigint file_id PK
        bigint namespace_id FK
        bigint parent_folder_id
        string file_name
        boolean is_deleted
        bigint latest_version_id
    }

    FILE_VERSIONS {
        bigint version_id PK
        bigint file_id FK
        bigint modified_by
        bigint file_size
        timestamp updated_at
    }

    BLOCK_MANIFEST {
        bigint version_id FK
        int chunk_sequence_order
        string block_sha256_hash
    }
```

### Storage Engine Decisions

1. **Metadata Database: Sharded MySQL (Edgestore / Vitess architecture)**
    * **Why Relational (SQL) over NoSQL?** File systems are inherently hierarchical and require **ACID transactions**. Operations like moving a folder, renaming a file, or updating shared permissions must be atomic to prevent orphaned files or broken directory trees.
    * **Sharding Key:** `namespace_id` (where every personal root folder and every shared folder is a distinct `namespace`). Keeping an entire namespace on a single shard guarantees single-shard ACID transactions for all folder operations within that workspace.
2. **Block Storage: Custom Exabyte Object Store (Magic Pocket / AWS S3)**
    * **Why Object Storage?** File chunks are immutable, write-once-read-many (WORM) binary blobs addressed by their SHA-256 hash. Object stores provide high throughput, erasure coding for $99.999999999\%$ durability, and low cost per GB compared to block/file storage.
3. **Sync State & Long-Poll Registry: Redis Cluster**
    * **Why In-Memory KV?** Tracks active client connections, cursor positions (`journal_id`), and distributed locks with sub-millisecond read/write speeds.

### Follow-Up Questions (Section 4)

**Q1: Why shard by `namespace_id` instead of `user_id`?**
> **Answer:** If you shard by `user_id`, a shared folder accessed by User A (Shard 1) and User B (Shard 2) would require expensive distributed 2-Phase Commit (2PC) transactions whenever files inside that shared folder are modified. By assigning every shared folder its own `namespace_id` and sharding by `namespace_id`, all mutations inside a shared folder execute as fast, local ACID transactions on a single database shard.

**Q2: How do you handle hot shards if a single enterprise namespace has millions of files and heavy concurrent edits?**
> **Answer:** For massive enterprise namespaces, we implement **sub-namespace partitioning** (splitting large directory subtrees across logical shards) combined with aggressive read-replica routing for read-heavy metadata queries (`LIST_FOLDER`) and write-coalescing queues.

---

## 5. Scaling Strategies

To scale from millions to hundreds of millions of users, every tier of the Dropbox architecture must scale horizontally without bottlenecks.

### Horizontal Scaling Architecture

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#ffffff', 'primaryColor': '#f3e5f5', 'primaryTextColor': '#4a148c', 'primaryBorderColor': '#ba68c8', 'lineColor': '#455a64'}}}%%
flowchart LR
    classDef tier fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#4a148c
    classDef db fill:#e0f2f1,stroke:#00897b,stroke-width:2px,color:#004d40
    classDef cache fill:#fffde7,stroke:#fbc02d,stroke-width:2px,color:#f57f17

    Clients[Millions of Clients] --> GeoDNS[GeoDNS / Anycast]
    GeoDNS --> EdgePOP[Global Edge PoPs / TCP Termination]
    
    subgraph ComputeLayer [Stateless Auto-Scaling Groups]
        EdgePOP --> API[API & Metadata Nodes]:::tier
        EdgePOP --> Block[Block Proxy Nodes]:::tier
        EdgePOP --> LongPoll[Stateful Long-Poll Servers]:::tier
    end

    API --> Cache[(Distributed Redis Cache)]:::cache
    Cache --> ShardRouter[Vitess / Shard Proxy]
    
    subgraph DataLayer [Sharded & Replicated Storage]
        ShardRouter --> Shard1[(MySQL Shard 1 + Replicas)]:::db
        ShardRouter --> Shard2[(MySQL Shard N + Replicas)]:::db
        Block --> ColdTier[(Cold Object Storage / Erasure Coded)]:::db
        Block --> HotTier[(Hot SSD Storage Tier)]:::db
    end
```

### Tier-by-Tier Scaling Approach

1. **Edge Network & TCP Termination:**
    * Deploy global Points of Presence (PoPs) using Anycast DNS. Clients terminate TLS connections at the nearest PoP, reducing TCP handshake latency by $50-70\%$ and routing traffic over Dropbox's optimized backbone network.
2. **Stateless Application Services (Block & Metadata):**
    * Completely stateless containers orchestrated via Kubernetes. Auto-scaled horizontally based on CPU utilization, network I/O, and request queue depth.
3. **Stateful Notification Tier (Long-Polling):**
    * A single tuned Linux server (using `epoll` and Go/Rust goroutines) can hold $500,000+$ idle TCP connections using $\sim 10\text{ GB}$ of RAM.
    * Uses a two-tier pub/sub hierarchy: Edge Long-Poll servers subscribe to regional Kafka/Redis pub/sub topics corresponding to the `namespace_id`s of their currently connected clients.
4. **Storage Tiering (Hot vs. Cold Data):**
    * Over $80\%$ of files are rarely accessed after 30 days. Newly uploaded blocks land on high-IOPS SSD clusters; background lifecycle workers migrate older, unaccessed blocks to high-density HDD clusters using **Erasure Coding (e.g., Reed-Solomon 6+3)**, reducing storage overhead from $300\%$ (3x replication) down to $150\%$.

### Follow-Up Questions (Section 5)

**Q1: How do you reshard the MySQL Metadata Database without downtime when shards run out of capacity?**
> **Answer:** We use **Consistent Hashing with Virtual Shards** (e.g., $4,096$ logical shards mapped across $64$ physical MySQL instances). To split a heavy physical server, we spin up a new physical node, set up asynchronous binlog replication for half of the logical shards, briefly pause writes for $< 200\text{ms}$ once replication lag reaches zero, update the routing table in ZooKeeper/etcd, and resume traffic.

**Q2: Why use Erasure Coding for cold storage instead of standard 3x replication?**
> **Answer:** At exabyte scale, 3x replication wastes $200\%$ extra hardware capacity. Erasure coding (such as $6\text{ data} + 3\text{ parity}$ blocks) tolerates up to $3$ simultaneous disk/node failures while requiring only $1.5\times$ total storage space—saving hundreds of millions of dollars in hardware and power costs—at the trade-off of higher CPU/network cost during reconstruction, which is acceptable for cold data.

---

## 6. Resiliency, Fault Tolerance & Conflict Resolution

In a distributed sync engine, network partitions, client crashes, and concurrent edits are normal occurrences, not edge cases.

### Resiliency & Disaster Recovery Flow

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#ffffff', 'primaryColor': '#ffebee', 'primaryTextColor': '#b71c1c', 'primaryBorderColor': '#e57373', 'lineColor': '#455a64'}}}%%
flowchart TD
    classDef normal fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    classDef fault fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    classDef recover fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1

    WriteReq[Client Commit Request]:::normal --> PrimaryDB[(Primary Metadata DB)]:::normal
    PrimaryDB -->|Sync Replication| SemiSyncReplica[(In-Region Standby Replica)]:::normal
    PrimaryDB -->|Async Replication| CrossRegionDR[(Cross-Region DR Replica)]:::normal

    PrimaryDB -.->|Region / AZ Outage| Failure{Primary Unreachable?}:::fault
    Failure -->|Yes| Orchestrator[Automated Failover Orchestrator]:::recover
    Orchestrator -->|Promote < 15s| SemiSyncReplica
    SemiSyncReplica -->|New Primary Accepts Writes| WriteReq

    ClientA[User A Offline Edit v1->v2a]:::fault --> ConflictCheck{Optimistic Concurrency Check}:::recover
    ClientB[User B Online Edit v1->v2b]:::normal --> ConflictCheck
    ConflictCheck -->|Version Mismatch| ForkFile[Create Conflicted Copy File]:::recover
```

### Core Resiliency Mechanisms

1. **Multi-Region Replication & Durability:**
    * **Metadata:** Uses semi-synchronous replication across Availability Zones (AZs) within a region (zero data loss on AZ failure) and asynchronous replication to a geographically distant Disaster Recovery (DR) region.
    * **Block Data:** Blocks are erasure-coded across multiple racks and availability zones before returning `HTTP 200 OK` to the client, guaranteeing $11$ nines ($99.999999999\%$) of durability.
2. **Idempotency & Resumable Uploads:**
    * Every chunk upload and metadata commit carries a unique `idempotency_key` (and SHA-256 hash). If a mobile client loses connectivity mid-upload, it queries the server for committed chunks and resumes uploading only the remaining blocks without duplicating data.
3. **Concurrent Edit Conflict Resolution (Optimistic Concurrency Control):**
    * Every file has a monotonic `version_id`. When Client A edits a file offline (based on `v1`) while Client B already synced `v2`, Client A's commit fails the CAS (Compare-And-Swap) check (`expected_version == 1`).
    * Instead of overwriting User B's work or failing silently, Dropbox preserves both changes by saving Client A's version as `Report (User A's conflicted copy).docx`.
4. **Circuit Breakers & Graceful Degradation:**
    * If the Notification Service or Redis Cache experiences an outage, the system degrades gracefully: clients fall back to exponential-backoff polling, and Metadata servers query the MySQL read replicas directly with rate-limiting protection.

### Follow-Up Questions (Section 6)

**Q1: What happens if a client uploads all 4MB chunks to Object Storage, but crashes before committing the metadata?**
> **Answer:** This creates "orphaned" unreferenced blocks in Object Storage. Dropbox runs an asynchronous **Garbage Collection (GC) pipeline** that periodically scans blocks older than $X$ days that have a reference count of zero in the Metadata DB (using a two-phase mark-and-sweep algorithm with a grace period to avoid deleting blocks belonging to in-progress uploads).

**Q2: How do you prevent silent data corruption (bit rot) on hard drives storing exabytes of user files?**
> **Answer:** Every 4MB block's SHA-256 checksum is stored in the Metadata DB as well as alongside the block in Object Storage. Background **Data Scrubber** daemons continuously read blocks from disk, recompute their SHA-256 hashes, and verify them against the recorded checksum. If bit rot is detected, the corrupted block is automatically reconstructed using parity shards from the erasure-coded stripe.