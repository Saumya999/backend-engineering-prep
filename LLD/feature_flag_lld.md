# Feature Flag System --- Low-Level Design (LLD)

**Language:** Java 21\
**Level:** Senior / Lead Backend Engineer (8--12 years)\
**Design style:** Extensible, testable, thread-safe, multi-tenant-ready\
**Primary goal:** Evaluate feature flags at runtime without redeploying
services.

------------------------------------------------------------------------

## 1. Problem Statement

Design a feature flag platform that allows an engineering or product
team to enable, disable, target, and gradually roll out application
features without deploying new application code.

Example:

A commerce platform is launching a new checkout experience. The team
wants to:

1.  Enable the new checkout only for internal users.
2.  Enable it for 5% of production users.
3.  Increase rollout to 25%, 50%, and 100%.
4.  Enable it only for users in India using Android.
5.  Disable it immediately if error rates increase.
6.  Keep the decision consistent for the same user across requests.
7.  Audit who changed a flag and when.
8.  Support multiple environments such as `dev`, `staging`, and `prod`.

An application should be able to evaluate a flag using a small API:

``` java
boolean enabled = featureFlagClient.isEnabled(
    "new-checkout",
    EvaluationContext.builder()
        .userId("user-123")
        .country("IN")
        .platform("ANDROID")
        .build(),
    false // safe default
);
```

The application must not need to call a remote management service for
every evaluation. The SDK should evaluate from a local, in-memory
snapshot and refresh that snapshot asynchronously.

## 2. Scope and Assumptions

### In scope

-   Boolean feature flags.
-   Per-environment flag configuration.
-   Targeting rules using user attributes.
-   Percentage rollout with deterministic bucketing.
-   Global enable/disable switch.
-   Safe default when a flag is missing or evaluation fails.
-   Local cache and asynchronous configuration refresh.
-   Audit history for administrative changes.
-   Optimistic concurrency for configuration updates.
-   Multi-instance application support.
-   REST management API and Java SDK interface.
-   Unit-testable evaluation logic.

### Out of scope for the first version

-   A full visual rule builder.
-   Complex arbitrary expression languages.
-   Real-time streaming updates using WebSockets.
-   Multivariate experiments and statistical significance analysis.
-   Mobile offline synchronization.
-   Automatic metric-based rollback.
-   Secret management.

These can be added without rewriting the core evaluator if the
interfaces are kept small.

## 3. Functional Requirements

  -----------------------------------------------------------------------
ID                                  Requirement
  ----------------------------------- -----------------------------------
FR-01                               Create, update, archive, and
retrieve a feature flag.

FR-02                               Configure a flag independently for
each environment.

FR-03                               Enable or disable a flag globally
in an environment.

FR-04                               Evaluate a flag using user and
request attributes.

FR-05                               Support ordered targeting rules.

FR-06                               Support percentage rollout with
stable user bucketing.

FR-07                               Return a caller-provided default if
the flag is unknown or evaluation
fails.

FR-08                               Refresh local configuration without
restarting application instances.

FR-09                               Record an audit event for every
administrative mutation.

FR-10                               Prevent stale administrators from
overwriting newer configuration.

FR-11                               Support safe rollback to a previous
configuration revision.

FR-12                               Expose evaluation reason and
matched rule for diagnostics.
  -----------------------------------------------------------------------

## 4. Non-Functional Requirements

  -----------------------------------------------------------------------
Area                                Requirement / Design target
  ----------------------------------- -----------------------------------
Evaluation latency                  In-process evaluation; target
sub-millisecond for ordinary rules.

Availability                        Evaluation continues using the last
known good snapshot if management
service is unavailable.

Consistency                         Same flag + environment + stable
subject + rollout salt gives the
same bucket.

Scalability                         Evaluation scales with application
instances; no central request per
evaluation.

Freshness                           Configuration propagation target
can be a few seconds; exact SLA
depends on refresh mechanism.

Safety                              Unknown flag, malformed rule, or
unavailable config must not
accidentally enable a feature.

Security                            Management APIs require
authentication, authorization, and
audit.

Observability                       Track refresh failures, snapshot
age, evaluation errors, and rule
match reasons.
  -----------------------------------------------------------------------

**Important design distinction:** Feature flag evaluation is on the
application request path; flag administration and configuration
distribution are control-plane operations. The data plane must remain
operational when the control plane is down.

------------------------------------------------------------------------

## 5. High-Level Architecture

``` mermaid
%%{init: {'theme':'base','themeVariables': {'primaryColor':'#DBEAFE','primaryTextColor':'#172554','primaryBorderColor':'#2563EB','lineColor':'#64748B','secondaryColor':'#DCFCE7','tertiaryColor':'#FCE7F3','fontFamily':'Arial'}}}%%
flowchart TB
    Admin["Product / Engineering Admin"]:::actor
    App["Business Application"]:::app
    SDK["Feature Flag Java SDK"]:::sdk
    Cache[("Local Immutable Snapshot")]:::cache
    Eval["Flag Evaluator"]:::core
    API["Management REST API"]:::api
    Service["Flag Management Service"]:::core
    DB[("PostgreSQL")]:::db
    Audit[("Audit History")]:::audit
    Refresh["Refresh / Polling Worker"]:::worker

    Admin --> API
    API --> Service
    Service --> DB
    Service --> Audit
    App --> SDK
    SDK --> Eval
    Eval --> Cache
    Refresh --> API
    Refresh --> Cache
    classDef actor fill:#FDE68A,stroke:#B45309,color:#78350F,stroke-width:2px;
    classDef app fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px;
    classDef sdk fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:2px;
    classDef cache fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px;
    classDef core fill:#FCE7F3,stroke:#DB2777,color:#831843,stroke-width:2px;
    classDef api fill:#CFFAFE,stroke:#0891B2,color:#164E63,stroke-width:2px;
    classDef db fill:#E0E7FF,stroke:#4F46E5,color:#312E81,stroke-width:2px;
    classDef audit fill:#FFEDD5,stroke:#EA580C,color:#7C2D12,stroke-width:2px;
    classDef worker fill:#F3F4F6,stroke:#4B5563,color:#111827,stroke-width:2px;
```

### Control plane vs data plane

**Control plane** - Admin UI / management API. - Authentication and
authorization. - Validation and persistence. - Revision management and
audit history. - Distribution of updated configuration.

**Data plane** - Java SDK embedded in each business service. - In-memory
immutable configuration snapshot. - Deterministic evaluator. - No
network request during ordinary flag evaluation.

This separation is the most important architectural choice. A temporary
outage in the management service must not add latency to every checkout
request.

## 6. Core Domain Model

A feature flag is a named capability. Its configuration is
environment-specific.

Example:

-   Flag key: `new-checkout`
-   Environment: `prod`
-   Enabled: `true`
-   Rollout: `25`
-   Rules:
    -   If `userId` is in the internal-user segment, enable.
    -   If `country == IN` and `platform == ANDROID`, enable.
    -   Otherwise, include 25% of subjects through deterministic
        bucketing.

### Domain concepts

Concept             Responsibility
  ------------------- --------------------------------------------------
FeatureFlag         Identity and metadata of a flag.
FlagConfiguration   Configuration for one flag in one environment.
TargetingRule       One ordered condition and its result.
Condition           Attribute/operator/value comparison.
Rollout             Percentage rollout parameters.
EvaluationContext   Runtime attributes supplied by the application.
EvaluationResult    Boolean result plus diagnostic reason.
FlagSnapshot        Immutable, versioned set of configurations.
AuditEvent          Who changed what, when, and from which revision.

### Domain relationship diagram

``` mermaid
%%{init: {'theme':'base','themeVariables': {'primaryColor':'#DBEAFE','primaryTextColor':'#172554','primaryBorderColor':'#2563EB','lineColor':'#64748B','secondaryColor':'#DCFCE7','tertiaryColor':'#FCE7F3','fontFamily':'Arial'}}}%%
classDiagram
    class FeatureFlag {
      +UUID id
      +String key
      +String description
      +FlagStatus status
    }
    class FlagConfiguration {
      +UUID id
      +String environment
      +boolean enabled
      +int rolloutPercentage
      +String salt
      +long version
    }
    class TargetingRule {
      +UUID id
      +int priority
      +boolean enabled
    }
    class Condition {
      +String attribute
      +Operator operator
      +String expectedValue
    }
    class EvaluationContext {
      +String subjectId
      +Map attributes
    }
    class EvaluationResult {
      +boolean enabled
      +EvaluationReason reason
      +String matchedRuleId
    }
    class FlagSnapshot {
      +long revision
      +Instant loadedAt
    }
    FeatureFlag "1" --> "*" FlagConfiguration : has environments
    FlagConfiguration "1" --> "*" TargetingRule : evaluates in order
    TargetingRule "1" --> "*" Condition : contains
    EvaluationContext ..> FlagConfiguration : input
    FlagSnapshot o--> "*" FlagConfiguration : contains
    FlagConfiguration ..> EvaluationResult : produces
```

**Why separate `FeatureFlag` from `FlagConfiguration`?** The flag key
and description are common metadata, while enabled state, targeting
rules, and rollout can differ by environment. Combining them would make
environment-specific changes awkward and would encourage duplicated flag
identities.

