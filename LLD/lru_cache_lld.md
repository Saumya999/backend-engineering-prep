# Low-Level Design (LLD): Thread-Safe Extensible LRU Cache

---

## 1. Problem Statement & Requirements

Design and implement an **LRU (Least Recently Used) Cache** that supports $O(1)$ average time complexity for both retrieval and insertion operations, while remaining extensible for enterprise use cases (e.g., swapping eviction policies, concurrency support, and observability).

### Functional Requirements
1. **`get(K key)`**: Retrieve the value associated with the key if it exists in the cache; otherwise, return `Optional.empty()` (or `null`). Accessing an element marks it as the **most recently used**.
2. **`put(K key, V value)`**: Insert or update the key-value pair. If the cache reaches its maximum capacity, evict the **least recently used** item before inserting the new item.
3. **`remove(K key)`**: Explicitly delete a key-value pair from the cache.
4. **`size()` & `clear()`**: Return current element count and reset the cache state.

### Non-Functional Requirements
* **Time Complexity**: $O(1)$ for `get`, `put`, and `remove`.
* **Space Complexity**: $O(C)$ where $C$ is the maximum capacity of the cache.
* **Thread Safety**: Safe for concurrent reads and writes in multi-threaded environments.
* **Extensibility**: Adhere to SOLID principles so eviction strategies (LRU, LFU, FIFO) or storage backends can be swapped without modifying core client contracts.

---

## 2. Core Data Structures & Design Choices

To achieve strict $O(1)$ time complexity for both lookup and recency reordering, we combine two complementary data structures:

| Component | Data Structure | Time Complexity | Design Justification |
| :--- | :--- | :--- | :--- |
| **Fast Lookup** | `HashMap<K, Node<K, V>>` | $O(1)$ | Maps keys directly to node references in memory, bypassing linear traversal of the linked list. |
| **Ordering & Eviction** | **Doubly Linked List (DLL)** | $O(1)$ | Allows $O(1)$ removal of an arbitrary node (given its reference from the map) and $O(1)$ insertion at the head without shifting elements. |
| **Boundary Guards** | **Dummy `head` & `tail` Sentinels** | $O(1)$ | Eliminates `null` checks during node insertion/deletion at list boundaries, drastically reducing edge-case bugs. |
| **Concurrency Control** | `ReentrantReadWriteLock` / `ReentrantLock` | $O(1)$ | Ensures atomic updates across both the `HashMap` and the `DoublyLinkedList` so they never fall out of sync. |

### Why Doubly Linked List over Singly Linked List?
In a Singly Linked List, deleting an arbitrary node requires access to its *predecessor* node, which takes $O(N)$ traversal to find. A Doubly Linked List stores both `prev` and `next` pointers, enabling $O(1)$ self-detachment: `node.prev.next = node.next; node.next.prev = node.prev;`.

### Why Not `java.util.LinkedHashMap`?
While Java's `LinkedHashMap` offers an `accessOrder = true` constructor and `removeEldestEntry()`, interviewers expect you to build the underlying pointers and locking mechanisms from scratch to demonstrate mastery over memory references, pointer manipulation, and thread synchronization.

---

## 3. Architecture & Colorful Mermaid Diagrams

### 3.1 System Architecture & Data Flow
This diagram illustrates how the `CacheClient` interacts with the thread-safe `LRUCache`, which coordinates lookups via `ConcurrentMap`/`HashMap` and recency ordering via `DoublyLinkedList`.

```mermaid
flowchart LR
    classDef client fill:#3b82f6,stroke:#1d4ed8,stroke-width:2px,color:#ffffff,font-weight:bold;
    classDef cache fill:#10b981,stroke:#047857,stroke-width:2px,color:#ffffff,font-weight:bold;
    classDef map fill:#f59e0b,stroke:#b45309,stroke-width:2px,color:#ffffff,font-weight:bold;
    classDef dll fill:#8b5cf6,stroke:#5b21b6,stroke-width:2px,color:#ffffff,font-weight:bold;
    classDef listener fill:#ec4899,stroke:#be185d,stroke-width:2px,color:#ffffff,font-weight:bold;

    Client["Client Application"]:::client
    Cache["LRUCache<K, V>\n(Thread-Safe Facade)"]:::cache
    HashMap["HashMap<K, Node<K, V>>\nO(1) Key Lookup"]:::map
    DLL["DoublyLinkedList<K, V>\nO(1) Recency Order"]:::dll
    Observer["EvictionListener<K, V>\n(Metrics / Logging)"]:::listener

    Client -->|"get(key) / put(key, val)"| Cache
    Cache -->|"1. Lookup Node Ref"| HashMap
    HashMap -.->|"Returns Node<K,V>"| Cache
    Cache -->|"2. Move to Head / Evict Tail"| DLL
    DLL -.->|"Evicted Node"| Observer
```

