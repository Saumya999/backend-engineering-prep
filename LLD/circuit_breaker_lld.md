# Circuit Breaker: Low-Level Design (LLD)

## 1. Problem Statement & Core Requirements

In distributed microservices architectures, downstream services can fail, experience high latency, or become completely unresponsive. If an upstream service repeatedly attempts to call a failing downstream service, it risks exhausting critical system resources (threads, connections, memory), leading to **cascading failures** across the entire system.

A **Circuit Breaker** acts as a fault-tolerant proxy that monitors calls to a downstream dependency. When failures cross a defined threshold, the circuit "trips" (opens) and fails fast for a configured duration, allowing the downstream service time to recover before gradually testing it again.

### Functional Requirements
1. **State Management:** Support three distinct states: `CLOSED`, `OPEN`, and `HALF_OPEN`.
2. **Failure & Success Tracking:** Track execution outcomes within a configurable **Sliding Window** (Count-based or Time-based).
3. **Fail-Fast Behavior:** Immediately reject requests with a `CircuitBreakerOpenException` when in the `OPEN` state.
4. **Automatic Recovery:** Transition from `OPEN` to `HALF_OPEN` after a configurable `waitDurationInOpenState`.
5. **Controlled Probing:** In `HALF_OPEN`, allow a limited number of permitted calls (`permittedNumberOfCallsInHalfOpenState`) to evaluate downstream health.
6. **Fallback Execution:** Support optional fallback mechanisms when the circuit is open or an execution fails.
7. **Event Listeners / Observability:** Emit state transition and execution metrics events for monitoring/alerting.

### Non-Functional Requirements
1. **Thread Safety & High Concurrency:** Must handle thousands of concurrent requests with minimal lock contention (non-blocking atomic operations / fine-grained locking).
2. **Low Latency Overhead:** The circuit breaker evaluation must add negligible overhead ($< 1\text{ms}$).
3. **Extensibility:** Easily pluggable sliding window algorithms, failure predicates, and persistence/metrics backends.

---

## 2. State Machine & Architecture Diagrams

### 2.1 Colorful State Transition Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#2b2d42', 'edgeLabelBackground':'#edf2f4', 'tertiaryColor': '#8d99ae'}}}%%
stateDiagram-v2
    classDef closedState fill:#2ecc71,stroke:#27ae60,stroke-width:3px,color:#fff,font-weight:bold
    classDef openState fill:#e74c3c,stroke:#c0392b,stroke-width:3px,color:#fff,font-weight:bold
    classDef halfOpenState fill:#f39c12,stroke:#d35400,stroke-width:3px,color:#fff,font-weight:bold

    [*] --> CLOSED
    CLOSED --> OPEN : Failure rate >= Threshold
    OPEN --> HALF_OPEN : Wait duration elapsed
    HALF_OPEN --> CLOSED : Probe failure rate < Threshold
    HALF_OPEN --> OPEN : Probe failure rate >= Threshold

    class CLOSED closedState
    class OPEN openState
    class HALF_OPEN halfOpenState