------------------------------------------------------------------------

## 7. Evaluation Order and Semantics

Evaluation order must be explicit and stable. This design uses the
following precedence:

1.  Flag absent → return caller's default.
2.  Flag archived → return caller's default or configured safe behavior;
    this design returns the caller's default.
3.  Configuration absent for requested environment → return caller's
    default.
4.  Configuration globally disabled → return `false`.
5.  First matching targeting rule → return that rule's result.
6.  Percentage rollout → compare deterministic bucket with rollout
    percentage.
7.  No rule matched and no rollout inclusion → return `false`.

The caller-provided default is used for unknown/unavailable
configuration. A configured global disable is an intentional business
decision and therefore returns `false`, even if the caller default is
`true`.

``` mermaid
%%{init: {'theme':'base','themeVariables': {'primaryColor':'#DBEAFE','primaryTextColor':'#172554','primaryBorderColor':'#2563EB','lineColor':'#64748B','secondaryColor':'#DCFCE7','tertiaryColor':'#FCE7F3','fontFamily':'Arial'}}}%%
flowchart TD
    A["Evaluate flag"]:::start --> B{"Flag exists?"}:::decision
    B -- No --> D["Return caller default"]:::fallback
    B -- Yes --> C{"Environment config exists?"}:::decision
    C -- No --> D
    C -- Yes --> E{"Flag globally enabled?"}:::decision
    E -- No --> F["Return false: globally disabled"]:::off
    E -- Yes --> G["Evaluate rules by priority"]:::core
    G --> H{"First rule matched?"}:::decision
    H -- Yes --> I["Return rule result"]:::result
    H -- No --> J["Compute stable rollout bucket"]:::core
    J --> K{"Bucket < percentage?"}:::decision
    K -- Yes --> L["Return true: rollout"]:::result
    K -- No --> M["Return false: default rule"]:::off
    classDef start fill:#CFFAFE,stroke:#0891B2,color:#164E63,stroke-width:2px;
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px;
    classDef fallback fill:#F3F4F6,stroke:#6B7280,color:#111827,stroke-width:2px;
    classDef off fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:2px;
    classDef core fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:2px;
    classDef result fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px;
```

### Rule precedence

Rules are sorted by ascending priority. Lower number means higher
priority. The first matching rule wins.

Example:

    Priority Condition                                       Result
  ---------- ----------------------------------------------- ---------
           1 `userId IN internalUsers`                       `true`
           2 `country EQUALS IN` AND `platform EQUALS IOS`   `true`
           3 `accountType EQUALS FRAUD_REVIEW`               `false`

A deny rule can deliberately appear before a broad allow rule. Rule
ordering is part of the configuration contract and must be visible in
the admin UI.

### Condition operators

For a first production-ready iteration, support a controlled set:

-   `EQUALS`
-   `NOT_EQUALS`
-   `IN`
-   `NOT_IN`
-   `CONTAINS`
-   `GREATER_THAN`
-   `LESS_THAN`
-   `STARTS_WITH`
-   `ENDS_WITH`
-   `IS_SET`
-   `IS_NOT_SET`

Do not evaluate arbitrary JavaScript, SpEL, SQL, or user-provided Java
code. A constrained operator model is easier to validate, secure, test,
and reason about.

------------------------------------------------------------------------

## 8. Deterministic Percentage Rollout

A naïve implementation using `Random` is incorrect:

``` java
// Incorrect: the same user may get a different result on every request.
boolean enabled = new Random().nextInt(100) < rolloutPercentage;
```

Instead, derive a stable bucket from the flag key, environment, salt,
and subject identifier.

``` text
input = flagKey + ":" + environment + ":" + salt + ":" + subjectId
hash  = SHA-256(input)
bucket = unsigned(hash prefix) mod 10000
enabled = bucket < rolloutPercentage * 100
```

Using 10,000 buckets gives 0.01% granularity. A 25% rollout means
buckets 0 through 2499 are enabled.

**Why include the flag key?** Two flags should not automatically expose
the same users.\
**Why include the environment?** Staging and production cohorts can
differ.\
**Why include a salt?** The rollout cohort can be intentionally
reshuffled by changing the salt.\
**Why use a stable subject ID?** The same user receives a consistent
result across requests and application instances.

Use a stable identifier such as user ID or account ID. Do not use a
request ID, random session ID, or mutable email address if consistent
user exposure is required.

### Rollout flow

``` mermaid
%%{init: 'theme': 'base',
  'themeVariables': {
    'primaryColor': '#1E3A8A',
    'primaryTextColor': '#FFFFFF',
    'primaryBorderColor': '#60A5FA',
    'lineColor': '#94A3B8',
    'secondaryColor': '#065F46',
    'tertiaryColor': '#86198F',
    'fontFamily': 'Arial'}}}%%
flowchart LR
    A["flag + env + salt + subject"]:::input --> B["SHA-256"]:::hash
    B --> C["Unsigned bucket % 10000"]:::hash
    C --> D{"bucket < rollout × 100?"}:::decision
    D -- Yes --> E["Enabled"]:::yes
    D -- No --> F["Disabled"]:::no
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px;
    classDef hash fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:2px;
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px;
    classDef yes fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px;
    classDef no fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:2px;
```

**Cohort stability caveat:** Increasing rollout from 10% to 20%
preserves the original 10% cohort when the same hashing inputs are used.
Changing the salt intentionally changes the cohort.

------------------------------------------------------------------------

## 9. Class Design and Design Patterns

### 9.1 Main class responsibilities

Class / Interface         Responsibility
  ------------------------- ----------------------------------------------
`FeatureFlagClient`       Public SDK API used by business code.
`FlagEvaluator`           Applies the evaluation precedence.
`RuleEvaluator`           Evaluates a rule's conditions.
`ConditionEvaluator`      Evaluates one condition.
`RolloutStrategy`         Computes deterministic percentage inclusion.
`FlagRepository`          Loads and persists configuration.
`SnapshotProvider`        Exposes the current immutable snapshot.
`FlagRefreshService`      Refreshes local configuration.
`FlagManagementService`   Validates and updates configurations.
`AuditService`            Records administrative changes.
`EvaluationContext`       Carries subject and attributes.
`EvaluationResult`        Returns value and reason.

### 9.2 Patterns used

#### Strategy Pattern

**Where:** `ConditionEvaluator` and `RolloutStrategy`.

Different operators and rollout algorithms can be implemented behind
interfaces. The evaluator depends on abstractions rather than a large
conditional block.

Use it when behavior varies independently and new variants are expected.
Avoid creating a separate class for every trivial operation if the
operator set is tiny and stable.

#### Chain of Responsibility (ordered rule evaluation)

**Where:** `FlagEvaluator` evaluates ordered `TargetingRule` objects and
stops at the first match.

Each rule is a candidate handler. The chain stops when a rule matches.
This is useful because rule order has business meaning.

#### Repository Pattern

**Where:** `FlagRepository`.

It separates persistence from domain logic. The evaluator does not know
whether configuration came from PostgreSQL, a file, or a remote service.

#### Adapter Pattern

**Where:** `PostgresFlagRepository`, `HttpFlagConfigSource`, or a future
streaming adapter.

The core refresh logic depends on a port/interface. Concrete adapters
connect it to PostgreSQL or HTTP.

#### Singleton-like shared snapshot (carefully scoped)

The SDK has one shared `SnapshotProvider` per application client
instance. Do not use a mutable static global singleton across unrelated
tenants or environments. Prefer dependency injection and explicit client
lifecycle.

#### Builder Pattern

**Where:** `EvaluationContext.builder()`.

The context has multiple optional attributes. A builder improves
readability and avoids constructors with many positional parameters.

#### Immutable Object / Value Object

**Where:** `FlagSnapshot`, `FlagConfiguration`, `TargetingRule`, and
`EvaluationContext`.

Immutable snapshots can be safely shared between request threads. A
refresh constructs a complete new snapshot and atomically swaps the
reference.

#### Dependency Inversion

High-level evaluation logic depends on interfaces such as
`SnapshotProvider`, `ConditionEvaluator`, and `RolloutStrategy`, not on
database or HTTP implementations.

------------------------------------------------------------------------

## 10. Detailed Class Diagram

