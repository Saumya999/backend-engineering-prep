# 🛡️ Rate Limiter — Low-Level Design (LLD)


---

## 1. Problem Statement & Requirements

A **Rate Limiter** controls the rate of traffic sent or received by a network interface controller or application API. It prevents resource starvation caused by Denial of Service (DoS) attacks, ensures fair usage among tenants, and protects downstream microservices from cascading failures.

### Functional Requirements
1. **Limit Requests:** Allow or reject incoming requests based on configurable rules (e.g., `100 requests per minute` per `userId`, `IP`, or `API_KEY`).
2. **Multiple Algorithms:** Support interchangeable rate-limiting algorithms:
    - **Token Bucket** (handles bursts smoothly)
    - **Sliding Window Log** (strict accuracy, zero boundary spikes)
    - **Fixed Window Counter** (memory efficient)
3. **Rule Configuration:** Dynamically load/update rate-limiting rules per endpoint or client tier (Free, Pro, Enterprise).
4. **Informative Responses:** Return HTTP `429 Too Many Requests` along with metadata (`remainingTokens`, `retryAfterMs`).

### Non-Functional Requirements
1. **Low Latency:** Overhead per request must be sub-millisecond ($< 1\text{ ms}$).
2. **Thread Safety:** Must handle high concurrency without race conditions.
3. **Extensibility:** Adding a new algorithm (e.g., Leaky Bucket) or storage backend (e.g., Redis) must adhere to the **Open/Closed Principle**.

---

## 2. Core Design Choices & Trade-offs

| Design Choice | Decision | Rationale & Trade-off |
| :--- | :--- | :--- |
| **Time Measurement** | `System.nanoTime()` over `System.currentTimeMillis()` | `currentTimeMillis()` is subject to wall-clock drift (NTP updates). `nanoTime()` is monotonic and immune to clock jumps, preventing negative elapsed times. |
| **Concurrency Control** | Fine-grained locking (`ReentrantLock` per bucket/user) | Avoids a global lock bottleneck. Threads competing for *different* users never block each other. |
| **Storage Abstraction** | `RateLimiterStorage` interface (In-Memory & Distributed) | Decouples algorithm math from state persistence. Local `ConcurrentHashMap` gives $O(1)$ speed; Redis Lua scripts enable distributed consistency. |
| **Algorithm Selection** | Runtime pluggability per rule | Different endpoints require different behaviors (e.g., Login API uses Sliding Window for strict brute-force protection; Search API uses Token Bucket for burst tolerance). |

---

## 3. Design Patterns Used

1. **Strategy Pattern (`RateLimitingStrategy`)**: Encapsulates each rate-limiting algorithm (`TokenBucketStrategy`, `SlidingWindowLogStrategy`) behind a common interface, making them interchangeable at runtime.
2. **Factory Pattern (`RateLimiterFactory`)**: Centralizes object creation and wires the appropriate strategy and configuration based on `AlgorithmType`.
3. **Singleton Pattern (`RateLimiterService`)**: Ensures a single orchestrator manages rule registries and strategy instances across the application lifecycle.
4. **Builder Pattern (`RateLimitRule.Builder`)**: Provides a fluent, immutable API for constructing complex rules with optional defaults.
5. **Proxy / Decorator Pattern (`RateLimitingInterceptor`)**: Intercepts incoming API requests transparently before they reach core business logic.

---

## 4. Architecture & UML Diagrams

