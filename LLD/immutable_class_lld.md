# Low-Level Design (LLD): Custom Immutable `ImmutableText` (String-like Class in Java)

---

## 1. Problem Statement & Core Requirements

Design and implement an interview-grade, production-ready, **immutable character sequence class** (`ImmutableText`) in Java, modeled after `java.lang.String`.

### Functional Requirements
1. **Strict Immutability:** Once constructed, the state of `ImmutableText` cannot be mutated via subclassing, reflection tricks (as far as standard JVM encapsulation allows), or mutable input array/reference leaks.
2. **Core Operations:** Support `length()`, `charAt(int)`, `substring(int, int)`, `concat(ImmutableText)`, `equals(Object)`, `hashCode()`, and `compareTo(ImmutableText)`.
3. **Standard Java Interoperability:** Implement `CharSequence`, `Comparable<ImmutableText>`, and `Serializable`.
4. **String Pool / Flyweight Interning:** Provide a thread-safe `intern()` mechanism (analogous to `String.intern()`) to deduplicate identical instances in memory.
5. **Fluent Construction:** Provide an efficient, mutable companion builder (`ImmutableTextBuilder`) for $O(N)$ amortized concatenation without intermediate garbage collection overhead.

### Non-Functional Requirements
1. **Thread Safety:** Inherently thread-safe without external synchronization locks during read operations.
2. **Memory & Performance Optimization:**
    * Hash code caching (lazy evaluation).
    * Compact backing storage (`byte[]` with coder flag—Latin-1 vs. UTF-16, mirroring Java 9+ `Compact Strings`).
    * Zero-copy or bounded-copy slicing strategies where safe.
3. **Security & Predictability:** Safe to use as keys in `HashMap`, `ConcurrentHashMap`, and `HashSet`.

---

## 2. System Architecture & Colorful Mermaid Diagrams

### 2.1 High-Level Component Architecture

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#1e293b', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#38bdf8', 'lineColor': '#94a3b8', 'secondaryColor': '#0f172a', 'tertiaryColor': '#334155'}}}%%
flowchart TB
    subgraph ClientLayer["Client / Application Layer"]
        C1["Client Code"]
        C2["HashMap / ConcurrentHashMap Keys"]
    end

    subgraph CreationLayer["Object Creation & Mutability Boundary"]
        B["ImmutableTextBuilder<br/>(Mutable Buffer)"]
        F["ImmutableText.valueOf(...)<br/>(Static Factory)"]
    end

    subgraph CoreImmutable["Core Immutable Domain"]
        IT["final class ImmutableText<br/>- final byte[] value<br/>- final byte coder<br/>- int cachedHash"]
        CODEC["CharacterCodec<br/>(Latin1 vs UTF-16 Strategy)"]
    end

    subgraph FlyweightPool["Memory Deduplication Layer"]
        POOL["InternPool<br/>(WeakReference Concurrent Cache)"]
    end

    C1 -->|"1. Appends chars"| B
    B -->|"2. build() - Defensive Copy"| IT
    C1 -->|"Direct creation"| F
    F -->|"Encodes & wraps"| IT
    IT <-->|"Delegates encoding/decoding"| CODEC
    IT -->|"intern()"| POOL
    POOL -.->|"Returns canonical instance"| IT
    IT -->|"Safe O(1) cached hash"| C2

    style ClientLayer fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    style CreationLayer fill:#1e1b4b,stroke:#818cf8,stroke-width:2px,color:#f8fafc
    style CoreImmutable fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#f8fafc
    style FlyweightPool fill:#4c1d95,stroke:#c084fc,stroke-width:2px,color:#f8fafc