``` mermaid
%%{init: 'theme': 'base',
  'themeVariables': {
    'primaryColor': '#1E3A8A',
    'primaryTextColor': '#FFFFFF',
    'primaryBorderColor': '#60A5FA',
    'lineColor': '#94A3B8',
    'secondaryColor': '#065F46',
    'tertiaryColor': '#86198F',
    'fontFamily': 'Arial'}}%%
classDiagram
    class FeatureFlagClient {
      +isEnabled(String, EvaluationContext, boolean) boolean
      +evaluate(String, EvaluationContext) EvaluationResult
    }
    class FlagEvaluator {
      -SnapshotProvider snapshotProvider
      -RuleEvaluator ruleEvaluator
      -RolloutStrategy rolloutStrategy
      +evaluate(String, EvaluationContext, boolean) EvaluationResult
    }
    class SnapshotProvider {
      <<interface>>
      +current() FlagSnapshot
      +replace(FlagSnapshot) void
    }
    class AtomicSnapshotProvider {
      -AtomicReference~FlagSnapshot~ current
      +current() FlagSnapshot
      +replace(FlagSnapshot) void
    }
    class RuleEvaluator {
      -ConditionEvaluator conditionEvaluator
      +matches(TargetingRule, EvaluationContext) boolean
    }
    class ConditionEvaluator {
      <<interface>>
      +matches(Condition, EvaluationContext) boolean
    }
    class DefaultConditionEvaluator {
      +matches(Condition, EvaluationContext) boolean
    }
    class RolloutStrategy {
      <<interface>>
      +isIncluded(FlagConfiguration, EvaluationContext) boolean
    }
    class HashRolloutStrategy {
      +isIncluded(FlagConfiguration, EvaluationContext) boolean
    }
    class FlagRefreshService {
      -FlagConfigSource source
      -SnapshotProvider snapshotProvider
      +refresh() void
    }
    class FlagConfigSource {
      <<interface>>
      +loadSnapshot() FlagSnapshot
    }
    class FlagManagementService {
      -FlagRepository repository
      -AuditService auditService
      +updateConfiguration(UpdateCommand) FlagConfiguration
    }
    class FlagRepository {
      <<interface>>
      +findByKeyAndEnvironment(String, String) FlagConfiguration
      +save(FlagConfiguration, long) FlagConfiguration
    }
    FeatureFlagClient --> FlagEvaluator
    FlagEvaluator --> SnapshotProvider
    FlagEvaluator --> RuleEvaluator
    FlagEvaluator --> RolloutStrategy
    SnapshotProvider <|.. AtomicSnapshotProvider
    ConditionEvaluator <|.. DefaultConditionEvaluator
    RuleEvaluator --> ConditionEvaluator
    RolloutStrategy <|.. HashRolloutStrategy
    FlagRefreshService --> FlagConfigSource
    FlagRefreshService --> SnapshotProvider
    FlagManagementService --> FlagRepository
```

### Explanation of important relationships

-   `FeatureFlagClient` is the stable public API. Application code
    should not know about rules, hashing, or storage.
-   `FlagEvaluator` orchestrates evaluation but delegates condition and
    rollout details.
-   `AtomicSnapshotProvider` gives each request a consistent snapshot
    reference without locking.
-   `FlagRefreshService` is independent from the request path.
-   `FlagManagementService` owns validation, persistence, version
    checks, and audit creation.
-   `FlagConfigSource` makes configuration loading replaceable. In a
    simple deployment it may call a management API; in another
    deployment it may consume a stream.

------------------------------------------------------------------------

## 11. Database Design

A relational model is appropriate because flags, environment
configurations, rules, conditions, revisions, and audit events have
clear relationships and require transactional updates.

### ER diagram

``` mermaid
%%{init: {'theme': 'base',
  'themeVariables': {
    'primaryColor': '#1E3A8A',
    'primaryTextColor': '#FFFFFF',
    'primaryBorderColor': '#60A5FA',
    'lineColor': '#94A3B8',
    'secondaryColor': '#065F46',
    'tertiaryColor': '#86198F',
    'fontFamily': 'Arial'}}}%%
erDiagram
    FEATURE_FLAG ||--o{ FLAG_CONFIGURATION : has
    FLAG_CONFIGURATION ||--o{ TARGETING_RULE : contains
    TARGETING_RULE ||--o{ RULE_CONDITION : contains
    FLAG_CONFIGURATION ||--o{ FLAG_REVISION : records
    FEATURE_FLAG ||--o{ AUDIT_EVENT : audited
    FLAG_CONFIGURATION ||--o{ AUDIT_EVENT : changes

    FEATURE_FLAG {
      uuid id PK
      varchar flag_key UK
      varchar description
      varchar status
      varchar owner_team
      timestamptz created_at
      timestamptz updated_at
    }
    FLAG_CONFIGURATION {
      uuid id PK
      uuid flag_id FK
      varchar environment
      boolean enabled
      int rollout_percentage
      varchar rollout_salt
      bigint version
      timestamptz updated_at
      varchar updated_by
    }
    TARGETING_RULE {
      uuid id PK
      uuid configuration_id FK
      int priority
      boolean enabled
      boolean result
      varchar name
    }
    RULE_CONDITION {
      uuid id PK
      uuid rule_id FK
      varchar attribute_name
      varchar operator
      jsonb expected_value
    }
    FLAG_REVISION {
      uuid id PK
      uuid configuration_id FK
      bigint version
      jsonb configuration_snapshot
      varchar changed_by
      timestamptz created_at
    }
    AUDIT_EVENT {
      uuid id PK
      uuid flag_id FK
      uuid configuration_id FK
      varchar action
      varchar actor
      bigint old_version
      bigint new_version
      jsonb change_payload
      timestamptz created_at
    }
```

### Table design choices

#### `feature_flag`

Stores flag identity and metadata. `flag_key` is globally unique within
the platform. A flag is archived rather than physically deleted so
historical audit and revision records remain meaningful.

#### `flag_configuration`

Stores one configuration per flag and environment. Enforce:

``` sql
UNIQUE (flag_id, environment)
```

`version` is incremented on every successful update and is used for
optimistic locking.

#### `targeting_rule`

Stores ordered rules. Enforce:

``` sql
UNIQUE (configuration_id, priority)
```

#### `rule_condition`

Stores conditions belonging to a rule. `expected_value` is JSONB so the
model can support strings, numbers, booleans, and lists without adding a
column for each type. The application must validate the JSON type
against the selected operator.

#### `flag_revision`

Stores a complete configuration snapshot per revision. This supports
rollback and historical inspection. A revision is immutable after
creation.

#### `audit_event`

Stores actor, action, version transition, and a change payload. Audit
events should be append-only for normal application roles.

### Example PostgreSQL DDL

``` sql
CREATE TABLE feature_flag (
    id UUID PRIMARY KEY,
    flag_key VARCHAR(150) NOT NULL UNIQUE,
    description TEXT,
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    owner_team VARCHAR(100),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT chk_flag_status CHECK (status IN ('ACTIVE', 'ARCHIVED'))
);

CREATE TABLE flag_configuration (
    id UUID PRIMARY KEY,
    flag_id UUID NOT NULL REFERENCES feature_flag(id),
    environment VARCHAR(40) NOT NULL,
    enabled BOOLEAN NOT NULL DEFAULT FALSE,
    rollout_percentage NUMERIC(5,2) NOT NULL DEFAULT 0,
    rollout_salt VARCHAR(100) NOT NULL,
    version BIGINT NOT NULL DEFAULT 1,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by VARCHAR(150) NOT NULL,
    CONSTRAINT uq_flag_environment UNIQUE (flag_id, environment),
    CONSTRAINT chk_rollout CHECK (rollout_percentage >= 0 AND rollout_percentage <= 100)
);

CREATE TABLE targeting_rule (
    id UUID PRIMARY KEY,
    configuration_id UUID NOT NULL REFERENCES flag_configuration(id) ON DELETE CASCADE,
    priority INT NOT NULL,
    enabled BOOLEAN NOT NULL DEFAULT TRUE,
    result BOOLEAN NOT NULL,
    name VARCHAR(150),
    CONSTRAINT uq_rule_priority UNIQUE (configuration_id, priority)
);

CREATE TABLE rule_condition (
    id UUID PRIMARY KEY,
    rule_id UUID NOT NULL REFERENCES targeting_rule(id) ON DELETE CASCADE,
    attribute_name VARCHAR(100) NOT NULL,
    operator VARCHAR(30) NOT NULL,
    expected_value JSONB NOT NULL
);

CREATE TABLE flag_revision (
    id UUID PRIMARY KEY,
    configuration_id UUID NOT NULL REFERENCES flag_configuration(id),
    version BIGINT NOT NULL,
    configuration_snapshot JSONB NOT NULL,
    changed_by VARCHAR(150) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT uq_configuration_revision UNIQUE (configuration_id, version)
);

CREATE TABLE audit_event (
    id UUID PRIMARY KEY,
    flag_id UUID NOT NULL REFERENCES feature_flag(id),
    configuration_id UUID REFERENCES flag_configuration(id),
    action VARCHAR(40) NOT NULL,
    actor VARCHAR(150) NOT NULL,
    old_version BIGINT,
    new_version BIGINT,
    change_payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_flag_configuration_environment
    ON flag_configuration(environment);

CREATE INDEX idx_targeting_rule_configuration_priority
    ON targeting_rule(configuration_id, priority);

CREATE INDEX idx_audit_flag_created
    ON audit_event(flag_id, created_at DESC);
```

**Production note:** If the platform is multi-tenant, include
`tenant_id` in relevant tables and uniqueness constraints, for example
`UNIQUE (tenant_id, flag_key)` and
`UNIQUE (tenant_id, flag_id, environment)`. Enforce tenant scope in
every repository query; do not rely only on a UI filter.

------------------------------------------------------------------------

## 12. Java Implementation

The following is a compact but coherent Java 21 implementation of the
evaluation core. It is intentionally framework-independent so the LLD
can be tested without Spring Boot. A Spring Boot adapter can expose the
management APIs and wire the services using dependency injection.

