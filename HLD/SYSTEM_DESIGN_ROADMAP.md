# System Design Roadmap for Senior Product-Company Interviews

A pattern-based preparation guide for experienced engineers targeting senior product-company roles. It covers concepts to study, low-level design (LLD) exercises, and high-level design (HLD) exercises, with current interview themes such as AI/LLM products, multi-tenant SaaS, real-time systems, privacy, reliability, and cost control.

Use the lists as a sequence, not a checklist to memorize. For each design, clarify functional and non-functional requirements, define APIs and data models, draw the main components, identify bottlenecks and failure modes, and explain trade-offs. For HLD, state rough scale assumptions and revisit them as the design evolves. For LLD, model the domain, responsibilities, interfaces, state transitions, and testability.

## 1. Concepts to Read

### Requirements, APIs, and design process

| Concept | What to understand |
|---|---|
| Functional and non-functional requirements | Translate user needs into scope, latency, throughput, availability, consistency, privacy, and cost goals. |
| Back-of-the-envelope estimation | Estimate requests per second, storage, bandwidth, cache size, and growth from explicit assumptions. |
| API design | Choose resource-oriented or RPC interfaces; cover pagination, filtering, versioning, idempotency, and error semantics. |
| Data modeling | Define entities, access patterns, constraints, indexes, retention, and schema evolution. |
| Architecture trade-off method | Compare options against requirements rather than selecting technologies by popularity. |
| Capacity and bottleneck analysis | Find the limiting component and reason about headroom, hot spots, and scaling thresholds. |
| Architecture diagrams and communication | Keep diagrams legible; explain a request path, data flow, and operational ownership. |

### Data stores, indexes, and caching

| Concept | What to understand |
|---|---|
| Relational databases | Transactions, indexes, query plans, isolation, constraints, and when relational modeling helps. |
| Key-value, document, wide-column, and graph stores | Their data models, access patterns, scaling properties, and query limitations. |
| Partitioning and sharding | Partition-key choice, rebalancing, hot partitions, cross-partition queries, and tenant-aware keys. |
| Replication and consistency | Leader/follower and quorum concepts, read-your-writes, stale reads, and failover implications. |
| Indexing and search | B-trees, inverted indexes, text search, filtering, ranking, and index freshness. |
| Caching strategies | Cache-aside, write-through, invalidation, TTLs, stampede prevention, and hot-key mitigation. |
| Cache consistency | Staleness budgets, versioning, invalidation propagation, and avoiding cache as the only source of truth. |
| Data lifecycle | Backups, restore testing, archival, deletion, retention, and legal holds. |

### Distributed systems and communication

| Concept | What to understand |
|---|---|
| Synchronous vs. asynchronous communication | Latency coupling, failure propagation, user-facing behavior, and when to use each. |
| Message brokers and event streaming | Queues vs. logs, consumer groups, ordering, replay, retention, and backpressure. |
| Delivery semantics | At-most-once, at-least-once, effectively-once processing, deduplication, and idempotent handlers. |
| Event-driven architecture | Event contracts, schema compatibility, outbox/inbox patterns, and eventual consistency. |
| Consistency models | Strong, eventual, and causal consistency; choose according to product invariants. |
| Distributed transactions and sagas | Local transactions, compensating actions, orchestration vs. choreography, and recovery. |
| Timeouts, retries, and circuit breakers | Deadline propagation, bounded retries, jitter, retry budgets, and avoiding retry storms. |
| Load balancing and service discovery | Health checks, routing, connection draining, and zone/region-aware traffic distribution. |
| Rate limiting and admission control | Token/leaky buckets, quotas, fairness, overload shedding, and per-tenant limits. |
| Coordination and leader election | Leases, fencing tokens, split brain, and when coordination can be avoided. |

### Reliability, performance, and operations

