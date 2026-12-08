# Distributed Transactions

## 1. Core Concepts & Fundamentals

A **Distributed Transaction** is a set of operations on data performed across two or more independent network hosts, microservices, or databases that must appear to execute as a single, indivisible unit of work.

### ACID vs. BASE
*   **ACID (Atomicity, Consistency, Isolation, Durability):** Guarantees strict correctness within a single node or tightly coupled cluster. In distributed systems, enforcing strict ACID across network boundaries introduces high latency and lowers availability due to distributed locking and coordination overhead.
*   **BASE (Basically Available, Soft state, Eventual consistency):** Prioritizes availability and partition tolerance (AP in CAP theorem) over immediate strong consistency. State converges over time via asynchronous messaging and reconciliation.

### CAP & PACELC Theorems in Transactions
*   **CAP:** During a network partition ($P$), a distributed transaction must choose between **Consistency ($C$)** (aborting/blocking operations if nodes cannot reach consensus, e.g., 2PC) and **Availability ($A$)** (allowing writes to proceed and resolving conflicts later, e.g., Saga).
*   **PACELC:** Even when there is no partition ($E$), a system must trade off **Latency ($L$)** against **Consistency ($C$)**. Synchronous distributed consensus adds network round-trips ($2 \times RTT$ or more), directly increasing tail latency ($p99$).

### The Two Generals' Problem & Consensus
*   **Two Generals' Problem:** Proves that achieving 100% certainty over an unreliable network link is mathematically impossible without infinite messages.
*   **Byzantine vs. Crash-Recovery Models:** Standard enterprise systems assume **Crash-Recovery** (nodes fail by stopping, not by sending malicious/corrupted messages), addressed via Paxos or Raft. Blockchains assume **Byzantine Fault Tolerance (BFT)**, which requires $3f + 1$ nodes to tolerate $f$ malicious faults (versus $2f + 1$ for Crash-Recovery).

---

## 2. Distributed Transaction Patterns & Protocols

### A. Two-Phase Commit (2PC)
A blocking, synchronous protocol coordinated by a central **Transaction Manager (TM)** across multiple **Resource Managers (RMs)**.

```
[Coordinator (TM)]               [Participant A (RM)]         [Participant B (RM)]
       |                                  |                            |
       |--- 1. PREPARE ------------------>|                            |
       |--- 1. PREPARE ----------------------------------------------->|
       |                                  | (Write Undo/Redo Log,      | (Write Undo/Redo Log,
       |                                  |  Acquire Exclusive Locks)  |  Acquire Exclusive Locks)
       |<-- 2. VOTE_COMMIT ---------------|                            |
       |<-- 2. VOTE_COMMIT --------------------------------------------|
       | (Write COMMIT to TM Log)         |                            |
       |                                  |                            |
       |--- 3. GLOBAL_COMMIT ------------>|                            |
       |--- 3. GLOBAL_COMMIT ----------------------------------------->|
       |                                  | (Release Locks, Commit)    | (Release Locks, Commit)
       |<-- 4. ACK -----------------------|                            |
       |<-- 4. ACK ----------------------------------------------------|
```

*   **Phase 1 (Prepare/Voting):** TM asks all RMs if they can commit. RMs execute the transaction up to the point of committing, write to their local Write-Ahead Log (WAL), acquire locks, and reply `VOTE_COMMIT` or `VOTE_ABORT`.
*   **Phase 2 (Commit/Abort):** If all vote commit, TM writes the decision to its durable log and sends `GLOBAL_COMMIT`. RMs commit locally, release locks, and acknowledge.
*   **Critical Failure Mode:** If the TM crashes after RMs vote `COMMIT` but before sending `GLOBAL_COMMIT`, RMs remain **blocked holding locks indefinitely** until the TM recovers.

### B. Three-Phase Commit (3PC)
Introduces a `PRE-COMMIT` phase between `PREPARE` and `COMMIT` along with timeouts to make the protocol non-blocking during fail-stop crashes.
*   **Why it is rarely used in practice:** 3PC cannot survive a **network partition** safely. If a partition isolates the Pre-Committed cohort from the aborted cohort, both sides can time out and diverge (split-brain), violating atomicity.