### 12.1 Suggested package structure

``` text
com.example.featureflag
├── api
│   └── FeatureFlagClient.java
├── domain
│   ├── Condition.java
│   ├── Operator.java
│   ├── EvaluationContext.java
│   ├── EvaluationResult.java
│   ├── EvaluationReason.java
│   ├── TargetingRule.java
│   ├── FlagConfiguration.java
│   └── FlagSnapshot.java
├── evaluation
│   ├── FlagEvaluator.java
│   ├── RuleEvaluator.java
│   ├── ConditionEvaluator.java
│   ├── DefaultConditionEvaluator.java
│   ├── RolloutStrategy.java
│   └── HashRolloutStrategy.java
├── snapshot
│   ├── SnapshotProvider.java
│   └── AtomicSnapshotProvider.java
├── refresh
│   ├── FlagConfigSource.java
│   └── FlagRefreshService.java
└── management
    ├── FlagManagementService.java
    ├── FlagRepository.java
    └── AuditService.java
```

The snippets below are grouped as collapsible "file tabs" because plain
Markdown does not define a portable native multi-tab code component.
Expand a file section to see its complete source.

### 12.2 Domain model

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 1 --- Operator.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.domain;

public enum Operator {
    EQUALS,
    NOT_EQUALS,
    IN,
    NOT_IN,
    CONTAINS,
    GREATER_THAN,
    LESS_THAN,
    STARTS_WITH,
    ENDS_WITH,
    IS_SET,
    IS_NOT_SET
}
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 2 --- Condition.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.domain;

import java.util.Objects;

public record Condition(
        String attribute,
        Operator operator,
        Object expectedValue
) {
    public Condition {
        Objects.requireNonNull(attribute, "attribute is required");
        Objects.requireNonNull(operator, "operator is required");
        if (attribute.isBlank()) {
            throw new IllegalArgumentException("attribute cannot be blank");
        }
    }
}
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 3 --- EvaluationContext.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.domain;

import java.util.Map;
import java.util.Objects;

public record EvaluationContext(
        String subjectId,
        Map<String, Object> attributes
) {
    public EvaluationContext {
        Objects.requireNonNull(subjectId, "subjectId is required");
        if (subjectId.isBlank()) {
            throw new IllegalArgumentException("subjectId cannot be blank");
        }
        // Copy the map so callers cannot mutate the context after construction.
        attributes = attributes == null ? Map.of() : Map.copyOf(attributes);
    }

    public Object attribute(String name) {
        return attributes.get(name);
    }

    public static Builder builder() {
        return new Builder();
    }

    public static final class Builder {
        private String subjectId;
        private final Map<String, Object> attributes = new java.util.HashMap<>();

        public Builder subjectId(String subjectId) {
            this.subjectId = subjectId;
            return this;
        }

        public Builder attribute(String name, Object value) {
            attributes.put(name, value);
            return this;
        }

        public EvaluationContext build() {
            return new EvaluationContext(subjectId, attributes);
        }
    }
}
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 4 --- TargetingRule.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.domain;

import java.util.List;
import java.util.Objects;
import java.util.UUID;

public record TargetingRule(
        UUID id,
        int priority,
        boolean enabled,
        boolean result,
        List<Condition> conditions
) {
    public TargetingRule {
        Objects.requireNonNull(id, "id is required");
        conditions = conditions == null ? List.of() : List.copyOf(conditions);
        if (priority < 0) {
            throw new IllegalArgumentException("priority cannot be negative");
        }
    }
}
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 5 --- FlagConfiguration.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.domain;

import java.util.Comparator;
import java.util.List;
import java.util.Objects;

public record FlagConfiguration(
        String flagKey,
        String environment,
        boolean enabled,
        double rolloutPercentage,
        String salt,
        long version,
        List<TargetingRule> rules
) {
    public FlagConfiguration {
        Objects.requireNonNull(flagKey, "flagKey is required");
        Objects.requireNonNull(environment, "environment is required");
        Objects.requireNonNull(salt, "salt is required");

        if (rolloutPercentage < 0 || rolloutPercentage > 100) {
            throw new IllegalArgumentException("rollout must be between 0 and 100");
        }
        if (version < 1) {
            throw new IllegalArgumentException("version must be positive");
        }

        // Freeze and sort rules once when building the snapshot, not per request.
        rules = rules == null ? List.of()
                : rules.stream()
                    .sorted(Comparator.comparingInt(TargetingRule::priority))
                    .toList();
    }
}
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 6 --- FlagSnapshot.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.domain;

import java.time.Instant;
import java.util.Map;

public record FlagSnapshot(
        long revision,
        Instant loadedAt,
        Map<String, FlagConfiguration> configurations
) {
    public FlagSnapshot {
        // Map.copyOf creates an immutable view independent of caller mutations.
        configurations = configurations == null ? Map.of() : Map.copyOf(configurations);
    }

    public static FlagSnapshot empty() {
        return new FlagSnapshot(0, Instant.EPOCH, Map.of());
    }

    public String key(String flagKey, String environment) {
        return environment + ":" + flagKey;
    }

    public FlagConfiguration find(String flagKey, String environment) {
        return configurations.get(key(flagKey, environment));
    }
}
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 7 --- EvaluationReason.java and
EvaluationResult.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.domain;

public enum EvaluationReason {
    FLAG_NOT_FOUND,
    CONFIGURATION_NOT_FOUND,
    FLAG_DISABLED,
    TARGETING_RULE_MATCH,
    PERCENTAGE_ROLLOUT,
    DEFAULT_RULE,
    EVALUATION_ERROR
}
```

``` java
package com.example.featureflag.domain;

import java.util.UUID;

public record EvaluationResult(
        boolean enabled,
        EvaluationReason reason,
        UUID matchedRuleId,
        long snapshotRevision
) {
    public static EvaluationResult of(
            boolean enabled,
            EvaluationReason reason,
            UUID matchedRuleId,
            long revision
    ) {
        return new EvaluationResult(enabled, reason, matchedRuleId, revision);
    }
}
```

```{=html}
</details>
```
### 12.3 Snapshot provider --- atomic, lock-free reads

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 8 --- SnapshotProvider.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.snapshot;

import com.example.featureflag.domain.FlagSnapshot;

public interface SnapshotProvider {
    FlagSnapshot current();
    void replace(FlagSnapshot snapshot);
}
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 9 --- AtomicSnapshotProvider.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.snapshot;

import com.example.featureflag.domain.FlagSnapshot;

import java.util.Objects;
import java.util.concurrent.atomic.AtomicReference;

public final class AtomicSnapshotProvider implements SnapshotProvider {

    // Each evaluation reads one immutable snapshot reference.
    private final AtomicReference<FlagSnapshot> current =
            new AtomicReference<>(FlagSnapshot.empty());

    @Override
    public FlagSnapshot current() {
        return current.get();
    }

    @Override
    public void replace(FlagSnapshot snapshot) {
        // Publish the fully constructed snapshot atomically.
        current.set(Objects.requireNonNull(snapshot));
    }
}
```

```{=html}
</details>
```
**Why not `ConcurrentHashMap` with in-place updates?** A request could
observe half of an update: new global enabled state with old rules, for
example. Immutable snapshot replacement gives each evaluation a coherent
configuration revision.

### 12.4 Condition evaluation --- Strategy Pattern

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 10 --- ConditionEvaluator.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.evaluation;

import com.example.featureflag.domain.Condition;
import com.example.featureflag.domain.EvaluationContext;

public interface ConditionEvaluator {
    boolean matches(Condition condition, EvaluationContext context);
}
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 11 ---
DefaultConditionEvaluator.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.evaluation;

import com.example.featureflag.domain.Condition;
import com.example.featureflag.domain.EvaluationContext;
import com.example.featureflag.domain.Operator;

import java.math.BigDecimal;
import java.util.Collection;
import java.util.Objects;

public final class DefaultConditionEvaluator implements ConditionEvaluator {

    @Override
    public boolean matches(Condition condition, EvaluationContext context) {
        Object actual = context.attribute(condition.attribute());
        Object expected = condition.expectedValue();

        return switch (condition.operator()) {
            case IS_SET -> actual != null;
            case IS_NOT_SET -> actual == null;
            case EQUALS -> Objects.equals(normalize(actual), normalize(expected));
            case NOT_EQUALS -> !Objects.equals(normalize(actual), normalize(expected));
            case IN -> expected instanceof Collection<?> values
                    && values.stream().anyMatch(v ->
                        Objects.equals(normalize(actual), normalize(v)));
            case NOT_IN -> expected instanceof Collection<?> values
                    && values.stream().noneMatch(v ->
                        Objects.equals(normalize(actual), normalize(v)));
            case CONTAINS -> actual instanceof String text
                    && expected != null && text.contains(expected.toString());
            case STARTS_WITH -> actual instanceof String text
                    && expected != null && text.startsWith(expected.toString());
            case ENDS_WITH -> actual instanceof String text
                    && expected != null && text.endsWith(expected.toString());
            case GREATER_THAN -> compareNumbers(actual, expected) > 0;
            case LESS_THAN -> compareNumbers(actual, expected) < 0;
        };
    }

