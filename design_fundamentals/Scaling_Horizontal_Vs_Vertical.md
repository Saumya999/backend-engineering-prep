#### Problem Statement 
Your e-commerce backend is experiencing increased traffic.

Initially, your Spring Boot application runs on a single server.
- Normal traffic: 500 requests/second.
- Peak traffic: 8,000 requests/second.
- Database: PostgreSQL.
- Average API response time: 120 ms.
- Peak response time: 3 seconds.
- CPU utilization during peak: 95%.
  The business expects traffic to increase by 5x over the next 12 months.

Questions to investigate:
1. Why is the existing architecture struggling?
2. Should you increase the server capacity or introduce multiple application instances?
3. What happens to user sessions when requests reach different instances?
4. What happens if one application instance crashes?
5. Will adding more application instances solve the database bottleneck?
6. How do you estimate the infrastructure required for 40,000 RPS?

   Bottlenecks to identify
- CPU and memory saturation.
- Thread pool exhaustion.
- Database connection limits.
- Session management.
- Uneven request distribution.
- Single point of failure.

  Real-world associations
  Netflix, Amazon, Uber and high-volume payment platforms.

Trade-offs to evaluate
- Infrastructure cost.
- Operational complexity.
- Availability.
- Scalability.
- Data consistency.
- Network overhead.

  Numerical considerations
- 500 → 8,000 → 40,000 RPS.
- Average vs peak traffic.
- Server throughput.
- CPU utilization.
- Concurrent requests.
- Database connection capacity.

-----------------------------------------------------------------------------------
Solution Discussion
-----------------------------------------------------------------------------------
-----------------------------------------------------------------------------------

# HLD Topic 1: Scaling a Spring Boot E-commerce Backend — From 500 to 40,000 RPS

**Level:** Senior Backend Engineer (8–12 Years Experience)  
**Domain:** E-commerce / Distributed Systems  
**Technology:** Java, Spring Boot, PostgreSQL, Redis, Kafka  
**Primary Concepts:** Vertical Scaling, Horizontal Scaling, Load Balancing, Stateless Architecture, Database Scaling, Capacity Planning

---

# 1. Problem Statement

Your e-commerce backend is experiencing increased traffic.

Initially, your Spring Boot application runs on a single server.

### Existing infrastructure

| Metric | Value |
|---|---:|
| Normal traffic | 500 RPS |
| Peak traffic | 8,000 RPS |
| Database | PostgreSQL |
| Average API response time | 120 ms |
| Peak response time | 3 seconds |
| CPU utilization during peak | 95% |

The business expects traffic to increase by 5x over the next 12 months.

Therefore:

**Future peak traffic = 8,000 × 5 = 40,000 RPS**

### Questions to investigate

1. Why is the existing architecture struggling?
2. Should we increase server capacity or introduce multiple application instances?
3. What happens to user sessions when requests reach different instances?
4. What happens if one application instance crashes?
5. Will adding more application instances solve the database bottleneck?
6. How do we estimate the infrastructure required for 40,000 RPS?

---

# 2. Understand the Existing Architecture

Initially, the architecture looks like this:

```text
                CUSTOMERS
                    |
                    |
             500 - 8,000 RPS
                    |
                    |
                    v
          +-------------------+
          |                   |
          |  Spring Boot App  |
          |                   |
          |   Single Server   |
          |                   |
          +-------------------+
                    |
                    |
                    v
          +-------------------+
          |                   |
          |    PostgreSQL     |
          |                   |
          +-------------------+
```

The application server handles all incoming requests.

It is responsible for:

- Request processing.
- Authentication and authorization.
- Business logic.
- Database communication.
- JSON serialization/deserialization.
- External service communication.
- Logging and monitoring.

The PostgreSQL database handles persistent application data.

## 2.1 What do the existing numbers tell us?

### Traffic increases 16 times during peak

```text
Normal traffic = 500 RPS
Peak traffic   = 8,000 RPS

Peak / Normal = 8,000 / 500 = 16
```

The infrastructure experiences significant traffic variation.

### Peak latency is 25 times average latency

```text
Average response time = 120 ms
Peak response time    = 3,000 ms

3,000 / 120 = 25
```

This indicates substantial performance degradation during peak traffic.

Possible reasons:

- CPU saturation.
- Thread pool exhaustion.
- Database connection pool exhaustion.
- Slow SQL queries.
- Lock contention.
- Garbage collection overhead.
- Network delays.
- Request queueing.

### CPU utilization is already 95%

At 95% CPU utilization, the application server has very little spare processing capacity.

An additional increase in traffic can cause disproportionate increases in response time because requests start waiting for available CPU resources.