```

### 2.2 Colorful Class Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#3498db', 'primaryTextColor': '#fff', 'primaryBorderColor': '#2980b9', 'lineColor': '#34495e', 'secondaryColor': '#9b59b6', 'tertiaryColor': '#1abc9c'}}}%%
classDiagram
    class CircuitBreaker {
        <<interface>>
        +executeSupplier(Supplier~T~ supplier) T
        +executeWithFallback(Supplier~T~ supplier, Function~Throwable, T~ fallback) T
        +getState() CircuitState
        +getName() String
        +transitionToOpenState() void
        +transitionToHalfOpenState() void
        +transitionToClosedState() void
    }

    class DefaultCircuitBreaker {
        -String name
        -CircuitBreakerConfig config
        -AtomicReference~StateHandler~ stateReference
        -List~CircuitBreakerEventListener~ listeners
        +executeSupplier(Supplier~T~ supplier) T
        +executeWithFallback(Supplier~T~ supplier, Function~Throwable, T~ fallback) T
        +getState() CircuitState
        -publishEvent(CircuitBreakerEvent event) void
    }

    class StateHandler {
        <<interface>>
        +acquirePermission() boolean
        +onSuccess(long durationNanos) void
        +onError(long durationNanos, Throwable throwable) void
        +getState() CircuitState
    }

    class ClosedState {
        -SlidingWindow slidingWindow
        -CircuitBreakerConfig config
        +acquirePermission() boolean
        +onSuccess(long durationNanos) void
        +onError(long durationNanos, Throwable throwable) void
    }

    class OpenState {
        -Instant openTimestamp
        -CircuitBreakerConfig config
        +acquirePermission() boolean
        +onSuccess(long durationNanos) void
        +onError(long durationNanos, Throwable throwable) void
    }

    class HalfOpenState {
        -AtomicInteger permittedCallsRemaining
        -SlidingWindow probeWindow
        -CircuitBreakerConfig config
        +acquirePermission() boolean
        +onSuccess(long durationNanos) void
        +onError(long durationNanos, Throwable throwable) void
    }

    class SlidingWindow {
        <<interface>>
        +recordSuccess(long durationNanos) void
        +recordFailure(long durationNanos) void
        +getFailureRate() double
        +getTotalCalls() int
        +reset() void
    }

    class CountBasedSlidingWindow {
        -int windowSize
        -BitSet outcomeBuffer
        -int headIndex
        -int failureCount
        -int totalCount
        +recordSuccess(long durationNanos) void
        +recordFailure(long durationNanos) void
        +getFailureRate() double
    }

    class TimeBasedSlidingWindow {
        -int windowSizeInSeconds
        -Bucket[] buckets
        +recordSuccess(long durationNanos) void
        +recordFailure(long durationNanos) void
        +getFailureRate() double
    }

    class CircuitBreakerConfig {
        -float failureRateThreshold
        -int minimumNumberOfCalls
        -Duration waitDurationInOpenState
        -int permittedNumberOfCallsInHalfOpenState
        -SlidingWindowType slidingWindowType
        -int slidingWindowSize
        -Predicate~Throwable~ recordExceptionPredicate
    }

    class CircuitBreakerRegistry {
        -ConcurrentHashMap~String, CircuitBreaker~ registry
        -CircuitBreakerConfig defaultConfig
        +circuitBreaker(String name) CircuitBreaker
        +circuitBreaker(String name, CircuitBreakerConfig config) CircuitBreaker
    }

    CircuitBreaker <|.. DefaultCircuitBreaker
    DefaultCircuitBreaker o-- StateHandler : manages atomically
    DefaultCircuitBreaker --> CircuitBreakerConfig : configured by
    StateHandler <|.. ClosedState
    StateHandler <|.. OpenState
    StateHandler <|.. HalfOpenState
    ClosedState o-- SlidingWindow : tracks metrics
    HalfOpenState o-- SlidingWindow : tracks probes
    SlidingWindow <|.. CountBasedSlidingWindow
    SlidingWindow <|.. TimeBasedSlidingWindow
    CircuitBreakerRegistry o-- CircuitBreaker : caches instances

    style CircuitBreaker fill:#2980b9,stroke:#1f618d,color:#fff
    style DefaultCircuitBreaker fill:#3498db,stroke:#2980b9,color:#fff
    style StateHandler fill:#8e44ad,stroke:#6c3483,color:#fff
    style ClosedState fill:#27ae60,stroke:#1e8449,color:#fff
    style OpenState fill:#c0392b,stroke:#922b21,color:#fff
    style HalfOpenState fill:#d35400,stroke:#a04000,color:#fff
    style SlidingWindow fill:#16a085,stroke:#117864,color:#fff
    style CircuitBreakerConfig fill:#2c3e50,stroke:#1a252f,color:#fff
    style CircuitBreakerRegistry fill:#34495e,stroke:#2c3e50,color:#fff
```

### 2.3 Colorful Database / Persistence & Audit ERD Diagram