    private Object normalize(Object value) {
        // Avoid silently treating different numeric wrapper types as unequal.
        if (value instanceof Number number) {
            return new BigDecimal(number.toString()).stripTrailingZeros();
        }
        return value;
    }

    private int compareNumbers(Object actual, Object expected) {
        if (!(actual instanceof Number) || !(expected instanceof Number)) {
            return Integer.MIN_VALUE; // Invalid type never matches a numeric comparison.
        }
        BigDecimal left = new BigDecimal(actual.toString());
        BigDecimal right = new BigDecimal(expected.toString());
        return left.compareTo(right);
    }
}
```

```{=html}
</details>
```
**Implementation note:** For production, prefer validation at
configuration-write time so invalid operators and value types are
rejected before publication. The evaluator should still fail safely if
malformed data somehow reaches it. The sample numeric comparison can be
made clearer with an explicit `OptionalInt` result rather than a
sentinel; do that in a production implementation.

### 12.5 Rule evaluation --- Chain of Responsibility

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 12 --- RuleEvaluator.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.evaluation;

import com.example.featureflag.domain.Condition;
import com.example.featureflag.domain.EvaluationContext;
import com.example.featureflag.domain.TargetingRule;

public final class RuleEvaluator {

    private final ConditionEvaluator conditionEvaluator;

    public RuleEvaluator(ConditionEvaluator conditionEvaluator) {
        this.conditionEvaluator = conditionEvaluator;
    }

    public boolean matches(TargetingRule rule, EvaluationContext context) {
        if (!rule.enabled()) {
            return false;
        }

        // Conditions within one rule are AND-ed.
        for (Condition condition : rule.conditions()) {
            if (!conditionEvaluator.matches(condition, context)) {
                return false;
            }
        }

        // An empty condition list is a match-all rule; validate whether this is allowed.
        return true;
    }
}
```

```{=html}
</details>
```
### 12.6 Deterministic rollout --- Strategy Pattern

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 13 --- RolloutStrategy.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.evaluation;

import com.example.featureflag.domain.EvaluationContext;
import com.example.featureflag.domain.FlagConfiguration;

public interface RolloutStrategy {
    boolean isIncluded(FlagConfiguration configuration, EvaluationContext context);
}
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 14 --- HashRolloutStrategy.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.evaluation;

import com.example.featureflag.domain.EvaluationContext;
import com.example.featureflag.domain.FlagConfiguration;

import java.nio.ByteBuffer;
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;

public final class HashRolloutStrategy implements RolloutStrategy {

    private static final int BUCKET_COUNT = 10_000;

    @Override
    public boolean isIncluded(
            FlagConfiguration configuration,
            EvaluationContext context
    ) {
        if (configuration.rolloutPercentage() <= 0) return false;
        if (configuration.rolloutPercentage() >= 100) return true;

        String input = configuration.flagKey() + ":"
                + configuration.environment() + ":"
                + configuration.salt() + ":"
                + context.subjectId();

        try {
            // SHA-256 gives stable, well-distributed buckets across application nodes.
            byte[] digest = MessageDigest.getInstance("SHA-256")
                    .digest(input.getBytes(StandardCharsets.UTF_8));

            // Read the first 8 bytes and clear the sign bit for a non-negative long.
            long value = ByteBuffer.wrap(digest).getLong() & Long.MAX_VALUE;
            int bucket = (int) (value % BUCKET_COUNT);

            // 12.5% becomes 1250 of 10000 buckets.
            return bucket < Math.round(configuration.rolloutPercentage() * 100);
        } catch (NoSuchAlgorithmException impossible) {
            // SHA-256 is required by the Java platform.
            throw new IllegalStateException("SHA-256 unavailable", impossible);
        }
    }
}
```

```{=html}
</details>
```
### 12.7 Main evaluator

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 15 --- FlagEvaluator.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.evaluation;

import com.example.featureflag.domain.*;
import com.example.featureflag.snapshot.SnapshotProvider;

import java.util.Objects;

public final class FlagEvaluator {

    private final SnapshotProvider snapshotProvider;
    private final RuleEvaluator ruleEvaluator;
    private final RolloutStrategy rolloutStrategy;

    public FlagEvaluator(
            SnapshotProvider snapshotProvider,
            RuleEvaluator ruleEvaluator,
            RolloutStrategy rolloutStrategy
    ) {
        this.snapshotProvider = Objects.requireNonNull(snapshotProvider);
        this.ruleEvaluator = Objects.requireNonNull(ruleEvaluator);
        this.rolloutStrategy = Objects.requireNonNull(rolloutStrategy);
    }

    public EvaluationResult evaluate(
            String flagKey,
            String environment,
            EvaluationContext context,
            boolean defaultValue
    ) {
        FlagSnapshot snapshot = snapshotProvider.current();

        FlagConfiguration config = snapshot.find(flagKey, environment);
        if (config == null) {
            return EvaluationResult.of(
                    defaultValue, EvaluationReason.CONFIGURATION_NOT_FOUND,
                    null, snapshot.revision());
        }

        if (!config.enabled()) {
            return EvaluationResult.of(
                    false, EvaluationReason.FLAG_DISABLED,
                    null, snapshot.revision());
        }

        // Rules are already sorted by priority in the immutable configuration.
        for (TargetingRule rule : config.rules()) {
            if (ruleEvaluator.matches(rule, context)) {
                return EvaluationResult.of(
                        rule.result(), EvaluationReason.TARGETING_RULE_MATCH,
                        rule.id(), snapshot.revision());
            }
        }

        boolean included = rolloutStrategy.isIncluded(config, context);
        if (included) {
            return EvaluationResult.of(
                    true, EvaluationReason.PERCENTAGE_ROLLOUT,
                    null, snapshot.revision());
        }

        return EvaluationResult.of(
                false, EvaluationReason.DEFAULT_RULE,
                null, snapshot.revision());
    }
}
```

```{=html}
</details>
```
**Why is a matching rule evaluated before percentage rollout?** Explicit
targeting is generally more specific than the broad percentage cohort. A
matching rule can intentionally enable internal users or block a segment
regardless of rollout percentage. This precedence must be documented and
tested because changing it changes production behavior.

### 12.8 Public SDK API

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 16 --- FeatureFlagClient.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.api;

import com.example.featureflag.domain.EvaluationContext;
import com.example.featureflag.domain.EvaluationResult;
import com.example.featureflag.evaluation.FlagEvaluator;

import java.util.Objects;

public final class FeatureFlagClient {

    private final String environment;
    private final FlagEvaluator evaluator;

    public FeatureFlagClient(String environment, FlagEvaluator evaluator) {
        this.environment = Objects.requireNonNull(environment);
        this.evaluator = Objects.requireNonNull(evaluator);
    }

    public boolean isEnabled(
            String flagKey,
            EvaluationContext context,
            boolean defaultValue
    ) {
        try {
            return evaluator.evaluate(flagKey, environment, context, defaultValue)
                    .enabled();
        } catch (RuntimeException exception) {
            // Fail closed to the caller's safe default; log the error with flag metadata.
            return defaultValue;
        }
    }

    public EvaluationResult evaluate(
            String flagKey,
            EvaluationContext context,
            boolean defaultValue
    ) {
        try {
            return evaluator.evaluate(flagKey, environment, context, defaultValue);
        } catch (RuntimeException exception) {
            return new EvaluationResult(
                    defaultValue,
                    com.example.featureflag.domain.EvaluationReason.EVALUATION_ERROR,
                    null,
                    0
            );
        }
    }
}
```

```{=html}
</details>
```
**Safe default:** The call site must choose a safe fallback. For a new
payment authorization path, defaulting to the existing implementation is
usually safer than enabling the new path. For a harmless UI decoration,
either value may be acceptable. Avoid assuming that `false` is
universally safe.

### 12.9 Configuration refresh

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 17 --- FlagConfigSource.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.refresh;

import com.example.featureflag.domain.FlagSnapshot;

public interface FlagConfigSource {
    FlagSnapshot loadSnapshot();
}
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 18 --- FlagRefreshService.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.refresh;

import com.example.featureflag.domain.FlagSnapshot;
import com.example.featureflag.snapshot.SnapshotProvider;

import java.util.Objects;
import java.util.concurrent.atomic.AtomicBoolean;

public final class FlagRefreshService {

    private final FlagConfigSource source;
    private final SnapshotProvider snapshotProvider;
    private final AtomicBoolean refreshing = new AtomicBoolean(false);

    public FlagRefreshService(
            FlagConfigSource source,
            SnapshotProvider snapshotProvider
    ) {
        this.source = Objects.requireNonNull(source);
        this.snapshotProvider = Objects.requireNonNull(snapshotProvider);
    }

    public void refresh() {
        // Prevent overlapping refreshes from a scheduler and manual trigger.
        if (!refreshing.compareAndSet(false, true)) {
            return;
        }

        try {
            FlagSnapshot candidate = source.loadSnapshot();

            // Validate candidate before publishing it. Never replace a good snapshot
            // with an empty or older snapshot because of a partial source failure.
            if (candidate.revision() >= snapshotProvider.current().revision()) {
                snapshotProvider.replace(candidate);
            }
        } finally {
            refreshing.set(false);
        }
    }
}
```