---

### 3.2 UML Class Diagram
The design decouples the `Cache` interface, the `EvictionPolicy`, the `DoublyLinkedList` data structure, and the `EvictionListener` observer.

```mermaid
classDiagram
    class Cache~K, V~ {
        <<interface>>
        +get(K key) Optional~V~
        +put(K key, V value) void
        +remove(K key) boolean
        +size() int
        +clear() void
    }

    class EvictionPolicy~K~ {
        <<interface>>
        +keyAccessed(K key) void
        +evictKey() Optional~K~
        +removeKey(K key) void
        +clear() void
    }

    class EvictionListener~K, V~ {
        <<interface>>
        +onEviction(K key, V value) void
    }

    class LRUCache~K, V~ {
        -int capacity
        -Map~K, V~ storage
        -EvictionPolicy~K~ evictionPolicy
        -EvictionListener~K, V~ evictionListener
        -ReentrantLock lock
        +get(K key) Optional~V~
        +put(K key, V value) void
        +remove(K key) boolean
        +size() int
        +clear() void
    }

    class LRUEvictionPolicy~K~ {
        -DoublyLinkedList~K~ dll
        -Map~K, Node~K~~ nodeMap
        +keyAccessed(K key) void
        +evictKey() Optional~K~
        +removeKey(K key) void
        +clear() void
    }

    class DoublyLinkedList~K~ {
        -Node~K~ head
        -Node~K~ tail
        +addFirst(Node~K~ node) void
        +remove(Node~K~ node) void
        +moveToFirst(Node~K~ node) void
        +removeLast() Node~K~
        +isEmpty() boolean
    }

    class Node~K~ {
        +K key
        +Node~K~ prev
        +Node~K~ next
    }

    Cache <|.. LRUCache : implements
    EvictionPolicy <|.. LRUEvictionPolicy : implements
    LRUCache o-- EvictionPolicy : delegates ordering
    LRUCache o-- EvictionListener : notifies on eviction
    LRUEvictionPolicy *-- DoublyLinkedList : manages
    DoublyLinkedList *-- Node : contains

    style Cache fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style EvictionPolicy fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style EvictionListener fill:#fce7f3,stroke:#db2777,stroke-width:2px,color:#831843
    style LRUCache fill:#d1fae5,stroke:#059669,stroke-width:2px,color:#064e3b
    style LRUEvictionPolicy fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style DoublyLinkedList fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
    style Node fill:#f3f4f6,stroke:#4b5563,stroke-width:2px,color:#1f2937
```

---

### 3.3 Sequence Diagram: `put(key, value)` with Eviction
This sequence diagram walks through inserting a new key when the cache is already at full capacity.

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Cache as LRUCache
    participant Lock as ReentrantLock
    participant Policy as LRUEvictionPolicy
    participant DLL as DoublyLinkedList
    participant Listener as EvictionListener

    Client->>Cache: put("K4", "V4")
    Cache->>Lock: lock()
    activate Lock
    Cache->>Cache: Check if "K4" exists in storage (False)
    Cache->>Cache: Check storage.size() >= capacity (True)
    Cache->>Policy: evictKey()
    activate Policy
    Policy->>DLL: removeLast()
    DLL-->>Policy: returns Node("K1")
    Policy->>Policy: nodeMap.remove("K1")
    Policy-->>Cache: Optional.of("K1")
    deactivate Policy
    Cache->>Cache: evictedVal = storage.remove("K1")
    Cache->>Listener: onEviction("K1", evictedVal)
    Cache->>Cache: storage.put("K4", "V4")
    Cache->>Policy: keyAccessed("K4")
    Policy->>DLL: addFirst(Node("K4"))
    Cache->>Lock: unlock()
    deactivate Lock
    Cache-->>Client: void