| Concept | What to understand |
|---|---|
| Availability and fault tolerance | Failure domains, redundancy, graceful degradation, and recovery behavior. |
| SLI, SLO, and error budgets | User-centered indicators, objectives, alerting, and release decisions. |
| Disaster recovery | RPO, RTO, backup strategy, regional failover, and regular recovery exercises. |
| Observability | Metrics, logs, traces, correlation IDs, cardinality, and actionable alerts. |
| Capacity planning and autoscaling | Leading indicators, queue depth, scaling lag, warm-up, and safe scale-in. |
| Performance engineering | Tail latency, queueing, batching, connection pools, and load testing. |
| Deployment and rollout safety | Canary, blue/green, progressive delivery, rollback, and compatibility during deploys. |
| Operational readiness | Runbooks, ownership, incident response, data repair, and toil reduction. |

### Security, privacy, and multi-tenancy

| Concept | What to understand |
|---|---|
| Authentication and authorization | Identity, sessions/tokens, service identity, RBAC, ABAC, and authorization boundaries. |
| Tenant isolation | Data partitioning, noisy-neighbor controls, tenant-specific encryption, and isolation testing. |
| Secrets and key management | Rotation, least privilege, managed identities, key hierarchy, and auditability. |
| Encryption and data protection | Encryption in transit/at rest, field-level protection, tokenization, and key access. |
| Privacy and compliance by design | Data minimization, consent, residency, retention, export, and deletion workflows. |
| Abuse prevention | Bot and fraud signals, quotas, risk-based controls, and safe handling of untrusted input. |
| Supply-chain and API security | Dependency provenance, signed artifacts, input validation, and secure service-to-service access. |

### AI/LLM and data-intensive product concepts

| Concept | What to understand |
|---|---|
| LLM inference architecture | Model gateway, provider abstraction, streaming responses, batching, and fallback behavior. |
| RAG pipeline | Ingestion, chunking, embeddings, vector retrieval, filtering, reranking, and freshness. |
| Vector and hybrid search | Approximate nearest neighbors, metadata filters, keyword-plus-vector ranking, and recall/latency trade-offs. |
| Prompt and model versioning | Reproducibility, evaluation sets, rollout, rollback, and compatibility across model versions. |
| AI safety and data boundaries | Prompt injection risks, output validation, tenant isolation, PII handling, and human escalation. |
| Inference cost and capacity | Token budgets, caching, batching, model selection, rate limits, and cost per successful task. |
| Evaluation and observability for AI | Offline/online quality metrics, latency, safety, drift, and feedback loops. |
| Feature and event pipelines | Stream/batch processing, late events, deduplication, replay, and data-quality contracts. |

## 2. LLD Problems

For each exercise, define objects and interfaces, invariants, state transitions, concurrency behavior, persistence boundaries, error cases, and focused tests. Avoid overengineering; identify what would change if requirements grow.

### Core object-oriented design and stateful components

| Problem | Main design focus |
|---|---|
| Parking lot with reservations and EV charging | Spot assignment, vehicle/spot compatibility, pricing, availability, and concurrent booking. |
| Elevator control system for a multi-tower building | Request scheduling, direction, capacity, safety states, and dispatch policies. |
| Online food-ordering workflow | Order state machine, restaurant acceptance, payment, cancellation, and delivery handoff. |
| Appointment and resource booking | Time-slot conflicts, holds, expiry, cancellation, and idempotent confirmation. |
| Inventory reservation and warehouse picking | Available vs. reserved stock, allocation, release, and concurrent updates. |
| Library or media lending system | Catalog, copies, holds, renewals, due dates, and fine policies. |
| Meeting-room scheduler | Recurrence, conflict detection, time zones, access rules, and calendar updates. |
| Vending machine with multiple payment methods | Inventory, payment authorization, dispense state, refund, and recovery. |

### LLD patterns, extensibility, and concurrency