```{=html}
</details>
```
**Refresh policy:** A practical first version polls every 5--15 seconds
with jitter. Use exponential backoff after repeated failures. Expose
snapshot age and last successful refresh time. For tighter propagation,
use server-sent events, a message broker, or a streaming configuration
channel, while retaining periodic full refresh as reconciliation.

### 12.10 Management service and optimistic locking

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 19 --- FlagRepository.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.management;

import com.example.featureflag.domain.FlagConfiguration;

import java.util.Optional;

public interface FlagRepository {
    Optional<FlagConfiguration> find(String flagKey, String environment);

    // expectedVersion protects against lost updates.
    FlagConfiguration save(FlagConfiguration configuration, long expectedVersion);
}
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 20 --- FlagManagementService.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.management;

import com.example.featureflag.domain.FlagConfiguration;

import java.util.Objects;

public final class FlagManagementService {

    private final FlagRepository repository;
    private final AuditService auditService;

    public FlagManagementService(
            FlagRepository repository,
            AuditService auditService
    ) {
        this.repository = Objects.requireNonNull(repository);
        this.auditService = Objects.requireNonNull(auditService);
    }

    public FlagConfiguration update(
            FlagConfiguration requested,
            long expectedVersion,
            String actor
    ) {
        validate(requested);

        FlagConfiguration saved =
                repository.save(requested, expectedVersion);

        // In a real implementation, save the configuration, revision, and audit
        // event in one database transaction.
        auditService.recordUpdate(requested, saved, actor, expectedVersion);

        return saved;
    }

    private void validate(FlagConfiguration config) {
        if (config.flagKey().isBlank() || config.environment().isBlank()) {
            throw new IllegalArgumentException("flag key and environment are required");
        }
        if (config.rolloutPercentage() < 0 || config.rolloutPercentage() > 100) {
            throw new IllegalArgumentException("invalid rollout percentage");
        }
        // Validate rule priorities, operators, attribute allow-list, and value types.
    }
}
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Tab 21 --- AuditService.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag.management;

import com.example.featureflag.domain.FlagConfiguration;

public interface AuditService {
    void recordUpdate(
            FlagConfiguration before,
            FlagConfiguration after,
            String actor,
            long expectedVersion
    );
}
```

```{=html}
</details>
```
**Important transaction correction for a real implementation:** The
repository save, immutable revision insert, and audit insert must occur
in one transaction. The simplified interface above illustrates
responsibility boundaries; do not perform the audit write after a
separately committed configuration update. A production service should
use a transactional unit-of-work or a single application-service
transaction.

------------------------------------------------------------------------

## 13. REST API Design

Management APIs are not used for per-request flag evaluation.

  ------------------------------------------------------------------------------------------------
Method                  Endpoint                                         Purpose
  ----------------------- ------------------------------------------------ -----------------------
`POST`                  `/api/v1/flags`                                  Create flag metadata
and initial config.

`GET`                   `/api/v1/flags/{key}`                            Retrieve flag and
metadata.

`PUT`                   `/api/v1/flags/{key}/environments/{env}`         Replace environment
configuration.

`PATCH`                 `/api/v1/flags/{key}/environments/{env}/state`   Enable/disable quickly.

`GET`                   `/api/v1/flags/{key}/revisions`                  List revisions.

`POST`                  `/api/v1/flags/{key}/rollback/{revision}`        Roll back to a prior
revision.

`GET`                   `/api/v1/config/{env}/snapshot`                  SDK fetches environment
snapshot.
  ------------------------------------------------------------------------------------------------

### Example update request

``` json
{
  "enabled": true,
  "rolloutPercentage": 25.0,
  "salt": "checkout-rollout-v1",
  "rules": [
    {
      "priority": 1,
      "enabled": true,
      "result": true,
      "conditions": [
        {
          "attribute": "userId",
          "operator": "IN",
          "expectedValue": ["employee-1", "employee-2"]
        }
      ]
    }
  ],
  "expectedVersion": 7
}
```

### Optimistic locking

The server must update only when the stored version equals the caller's
expected version:

``` sql
UPDATE flag_configuration
SET enabled = :enabled,
    rollout_percentage = :rollout,
    version = version + 1,
    updated_at = now(),
    updated_by = :actor
WHERE id = :id
  AND version = :expected_version;
```

If the affected row count is zero, return `409 Conflict`. This prevents
two administrators from silently overwriting each other's changes.

An HTTP alternative is an `ETag` / `If-Match` contract. The client reads
the current ETag and sends it when updating.

------------------------------------------------------------------------

## 14. Important Sequence Diagrams

### 14.1 Evaluation request

``` mermaid
%%{init: {'theme':'base','themeVariables': {'primaryColor':'#DBEAFE','primaryTextColor':'#172554','primaryBorderColor':'#2563EB','lineColor':'#64748B','secondaryColor':'#DCFCE7','tertiaryColor':'#FCE7F3','fontFamily':'Arial'}}}%%
sequenceDiagram
    autonumber
    participant App as Business Service
    participant SDK as FeatureFlagClient
    participant Eval as FlagEvaluator
    participant Snap as SnapshotProvider
    participant Rule as RuleEvaluator
    participant Roll as RolloutStrategy

    App->>SDK: isEnabled(flag, context, default)
    SDK->>Eval: evaluate(flag, env, context, default)
    Eval->>Snap: current()
    Snap-->>Eval: immutable snapshot
    Eval->>Eval: find environment config
    Eval->>Rule: evaluate ordered rules
    Rule-->>Eval: matched / not matched
    opt No rule matched
        Eval->>Roll: deterministic bucket
        Roll-->>Eval: included / excluded
    end
    Eval-->>SDK: EvaluationResult
    SDK-->>App: boolean
```

The sequence intentionally has no database, HTTP, or Redis call. That is
what makes evaluation fast and resilient.

### 14.2 Configuration update and propagation

``` mermaid
%%{init: {'theme':'base','themeVariables': {'primaryColor':'#DBEAFE','primaryTextColor':'#172554','primaryBorderColor':'#2563EB','lineColor':'#64748B','secondaryColor':'#DCFCE7','tertiaryColor':'#FCE7F3','fontFamily':'Arial'}}}%%
sequenceDiagram
    autonumber
    participant Admin
    participant API as Management API
    participant Svc as Management Service
    participant DB as PostgreSQL
    participant SDK as Application SDK
    participant Cache as Local Snapshot

    Admin->>API: Update flag (expectedVersion=7)
    API->>Svc: validate and update
    Svc->>DB: transaction: config + revision + audit
    DB-->>Svc: committed version=8
    Svc-->>API: updated config
    API-->>Admin: 200 OK / version=8
    loop Polling interval
        SDK->>API: GET snapshot (If-None-Match / revision)
        API-->>SDK: changed snapshot version=8
        SDK->>Cache: atomic replace
    end
```

For a larger fleet, avoid every SDK downloading the full snapshot on
every poll. Use ETag/`If-None-Match`, revision cursors, CDN caching, or
a push notification that tells SDKs to fetch the latest snapshot.

### 14.3 Rollback

``` mermaid
%%{init: {'theme':'base','themeVariables': {'primaryColor':'#DBEAFE','primaryTextColor':'#172554','primaryBorderColor':'#2563EB','lineColor':'#64748B','secondaryColor':'#DCFCE7','tertiaryColor':'#FCE7F3','fontFamily':'Arial'}}}%%
sequenceDiagram
    participant Admin
    participant API
    participant Service
    participant DB

    Admin->>API: Roll back to revision 5
    API->>Service: rollback(flag, env, revision=5)
    Service->>DB: read immutable revision 5
    DB-->>Service: historical configuration
    Service->>Service: validate as a new update
    Service->>DB: write new revision 9 + audit
    DB-->>Service: committed
    Service-->>API: current version=9
    API-->>Admin: rollback accepted
