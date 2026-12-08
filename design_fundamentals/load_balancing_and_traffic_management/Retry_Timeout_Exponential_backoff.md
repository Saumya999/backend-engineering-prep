# Retries, Timeouts, and Exponential Backoff

In distributed systems, partial failures are inevitable. Network packets drop, garbage collection pauses occur, and downstream dependencies get overloaded. Mastering **Timeouts**, **Retries**, **Exponential Backoff**, **Jitter**, and **Throttling/Circuit Breaking** is essential for demonstrating senior-level system design maturity.

---

## 1. Core Concepts & Definitions

### A. Timeouts
A timeout is the maximum duration a caller is willing to wait for a response from a downstream service before considering the request failed.
* **Connection Timeout:** Time allowed to establish the TCP handshake / TLS negotiation. (Typically short: $50\text{ms} - 500\text{ms}$).
* **Read / Request Timeout:** Time allowed to receive the response payload after the connection is established. (Depends on SLA/P99 latency).
* **Idle / Keep-Alive Timeout:** How long an unused connection stays open in a connection pool before being closed.

### B. Retries
The mechanism of re-sending a failed request. Retries mitigate **transient failures** (e.g., temporary network blips, momentary CPU spikes), but exacerbate **persistent failures** (e.g., database crash, bad deployment).
* **Idempotency Requirement:** You can only safely retry **idempotent** operations (`GET`, `PUT`, `DELETE`, or `POST` with an `Idempotency-Key`). Retrying non-idempotent requests causes duplicate side effects (e.g., double charging a credit card).

### C. Exponential Backoff
Instead of retrying immediately, the client waits for an exponentially increasing duration between attempts:
$$\text{Wait Time} = \min(\text{Max\_Cap}, \text{Base\_Delay} \times 2^{\text{attempt}})$$

### D. Jitter (Randomness)
If 10,000 clients fail simultaneously at $t=0$ and use pure exponential backoff ($1\text{s}, 2\text{s}, 4\text{s}$), they will all retry in synchronized waves—creating a **Thundering Herd** problem. **Jitter** adds randomness to spread out retry spikes.

---

## 2. End-to-End Architecture Diagram

Below is a production-grade resilient request pipeline combining timeouts, retry budgets, circuit breakers, and adaptive throttling.

```text
+-------------------+       +-------------------------------------------------------+
|   Client / Edge   |       |                Upstream Service (Caller)              |
|  (SLA: 1000ms)    |       |                                                       |
|                   | ----> |  1. Deadline Propagation (Remaining Time: 950ms)      |
+-------------------+       |  2. Retry Budget Check (Retries <= 10% of traffic)    |
                            |  3. Circuit Breaker (Closed / Open / Half-Open)       |
                            +---------------------------+---------------------------+
                                                        |
                                                        | Attempt 1 (Timeout: 300ms)
                                                        v
                            +-------------------------------------------------------+
                            |              Downstream Service (Callee)              |
                            |                                                       |
                            |  [ Load Shedder / Rate Limiter ]                      |
                            |         |                                             |
                            |         +--> 429 Too Many Requests (Retry-After: 2s)  |
                            |         |                                             |
                            |         v                                             |
                            |  [ Worker Pool / DB ] ---> 503 Service Unavailable    |
                            +---------------------------+---------------------------+
                                                        |
               +----------------------------------------+
               | Failure (503 / Timeout)
               v
+-------------------------------------------------------+
|               Retry & Backoff Engine                  |
|                                                       |
|  * Is Error Retryable? (502, 503, 504, Timeout -> Yes)|
|                        (400, 401, 403, 404     -> No) |
|  * Check Remaining Deadline (e.g., 650ms left > 300ms)  |
|  * Calculate Full Jitter: random(0, min(cap, 2^n))    |
+-------------------------------------------------------+
```

---

## 3. Numerical Calculations & Design Formulas

In interviews, avoid arbitrary numbers like *"I'll set a 5-second timeout and 3 retries."* Always derive values from **latency percentiles (P99/P99.9)**, **call-chain depth**, and **capacity math**.