**Important concept: As resource utilization approaches 100%, queueing delay can increase dramatically.**

---

# 3. Why Is the Existing Architecture Struggling?

We need to investigate the bottlenecks individually.

## 3.1 CPU Saturation

Assume the application server has:

- 8 vCPUs.
- 32 GB RAM.
- JVM heap of 12 GB.
- CPU utilization of 40% during normal traffic.
- CPU utilization of 95% during peak traffic.

At peak traffic, the application performs several CPU-intensive operations:

1. JSON serialization/deserialization.
2. Business rule execution.
3. Product pricing calculations.
4. Discount calculations.
5. Authentication and authorization.
6. Encryption and hashing.
7. Object creation.
8. Garbage collection.
9. Logging and metrics collection.

Consider an e-commerce checkout request:

```text
POST /api/v1/orders

1. Validate customer
2. Fetch cart
3. Validate inventory
4. Calculate discount
5. Calculate tax
6. Calculate final price
7. Create order
8. Initiate payment
9. Return response
```

Every operation consumes CPU, memory, database resources or network resources.

At 8,000 RPS, even a small amount of CPU processing per request becomes significant.

### CPU capacity calculation

Assume each request consumes 2 milliseconds of CPU time.

Formula:

```text
Required CPU cores = RPS × CPU time per request
```

Calculation:

```text
= 8,000 × 0.002
= 16 CPU cores
```

The workload requires approximately 16 fully utilized CPU cores.

However, we do not want to operate at 100% CPU utilization.

Assume the desired utilization is 65%.

```text
Required CPU cores = 16 / 0.65

                   = 24.62
```

Therefore, approximately 25 vCPUs are required.

**Important:** This is an illustrative calculation. Actual CPU cost per request must be measured through load testing.

## 3.2 Thread Pool Exhaustion

Spring Boot applications commonly use embedded Tomcat.

Example configuration:

```properties
server.tomcat.threads.max=200
server.tomcat.threads.min-spare=20
```

This means the application can have up to 200 request-processing threads.

Now imagine 8,000 requests arriving every second.

Does this mean we need 8,000 threads?

No.

Most requests spend some time waiting for external resources:

- PostgreSQL queries.
- Redis calls.
- Payment gateway responses.
- Other microservices.
- Network I/O.

In a blocking application, a request-processing thread may remain occupied while waiting for an external operation.

### Understand Little's Law

Little's Law:

```text
L = λ × W
```

Where:

- L = Average number of concurrent requests.
- λ = Arrival rate (requests per second).
- W = Average time spent in the system (seconds).

Given:

```text
RPS = 8,000
Average latency = 120 ms = 0.12 seconds
```

Calculation:

```text
L = 8,000 × 0.12

  = 960 concurrent requests
```

Therefore, approximately 960 requests are simultaneously in the system at steady state.

If every request requires a blocking Tomcat thread, a 200-thread pool cannot process this concurrency without queueing.

However, concurrency and thread count are not the same thing.

Asynchronous I/O, non-blocking clients and virtual threads change this relationship.

### Important interview point

Increasing Tomcat threads blindly is not a solution.

More threads can cause:

- Increased memory consumption.
- Context switching overhead.
- More concurrent database requests.
- Increased pressure on downstream services.

Thread pool sizing must be coordinated with downstream resource capacity.

## 3.3 Database Connection Limits

Suppose the application uses HikariCP.

Example:

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 100
      minimum-idle: 20
```

The application can have up to 100 active database connections.

Assume:

- Incoming traffic = 8,000 RPS.
- 60% of requests access PostgreSQL.
- Average database connection holding time = 20 ms.

Database request rate:

```text
DB RPS = 8,000 × 0.60

       = 4,800 RPS
```

Average active database connections:

```text
Connections = DB RPS × Connection holding time

            = 4,800 × 0.020

            = 96
```

Approximately 96 connections are needed on average.

The application is already close to the configured connection pool limit of 100.

### What happens if we introduce five application instances?

Assume each instance has a connection pool of 100.

```text
Total maximum connections = 5 × 100

                          = 500 connections