```

Rollback should create a new revision rather than moving the version
number backward. History remains monotonic and auditable.

------------------------------------------------------------------------

## 15. Concurrency and Thread Safety

### Evaluation concurrency

-   Many request threads read the same immutable `FlagSnapshot`.
-   `AtomicReference.get()` is a very cheap read.
-   A refresh thread builds a complete replacement snapshot off the
    request path.
-   `AtomicReference.set()` publishes the new snapshot atomically.
-   No request thread waits for a database or remote API.

### Why immutable snapshots?

Suppose a configuration contains: - `enabled = true` - `rollout = 20%` -
3 targeting rules

If fields are updated one by one in a shared mutable object, a request
may observe a mixture of old and new values. Replacing the whole
immutable object avoids this partial-read problem.

### Refresh race handling

A robust implementation should: 1. Prevent overlapping refreshes per SDK
client. 2. Reject snapshots with a revision older than the current
revision. 3. Validate the full snapshot before publication. 4. Keep the
last known good snapshot on source errors. 5. Add jitter to polling to
avoid a thundering herd. 6. Record refresh duration, result, revision,
and snapshot age.

### Multi-instance consistency

Each application instance has its own local snapshot. This is eventual
consistency, not instantaneous global consistency.

For emergency kill switches, define a propagation objective and use push
invalidation or streaming updates. Even then, network partitions mean
instantaneous consistency cannot be guaranteed across every instance. A
critical kill switch may need an independent operational control path.

------------------------------------------------------------------------

## 16. Complexity Analysis

Let:

-   `F` = number of flags in a snapshot.
-   `R` = number of targeting rules for the selected flag.
-   `C` = number of conditions in a rule.
-   `A` = number of attributes in the evaluation context.

  --------------------------------------------------------------------------
Operation                          Time complexity Notes
  --------------------- ---------------------------- -----------------------
Find flag                           `O(1)` average HashMap lookup using
configuration                                      environment + key.

Evaluate ordered                        `O(R × C)` Stops at first matching
rules                                              rule.

Evaluate one                        `O(1)` average Excluding collection
condition                                          membership / string
length.

`IN` membership                             `O(K)` `K` values in expected
collection; can
normalize to a set.

Deterministic rollout   `O(1)` for fixed-size hash Hash cost grows with
input subject/flag string
length.

Snapshot replacement         `O(1)` reference swap Snapshot construction
itself is
`O(F + total rules)`.
  --------------------------------------------------------------------------

### Optimization choices

-   Sort rules once while creating a configuration, not on every
    request.
-   Use immutable maps and lists.
-   For large `IN` conditions, compile expected values into immutable
    sets during snapshot construction.
-   Pre-validate and compile rules before publishing the snapshot.
-   Keep the evaluation context small; do not pass entire user profile
    objects.
-   Avoid logging every evaluation synchronously. Use sampled or
    aggregated telemetry.

------------------------------------------------------------------------

## 17. Failure Scenarios and Resilience

  -----------------------------------------------------------------------
Failure                             Expected behavior
  ----------------------------------- -----------------------------------
Flag does not exist                 Return caller-provided default.

Environment config missing          Return caller-provided default.

Management API unavailable          Continue with last known good
snapshot.

Database unavailable                Existing SDK evaluations continue.
Admin writes fail clearly.

Refresh returns malformed config    Reject candidate; retain current
snapshot.

Refresh returns older revision      Ignore it.

Rule has invalid operator/value     Reject at write time; if
type                                encountered at runtime, fail safely
and emit telemetry.

Hashing implementation error        Return safe default through SDK
boundary and alert.

Admin update conflict               Return `409 Conflict`; require
reload and retry.

Application starts with no snapshot Use safe defaults until initial
load succeeds.
  -----------------------------------------------------------------------

**Startup policy:** Decide explicitly whether an application may become
ready before its first snapshot fetch. For non-critical flags, start
with an empty snapshot and safe defaults. For flags that gate critical
business behavior, either block readiness for a bounded time or ensure
the old behavior is the safe default.

------------------------------------------------------------------------

## 18. Security and Governance

1.  Authenticate administrators using the organization's identity
    provider.
2.  Authorize by role and ownership scope: view, edit, approve,
    rollback.
3.  Separate production write permission from lower environments.
4.  Require stronger approval for high-impact flags.
5.  Validate flag keys, environments, operators, and attribute names.
6.  Never allow user-provided code or SQL in targeting rules.
7.  Avoid placing PII or secrets in flag attributes or audit payloads.
8.  Keep audit events append-only for normal application roles.
9.  Rate-limit management endpoints.
10. Protect snapshot endpoints with service identity or signed SDK
    credentials.
11. Apply tenant scoping in every query if multi-tenant.
12. Log administrative mutations, not sensitive evaluation context
    values.

### Flag lifecycle governance

Every flag should have: - Owner team. - Creation date. - Description and
business purpose. - Expiry / review date. - Environment configuration. -
Removal plan.

Feature flags create technical debt. A release flag should be removed
after rollout is complete; an operational kill switch may remain
permanently but needs a clear owner.

------------------------------------------------------------------------

## 19. Testing Strategy

### Unit tests

-   Unknown flag returns caller default.
-   Missing environment returns caller default.
-   Globally disabled flag returns false.
-   First matching rule wins.
-   Disabled rule is skipped.
-   Conditions in one rule are AND-ed.
-   Percentage 0 always excludes.
-   Percentage 100 always includes.
-   Same subject gets same result across repeated calls.
-   Different flag keys produce independent cohorts in typical cases.
-   Snapshot replacement is visible to subsequent evaluations.

### Property / invariant tests

-   Rollout percentage never returns true for 0%.
-   Rollout percentage always returns true for 100%.
-   Increasing rollout percentage never excludes a subject that was
    included at a lower percentage, provided key, environment, salt, and
    subject remain unchanged.
-   Reordering rules can change results only where multiple rules match.
-   An immutable snapshot cannot be changed through the original input
    map.

### Concurrency tests

-   Many threads evaluate while another thread repeatedly swaps
    snapshots.
-   Every result corresponds to a complete old or new snapshot, never a
    partial state.
-   Concurrent refresh attempts do not publish overlapping partial
    results.
-   Older revisions never replace newer revisions.

### Integration tests

-   Optimistic lock returns conflict for stale version.
-   Configuration, revision, and audit writes commit or roll back
    together.
-   Snapshot API returns a coherent revision.
-   SDK can recover after a management API outage.

------------------------------------------------------------------------

## 20. Sample JUnit 5 Tests

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Test tab ---
HashRolloutStrategyTest.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag;

import com.example.featureflag.domain.*;
import com.example.featureflag.evaluation.HashRolloutStrategy;
import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class HashRolloutStrategyTest {

    private final HashRolloutStrategy strategy = new HashRolloutStrategy();

    private FlagConfiguration config(double percentage) {
        return new FlagConfiguration(
                "new-checkout",
                "prod",
                true,
                percentage,
                "stable-salt",
                1,
                List.of()
        );
    }

    @Test
    void sameSubjectMustAlwaysGetSameBucketDecision() {
        EvaluationContext context = EvaluationContext.builder()
                .subjectId("user-123")
                .attribute("country", "IN")
                .build();

        boolean first = strategy.isIncluded(config(25), context);
        boolean second = strategy.isIncluded(config(25), context);

        assertEquals(first, second);
    }

    @Test
    void zeroPercentMustNeverInclude() {
        EvaluationContext context = EvaluationContext.builder()
                .subjectId("user-123")
                .build();

        assertFalse(strategy.isIncluded(config(0), context));
    }

    @Test
    void hundredPercentMustAlwaysInclude() {
        EvaluationContext context = EvaluationContext.builder()
                .subjectId("user-123")
                .build();

        assertTrue(strategy.isIncluded(config(100), context));
    }
}
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Test tab --- FlagEvaluatorTest.java`</strong>`{=html}
```{=html}
</summary>
```
``` java
package com.example.featureflag;

import com.example.featureflag.domain.*;
import com.example.featureflag.evaluation.*;
import com.example.featureflag.snapshot.AtomicSnapshotProvider;
import org.junit.jupiter.api.Test;

import java.time.Instant;
import java.util.List;
import java.util.Map;
import java.util.UUID;

import static org.junit.jupiter.api.Assertions.*;

class FlagEvaluatorTest {

    @Test
    void globallyDisabledFlagMustReturnFalse() {
        var provider = new AtomicSnapshotProvider();

        var config = new FlagConfiguration(
                "new-checkout", "prod", false, 100,
                "salt", 1, List.of()
        );

        provider.replace(new FlagSnapshot(
                1, Instant.now(),
                Map.of("prod:new-checkout", config)
        ));

        var ruleEvaluator = new RuleEvaluator(new DefaultConditionEvaluator());
        var evaluator = new FlagEvaluator(
                provider, ruleEvaluator, new HashRolloutStrategy()
        );

        var context = EvaluationContext.builder()
                .subjectId("user-1")
                .build();

        var result = evaluator.evaluate(
                "new-checkout", "prod", context, true
        );

        assertFalse(result.enabled());
        assertEquals(EvaluationReason.FLAG_DISABLED, result.reason());
    }