```

---

### 2.2 Detailed Class Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#1e293b', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#f472b6', 'lineColor': '#cbd5e1', 'secondaryColor': '#0f172a', 'tertiaryColor': '#1e293b'}}}%%
classDiagram
    direction TB

    class CharSequence {
        <<interface>>
        +length() int
        +charAt(int index) char
        +subSequence(int start, int end) CharSequence
        +toString() String
    }

    class Comparable~ImmutableText~ {
        <<interface>>
        +compareTo(ImmutableText other) int
    }

    class Serializable {
        <<interface>>
    }

    class ImmutableText {
        <<final>>
        -final byte[] value
        -final byte coder
        -int hash
        -boolean hashIsZero
        +static final byte LATIN1 = 0
        +static final byte UTF16 = 1
        +static final ImmutableText EMPTY
        -ImmutableText(byte[] value, byte coder)
        +static valueOf(char[] data) ImmutableText
        +static valueOf(String str) ImmutableText
        +length() int
        +charAt(int index) char
        +substring(int beginIndex, int endIndex) ImmutableText
        +concat(ImmutableText other) ImmutableText
        +intern() ImmutableText
        +equals(Object o) boolean
        +hashCode() int
        +compareTo(ImmutableText other) int
        +toString() String
    }

    class ImmutableTextBuilder {
        -byte[] buffer
        -int count
        -byte coder
        +ImmutableTextBuilder()
        +ImmutableTextBuilder(int capacity)
        +append(char c) ImmutableTextBuilder
        +append(ImmutableText text) ImmutableTextBuilder
        +append(String str) ImmutableTextBuilder
        +length() int
        +build() ImmutableText
        -ensureCapacity(int minCapacity) void
        -inflateToUtf16() void
    }

    class InternPool {
        <<singleton>>
        -static final ConcurrentHashMap~ImmutableText, WeakReference~ImmutableText~~ POOL
        -static final ReferenceQueue~ImmutableText~ REF_QUEUE
        +static intern(ImmutableText candidate) ImmutableText
        -static expungeStaleEntries() void
    }

    class CharacterCodec {
        <<utility>>
        +static canEncodeLatin1(char[] chars) boolean
        +static encodeLatin1(char[] chars) byte[]
        +static encodeUtf16(char[] chars) byte[]
        +static getChar(byte[] val, byte coder, int index) char
        +static putChar(byte[] val, byte coder, int index, char c) void
    }

    CharSequence <|.. ImmutableText : implements
    Comparable~ImmutableText~ <|.. ImmutableText : implements
    Serializable <|.. ImmutableText : implements

    ImmutableText ..> CharacterCodec : uses
    ImmutableText ..> InternPool : delegates intern()
    ImmutableTextBuilder ..> ImmutableText : creates
    ImmutableTextBuilder ..> CharacterCodec : uses
    InternPool o--> ImmutableText : caches weak refs
```

---

### 2.3 Sequence Diagram: `intern()` & Memory Deduplication Flow

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#0f172a', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#fbbf24', 'lineColor': '#94a3b8', 'actorBkg': '#1e293b', 'actorBorder': '#38bdf8', 'actorTextColor': '#f8fafc'}}}%%
sequenceDiagram
    autonumber
    actor Client
    participant T1 as t1: ImmutableText("hello")
    participant Pool as InternPool (ConcurrentHashMap)
    participant WeakRef as WeakReference<ImmutableText>

    Client->>T1: t1.intern()
    T1->>Pool: InternPool.intern(this)
    Pool->>Pool: expungeStaleEntries()
    Pool->>Pool: POOL.get(t1)
    alt Canonical instance exists & is alive
        Pool-->>WeakRef: get()
        WeakRef-->>Pool: existingInstance
        Pool-->>T1: existingInstance
        T1-->>Client: returns existingInstance (t1 eligible for GC)
    else Not in pool or GC'd
        Pool->>WeakRef: new WeakReference<>(t1, REF_QUEUE)
        Pool->>Pool: POOL.putIfAbsent(t1, weakRef)
        Pool-->>T1: t1
        T1-->>Client: returns t1 (now canonical)
    end
