# 1. Java Fundamentals

Each topic below follows the agreed 12-part note structure on its own: Concept, Core Concepts, How It Works, Architecture / Internal Mechanics, Practical Examples, Trade-offs & Design Decisions, Failure / Performance Considerations, Technical Lead Perspective, Must Know, Should Know, Deep Dive, Quick Revision Checklist.

Topics: 1.1 JVM, JDK and JRE (compilation and bytecode) · 1.2 Stack vs Heap · 1.3 Java Memory Model · 1.4 Garbage Collection · 1.5 Primitive vs Reference Types and Pass-by-Value · 1.6 `==`, `equals()` and `hashCode()` · 1.7 Immutability · 1.8 String Pool, String vs StringBuilder vs StringBuffer · 1.9 `final` and `static` · 1.10 Exception Hierarchy, Checked vs Unchecked · 1.11 Generics · 1.12 Enums, Records and Sealed Classes · 1.13 Optional · 1.14 Functional Interfaces, Lambdas and Streams

────────

## 1.1 JVM, JDK and JRE (Compilation and Bytecode)

### Concept
Java source is not executed directly by the operating system. It is compiled into **bytecode** (`.class` files) which a **Java Virtual Machine (JVM)** executes. The JDK, JRE and JVM are three layers of the platform: development tools, runtime package, and execution engine.

### Core Concepts
- **JDK**: development kit with `javac`, `jar`, `jlink`, `jcmd`, `jfr`, `jshell` plus a runtime.
- **JRE**: the runtime package (JVM plus class libraries). Modern distributions no longer ship a separate JRE; `jlink` can build a trimmed runtime.
- **JVM**: loads bytecode, verifies it, manages memory, and interprets or compiles it to native code.
- **Specification vs implementation**: the JVM Specification defines required behaviour; **HotSpot** is the dominant implementation (others: OpenJ9, GraalVM). Flags, collector names and tiered compilation are HotSpot details.
- **"Write once, run anywhere"** precisely means bytecode targets the JVM specification, and each platform supplies a conforming JVM.

### How It Works
1. `javac` compiles `.java` into `.class` bytecode.
2. `java` starts a JVM process.
3. A class loader loads classes on demand.
4. The JVM links (verify, prepare, resolve) and initializes them (static initializers).
5. Bytecode starts running in the interpreter.
6. Frequently executed methods are compiled by the JIT into native code.
7. The CPU executes the native instructions.

### Architecture / Internal Mechanics
```
.java --javac--> .class --ClassLoader--> JVM
                                          |-- Interpreter
                                          |-- JIT: C1 (quick) -> C2 (aggressive, profile-based)
                                          `-- Runtime areas: heap, thread stacks, metaspace, code cache