```

The application layer might scale successfully, but PostgreSQL may not efficiently handle 500 concurrent connections.

**Important distinction: Application scalability does not automatically imply database scalability.**

## 3.4 Memory Pressure and Garbage Collection

Assume:

```text
JVM Heap = 12 GB
```

At peak traffic:

- More concurrent requests create more objects.
- JSON parsing creates temporary objects.
- ORM entities occupy heap memory.
- Query results consume memory.
- Request and response objects accumulate.
- Caches consume memory.

This can increase garbage collection frequency.

Potential symptoms:

- Increasing GC pause duration.
- Increasing allocation rate.
- Old-generation memory pressure.
- Frequent Full GC.
- Increased response latency.

Increasing JVM heap is not always the correct solution because larger heaps can also increase the duration of certain garbage collection operations.

Monitor GC behavior before changing heap configuration.

## 3.5 Uneven Request Distribution

Suppose we introduce three application instances.

Ideally, traffic should be distributed approximately equally.

```text
                 LOAD BALANCER
                       |
              +--------+--------+
              |        |        |
              v        v        v
           APP 1     APP 2     APP 3
           2667      2667      2666
           RPS       RPS       RPS
```

However, actual traffic may look like this:

| Instance | Traffic |
|---|---:|
| Instance 1 | 5,000 RPS |
| Instance 2 | 2,000 RPS |
| Instance 3 | 1,000 RPS |

Possible reasons:

- Long-lived connections.
- Sticky sessions.
- Unequal request processing times.
- Poor load-balancing algorithm.
- Unequal instance capacity.

A load balancer should consider health and, where appropriate, active load.

## 3.6 Single Point of Failure

The current architecture has one application server.

What happens if:

- JVM crashes?
- Server becomes unavailable?
- Deployment fails?
- Operating system crashes?
- Network interface fails?

The entire application becomes unavailable.

This is called a **Single Point of Failure (SPOF)**.

Even if PostgreSQL remains healthy, users cannot access the application.

---

# 4. Vertical Scaling vs Horizontal Scaling

This is one of the most important architectural decisions.

## 4.1 Vertical Scaling (Scale Up)

Increase the capacity of the existing server.

Before:

```text
+-----------------------+
| Spring Boot Server    |
|                       |
| 8 vCPU                |
| 32 GB RAM             |
+-----------------------+
```

After:

```text
+-----------------------+
| Spring Boot Server    |
|                       |
| 32 vCPU               |
| 128 GB RAM            |
+-----------------------+
```

### Advantages

- Simple deployment.
- No distributed session management required.
- No inter-instance communication.
- Less operational complexity.
- Easier initial troubleshooting.

### Disadvantages

- Hardware has an upper limit.
- Larger servers can be expensive.
- One server remains a single point of failure.
- Scaling requires provisioning or resizing.
- A single JVM can still become a bottleneck.

## 4.2 Horizontal Scaling (Scale Out)

Instead of increasing the size of one server, add more application instances.

```text
                  CUSTOMERS
                      |
                      v
              +---------------+
              | Load Balancer |
              +---------------+
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      +-------+   +-------+   +-------+
      | App 1 |   | App 2 |   | App 3 |
      +-------+   +-------+   +-------+
          |           |           |
          +-----------+-----------+
                      |
                      v
              +---------------+
              |  PostgreSQL   |
              +---------------+
```

### Advantages

- Increased aggregate processing capacity.
- Improved availability.
- Easier incremental scaling.
- Instances can be replaced independently.
- Supports autoscaling.

### Disadvantages

- Session management becomes more complicated.
- Distributed caching may be required.
- More network communication.
- Load balancing is required.
- Database contention may increase.
- Deployment and monitoring become more complex.

## 4.3 Which approach should we choose?

For an e-commerce backend, I would choose a combination:

1. Initially scale vertically enough to remove immediate CPU pressure.
2. Introduce multiple stateless Spring Boot instances.
3. Put a highly available load balancer in front.
4. Scale instances based on measured traffic and resource utilization.
5. Scale PostgreSQL independently.

**Architectural principle: Use horizontal scaling as the primary long-term application scaling strategy, with vertical scaling as a supporting strategy.**

---

# 5. What Happens to User Sessions When Requests Reach Different Instances?

This is where many engineers discover that their supposedly scalable application is not actually stateless.

Imagine the following situation.

A customer logs in.

Request 1 reaches Instance 1.

```text
POST /login

Instance 1:

sessionId = ABC123
userId = USER101
```

The application stores the session in local memory.

Now the customer requests their shopping cart.

Request 2 reaches Instance 2.

```text
GET /cart

Instance 2:

sessionId = ABC123

But Instance 2 does not know ABC123.
```

Why?

Because Instance 1 and Instance 2 have different JVM heaps.

Local session memory is not automatically shared between application instances.

There are three common approaches.

## 5.1 Approach 1: Sticky Sessions

Configure the load balancer to route a particular user's requests to the same instance.

```text
                  LOAD BALANCER
                       |
              +--------+--------+
              |                 |
              v                 v
          +---------+       +---------+
          | App 1   |       | App 2   |
          |         |       |         |
          | USER101 |       | Other   |
          |         |       | Users   |
          +---------+       +---------+