### C. Saga Pattern
Breaks a global transaction into a sequence of local ACID transactions ($T_1, T_2, \dots, T_n$). If $T_k$ fails, the system executes **Compensating Transactions** ($C_{k-1}, \dots, C_1$) to semantically undo prior steps.

#### 1. Choreography-Based Saga (Event-Driven)
Services publish domain events to a message broker (e.g., Kafka); downstream services subscribe and react.
```
[Order Service] --(OrderCreated)--> [Kafka] --(OrderCreated)--> [Payment Service]
                                                                       |
[Inventory Service] <--(PaymentProcessed)-- [Kafka] <--(PaymentProcessed)
```

#### 2. Orchestration-Based Saga (Command-Driven)
A central **Saga Orchestrator** maintains a state machine and sends explicit commands to participants.
```
                    +-----------------------+
                    |   Saga Orchestrator   |
                    +-----------------------+
                     /          |          \
     1. ReserveInv  /           | 2. Charge \ 3. ShipOrder
                   v            v            v
          [Inventory Svc] [Payment Svc] [Shipping Svc]
```

### D. Try-Confirm / Cancel (TCC)
A two-step, application-level resource reservation pattern ideal for financial systems where semantic compensation is risky.
1.  **Try:** Reserve resources (e.g., freeze $\$100$ in `pending_balance`, mark 1 item as `reserved_stock`).
2.  **Confirm:** Convert reserved resources to finalized state (deduct `pending_balance`, decrement `actual_stock`). Must be **idempotent**.
3.  **Cancel:** Release reserved resources if any `Try` step fails. Must be **idempotent** and handle **empty rollbacks** (when `Cancel` arrives before `Try` due to network reordering).

### E. Transactional Outbox + Change Data Capture (CDC)
Solves the **Dual-Write Problem** (updating a database and publishing a Kafka event atomically without 2PC).
```
+------------------------------------------+
|           Order Microservice             |
|  +------------------------------------+  |
|  |         Local ACID Transaction     |  |
|  |  1. INSERT INTO orders ...         |  |
|  |  2. INSERT INTO outbox_events ...  |  |
|  +------------------------------------+  |
+------------------------------------------+
                     |
                     v (Write-Ahead Log / Binlog)
            [Debezium / CDC Connector]
                     |
                     v
               [Apache Kafka] ---> [Downstream Consumers]
```

### F. Spanner / Percolator Model (TrueTime + Paxos + 2PC)
Combines Paxos groups (for high availability per shard) with 2PC across shards, using **TrueTime** (atomic clocks + GPS receivers) to bound clock uncertainty ($\epsilon < 7\text{ ms}$) and provide **External Consistency** (strict serializability) without locks for read-only transactions.

---

## 3. Architectural Comparison: Pros & Cons

| Pattern | Consistency | Throughput & Latency | Coupling & Complexity | Pros | Cons |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **2PC (XA)** | Strong (Immediate) | Low throughput; high latency ($2 \times RTT$ + disk flushes) | Tight coupling; locks held across network | True ACID; simple application logic (handled by DB/TM) | Coordinator SPOF; lock contention; poor horizontal scaling |
| **Saga (Choreography)** | Eventual | High throughput; non-blocking | Loose coupling; decentralized logic | No central SPOF; easy to add new consumers; high availability | Cyclic dependencies; hard to trace/debug workflow state |
| **Saga (Orchestration)** | Eventual | High throughput; slight overhead at orchestrator | Medium coupling; centralized state machine | Clear workflow visibility; easy error handling & retries | Orchestrator can become a bottleneck or bloated with logic |
| **TCC** | Eventual (with intermediate isolation) | Medium-high; 2 network phases without DB locks | High implementation effort per service | Prevents dirty reads via explicit reservations; fine-grained control | Requires custom `Try`/`Confirm`/`Cancel` APIs and schema fields |
| **Transactional Outbox** | Eventual (At-least-once delivery) | Very high; asynchronous decoupling | Low coupling; relies on DB log tailing | Eliminates dual-write inconsistency; zero lock overhead across services | Requires consumer-side **idempotency**; slight CDC replication lag ($5\text{–}50\text{ ms}$) |

---

## 4. Critical Design Choices & Interview Answers