```

---

### 3.4 Persistence / Backup Schema (ERD Diagram)
In production systems (e.g., write-behind caching or warm restarts), cache state or eviction audit logs are persisted to a relational store. Below is the **Entity-Relationship Diagram (ERD)** for Cache Snapshots and Eviction Audit Logs.

```mermaid
erDiagram
    CACHE_INSTANCE ||--o{ CACHE_ENTRY : "stores"
    CACHE_INSTANCE ||--o{ EVICTION_AUDIT_LOG : "records"

    CACHE_INSTANCE {
        uuid instance_id PK "Unique cache cluster/node ID"
        varchar cache_name "e.g., user-session-cache"
        int max_capacity "Configured capacity limit"
        varchar eviction_policy "LRU, LFU, FIFO"
        timestamp created_at "Initialization timestamp"
    }

    CACHE_ENTRY {
        uuid entry_id PK "Surrogate primary key"
        uuid instance_id FK "References CACHE_INSTANCE"
        varchar cache_key "Serialized lookup key"
        text cache_value "JSON/Base64 payload"
        timestamp last_accessed_at "Used for warm-start ordering"
        timestamp expires_at "Optional TTL expiration"
    }

    EVICTION_AUDIT_LOG {
        bigint log_id PK "Auto-incrementing audit ID"
        uuid instance_id FK "References CACHE_INSTANCE"
        varchar evicted_key "Key removed from memory"
        varchar eviction_reason "CAPACITY_EXCEEDED | EXPIRED | MANUAL"
        timestamp evicted_at "Exact eviction timestamp"
    }
```

---

## 4. Design Patterns Applied

1. **Strategy Pattern (`EvictionPolicy<K>`)**:
    * **Where**: Decoupling key ordering (`LRUEvictionPolicy`) from key-value storage (`LRUCache`).
    * **Why**: Follows the **Open/Closed Principle**. If product requirements change to LFU (Least Frequently Used) or FIFO, you simply implement a new `EvictionPolicy` without altering `LRUCache`.
2. **Observer Pattern (`EvictionListener<K, V>`)**:
    * **Where**: `LRUCache` notifies registered listeners whenever an entry is evicted.
    * **Why**: Enables clean separation of concerns for telemetry, Prometheus metrics, resource cleanup (e.g., closing file handles), or write-behind database persistence.
3. **Builder Pattern (`LRUCache.Builder<K, V>`)**:
    * **Where**: Constructing `LRUCache` instances with optional parameters (`capacity`, `evictionPolicy`, `evictionListener`).
    * **Why**: Avoids telescoping constructors and validates invariants (e.g., `capacity > 0`) before object instantiation.
4. **Sentinel / Null Object Pattern (Dummy `head` & `tail` + No-Op Listener)**:
    * **Where**: Dummy nodes in `DoublyLinkedList` and default no-op lambda `(k, v) -> {}` for `EvictionListener`.
    * **Why**: Eliminates defensive `if (head == null)` and `if (listener != null)` checks throughout the codebase.

---

## 5. Java Implementation (Multi-Tab Code Structure)

Below is the complete, production-ready Java 17+ implementation organized by file tabs.

<div class="code-tabs">

#### Tab 1: `Cache.java` (Core Interface)
```java
package com.lld.cache;

import java.util.Optional;

public interface Cache<K, V> {
    Optional<V> get(K key);
    void put(K key, V value);
    boolean remove(K key);
    int size();
    void clear();
}
```

#### Tab 2: `EvictionPolicy.java` (Strategy Interface)
```java
package com.lld.cache.policy;

import java.util.Optional;

public interface EvictionPolicy<K> {
    void keyAccessed(K key);
    Optional<K> evictKey();
    void removeKey(K key);
    void clear();
}
```

#### Tab 3: `EvictionListener.java` (Observer Interface)
```java
package com.lld.cache.listener;

@FunctionalInterface
public interface EvictionListener<K, V> {
    void onEviction(K key, V value);
}
```

#### Tab 4: `DoublyLinkedList.java` (O(1) Node Management)
```java
package com.lld.cache.datastructure;

public class DoublyLinkedList<K> {

    public static class Node<K> {
        public final K key;
        public Node<K> prev;
        public Node<K> next;

        public Node(K key) {
            this.key = key;
        }
    }

    private final Node<K> head;
    private final Node<K> tail;

    public DoublyLinkedList() {
        this.head = new Node<>(null); // Dummy head (Most Recently Used boundary)
        this.tail = new Node<>(null); // Dummy tail (Least Recently Used boundary)
        this.head.next = this.tail;
        this.tail.prev = this.head;
    }

    public void addFirst(Node<K> node) {
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }

    public void remove(Node<K> node) {
        if (node == null || node == head || node == tail) {
            return;
        }
        node.prev.next = node.next;
        node.next.prev = node.prev;
        node.prev = null;
        node.next = null;
    }

    public void moveToFirst(Node<K> node) {
        remove(node);
        addFirst(node);
    }

    public Node<K> removeLast() {
        if (isEmpty()) {
            return null;
        }
        Node<K> lruNode = tail.prev;
        remove(lruNode);
        return lruNode;
    }

    public boolean isEmpty() {
        return head.next == tail;
    }

    public void clear() {
        head.next = tail;
        tail.prev = head;
    }
}
```

#### Tab 5: `LRUEvictionPolicy.java` (LRU Strategy Implementation)
```java
package com.lld.cache.policy;

import com.lld.cache.datastructure.DoublyLinkedList;
import com.lld.cache.datastructure.DoublyLinkedList.Node;

import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

public class LRUEvictionPolicy<K> implements EvictionPolicy<K> {

    private final DoublyLinkedList<K> dll;
    private final Map<K, Node<K>> nodeMap;

    public LRUEvictionPolicy() {
        this.dll = new DoublyLinkedList<>();
        this.nodeMap = new HashMap<>();
    }

    @Override
    public void keyAccessed(K key) {
        Node<K> node = nodeMap.get(key);
        if (node != null) {
            dll.moveToFirst(node);
        } else {
            Node<K> newNode = new Node<>(key);
            dll.addFirst(newNode);
            nodeMap.put(key, newNode);
        }
    }

    @Override
    public Optional<K> evictKey() {
        Node<K> evictedNode = dll.removeLast();
        if (evictedNode == null) {
            return Optional.empty();
        }
        nodeMap.remove(evictedNode.key);
        return Optional.of(evictedNode.key);
    }

    @Override
    public void removeKey(K key) {
        Node<K> node = nodeMap.remove(key);
        if (node != null) {
            dll.remove(node);
        }
    }

    @Override
    public void clear() {
        dll.clear();
        nodeMap.clear();
    }
}
```

#### Tab 6: `LRUCache.java` (Thread-Safe Cache Core & Builder)
```java
package com.lld.cache;

import com.lld.cache.listener.EvictionListener;
import com.lld.cache.policy.EvictionPolicy;
import com.lld.cache.policy.LRUEvictionPolicy;

import java.util.HashMap;
import java.util.Map;
import java.util.Objects;
import java.util.Optional;
import java.util.concurrent.locks.ReentrantLock;

public class LRUCache<K, V> implements Cache<K, V> {

    private final int capacity;
    private final Map<K, V> storage;
    private final EvictionPolicy<K> evictionPolicy;
    private final EvictionListener<K, V> evictionListener;
    private final ReentrantLock lock;

    private LRUCache(Builder<K, V> builder) {
        this.capacity = builder.capacity;
        this.storage = new HashMap<>(builder.capacity);
        this.evictionPolicy = builder.evictionPolicy;
        this.evictionListener = builder.evictionListener;
        this.lock = new ReentrantLock();
    }

    @Override
    public Optional<V> get(K key) {
        Objects.requireNonNull(key, "Cache key cannot be null");
        lock.lock();
        try {
            if (!storage.containsKey(key)) {
                return Optional.empty();
            }
            evictionPolicy.keyAccessed(key);
            return Optional.of(storage.get(key));
        } finally {
            lock.unlock();
        }
    }

    @Override
    public void put(K key, V value) {
        Objects.requireNonNull(key, "Cache key cannot be null");
        Objects.requireNonNull(value, "Cache value cannot be null");

        K evictedKey = null;
        V evictedValue = null;

        lock.lock();
        try {
            if (storage.containsKey(key)) {
                storage.put(key, value);
                evictionPolicy.keyAccessed(key);
                return;
            }

            if (storage.size() >= capacity) {
                Optional<K> keyToEvict = evictionPolicy.evictKey();
                if (keyToEvict.isPresent()) {
                    evictedKey = keyToEvict.get();
                    evictedValue = storage.remove(evictedKey);
                }
            }

            storage.put(key, value);
            evictionPolicy.keyAccessed(key);
        } finally {
            lock.unlock();
        }

        // Notify listener outside the lock to prevent deadlocks or latency spikes
        if (evictedKey != null) {
            evictionListener.onEviction(evictedKey, evictedValue);
        }
    }

    @Override
    public boolean remove(K key) {
        Objects.requireNonNull(key, "Cache key cannot be null");
        lock.lock();
        try {
            if (!storage.containsKey(key)) {
                return false;
            }
            storage.remove(key);
            evictionPolicy.removeKey(key);
            return true;
        } finally {
            lock.unlock();
        }
    }

    @Override
    public int size() {
        lock.lock();
        try {
            return storage.size();
        } finally {
            lock.unlock();
        }
    }

    @Override
    public void clear() {
        lock.lock();
        try {
            storage.clear();
            evictionPolicy.clear();
        } finally {
            lock.unlock();
        }
    }

    public static class Builder<K, V> {
        private final int capacity;
        private EvictionPolicy<K> evictionPolicy = new LRUEvictionPolicy<>();
        private EvictionListener<K, V> evictionListener = (k, v) -> {};

        public Builder(int capacity) {
            if (capacity <= 0) {
                throw new IllegalArgumentException("Capacity must be greater than 0");
            }
            this.capacity = capacity;
        }

        public Builder<K, V> evictionPolicy(EvictionPolicy<K> evictionPolicy) {
            this.evictionPolicy = Objects.requireNonNull(evictionPolicy);
            return this;
        }

        public Builder<K, V> evictionListener(EvictionListener<K, V> evictionListener) {
            this.evictionListener = Objects.requireNonNull(evictionListener);
            return this;
        }

        public LRUCache<K, V> build() {
            return new LRUCache<>(this);
        }
    }
}
```

#### Tab 7: `Main.java` (Driver & Concurrency Verification)
```java
package com.lld.cache;

public class Main {
    public static void main(String[] args) {
        Cache<String, String> cache = new LRUCache.Builder<String, String>(3)
                .evictionListener((key, val) -> 
                    System.out.println("[EVICTED] Key: " + key + ", Value: " + val))
                .build();

        cache.put("USER_1", "Alice");
        cache.put("USER_2", "Bob");
        cache.put("USER_3", "Charlie");

        // Access USER_1 -> Moves USER_1 to Most Recently Used (MRU)
        // Order (MRU -> LRU): USER_1, USER_3, USER_2
        System.out.println("Get USER_1: " + cache.get("USER_1").orElse("MISS"));

        // Insert USER_4 -> Capacity exceeded! Evicts LRU (USER_2)
        cache.put("USER_4", "Diana");

        System.out.println("Get USER_2 (should be MISS): " + cache.get("USER_2").orElse("MISS"));
        System.out.println("Current Cache Size: " + cache.size());
    }
}
```

</div>

---

## 6. Interview Follow-Up Questions & Trade-offs

1. **Why use `ReentrantLock` instead of `ReentrantReadWriteLock`?**
    * In an LRU Cache, a `get()` operation is **not** a pure read—it mutates the Doubly Linked List by moving the accessed node to the head. Therefore, `get()` requires exclusive write access to the pointer structure, making a standard `ReentrantLock` (or `synchronized`) cleaner and faster without lock-upgrading overhead.
2. **How would you scale this for high-concurrency workloads (e.g., 100k+ QPS)?**
    * **Striped Locking / Segmentation**: Partition the keyspace into $N$ independent shards (similar to Java 7 `ConcurrentHashMap` or Caffeine's ring-buffer approach), using `Math.abs(key.hashCode() % numSegments)` so threads operating on different keys do not contend on a single lock.
3. **Why invoke `evictionListener.onEviction(...)` outside the `try/finally` lock block?**
    * Holding a lock while invoking external user callbacks risks **deadlocks** (if the listener calls back into the cache) and **tail latency spikes** (if the listener performs I/O or logging).