    @Test
    void firstMatchingRuleWins() {
        var provider = new AtomicSnapshotProvider();

        var rule = new TargetingRule(
                UUID.randomUUID(), 1, true, true,
                List.of(new Condition("country", Operator.EQUALS, "IN"))
        );

        var config = new FlagConfiguration(
                "new-checkout", "prod", true, 0,
                "salt", 1, List.of(rule)
        );

        provider.replace(new FlagSnapshot(
                1, Instant.now(),
                Map.of("prod:new-checkout", config)
        ));

        var evaluator = new FlagEvaluator(
                provider,
                new RuleEvaluator(new DefaultConditionEvaluator()),
                new HashRolloutStrategy()
        );

        var context = EvaluationContext.builder()
                .subjectId("user-1")
                .attribute("country", "IN")
                .build();

        var result = evaluator.evaluate(
                "new-checkout", "prod", context, false
        );

        assertTrue(result.enabled());
        assertEquals(EvaluationReason.TARGETING_RULE_MATCH, result.reason());
        assertEquals(rule.id(), result.matchedRuleId());
    }
}
```

```{=html}
</details>
```

------------------------------------------------------------------------

## 21. Trade-offs and Alternative Designs

  -----------------------------------------------------------------------------
Decision          Chosen approach    Alternative       Trade-off
  ----------------- ------------------ ----------------- ----------------------
Evaluation        Local SDK          Remote evaluation Local is faster and
location                             API               more available; remote
centralizes logic but
adds network latency
and dependency.

Config storage    PostgreSQL         Document DB       Relational constraints
and transactions fit
configuration/audit;
JSON/document storage
can simplify flexible
schemas.

Distribution      Polling +          Push / streaming  Polling is simple and
immutable snapshot                   robust; push improves
freshness but adds
connection and
recovery complexity.

Snapshot          Atomic immutable   Mutable           Atomic replacement
concurrency       replacement        concurrent maps   gives coherent reads;
rebuilding snapshots
costs memory and CPU
during refresh.

Rollout           Stable hash bucket Random percentage Stable hash prevents
user experience
flicker and supports
consistent cohorts.

Rule engine       Controlled         General           Controlled operators
operators          expression        are safer and easier
language          to validate;
expression languages
are more flexible but
harder to secure.

Update            Optimistic locking Pessimistic DB    Optimistic locking
concurrency                          lock              works well when admin
conflicts are rare and
avoids holding locks
while editing.

Audit             Append-only        Only current      Audit costs storage
revisions/events   state             but enables
accountability and
rollback.
  -----------------------------------------------------------------------------

### When would remote evaluation be justified?

-   Rules require sensitive attributes that must not be sent to
    application instances.
-   A central policy decision point is mandatory.
-   The SDK cannot safely hold configuration.
-   Evaluation needs data unavailable to the application.

Even then, consider a local cache or sidecar to avoid making every user
request depend on a remote service.

------------------------------------------------------------------------

## 22. Scaling Discussion

Assume: - 100 application instances. - 10,000 evaluations per second per
instance at peak. - 1,000 flags. - Average selected flag has 5 rules and
3 conditions per rule.

Then the fleet performs:

``` text
Total evaluations/sec = 100 × 10,000
                      = 1,000,000 evaluations/sec
```

The design avoids one million network calls per second to the flag
service. Each evaluation performs an in-memory map lookup, a small
number of condition checks, and possibly a hash calculation.

If a full snapshot is 2 MB and 100 instances poll every 10 seconds, the
naïve worst-case transfer is approximately:

``` text
100 × 2 MB / 10 sec = 20 MB/sec average
```

Use ETag / `304 Not Modified`, compressed payloads, delta updates,
jitter, or push invalidation to reduce unnecessary transfer.

**Interview point:** Do not claim a fixed throughput without
benchmarking. Actual throughput depends on rule count, attribute types,
hashing, JVM, CPU, and telemetry overhead. The architecture removes
network and database latency from the hot path; benchmark the evaluator
under representative workloads.

------------------------------------------------------------------------

## 23. Observability

Recommended metrics:

  ----------------------------------------------------------------------------------------------
Metric                                         Type                    Purpose
  ---------------------------------------------- ----------------------- -----------------------
`feature_flag_evaluation_total`                Counter                 Evaluations by flag,
environment, result,
reason.

`feature_flag_evaluation_errors_total`         Counter                 Runtime evaluation
errors.

`feature_flag_snapshot_revision`               Gauge                   Current snapshot
revision.

`feature_flag_snapshot_age_seconds`            Gauge                   Time since last
successful refresh.

`feature_flag_refresh_total`                   Counter                 Refresh
successes/failures.

`feature_flag_refresh_duration_seconds`        Histogram               Refresh latency.

`feature_flag_config_update_conflicts_total`   Counter                 Optimistic-lock
conflicts.
  ----------------------------------------------------------------------------------------------

Avoid unbounded metric labels such as user ID, account ID, email, or
arbitrary context attributes. Those cause cardinality explosions and may
leak personal data.

For diagnostics, return `EvaluationResult` with: - value, - reason, -
matched rule ID, - snapshot revision.

Do not expose sensitive rule values to untrusted callers.

------------------------------------------------------------------------

## 24. Common Interview Follow-up Questions

### Q1. Why not call the feature flag service on every request?

It adds network latency and creates a runtime dependency. If the flag
service is down, business APIs may fail. Local evaluation avoids this
and scales with application instances.

### Q2. How do you guarantee the same user gets the same rollout decision?

Use a deterministic hash over flag key, environment, salt, and stable
subject ID. Never use random numbers during evaluation.

### Q3. How do you update flags without restarting services?

Refresh configuration asynchronously. Construct a complete immutable
snapshot and atomically swap the reference.

### Q4. What happens if refresh fails?

Keep the last known good snapshot. Emit metrics and retry with backoff.
Do not replace a good snapshot with empty or partial data.

### Q5. How do you avoid two admins overwriting each other's updates?

Use optimistic locking with a version column or ETag. Reject stale
updates with `409 Conflict`.

### Q6. How do you roll back?

Load a historical immutable revision, validate it, and publish it as a
new revision. Do not decrement the version.

### Q7. How do you support multi-tenancy?

Include tenant identity in flag lookup, cache keys, uniqueness
constraints, repository queries, and authorization. Ensure one tenant
cannot fetch another tenant's snapshot.

### Q8. What if a flag is deleted while an SDK still has it cached?

Prefer archive/tombstone semantics. Publish a newer snapshot that marks
the flag archived or removes it. Define whether unknown flags return the
caller default. Keep audit and revision history.

### Q9. How would you support percentage rollout by organization rather than user?

Use a configurable bucketing subject, such as `organizationId`, and make
that choice part of the rollout configuration. Keep the hash
deterministic.

### Q10. How do you implement an emergency kill switch?

Use a globally disabled configuration and prioritize fast propagation.
For critical systems, add a separate operational control path and define
a propagation SLO. Do not promise instantaneous propagation across a
partitioned fleet.

### Q11. What is the difference between a release flag and an operational flag?

A release flag controls staged exposure during delivery and should
usually be removed after rollout. An operational flag is a long-lived
control used to disable risky behavior during incidents and needs
permanent ownership and testing.

### Q12. How would you add multivariate flags?

Generalize the result from boolean to a typed variant/value. Keep
evaluation semantics and type validation explicit. Do not overload
boolean rules with loosely typed values.

### Q13. How would you support experiments?

Add experiment metadata, variant allocation, stable bucketing, exposure
events, and analytics. Keep experiment assignment separate from feature
availability and ensure exposure is recorded only when the user actually
sees the variant.

### Q14. How do you prevent stale SDK snapshots from lasting indefinitely?

Track snapshot age, expose health status, alert on age thresholds, and
define a maximum-staleness policy. For non-critical flags, keep
last-known-good behavior. For critical flags, the service may fail
readiness or use a safe fallback after a configured staleness limit.

------------------------------------------------------------------------

## 25. What a Strong Senior-Level Interview Answer Should Emphasize

1.  Clearly separate control plane from data plane.
2.  Keep evaluation local and deterministic.
3.  Define exact evaluation precedence; ambiguous semantics cause
    production incidents.
4.  Use immutable snapshots and atomic publication for thread-safe
    reads.
5.  Keep rollout cohorts stable across requests and instances.
6.  Make safe defaults explicit at each call site.
7.  Use optimistic locking and append-only audit/revision history.
8.  Explain eventual consistency and the limits of kill-switch
    propagation.
9.  Avoid arbitrary expression execution.
10. Include observability, governance, cleanup, and flag lifecycle.
11. Explain the trade-off between polling simplicity and push freshness.
12. Benchmark the hot path rather than inventing throughput claims.

## 26. Suggested Interview Walkthrough (45--60 minutes)

  -----------------------------------------------------------------------
                                      Time Discussion
  ---------------------------------------- ------------------------------
                                  0--5 min Clarify requirements, flag
                                           types, environments, and
                                           safety expectations.

                                 5--10 min Separate control plane and
                                           data plane.

                                10--18 min Define domain model,
                                           evaluation precedence, and
                                           rule semantics.

                                18--25 min Explain deterministic rollout
                                           and targeting.

                                25--35 min Draw class diagram and explain
                                           design patterns.

                                35--42 min Design schema, versioning,
                                           audit, and rollback.

                                42--50 min Discuss snapshot refresh,
                                           concurrency, and failures.

                                50--60 min Cover scaling, observability,
                                           security, and follow-ups.
  -----------------------------------------------------------------------

## 27. Final Design Summary

The recommended design is a **local-evaluation feature flag platform**:

-   PostgreSQL is the source of truth for flag metadata, environment
    configurations, revisions, and audit events.
-   A management service validates and transactionally updates
    configurations.
-   Each application embeds a Java SDK.
-   The SDK periodically fetches configuration and publishes an
    immutable snapshot through an `AtomicReference`.
-   The evaluator applies a documented precedence: safe fallback for
    missing config, global disable, ordered targeting rules,
    deterministic rollout, then default-off.
-   The public API is small and makes the caller's safe default
    explicit.
-   Optimistic locking prevents lost administrative updates.
-   Revisions and audit events support rollback and governance.

The key senior-engineering insight is that **flag evaluation must be a
cheap, deterministic, in-process decision, while configuration
management is an asynchronous control-plane workflow**.