### Calculation 1: Setting Optimal Timeouts
* **Rule of Thumb:** Set the read timeout just above the **P99 or P99.9 latency** of the downstream service.
* **Scenario:** Downstream Service B has:
    * $\text{P50} = 20\text{ms}$
    * $\text{P99} = 150\text{ms}$
    * $\text{P99.9} = 400\text{ms}$
* **Decision:** Set timeout to **$200\text{ms} - 250\text{ms}$**.
    * *Why?* You fail fast for the slowest $1\%$ of requests (which likely hit GC pauses or degraded nodes) and retry on a healthy node, improving tail latency (hedged/retried requests).

### Calculation 2: Cascading Timeouts & Retry Amplification
Consider a 3-tier microservice chain: $\text{Service A} \rightarrow \text{Service B} \rightarrow \text{Service C}$.
* Suppose each service has **3 retries** (1 initial + 3 retries = **4 total attempts**).
* If Service C experiences an outage:
  $$\text{Total Requests hitting C} = 4_{\text{from A}} \times 4_{\text{from B}} = 16\times \text{normal traffic!}$$
* **Latency Explosion:** If Service C's timeout is $1\text{s}$ and Service B retries 3 times with $0.5\text{s}$ backoff:
  $$\text{Max Latency at B} = (4 \times 1\text{s}) + (0.5\text{s} + 1\text{s} + 2\text{s}) = 7.5\text{s}$$
  If Service A's timeout is $2\text{s}$, Service A has **already timed out** at $t=2\text{s}$, meaning Service B wastes $5.5\text{s}$ computing a response nobody is waiting for!
* **Solution:**
    1. **Retry only at a single layer** (usually the edge/gateway or immediate caller, never every hop).
    2. **Deadline Propagation (gRPC style):** Pass `X-Request-Deadline` header. If remaining budget is $150\text{ms}$ and an RPC takes $200\text{ms}$, abort immediately without sending the network call.

### Calculation 3: Backoff + Jitter Formulas (AWS Architecture Standard)
Let $\text{base} = 100\text{ms}$, $\text{cap} = 10,000\text{ms}$ ($10\text{s}$), and $\text{attempt} = n$:

1. **No Jitter (Pure Exponential):**
   $$\text{sleep} = \min(\text{cap}, \text{base} \times 2^n)$$
   *Sequence:* $100\text{ms}, 200\text{ms}, 400\text{ms}, 800\text{ms}, 1600\text{ms}...$
2. **Full Jitter (Best for reducing total work/collisions):**
   $$\text{sleep} = \text{random}(0, \min(\text{cap}, \text{base} \times 2^n))$$
3. **Equal Jitter (Guarantees minimum wait time):**
   $$\text{temp} = \min(\text{cap}, \text{base} \times 2^n)$$
   $$\text{sleep} = \frac{\text{temp}}{2} + \text{random}\left(0, \frac{\text{temp}}{2}\right)$$
4. **Decorrelated Jitter (Stateful, depends on previous sleep):**
   $$\text{sleep} = \min(\text{cap}, \text{random}(\text{base}, \text{sleep}_{\text{prev}} \times 3))$$

### Calculation 4: Thread Pool Exhaustion (Little's Law)
Why do missing timeouts crash entire servers?
$$\text{Concurrent Connections } (L) = \text{Arrival Rate } (\lambda) \times \text{Average Latency } (W)$$
* **Normal State:** $\lambda = 500\text{ req/s}$, $W = 0.05\text{s}$ ($50\text{ms}$).
  $$L = 500 \times 0.05 = 25\text{ active threads}$$
* **Degraded Downstream (No Timeout / 30s OS TCP Timeout):** $\lambda = 500\text{ req/s}$, $W = 30\text{s}$.
  $$L = 500 \times 30 = 15,000\text{ threads needed!}$$
  If your web server pool has **500 threads**, it saturates completely in **$1\text{ second}$** ($500 / 500\text{ req/s}$), causing cascading failure across unrelated endpoints.

### Calculation 5: Retry Budgets (Preventing Self-Inflicted DDoS)
Instead of a fixed retry count per request, enforce a **global retry budget** per client instance (e.g., Envoy / Finagle pattern):
* **Formula:** Allow retries only if total retries are $< 10\% - 20\%$ of total outgoing requests over a rolling $10\text{s}$ window, plus a minimum allowance (e.g., $3\text{ retries/sec}$) for low-traffic periods.
* **Math:** At $1,000\text{ RPS}$, max retries allowed $= 100\text{ RPS}$. Even during a $100\%$ downstream outage, traffic amplification is capped at **$1.1\times$** instead of **$4\times$**.