| Problem | Main design focus |
|---|---|
| Pluggable notification service (email, SMS, push, chat) | Provider interfaces, templates, retries, preferences, and delivery status. |
| Multi-channel rate limiter | Per-user/tenant quotas, algorithm strategies, concurrency, and distributed extension points. |
| In-memory cache with TTL, LRU, and eviction policies | Policy interfaces, expiration, thread safety, and metrics. |
| Job scheduler with recurring jobs and retries | Scheduling, leases, duplicate execution, backoff, and cancellation. |
| Concurrent file uploader with resumable chunks | Chunk state, checksums, retries, parallelism, and finalization. |
| Feature-flag and experimentation SDK | Targeting rules, consistent assignment, local caching, and safe defaults. |
| API client with timeout, retry, and circuit breaker policies | Composable middleware, deadline handling, idempotency, and observability. |
| Audit-log and compliance event library | Immutable records, schema versioning, redaction, and durable writes. |

### Modern product-domain LLD

| Problem | Main design focus |
|---|---|
| Chat conversation and message model | Ordering, edits/deletes, read receipts, membership, and offline sync. |
| Collaborative document editing primitives | Operations, conflict handling, version history, and presence boundaries. |
| E-commerce cart with promotions and price rules | Rule evaluation, stacking, currency, expiry, and recalculation. |
| Subscription billing and plan changes | Proration, invoice lifecycle, retries, cancellation, and idempotent webhooks. |
| Webhook delivery platform | Endpoint configuration, signing, retry schedule, deduplication, and replay. |
| Multi-tenant API key and quota manager | Key lifecycle, scoped permissions, rotation, quotas, and audit trails. |
| Moderation and abuse-report workflow | Policy decisions, review queues, appeals, and traceable actions. |
| LLM provider/model gateway library | Provider adapters, streaming, token limits, fallback, and redacted telemetry. |
| RAG document ingestion and retrieval module | Document lifecycle, chunk metadata, tenant filters, and re-indexing. |
| Workflow engine for human approval and automation | Durable state, timers, retries, compensation, and human task assignment. |

## 3. HLD Problems

For each HLD, start with requirements and assumptions, estimate scale, define APIs and data models, draw the core architecture, then deep-dive into consistency, partitioning, failure handling, security, and cost. Include operational metrics and evolution paths.

### Core consumer and transactional systems

| Problem | Key design areas |
|---|---|
| Design a global URL shortener with analytics | Key generation, redirects, hot links, caching, abuse controls, and click aggregation. |
| Design a ride-hailing platform | Driver/rider geospatial matching, trip state, live location, pricing, and regional failover. |
| Design a food-delivery marketplace | Discovery, dispatch, ETA, order state, inventory freshness, and surge traffic. |
| Design an e-commerce marketplace and checkout | Catalog, search, cart, inventory reservation, payment, and order consistency. |
| Design a global payment processing platform | Idempotency, ledger correctness, fraud controls, reconciliation, and regional availability. |
| Design a ticketing system for high-demand events | Inventory holds, oversell prevention, virtual waiting room, and traffic spikes. |
| Design a hotel/flight reservation platform | Availability, temporary holds, pricing changes, and multi-step booking recovery. |
| Design a subscription billing platform | Recurring schedules, invoice generation, payment retries, proration, and auditability. |

### Social, communication, and real-time systems

| Problem | Key design areas |
|---|---|
| Design a social feed and ranking service | Fan-out strategies, ranking features, freshness, privacy, and celebrity hot spots. |
| Design a messaging and group-chat platform | Ordering, delivery/read state, offline clients, media, and multi-device sync. |
| Design a real-time collaboration platform | Presence, conflict resolution, document history, access control, and reconnect behavior. |
| Design a video-conferencing service | Signaling, media relay, adaptive bitrate, regional routing, and quality telemetry. |
| Design a live audio/video streaming platform | Ingest, transcoding, CDN delivery, latency tiers, and creator-side resilience. |
| Design a notification platform at global scale | Preferences, prioritization, deduplication, channel fallback, and provider limits. |
| Design a collaborative whiteboard | Real-time operations, snapshots, replay, access control, and large-session fan-out. |
| Design a location-sharing and nearby discovery service | Geospatial indexing, update frequency, privacy controls, and stale-location policy. |