```

---

### 2.4 Data Storage & Pool Schema (ERD Representation)

Even though `ImmutableText` is an in-memory data structure, modeling its internal memory layout and `InternPool` index as an Entity-Relationship Diagram (ERD) clarifies ownership, cardinality, and key-value references:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#1e293b', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#10b981', 'lineColor': '#94a3b8'}}}%%
erDiagram
    IMMUTABLE_TEXT_INSTANCE {
        long object_header_id PK "JVM Mark/Klass Word"
        byte coder "0 = LATIN1 (1B/char), 1 = UTF16 (2B/char)"
        int cached_hash "Lazy 32-bit polynomial hash"
        boolean hash_is_zero "Distinguishes uncomputed 0 vs actual 0"
        long byte_array_ref FK "Points to isolated backing byte[]"
    }

    BACKING_BYTE_ARRAY {
        long array_id PK "Heap Array Address"
        int length "Exact byte length"
        byte[] raw_bytes "Encapsulated character payload"
    }

    INTERN_POOL_ENTRY {
        int bucket_hash PK "Computed from ImmutableText.hashCode()"
        long key_ref FK "Strong ref via WeakRef key wrapper"
        long weak_value_ref FK "WeakReference to canonical instance"
        long ref_queue_id "Tracks GC eligibility"
    }

    IMMUTABLE_TEXT_INSTANCE ||--|| BACKING_BYTE_ARRAY : "exclusively owns (1:1)"
    INTERN_POOL_ENTRY }o--|| IMMUTABLE_TEXT_INSTANCE : "deduplicates (0..1:1)"
```

---

## 3. Deep-Dive: Every Design Choice Explained

| # | Design Choice | Rationale & Interview Talking Points |
| :--- | :--- | :--- |
| **1** | **`final` Class Declaration** | Prevents inheritance (`extends ImmutableText`). Without `final`, a malicious or careless subclass could override `charAt()`, `equals()`, or `hashCode()` to return mutable state, breaking the Liskov Substitution Principle and `HashMap` security. |
| **2** | **`private final` Fields** | Guarantees visibility across threads via the **Java Memory Model (JMM)**. Per JLS §17.5, `final` fields initialized inside a constructor are guaranteed to be visible to all threads once the constructor finishes, without requiring `volatile` or `synchronized`. |
| **3** | **Defensive Copying on Input & Output** | If a caller passes `char[]` to `ImmutableText.valueOf(char[])`, retaining that reference allows the caller to mutate the array externally (`arr[0] = 'X'`). Cloning/encoding into a fresh `private` `byte[]` completely isolates internal state. Similarly, `toCharArray()` must return a fresh copy. |
| **4** | **Compact Representation (`byte[]` + `coder`)** | Inspired by JEP 254 (Java 9+ `String`). Standard Java `char` is 2 bytes (UTF-16), which wastes 50% memory for ASCII/Latin-1 text. Using `byte[]` + `byte coder` (`0` for Latin-1, `1` for UTF-16) cuts heap footprint in half for Western/ASCII workloads. |
| **5** | **Lazy Hash Code Caching (`hash` + `hashIsZero`)** | Computing polynomial hash ($s[0]\cdot 31^{n-1} + \dots$) is $O(N)$. Since `ImmutableText` never changes, we compute it once on the first `hashCode()` call and cache it. We include `boolean hashIsZero` so strings whose legitimate hash evaluates to `0` (e.g., `""` or `"pollinating code"`) are not recomputed repeatedly. |
| **6** | **Data-Race Benign Caching** | Notice `cachedHash` is a plain `int`, not `volatile`. Because `value` and `coder` are `final` and immutable, if two threads simultaneously compute `hashCode()`, both compute the exact same deterministic integer. A benign data race avoids `volatile` memory barrier overhead on every read. |
| **7** | **No Shared Backing Array on `substring()`** | Pre-Java 7 `String.substring()` shared the parent `char[]` with an `offset` and `count`. That caused severe **memory leaks** when a tiny 5-character substring retained a 10 MB parent buffer in memory. Our `substring()` copies only the requested slice into a right-sized array. |
| **8** | **WeakReference-Based `InternPool`** | A naive `ConcurrentHashMap<ImmutableText, ImmutableText>` would cause an OutOfMemoryError (memory leak) because interned strings would never be garbage collected. Wrapping entries in `WeakReference` + `ReferenceQueue` allows unused interned strings to be reclaimed by GC. |