```

Subsequent requests from USER101 are routed to Instance 1.

### Advantages

- Simple implementation.
- No external session store.
- Minimal session lookup overhead.

### Disadvantages

- Instance 1 crashing can lose the session.
- Traffic distribution may become uneven.
- Scaling and deployment become more complicated.
- User requests become dependent on a particular instance.

Sticky sessions improve routing affinity, not application fault tolerance.

## 5.2 Approach 2: Centralized Session Storage Using Redis

Instead of storing sessions in local JVM memory, store them in Redis.

```text
                  CUSTOMERS
                      |
                      v
              +---------------+
              | Load Balancer |
              +---------------+
                      |
               +------+------+
               |             |
               v             v
           +-------+     +-------+
           | App 1 |     | App 2 |
           +-------+     +-------+
               |             |
               +------+------+
                      |
                      v
                +----------+
                |  Redis   |
                | Sessions |
                +----------+
```

Now:

1. Customer logs in through Instance 1.
2. Instance 1 stores the session in Redis.
3. Customer's next request reaches Instance 2.
4. Instance 2 retrieves the session from Redis.
5. The customer remains authenticated.

In Spring Boot, use Spring Session with Redis.

Maven dependency:

```xml
<dependency>
    <groupId>org.springframework.session</groupId>
    <artifactId>spring-session-data-redis</artifactId>
</dependency>
```

### Advantages

- Sessions shared across instances.
- Instance failures do not automatically destroy sessions.
- Horizontal scaling becomes easier.

### Disadvantages

- Redis becomes an additional infrastructure dependency.
- Network latency for session access.
- Redis availability and capacity need consideration.
- Session expiration and serialization need careful management.

Redis itself must be deployed with suitable high availability and persistence policies.

## 5.3 Approach 3: Stateless Authentication Using JWT

For many modern e-commerce APIs, stateless authentication is a good option.

The login service generates a signed JWT.

Example:

```json
{
  "sub": "USER101",
  "roles": ["CUSTOMER"],
  "iat": 1796200000,
  "exp": 1796203600
}
```

The client sends:

```http
GET /api/v1/cart

Authorization: Bearer <JWT>
```

Any application instance can validate the token using the appropriate signing key or public key.

There is no need to fetch an application session from local JVM memory.

### Advantages

- Easier horizontal scaling.
- No session lookup for normal JWT validation.
- No sticky sessions required.
- Reduced dependence on a central session store.

### Disadvantages

- Revocation is more difficult.
- Token expiration and refresh need design.
- JWT size increases network traffic.
- Signing key rotation needs planning.

### Recommendation

Use short-lived access tokens and a carefully designed refresh-token mechanism.

For immediate logout, refresh-token revocation or a distributed denylist may be needed.

Important: JWT does not eliminate application state entirely.

Shopping carts, orders, inventory and payment state must still be stored in appropriate shared systems.

---

# 6. What Happens If One Application Instance Crashes?

Assume we have three Spring Boot instances:

- Instance 1.
- Instance 2.
- Instance 3.

Each instance can handle 3,000 RPS at the target latency and utilization.

Total theoretical capacity:

```text
3 × 3,000 = 9,000 RPS
```

Now Instance 2 crashes.

The load balancer detects that Instance 2 is unhealthy and stops sending it new requests.

### Before failure

```text
             LOAD BALANCER
                   |
          +--------+--------+
          |        |        |
          v        v        v
        APP 1    APP 2    APP 3
        Healthy  Healthy  Healthy
```

### After failure

```text
             LOAD BALANCER
                   |
          +--------+--------+
          |        |        |
          v        X        v
        APP 1    APP 2    APP 3
        Healthy  Failed   Healthy
```

New traffic is routed to healthy instances.

## 6.1 Health Checks

The load balancer periodically checks application health.

Example:

```http
GET /actuator/health
```

Spring Boot Actuator provides health endpoints.

Distinguish between:

### Liveness

Is the application process functioning?

### Readiness

Is the instance ready to accept traffic?

An application can be alive but not ready because it cannot connect to a critical dependency.

Avoid making every optional dependency failure a reason to remove an instance from service.

Otherwise, a temporary Redis or third-party service problem could remove every application instance.

## 6.2 In-flight Requests

When an instance crashes:

- Requests currently executing may fail.
- Requests waiting in its queue may be lost.
- Clients may receive connection errors or timeouts.

The load balancer cannot guarantee that an already executing request will be completed by another instance.

## 6.3 Retry Mechanism

The client or gateway may retry failed requests.

But there is an important payment-related problem.

Consider:

```text
Customer submits payment
        |
        v
Instance 2 processes payment
        |
        v