### 4.1 Class Diagram (Colorful Mermaid)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#1e293b', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#38bdf8', 'lineColor': '#94a3b8', 'secondaryColor': '#0f172a', 'tertiaryColor': '#334155'}}}%%
classDiagram
    direction TB

    class RateLimiterService {
        -static RateLimiterService instance
        -Map~String, RateLimitRule~ ruleRegistry
        -Map~AlgorithmType, RateLimitingStrategy~ strategies
        +getInstance() RateLimiterService
        +registerRule(RateLimitRule rule) void
        +allowRequest(String clientId, String endpoint) RateLimitResponse
    }

    class RateLimitRule {
        -String ruleId
        -String endpoint
        -int maxRequests
        -long windowSizeInMillis
        -AlgorithmType algorithmType
        +getMaxRequests() int
        +getWindowSizeInMillis() long
        +getAlgorithmType() AlgorithmType
    }

    class RateLimitResponse {
        -boolean allowed
        -int remainingRequests
        -long retryAfterMillis
        +isAllowed() boolean
    }

    class RateLimitingStrategy {
        <<interface>>
        +tryAcquire(String key, RateLimitRule rule) RateLimitResponse
    }

    class TokenBucketStrategy {
        -ConcurrentHashMap~String, TokenBucket~ buckets
        +tryAcquire(String key, RateLimitRule rule) RateLimitResponse
    }

    class SlidingWindowLogStrategy {
        -ConcurrentHashMap~String, RequestLog~ logs
        +tryAcquire(String key, RateLimitRule rule) RateLimitResponse
    }

    class RateLimiterFactory {
        +createStrategy(AlgorithmType type) RateLimitingStrategy
    }

    class AlgorithmType {
        <<enumeration>>
        TOKEN_BUCKET
        SLIDING_WINDOW_LOG
        FIXED_WINDOW
    }

    RateLimiterService --> RateLimitRule : manages
    RateLimiterService --> RateLimitingStrategy : delegates to
    RateLimiterService ..> RateLimiterFactory : uses
    RateLimiterService ..> RateLimitResponse : returns
    RateLimitingStrategy <|.. TokenBucketStrategy : implements
    RateLimitingStrategy <|.. SlidingWindowLogStrategy : implements
    RateLimitRule --> AlgorithmType : configured with
    RateLimiterFactory ..> AlgorithmType : switches on

    style RateLimiterService fill:#0284c7,stroke:#bae6fd,stroke-width:2px,color:#fff
    style RateLimitingStrategy fill:#0d9488,stroke:#99f6e4,stroke-width:2px,color:#fff
    style TokenBucketStrategy fill:#059669,stroke:#a7f3d0,stroke-width:2px,color:#fff
    style SlidingWindowLogStrategy fill:#059669,stroke:#a7f3d0,stroke-width:2px,color:#fff
    style RateLimitRule fill:#7c3aed,stroke:#ddd6fe,stroke-width:2px,color:#fff
    style RateLimitResponse fill:#db2777,stroke:#fbcfe8,stroke-width:2px,color:#fff
    style RateLimiterFactory fill:#d97706,stroke:#fde68a,stroke-width:2px,color:#fff
```

---

### 4.2 Request Execution Sequence Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'actorBkg': '#0284c7', 'actorTextColor': '#ffffff', 'signalColor': '#38bdf8', 'signalTextColor': '#e2e8f0', 'noteBkgColor': '#334155', 'noteTextColor': '#f8fafc'}}}%%
sequenceDiagram
    autonumber
    actor Client
    participant API as API Gateway / Filter
    participant Service as RateLimiterService
    participant Strategy as TokenBucketStrategy
    participant Bucket as UserTokenBucket (Lock)

    Client->>API: POST /api/v1/payments (clientId="user_42")
    API->>Service: allowRequest("user_42", "/api/v1/payments")
    Service->>Service: Lookup RateLimitRule for endpoint
    Service->>Strategy: tryAcquire("user_42:/api/v1/payments", rule)
    Strategy->>Bucket: lock()
    activate Bucket
    Bucket->>Bucket: refillTokensBasedOnElapsedNanos()
    alt tokens >= 1
        Bucket->>Bucket: tokens -= 1
        Bucket-->>Strategy: RateLimitResponse(allowed=true, remaining=9)
    else tokens < 1
        Bucket->>Bucket: calculateRetryAfterMs()
        Bucket-->>Strategy: RateLimitResponse(allowed=false, retryAfter=450ms)
    end
    Bucket->>Bucket: unlock()
    deactivate Bucket
    Strategy-->>Service: RateLimitResponse
    Service-->>API: RateLimitResponse
    alt allowed == true
        API-->>Client: 200 OK (X-RateLimit-Remaining: 9)
    else allowed == false
        API-->>Client: 429 Too Many Requests (Retry-After: 450ms)
    end
```