---

## 4. Critical Design Choices, Pros & Cons

### Choice 1: Where should retries live?
| Option | Description | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Application SDK / Library** | Built into client code (e.g., Resilience4j, Polly, AWS SDK). | Full business context; knows which payloads are idempotent; custom error parsing. | Must be implemented/maintained across every language (Java, Go, Python); inconsistent configs. |
| **Service Mesh / Sidecar** | Handled out-of-process by Envoy / Linkerd proxy. | Language-agnostic; centralized observability; easy dynamic config updates. | Lacks domain context (doesn't know if a `POST` is safe to retry unless hinted via headers); adds ~$1\text{ms}$ hop latency. |
| **API Gateway / Edge** | Retries happen only at the ingress layer. | Zero internal retry amplification ($1\times$ internal traffic). | Cannot recover from transient failures deep inside internal microservice hops. |

**Interview Answer:** *"Use a hybrid approach: enforce strict timeouts and deadline propagation via a **Service Mesh (Envoy)** across all hops, implement **Retry Budgets** at the immediate caller level for idempotent reads (`GET`), and rely on **asynchronous queues (Kafka/SQS)** with Dead Letter Queues (DLQs) for non-idempotent writes."*

---

### Choice 2: Synchronous Retries vs. Asynchronous Queue Retries
| Dimension | Synchronous Retries (HTTP/gRPC) | Asynchronous Retries (Message Broker + DLQ) |
| :--- | :--- | :--- |
| **Use Case** | User-facing reads, low-latency checkout validation. | Webhook delivery, email sending, ledger settlement, video transcoding. |
| **Backoff Window** | Milliseconds to a few seconds ($50\text{ms} - 2\text{s}$). | Seconds to hours/days ($1\text{m}, 5\text{m}, 1\text{h}, 24\text{h}$). |
| **Pros** | Immediate feedback to user; simple stateless flow. | Decouples producers/consumers; absorbs massive traffic spikes; survives multi-hour outages. |
| **Cons** | Holds open connections/threads; bounded by user patience (~2-3s). | Eventual consistency; requires broker infra, consumer offset management, and DLQ tooling. |

---

### Choice 3: Which Jitter Algorithm to Choose?
* **Pure Exponential Backoff:**
    * *Pros:* Deterministic, easy to debug.
    * *Cons:* Causes synchronized retry waves (thundering herd). **Never use in production.**
* **Full Jitter:**
    * *Pros:* Minimizes total server load and collisions during high contention.
    * *Cons:* Can occasionally pick a very small sleep (e.g., $2\text{ms}$), retrying almost immediately.
* **Equal Jitter:**
    * *Pros:* Guarantees a minimum cooling-off period ($\ge \text{base}/2$).
    * *Cons:* Slightly higher collision probability than Full Jitter.

**Interview Answer:** *"Default to **Full Jitter** for high-concurrency distributed clients (proven by AWS benchmarks to require the fewest total attempts to clear contention), or **Equal Jitter** when the downstream dependency strictly needs a guaranteed minimum recovery window."*

---

### Choice 4: Fail-Fast (Circuit Breaker) vs. Keep Retrying
| Pattern | Mechanism | When to Choose |
| :--- | :--- | :--- |
| **Retries + Backoff** | Actively re-attempts failed requests. | Error rate is low/sporadic ($< 5\%$), caused by transient network drops or single-node GC pauses. |
| **Circuit Breaker** | Trips **OPEN** after $X\%$ failures in $Y$ seconds; rejects calls immediately for a cool-down period, then tests with **HALF-OPEN** probes. | Sustained outage ($> 50\%$ error rate) or severe brownout. Protects upstream threads and gives downstream DB time to recover. |

---

## 5. Throttling, Load Shedding & Resiliency Integration

Retries and throttling are two sides of the same coin:

1. **Server-Side Rate Limiting & Load Shedding:**
    * When a server's CPU $> 85\%$ or queue depth exceeds threshold, it should **shed load** immediately by returning `HTTP 429 Too Many Requests` or `HTTP 503 Service Unavailable` **with a `Retry-After` header** (e.g., `Retry-After: 5`).
    * **Client Behavior:** When receiving `Retry-After`, the client **must override** its local exponential backoff calculation and wait at least the server-specified duration.
2. **Adaptive Client-Side Throttling (Google SRE Pattern):**
    * Each client tracks `requests` (total attempted) and `accepts` (successful responses) over the last 2 minutes.
    * When `requests > K * accepts` (typically $K = 2$), the client locally drops excess requests with probability:
      $$P(\text{drop}) = \max\left(0, \frac{\text{requests} - K \cdot \text{accepts}}{\text{requests} + 1}\right)$$
    * This stops retries *before* they even hit the network when the server is visibly drowning.
3. **Hedged Requests (Tail-Latency Optimization):**
    * For critical, idempotent reads where P99 latency matters more than compute cost: if a request hasn't returned by its **P95 latency** (e.g., $40\text{ms}$), fire a duplicate ("hedged") request to another replica and take whichever finishes first, canceling the slower one.
    * *Trade-off:* Increases baseline traffic by ~5%, so combine with a strict retry/hedge budget.

---

## 6. Real-World Production Examples

### Example 1: Payment Processing (Stripe / Adyen Architecture)
* **Problem:** A user clicks "Pay $100." The payment gateway charges the card, but the network drops before returning `200 OK`.
* **Solution:**
    * Client generates a UUIDv4 **`Idempotency-Key`** before the first attempt and sends it in the HTTP header.
    * Client uses a **$10\text{s}$ timeout** (banking rails are slow) and retries up to 3 times on network timeouts or `502/503/504` using **Exponential Backoff + Full Jitter**.
    * Server stores the `Idempotency-Key` in an ACID database / Redis with atomic locking. On retry, it returns the cached `200 OK` receipt without re-charging the card.

### Example 2: Amazon DynamoDB / AWS SDKs
* **Problem:** Partition hot-spotting causes `ProvisionedThroughputExceededException` (`400` or `503` throttling).
* **Solution:**
    * AWS SDKs implement **Standard / Adaptive Retry Modes**.
    * Uses **Token Bucket** rate limiting on the client side: successful calls replenish tokens; failed calls deduct tokens. When tokens hit zero, retries are throttled locally so clients don't overwhelm a hot DynamoDB shard.
    * Uses **Full Jitter** capped at $20\text{s}$.

### Example 3: Uber / Lyft Microservice Mesh (Envoy + Deadline Propagation)
* **Problem:** Requesting a ride fans out to 15+ microservices (Pricing, ETA, Dispatch, Fraud, User Profile). One slow service used to cause cascading timeouts across the entire datacenter.
* **Solution:**
    * **gRPC Deadline Propagation:** The mobile app sets a $3\text{s}$ deadline. Each hop subtracts elapsed time. If ETA takes $2.8\text{s}$, Dispatch sees only $200\text{ms}$ left and skips non-critical enrichment calls.
    * **Envoy Retry Budgets:** Retries are capped at $10\%$ of upstream RPS, preventing retry storms during regional failovers.

---

## 7. Quick System Design Interview Checklist

When asked about resiliency in an interview, walk through these 6 steps:
1. **Classify Failure Modes:** Distinguish non-retryable client errors (`400`, `401`, `403`, `404`) from retryable transient errors (`408`, `429`, `502`, `503`, `504`, network reset).
2. **Guarantee Idempotency:** Mention `Idempotency-Key` headers and deduplication tables before proposing retries on writes.
3. **Define Tiered Timeouts:** Set connection timeout ($100\text{ms}$) separate from read timeout ($\text{P99} + \text{buffer}$), and enforce **Deadline Propagation** across service hops.
4. **Add Backoff + Jitter:** Specify **Exponential Backoff with Full Jitter** and a hard `max_cap` to eliminate thundering herds.
5. **Prevent Retry Storms:** Introduce **Retry Budgets** ($10\%$ cap) and **Circuit Breakers** to prevent cascading failures.
6. **Respect Backpressure:** Honor `429` + `Retry-After` headers and offload long-running retries to **Durable Queues + DLQs**.