Payment gateway successfully charges customer
        |
        v
Instance 2 crashes before responding
        |
        v
Client retries
        |
        v
Payment may be charged again
```

This is why payment and order creation APIs need idempotency keys.

Example:

```http
POST /api/v1/payments

Idempotency-Key: ORDER-12345-PAYMENT-01
```

The backend stores the result against the idempotency key and returns the existing result for duplicate requests.

This is particularly important for high-volume payment platforms.

## 6.4 Capacity After Failure

If each server handles 3,000 RPS:

| Condition | Available capacity |
|---|---:|
| 3 healthy instances | 9,000 RPS |
| 2 healthy instances | 6,000 RPS |
| 1 healthy instance | 3,000 RPS |

If traffic remains 8,000 RPS after one instance crashes, the remaining instances will be overloaded.

Therefore, simply having multiple instances does not guarantee fault tolerance at the required traffic level.

You must provision sufficient spare capacity.

This is called **N+1 capacity planning**.

---

# 7. Will Adding More Application Instances Solve the Database Bottleneck?

No.

This is one of the most important lessons in distributed system design.

Consider:

```text
              LOAD BALANCER
                    |
           +--------+--------+
           |        |        |
           v        v        v
         APP 1    APP 2    APP 3
           |        |        |
           +--------+--------+
                    |
                    v
              +-----------+
              | PostgreSQL|
              +-----------+
```

Suppose:

- 8,000 application RPS.
- 60% of requests access PostgreSQL.
- Average connection holding time = 20 ms.

Database request rate:

```text
8,000 × 0.60 = 4,800 RPS
```

Average active database connections:

```text
4,800 × 0.020 = 96
```

Now scale application instances from 3 to 10.

Does PostgreSQL automatically become 3 times faster?

No.

You have potentially increased the number of concurrent database requests, but the database still has the same CPU, memory, storage and locking constraints.

Additional application instances can make the database bottleneck worse.

## 7.1 Strategy A: Connection Pooling

Use HikariCP to control database connections.

The goal is not to maximize connection count.

The goal is to find the number of connections PostgreSQL can process efficiently.

For larger deployments, PgBouncer can provide connection pooling, particularly transaction pooling where application behavior and transaction requirements permit it.

## 7.2 Strategy B: Caching with Redis

Suppose 50% of database reads are product catalog reads.

Instead of hitting PostgreSQL for every request:

```text
GET /products/123

1. Check Redis.
2. If cache hit, return product.
3. If cache miss, query PostgreSQL.
4. Store result in Redis.
5. Return response.
```

Assume:

- Database requests = 4,800 RPS.
- 70% are cacheable reads.
- Cache hit ratio = 90%.

Database request reduction:

```text
4,800 × 0.70 × 0.90

= 3,024 RPS
```

Remaining database request rate:

```text
4,800 - 3,024

= 1,776 RPS
```

This is a substantial reduction.

### What should we cache?

| Data | Caching strategy |
|---|---|
| Product details | Cache aggressively |
| Product categories | Cache aggressively |
| Product image metadata | Cache |
| Inventory availability | Short TTL / controlled invalidation |
| Shopping cart | Carefully manage consistency |
| Payment status | Database/source of truth |
| Order details | Controlled caching |

Do not blindly cache everything.

Inventory and payment information require particular attention to consistency.

## 7.3 Strategy C: Read Replicas

PostgreSQL supports streaming replication.

You can separate read and write workloads.

```text
             SPRING BOOT APPS
                     |
              +------+------+
              |             |
              v             v
         WRITE TRAFFIC  READ TRAFFIC
              |             |
              v             v
       +-------------+  +-------------+
       | PostgreSQL  |  | Read Replica|
       | Primary     |  |             |
       +-------------+  +-------------+
              |
              |
              +------ Replication ----->
```

Example routing:

| Operation | Database |
|---|---|
| Product catalog queries | Read replica |
| Product category queries | Read replica |
| Order creation | Primary |
| Payment status updates | Primary |
| Inventory deduction | Primary or carefully designed transactional inventory service |

### Important trade-off: Replication Lag

PostgreSQL replicas are generally eventually consistent with the primary.

Suppose a customer places an order, then immediately requests the order status.

If the read is routed to a replica that has not received the latest transaction, the customer might see stale information.

Possible solutions:

- Read-your-writes routing to primary.
- Wait for replication position/LSN when required.
- Keep critical reads on primary.
- Design the user experience to tolerate eventual consistency where appropriate.

## 7.4 Strategy D: Database Query Optimization

Before adding expensive infrastructure, investigate:

- Missing indexes.
- Sequential scans.
- N+1 queries.
- Slow joins.
- Lock contention.
- Long-running transactions.
- Excessive ORM fetching.
- Inefficient pagination.

Use:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM products
WHERE category_id = 10;
```