### Choice 1: 2PC vs. Saga for E-Commerce Checkout
*   **Decision:** Choose **Orchestration-Based Saga + Transactional Outbox**.
*   **Why:** Checkout spans independent domains (Orders, Inventory, Payments, Shipping) owned by different teams and potentially different database engines (PostgreSQL, DynamoDB). 2PC would lock inventory rows across third-party payment gateway API calls ($500\text{ ms}–2\text{ s}$), destroying database throughput. Orchestration provides a single audit trail for customer support when a payment fails after inventory reservation.

### Choice 2: Choreography vs. Orchestration as Microservices Scale
*   **Decision:** Use **Choreography** for simple 2–3 step workflows (e.g., `UserRegistered -> SendWelcomeEmail`), and **Orchestration** for workflows with $\ge 4$ steps, conditional branching, or complex rollback dependencies.
*   **Why:** Beyond 4 services, choreography creates an implicit, distributed state machine where tracking why an order is stuck requires correlating logs across multiple services, and adding a step risks circular event loops.

### Choice 3: Handling Isolation Anomalies in Sagas (The "I" in ACID)
*   **Problem:** Because Sagas commit local transactions immediately, other transactions can read intermediate uncommitted global states (**Dirty Reads**) or overwrite data concurrently (**Lost Updates**).
*   **Decision:** Implement **Semantic Locks** and **Commutative Updates** at the application layer:
    *   *Semantic Lock:* Set order status to `PENDING_PAYMENT` so concurrent cancellation or modification requests are rejected or queued until the Saga reaches a terminal state (`CONFIRMED` or `CANCELLED`).
    *   *Pivot Transaction:* Structure the Saga so non-compensatable steps (e.g., irreversible wire transfer or printing a shipping label) execute **after** all compensatable steps succeed.

### Choice 4: Guaranteeing Exactly-Once Processing
*   **Decision:** Combine **At-Least-Once Delivery** (Outbox + Kafka) with **Idempotent Consumers** (Deduplication Table).
*   **Why:** True "exactly-once" network delivery does not exist due to the Two Generals' Problem. Instead, assign a globally unique `idempotency_key` (UUIDv7 or Snowflake ID) to every command. Consumers execute:
    ```sql
    BEGIN;
    INSERT INTO processed_events (event_id, processed_at) VALUES (:id, NOW())
    ON CONFLICT (event_id) DO NOTHING;
    -- If rows_affected == 0, exit early and ACK message
    UPDATE accounts SET balance = balance - :amount WHERE user_id = :uid;
    COMMIT;
    ```

---

## 5. Numerical & Capacity Calculations for Design Choices

Use these calculations during interviews to justify protocol choices, connection pool sizing, and throughput limits.

### 1. Throughput Ceiling of 2PC (Little's Law)
Suppose a popular flash-sale item has 1 hot inventory row.
*   **Network RTT between services:** $2\text{ ms}$ (same AZ) or $40\text{ ms}$ (cross-region).
*   **Disk WAL flush (`fsync`) per phase:** $3\text{ ms}$ (NVMe SSD).
*   **Total Lock Hold Time ($W$) per 2PC transaction:**
    $$W = \text{Prepare RTT} (2\text{ ms}) + \text{RM WAL flush} (3\text{ ms}) + \text{TM WAL flush} (3\text{ ms}) + \text{Commit RTT} (2\text{ ms}) + \text{RM Commit flush} (3\text{ ms}) = 13\text{ ms}$$
*   **Maximum Theoretical TPS on a single contended row:**
    $$\text{Max TPS} = \frac{1000\text{ ms}}{13\text{ ms}} \approx 76.9\text{ TPS}$$
*   **Cross-Region Impact:** If cross-region RTT is $50\text{ ms}$, $W = 50 + 3 + 3 + 50 + 3 = 109\text{ ms} \implies \text{Max TPS} \approx 9.1\text{ TPS}$.
*   **Takeaway:** 2PC collapses under hot-key contention. Switching to a **TCC / Reservation Saga** releases database row locks in $< 3\text{ ms}$ (local commit), boosting single-row throughput to $\sim 333\text{ TPS}$ (or $> 3,000\text{ TPS}$ with inventory sharding/bucketing).