---

## 4. Design Patterns Applied

### 4.1 Flyweight Pattern (`InternPool` & `EMPTY` Constant)
* **Where:** `ImmutableText.EMPTY` and `InternPool.intern(ImmutableText)`.
* **Why:** Applications often create thousands of duplicate strings (e.g., JSON keys, status codes like `"ACTIVE"`, country codes). Sharing a single canonical instance drastically reduces heap memory and allows fast reference equality checks (`a == b`) after interning.

### 4.2 Builder Pattern (`ImmutableTextBuilder`)
* **Where:** `ImmutableTextBuilder`.
* **Why:** Because `ImmutableText` is immutable, concatenating $N$ strings in a loop using `text = text.concat(next)` allocates $N$ intermediate arrays, leading to $O(N^2)$ time and heavy GC pressure. `ImmutableTextBuilder` encapsulates a mutable, dynamically resizing `byte[]` buffer (with automatic Latin-1 $\rightarrow$ UTF-16 inflation) and seals it into an `ImmutableText` upon `.build()`.

### 4.3 Static Factory Method Pattern (`valueOf`)
* **Where:** `ImmutableText.valueOf(char[])`, `ImmutableText.valueOf(String)`.
* **Why:** Unlike constructors (which must always allocate a new object), static factory methods can return cached instances (such as `ImmutableText.EMPTY` when `length == 0`) and decouple input encoding from internal storage representation.

### 4.4 Strategy Pattern (Implicit via `CharacterCodec`)
* **Where:** `CharacterCodec` handling `LATIN1` vs. `UTF16` byte manipulation.
* **Why:** Encapsulates the algorithmic differences between 1-byte and 2-byte character indexing, decoding, and array copying, keeping `ImmutableText` clean and maintainable.

---

## 5. Complete Java Implementation (Multi-Tab Code View)

Below is the complete, compilable Java 17+ implementation organized into logical files.

<!-- tabs:start -->