to understand query execution.

### Example: N+1 Query Problem

Suppose a product listing endpoint fetches 100 products and then executes one additional query per product.

Instead of:

```text
1 query to fetch products
```

You execute:

```text
1 query to fetch products
+
100 queries to fetch related data

= 101 database queries
```

Reducing database work can be more effective than adding servers.

---

# 8. How Do We Estimate Infrastructure Required for 40,000 RPS?

Now let's perform actual capacity planning.

This is the most important numerical exercise in this topic.

## 8.1 Step 1: Establish Target Traffic

Current:

```text
Normal traffic = 500 RPS
Peak traffic   = 8,000 RPS
```

Expected 5x growth:

```text
8,000 × 5 = 40,000 RPS
```

Our target is 40,000 peak RPS.

Assumption: We want to sustain 40,000 RPS even if one application instance fails.

## 8.2 Step 2: Calculate Application CPU Requirements

Assume load testing establishes that each request consumes 2 ms of CPU time.

Formula:

```text
CPU Demand = RPS × CPU Time Per Request
```

Calculation:

```text
40,000 × 0.002

= 80 CPU cores
```

The workload requires 80 fully utilized CPU cores.

But we do not want to operate at 100% CPU.

Let's target 65%.

```text
Required CPU = 80 / 0.65

             = 123.08
```

Therefore, approximately 124 vCPUs are needed.

## 8.3 Step 3: Determine Application Instance Count

Assume each application instance has:

- 8 vCPUs.
- 16 GB RAM.

At 65% CPU utilization:

```text
Usable CPU per instance = 8 × 0.65

                        = 5.2 cores
```

Estimated throughput per instance:

```text
Throughput = 5.2 / 0.002

           = 2,600 RPS
```

Required instances:

```text
N = 40,000 / 2,600

  = 15.38
```

Therefore, we need at least 16 instances.

But we also want to survive one instance failure.

```text
N = 16 + 1

  = 17 instances
```

**Preliminary estimate: 17 application instances.**

This is an illustrative CPU-based estimate, not a production guarantee.

## 8.4 Step 4: Calculate Concurrent Requests

Assume average response time remains 120 ms at target load.

Using Little's Law:

```text
Concurrent Requests = RPS × Latency
```

Calculation:

```text
40,000 × 0.12

= 4,800
```

Therefore, approximately 4,800 requests are concurrently in the system.

If peak latency becomes 3 seconds:

```text
40,000 × 3

= 120,000 concurrent requests
```

That would indicate substantial queueing or resource saturation if 3 seconds were the sustained average latency.

It is not a healthy scaling outcome.

## 8.5 Step 5: Estimate Database Requirements

Assume:

- 40,000 application RPS.
- 60% of requests access PostgreSQL.
- Average connection holding time = 20 ms.

Database RPS:

```text
40,000 × 0.60

= 24,000 RPS
```

Estimated average active database connections:

```text
24,000 × 0.020

= 480 connections
```

This does not mean we should configure a 480-connection pool.

Instead, investigate:

- How much database CPU does each query consume?
- How many queries are reads versus writes?
- What is the database's sustainable throughput?
- How much connection concurrency is optimal?
- Can we cache reads?
- Can we use read replicas?
- Can we partition or shard data if necessary?

Assume:

- 70% of database operations are reads.
- 30% are writes.

| Operation | RPS |
|---|---:|
| Reads | 16,800 |
| Writes | 7,200 |
| Total | 24,000 |

If 90% of reads are cache hits:

```text
Remaining DB Reads = 16,800 × 0.10

                   = 1,680 RPS
```

New database request rate:

```text
1,680 + 7,200

= 8,880 RPS
```

You have reduced the estimated database request rate from 24,000 to 8,880 RPS.

However, the 7,200 writes are still significant and require separate capacity analysis.

Also, not all database requests have equal cost.

A simple indexed lookup and a complex aggregation cannot be treated as equivalent units of work.

---

# 9. Proposed Architecture for 40,000 RPS

An illustrative architecture for the target could look like this:

```text
                CUSTOMERS
                    |
                    |
                40,000 RPS
                    |
                    v
          +---------------------+
          |                     |
          | Highly Available LB |
          |                     |
          +---------------------+
                    |
                    |
                    v
          +---------------------+
          |                     |
          | API Gateway         |
          |                     |
          +---------------------+
                    |
                    |
                    v
       +----------------------------+
       |                            |
       |     APPLICATION CLUSTER    |
       |                            |
       |  17 Spring Boot Instances  |
       |                            |
       |  Each: 8 vCPU / 16 GB RAM  |
       |                            |
       +----------------------------+
                    |
          +---------+---------+
          |         |         |
          v         v         v
       +------+ +------+ +----------+
       |Redis | |Kafka | |PostgreSQL|
       |Cache | |      | |          |
       +------+ +------+ +----------+
                              |
                       +------+------+
                       |             |
                       v             v
                   +--------+   +----------+
                   |Primary |   |Replicas  |
                   |DB      |   |          |
                   +--------+   +----------+
```

Additional infrastructure:

| Component | Responsibility |
|---|---|
| Load Balancer | Distribute requests |
| API Gateway | Authentication, throttling, routing |
| Spring Boot Cluster | Business logic |
| Redis | Caching and distributed sessions |
| Kafka | Asynchronous processing |
| PostgreSQL Primary | Transactional writes |
| PostgreSQL Replicas | Read scaling |
| CDN | Static assets and images |
| Object Storage | Product images and documents |
| Monitoring | CPU, memory, latency, errors |
| Distributed Tracing | Request flow across services |

---

# 10. Why Introduce Kafka?

Consider order placement.

A synchronous implementation might do:

```text
Place Order
    |
    v
Validate Cart
    |
    v
Validate Inventory
    |
    v
Create Order
    |
    v
Send Email
    |
    v
Generate Invoice
    |
    v
Update Analytics
    |
    v
Return Response
```

Some operations do not need to complete before returning the order response.

You could move suitable operations to asynchronous processing.

```text
                 Place Order
                      |
                      v
                Validate Cart
                      |
                      v
              Validate Inventory
                      |
                      v
                 Create Order
                      |
                      v
             Publish OrderCreated
                      |
                      v
                Return Response
                      |
                      v
                    Kafka
                      |
             +--------+--------+
             |        |        |
             v        v        v
          Email    Invoice  Analytics
          Service  Service  Service
```

This reduces synchronous request work and decouples downstream processing.

However, Kafka does not magically increase PostgreSQL transaction capacity.

It introduces:

- Eventual consistency.
- Duplicate delivery handling.
- Retries.
- Consumer lag.
- Dead-letter handling.
- Event ordering considerations.

For payment and inventory operations, preserve transactional correctness and explicitly define which operations must complete before confirming an order.

---

# 11. How Would You Validate the Architecture?

As a senior backend engineer, never finalize capacity planning using theoretical calculations alone.

I would follow this process.

| Test | Objective |
|---|---|
| Load Test | Determine normal throughput |
| Stress Test | Identify breaking point |
| Spike Test | Test sudden traffic increases |
| Soak Test | Detect memory leaks and resource degradation |
| Failover Test | Validate instance failure handling |
| Database Load Test | Find database throughput limits |

Gradually increase traffic:

```text
500 RPS
   |
   v
8,000 RPS
   |
   v
10,000 RPS
   |
   v
20,000 RPS
   |
   v
30,000 RPS
   |
   v
40,000 RPS
```

At every stage, observe:

- CPU utilization.
- JVM heap usage.
- GC pause duration.
- Tomcat active threads.
- Request queue size.
- HikariCP active connections.
- HikariCP pending connections.
- PostgreSQL CPU and IOPS.
- Query latency.
- Redis hit ratio.
- Kafka consumer lag.
- P50 latency.
- P95 latency.
- P99 latency.
- HTTP 5xx and timeout rates.

## 11.1 Why P95 and P99 Latency Matter

Average response time alone does not tell us whether the application performs well for most users.

Illustrative latency distribution:

| Metric | Response Time |
|---|---:|
| P50 | 60 ms |
| P95 | 250 ms |
| P99 | 800 ms |
| P99.9 | 2,000 ms |

P99 means 99% of requests complete within the specified time and 1% take longer.

Averages can hide severe tail latency.

For high-volume e-commerce systems, monitor tail latency carefully.

---

# 12. Final Architectural Trade-offs

| Dimension | Vertical Scaling | Horizontal Scaling |
|---|---|---|
| Infrastructure Cost | Higher-end machines | Multiple machines |
| Scalability | Hardware-limited | More flexible |
| Availability | Single server risk | Better with redundancy |
| Complexity | Lower | Higher |
| Session Handling | Simple locally | Shared state or stateless authentication |
| Failure Handling | Limited | Instance replacement/failover |
| Load Distribution | Not applicable | Requires load balancing |
| Database Pressure | Same shared DB | Can increase significantly |

## Real-world Associations

These companies provide useful architectural examples:

- Netflix: Large-scale distributed services, resilience and independent service scaling.
- Amazon: High-volume commerce, caching, inventory and distributed transactional workflows.
- Uber: High-throughput distributed systems, location processing and event-driven architectures.
- High-volume payment platforms: Idempotency, transaction consistency, availability and controlled retries.

---

# 13. Senior Engineer Interview: What Should Your Final Answer Sound Like?

If an interviewer asks:

"Your Spring Boot application is handling 8,000 RPS today. The business expects 40,000 RPS next year. What would you do?"

A strong answer:

> First, I would identify the current bottleneck instead of immediately adding servers. I would profile CPU consumption, JVM garbage collection, thread pool utilization, database connection pool saturation and query latency.
>
> I would introduce horizontal application scaling behind a highly available load balancer, ensuring that application instances are stateless. I would use JWT or centralized session management through Redis rather than relying on local JVM sessions.
>
> I would also ensure instance health checks, graceful shutdown, idempotent APIs and sufficient N+1 capacity for instance failures.
>
> However, horizontal application scaling alone will not solve database bottlenecks. I would evaluate caching, connection pooling, query optimization, read replicas and database write throughput independently.
>
> Finally, I would establish capacity through load testing, using CPU cost per request, Little's Law, database query rates and P95/P99 latency to estimate infrastructure requirements.

---

# 14. Important Numbers to Remember

| Metric | Result |
|---|---:|
| Current normal traffic | 500 RPS |
| Current peak traffic | 8,000 RPS |
| Future target | 40,000 RPS |
| CPU demand at 40K RPS | 80 cores |
| CPU at 65% utilization | ~124 vCPUs |
| Application instance size | 8 vCPU / 16 GB |
| Estimated instances | 17 |
| Average concurrency at 120 ms | 4,800 |
| DB request rate before caching | 24,000 RPS |
| DB request rate after illustrative caching | 8,880 RPS |

**Important:** These infrastructure numbers are planning estimates based on assumed CPU cost, database access ratio and connection-holding time. They are not production sizing guarantees.

Actual infrastructure requirements must be established using representative load testing.

---

# 15. Knowledge Check — Senior Backend Engineer

Try answering these scenarios before moving to the next topic.

## Question 1

You increase Spring Boot instances from 3 to 10. PostgreSQL CPU reaches 98%.

What is the most appropriate next step?

A. Increase Tomcat threads.

B. Investigate query workload, caching and database capacity.

C. Increase every HikariCP pool to 200.

D. Add more application instances.

**Correct Answer: B**

Explanation: The database is now the bottleneck. More application instances or connections may worsen contention.

## Question 2

A user logs in through Instance 1 and the next request reaches Instance 2. Both instances use local HTTP sessions.

What happens?

A. Instance 2 automatically gets the session.

B. The session is unavailable unless shared or the request is routed to Instance 1.

C. PostgreSQL automatically restores the session.

D. JWT is automatically generated.

**Correct Answer: B**

Explanation: JVM-local sessions are not shared. Use Redis-backed sessions, stateless authentication or sticky sessions.

## Question 3

At 40,000 RPS and 120 ms average latency, what is average concurrency?

A. 480

B. 4,800

C. 40,000

D. 120,000

**Correct Answer: B**

Explanation:

```text
Little's Law:

40,000 × 0.12 = 4,800 concurrent requests
```

## Question 4

You have 16 instances, each sustaining 2,600 RPS at the desired utilization.

Can you sustain 40,000 RPS after one instance fails?

A. Yes, because 16 × 2,600 exceeds 40,000.

B. No, because 15 × 2,600 = 39,000.

C. Yes, because the load balancer redistributes traffic.

D. No, because horizontal scaling cannot handle failures.

**Correct Answer: B**

Explanation:

```text
15 × 2,600 = 39,000 RPS
```

You need 17 instances:

```text
16 × 2,600 = 41,600 RPS
```

After one instance fails, 16 instances remain.

---

# 16. Next Topic in the HLD Journey

## Load Balancer Deep Dive

We will investigate:

1. What is a Load Balancer?
2. Layer 4 vs Layer 7 Load Balancing.
3. Reverse Proxy vs Load Balancer.
4. Round Robin.
5. Weighted Round Robin.
6. Least Connections.
7. IP Hash.
8. Sticky Sessions.
9. Health Checks.
10. Connection Management.
11. TLS Termination.
12. High Availability of Load Balancers.
13. Load Balancing at 40,000 RPS.
14. Nginx vs HAProxy vs Cloud Load Balancers.
15. Load Balancer failure scenarios and trade-offs.

**Goal:** Be able to design and explain a production-grade load-balancing layer for a high-throughput Spring Boot distributed system.