---

### 4.3 Database ERD (Rule Configuration & Audit Persistence)

While active counters live in high-speed memory (or Redis), persistent configuration rules, client tiers, and rate-limit violation audit logs are stored in a relational database.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#1e1b4b', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#818cf8', 'lineColor': '#a5b4fc'}}}%%
erDiagram
    CLIENT_TIERS ||--o{ CLIENTS : "assigned to"
    CLIENT_TIERS ||--o{ RATE_LIMIT_RULES : "defines limits for"
    CLIENTS ||--o{ RATE_LIMIT_VIOLATIONS : "triggers"
    RATE_LIMIT_RULES ||--o{ RATE_LIMIT_VIOLATIONS : "enforced by"

    CLIENT_TIERS {
        uuid tier_id PK
        varchar tier_name UK "FREE, PRO, ENTERPRISE"
        varchar description
        timestamp created_at
    }

    CLIENTS {
        uuid client_id PK
        varchar api_key_hash UK
        uuid tier_id FK
        boolean is_active
        timestamp created_at
    }

    RATE_LIMIT_RULES {
        uuid rule_id PK
        uuid tier_id FK
        varchar endpoint_pattern "e.g. /api/v1/orders/*"
        varchar http_method "GET, POST, ALL"
        varchar algorithm_type "TOKEN_BUCKET, SLIDING_WINDOW_LOG"
        int max_requests
        bigint window_size_ms
        boolean is_enabled
        timestamp updated_at
    }

    RATE_LIMIT_VIOLATIONS {
        bigint violation_id PK
        uuid client_id FK
        uuid rule_id FK
        varchar request_ip
        varchar endpoint
        timestamp blocked_at
    }
```

---

## 5. Complete Java Implementation

> **Note:** Below is the complete, production-ready Java codebase organized cleanly into modular tabs/files. Every class is thread-safe and adheres to SOLID principles.

=== "Models & Enums"
```java
package com.ratelimiter.model;

public enum AlgorithmType {
    TOKEN_BUCKET,
    SLIDING_WINDOW_LOG
}

public final class RateLimitRule {
    private final String ruleId;
    private final String endpoint;
    private final int maxRequests;
    private final long windowSizeInMillis;
    private final AlgorithmType algorithmType;

    private RateLimitRule(Builder builder) {
        this.ruleId = builder.ruleId;
        this.endpoint = builder.endpoint;
        this.maxRequests = builder.maxRequests;
        this.windowSizeInMillis = builder.windowSizeInMillis;
        this.algorithmType = builder.algorithmType;
    }

    public String getRuleId() { return ruleId; }
    public String getEndpoint() { return endpoint; }
    public int getMaxRequests() { return maxRequests; }
    public long getWindowSizeInMillis() { return windowSizeInMillis; }
    public AlgorithmType getAlgorithmType() { return algorithmType; }

    public static class Builder {
        private String ruleId = "default-rule";
        private String endpoint = "/*";
        private int maxRequests = 10;
        private long windowSizeInMillis = 1000L;
        private AlgorithmType algorithmType = AlgorithmType.TOKEN_BUCKET;

        public Builder ruleId(String ruleId) { this.ruleId = ruleId; return this; }
        public Builder endpoint(String endpoint) { this.endpoint = endpoint; return this; }
        public Builder maxRequests(int maxRequests) {
            if (maxRequests <= 0) throw new IllegalArgumentException("maxRequests must be > 0");
            this.maxRequests = maxRequests;
            return this;
        }
        public Builder windowSizeInMillis(long windowSizeInMillis) {
            if (windowSizeInMillis <= 0) throw new IllegalArgumentException("windowSize must be > 0");
            this.windowSizeInMillis = windowSizeInMillis;
            return this;
        }
        public Builder algorithmType(AlgorithmType algorithmType) {
            this.algorithmType = algorithmType;
            return this;
        }
        public RateLimitRule build() { return new RateLimitRule(this); }
    }
}

public final class RateLimitResponse {
    private final boolean allowed;
    private final int remainingRequests;
    private final long retryAfterMillis;

    public RateLimitResponse(boolean allowed, int remainingRequests, long retryAfterMillis) {
        this.allowed = allowed;
        this.remainingRequests = remainingRequests;
        this.retryAfterMillis = retryAfterMillis;
    }

    public boolean isAllowed() { return allowed; }
    public int getRemainingRequests() { return remainingRequests; }
    public long getRetryAfterMillis() { return retryAfterMillis; }

    @Override
    public String toString() {
        return String.format("RateLimitResponse{allowed=%s, remaining=%d, retryAfterMs=%d}",
                allowed, remainingRequests, retryAfterMillis);
    }
}
```

=== "Strategy Interface"
```java
package com.ratelimiter.strategy;

import com.ratelimiter.model.RateLimitResponse;
import com.ratelimiter.model.RateLimitRule;

public interface RateLimitingStrategy {
    /**
     * Evaluates whether a request identified by {@code key} should be permitted.
     *
     * @param key  Unique identifier (e.g., "clientId:endpoint")
     * @param rule Configured rate limit rule
     * @return RateLimitResponse containing decision and HTTP header metadata
     */
    RateLimitResponse tryAcquire(String key, RateLimitRule rule);
}
```

=== "Token Bucket Strategy"
```java
package com.ratelimiter.strategy.impl;

import com.ratelimiter.model.RateLimitResponse;
import com.ratelimiter.model.RateLimitRule;
import com.ratelimiter.strategy.RateLimitingStrategy;

import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.locks.ReentrantLock;

public class TokenBucketStrategy implements RateLimitingStrategy {

    private final ConcurrentHashMap<String, Bucket> buckets = new ConcurrentHashMap<>();

    @Override
    public RateLimitResponse tryAcquire(String key, RateLimitRule rule) {
        Bucket bucket = buckets.computeIfAbsent(key, k -> new Bucket(rule));
        return bucket.tryConsume();
    }

    private static final class Bucket {
        private final int capacity;
        private final double refillTokensPerNano;
        private double availableTokens;
        private long lastRefillNanos;
        private final ReentrantLock lock = new ReentrantLock();

        Bucket(RateLimitRule rule) {
            this.capacity = rule.getMaxRequests();
            this.availableTokens = rule.getMaxRequests();
            double windowNanos = rule.getWindowSizeInMillis() * 1_000_000.0;
            this.refillTokensPerNano = rule.getMaxRequests() / windowNanos;
            this.lastRefillNanos = System.nanoTime();
        }

        RateLimitResponse tryConsume() {
            lock.lock();
            try {
                refill();
                if (availableTokens >= 1.0) {
                    availableTokens -= 1.0;
                    return new RateLimitResponse(true, (int) Math.floor(availableTokens), 0L);
                } else {
                    double tokensNeeded = 1.0 - availableTokens;
                    long nanosToWait = (long) Math.ceil(tokensNeeded / refillTokensPerNano);
                    long millisToWait = Math.max(1L, nanosToWait / 1_000_000L);
                    return new RateLimitResponse(false, 0, millisToWait);
                }
            } finally {
                lock.unlock();
            }
        }

        private void refill() {
            long now = System.nanoTime();
            long elapsedNanos = now - lastRefillNanos;
            if (elapsedNanos > 0) {
                double tokensToAdd = elapsedNanos * refillTokensPerNano;
                availableTokens = Math.min(capacity, availableTokens + tokensToAdd);
                lastRefillNanos = now;
            }
        }
    }
}
```

=== "Sliding Window Log Strategy"
```java
package com.ratelimiter.strategy.impl;

import com.ratelimiter.model.RateLimitResponse;
import com.ratelimiter.model.RateLimitRule;
import com.ratelimiter.strategy.RateLimitingStrategy;

import java.util.ArrayDeque;
import java.util.Deque;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.locks.ReentrantLock;

public class SlidingWindowLogStrategy implements RateLimitingStrategy {

    private final ConcurrentHashMap<String, WindowLog> logs = new ConcurrentHashMap<>();

    @Override
    public RateLimitResponse tryAcquire(String key, RateLimitRule rule) {
        WindowLog log = logs.computeIfAbsent(key, k -> new WindowLog(rule));
        return log.tryRecordRequest();
    }

    private static final class WindowLog {
        private final int maxRequests;
        private final long windowSizeNanos;
        private final Deque<Long> timestamps = new ArrayDeque<>();
        private final ReentrantLock lock = new ReentrantLock();

        WindowLog(RateLimitRule rule) {
            this.maxRequests = rule.getMaxRequests();
            this.windowSizeNanos = rule.getWindowSizeInMillis() * 1_000_000L;
        }

        RateLimitResponse tryRecordRequest() {
            lock.lock();
            try {
                long now = System.nanoTime();
                long windowStart = now - windowSizeNanos;

                // Evict expired timestamps outside the sliding window
                while (!timestamps.isEmpty() && timestamps.peekFirst() <= windowStart) {
                    timestamps.pollFirst();
                }

                if (timestamps.size() < maxRequests) {
                    timestamps.offerLast(now);
                    int remaining = maxRequests - timestamps.size();
                    return new RateLimitResponse(true, remaining, 0L);
                } else {
                    long oldestTimestamp = timestamps.peekFirst();
                    long nanosUntilExpiry = (oldestTimestamp + windowSizeNanos) - now;
                    long retryAfterMs = Math.max(1L, nanosUntilExpiry / 1_000_000L);
                    return new RateLimitResponse(false, 0, retryAfterMs);
                }
            } finally {
                lock.unlock();
            }
        }
    }
}
```

=== "Factory & Orchestrator Service"
```java
package com.ratelimiter.service;

import com.ratelimiter.model.AlgorithmType;
import com.ratelimiter.model.RateLimitResponse;
import com.ratelimiter.model.RateLimitRule;
import com.ratelimiter.strategy.RateLimitingStrategy;
import com.ratelimiter.strategy.impl.SlidingWindowLogStrategy;
import com.ratelimiter.strategy.impl.TokenBucketStrategy;

import java.util.EnumMap;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class RateLimiterFactory {
    public static RateLimitingStrategy createStrategy(AlgorithmType type) {
        return switch (type) {
            case TOKEN_BUCKET -> new TokenBucketStrategy();
            case SLIDING_WINDOW_LOG -> new SlidingWindowLogStrategy();
        };
    }
}

public class RateLimiterService {
    private static volatile RateLimiterService instance;

    private final Map<String, RateLimitRule> ruleRegistry = new ConcurrentHashMap<>();
    private final Map<AlgorithmType, RateLimitingStrategy> strategyCache = new EnumMap<>(AlgorithmType.class);
    private final RateLimitRule defaultRule;

    private RateLimiterService() {
        for (AlgorithmType type : AlgorithmType.values()) {
            strategyCache.put(type, RateLimiterFactory.createStrategy(type));
        }
        this.defaultRule = new RateLimitRule.Builder()
                .ruleId("global-default")
                .maxRequests(100)
                .windowSizeInMillis(60_000L)
                .algorithmType(AlgorithmType.TOKEN_BUCKET)
                .build();
    }

    public static RateLimiterService getInstance() {
        if (instance == null) {
            synchronized (RateLimiterService.class) {
                if (instance == null) {
                    instance = new RateLimiterService();
                }
            }
        }
        return instance;
    }

    public void registerRule(RateLimitRule rule) {
        ruleRegistry.put(rule.getEndpoint(), rule);
    }

    public RateLimitResponse allowRequest(String clientId, String endpoint) {
        RateLimitRule rule = ruleRegistry.getOrDefault(endpoint, defaultRule);
        RateLimitingStrategy strategy = strategyCache.get(rule.getAlgorithmType());
        String compositeKey = clientId + ":" + endpoint;
        return strategy.tryAcquire(compositeKey, rule);
    }
}
```

=== "Driver / Demo & Concurrency Test"
```java
package com.ratelimiter;

import com.ratelimiter.model.AlgorithmType;
import com.ratelimiter.model.RateLimitResponse;
import com.ratelimiter.model.RateLimitRule;
import com.ratelimiter.service.RateLimiterService;

import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicInteger;

public class RateLimiterDemo {
    public static void main(String[] args) throws InterruptedException {
        RateLimiterService rateLimiter = RateLimiterService.getInstance();

        // 1. Configure Token Bucket for Search API (Burst of 5 reqs / 2 sec)
        RateLimitRule searchRule = new RateLimitRule.Builder()
                .ruleId("search-api-limit")
                .endpoint("/api/v1/search")
                .maxRequests(5)
                .windowSizeInMillis(2000L)
                .algorithmType(AlgorithmType.TOKEN_BUCKET)
                .build();

        // 2. Configure Sliding Window for Login API (Strict 3 reqs / 5 sec)
        RateLimitRule loginRule = new RateLimitRule.Builder()
                .ruleId("login-api-limit")
                .endpoint("/api/v1/login")
                .maxRequests(3)
                .windowSizeInMillis(5000L)
                .algorithmType(AlgorithmType.SLIDING_WINDOW_LOG)
                .build();

        rateLimiter.registerRule(searchRule);
        rateLimiter.registerRule(loginRule);

        System.out.println("=== Testing Concurrent Requests on /api/v1/search ===");
        int totalThreads = 10;
        ExecutorService executor = Executors.newFixedThreadPool(totalThreads);
        CountDownLatch latch = new CountDownLatch(totalThreads);
        AtomicInteger allowedCount = new AtomicInteger(0);
        AtomicInteger blockedCount = new AtomicInteger(0);

        for (int i = 0; i < totalThreads; i++) {
            executor.submit(() -> {
                try {
                    RateLimitResponse res = rateLimiter.allowRequest("user_101", "/api/v1/search");
                    if (res.isAllowed()) {
                        allowedCount.incrementAndGet();
                    } else {
                        blockedCount.incrementAndGet();
                    }
                    System.out.println(Thread.currentThread().getName() + " -> " + res);
                } finally {
                    latch.countDown();
                }
            });
        }

        latch.await();
        executor.shutdown();

        System.out.printf("%nSummary: Allowed = %d, Blocked = %d%n",
                allowedCount.get(), blockedCount.get());
    }
}
```

---

## 6. Complexity Analysis & Production Scaling

### Time & Space Complexity (Per Request)
- **Token Bucket:**
    - **Time:** $O(1)$ arithmetic operations.
    - **Space:** $O(1)$ per active client key (stores only 2 doubles and 1 long).
- **Sliding Window Log:**
    - **Time:** Amortized $O(1)$, Worst-case $O(K)$ where $K$ is `maxRequests` (evicting expired timestamps).
    - **Space:** $O(K)$ per active client key to store request timestamps.

### Scaling from Single Node to Distributed Cluster
In a multi-instance microservices architecture, in-memory `ConcurrentHashMap` state is local to each JVM. To scale horizontally:
1. **Implement `RedisTokenBucketStrategy`**: Add a new strategy class implementing `RateLimitingStrategy`.
2. **Atomic Execution via Lua Scripts**: Execute the check-and-decrement logic inside a single Redis Lua script (`EVALSHA`) so network round-trips do not introduce race conditions.
3. **Memory Eviction**: Attach a TTL (`PEXPIRE`) equal to the window size on every Redis key so inactive users automatically purge from RAM.