#### **ImmutableText.java**
```java
package com.lld.immutabletext;

import java.io.Serializable;
import java.util.Arrays;
import java.util.Objects;

/**
 * Interview-grade immutable character sequence modeled after java.lang.String.
 * Features compact storage (Latin-1 / UTF-16), JMM-safe finality,
 * lazy hash caching, and weak-referenced interning.
 */
public final class ImmutableText implements CharSequence, Comparable<ImmutableText>, Serializable {

    private static final long serialVersionUID = 1L;

    public static final byte LATIN1 = 0;
    public static final byte UTF16 = 1;

    public static final ImmutableText EMPTY = new ImmutableText(new byte[0], LATIN1);

    // Strictly private and final for JMM thread-safety guarantees
    private final byte[] value;
    private final byte coder;

    // Benign data-race cache for O(1) subsequent hash lookups
    private int hash;
    private boolean hashIsZero;

    // Package-private constructor: assumes caller already created a safe, isolated byte[]
    ImmutableText(byte[] value, byte coder) {
        this.value = value;
        this.coder = coder;
    }

    // --- Static Factory Methods ---

    public static ImmutableText valueOf(char[] chars) {
        Objects.requireNonNull(chars, "Input char array cannot be null");
        if (chars.length == 0) {
            return EMPTY;
        }
        if (CharacterCodec.canEncodeLatin1(chars)) {
            return new ImmutableText(CharacterCodec.encodeLatin1(chars), LATIN1);
        }
        return new ImmutableText(CharacterCodec.encodeUtf16(chars), UTF16);
    }

    public static ImmutableText valueOf(String str) {
        Objects.requireNonNull(str, "Input String cannot be null");
        if (str.isEmpty()) {
            return EMPTY;
        }
        return valueOf(str.toCharArray());
    }

    // --- Core CharSequence Operations ---

    @Override
    public int length() {
        return value.length >> coder; // Divide by 1 for LATIN1, divide by 2 for UTF16
    }

    @Override
    public char charAt(int index) {
        if (index < 0 || index >= length()) {
            throw new StringIndexOutOfBoundsException("Index: " + index + ", Length: " + length());
        }
        return CharacterCodec.getChar(value, coder, index);
    }

    public ImmutableText substring(int beginIndex, int endIndex) {
        int len = length();
        if (beginIndex < 0 || endIndex > len || beginIndex > endIndex) {
            throw new StringIndexOutOfBoundsException(
                String.format("Range [%d, %d) out of bounds for length %d", beginIndex, endIndex, len)
            );
        }
        if (beginIndex == 0 && endIndex == len) {
            return this;
        }
        int subLen = endIndex - beginIndex;
        if (subLen == 0) {
            return EMPTY;
        }

        // Copy only the required slice to avoid parent buffer memory leaks
        int byteStart = beginIndex << coder;
        int byteEnd = endIndex << coder;
        byte[] slicedBytes = Arrays.copyOfRange(value, byteStart, byteEnd);
        return new ImmutableText(slicedBytes, coder);
    }

    @Override
    public CharSequence subSequence(int start, int end) {
        return substring(start, end);
    }

    public ImmutableText concat(ImmutableText other) {
        Objects.requireNonNull(other, "Cannot concat null ImmutableText");
        if (other.length() == 0) {
            return this;
        }
        if (this.length() == 0) {
            return other;
        }

        // Fast path: same coder
        if (this.coder == other.coder) {
            byte[] merged = Arrays.copyOf(this.value, this.value.length + other.value.length);
            System.arraycopy(other.value, 0, merged, this.value.length, other.value.length);
            return new ImmutableText(merged, this.coder);
        }

        // Mixed coders: inflate Latin-1 operand to UTF-16
        byte[] thisUtf16 = (this.coder == UTF16) ? this.value : CharacterCodec.latin1ToUtf16(this.value);
        byte[] otherUtf16 = (other.coder == UTF16) ? other.value : CharacterCodec.latin1ToUtf16(other.value);

        byte[] merged = Arrays.copyOf(thisUtf16, thisUtf16.length + otherUtf16.length);
        System.arraycopy(otherUtf16, 0, merged, thisUtf16.length, otherUtf16.length);
        return new ImmutableText(merged, UTF16);
    }

    /**
     * Returns a canonical representation from the weak-referenced InternPool.
     */
    public ImmutableText intern() {
        return InternPool.intern(this);
    }

    /**
     * Defensive copy export so internal array cannot be leaked.
     */
    public char[] toCharArray() {
        int len = length();
        char[] result = new char[len];
        for (int i = 0; i < len; i++) {
            result[i] = CharacterCodec.getChar(value, coder, i);
        }
        return result;
    }

    // --- Object Contracts & Comparable ---

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof ImmutableText that)) return false;
        if (this.length() != that.length()) return false;

        if (this.coder == that.coder) {
            return Arrays.equals(this.value, that.value);
        }
        // Cross-coder comparison (Latin-1 vs UTF-16)
        int len = length();
        for (int i = 0; i < len; i++) {
            if (this.charAt(i) != that.charAt(i)) {
                return false;
            }
        }
        return true;
    }

    @Override
    public int hashCode() {
        int h = hash;
        if (h == 0 && !hashIsZero) {
            int len = length();
            for (int i = 0; i < len; i++) {
                h = 31 * h + charAt(i);
            }
            if (h == 0) {
                hashIsZero = true;
            } else {
                hash = h;
            }
        }
        return h;
    }

    @Override
    public int compareTo(ImmutableText other) {
        Objects.requireNonNull(other);
        int len1 = this.length();
        int len2 = other.length();
        int lim = Math.min(len1, len2);

        for (int i = 0; i < lim; i++) {
            char c1 = this.charAt(i);
            char c2 = other.charAt(i);
            if (c1 != c2) {
                return c1 - c2;
            }
        }
        return len1 - len2;
    }

    @Override
    public String toString() {
        return new String(toCharArray());
    }
}
```