While an in-memory Circuit Breaker operates with nanosecond latency, enterprise systems often persist **Circuit Breaker configurations** centrally (for dynamic updates without redeployment) and store **State Transition Audit Logs** for post-incident root cause analysis.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#1abc9c', 'edgeLabelBackground':'#ecf0f1'}}}%%
erDiagram
    CIRCUIT_BREAKER_CONFIG ||--o{ CIRCUIT_BREAKER_INSTANCE : "configures"
    CIRCUIT_BREAKER_INSTANCE ||--o{ STATE_TRANSITION_AUDIT : "emits"
    CIRCUIT_BREAKER_INSTANCE ||--o{ METRICS_SNAPSHOT : "aggregates"

    CIRCUIT_BREAKER_CONFIG {
        varchar config_id PK "UUID"
        varchar config_name UK "e.g., PAYMENT_SERVICE_DEFAULT"
        float failure_rate_threshold "e.g., 50.0"
        int minimum_number_of_calls "e.g., 10"
        bigint wait_duration_open_ms "e.g., 30000"
        int permitted_calls_half_open "e.g., 5"
        varchar sliding_window_type "COUNT_BASED | TIME_BASED"
        int sliding_window_size "e.g., 100"
        timestamp updated_at
    }

    CIRCUIT_BREAKER_INSTANCE {
        varchar instance_id PK "UUID"
        varchar service_name "Upstream caller"
        varchar target_dependency "Downstream target"
        varchar current_state "CLOSED | OPEN | HALF_OPEN"
        varchar config_id FK
        timestamp last_state_change_at
    }

    STATE_TRANSITION_AUDIT {
        bigint audit_id PK "Auto-increment"
        varchar instance_id FK
        varchar from_state "CLOSED | OPEN | HALF_OPEN"
        varchar to_state "CLOSED | OPEN | HALF_OPEN"
        float failure_rate_at_transition
        varchar trigger_reason "THRESHOLD_EXCEEDED | TIMER_ELAPSED"
        timestamp occurred_at
    }

    METRICS_SNAPSHOT {
        bigint snapshot_id PK "Auto-increment"
        varchar instance_id FK
        int successful_calls
        int failed_calls
        int rejected_calls
        double avg_latency_ms
        timestamp window_end_time
    }
```

---

## 3. Architectural & Design Choices

1. **Atomic State Transitions via `AtomicReference<StateHandler>`:**
    * **Why:** Using `synchronized` around the entire execution of a remote call blocks all other threads while waiting on network I/O, destroying throughput.
    * **Choice:** Only the state transition (`compareAndSet`) and sliding window metric recording are synchronized/atomic. The actual supplier execution runs completely lock-free. Furthermore, lazy time-based transition from `OPEN` to `HALF_OPEN` eliminates the need for background scheduler threads.

2. **Ring Buffer (`BitSet` / Circular Array) for Count-Based Sliding Window:**
    * **Why:** Storing every call in a `List` or `Queue` causes unbounded memory growth and GC pressure under high traffic.
    * **Choice:** A fixed-size circular ring buffer of size $N$ maintains running totals (`failureCount`, `totalCount`). Recording a call is $O(1)$ time and $O(N)$ space, with zero object allocations per request.

3. **Epoch-Bucketed Ring Buffer for Time-Based Sliding Window:**
    * **Why:** Tracking exact timestamps for every request requires sweeping old entries on every call ($O(N)$ cleanup).
    * **Choice:** Divide a window of $N$ seconds into $N$ 1-second buckets. When a request arrives at epoch second $T$, we map it to `buckets[T % N]`. If the bucket's stored epoch second does not match $T$, we reset the bucket in $O(1)$ time.

4. **Customizable Failure Predicate (`Predicate<Throwable>`):**
    * **Why:** Not all exceptions indicate downstream infrastructure failure. For example, an HTTP `400 Bad Request` or `BusinessValidationException` means the downstream service is healthy and actively rejecting invalid client input.
    * **Choice:** Allow callers to configure which exceptions count as failures (e.g., `IOException`, `TimeoutException`, HTTP `5xx`) and ignore business exceptions.

5. **`minimumNumberOfCalls` Guard:**
    * **Why:** If the window size is 100 and the failure threshold is 50%, a single failed first request would yield a 100% failure rate and prematurely trip the circuit.
    * **Choice:** Require at least `minimumNumberOfCalls` to be recorded before evaluating the failure rate threshold.

---

## 4. Design Patterns Used

| Design Pattern | Where Used | Why & Benefit |
| :--- | :--- | :--- |
| **State Pattern** | `StateHandler` (`ClosedState`, `OpenState`, `HalfOpenState`) | Eliminates messy `if-else` / `switch` blocks across the codebase. Each state encapsulates its own permission checks, metric tracking, and transition rules. |
| **Strategy Pattern** | `SlidingWindow` (`CountBasedSlidingWindow`, `TimeBasedSlidingWindow`) & `Predicate<Throwable>` | Decouples the failure aggregation algorithm from the state machine, allowing runtime selection between count-based and time-based windows. |
| **Builder Pattern** | `CircuitBreakerConfig.Builder` | A circuit breaker has 7+ optional parameters with sensible defaults. The Builder pattern ensures immutability, readability, and validation at build time. |
| **Registry / Flyweight Pattern** | `CircuitBreakerRegistry` | Ensures that multiple components calling the same downstream service share the exact same `CircuitBreaker` instance (and therefore unified failure metrics) via a thread-safe `ConcurrentHashMap`. |
| **Proxy / Decorator Pattern** | `executeSupplier` / `executeWithFallback` | Wraps downstream service calls transparently without altering the underlying business logic interface. |
| **Observer Pattern** | `CircuitBreakerEventListener` | Decouples core circuit breaker execution from side effects like Prometheus metrics export, PagerDuty alerts, and audit logging. |

---

## 5. Complete Java Implementation (Multi-Tab UI Format)

> **Note:** Below is the complete, production-ready Java 17+ implementation organized by logical module tabs.

<!-- tabs:start -->

#### **1. Enums & Exceptions**
```java
package com.systemdesign.circuitbreaker.core;

public enum CircuitState {
    CLOSED,
    OPEN,
    HALF_OPEN
}

public enum SlidingWindowType {
    COUNT_BASED,
    TIME_BASED
}

public class CircuitBreakerOpenException extends RuntimeException {
    private final String circuitBreakerName;

    public CircuitBreakerOpenException(String circuitBreakerName) {
        super(String.format("CircuitBreaker '%s' is OPEN and does not permit further calls", circuitBreakerName));
        this.circuitBreakerName = circuitBreakerName;
    }

    public String getCircuitBreakerName() {
        return circuitBreakerName;
    }
}
```

#### **2. Configuration (Builder Pattern)**
```java
package com.systemdesign.circuitbreaker.config;

import com.systemdesign.circuitbreaker.core.SlidingWindowType;
import java.time.Duration;
import java.util.Objects;
import java.util.function.Predicate;

public final class CircuitBreakerConfig {
    private final float failureRateThreshold;
    private final int minimumNumberOfCalls;
    private final Duration waitDurationInOpenState;
    private final int permittedNumberOfCallsInHalfOpenState;
    private final SlidingWindowType slidingWindowType;
    private final int slidingWindowSize;
    private final Predicate<Throwable> recordExceptionPredicate;

    private CircuitBreakerConfig(Builder builder) {
        this.failureRateThreshold = builder.failureRateThreshold;
        this.minimumNumberOfCalls = builder.minimumNumberOfCalls;
        this.waitDurationInOpenState = builder.waitDurationInOpenState;
        this.permittedNumberOfCallsInHalfOpenState = builder.permittedNumberOfCallsInHalfOpenState;
        this.slidingWindowType = builder.slidingWindowType;
        this.slidingWindowSize = builder.slidingWindowSize;
        this.recordExceptionPredicate = builder.recordExceptionPredicate;
    }

    public static Builder custom() {
        return new Builder();
    }

    public static CircuitBreakerConfig ofDefaults() {
        return new Builder().build();
    }

    public float getFailureRateThreshold() { return failureRateThreshold; }
    public int getMinimumNumberOfCalls() { return minimumNumberOfCalls; }
    public Duration getWaitDurationInOpenState() { return waitDurationInOpenState; }
    public int getPermittedNumberOfCallsInHalfOpenState() { return permittedNumberOfCallsInHalfOpenState; }
    public SlidingWindowType getSlidingWindowType() { return slidingWindowType; }
    public int getSlidingWindowSize() { return slidingWindowSize; }
    public Predicate<Throwable> getRecordExceptionPredicate() { return recordExceptionPredicate; }

    public static class Builder {
        private float failureRateThreshold = 50.0f;
        private int minimumNumberOfCalls = 10;
        private Duration waitDurationInOpenState = Duration.ofSeconds(30);
        private int permittedNumberOfCallsInHalfOpenState = 5;
        private SlidingWindowType slidingWindowType = SlidingWindowType.COUNT_BASED;
        private int slidingWindowSize = 100;
        private Predicate<Throwable> recordExceptionPredicate = throwable -> true;

        public Builder failureRateThreshold(float failureRateThreshold) {
            if (failureRateThreshold <= 0 || failureRateThreshold > 100) {
                throw new IllegalArgumentException("failureRateThreshold must be between 0 and 100");
            }
            this.failureRateThreshold = failureRateThreshold;
            return this;
        }

        public Builder minimumNumberOfCalls(int minimumNumberOfCalls) {
            if (minimumNumberOfCalls < 1) {
                throw new IllegalArgumentException("minimumNumberOfCalls must be at least 1");
            }
            this.minimumNumberOfCalls = minimumNumberOfCalls;
            return this;
        }

        public Builder waitDurationInOpenState(Duration waitDurationInOpenState) {
            Objects.requireNonNull(waitDurationInOpenState, "waitDurationInOpenState cannot be null");
            if (waitDurationInOpenState.isNegative() || waitDurationInOpenState.isZero()) {
                throw new IllegalArgumentException("waitDurationInOpenState must be positive");
            }
            this.waitDurationInOpenState = waitDurationInOpenState;
            return this;
        }

        public Builder permittedNumberOfCallsInHalfOpenState(int permittedNumberOfCalls) {
            if (permittedNumberOfCalls < 1) {
                throw new IllegalArgumentException("permittedNumberOfCallsInHalfOpenState must be at least 1");
            }
            this.permittedNumberOfCallsInHalfOpenState = permittedNumberOfCalls;
            return this;
        }

        public Builder slidingWindow(SlidingWindowType type, int size) {
            Objects.requireNonNull(type, "SlidingWindowType cannot be null");
            if (size < 1) {
                throw new IllegalArgumentException("slidingWindowSize must be at least 1");
            }
            this.slidingWindowType = type;
            this.slidingWindowSize = size;
            return this;
        }

        public Builder recordException(Predicate<Throwable> predicate) {
            this.recordExceptionPredicate = Objects.requireNonNull(predicate);
            return this;
        }

        public CircuitBreakerConfig build() {
            return new CircuitBreakerConfig(this);
        }
    }
}
```

#### **3. Sliding Windows (Strategy Pattern)**
```java
package com.systemdesign.circuitbreaker.metrics;

import java.time.Clock;
import java.util.BitSet;

public interface SlidingWindow {
    void recordSuccess(long durationNanos);
    void recordFailure(long durationNanos);
    float getFailureRate();
    int getTotalCalls();
    void reset();
}

/**
 * O(1) Circular BitSet Sliding Window for Count-Based metrics.
 */
public class CountBasedSlidingWindow implements SlidingWindow {
    private final int windowSize;
    private final BitSet failureBits;
    private int headIndex = 0;
    private int totalCount = 0;
    private int failureCount = 0;

    public CountBasedSlidingWindow(int windowSize) {
        this.windowSize = windowSize;
        this.failureBits = new BitSet(windowSize);
    }

    @Override
    public synchronized void recordSuccess(long durationNanos) {
        evictOldestIfFull();
        failureBits.clear(headIndex);
        advanceHead();
    }

    @Override
    public synchronized void recordFailure(long durationNanos) {
        evictOldestIfFull();
        failureBits.set(headIndex);
        failureCount++;
        advanceHead();
    }

    private void evictOldestIfFull() {
        if (totalCount == windowSize) {
            if (failureBits.get(headIndex)) {
                failureCount--;
            }
        } else {
            totalCount++;
        }
    }

    private void advanceHead() {
        headIndex = (headIndex + 1) % windowSize;
    }

    @Override
    public synchronized float getFailureRate() {
        if (totalCount == 0) return 0.0f;
        return (failureCount * 100.0f) / totalCount;
    }

    @Override
    public synchronized int getTotalCalls() {
        return totalCount;
    }

    @Override
    public synchronized void reset() {
        failureBits.clear();
        headIndex = 0;
        totalCount = 0;
        failureCount = 0;
    }
}

/**
 * O(1) Epoch-Bucketed Ring Buffer for Time-Based Sliding Window.
 */
public class TimeBasedSlidingWindow implements SlidingWindow {
    private static class Bucket {
        long epochSecond = -1;
        int successCount = 0;
        int failureCount = 0;

        void reset(long newEpochSecond) {
            this.epochSecond = newEpochSecond;
            this.successCount = 0;
            this.failureCount = 0;
        }
    }

    private final int windowSizeInSeconds;
    private final Bucket[] buckets;
    private final Clock clock;

    public TimeBasedSlidingWindow(int windowSizeInSeconds, Clock clock) {
        this.windowSizeInSeconds = windowSizeInSeconds;
        this.clock = clock;
        this.buckets = new Bucket[windowSizeInSeconds];
        for (int i = 0; i < windowSizeInSeconds; i++) {
            this.buckets[i] = new Bucket();
        }
    }

    @Override
    public synchronized void recordSuccess(long durationNanos) {
        getCurrentBucket().successCount++;
    }

    @Override
    public synchronized void recordFailure(long durationNanos) {
        getCurrentBucket().failureCount++;
    }

    private Bucket getCurrentBucket() {
        long currentSecond = clock.instant().getEpochSecond();
        int idx = (int) (currentSecond % windowSizeInSeconds);
        Bucket bucket = buckets[idx];
        if (bucket.epochSecond != currentSecond) {
            bucket.reset(currentSecond);
        }
        return bucket;
    }

    @Override
    public synchronized float getFailureRate() {
        long currentSecond = clock.instant().getEpochSecond();
        long oldestValidSecond = currentSecond - windowSizeInSeconds + 1;
        int totalFailures = 0;
        int totalCalls = 0;

        for (Bucket bucket : buckets) {
            if (bucket.epochSecond >= oldestValidSecond && bucket.epochSecond <= currentSecond) {
                totalFailures += bucket.failureCount;
                totalCalls += (bucket.successCount + bucket.failureCount);
            }
        }
        return totalCalls == 0 ? 0.0f : (totalFailures * 100.0f) / totalCalls;
    }

    @Override
    public synchronized int getTotalCalls() {
        long currentSecond = clock.instant().getEpochSecond();
        long oldestValidSecond = currentSecond - windowSizeInSeconds + 1;
        int totalCalls = 0;
        for (Bucket bucket : buckets) {
            if (bucket.epochSecond >= oldestValidSecond && bucket.epochSecond <= currentSecond) {
                totalCalls += (bucket.successCount + bucket.failureCount);
            }
        }
        return totalCalls;
    }

    @Override
    public synchronized void reset() {
        for (Bucket bucket : buckets) {
            bucket.reset(-1);
        }
    }
}
```

#### **4. State Handlers (State Pattern)**
```java
package com.systemdesign.circuitbreaker.state;

import com.systemdesign.circuitbreaker.config.CircuitBreakerConfig;
import com.systemdesign.circuitbreaker.core.CircuitState;
import com.systemdesign.circuitbreaker.core.DefaultCircuitBreaker;
import com.systemdesign.circuitbreaker.core.SlidingWindowType;
import com.systemdesign.circuitbreaker.metrics.CountBasedSlidingWindow;
import com.systemdesign.circuitbreaker.metrics.SlidingWindow;
import com.systemdesign.circuitbreaker.metrics.TimeBasedSlidingWindow;

import java.time.Clock;
import java.time.Instant;
import java.util.concurrent.atomic.AtomicInteger;

public interface StateHandler {
    boolean acquirePermission();
    void onSuccess(long durationNanos);
    void onError(long durationNanos, Throwable throwable);
    CircuitState getState();
}

public class ClosedState implements StateHandler {
    private final DefaultCircuitBreaker circuitBreaker;
    private final CircuitBreakerConfig config;
    private final SlidingWindow slidingWindow;

    public ClosedState(DefaultCircuitBreaker circuitBreaker, CircuitBreakerConfig config, Clock clock) {
        this.circuitBreaker = circuitBreaker;
        this.config = config;
        this.slidingWindow = (config.getSlidingWindowType() == SlidingWindowType.COUNT_BASED)
                ? new CountBasedSlidingWindow(config.getSlidingWindowSize())
                : new TimeBasedSlidingWindow(config.getSlidingWindowSize(), clock);
    }

    @Override
    public boolean acquirePermission() {
        return true;
    }

    @Override
    public void onSuccess(long durationNanos) {
        slidingWindow.recordSuccess(durationNanos);
    }

    @Override
    public void onError(long durationNanos, Throwable throwable) {
        if (!config.getRecordExceptionPredicate().test(throwable)) {
            slidingWindow.recordSuccess(durationNanos);
            return;
        }
        slidingWindow.recordFailure(durationNanos);
        checkThresholdAndTrip();
    }

    private void checkThresholdAndTrip() {
        if (slidingWindow.getTotalCalls() >= config.getMinimumNumberOfCalls()
                && slidingWindow.getFailureRate() >= config.getFailureRateThreshold()) {
            circuitBreaker.transitionToOpenState(this);
        }
    }

    @Override
    public CircuitState getState() {
        return CircuitState.CLOSED;
    }
}

public class OpenState implements StateHandler {
    private final DefaultCircuitBreaker circuitBreaker;
    private final Instant openUntil;
    private final Clock clock;

    public OpenState(DefaultCircuitBreaker circuitBreaker, CircuitBreakerConfig config, Clock clock) {
        this.circuitBreaker = circuitBreaker;
        this.clock = clock;
        this.openUntil = clock.instant().plus(config.getWaitDurationInOpenState());
    }

    @Override
    public boolean acquirePermission() {
        if (clock.instant().isAfter(openUntil)) {
            circuitBreaker.transitionToHalfOpenState(this);
            // Delegate permission check to the newly active state
            return circuitBreaker.acquirePermission();
        }
        return false;
    }

    @Override
    public void onSuccess(long durationNanos) {
        // No-op: late responses from calls initiated before tripping are ignored
    }

    @Override
    public void onError(long durationNanos, Throwable throwable) {
        // No-op: late errors from calls initiated before tripping are ignored
    }

    @Override
    public CircuitState getState() {
        return CircuitState.OPEN;
    }
}

public class HalfOpenState implements StateHandler {
    private final DefaultCircuitBreaker circuitBreaker;
    private final CircuitBreakerConfig config;
    private final AtomicInteger permittedCallsRemaining;
    private final SlidingWindow probeWindow;

    public HalfOpenState(DefaultCircuitBreaker circuitBreaker, CircuitBreakerConfig config) {
        this.circuitBreaker = circuitBreaker;
        this.config = config;
        int permitted = config.getPermittedNumberOfCallsInHalfOpenState();
        this.permittedCallsRemaining = new AtomicInteger(permitted);
        this.probeWindow = new CountBasedSlidingWindow(permitted);
    }

    @Override
    public boolean acquirePermission() {
        while (true) {
            int current = permittedCallsRemaining.get();
            if (current <= 0) {
                return false;
            }
            if (permittedCallsRemaining.compareAndSet(current, current - 1)) {
                return true;
            }
        }
    }

    @Override
    public void onSuccess(long durationNanos) {
        probeWindow.recordSuccess(durationNanos);
        evaluateProbes();
    }

    @Override
    public void onError(long durationNanos, Throwable throwable) {
        if (!config.getRecordExceptionPredicate().test(throwable)) {
            probeWindow.recordSuccess(durationNanos);
        } else {
            probeWindow.recordFailure(durationNanos);
        }
        evaluateProbes();
    }

    private void evaluateProbes() {
        int permitted = config.getPermittedNumberOfCallsInHalfOpenState();
        if (probeWindow.getTotalCalls() >= permitted) {
            if (probeWindow.getFailureRate() >= config.getFailureRateThreshold()) {
                circuitBreaker.transitionToOpenState(this);
            } else {
                circuitBreaker.transitionToClosedState(this);
            }
        }
    }

    @Override
    public CircuitState getState() {
        return CircuitState.HALF_OPEN;
    }
}
```

#### **5. Core CircuitBreaker & Registry**
```java
package com.systemdesign.circuitbreaker.core;

import com.systemdesign.circuitbreaker.config.CircuitBreakerConfig;
import com.systemdesign.circuitbreaker.state.ClosedState;
import com.systemdesign.circuitbreaker.state.HalfOpenState;
import com.systemdesign.circuitbreaker.state.OpenState;
import com.systemdesign.circuitbreaker.state.StateHandler;

import java.time.Clock;
import java.util.List;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.concurrent.atomic.AtomicReference;
import java.util.function.Function;
import java.util.function.Supplier;

public interface CircuitBreaker {
    <T> T executeSupplier(Supplier<T> supplier);
    <T> T executeWithFallback(Supplier<T> supplier, Function<Throwable, T> fallback);
    CircuitState getState();
    String getName();
    void addEventListener(CircuitBreakerEventListener listener);
}

@FunctionalInterface
public interface CircuitBreakerEventListener {
    void onStateTransition(String circuitBreakerName, CircuitState from, CircuitState to);
}

public class DefaultCircuitBreaker implements CircuitBreaker {
    private final String name;
    private final CircuitBreakerConfig config;
    private final Clock clock;
    private final AtomicReference<StateHandler> stateReference;
    private final List<CircuitBreakerEventListener> listeners = new CopyOnWriteArrayList<>();

    public DefaultCircuitBreaker(String name, CircuitBreakerConfig config, Clock clock) {
        this.name = name;
        this.config = config;
        this.clock = clock;
        this.stateReference = new AtomicReference<>(new ClosedState(this, config, clock));
    }

    public boolean acquirePermission() {
        return stateReference.get().acquirePermission();
    }

    @Override
    public <T> T executeSupplier(Supplier<T> supplier) {
        StateHandler currentHandler = stateReference.get();
        if (!currentHandler.acquirePermission()) {
            throw new CircuitBreakerOpenException(name);
        }

        long startNanos = System.nanoTime();
        try {
            T result = supplier.get();
            long duration = System.nanoTime() - startNanos;
            currentHandler.onSuccess(duration);
            return result;
        } catch (Throwable throwable) {
            long duration = System.nanoTime() - startNanos;
            currentHandler.onError(duration, throwable);
            throw throwable;
        }
    }

    @Override
    public <T> T executeWithFallback(Supplier<T> supplier, Function<Throwable, T> fallback) {
        try {
            return executeSupplier(supplier);
        } catch (Throwable throwable) {
            return fallback.apply(throwable);
        }
    }

    public void transitionToOpenState(StateHandler expectedCurrent) {
        StateHandler nextState = new OpenState(this, config, clock);
        if (stateReference.compareAndSet(expectedCurrent, nextState)) {
            notifyListeners(expectedCurrent.getState(), CircuitState.OPEN);
        }
    }

    public void transitionToHalfOpenState(StateHandler expectedCurrent) {
        StateHandler nextState = new HalfOpenState(this, config);
        if (stateReference.compareAndSet(expectedCurrent, nextState)) {
            notifyListeners(expectedCurrent.getState(), CircuitState.HALF_OPEN);
        }
    }

    public void transitionToClosedState(StateHandler expectedCurrent) {
        StateHandler nextState = new ClosedState(this, config, clock);
        if (stateReference.compareAndSet(expectedCurrent, nextState)) {
            notifyListeners(expectedCurrent.getState(), CircuitState.CLOSED);
        }
    }

    private void notifyListeners(CircuitState from, CircuitState to) {
        for (CircuitBreakerEventListener listener : listeners) {
            listener.onStateTransition(name, from, to);
        }
    }

    @Override
    public CircuitState getState() {
        return stateReference.get().getState();
    }

    @Override
    public String getName() {
        return name;
    }

    @Override
    public void addEventListener(CircuitBreakerEventListener listener) {
        listeners.add(listener);
    }
}

public class CircuitBreakerRegistry {
    private final ConcurrentHashMap<String, CircuitBreaker> breakers = new ConcurrentHashMap<>();
    private final CircuitBreakerConfig defaultConfig;
    private final Clock clock;

    public CircuitBreakerRegistry(CircuitBreakerConfig defaultConfig, Clock clock) {
        this.defaultConfig = defaultConfig;
        this.clock = clock;
    }

    public CircuitBreaker circuitBreaker(String name) {
        return circuitBreaker(name, defaultConfig);
    }

    public CircuitBreaker circuitBreaker(String name, CircuitBreakerConfig config) {
        return breakers.computeIfAbsent(name, key -> new DefaultCircuitBreaker(key, config, clock));
    }
}
```

#### **6. Driver / Demo Application**
```java
package com.systemdesign.circuitbreaker;

import com.systemdesign.circuitbreaker.config.CircuitBreakerConfig;
import com.systemdesign.circuitbreaker.core.CircuitBreaker;
import com.systemdesign.circuitbreaker.core.CircuitBreakerRegistry;
import com.systemdesign.circuitbreaker.core.SlidingWindowType;

import java.time.Clock;
import java.time.Duration;
import java.util.concurrent.atomic.AtomicBoolean;

public class CircuitBreakerDemo {
    public static void main(String[] args) throws InterruptedException {
        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
                .failureRateThreshold(50.0f)
                .minimumNumberOfCalls(4)
                .slidingWindow(SlidingWindowType.COUNT_BASED, 4)
                .waitDurationInOpenState(Duration.ofSeconds(2))
                .permittedNumberOfCallsInHalfOpenState(2)
                .build();

        CircuitBreakerRegistry registry = new CircuitBreakerRegistry(config, Clock.systemUTC());
        CircuitBreaker paymentBreaker = registry.circuitBreaker("PaymentGateway");

        paymentBreaker.addEventListener((name, from, to) ->
                System.out.printf("[EVENT] CircuitBreaker '%s' transitioned from %s -> %s%n", name, from, to));

        AtomicBoolean downstreamHealthy = new AtomicBoolean(false);

        // Simulate 6 requests while downstream is failing
        for (int i = 1; i <= 6; i++) {
            int reqId = i;
            String response = paymentBreaker.executeWithFallback(
                    () -> {
                        if (!downstreamHealthy.get()) {
                            throw new RuntimeException("503 Service Unavailable");
                        }
                        return "Payment Processed #" + reqId;
                    },
                    throwable -> "Fallback Response #" + reqId + " (" + throwable.getClass().getSimpleName() + ")"
            );
            System.out.println("Call " + reqId + ": " + response + " | State: " + paymentBreaker.getState());
        }

        System.out.println("\n--- Waiting 2.1 seconds for OPEN timer to elapse & healing downstream ---\n");
        Thread.sleep(2100);
        downstreamHealthy.set(true);

        // Probe calls in HALF_OPEN should transition the circuit back to CLOSED
        for (int i = 7; i <= 10; i++) {
            int reqId = i;
            String response = paymentBreaker.executeWithFallback(
                    () -> "Payment Processed #" + reqId,
                    throwable -> "Fallback Response #" + reqId
            );
            System.out.println("Call " + reqId + ": " + response + " | State: " + paymentBreaker.getState());
        }
    }
}
```

<!-- tabs:end -->

---

## 6. Complexity Analysis & Interview Follow-Ups

### Time & Space Complexity
* **Permission Check (`acquirePermission`):** $O(1)$ time using non-blocking `AtomicReference` / `AtomicInteger` CAS loops.
* **Metric Recording (`recordSuccess` / `recordFailure`):** $O(1)$ amortized time for both `CountBasedSlidingWindow` (circular `BitSet`) and `TimeBasedSlidingWindow` (epoch-indexed bucket array).
* **Space Complexity:** $O(W)$ where $W$ is `slidingWindowSize`. A count-based window of size $10,000$ uses roughly $1.25\text{ KB}$ of memory (`BitSet`).

### Common Senior/Staff Interview Follow-Ups
1. **How do you handle Slow Calls (Latency Degradation)?**
    * Add a `slowCallDurationThreshold` and `slowCallRateThreshold` to `CircuitBreakerConfig`. Since `onSuccess(long durationNanos)` already receives execution duration, we can track slow calls in a parallel `SlidingWindow` and trip the circuit if slow calls exceed the threshold even when no exceptions are thrown.
2. **How do you prevent a Thundering Herd when transitioning from `OPEN` to `HALF_OPEN`?**
    * In `HalfOpenState`, `permittedCallsRemaining` uses an `AtomicInteger` with `compareAndSet`. If 1,000 concurrent threads arrive at the exact millisecond `openUntil` expires, only the first `permittedNumberOfCallsInHalfOpenState` threads succeed in decrementing the counter; the remaining threads immediately fail fast with `CircuitBreakerOpenException`.
3. **Distributed Circuit Breaker vs. Local (In-Memory) Circuit Breaker?**
    * **Local (standard):** Best for low latency and zero external dependencies. Each microservice pod maintains its own state.
    * **Distributed (Redis/Lua scripts):** Needed when downstream rate limits or global quotas are strict across a large fleet of upstream pods, trading extra network latency for global state consistency.