### 2. Connection Pool Sizing Under Distributed Latency
Using HikariCP's formula:
$$\text{Connections} = (\text{Core Count} \times 2) + \text{Effective Spindle Count}$$
However, if a service holds a DB connection open while waiting on an external RPC inside a distributed transaction:
*   Target throughput ($\lambda$) = $2,000\text{ RPS}$
*   External RPC + DB hold time ($W$) = $150\text{ ms}$ ($0.15\text{ s}$)
*   Required active connections ($L = \lambda \times W$):
    $$L = 2,000 \times 0.15 = 300\text{ concurrent connections}$$
*   **Takeaway:** Never hold a database connection open across a remote network call. Execute local DB transactions in $< 5\text{ ms}$ ($L = 2,000 \times 0.005 = 10\text{ connections}$), release the connection, make the RPC, and open a new connection to record the result.

### 3. Outbox Table Storage & CDC Throughput Sizing
*   **Peak Order Rate:** $5,000\text{ orders/sec}$
*   **Events per Order:** $3$ (`OrderCreated`, `PaymentRequested`, `InventoryReserved`) $\implies 15,000\text{ events/sec}$
*   **Average Outbox Row Size:** $1.2\text{ KB}$ (UUID + Metadata + JSON payload)
*   **Write Bandwidth:**
    $$15,000\text{ events/s} \times 1.2\text{ KB} = 18\text{ MB/s} \approx 1.55\text{ TB/day}$$
*   **Retention & Partitioning Strategy:** Because Debezium reads the database Write-Ahead Log (WAL) rather than polling the table, rows can be deleted immediately after acknowledgment or dropped daily via **time-based table partitioning** (`outbox_2026_12_08`), avoiding expensive `VACUUM` overhead in PostgreSQL.

### 4. End-to-End Saga Latency & Retry Budget
For a 4-step synchronous-looking API (where client polls or uses WebSockets) with $p99$ step latency of $40\text{ ms}$ and broker hop latency of $15\text{ ms}$:
*   **Happy Path $p99$ Latency:**
    $$T_{\text{total}} = 4 \times (40\text{ ms}_{\text{service}} + 15\text{ ms}_{\text{Kafka}}) = 220\text{ ms}$$
*   **Timeout & Retry Calculation:** Set per-step orchestrator timeout to $3 \times p99 = 120\text{ ms}$. With 3 exponential backoff retries ($100\text{ ms}, 200\text{ ms}, 400\text{ ms}$ + jitter), worst-case failure detection before triggering compensating transactions is:
    $$T_{\text{fail}} = (4 \times 120\text{ ms}) + (100 + 200 + 400\text{ ms}) = 1,180\text{ ms} \approx 1.2\text{ s}$$

---

## 6. Throttling, Latency, Robustness & Resiliency

### Throttling & Backpressure
*   **Token Bucket / Leaky Bucket Rate Limiting:** Protect downstream RMs and Saga participants from retry storms when a downstream service degrades.
*   **Consumer Lag-Based Backpressure:** If Kafka consumer lag on `payment-events` exceeds a threshold (e.g., $> 50,000$ messages or $> 5\text{ seconds}$ delay), the API Gateway sheds non-critical traffic (`HTTP 429 Too Many Requests` with `Retry-After` header) rather than letting orchestrator state tables bloat.
*   **Concurrency Limits (Bulkheads):** Isolate thread pools and Kafka consumer partitions by tenant or priority tier (e.g., VIP checkout vs. background refunds) so a backlog in refunds never starves active checkouts.

### Latency Optimization
*   **Parallel Execution in Sagas:** Run independent steps concurrently (e.g., `ReserveInventory` and `AuthorizePayment` in parallel) instead of sequentially, cutting workflow latency from $T_1 + T_2$ to $\max(T_1, T_2)$.
*   **Payload Claim-Check Pattern:** Keep Kafka/Outbox messages under $10\text{ KB}$ by storing large payloads (e.g., itemized invoices, audit blobs) in S3/Object Storage and passing only the URI in the transaction event.
*   **Optimistic Concurrency Control (OCC):** Use `version` columns (`UPDATE inventory SET stock = stock - 1, version = version + 1 WHERE item_id = :id AND version = :v`) instead of `SELECT ... FOR UPDATE` pessimistic locks to eliminate lock wait queues under moderate contention.