#### **ImmutableTextBuilder.java**
```java
package com.lld.immutabletext;

import java.util.Arrays;
import java.util.Objects;

/**
 * Mutable companion builder for O(N) amortized construction of ImmutableText.
 * Automatically starts in compact LATIN1 mode and inflates to UTF16 only when needed.
 */
public final class ImmutableTextBuilder {

    private static final int DEFAULT_CAPACITY = 16;

    private byte[] buffer;
    private int count; // Number of characters currently stored
    private byte coder;

    public ImmutableTextBuilder() {
        this(DEFAULT_CAPACITY);
    }

    public ImmutableTextBuilder(int initialCapacity) {
        if (initialCapacity < 0) {
            throw new IllegalArgumentException("Negative capacity: " + initialCapacity);
        }
        this.buffer = new byte[initialCapacity];
        this.coder = ImmutableText.LATIN1;
        this.count = 0;
    }

    public ImmutableTextBuilder append(char c) {
        if (coder == ImmutableText.LATIN1 && c > 0xFF) {
            inflateToUtf16();
        }
        ensureCapacity(count + 1);
        CharacterCodec.putChar(buffer, coder, count, c);
        count++;
        return this;
    }

    public ImmutableTextBuilder append(ImmutableText text) {
        Objects.requireNonNull(text, "Cannot append null ImmutableText");
        int len = text.length();
        for (int i = 0; i < len; i++) {
            append(text.charAt(i));
        }
        return this;
    }

    public ImmutableTextBuilder append(String str) {
        Objects.requireNonNull(str, "Cannot append null String");
        for (int i = 0; i < str.length(); i++) {
            append(str.charAt(i));
        }
        return this;
    }

    public int length() {
        return count;
    }

    /**
     * Seals the builder contents into an ImmutableText via defensive right-sized copy.
     * Further mutations to this builder will NOT affect the returned ImmutableText.
     */
    public ImmutableText build() {
        if (count == 0) {
            return ImmutableText.EMPTY;
        }
        int exactByteLength = count << coder;
        byte[] finalBytes = Arrays.copyOf(buffer, exactByteLength);
        return new ImmutableText(finalBytes, coder);
    }

    private void ensureCapacity(int minCharCapacity) {
        int requiredBytes = minCharCapacity << coder;
        if (requiredBytes > buffer.length) {
            int newByteCapacity = Math.max(buffer.length * 2, requiredBytes);
            buffer = Arrays.copyOf(buffer, newByteCapacity);
        }
    }

    private void inflateToUtf16() {
        byte[] utf16Buffer = new byte[buffer.length * 2];
        for (int i = 0; i < count; i++) {
            char c = (char) (buffer[i] & 0xFF);
            CharacterCodec.putChar(utf16Buffer, ImmutableText.UTF16, i, c);
        }
        this.buffer = utf16Buffer;
        this.coder = ImmutableText.UTF16;
    }
}
```