```
**Class loading**: loading (find and define the class; bootstrap, platform and application loaders use parent delegation), linking (verification, preparation of static fields with default values, resolution of symbolic references), initialization (static initializers run once, thread-safely). **Tiered compilation**: code starts interpreted; hot code is compiled by C1 then C2, using runtime profiles for inlining and escape analysis; assumptions that later fail trigger **deoptimization** back to the interpreter.

### Practical Examples
```java
public class Calculator { public int add(int a, int b) { return a + b; } }
```
`javac Calculator.java` produces `Calculator.class`; `javap -c Calculator` shows the bytecode. At first `add` runs interpreted; if it becomes hot, the JIT may inline and compile it. Benchmark code therefore needs warm-up (use JMH), or results are meaningless.

### Trade-offs & Design Decisions
The JVM gives portability and runtime optimization based on observed behaviour, at the cost of startup time (class loading, JIT warm-up), memory overhead and operational tuning. Alternatives: ahead-of-time native images (fast start, low memory, but reflection constraints and typically lower peak throughput), or CDS/AppCDS to speed class loading.

### Failure / Performance Considerations
| Symptom | Possible area |
|---|---|
| `NoClassDefFoundError` | class present at compile time, missing or failed initialization at runtime |
| `ClassNotFoundException` | dynamic load failed |
| Slow first requests | class loading, JIT warm-up, CPU limits slowing JIT threads |
| Dependency conflicts | two jars with the same class; first on the classpath wins |
Treat a JVM symptom as a hypothesis; confirm with metrics, GC logs, thread dumps and profiling before changing flags.

### Technical Lead Perspective
Decide the JDK distribution and LTS upgrade cadence (17, 21, 25) and communicate benefits (records, virtual threads, GC improvements) against library compatibility. Standardise container JVM options. Gate traffic with readiness probes so cold instances are not hit at full load.

### Must Know
JDK vs JRE vs JVM; source to bytecode to execution; class loader role; interpreter vs JIT and why warm-up exists.

### Should Know
Class loading phases; linking and initialization; tiered compilation; specification vs HotSpot.

### Deep Dive
Class loader hierarchy and custom loaders; inlining, escape analysis, deoptimization; CDS/AppCDS; GraalVM native image trade-offs; `invokedynamic`.

### Quick Revision Checklist
- [ ] Explain JDK, JRE, JVM without mixing them
- [ ] Describe how `.java` becomes running machine code
- [ ] Explain class loading phases and parent delegation
- [ ] Explain interpreter vs JIT and warm-up

────────

## 1.2 Stack vs Heap

### Concept
The JVM uses separate runtime memory areas for different purposes. The **heap** holds objects and arrays and is garbage-collected; each thread has its own **stack** of frames for method execution.

### Core Concepts
- **Heap**: shared by all threads; objects and arrays; managed by GC.
- **Thread stack**: one per thread; a **frame** per method invocation with local variables, operand stack and return information.
- **Reference**: a value in a frame (or field) pointing to an object; it is not the object.
- **Metaspace and native memory**: class metadata, JIT code cache, direct buffers, thread stacks themselves; outside the Java heap.

### How It Works
```java
public void process() {
    User user = new User();   // reference 'user' in the frame; User object on the heap
    calculate(user);          // new frame pushed for calculate()
}
```
When `process()` returns, its frame is popped. If no live reference to the `User` remains, it becomes eligible for GC.

### Architecture / Internal Mechanics
```
Thread A stack: [process: user --------+]
Thread B stack: [handle: order --+     |
                                 v     v
Heap (shared):              [Order]  [User]
```
Local variables are naturally thread-confined; heap objects reachable from several threads can be shared, so shared mutable heap state is where concurrency bugs live.

### Practical Examples
```java
Order order = loadOrder();   // reference in frame, Order on heap
process(order);              // if process mutates a shared Order, thread safety matters
```
Deep recursion adds one frame per call; too deep gives `StackOverflowError`.

### Trade-offs & Design Decisions
Stack frames are cheap and automatically reclaimed but limited per thread (`-Xss`); the heap is flexible but requires GC and synchronization if shared. Avoid the absolute rule "primitives on the stack, objects on the heap": escape analysis can remove allocations, and primitive fields of heap objects live on the heap.

### Failure / Performance Considerations
- `StackOverflowError`: excessive recursion or deep call stacks.
- `OutOfMemoryError: Java heap space`: heap exhaustion.
- Many short-lived objects increase allocation and GC activity.
- A memory leak is unintended reachability, not "lost" memory.
- Container limits include heap plus metaspace, thread stacks and native buffers; a container can be OOM-killed with a healthy heap.

### Technical Lead Perspective
When diagnosing, separate: heap usage, stack depth, unexpected object retention, allocation rate, and native memory. Do not treat every memory problem as "increase the heap". Size containers with `-XX:MaxRAMPercentage` and headroom rather than setting `-Xmx` equal to the limit.

### Must Know
Heap is shared, stacks are per thread; references vs objects; stack overflow vs heap exhaustion; shared heap objects matter for concurrency.

### Should Know
Frames; reachability; thread-local vs shared state; heap vs process memory.

### Deep Dive
Escape analysis and scalar replacement; thread stack sizing; native memory tracking; heap generations.

### Quick Revision Checklist
- [ ] Explain where a reference and its object live
- [ ] Distinguish `StackOverflowError` from heap exhaustion
- [ ] Explain why heap sharing creates concurrency issues
- [ ] Explain why container memory exceeds heap size

────────

## 1.3 Java Memory Model

### Concept
The Java Memory Model (JMM) defines when a write by one thread is guaranteed to be visible to another and which reorderings are allowed. Without it, compilers and CPUs may cache and reorder operations in ways that make multi-threaded programs behave unpredictably.

### Core Concepts
- **Visibility**: whether one thread sees another's writes.
- **Atomicity**: an operation happens as one indivisible step (`count++` is not).
- **Ordering**: compilers and CPUs may reorder instructions; the JMM limits this across **happens-before** edges.
- **Happens-before**: if A happens-before B, A's effects are visible to B. Main edges: monitor unlock then later lock of the same monitor; `volatile` write then later read of that variable; `Thread.start()` and `Thread.join()`; final-field freeze on constructor completion.
- **Safe publication**: making an object visible to other threads in a fully constructed state.

### How It Works
Each thread may keep values in registers or CPU caches. When thread 1 writes a field and thread 2 reads it, thread 2 is guaranteed to see the write only if a happens-before relationship links them. Synchronization actions (locks, `volatile`, thread start/join, concurrent collections) create these edges.

### Architecture / Internal Mechanics
```
Thread 1: data = 42;  ready = true;   (ready is NOT volatile)
Thread 2: while(!ready){}  print(data);
```
Without a happens-before edge, thread 2 may never see `ready == true`, or may see `ready == true` and a stale `data` because writes were reordered. Declaring `ready` volatile creates the edge: the write to `data` before the volatile write becomes visible after the volatile read.

### Practical Examples
```java
class Task implements Runnable {
    private volatile boolean running = true;     // visibility for a stop flag
    public void stop() { running = false; }
    public void run() { while (running) { /* work */ } }
}
```
`volatile` is correct for a flag; it is not enough for `count++`, which needs `AtomicInteger`, a lock, or `LongAdder`.

### Trade-offs & Design Decisions
`synchronized` gives mutual exclusion and visibility; `volatile` gives visibility and ordering only; atomics give lock-free single-variable atomicity; immutable objects with final fields avoid the problem. Prefer not sharing mutable state at all.

### Failure / Performance Considerations
Typical bugs: stale reads, infinite loops waiting for a flag, partially constructed objects visible to other threads, broken double-checked locking (needs `volatile`). They appear under load and are hard to reproduce, so correctness must be designed in rather than tested in.

### Technical Lead Perspective
Set rules: prefer immutability and framework-managed concurrency, document shared state and its guarding lock, review for check-then-act and unsafe publication, and use proven concurrent classes. Cover details in chapter 3.

### Must Know
Visibility, atomicity, ordering; happens-before; what `volatile` does and does not do; why shared mutable state needs synchronization.

### Should Know
Safe publication; final field guarantees; double-checked locking requirement.

### Deep Dive
Formal happens-before and synchronization order; memory barriers; JMM vs hardware models; data races vs race conditions.

### Quick Revision Checklist
- [ ] Define visibility, atomicity, ordering with an example each
- [ ] List four happens-before edges
- [ ] Explain why `volatile` does not fix `count++`
- [ ] Explain safe publication

────────

## 1.4 Garbage Collection

### Concept
Garbage collection automatically reclaims heap memory occupied by objects that the program can no longer reach, removing manual memory management and a class of memory-safety bugs, at the cost of runtime work and possible pauses.

### Core Concepts
- **Reachability**: an object is live if reachable from **GC roots** (thread stacks, static fields, JNI references). Cycles among unreachable objects are collected (no reference counting).
- **Generational hypothesis**: most objects die young. The young generation (Eden plus survivor spaces) is collected often; survivors are promoted to the old generation.
- **Stop-the-world (STW)** pauses: application threads halted at safepoints.
- **Reference types**: strong, `SoftReference` (cleared under memory pressure), `WeakReference` (cleared when only weakly reachable), `PhantomReference` (cleanup hooks; prefer `Cleaner`). `finalize()` is deprecated for removal.
- **Collectors (HotSpot)**: Serial, Parallel (throughput), G1 (default since Java 9; region-based, pause-target driven), ZGC and Shenandoah (concurrent, low pause). Generational ZGC was added in JDK 21 as an opt-in mode (`-XX:+ZGenerational`), became the default ZGC mode in JDK 23 (JEP 474), and the non-generational mode was removed in JDK 24 (JEP 490).

### How It Works
New objects are allocated in Eden. When Eden fills, a young collection copies live objects to survivor space or promotes them to the old generation. When the old generation fills past a threshold, a collection of old regions occurs (in G1, concurrent marking then mixed collections). Compaction avoids fragmentation.

### Architecture / Internal Mechanics
```
Heap (G1): many equal-sized regions, each tagged Eden / Survivor / Old / Humongous
Marking: from roots, trace reachable objects; unmarked = garbage
Evacuation: copy live objects into free regions, reclaim the source regions
```
Large objects (humongous in G1) are allocated in dedicated regions and can strain collection. Concurrent collectors do most work while the application runs, using barriers, at the cost of CPU and some throughput.

### Practical Examples
Enable logging and inspect it:
```
java -Xlog:gc*:file=gc.log -XX:MaxRAMPercentage=70 -jar app.jar
```
A rising heap level after each full collection indicates a leak; frequent young collections with high allocation rate indicate allocation pressure.

### Trade-offs & Design Decisions
| Choice | Fits | Trade-off |
|---|---|---|
| Parallel | batch, throughput | longer pauses |
| G1 | balanced default | tuning around pause goals |
| ZGC / Shenandoah | strict latency, large heaps | more CPU/memory overhead |
Choose by latency SLO, heap size and CPU headroom; measure rather than assume.

### Failure / Performance Considerations
- Memory leak: objects reachable unintentionally (static collections, unbounded caches, unremoved listeners, `ThreadLocal` in pooled threads, class-loader leaks).
- Long pauses from heap pressure, humongous allocations or undersized heap.
- `OutOfMemoryError` variants: heap space, metaspace, unable to create native thread, GC overhead limit.
- Diagnose with GC logs, heap dump (`jcmd <pid> GC.heap_dump`) analysed in Eclipse MAT, JFR allocation profiling.

### Technical Lead Perspective
Standardise GC logging and heap-dump-on-OOM to persistent storage, set container-aware sizing, track allocation rate and pause metrics on dashboards, and require evidence before tuning flags. Prefer reducing allocation and fixing leaks over flag-fiddling.

### Must Know
Reachability and roots; generations; STW pauses; G1 as default and when to consider ZGC; what a Java memory leak is.

### Should Know
Reference types; humongous objects; GC logs; heap dump analysis.

### Deep Dive
G1 mixed collections and remembered sets; ZGC colored pointers and load barriers; safepoints; Shenandoah; tuning pause goals.

### Quick Revision Checklist
- [ ] Explain reachability and GC roots
- [ ] Explain generational collection
- [ ] Compare Parallel, G1, ZGC use cases
- [ ] Describe diagnosing a leak and long pauses

────────

## 1.5 Primitive vs Reference Types and Pass-by-Value

### Concept
Java has primitive types that hold values directly and reference types that hold references to objects. Java passes arguments **by value** always; for objects, the value copied is the reference.

### Core Concepts
- **Primitives**: `byte short int long float double boolean char`.
- **Reference types**: classes, interfaces, arrays, enums; may be `null`.
- **Wrapper types** (`Integer`, `Long`...): objects that box primitives; `Integer.valueOf` caches -128 to 127.
- **Autoboxing/unboxing**: automatic conversion; unboxing `null` throws `NullPointerException`.
- **Pass-by-value**: the callee receives a copy of the argument value.

### How It Works
For primitives the copy is the value, so the callee cannot change the caller's variable. For objects the copy is the reference: both caller and callee point to the same object, so mutations are visible, but reassigning the parameter does not affect the caller.

### Architecture / Internal Mechanics
```
caller: sb --------> [StringBuilder "a"]
callee: sb' (copy) -/
callee: sb' = new StringBuilder("new")   // sb' now points elsewhere; caller's sb unchanged
```

### Practical Examples
```java
void change(StringBuilder sb) { sb.append("x"); sb = new StringBuilder("new"); }
StringBuilder s = new StringBuilder("a"); change(s);   // s is "ax"

Integer a = 127, b = 127;     // a == b  true (cached)
Integer c = 1000, d = 1000;   // c == d  false; use equals()
```

### Trade-offs & Design Decisions
Primitives are compact and fast; wrappers are required for generics and nullability but cost memory and allocation. Prefer primitives for hot paths and counters; avoid `List<Integer>` for large numeric data when profiling shows pressure. Prefer immutable parameters to avoid hidden mutation.

### Failure / Performance Considerations
`NullPointerException` from unboxing; `==` on wrappers; unintended mutation of an object passed to a method; boxing in tight loops causing garbage and slow code; `long` vs `int` overflow.

### Technical Lead Perspective
Set conventions: do not mutate arguments unless documented, prefer immutable DTOs, flag `==` on boxed types in review, use static analysis for null-safety.

### Must Know
Java is always pass-by-value; what is copied for objects; wrapper caching; unboxing `null`.

### Should Know
Boxing costs; primitives in generics limitation; defensive copying.

### Deep Dive
Value types (Project Valhalla, in development); escape analysis eliminating boxing; primitive specialisations in streams (`IntStream`).

### Quick Revision Checklist
- [ ] Demonstrate pass-by-value with an object
- [ ] Explain the `Integer` cache pitfall
- [ ] Explain boxing costs and the NPE risk

────────

## 1.6 `==`, `equals()` and `hashCode()`

### Concept
`==` tests identity (or primitive value equality); `equals()` defines logical equality; `hashCode()` supports hash-based collections. They must be consistent for objects to work as keys.

### Core Concepts
- `==` compares primitives by value and references by identity.
- `Object.equals` defaults to identity; override for value semantics.
- **equals contract**: reflexive, symmetric, transitive, consistent, and `x.equals(null)` is false.
- **hashCode contract**: if `a.equals(b)` then `a.hashCode() == b.hashCode()`; equal hash codes do not imply equality.

### How It Works
`HashMap` computes the key's hash to choose a bucket, then compares entries in that bucket using `equals`. If equal objects have different hash codes, they land in different buckets and lookups fail.

### Architecture / Internal Mechanics
```
put(key): h = hash(key.hashCode()); bucket = (n-1) & h
get(key): same bucket; then match by hash AND equals()
Mutable key changed after put => hashCode changes => entry unreachable
```

### Practical Examples
```java
public record Money(BigDecimal amount, String currency) {}   // equals/hashCode generated

class Customer {
    private final String id;
    @Override public boolean equals(Object o) {
        return this == o || (o instanceof Customer c && id.equals(c.id));
    }
    @Override public int hashCode() { return id.hashCode(); }
}
```
Pitfall: `BigDecimal("2.0").equals(new BigDecimal("2.00"))` is false (scale differs); use `compareTo` for numeric equality.

### Trade-offs & Design Decisions
Use immutable fields for equality, a business or stable identifier, and records where suitable. For JPA entities, base equality on a stable key with care about null id before persistence and about lazy proxies (chapter 7); avoid Lombok `@Data` on entities.

### Failure / Performance Considerations
Overriding one without the other breaks `HashMap`/`HashSet`; a poor `hashCode` (constant) degrades lookups to long bucket chains (tree bins mitigate worst cases); mutable keys get "lost"; inheritance can break symmetry.

### Technical Lead Perspective
Require `equals` and `hashCode` to be overridden together or generated, review key classes in maps/sets, and prefer value objects. Add tests for the contract (EqualsVerifier).

### Must Know
`==` vs `equals`; the hashCode contract and its failure mode in hash collections.

### Should Know
`Objects.equals/hash`; records; `BigDecimal` equality; mutable keys.

### Deep Dive
Symmetry with subclasses; hash spreading and treeified bins; identity hash codes.

### Quick Revision Checklist
- [ ] State both contracts
- [ ] Explain how breaking them breaks `HashMap`
- [ ] Explain why mutable map keys are dangerous

────────

## 1.7 Immutability

### Concept
An immutable object cannot change after construction. Immutability makes objects thread-safe, shareable and predictable.

### Core Concepts
- Rules: `final` class (or private constructors), `final` fields, no setters, defensive copies of mutable inputs and outputs, no escape of `this` during construction.
- **Shallow vs deep immutability**: a record holding a `List` is only shallowly immutable.
- **Unmodifiable view vs copy**: `Collections.unmodifiableList` is a view of a list others may still mutate; `List.copyOf` is a snapshot.
- Examples: `String`, `LocalDate`, `List.of`, records (shallow).

### How It Works
State is fixed at construction through the constructor. Changes produce new objects (`with`-style methods). Final fields also receive JMM safe-publication guarantees, so other threads see the fully constructed state.

### Architecture / Internal Mechanics
```java
public final class Range {
    private final int from, to;
    private final List<String> tags;
    public Range(int from, int to, List<String> tags) {
        this.from = from; this.to = to; this.tags = List.copyOf(tags);   // defensive copy
    }
    public List<String> tags() { return tags; }                          // already unmodifiable
}
```

### Practical Examples
Use immutable DTOs and value objects (`Money`, `Email`), immutable configuration, and immutable events in messaging. Sharing one immutable object across threads needs no locking.

### Trade-offs & Design Decisions
Benefits: thread safety, simpler reasoning, safe keys and caching. Costs: extra allocation for each change (usually negligible), awkwardness with frameworks needing no-arg constructors and setters (JPA entities are typically mutable).

### Failure / Performance Considerations
Hidden mutability through exposed collections or mutable components; `unmodifiable` views leaking later changes; large objects copied frequently (use persistent structures or builders sparingly).

### Technical Lead Perspective
Make immutability the default for DTOs, events and value objects; accept mutability deliberately for entities and performance-critical buffers. Review constructors for defensive copies.

### Must Know
Rules of immutability; benefits for concurrency; view vs copy.

### Should Know
Shallow vs deep; records; builders and `with` methods.

### Deep Dive
Persistent data structures; final field semantics in the JMM; immutability and serialization frameworks.

### Quick Revision Checklist
- [ ] List the rules of an immutable class
- [ ] Explain `unmodifiableList` vs `List.copyOf`
- [ ] Explain why immutability helps concurrency

────────

## 1.8 String Pool, String vs StringBuilder vs StringBuffer

### Concept
`String` is an immutable sequence of characters. Because strings are used everywhere, Java interns literals in a **string pool**, and provides mutable builders for efficient construction.

### Core Concepts
- **String immutability**: a `String` never changes; operations return new strings.
- **String pool**: literals with identical content share one pooled object; it lives on the heap (since Java 7).
- **`intern()`**: returns the pooled instance of a string.
- **`StringBuilder`**: mutable, not synchronised, fast.
- **`StringBuffer`**: mutable, synchronised legacy class; rarely the right choice.

### How It Works
`"a" == "a"` is true because both literals refer to one pooled object; `new String("a") == "a"` is false because `new` creates a separate object. Concatenation with `+` in a loop creates a new string each iteration. Since Java 9 the compiler compiles simple concatenation using `invokedynamic`.

### Architecture / Internal Mechanics
```
Pool: "a" --> [String "a"]
s1 = "a"         -> pooled object
s2 = new String("a") -> separate heap object (s2.intern() == s1)
```
Immutability lets `String` cache its `hashCode` and makes it a safe map key and safe to share between threads.

### Practical Examples
```java
StringBuilder sb = new StringBuilder();
for (String part : parts) sb.append(part).append(',');   // one growing buffer
String result = sb.toString();
```
Use `String.join`, text blocks for multi-line text, and `equals()` (not `==`) for comparison. Prefer `char[]` for passwords because strings linger until GC; never log secrets.

### Trade-offs & Design Decisions
`StringBuilder` for single-threaded construction; `StringBuffer` only for legacy shared-builder code (and even then external design is usually better). `+` is fine for a few operands outside loops. Interning manually trades memory for lookup cost and is rarely worth it.

### Failure / Performance Considerations
`==` on strings gives unreliable results; concatenation in loops creates garbage and O(n²) copying; very large strings consume heap; logging concatenated messages eagerly wastes CPU (use parameterised logging).

### Technical Lead Perspective
Standardise logging with placeholders, ban string comparison with `==`, and watch for secrets in strings and logs.

### Must Know
Immutability; pool and `==` vs `equals`; the three types and when to use each.

### Should Know
`intern()`, text blocks, `String.join`, parameterised logging.

### Deep Dive
Compact strings (Latin-1 or UTF-16 storage); concatenation via `invokedynamic`; string deduplication in G1.

### Quick Revision Checklist
- [ ] Explain why `new String("a") != "a"`
- [ ] Choose among String, StringBuilder, StringBuffer
- [ ] Explain why strings are good map keys

────────

## 1.9 `final` and `static`

### Concept
`final` restricts reassignment, overriding or extension; `static` attaches a member to the class rather than to instances.

### Core Concepts
- `final` variable: assigned once. For references, the reference cannot be rebound, but the object may still be mutable.
- `final` method: cannot be overridden. `final` class: cannot be extended.
- `static` field/method: belongs to the class; initialised during class initialization.
- **Static nested class** has no implicit outer reference; an **inner class** holds one.
- **Static initializer**: runs once when the class is initialized.

### How It Works
The compiler rejects second assignments to final variables. Final fields receive JMM guarantees: after the constructor finishes, other threads see their values. Static members are stored with the class (metaspace metadata, static values in the heap's class mirror) and live as long as the class is loaded.

### Architecture / Internal Mechanics
```java
class Config {
    private static final Map<String,String> DEFAULTS = Map.of("mode","safe"); // immutable constant
    private static int counter;                                              // mutable global state (avoid)
}
```
Class initialization is thread-safe: the JVM guarantees a static initializer runs once, which enables the initialization-on-demand holder idiom for lazy singletons.

### Practical Examples
Constants as `static final`; utility methods as static; a nested `Builder` as a static nested class. Avoid mutable static caches without bounds.

### Trade-offs & Design Decisions
Static mutable state is hidden global state: hard to test, thread-unsafe, and a leak source. Static utility methods are simple but cannot be overridden or easily mocked; use injected dependencies for behaviour with collaborators. `final` classes improve safety but hinder proxying (CGLIB) and mocking.

### Failure / Performance Considerations
Memory leaks via static collections; inner classes retaining outer instances; order-of-initialization surprises; `final` on a mutable object giving false comfort; Spring proxies failing on final classes or methods.

### Technical Lead Perspective
Prefer `final` fields and local variables by default, ban mutable static state in services, and agree on when static helpers are acceptable.

### Must Know
Meaning of each `final` use; `static` semantics; static state risks.

### Should Know
Static nested vs inner; class initialization; effect on testing.

### Deep Dive
Class initialization locking and deadlocks; constant inlining of `static final` primitives and strings at compile time; final field freeze.

### Quick Revision Checklist
- [ ] Explain `final` reference vs immutable object
- [ ] Explain static state risks
- [ ] Distinguish static nested and inner classes

────────

## 1.10 Exception Hierarchy, Checked vs Unchecked

### Concept
Exceptions are objects that signal abnormal conditions and transfer control to a handler. Java distinguishes **checked** exceptions (must be declared or handled) from **unchecked** ones.

### Core Concepts
```
Throwable
 |- Error                 (OutOfMemoryError, StackOverflowError) - not normally caught
 `- Exception
     |- checked           (IOException, SQLException) - compiler enforces handling
     `- RuntimeException  (unchecked: NullPointerException, IllegalArgumentException)
```
- **try-with-resources** closes `AutoCloseable` resources; exceptions thrown by close are **suppressed** and attached.
- **Cause chaining**: wrap an exception while keeping the original.

### How It Works
When thrown, the JVM unwinds frames until a matching `catch` is found; `finally` runs on all paths. The exception object captures a stack trace at creation.

### Architecture / Internal Mechanics
Stack trace capture (`fillInStackTrace`) is the main cost. Exception tables in bytecode map instruction ranges to handlers; no cost is paid on the non-throwing path beyond table size.

### Practical Examples
```java
try (var in = Files.newInputStream(path)) {
    return parse(in);
} catch (IOException e) {
    throw new ConfigLoadException("Cannot load " + path, e);   // keep the cause
}
```
Spring translates persistence exceptions into unchecked `DataAccessException`, and `@ControllerAdvice` maps domain exceptions to HTTP responses (chapter 6).

### Trade-offs & Design Decisions
Checked: forces callers to consider recoverable conditions but leaks implementation details across layers and works poorly with lambdas. Unchecked: concise, favoured by Spring and modern libraries, but easier to ignore. Alternative: return a `Result` sealed type for expected business outcomes.

### Failure / Performance Considerations
Anti-patterns: swallowing exceptions, catching `Exception` or `Throwable` broadly, losing the cause, using exceptions for normal control flow, logging and rethrowing (duplicate noise), exposing stack traces to API clients. High-frequency exceptions cost latency due to stack traces. In `finally`, a throwing statement can mask the original exception.

### Technical Lead Perspective
Define an exception policy: where to translate, which exceptions are domain errors, how they map to HTTP/status codes and metrics, and a single place to log. Review for swallowed exceptions.

### Must Know
Hierarchy; checked vs unchecked; try-with-resources; cause chaining.

### Should Know
Suppressed exceptions; custom exception design; anti-patterns.

### Deep Dive
Exception tables; `StackOverflowError` handling; `Result` types vs exceptions; sneaky throws.

### Quick Revision Checklist
- [ ] Draw the hierarchy
- [ ] Justify unchecked exceptions in Spring code
- [ ] List five exception anti-patterns

────────

## 1.11 Generics

### Concept
Generics add compile-time type safety to classes and methods by parameterising them over types, removing casts and catching type errors early.

### Core Concepts
- **Type parameters**: `List<String>`, `<T extends Comparable<T>>`.
- **Type erasure**: parameters are removed after compilation; the runtime sees raw types.
- **Wildcards**: `? extends T` (read), `? super T` (write), `?` unknown.
- **PECS**: Producer Extends, Consumer Super.
- **Invariance**: `List<Object>` is not a supertype of `List<String>`; arrays are covariant.
- **Raw types**: unparameterised generics, to be avoided.

### How It Works
The compiler checks types and inserts casts and **bridge methods** where needed, then erases type parameters. This preserves binary compatibility with pre-generics code.

### Architecture / Internal Mechanics
Because of erasure, `new T()`, `instanceof List<String>`, generic array creation and overloads differing only in type arguments are not allowed. Reified type information must be passed explicitly (for example `Class<T>` or `TypeReference<T>` for Jackson).

### Practical Examples
```java
static <T> void copy(List<? extends T> src, List<? super T> dst) {   // PECS
    for (T t : src) dst.add(t);
}
static <T extends Comparable<? super T>> T max(Collection<? extends T> c) { /* ... */ }

Object[] arr = new String[1];  arr[0] = 1;   // compiles, throws ArrayStoreException
```

### Trade-offs & Design Decisions
Generics improve API safety but complex wildcard signatures hurt readability; keep public APIs simple and use bounded types only when they add value. Avoid raw types and unchecked casts; suppress warnings narrowly and with justification.

### Failure / Performance Considerations
Heap pollution from raw types producing `ClassCastException` far from the cause; erasure surprises with reflection and serialization; boxing when using primitives as type arguments.

### Technical Lead Perspective
Enforce no raw types, no broad `@SuppressWarnings("unchecked")`, and readable generic APIs. Teach PECS for library code.

### Must Know
Purpose; erasure and its consequences; invariance; wildcards; PECS.

### Should Know
Bounded types; bridge methods; generic methods.

### Deep Dive
Type inference; capture conversion; recursive bounds; reification proposals.

### Quick Revision Checklist
- [ ] Explain erasure and what it forbids
- [ ] Apply PECS to a method signature
- [ ] Explain array covariance vs generic invariance

────────

## 1.12 Enums, Records and Sealed Classes

### Concept
These three features model domain data safely: enums for fixed sets of constants, records for immutable data carriers, and sealed types for closed hierarchies enabling exhaustive pattern matching.

### Core Concepts
- **Enum**: a class with a fixed set of singleton instances; can have fields, methods and per-constant behaviour; `EnumMap`/`EnumSet` are compact and fast.
- **Record** (Java 16+): concise immutable data class; generated constructor, accessors, `equals`, `hashCode`, `toString`; compact constructors for validation; shallowly immutable.
- **Sealed class/interface** (Java 17+): `sealed ... permits ...` restricts direct subtypes.
- **Pattern matching for `switch`** (final in Java 21) with exhaustiveness checking over sealed hierarchies.

### How It Works
Enums are instantiated once at class initialization and are thread-safe singletons. Records are final classes whose components define state. For a sealed hierarchy, the compiler knows every permitted subtype, so a `switch` covering all of them needs no `default`, and adding a subtype produces compile errors where handling is missing.

### Architecture / Internal Mechanics
```java
sealed interface Result<T> permits Ok, Err {}
record Ok<T>(T value) implements Result<T> {}
record Err<T>(String message) implements Result<T> {}

String render(Result<?> r) {
    return switch (r) {
        case Ok<?> o  -> "ok";
        case Err<?> e -> e.message();
    };
}
```

### Practical Examples
Use enums for statuses with behaviour (`OrderStatus.canCancel()`), records for DTOs and value objects (`record Money(BigDecimal amount, String currency)`), and sealed types for domain states or API results so illegal states are unrepresentable.

### Trade-offs & Design Decisions
Enums are fixed at compile time (not for data that changes at runtime). Do not persist `ordinal()`; persist names or explicit codes. Records are not suitable as JPA entities and are only shallowly immutable. Sealed types trade extensibility for exhaustiveness; use where the set of cases is genuinely closed.

### Failure / Performance Considerations
Reordering enum constants breaks persisted ordinals; Jackson and enum unknown values can fail deserialization; records with mutable components allow mutation; adding a sealed subtype breaks existing switches by design (a feature, but requires coordinated change across modules).

### Technical Lead Perspective
Establish defaults: records for DTOs and events, enums for closed vocabularies, sealed types for variant domain results. Plan serialization compatibility for enums in public APIs (unknown-value handling).

### Must Know
What each feature is for; record auto-generated members; sealed exhaustiveness.

### Should Know
`EnumMap`/`EnumSet`; compact constructors; shallow immutability; enums in persistence.

### Deep Dive
Record patterns and nested pattern matching; sealed hierarchies across modules; enum constant-specific bodies; serialization of records.

### Quick Revision Checklist
- [ ] Model a closed hierarchy with sealed + records and switch over it
- [ ] Explain why not to persist `ordinal()`
- [ ] State record limitations

────────

## 1.13 Optional

### Concept
`Optional<T>` is a container for a value that may be absent. It makes absence explicit in method return types rather than returning `null`.

### Core Concepts
- Creation: `Optional.of`, `ofNullable`, `empty`.
- Transformation: `map`, `flatMap`, `filter`.
- Extraction: `orElse`, `orElseGet`, `orElseThrow`, `ifPresent`, `ifPresentOrElse`.
- `Optional` is not `Serializable` by design.

### How It Works
`map` applies a function only when a value is present; `flatMap` is used when the function itself returns an `Optional`. `orElse(x)` evaluates `x` eagerly; `orElseGet(supplier)` evaluates lazily.

### Architecture / Internal Mechanics
It is an ordinary object allocated on the heap (the JIT may eliminate it via escape analysis). It is meant for return values, not for fields, parameters or collections.

### Practical Examples
```java
Optional<User> find(String id);

String city = find(id).map(User::address).map(Address::city).orElse("unknown");
User u = find(id).orElseThrow(() -> new UserNotFound(id));
```

### Trade-offs & Design Decisions
Use for return types where "not found" is expected. Do not use as a method parameter or entity field, and do not wrap collections (return an empty collection). Alternatives: empty collections, null-object, exceptions, or `Result` types.

### Failure / Performance Considerations
`get()` without checking throws `NoSuchElementException`; `orElse(expensiveCall())` pays the cost even when present; `Optional<Optional<T>>` and `Optional` in streams of nullable values add noise; allocation overhead in hot paths.

### Technical Lead Perspective
Agree conventions: return `Optional` from finders, never return `null` from public methods that could return `Optional`, ban `Optional.get()` without a guard, and combine with nullability annotations elsewhere.

### Must Know
Purpose and creation; `map/flatMap/orElseGet/orElseThrow`; where not to use it.

### Should Know
`orElse` vs `orElseGet`; `ifPresentOrElse`; interaction with Spring Data finders.

### Deep Dive
Escape analysis and allocation; `Optional` vs null-safe types in other languages; stream integration (`Optional.stream()`).

### Quick Revision Checklist
- [ ] List valid and invalid places for `Optional`
- [ ] Explain `orElse` vs `orElseGet`
- [ ] Explain `map` vs `flatMap`

────────

## 1.14 Functional Interfaces, Lambdas and Streams

### Concept
Functional interfaces, lambdas and streams provide a declarative style for passing behaviour and processing data pipelines.

### Core Concepts
- **Functional interface**: exactly one abstract method (`Function`, `Predicate`, `Supplier`, `Consumer`, `BiFunction`, `UnaryOperator`, `Comparator`, `Runnable`, `Callable`); optional `@FunctionalInterface`.
- **Lambda**: an implementation of a functional interface; captures **effectively final** variables.
- **Method reference**: shorthand such as `String::length`.
- **Stream**: a lazy pipeline over a source; intermediate operations (`filter`, `map`, `flatMap`, `sorted`, `distinct`) and one terminal operation (`collect`, `reduce`, `forEach`, `findFirst`).
- **Collectors**: `toList`, `groupingBy`, `partitioningBy`, `toMap`, `counting`.

### How It Works
Building a stream does nothing; the terminal operation pulls elements through the pipeline one at a time (fused per element for stateless operations). Short-circuiting operations (`limit`, `findFirst`, `anyMatch`) stop early. A stream can be consumed only once. Lambdas are compiled using `invokedynamic`, with captured values bound at creation.

### Architecture / Internal Mechanics
```
source -> filter -> map -> sorted(barrier: buffers all) -> collect
```
Stateful operations such as `sorted` and `distinct` buffer elements. `parallel()` splits work across the shared `ForkJoinPool.commonPool()`.

### Practical Examples
```java
Map<String, Long> countByStatus = orders.stream()
    .filter(o -> o.total().compareTo(BigDecimal.TEN) > 0)
    .collect(Collectors.groupingBy(Order::status, Collectors.counting()));
```

### Trade-offs & Design Decisions
Streams express transformations clearly but are not inherently faster than loops, are harder to debug, and handle checked exceptions poorly. Use loops for complex control flow or when performance profiling demands. Parallel streams suit CPU-bound, stateless operations over large, easily split data; avoid for blocking I/O or small data.

### Failure / Performance Considerations
Side effects and shared mutation inside lambdas; reusing a consumed stream (`IllegalStateException`); `Collectors.toMap` duplicate-key exceptions; assuming `Stream.toList()` is mutable (it is unmodifiable); parallel streams starving the common pool and hurting other tasks; boxing in `Stream<Integer>` (use `IntStream`); large intermediate collections.

### Technical Lead Perspective
Set guidelines: keep pipelines short and readable, no side effects, prefer named methods over long lambdas, forbid parallel streams on request threads without measurement, and use primitive streams for numeric work.

### Must Know
Functional interface definition; lambda capture rules; stream laziness and terminal operations; common collectors; parallel stream caveats.

### Should Know
Method references; `flatMap`; primitive streams; short-circuiting; stateful vs stateless operations.

### Deep Dive
Spliterators and parallel decomposition; collector internals (supplier, accumulator, combiner); `invokedynamic` lambda linkage; stream pipeline fusion.

### Quick Revision Checklist
- [ ] Explain laziness and when work happens
- [ ] Write groupingBy with a downstream collector
- [ ] List five stream pitfalls
- [ ] Explain when parallel streams are appropriate

────────

## References and Verification Notes

- Code samples in this chapter (pass-by-value, Integer cache, string pool, `BigDecimal` equality, sealed/record `switch`, PECS, stream pitfalls, try-with-resources suppression, enums) were compiled and run on OpenJDK 21 and behaved as described.
- JEP 439 Generational ZGC (JDK 21): https://openjdk.org/jeps/439
- JEP 474 ZGC Generational Mode by Default (JDK 23): https://openjdk.org/jeps/474
- JEP 490 ZGC Remove the Non-Generational Mode (JDK 24): https://openjdk.org/jeps/490
- Not separately verified against documentation: G1 as default since Java 9; Java 16/17/21 feature-introduction versions for records, sealed classes and pattern-matching `switch`.
