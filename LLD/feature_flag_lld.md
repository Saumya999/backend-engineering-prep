# Low-Level Design (LLD): Enterprise Feature Flag Management System

## 1. Problem Statement & Requirements

A **Feature Flag (Feature Toggle) System** allows engineering teams to decouple feature deployment from feature release. By dynamically evaluating rules at runtime, teams can perform canary rollouts, A/B testing, kill switches, and user-targeted releases without redeploying code.

### 1.1 Functional Requirements
1. **Flag Management:** Create, update, enable/disable, and archive feature flags.
2. **Dynamic Evaluation:** Evaluate whether a flag is active (or return a multivariate variant) for a given `EvaluationContext` (e.g., `userId`, `email`, `country`, `appVersion`, `planTier`).
3. **Targeting Rules:** Support complex rule matching (e.g., `EQUALS`, `IN`, `GREATER_THAN`, `REGEX_MATCH`, `SEMVER_GREATER_THAN`).
4. **Percentage Rollouts (Sticky Bucketing):** Deterministic percentage-based rollouts (e.g., roll out to 20% of users) ensuring the *same user* consistently gets the same result across sessions.
5. **Multivariate Flags:** Support returning strings, numbers, JSON payloads, or booleans (not just `true`/`false`).
6. **Prerequisites / Dependencies:** Flag B can only evaluate to active if Flag A evaluates to a specific variant.
7. **Audit Logging:** Track who changed what rule and when for compliance and debugging.

### 1.2 Non-Functional Requirements
* **Ultra-Low Latency ($< 1\text{ms}$):** Evaluations happen in the hot path of application requests; evaluation must be strictly in-memory with zero network I/O during evaluation.
* **High Availability & Resilience:** If the central flag server goes down, client SDKs must fall back gracefully to cached states or default values.
* **Thread Safety:** Safe for concurrent evaluation and background rule updates across multi-threaded JVM services.
* **Extensibility:** Easy to plug in new operators, hashing algorithms, or storage backends without modifying core evaluation logic.

---

## 2. Core Design Choices & Trade-offs