### Robustness & Resiliency Patterns
*   **Exponential Backoff with Full Jitter:** Prevents thundering herds after a transient outage:
    $$\text{Sleep} = \text{random}(0, \min(\text{Cap}, \text{Base} \times 2^{\text{attempt}}))$$
*   **Circuit Breaker (Closed $\rightarrow$ Open $\rightarrow$ Half-Open):** If a participant fails $> 50\%$ of requests over a $10\text{ s}$ window, trip the circuit to fail fast and immediately trigger compensating transactions without exhausting orchestrator threads.
*   **Dead Letter Queue (DLQ) & Poison Pill Handling:** Distinguish between **Transient Errors** (network timeout, DB deadlock $\rightarrow$ retry) and **Business/Terminal Errors** (insufficient funds, invalid card $\rightarrow$ trigger compensation immediately). Messages failing max retries route to a DLQ for automated reconciliation or manual operator replay.
*   **Zombie Transaction / Fencing Tokens:** If a slow worker stalls (GC pause) and wakes up after the orchestrator has already timed out and triggered `Cancel`, a monotonically increasing **Fencing Token** (epoch number) ensures the storage engine rejects the stale `Confirm` write:
    ```sql
    UPDATE payments SET status = 'CONFIRMED', epoch = :epoch
    WHERE tx_id = :id AND epoch < :epoch AND status = 'PENDING';
    ```

---

## 7. Real-Life Production Examples

### 1. Uber (Trip Billing & Driver Payouts — Orchestrated Saga + Outbox)
*   **Challenge:** Completing a ride requires charging the rider's payment method, updating trip state, crediting the driver's ledger, and applying surge/promo accounting across isolated microservices.
*   **Architecture:** Uses **Cadence / Temporal** (workflow-as-code orchestrator) paired with **Schemaless** (MySQL-backed append-only datastore) using transactional outbox triggers.
*   **Key Mechanism:** Deterministic workflow replay handles worker crashes seamlessly, while idempotency keys tied to `trip_id` guarantee riders are never double-charged during payment gateway timeouts.

### 2. Google Spanner & CockroachDB (Global Distributed SQL — Paxos + 2PC + Hybrid Logical Clocks)
*   **Challenge:** Providing distributed ACID transactions across globally distributed shards without manual application-level compensation.
*   **Architecture:** Data is partitioned into ranges/tablets, each replicated via **Raft** (CockroachDB) or **Paxos** (Spanner). Cross-range transactions run **2PC** where the coordinator is itself a fault-tolerant Raft/Paxos group (eliminating the single-coordinator SPOF of classic 2PC).
*   **Key Mechanism:** CockroachDB uses **Write Intents** (provisional MVCC records pointing to a Transaction Record) so transactions execute lock-free writes in parallel and commit atomically by flipping a single `STAGED` $\rightarrow$ `COMMITTED` bit in the Transaction Record.

### 3. Airbnb (Booking & Inventory Reservation — TCC / Double-Entry Ledger)
*   **Challenge:** Preventing double-bookings of a listing while integrating external payment processors and multi-currency payouts.
*   **Architecture:** Combines **TCC-style tentative holds** on listing calendar dates with an immutable **Double-Entry Accounting Ledger**.
*   **Key Mechanism:** Calendar dates move through `AVAILABLE` $\rightarrow$ `HELD (TTL 10 min)` $\rightarrow$ `BOOKED`. If payment fails or times out, a background reaper and cancel event release the hold idempotently without corrupting availability counts.

---

## 8. Interview Cheat Sheet: Quick Decision Matrix

*   **"Need strict serializability across shards inside one unified database?"** $\rightarrow$ **Spanner / CockroachDB (Paxos/Raft + 2PC + HLC/TrueTime)**.
*   **"Need distributed transactions across independent microservices?"** $\rightarrow$ **Orchestrated Saga + Transactional Outbox + Idempotent Consumers**.
*   **"Need strict financial/inventory reservations without holding DB locks?"** $\rightarrow$ **TCC (Try-Confirm-Cancel) with Fencing Tokens**.
*   **"Need simple event propagation between 2–3 loosely coupled services?"** $\rightarrow$ **Choreography Saga + CDC (Debezium + Kafka)**.