#### **InternPool.java**
```java
package com.lld.immutabletext;

import java.lang.ref.Reference;
import java.lang.ref.ReferenceQueue;
import java.lang.ref.WeakReference;
import java.util.concurrent.ConcurrentHashMap;

/**
 * Thread-safe Flyweight pool for ImmutableText deduplication.
 * Uses WeakReferences + ReferenceQueue so unused interned strings can be garbage collected.
 */
final class InternPool {

    private static final ConcurrentHashMap<WeakKey, WeakReference<ImmutableText>> POOL =
        new ConcurrentHashMap<>();
    private static final ReferenceQueue<ImmutableText> REF_QUEUE = new ReferenceQueue<>();

    private InternPool() {
        // Utility class
    }

    static ImmutableText intern(ImmutableText candidate) {
        expungeStaleEntries();
        WeakKey lookupKey = new WeakKey(candidate, null);

        while (true) {
            WeakReference<ImmutableText> existingRef = POOL.get(lookupKey);
            if (existingRef != null) {
                ImmutableText canonical = existingRef.get();
                if (canonical != null) {
                    return canonical;
                }
                // Referent was cleared by GC concurrently; remove stale mapping
                POOL.remove(lookupKey, existingRef);
            }

            WeakKey registeredKey = new WeakKey(candidate, REF_QUEUE);
            WeakReference<ImmutableText> newRef = new WeakReference<>(candidate);
            WeakReference<ImmutableText> racedRef = POOL.putIfAbsent(registeredKey, newRef);

            if (racedRef == null) {
                return candidate;
            }
            ImmutableText racedCanonical = racedRef.get();
            if (racedCanonical != null) {
                return racedCanonical;
            }
            POOL.remove(registeredKey, racedRef);
        }
    }

    private static void expungeStaleEntries() {
        Reference<? extends ImmutableText> staleRef;
        while ((staleRef = REF_QUEUE.poll()) != null) {
            POOL.remove(staleRef);
        }
    }

    /**
     * WeakReference wrapper that preserves the referent's hashCode even after GC clears it,
     * allowing ConcurrentHashMap removal during ReferenceQueue cleanup.
     */
    private static final class WeakKey extends WeakReference<ImmutableText> {
        private final int hash;

        WeakKey(ImmutableText referent, ReferenceQueue<ImmutableText> queue) {
            super(referent, queue);
            this.hash = referent.hashCode();
        }

        @Override
        public int hashCode() {
            return hash;
        }

        @Override
        public boolean equals(Object obj) {
            if (this == obj) return true;
            if (!(obj instanceof WeakKey other)) return false;
            ImmutableText a = this.get();
            ImmutableText b = other.get();
            return a != null && a.equals(b);
        }
    }
}
```

#### **CharacterCodec.java**
```java
package com.lld.immutabletext;

/**
 * Strategy utility handling encoding, decoding, and inflation between
 * 1-byte LATIN1 and 2-byte UTF16 representations.
 */
final class CharacterCodec {

    private CharacterCodec() {
        // Utility class
    }

    static boolean canEncodeLatin1(char[] chars) {
        for (char c : chars) {
            if (c > 0xFF) {
                return false;
            }
        }
        return true;
    }

    static byte[] encodeLatin1(char[] chars) {
        byte[] bytes = new byte[chars.length];
        for (int i = 0; i < chars.length; i++) {
            bytes[i] = (byte) chars[i];
        }
        return bytes;
    }

    static byte[] encodeUtf16(char[] chars) {
        byte[] bytes = new byte[chars.length * 2];
        for (int i = 0; i < chars.length; i++) {
            putChar(bytes, ImmutableText.UTF16, i, chars[i]);
        }
        return bytes;
    }

    static byte[] latin1ToUtf16(byte[] latin1Bytes) {
        byte[] utf16Bytes = new byte[latin1Bytes.length * 2];
        for (int i = 0; i < latin1Bytes.length; i++) {
            char c = (char) (latin1Bytes[i] & 0xFF);
            putChar(utf16Bytes, ImmutableText.UTF16, i, c);
        }
        return utf16Bytes;
    }

    static char getChar(byte[] val, byte coder, int index) {
        if (coder == ImmutableText.LATIN1) {
            return (char) (val[index] & 0xFF);
        }
        int byteIdx = index << 1;
        return (char) (((val[byteIdx] & 0xFF) << 8) | (val[byteIdx + 1] & 0xFF));
    }

    static void putChar(byte[] val, byte coder, int index, char c) {
        if (coder == ImmutableText.LATIN1) {
            val[index] = (byte) c;
        } else {
            int byteIdx = index << 1;
            val[byteIdx] = (byte) (c >> 8);
            val[byteIdx + 1] = (byte) c;
        }
    }
}
```