### Platform, data, and developer infrastructure

| Problem | Key design areas |
|---|---|
| Design a multi-tenant SaaS control plane | Tenant lifecycle, isolation, provisioning, quotas, and regional placement. |
| Design a cloud file-storage and sync service | Chunking, deduplication, metadata, sharing, versioning, and conflict resolution. |
| Design a distributed job/workflow platform | Durable queues, scheduling, leases, retries, ordering, and poison-task handling. |
| Design an event-streaming platform | Partitioning, replication, consumer groups, retention, replay, and schema governance. |
| Design a metrics, logs, and tracing backend | Ingestion, cardinality, indexing, retention tiers, query latency, and cost. |
| Design a feature-flag and experimentation platform | Evaluation latency, targeting, assignment consistency, rollout, and auditability. |
| Design a search-as-a-service platform | Crawling/ingestion, indexing, query serving, ranking, freshness, and tenant controls. |
| Design a global API gateway | Authentication, routing, rate limits, policy rollout, observability, and fail-open/closed choices. |
| Design a configuration and secrets distribution service | Versioning, propagation, encryption, rotation, caching, and emergency revocation. |
| Design a software artifact/container registry | Blob storage, layer deduplication, access control, signing, replication, and retention. |

### AI/LLM and modern data products

| Problem | Key design areas |
|---|---|
| Design a multi-tenant LLM inference gateway | Provider/model routing, streaming, quotas, fallbacks, data boundaries, and cost attribution. |
| Design a production RAG knowledge assistant | Ingestion, chunking, vector/hybrid retrieval, citations, freshness, access filters, and evaluation. |
| Design an AI agent execution platform | Sandboxed tools, durable orchestration, approvals, budgets, retries, and audit trails. |
| Design a vector-search service for SaaS customers | Index lifecycle, tenant isolation, filtering, recall/latency, re-embedding, and noisy-neighbor protection. |
| Design an LLM evaluation and prompt-management platform | Versioning, datasets, experiments, safety checks, deployment gates, and reproducibility. |
| Design a real-time recommendation system | Event collection, feature freshness, candidate generation, ranking, feedback loops, and cold start. |
| Design an online fraud/risk scoring service | Low-latency features, rules plus models, explainability, fallback behavior, and feedback labels. |
| Design a privacy-aware data deletion service | Identity resolution, downstream propagation, tombstones, verification, and deletion evidence. |

### Reliability, security, and global scale

| Problem | Key design areas |
|---|---|
| Design a global rate-limiting and quota service | Distributed counters, fairness, burst behavior, regional consistency, and failure policy. |
| Design a feature-rich fraud and abuse prevention platform | Signal ingestion, online decisions, human review, adversarial adaptation, and false-positive cost. |
| Design a cross-region disaster-recovery strategy for a critical service | Replication mode, RPO/RTO, failover control, split-brain prevention, and recovery tests. |
| Design a privacy-compliant user data export and deletion workflow | Data inventory, asynchronous fan-out, authorization, deadlines, and auditable completion. |
| Design a secrets/key-management service | Key hierarchy, envelope encryption, rotation, access auditing, and regional resilience. |
| Design an API service for a flash-sale launch | Admission control, queueing, inventory correctness, graceful degradation, and overload recovery. |

## 4. Recommended Study Order

1. Read the requirements, API, data modeling, database, cache, and estimation concepts.
2. Study distributed communication, consistency, reliability, observability, security, and multi-tenancy.
3. Practice core LLD stateful components, then concurrency and extensibility, then modern product-domain designs.
4. Practice HLD fundamentals before moving to global, real-time, platform, and AI/LLM designs.
5. Revisit designs by changing one constraint at a time (for example, tenfold traffic, strict regional residency, or provider outage) and explain the resulting trade-offs.

For senior interviews, demonstrate judgment as well as architecture: identify the most important invariant, make explicit trade-offs, quantify where useful, and explain how the system is operated and evolved after launch.