| Decision Area | Choice Made | Why (Rationale) | Trade-offs |
| :--- | :--- | :--- | :--- |
| **Evaluation Location** | **Local In-Memory Evaluation** (Push/Poll sync) | Achieves sub-millisecond ($O(R \cdot C)$) evaluation without network round-trips per request. | Eventual consistency (few seconds delay on flag updates); higher client memory footprint. |
| **Concurrency Control** | **Copy-On-Write / AtomicReference Swap** | Readers never acquire locks during flag evaluation; background threads atomically swap the immutable snapshot. | Slightly higher GC pressure during rule updates (mitigated since updates are infrequent compared to reads). |
| **Sticky Bucketing** | **MurmurHash3 (32-bit) + Modulo 10,000** | Uniform distribution, non-cryptographic (blazingly fast), and supports $0.01\%$ rollout granularity. | Not cryptographically secure (acceptable since bucketing isn't a security boundary). |
| **Rule Composition** | **Composite & Specification Pattern** | Allows arbitrary nesting of `AND` / `OR` / `NOT` conditions cleanly without rigid database schemas. | Deeply nested rule trees require recursion depth limits to prevent stack overflow. |
| **Storage Schema** | **Hybrid Relational + JSONB** | Relational tables enforce strong consistency for Flag metadata/Audit logs, while JSONB stores flexible rule ASTs. | Querying inside nested rule conditions via SQL is harder (though rarely needed at runtime). |

---

## 3. Design Patterns Applied

1. **Strategy Pattern (`OperatorStrategy`, `HashingStrategy`):**
    * *Where:* Rule condition operators (`EQUALS`, `IN`, `REGEX`, `SEMVER`) and rollout bucketing algorithms.
    * *Why:* Encapsulates varying algorithms behind clean interfaces, allowing new operators (e.g., `GEO_DISTANCE`) to be added via the Open/Closed Principle without touching the evaluation engine.
2. **Composite Pattern (`RuleExpression`, `AndExpression`, `OrExpression`, `ConditionExpression`):**
    * *Where:* Representing targeting rule trees.
    * *Why:* Treats individual attribute conditions and logical groups uniformly, enabling arbitrary boolean expressions like `(Country == 'IN' AND Plan == 'PRO') OR BetaTester == true`.
3. **Chain of Responsibility (`EvaluationStep` / Pipeline):**
    * *Where:* The flag evaluation lifecycle: *Kill-Switch Check $\rightarrow$ Prerequisite Check $\rightarrow$ Targeting Rules $\rightarrow$ Percentage Rollout $\rightarrow$ Default Fallback*.
    * *Why:* Decouples evaluation stages so each step has a single responsibility and can short-circuit immediately when a match occurs.
4. **Builder Pattern (`EvaluationContext.Builder`, `FeatureFlag.Builder`):**
    * *Where:* Constructing immutable context objects and complex feature flag definitions.
    * *Why:* Ensures thread-safety via immutability while avoiding telescoping constructors.
5. **Observer / Event Listener Pattern (`FlagChangeListener`):**
    * *Where:* Notifying local caches, metrics collectors, and audit loggers when a flag configuration changes.
    * *Why:* Decouples state mutation from side effects (cache invalidation, Prometheus counters, audit trails).
6. **Singleton / Facade (`FeatureFlagClient`):**
    * *Where:* Entry point exposed to application developers (`client.getBooleanValue("new-checkout", ctx, false)`).
    * *Why:* Hides internal complexity (hashing, rule trees, snapshot synchronization, fallback handling) behind a simple, safe API.

---

## 4. Visual Architecture & Diagrams

> *Note: All diagrams use adaptive pastel fills with high-contrast dark text and medium-weight strokes so they render crisply on both Light and Dark themes.*

### 4.1 High-Level Class Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#e0f2fe', 'primaryTextColor': '#0f172a', 'primaryBorderColor': '#0284c7', 'lineColor': '#64748b', 'secondaryColor': '#fef3c7', 'tertiaryColor': '#dcfce7'}}}%%
classDiagram
    direction TB

    class FeatureFlagClient {
        -FlagRepository repository
        -EvaluationEngine engine
        -AuditLogger auditLogger
        +boolean evaluateBoolean(String key, EvaluationContext ctx, boolean fallback)
        +String evaluateString(String key, EvaluationContext ctx, String fallback)
        +EvaluationResult~T~ evaluateDetail(String key, EvaluationContext ctx, T fallback)
    }

    class EvaluationEngine {
        -HashingStrategy hashingStrategy
        -OperatorRegistry operatorRegistry
        +EvaluationResult~T~ evaluate(FeatureFlag flag, EvaluationContext ctx, FlagRepository repo)
        -Variant selectRolloutVariant(RolloutStrategy rollout, EvaluationContext ctx, String flagSalt)
    }

    class FeatureFlag {
        -String key
        -boolean enabled
        -String salt
        -List~Prerequisite~ prerequisites
        -List~TargetingRule~ rules
        -RolloutStrategy defaultRollout
        -String offVariantId
        -Map~String, Variant~ variants
        -long version
    }

    class EvaluationContext {
        -String targetingKey
        -Map~String, Object~ attributes
        +Optional~Object~ getAttribute(String key)
        +String getTargetingKey()
    }

    class TargetingRule {
        -String id
        -int priority
        -RuleExpression expression
        -RolloutStrategy rollout
    }

    class RuleExpression {
        <<interface>>
        +boolean matches(EvaluationContext ctx, OperatorRegistry registry)
    }

    class AndExpression {
        -List~RuleExpression~ children
        +boolean matches(EvaluationContext ctx, OperatorRegistry registry)
    }

    class OrExpression {
        -List~RuleExpression~ children
        +boolean matches(EvaluationContext ctx, OperatorRegistry registry)
    }

    class ConditionExpression {
        -String attributeKey
        -OperatorType operator
        -List~Object~ targetValues
        +boolean matches(EvaluationContext ctx, OperatorRegistry registry)
    }

    class OperatorStrategy {
        <<interface>>
        +boolean apply(Object actualValue, List~Object~ targetValues)
    }

    class HashingStrategy {
        <<interface>>
        +int computeBucket(String salt, String targetingKey, int totalBuckets)
    }

    class RolloutStrategy {
        -List~WeightedVariant~ allocations
        -String bucketByAttribute
    }

    FeatureFlagClient --> EvaluationEngine : delegates
    FeatureFlagClient --> FlagRepository : reads snapshot
    EvaluationEngine --> HashingStrategy : uses
    EvaluationEngine --> OperatorStrategy : resolves via registry
    EvaluationEngine ..> EvaluationContext : inspects
    FeatureFlag *-- TargetingRule : contains
    FeatureFlag *-- RolloutStrategy : fallback rollout
    TargetingRule *-- RuleExpression : guarded by
    TargetingRule *-- RolloutStrategy : routes to
    RuleExpression <|.. AndExpression : implements
    RuleExpression <|.. OrExpression : implements
    RuleExpression <|.. ConditionExpression : implements
    AndExpression o-- RuleExpression : aggregates
    OrExpression o-- RuleExpression : aggregates

    style FeatureFlagClient fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#0f172a
    style EvaluationEngine fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#0f172a
    style FeatureFlag fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a
    style EvaluationContext fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#0f172a
    style RuleExpression fill:#ffe4e6,stroke:#e11d48,stroke-width:2px,color:#0f172a
    style OperatorStrategy fill:#e0e7ff,stroke:#4f46e5,stroke-width:2px,color:#0f172a
    style HashingStrategy fill:#e0e7ff,stroke:#4f46e5,stroke-width:2px,color:#0f172a
```

---

### 4.2 Evaluation Sequence Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'actorBkg': '#dbeafe', 'actorBorder': '#2563eb', 'actorTextColor': '#0f172a', 'signalColor': '#64748b', 'signalTextColor': '#475569', 'noteBkgColor': '#fef3c7', 'noteBorderColor': '#d97706', 'noteTextColor': '#0f172a'}}}%%
sequenceDiagram
    autonumber
    actor App as Application Service
    participant Client as FeatureFlagClient
    participant Repo as InMemoryFlagRepository
    participant Engine as EvaluationEngine
    participant Hasher as MurmurHash3Strategy

    App->>Client: evaluateBoolean("checkout-v2", context, false)
    Client->>Repo: getFlag("checkout-v2")
    Repo-->>Client: Optional<FeatureFlag> (Atomic Snapshot)

    alt Flag Not Found
        Client-->>App: return fallback (false)
    else Flag Exists
        Client->>Engine: evaluate(flag, context, repo)
        
        alt !flag.isEnabled() (Kill Switch Active)
            Engine-->>Client: EvaluationResult(offVariant, REASON_DISABLED)
        else Flag Enabled
            Engine->>Engine: Verify Prerequisites recursively
            loop For each TargetingRule (Ordered by Priority)
                Engine->>Engine: rule.matches(context)
                opt Rule Matches
                    Engine->>Hasher: computeBucket(flag.salt, bucketKey, 10000)
                    Hasher-->>Engine: bucket (0..9999)
                    Engine-->>Client: EvaluationResult(selectedVariant, REASON_RULE_MATCH)
                end
            end
            Note over Engine,Hasher: No targeting rules matched -> Default Rollout
            Engine->>Hasher: computeBucket(flag.salt, bucketKey, 10000)
            Hasher-->>Engine: bucket (0..9999)
            Engine-->>Client: EvaluationResult(defaultVariant, REASON_DEFAULT_ROLLOUT)
        end
        Client-->>App: return typed value
    end
```

---

### 4.3 Database Entity-Relationship Diagram (ERD)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#e0f2fe', 'primaryTextColor': '#0f172a', 'primaryBorderColor': '#0284c7', 'lineColor': '#64748b'}}}%%
erDiagram
    ENVIRONMENTS ||--o{ FEATURE_FLAGS : "scopes"
    FEATURE_FLAGS ||--o{ FLAG_VARIANTS : "defines"
    FEATURE_FLAGS ||--o{ TARGETING_RULES : "contains"
    FEATURE_FLAGS ||--o{ FLAG_PREREQUISITES : "depends_on"
    FEATURE_FLAGS ||--o{ AUDIT_LOGS : "tracks"
    TARGETING_RULES ||--o{ RULE_ALLOCATIONS : "distributes"
    FLAG_VARIANTS ||--o{ RULE_ALLOCATIONS : "assigned_to"

    ENVIRONMENTS {
        uuid id PK
        varchar name UK "e.g., dev, staging, prod"
        varchar sdk_key UK "Hashed API key for SDK sync"
        timestamp created_at
    }

    FEATURE_FLAGS {
        uuid id PK
        uuid environment_id FK
        varchar flag_key "Unique per environment"
        varchar name
        text description
        boolean is_enabled "Master kill-switch"
        varchar salt "UUID salt for sticky hashing"
        uuid off_variant_id FK
        uuid default_variant_id FK
        bigint version "Optimistic locking & sync delta"
        timestamp updated_at
    }

    FLAG_VARIANTS {
        uuid id PK
        uuid flag_id FK
        varchar variant_key "e.g., control, treatment_a"
        varchar value_type "BOOLEAN, STRING, NUMBER, JSON"
        text payload "Serialized value"
    }

    TARGETING_RULES {
        uuid id PK
        uuid flag_id FK
        int priority "Lower executes first"
        varchar description
        jsonb condition_ast "Serialized RuleExpression tree"
    }

    RULE_ALLOCATIONS {
        uuid id PK
        uuid rule_id FK
        uuid variant_id FK
        int weight_bps "0 to 10000 basis points (0.01%)"
    }

    FLAG_PREREQUISITES {
        uuid id PK
        uuid flag_id FK
        uuid required_flag_id FK
        uuid required_variant_id FK
    }

    AUDIT_LOGS {
        uuid id PK
        uuid flag_id FK
        varchar actor_email
        varchar action "CREATED, TOGGLED, RULE_UPDATED"
        jsonb diff_snapshot "Before and After state"
        timestamp created_at
    }
```

---

## 5. Complete Java Implementation (Multi-Module / Multi-Tab Codebase)

Below is the production-ready Java 17+ implementation organized cleanly by domain package.

### Tab 1: `DomainModels.java` (Core Entities & Value Objects)

```java
package com.example.featureflag.model;

import java.util.*;

public enum EvaluationReason {
    DISABLED,
    PREREQUISITE_FAILED,
    TARGETING_MATCH,
    DEFAULT_ROLLOUT,
    FLAG_NOT_FOUND,
    ERROR_FALLBACK
}

public record Variant<T>(String id, String key, T value) {}

public record WeightedVariant(String variantId, int weightBasisPoints) {
    public WeightedVariant {
        if (weightBasisPoints < 0 || weightBasisPoints > 10_000) {
            throw new IllegalArgumentException("Weight must be between 0 and 10000 basis points");
        }
    }
}

public record RolloutStrategy(List<WeightedVariant> allocations, String bucketByAttribute) {
    public RolloutStrategy {
        int total = allocations.stream().mapToInt(WeightedVariant::weightBasisPoints).sum();
        if (!allocations.isEmpty() && total != 10_000) {
            throw new IllegalArgumentException("Rollout allocations must sum to exactly 10,000 bps (100%)");
        }
        allocations = List.copyOf(allocations);
    }
}

public record Prerequisite(String requiredFlagKey, String requiredVariantKey) {}

public record EvaluationResult<T>(
        T value,
        String variantKey,
        EvaluationReason reason,
        String matchedRuleId
) {
    public static <T> EvaluationResult<T> fallback(T defaultValue, EvaluationReason reason) {
        return new EvaluationResult<>(defaultValue, "FALLBACK", reason, null);
    }
}

public final class EvaluationContext {
    private final String targetingKey;
    private final Map<String, Object> attributes;

    private EvaluationContext(Builder builder) {
        this.targetingKey = Objects.requireNonNull(builder.targetingKey, "targetingKey is required");
        this.attributes = Collections.unmodifiableMap(new HashMap<>(builder.attributes));
    }

    public String getTargetingKey() {
        return targetingKey;
    }

    public Optional<Object> getAttribute(String key) {
        if ("targetingKey".equals(key)) {
            return Optional.of(targetingKey);
        }
        return Optional.ofNullable(attributes.get(key));
    }

    public static Builder builder(String targetingKey) {
        return new Builder(targetingKey);
    }

    public static class Builder {
        private final String targetingKey;
        private final Map<String, Object> attributes = new HashMap<>();

        public Builder(String targetingKey) {
            this.targetingKey = targetingKey;
        }

        public Builder withAttribute(String key, Object value) {
            if (key != null && value != null) {
                this.attributes.put(key, value);
            }
            return this;
        }

        public EvaluationContext build() {
            return new EvaluationContext(this);
        }
    }
}
```

---

### Tab 2: `RuleExpressions.java` (Composite Pattern for Targeting Rules)

```java
package com.example.featureflag.rules;

import com.example.featureflag.model.EvaluationContext;
import com.example.featureflag.model.RolloutStrategy;
import com.example.featureflag.operators.OperatorRegistry;
import com.example.featureflag.operators.OperatorType;

import java.util.List;
import java.util.Objects;

public interface RuleExpression {
    boolean matches(EvaluationContext context, OperatorRegistry registry);
}

public record AndExpression(List<RuleExpression> children) implements RuleExpression {
    public AndExpression {
        children = List.copyOf(children);
    }

    @Override
    public boolean matches(EvaluationContext context, OperatorRegistry registry) {
        for (RuleExpression child : children) {
            if (!child.matches(context, registry)) {
                return false; // Short-circuit AND
            }
        }
        return true;
    }
}

public record OrExpression(List<RuleExpression> children) implements RuleExpression {
    public OrExpression {
        children = List.copyOf(children);
    }

    @Override
    public boolean matches(EvaluationContext context, OperatorRegistry registry) {
        for (RuleExpression child : children) {
            if (child.matches(context, registry)) {
                return true; // Short-circuit OR
            }
        }
        return false;
    }
}

public record NotExpression(RuleExpression target) implements RuleExpression {
    @Override
    public boolean matches(EvaluationContext context, OperatorRegistry registry) {
        return !target.matches(context, registry);
    }
}

public record ConditionExpression(
        String attributeKey,
        OperatorType operator,
        List<Object> targetValues
) implements RuleExpression {
    public ConditionExpression {
        Objects.requireNonNull(attributeKey);
        Objects.requireNonNull(operator);
        targetValues = List.copyOf(targetValues);
    }

    @Override
    public boolean matches(EvaluationContext context, OperatorRegistry registry) {
        return context.getAttribute(attributeKey)
                .map(actualVal -> registry.getStrategy(operator).apply(actualVal, targetValues))
                .orElse(false);
    }
}

public record TargetingRule(
        String id,
        int priority,
        RuleExpression expression,
        RolloutStrategy rollout
) implements Comparable<TargetingRule> {
    @Override
    public int compareTo(TargetingRule other) {
        return Integer.compare(this.priority, other.priority);
    }
}
```

---

### Tab 3: `Operators.java` (Strategy Pattern for Rule Conditions)

```java
package com.example.featureflag.operators;

import java.util.EnumMap;
import java.util.List;
import java.util.Map;
import java.util.regex.Pattern;

public enum OperatorType {
    EQUALS,
    IN,
    GREATER_THAN,
    LESS_THAN,
    REGEX_MATCH,
    SEMVER_GREATER_THAN_OR_EQUAL
}

@FunctionalInterface
public interface OperatorStrategy {
    boolean apply(Object actualValue, List<Object> targetValues);
}

public class OperatorRegistry {
    private final Map<OperatorType, OperatorStrategy> strategies = new EnumMap<>(OperatorType.class);

    public OperatorRegistry() {
        registerDefaultStrategies();
    }

    public void register(OperatorType type, OperatorStrategy strategy) {
        strategies.put(type, strategy);
    }

    public OperatorStrategy getStrategy(OperatorType type) {
        OperatorStrategy strategy = strategies.get(type);
        if (strategy == null) {
            throw new UnsupportedOperationException("No strategy registered for operator: " + type);
        }
        return strategy;
    }

    private void registerDefaultStrategies() {
        register(OperatorType.EQUALS, (actual, targets) ->
                !targets.isEmpty() && String.valueOf(actual).equals(String.valueOf(targets.get(0)))
        );

        register(OperatorType.IN, (actual, targets) -> {
            String actualStr = String.valueOf(actual);
            return targets.stream().anyMatch(t -> actualStr.equals(String.valueOf(t)));
        });

        register(OperatorType.GREATER_THAN, (actual, targets) -> {
            if (targets.isEmpty() || !(actual instanceof Number actualNum) || !(targets.get(0) instanceof Number targetNum)) {
                return false;
            }
            return actualNum.doubleValue() > targetNum.doubleValue();
        });

        register(OperatorType.LESS_THAN, (actual, targets) -> {
            if (targets.isEmpty() || !(actual instanceof Number actualNum) || !(targets.get(0) instanceof Number targetNum)) {
                return false;
            }
            return actualNum.doubleValue() < targetNum.doubleValue();
        });

        register(OperatorType.REGEX_MATCH, (actual, targets) -> {
            if (targets.isEmpty()) return false;
            Pattern pattern = Pattern.compile(String.valueOf(targets.get(0)));
            return pattern.matcher(String.valueOf(actual)).matches();
        });

        register(OperatorType.SEMVER_GREATER_THAN_OR_EQUAL, (actual, targets) -> {
            if (targets.isEmpty()) return false;
            return compareSemver(String.valueOf(actual), String.valueOf(targets.get(0))) >= 0;
        });
    }

    private static int compareSemver(String v1, String v2) {
        String[] parts1 = v1.replaceAll("[^0-9.]", "").split("\\.");
        String[] parts2 = v2.replaceAll("[^0-9.]", "").split("\\.");
        int length = Math.max(parts1.length, parts2.length);
        for (int i = 0; i < length; i++) {
            int p1 = i < parts1.length && !parts1[i].isEmpty() ? Integer.parseInt(parts1[i]) : 0;
            int p2 = i < parts2.length && !parts2[i].isEmpty() ? Integer.parseInt(parts2[i]) : 0;
            if (p1 != p2) {
                return Integer.compare(p1, p2);
            }
        }
        return 0;
    }
}
```

---

### Tab 4: `HashingStrategy.java` (Sticky Bucketing with MurmurHash3)

```java
package com.example.featureflag.hashing;

import java.nio.charset.StandardCharsets;

public interface HashingStrategy {
    /**
     * Computes a deterministic bucket in range [0, totalBuckets - 1].
     */
    int computeBucket(String salt, String targetingKey, int totalBuckets);
}

public class MurmurHash3Strategy implements HashingStrategy {

    @Override
    public int computeBucket(String salt, String targetingKey, int totalBuckets) {
        String combinedKey = salt + ":" + targetingKey;
        byte[] data = combinedKey.getBytes(StandardCharsets.UTF_8);
        int hash = murmurhash3_x86_32(data, 0, data.length, 0);
        // Convert signed 32-bit int to unsigned positive value before modulo
        long unsignedHash = hash & 0xFFFFFFFFL;
        return (int) (unsignedHash % totalBuckets);
    }

    /**
     * Standard 32-bit MurmurHash3 implementation (Austin Appleby).
     */
    private int murmurhash3_x86_32(byte[] data, int offset, int len, int seed) {
        final int c1 = 0xcc9e2d51;
        final int c2 = 0x1b873593;
        int h1 = seed;
        int roundedEnd = offset + (len & 0xfffffffc); // round down to 4 byte block

        for (int i = offset; i < roundedEnd; i += 4) {
            int k1 = (data[i] & 0xff)
                    | ((data[i + 1] & 0xff) << 8)
                    | ((data[i + 2] & 0xff) << 16)
                    | (data[i + 3] << 24);
            k1 *= c1;
            k1 = Integer.rotateLeft(k1, 15);
            k1 *= c2;

            h1 ^= k1;
            h1 = Integer.rotateLeft(h1, 13);
            h1 = h1 * 5 + 0xe6546b64;
        }

        int k1 = 0;
        switch (len & 0x03) {
            case 3:
                k1 = (data[roundedEnd + 2] & 0xff) << 16;
            case 2:
                k1 |= (data[roundedEnd + 1] & 0xff) << 8;
            case 1:
                k1 |= (data[roundedEnd] & 0xff);
                k1 *= c1;
                k1 = Integer.rotateLeft(k1, 15);
                k1 *= c2;
                h1 ^= k1;
        }

        h1 ^= len;
        h1 ^= (h1 >>> 16);
        h1 *= 0x85ebca6b;
        h1 ^= (h1 >>> 13);
        h1 *= 0xc2b2ae35;
        h1 ^= (h1 >>> 16);

        return h1;
    }
}
```

---

### Tab 5: `FeatureFlagAggregate.java` & `FlagRepository.java` (Thread-Safe Snapshot Store)

```java
package com.example.featureflag.store;

import com.example.featureflag.model.Prerequisite;
import com.example.featureflag.model.RolloutStrategy;
import com.example.featureflag.model.Variant;
import com.example.featureflag.rules.TargetingRule;

import java.util.*;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.concurrent.atomic.AtomicReference;

public final class FeatureFlag {
    private final String key;
    private final boolean enabled;
    private final String salt;
    private final List<Prerequisite> prerequisites;
    private final List<TargetingRule> rules;
    private final RolloutStrategy defaultRollout;
    private final String offVariantId;
    private final Map<String, Variant<?>> variants;
    private final long version;

    private FeatureFlag(Builder builder) {
        this.key = Objects.requireNonNull(builder.key);
        this.enabled = builder.enabled;
        this.salt = builder.salt != null ? builder.salt : builder.key;
        this.prerequisites = List.copyOf(builder.prerequisites);
        
        List<TargetingRule> sortedRules = new ArrayList<>(builder.rules);
        Collections.sort(sortedRules);
        this.rules = Collections.unmodifiableList(sortedRules);
        
        this.defaultRollout = Objects.requireNonNull(builder.defaultRollout);
        this.offVariantId = Objects.requireNonNull(builder.offVariantId);
        this.variants = Collections.unmodifiableMap(new HashMap<>(builder.variants));
        this.version = builder.version;
    }

    public String getKey() { return key; }
    public boolean isEnabled() { return enabled; }
    public String getSalt() { return salt; }
    public List<Prerequisite> getPrerequisites() { return prerequisites; }
    public List<TargetingRule> getRules() { return rules; }
    public RolloutStrategy getDefaultRollout() { return defaultRollout; }
    public String getOffVariantId() { return offVariantId; }
    public Variant<?> getVariant(String id) { return variants.get(id); }
    public long getVersion() { return version; }

    public static Builder builder(String key) {
        return new Builder(key);
    }

    public static class Builder {
        private final String key;
        private boolean enabled = true;
        private String salt;
        private final List<Prerequisite> prerequisites = new ArrayList<>();
        private final List<TargetingRule> rules = new ArrayList<>();
        private RolloutStrategy defaultRollout;
        private String offVariantId;
        private final Map<String, Variant<?>> variants = new HashMap<>();
        private long version = 1L;

        public Builder(String key) { this.key = key; }
        public Builder enabled(boolean enabled) { this.enabled = enabled; return this; }
        public Builder salt(String salt) { this.salt = salt; return this; }
        public Builder addPrerequisite(Prerequisite p) { this.prerequisites.add(p); return this; }
        public Builder addRule(TargetingRule r) { this.rules.add(r); return this; }
        public Builder defaultRollout(RolloutStrategy r) { this.defaultRollout = r; return this; }
        public Builder offVariantId(String id) { this.offVariantId = id; return this; }
        public Builder addVariant(Variant<?> v) { this.variants.put(v.id(), v); return this; }
        public Builder version(long v) { this.version = v; return this; }
        public FeatureFlag build() { return new FeatureFlag(this); }
    }
}

@FunctionalInterface
public interface FlagChangeListener {
    void onFlagsUpdated(Map<String, FeatureFlag> newSnapshot);
}

public class InMemoryFlagRepository {
    // Lock-free reads via atomic immutable map swap
    private final AtomicReference<Map<String, FeatureFlag>> snapshotRef =
            new AtomicReference<>(Collections.emptyMap());
    private final List<FlagChangeListener> listeners = new CopyOnWriteArrayList<>();

    public Optional<FeatureFlag> getFlag(String key) {
        return Optional.ofNullable(snapshotRef.get().get(key));
    }

    public void replaceAll(Map<String, FeatureFlag> updatedFlags) {
        Map<String, FeatureFlag> immutableCopy = Collections.unmodifiableMap(new HashMap<>(updatedFlags));
        snapshotRef.set(immutableCopy);
        listeners.forEach(listener -> listener.onFlagsUpdated(immutableCopy));
    }

    public void upsertFlag(FeatureFlag flag) {
        snapshotRef.updateAndGet(current -> {
            Map<String, FeatureFlag> next = new HashMap<>(current);
            next.put(flag.getKey(), flag);
            return Collections.unmodifiableMap(next);
        });
        listeners.forEach(listener -> listener.onFlagsUpdated(snapshotRef.get()));
    }

    public void addListener(FlagChangeListener listener) {
        listeners.add(listener);
    }
}
```

---

### Tab 6: `EvaluationEngine.java` & `FeatureFlagClient.java` (Evaluation Pipeline & SDK Facade)

```java
package com.example.featureflag.engine;

import com.example.featureflag.hashing.HashingStrategy;
import com.example.featureflag.hashing.MurmurHash3Strategy;
import com.example.featureflag.model.*;
import com.example.featureflag.operators.OperatorRegistry;
import com.example.featureflag.rules.TargetingRule;
import com.example.featureflag.store.FeatureFlag;
import com.example.featureflag.store.InMemoryFlagRepository;

import java.util.HashSet;
import java.util.Optional;
import java.util.Set;

public class EvaluationEngine {
    private static final int TOTAL_BUCKETS = 10_000;
    private final HashingStrategy hashingStrategy;
    private final OperatorRegistry operatorRegistry;

    public EvaluationEngine(HashingStrategy hashingStrategy, OperatorRegistry operatorRegistry) {
        this.hashingStrategy = hashingStrategy;
        this.operatorRegistry = operatorRegistry;
    }

    @SuppressWarnings("unchecked")
    public <T> EvaluationResult<T> evaluate(
            FeatureFlag flag,
            EvaluationContext context,
            InMemoryFlagRepository repository,
            T fallbackValue,
            Class<T> expectedType
    ) {
        return evaluateInternal(flag, context, repository, fallbackValue, expectedType, new HashSet<>());
    }

    @SuppressWarnings("unchecked")
    private <T> EvaluationResult<T> evaluateInternal(
            FeatureFlag flag,
            EvaluationContext context,
            InMemoryFlagRepository repository,
            T fallbackValue,
            Class<T> expectedType,
            Set<String> visitedFlags
    ) {
        // Guard against circular prerequisites (Flag A -> Flag B -> Flag A)
        if (!visitedFlags.add(flag.getKey())) {
            throw new IllegalStateException("Circular prerequisite detected involving flag: " + flag.getKey());
        }

        // Step 1: Master Kill-Switch Check
        if (!flag.isEnabled()) {
            Variant<?> offVariant = flag.getVariant(flag.getOffVariantId());
            return buildTypedResult(offVariant, EvaluationReason.DISABLED, null, fallbackValue, expectedType);
        }

        // Step 2: Prerequisites Check
        for (Prerequisite prereq : flag.getPrerequisites()) {
            Optional<FeatureFlag> prereqFlagOpt = repository.getFlag(prereq.requiredFlagKey());
            if (prereqFlagOpt.isEmpty()) {
                Variant<?> offVariant = flag.getVariant(flag.getOffVariantId());
                return buildTypedResult(offVariant, EvaluationReason.PREREQUISITE_FAILED, null, fallbackValue, expectedType);
            }
            EvaluationResult<Object> prereqResult = evaluateInternal(
                    prereqFlagOpt.get(), context, repository, null, Object.class, visitedFlags
            );
            if (!prereq.requiredVariantKey().equals(prereqResult.variantKey())) {
                Variant<?> offVariant = flag.getVariant(flag.getOffVariantId());
                return buildTypedResult(offVariant, EvaluationReason.PREREQUISITE_FAILED, null, fallbackValue, expectedType);
            }
        }

        // Step 3: Evaluate Targeting Rules in Priority Order
        for (TargetingRule rule : flag.getRules()) {
            if (rule.expression().matches(context, operatorRegistry)) {
                Variant<?> selected = selectVariantFromRollout(flag, rule.rollout(), context);
                return buildTypedResult(selected, EvaluationReason.TARGETING_MATCH, rule.id(), fallbackValue, expectedType);
            }
        }

        // Step 4: Default Rollout Allocation
        Variant<?> defaultSelected = selectVariantFromRollout(flag, flag.getDefaultRollout(), context);
        return buildTypedResult(defaultSelected, EvaluationReason.DEFAULT_ROLLOUT, null, fallbackValue, expectedType);
    }

    private Variant<?> selectVariantFromRollout(FeatureFlag flag, RolloutStrategy rollout, EvaluationContext context) {
        if (rollout.allocations().size() == 1) {
            return flag.getVariant(rollout.allocations().get(0).variantId());
        }

        String bucketKey = rollout.bucketByAttribute() != null
                ? context.getAttribute(rollout.bucketByAttribute()).map(String::valueOf).orElse(context.getTargetingKey())
                : context.getTargetingKey();

        int bucket = hashingStrategy.computeBucket(flag.getSalt(), bucketKey, TOTAL_BUCKETS);
        int cumulativeWeight = 0;

        for (WeightedVariant allocation : rollout.allocations()) {
            cumulativeWeight += allocation.weightBasisPoints();
            if (bucket < cumulativeWeight) {
                return flag.getVariant(allocation.variantId());
            }
        }
        // Fallback to last allocation in case of edge rounding
        String lastId = rollout.allocations().get(rollout.allocations().size() - 1).variantId();
        return flag.getVariant(lastId);
    }

    private <T> EvaluationResult<T> buildTypedResult(
            Variant<?> variant,
            EvaluationReason reason,
            String ruleId,
            T fallbackValue,
            Class<T> expectedType
    ) {
        if (variant == null || !expectedType.isInstance(variant.value())) {
            return EvaluationResult.fallback(fallbackValue, EvaluationReason.ERROR_FALLBACK);
        }
        return new EvaluationResult<>(expectedType.cast(variant.value()), variant.key(), reason, ruleId);
    }
}

public class FeatureFlagClient {
    private final InMemoryFlagRepository repository;
    private final EvaluationEngine engine;

    public FeatureFlagClient(InMemoryFlagRepository repository) {
        this.repository = repository;
        this.engine = new EvaluationEngine(new MurmurHash3Strategy(), new OperatorRegistry());
    }

    public boolean getBoolean(String flagKey, EvaluationContext context, boolean defaultValue) {
        return evaluate(flagKey, context, defaultValue, Boolean.class).value();
    }

    public String getString(String flagKey, EvaluationContext context, String defaultValue) {
        return evaluate(flagKey, context, defaultValue, String.class).value();
    }

    public <T> EvaluationResult<T> evaluate(
            String flagKey,
            EvaluationContext context,
            T defaultValue,
            Class<T> type
    ) {
        try {
            return repository.getFlag(flagKey)
                    .map(flag -> engine.evaluate(flag, context, repository, defaultValue, type))
                    .orElseGet(() -> EvaluationResult.fallback(defaultValue, EvaluationReason.FLAG_NOT_FOUND));
        } catch (Exception ex) {
            // Resilient degradation: never crash host application on flag evaluation error
            return EvaluationResult.fallback(defaultValue, EvaluationReason.ERROR_FALLBACK);
        }
    }
}
```

---

### Tab 7: `FeatureFlagDemo.java` (End-to-End Execution & Verification)

```java
package com.example.featureflag;

import com.example.featureflag.engine.FeatureFlagClient;
import com.example.featureflag.model.*;
import com.example.featureflag.operators.OperatorType;
import com.example.featureflag.rules.*;
import com.example.featureflag.store.FeatureFlag;
import com.example.featureflag.store.InMemoryFlagRepository;

import java.util.List;

public class FeatureFlagDemo {
    public static void main(String[] args) {
        InMemoryFlagRepository repository = new InMemoryFlagRepository();
        FeatureFlagClient client = new FeatureFlagClient(repository);

        // 1. Define Variants
        Variant<Boolean> offVar = new Variant<>("v_off", "control", false);
        Variant<Boolean> onVar = new Variant<>("v_on", "treatment", true);

        // 2. Define Rule: Beta users in India (IN) OR users on app version >= 2.5.0 get 100% access
        RuleExpression ruleExpression = new OrExpression(List.of(
                new AndExpression(List.of(
                        new ConditionExpression("country", OperatorType.EQUALS, List.of("IN")),
                        new ConditionExpression("tier", OperatorType.IN, List.of("BETA", "ENTERPRISE"))
                )),
                new ConditionExpression("appVersion", OperatorType.SEMVER_GREATER_THAN_OR_EQUAL, List.of("2.5.0"))
        ));

        TargetingRule betaRule = new TargetingRule(
                "rule-beta-in",
                1,
                ruleExpression,
                new RolloutStrategy(List.of(new WeightedVariant("v_on", 10_000)), "targetingKey")
        );

        // 3. Default Rollout: 25% of remaining users get the feature
        RolloutStrategy defaultCanary = new RolloutStrategy(
                List.of(
                        new WeightedVariant("v_on", 2_500),
                        new WeightedVariant("v_off", 7_500)
                ),
                "targetingKey"
        );

        // 4. Register Flag
        FeatureFlag checkoutFlag = FeatureFlag.builder("smart-checkout-v2")
                .enabled(true)
                .salt("9f86d081-884c-4d65-9a2f")
                .addVariant(offVar)
                .addVariant(onVar)
                .offVariantId("v_off")
                .addRule(betaRule)
                .defaultRollout(defaultCanary)
                .build();

        repository.upsertFlag(checkoutFlag);

        // 5. Evaluate for Targeted Beta User in India
        EvaluationContext betaUser = EvaluationContext.builder("user-101")
                .withAttribute("country", "IN")
                .withAttribute("tier", "BETA")
                .withAttribute("appVersion", "2.1.0")
                .build();

        EvaluationResult<Boolean> res1 = client.evaluate("smart-checkout-v2", betaUser, false, Boolean.class);
        System.out.println("Beta User Result: " + res1);

        // 6. Evaluate for General User (Sticky Canary Rollout)
        EvaluationContext standardUser = EvaluationContext.builder("user-9942")
                .withAttribute("country", "US")
                .withAttribute("tier", "FREE")
                .withAttribute("appVersion", "2.0.0")
                .build();

        EvaluationResult<Boolean> res2 = client.evaluate("smart-checkout-v2", standardUser, false, Boolean.class);
        System.out.println("Standard User Result: " + res2);
    }
}
```

---

## 6. Interview Deep-Dive Follow-Ups

1. **How do you prevent circular dependencies in Prerequisites?**
    * *Validation at Write-Time:* Perform a Topological Sort / Cycle Detection (DFS) on the prerequisite DAG before persisting any flag update.
    * *Runtime Safeguard:* Track `Set<String> visitedFlags` in the call stack (as implemented in `EvaluationEngine.evaluateInternal`) to fail fast if corrupted data enters memory.
2. **How does the SDK stay in sync with the Control Plane at scale (10,000+ microservices)?**
    * **Server-Sent Events (SSE) / WebSockets + CDN:** The Control Plane publishes delta updates to a Redis Pub/Sub channel; edge streaming proxies push changes over persistent SSE connections to SDKs.
    * **Versioned Delta Polling Fallback:** If SSE disconnects, SDKs poll `/api/v1/flags?sinceVersion=42` with `ETag` caching via CDN.
3. **How do you handle high-volume analytics without slowing down evaluations?**
    * Evaluations push lightweight summary counters (`flagKey`, `variantKey`, `reason`, `minuteBucket`) into a bounded lock-free ring buffer (`Disruptor` or `ArrayBlockingQueue`). A background daemon flushes aggregated counts asynchronously every 10 seconds; if the buffer fills up, metrics are dropped rather than blocking request threads.