#### **ImmutableTextDemoTest.java**
```java
package com.lld.immutabletext;

public class ImmutableTextDemoTest {

    public static void main(String[] args) {
        // 1. Immutability against input array mutation
        char[] raw = {'J', 'a', 'v', 'a'};
        ImmutableText t1 = ImmutableText.valueOf(raw);
        raw[0] = 'X'; // Mutating source array
        assert t1.toString().equals("Java") : "Immutability breached!";

        // 2. Builder with dynamic Latin-1 -> UTF-16 inflation
        ImmutableTextBuilder builder = new ImmutableTextBuilder();
        builder.append("Hello ").append("World ").append('🚀'); // Triggers UTF-16 inflation
        ImmutableText built = builder.build();
        assert built.toString().equals("Hello World 🚀");

        // 3. Flyweight Interning deduplication
        ImmutableText a = ImmutableText.valueOf("MICROSERVICE").intern();
        ImmutableText b = new ImmutableTextBuilder().append("MICRO").append("SERVICE").build().intern();
        assert a == b : "Interned references must point to the exact same object!";

        // 4. Safe Substring & Concatenation
        ImmutableText sub = a.substring(0, 5); // "MICRO"
        assert sub.toString().equals("MICRO");
        assert sub.concat(ImmutableText.valueOf("-API")).toString().equals("MICRO-API");

        System.out.println("All ImmutableText LLD assertions passed successfully!");
    }
}
```

<!-- tabs:end -->

---

## 6. Complexity Analysis & Trade-offs

| Operation | Time Complexity | Space Complexity | Notes |
| :--- | :--- | :--- | :--- |
| `valueOf(char[])` | $O(N)$ | $O(N)$ (1B or 2B/char) | Single pass to check Latin-1 eligibility + copy. |
| `length()` | $O(1)$ | $O(1)$ | Bitwise right shift `value.length >> coder`. |
| `charAt(index)` | $O(1)$ | $O(1)$ | Direct array offset lookup. |
| `substring(s, e)` | $O(e - s)$ | $O(e - s)$ | Copies slice to prevent parent array retention leak. |
| `concat(other)` | $O(N + M)$ | $O(N + M)$ | Allocates exact combined byte buffer. |
| `hashCode()` | $O(N)$ first call, $O(1)$ thereafter | $O(1)$ | Cached in `int hash`. |
| `equals(other)` | $O(1)$ best, $O(N)$ worst | $O(1)$ | Fast reference & length check first. |
| `intern()` | $O(1)$ amortized | $O(1)$ overhead | Backed by `ConcurrentHashMap` + `WeakReference`. |

### Key Follow-Up Questions in Interviews
1. **Why not use `Reflection` protection?**
    * In modern Java (Java 16+ with JEP 396 Strong Encapsulation), `Field.setAccessible(true)` on modularized packages throws `InaccessibleObjectException` unless explicitly opened via `--add-opens`. Additionally, sealing the module enforces strong encapsulation at the JVM level.
2. **How would you handle Serialization attacks (Deserialization spoofing)?**
    * Implement `readObject(ObjectInputStream in)` in `ImmutableText` to validate invariants (e.g., `coder` is strictly `0` or `1`, `value` is non-null and defensively cloned) so a crafted byte stream cannot inject a shared mutable `byte[]`.