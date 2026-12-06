# 3. Java Concurrency

Each topic below follows the agreed 12-part note structure on its own: Concept, Core Concepts, How It Works, Architecture / Internal Mechanics, Practical Examples, Trade-offs & Design Decisions, Failure / Performance Considerations, Technical Lead Perspective, Must Know, Should Know, Deep Dive, Quick Revision Checklist.

Topics: 3.1 Process vs Thread and Thread Lifecycle · 3.2 Runnable, Callable and Future · 3.3 ExecutorService and Thread Pools · 3.4 CompletableFuture · 3.5 Synchronization and Locks · 3.6 volatile and Atomic Classes · 3.7 Race Conditions, Deadlocks and Starvation · 3.8 Thread Safety and Concurrent Collections · 3.9 Parallel Streams · 3.10 Virtual Threads · 3.11 Concurrency Best Practices

────────

## 3.1 Process vs Thread and Thread Lifecycle

### Concept
A **process** is an isolated program instance with its own address space; a **thread** is a unit of execution inside a process that shares the process's heap with other threads but has its own stack and program counter. Concurrency exists to use multiple CPU cores (parallelism) and to keep the CPU busy while tasks wait on I/O.

### Core Concepts
- **Process**: separate memory space; communication via IPC, sockets, files. A JVM is one process.
- **Thread**: shares heap and static data; cheaper to create and switch than a process, but not free (stack memory, scheduling).
- **Concurrency vs parallelism**: concurrency is structuring work as independent tasks; parallelism is executing them at the same instant on multiple cores.
- **CPU-bound vs I/O-bound** work, which drives how many threads are useful.
- **Thread states** (`Thread.State`): `NEW`, `RUNNABLE`, `BLOCKED` (waiting for a monitor), `WAITING` (`wait()`, `join()`, `LockSupport.park`), `TIMED_WAITING` (`sleep`, timed waits), `TERMINATED`.
- **Daemon threads** do not keep the JVM alive.
- **Interruption**: a cooperative cancellation flag.

### How It Works
`new Thread(task)` is `NEW`; `start()` makes it `RUNNABLE`, and the OS scheduler runs it. It moves to `BLOCKED` when contending for a monitor, `WAITING`/`TIMED_WAITING` when waiting for a condition or time, and `TERMINATED` after `run()` returns or throws. `interrupt()` sets the interrupt flag; blocking methods (`sleep`, `wait`, `join`, `BlockingQueue.take`) throw `InterruptedException` and clear the flag.

### Architecture / Internal Mechanics
```
NEW --start()--> RUNNABLE <--> BLOCKED (monitor)
                     |  \--> WAITING / TIMED_WAITING (wait, join, park, sleep)
                     v
                TERMINATED
```
Platform threads map one-to-one to OS threads. The OS preempts them; the JVM does not control scheduling order. Each thread reserves stack memory (`-Xss`, commonly on the order of a megabyte by default on 64-bit platforms), which limits how many platform threads are practical.

### Practical Examples
```java
Thread t = new Thread(() -> {
    try { Thread.sleep(10_000); }
    catch (InterruptedException e) { Thread.currentThread().interrupt(); }  // restore the flag
}, "report-worker");
t.start(); t.interrupt(); t.join();
```
Reading a thread dump (`jcmd <pid> Thread.print`): many threads `BLOCKED` on the same monitor means contention; threads `WAITING` on a pool's queue are idle workers; the JVM prints "Found one Java-level deadlock" when it detects a lock cycle.

### Trade-offs & Design Decisions
Threads give parallelism and responsiveness but add shared-state hazards, memory cost and context-switch overhead. Do not create raw threads per task in application code; use executors (3.3). Use processes (or separate services) for isolation, threads for sharing.

### Failure / Performance Considerations
Swallowing `InterruptedException` makes tasks impossible to cancel; too many CPU-bound threads cause context-switch overhead; thread leaks (never-terminating non-daemon threads) prevent JVM exit; `OutOfMemoryError: unable to create native thread` when stack memory or OS limits are exhausted; unnamed threads make dumps unreadable.

### Technical Lead Perspective
Require named threads, a clear owner for every thread or pool, and an interruption policy. Teach the team to read thread dumps; capture several dumps a few seconds apart during incidents, since one dump is a snapshot.

### Must Know
Process vs thread; thread states; concurrency vs parallelism; interruption handling (propagate or restore the flag).

### Should Know
Daemon threads; thread-dump reading; CPU-bound vs I/O-bound distinction.

### Deep Dive
OS scheduling and context-switch cost; thread-stack sizing; `LockSupport` and `Unsafe.park`; thread-start memory-visibility guarantees (`start()` and `join()` create happens-before edges).

### Quick Revision Checklist
- [ ] Explain process vs thread and what threads share
- [ ] Name the six thread states and what causes each
- [ ] Handle `InterruptedException` correctly
- [ ] Diagnose a hang from thread dumps

────────

## 3.2 Runnable, Callable and Future

### Concept
`Runnable` and `Callable` represent units of work; `Future` represents the pending result of asynchronous work. Separating "what to run" from "how and where to run it" is the basis of the executor framework.

### Core Concepts
- **Runnable**: `void run()`; no return value; cannot throw checked exceptions.
- **Callable<V>**: `V call() throws Exception`; returns a value and may throw.
- **Future<V>**: `get()` (blocking), `get(timeout, unit)`, `cancel(mayInterruptIfRunning)`, `isDone()`, `isCancelled()`.
- **FutureTask**: implements both `Runnable` and `Future`.
- **ExecutionException** wraps the exception thrown by the task.

### How It Works
Submitting a `Callable` to an executor returns a `Future`. The worker runs the task and stores the result or exception; `get()` blocks until it is available, then returns the value or throws `ExecutionException` (cause = task exception), `CancellationException` or `TimeoutException`.

### Architecture / Internal Mechanics
`FutureTask` keeps a state (`NEW`, `COMPLETING`, `NORMAL`, `EXCEPTIONAL`, `CANCELLED`, `INTERRUPTING`, `INTERRUPTED`) and a wait queue of threads blocked in `get()`. `cancel(true)` interrupts the running thread, but the task only stops if it responds to interruption.

### Practical Examples
```java
ExecutorService pool = Executors.newFixedThreadPool(4);
Future<Integer> f = pool.submit(() -> compute());          // Callable
try {
    int r = f.get(2, TimeUnit.SECONDS);
} catch (TimeoutException e) {
    f.cancel(true);                                        // request interruption
} catch (ExecutionException e) {
    throw new IllegalStateException(e.getCause());         // unwrap the real cause
}
List<Future<Integer>> all = pool.invokeAll(tasks);         // waits for all
```

### Trade-offs & Design Decisions
`Future` is simple but limited: blocking `get`, no completion callbacks, no composition, awkward error handling. For pipelines use `CompletableFuture` (3.4). For fire-and-forget work with no result use `Runnable` with explicit error handling.

### Failure / Performance Considerations
Calling `get()` without a timeout can block forever; blocking on a `Future` from inside the same bounded pool can deadlock (starvation); an exception in a `submit`ted `Runnable` is captured silently in the `Future` and lost if nobody calls `get()` (whereas `execute` hands it to the thread's uncaught-exception handler); `cancel` without cooperative tasks does not stop the work.

### Technical Lead Perspective
Require timeouts on every `get`, a policy for task exceptions (log and metric), and cancellation-aware tasks. Review code that blocks a pool thread waiting on another task in the same pool.

### Must Know
Runnable vs Callable; Future semantics, blocking `get`, `ExecutionException`; cancellation is cooperative.

### Should Know
`invokeAll`/`invokeAny`; `submit` vs `execute` exception behaviour; `FutureTask`.

### Deep Dive
`FutureTask` state machine; interruption propagation; `ExecutorCompletionService` for results in completion order.

### Quick Revision Checklist
- [ ] Contrast Runnable and Callable
- [ ] Explain what `ExecutionException` wraps
- [ ] Explain why a cancelled future may keep running
- [ ] Explain how exceptions can be lost with `submit(Runnable)`

────────

## 3.3 ExecutorService and Thread Pools

### Concept
An **ExecutorService** decouples task submission from execution. A **thread pool** reuses a bounded set of worker threads, avoiding per-task thread creation cost and bounding resource usage.

### Core Concepts
- **ThreadPoolExecutor** parameters: `corePoolSize`, `maximumPoolSize`, `keepAliveTime`, `workQueue`, `threadFactory`, `RejectedExecutionHandler`.
- **Factory methods** (`Executors`): `newFixedThreadPool`, `newCachedThreadPool`, `newSingleThreadExecutor`, `newScheduledThreadPool`, `newWorkStealingPool`, `newVirtualThreadPerTaskExecutor`.
- **Work queues**: `ArrayBlockingQueue` (bounded), `LinkedBlockingQueue` (unbounded unless capacity given), `SynchronousQueue` (direct hand-off).
- **Rejection policies**: `AbortPolicy` (throws), `CallerRunsPolicy` (caller executes, giving back-pressure), `DiscardPolicy`, `DiscardOldestPolicy`.
- **ScheduledExecutorService** and **ForkJoinPool** (work-stealing).

### How It Works
On `execute(task)`:
1. If fewer than `corePoolSize` threads are running, start a new thread to run the task.
2. Otherwise, try to queue the task.
3. If the queue is full, and fewer than `maximumPoolSize` threads exist, start a new thread.
4. Otherwise apply the rejection policy.
Threads beyond core terminate after `keepAliveTime` idle.

### Architecture / Internal Mechanics
```
submit -> [core threads busy?] -> queue -> [queue full?] -> extra threads up to max -> reject
```
The pool grows beyond core **only when the queue is full**. With an unbounded queue, the pool never exceeds core size and the queue can grow without limit. `newFixedThreadPool` uses an unbounded `LinkedBlockingQueue`; `newCachedThreadPool` uses a `SynchronousQueue` with an effectively unbounded maximum, so it can create very many threads.

### Practical Examples
```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    8, 16, 60, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(200),
    new ThreadFactoryBuilder().setNameFormat("report-%d").build(),   // Guava; or a custom ThreadFactory
    new ThreadPoolExecutor.CallerRunsPolicy());
...
pool.shutdown();
if (!pool.awaitTermination(30, TimeUnit.SECONDS)) pool.shutdownNow();
```
Sizing heuristic: CPU-bound work about the number of cores (cores + 1 is a common starting point); I/O-bound work cores x (1 + wait time / compute time). Treat these as starting points to validate by load testing against real downstream latency, not as rules.

### Trade-offs & Design Decisions
Bounded queue plus rejection policy gives back-pressure; unbounded queues hide overload until memory fails. Separate pools (bulkheads) per dependency stop one slow dependency from consuming all threads. Too many threads add contention; too few waste capacity. Virtual threads (3.10) change the sizing question for blocking work.

### Failure / Performance Considerations
- **Pool exhaustion**: all workers blocked on a slow dependency, queue grows, latency rises.
- **Unbounded queue** leading to `OutOfMemoryError`.
- **Starvation deadlock**: tasks wait for results of other tasks queued in the same saturated pool.
- Lost exceptions in `submit`; periodic `ScheduledExecutorService` tasks stop silently after an uncaught exception.
- Forgetting `shutdown()` keeps non-daemon threads alive; thread-local leaks in pooled threads.

### Technical Lead Perspective
Ban `Executors.newFixedThreadPool`/`newCachedThreadPool` in production code in favour of explicitly configured `ThreadPoolExecutor` (or framework-managed pools), require named threads, queue bounds, rejection policy, shutdown handling and metrics (active threads, queue size, rejections). Decide a bulkhead layout per downstream dependency.

### Must Know
The task-handling order (core, queue, max, reject); bounded vs unbounded queues; factory-method pitfalls; rejection policies; shutdown.

### Should Know
Sizing for CPU vs I/O work; thread factories; scheduled executors; starvation deadlock.

### Deep Dive
`ForkJoinPool` work-stealing and the common pool (parallelism is typically cores minus one); `ThreadPoolExecutor` worker lifecycle and `allowCoreThreadTimeOut`; pool metrics and Little's Law for sizing.

### Quick Revision Checklist
- [ ] Describe what `ThreadPoolExecutor` does for each submitted task
- [ ] Explain why an unbounded queue prevents growth beyond core size
- [ ] Choose a rejection policy and justify it
- [ ] Shut a pool down gracefully

────────

## 3.4 CompletableFuture

### Concept
`CompletableFuture` is a `Future` that can be completed explicitly and composed into asynchronous pipelines with callbacks, combinators and error handling, without blocking threads between stages.

### Core Concepts
- **Creation**: `supplyAsync`, `runAsync`, `completedFuture`, `new CompletableFuture<>()` + `complete`/`completeExceptionally`.
- **Transformation**: `thenApply` (map), `thenCompose` (flatMap), `thenAccept`, `thenRun`.
- **Combination**: `thenCombine`, `allOf`, `anyOf`.
- **Errors**: `exceptionally`, `handle`, `whenComplete`; exceptions surface wrapped in `CompletionException`.
- **Time limits**: `orTimeout`, `completeOnTimeout` (Java 9+).
- **Executor choice**: methods ending in `Async` without an executor use `ForkJoinPool.commonPool()` (or a thread-per-task executor if the common pool's parallelism is too low).

### How It Works
Each stage registers a dependent action. When the upstream completes, the dependent runs either on the completing thread (non-`Async` variants) or on the given executor (`Async` variants). A failure propagates down the chain until handled.

### Architecture / Internal Mechanics
```
supplyAsync(A) --thenCombine--> merged --thenApply--> mapped --exceptionally--> result
supplyAsync(B) ----^
```
Non-async continuations may run on whichever thread completes the previous stage (including the caller if already complete), so they should be short and non-blocking. Cancelling a `CompletableFuture` does not interrupt the underlying computation.

### Practical Examples
```java
CompletableFuture<Order> order = CompletableFuture.supplyAsync(() -> loadOrder(id), ioPool);
CompletableFuture<Customer> cust = CompletableFuture.supplyAsync(() -> loadCustomer(id), ioPool);
order.thenCombine(cust, Invoice::of)
     .orTimeout(2, TimeUnit.SECONDS)
     .exceptionally(ex -> Invoice.fallback())
     .thenAccept(this::send);
```
`thenApply(f)` when `f` returns a value; `thenCompose(f)` when `f` returns another `CompletableFuture`.

### Trade-offs & Design Decisions
Excellent for composing independent I/O calls and avoiding blocked threads, but harder to debug (stack traces cross threads) and easy to misuse with blocking work on the common pool. With virtual threads, straightforward blocking code with a structured approach is often simpler for request-scoped fan-out.

### Failure / Performance Considerations
Blocking calls on the common pool starve other users of that pool; unhandled exceptions are silently held until observed; `join()`/`get()` inside a stage reintroduces blocking and potential deadlock; no automatic propagation of MDC logging context, security context or trace IDs; unbounded fan-out creating too many tasks; `orTimeout` completes the future but does not stop the work.

### Technical Lead Perspective
Mandate explicit executors for blocking work, timeouts on every composed call, explicit error handling, and context propagation via wrapped executors. Set guidelines for when to use `CompletableFuture` versus simple blocking code on virtual threads.

### Must Know
`supplyAsync`, `thenApply` vs `thenCompose`, `thenCombine`, `allOf`; error handling; the common-pool trap; timeouts.

### Should Know
`handle` vs `exceptionally`; `CompletionException` wrapping; sync vs `Async` continuation threads; no automatic interruption on cancel.

### Deep Dive
Completion stack implementation; custom executors with context propagation; `Delayer` thread behind timeouts; reactive streams comparison.

### Quick Revision Checklist
- [ ] Choose between `thenApply` and `thenCompose`
- [ ] Combine two async calls and add timeout and fallback
- [ ] Explain the common-pool blocking problem
- [ ] Explain which thread runs a non-async continuation

────────

## 3.5 Synchronization and Locks

### Concept
Synchronization provides **mutual exclusion** (one thread at a time in a critical section) and **visibility** (changes made inside become visible to the next thread entering). Java offers intrinsic monitors (`synchronized`) and explicit locks (`java.util.concurrent.locks`).

### Core Concepts
- **`synchronized`**: acquires the monitor of an object (or the `Class` object for static methods); reentrant; released on normal or exceptional exit.
- **`wait/notify/notifyAll`**: condition signalling on a monitor; must be called while holding it, in a loop checking the condition.
- **`ReentrantLock`**: explicit lock with `tryLock` (optionally timed), interruptible `lockInterruptibly`, optional fairness, and multiple `Condition`s.
- **`ReadWriteLock`** (`ReentrantReadWriteLock`): many readers or one writer.
- **`StampedLock`**: optimistic reads; not reentrant.
- **Synchronizers**: `Semaphore`, `CountDownLatch`, `CyclicBarrier`, `Phaser`.

### How It Works
Entering a `synchronized` block blocks until the monitor is free; unlocking happens-before a later lock of the same monitor, which guarantees visibility. `ReentrantLock` gives the same guarantees but requires explicit `unlock()`.

### Architecture / Internal Mechanics
HotSpot implements monitors with lightweight and heavyweight locking states and adaptive spinning; `java.util.concurrent` locks are built on `AbstractQueuedSynchronizer` (AQS), a FIFO wait queue with an atomic state integer, which also underpins `Semaphore`, `CountDownLatch` and others.

### Practical Examples
```java
class Account {
    private final Lock lock = new ReentrantLock();
    private long balance;
    boolean tryDebit(long amt) throws InterruptedException {
        if (!lock.tryLock(100, TimeUnit.MILLISECONDS)) return false;   // avoid waiting forever
        try { if (balance < amt) return false; balance -= amt; return true; }
        finally { lock.unlock(); }                                      // always in finally
    }
}
```
```java
synchronized void put(Item i) throws InterruptedException {
    while (queue.size() == cap) wait();      // loop guards against spurious wakeups
    queue.add(i); notifyAll();
}
```

### Trade-offs & Design Decisions
| Choice | Strength | Weakness |
|---|---|---|
| `synchronized` | simple, auto-release, JIT-optimised | no timeout, not interruptible while waiting |
| `ReentrantLock` | timeouts, interruptible, fairness, conditions | manual unlock discipline |
| `ReadWriteLock` | read-heavy data | overhead, possible writer starvation |
| `StampedLock` | optimistic reads, high read throughput | complex, non-reentrant |
Prefer higher-level utilities (`BlockingQueue`, `ConcurrentHashMap`, `Semaphore`) over hand-written wait/notify. Keep critical sections short and never call remote or unknown code while holding a lock.

### Failure / Performance Considerations
Forgetting `unlock()` in `finally`; locking on the wrong object (different instances, `String` literals, boxed values); holding locks during I/O; lock contention (many `BLOCKED` threads, low CPU); nested locks causing deadlock; `notify` instead of `notifyAll` stranding waiters; fair locks reducing throughput. On virtual threads before JDK 24, blocking inside `synchronized` could pin the carrier thread; JEP 491 (JDK 24) removes most of that pinning.

### Technical Lead Perspective
Define lock-ordering and "no I/O under lock" rules, prefer concurrent utilities, document the guarding lock for each shared field (`@GuardedBy`-style comments), and review for nested locking.

### Must Know
What `synchronized` guarantees (exclusion and visibility); `ReentrantLock` features; `wait/notify` loop idiom; keep critical sections small.

### Should Know
Read-write locks; `Semaphore`/`CountDownLatch`; fairness trade-off; why not synchronise on public objects or literals.

### Deep Dive
AQS internals; lock inflation and spinning; `StampedLock` optimistic validation; `Phaser`; monitor behaviour with virtual threads and JEP 491.

### Quick Revision Checklist
- [ ] Explain exclusion plus visibility
- [ ] Write a correct `tryLock`/`unlock` pattern
- [ ] Explain why `wait()` must be in a loop
- [ ] Choose among the lock types

────────

## 3.6 volatile and Atomic Classes

### Concept
`volatile` and atomic classes provide lightweight thread-safety for single variables without locks: `volatile` guarantees visibility and ordering; atomics add atomic read-modify-write operations using hardware compare-and-swap (CAS).

### Core Concepts
- **volatile**: a write happens-before every subsequent read of that variable; prevents certain reorderings; does not make compound operations atomic (`count++`).
- **Atomic classes**: `AtomicInteger`, `AtomicLong`, `AtomicBoolean`, `AtomicReference`, `AtomicIntegerArray`, field updaters.
- **CAS**: atomically set a value only if it equals an expected value.
- **LongAdder / LongAccumulator**: striped counters for high contention.
- **ABA problem**: a value changes A to B and back to A, fooling CAS; `AtomicStampedReference` adds a version.

### How It Works
`incrementAndGet()` loops: read current, compute new, `compareAndSet(current, new)`; retry on failure. No thread is blocked, but threads under contention may spin repeatedly. `LongAdder` spreads updates across cells and sums them on read.

### Architecture / Internal Mechanics
```
AtomicInteger: value (volatile int)  +  CAS via VarHandle / Unsafe
LongAdder:     base + Cell[] (padded to avoid false sharing); sum() = base + all cells
```
`volatile` reads and writes insert memory barriers; the JIT must not cache or reorder across them.

### Practical Examples
```java
class Worker implements Runnable {
    private volatile boolean running = true;               // correct: a flag
    void stop() { running = false; }
    public void run() { while (running) { /* work */ } }
}
AtomicLong hits = new AtomicLong();  hits.incrementAndGet();
LongAdder adder = new LongAdder();   adder.increment();    // better under heavy write contention
AtomicReference<Config> ref = new AtomicReference<>(cfg);
ref.updateAndGet(c -> c.withTimeout(5));                   // lock-free update of an immutable value
```
Double-checked locking requires the field to be `volatile`.

### Trade-offs & Design Decisions
`volatile` for flags and safe publication of immutable values; atomics for single counters or references; `LongAdder` for metrics under contention (reads are slightly more expensive and not a consistent snapshot); locks when several variables must change together (atomics cannot protect a multi-variable invariant).

### Failure / Performance Considerations
Using `volatile` for counters loses updates; CAS retry storms under heavy contention; false sharing between adjacent variables on one cache line; ABA in lock-free reference algorithms; `AtomicInteger` operations that look atomic individually but are combined non-atomically (`if (a.get() == 0) a.set(1)`).

### Technical Lead Perspective
Prefer simple, well-known tools (`AtomicLong`, `LongAdder`, immutable object in `AtomicReference`) and discourage hand-rolled lock-free algorithms. Require a comment explaining the invariant a `volatile` field protects.

### Must Know
What `volatile` does and does not do; atomics and CAS; atomic vs compound operations; `LongAdder`'s purpose.

### Should Know
`AtomicReference` with immutable values; double-checked locking; ABA; false sharing.

### Deep Dive
`VarHandle` access modes (plain, opaque, acquire/release, volatile); memory barriers; `@Contended`; lock-free data structure design.

### Quick Revision Checklist
- [ ] Explain why `volatile int` does not make `count++` safe
- [ ] Explain CAS and its retry loop
- [ ] Choose between `AtomicLong` and `LongAdder`
- [ ] State when a lock is required instead

────────

## 3.7 Race Conditions, Deadlocks and Starvation

### Concept
These are the characteristic concurrency failures. A **race condition** makes the result depend on thread timing; a **deadlock** leaves threads waiting on each other forever; **starvation** denies a thread the resources it needs to progress.

### Core Concepts
- **Data race**: unsynchronised conflicting access to shared memory (at least one write); distinct from a broader **race condition** (a timing-dependent logic error even if every access is synchronised).
- **Common race patterns**: check-then-act (`if (!map.containsKey(k)) map.put(k, v)`), read-modify-write (`count++`), unsafe publication.
- **Deadlock** requires four conditions (Coffman): mutual exclusion, hold-and-wait, no pre-emption, circular wait.
- **Livelock**: threads keep reacting to each other without progress.
- **Starvation**: unfair locks, low-priority work behind a flood, or a pool monopolised by long tasks.

### How It Works
Race: two threads read the same value, both compute a new value, both write; one update is lost. Deadlock: thread A holds lock 1 and waits for lock 2 while thread B holds lock 2 and waits for lock 1.

### Architecture / Internal Mechanics
```
Thread A: lock(L1) ... lock(L2)          Thread B: lock(L2) ... lock(L1)
                     \__ each waits for the lock the other holds __/
```
The JVM can detect Java-level monitor and `ReentrantLock` deadlocks (thread dump shows "Found one Java-level deadlock"; `ThreadMXBean.findDeadlockedThreads()`). It cannot detect logical deadlocks such as pool starvation (tasks waiting on tasks queued behind them) or database deadlocks.

### Practical Examples
```java
// Race: check-then-act on a concurrent map
if (!cache.containsKey(k)) cache.put(k, load(k));      // two threads may both load
cache.computeIfAbsent(k, this::load);                   // atomic per key

// Deadlock prevention: acquire in a global order
void transfer(Account a, Account b, long amt) {
    Account first = a.id() < b.id() ? a : b, second = first == a ? b : a;
    synchronized (first) { synchronized (second) { /* move funds */ } }
}
```
Other prevention techniques: `tryLock` with timeout and back-off, holding fewer locks, avoiding calls to unknown code under a lock, and using higher-level structures.

### Trade-offs & Design Decisions
Lock ordering is cheap and effective but requires a total order on lock objects; timeouts convert deadlock into failure you can handle; coarser locks reduce deadlock risk but increase contention; lock-free structures avoid deadlock but are hard to write correctly.

### Failure / Performance Considerations
Races appear only under load and vanish when you add logging; deadlocks freeze requests with low CPU and growing thread counts; starvation looks like requests that never complete while others do; database deadlocks require retry logic (chapter 8). Diagnose with several thread dumps, JFR lock profiling, and metrics for pool queue depth and wait time.

### Technical Lead Perspective
Design for correctness rather than testing it in: minimise shared mutable state, document lock order, add stress tests and tools such as jcstress for critical code, and make retries on deadlock victims standard in data access.

### Must Know
The three race patterns; four deadlock conditions and prevention (lock ordering, timeouts); starvation causes; how to detect a deadlock.

### Should Know
Livelock; data race vs race condition; pool-starvation deadlock; database deadlocks as the production variant.

### Deep Dive
Happens-before analysis for data races; jcstress; lock-graph analysis; priority inversion; fairness policies.

### Quick Revision Checklist
- [ ] Give an example of check-then-act and its fix
- [ ] State the four deadlock conditions and break one
- [ ] Explain pool-starvation deadlock
- [ ] Find a deadlock from a thread dump

────────

## 3.8 Thread Safety and Concurrent Collections

### Concept
A class is **thread-safe** if it behaves correctly when accessed from multiple threads, without extra synchronisation by callers. Achieving it means managing shared mutable state deliberately, and the JDK provides concurrent collections that implement safe patterns.

### Core Concepts
- **Strategies in order of preference**:
  1. **Don't share** (confinement: locals, per-request objects, single-writer designs, `ThreadLocal`).
  2. **Don't mutate** (immutability, safe publication).
  3. **Use proven concurrent structures** (`ConcurrentHashMap`, `BlockingQueue`, atomics).
  4. **Synchronise** minimal critical sections.
- **Concurrent collections**: `ConcurrentHashMap`, `ConcurrentLinkedQueue/Deque`, `CopyOnWriteArrayList/Set` (read-mostly), `ConcurrentSkipListMap/Set` (sorted), blocking queues (`ArrayBlockingQueue`, `LinkedBlockingQueue`, `PriorityBlockingQueue`, `SynchronousQueue`, `DelayQueue`).
- **Synchronized wrappers** (`Collections.synchronizedList/Map`): one lock; compound operations and iteration still need external locking.
- **Safe publication**: via `final` fields, `volatile`, locks, or concurrent collections.
- **ThreadLocal**: per-thread values.

### How It Works
Concurrent collections use CAS, fine-grained locks or copy-on-write to keep operations individually atomic and visible. Blocking queues add back-pressure: producers block (or time out) when full and consumers block when empty.

### Architecture / Internal Mechanics
Atomicity is **per operation**. A sequence of calls (`get` then `put`) is not atomic even on a concurrent map. Iterators on concurrent collections are weakly consistent (no `ConcurrentModificationException`; may or may not show concurrent updates); `CopyOnWriteArrayList` iterators work on a snapshot. See chapter 2 (2.6) for `ConcurrentHashMap` internals.

### Practical Examples
```java
BlockingQueue<Job> q = new ArrayBlockingQueue<>(1000);       // bounded: back-pressure
// producer
if (!q.offer(job, 50, TimeUnit.MILLISECONDS)) rejectOrSlowDown();
// consumer
Job j = q.take();

ConcurrentHashMap<String, LongAdder> counters = new ConcurrentHashMap<>();
counters.computeIfAbsent(key, k -> new LongAdder()).increment();
```
`ThreadLocal` caveat: values persist on pooled threads unless removed in `finally`, do not propagate across thread hand-offs, and use memory per thread (an issue at very high thread counts).

### Trade-offs & Design Decisions
Immutability and confinement remove the need for locks; concurrent collections handle shared lookup and queueing; locks remain necessary for multi-variable invariants. Copy-on-write suits rare writes and frequent reads (listener lists), not heavy write workloads. Prefer bounded queues.

### Failure / Performance Considerations
Check-then-act on a concurrent map; assuming iteration is a consistent snapshot; unbounded queues exhausting memory; `ThreadLocal` leaks and stale user context across requests; shared mutable singletons in Spring beans (chapter 4); double-checked locking without `volatile`; publishing `this` from a constructor.

### Technical Lead Perspective
Set rules: singletons are stateless or thread-safe, shared mutable state documented with its guarding mechanism, bounded queues, no raw `ThreadLocal` without cleanup (prefer framework-managed context, or Scoped Values on JDK 25+, where they are final).

### Must Know
The thread-safety strategies in order; which concurrent collection fits which job; per-operation atomicity; safe publication.

### Should Know
Synchronized wrappers' limits; copy-on-write trade-offs; blocking queue back-pressure; `ThreadLocal` pitfalls.

### Deep Dive
Lock-free queues (Michael-Scott); skip lists; `ScopedValue` (finalised in JDK 25, JEP 506); jcstress testing of publication idioms.

### Quick Revision Checklist
- [ ] List the four strategies in order of preference
- [ ] Choose a concurrent collection for three scenarios
- [ ] Explain why per-operation atomicity is not enough
- [ ] Explain `ThreadLocal` risks with thread pools

────────

## 3.9 Parallel Streams

### Concept
A parallel stream splits a stream's source into chunks processed on multiple threads and combines the results, offering data parallelism with a one-word change (`parallel()`). It helps only for specific workloads.

### Core Concepts
- Created by `collection.parallelStream()` or `stream.parallel()`.
- Runs on the **common ForkJoinPool** (default parallelism is typically cores minus one, minimum 1; the calling thread also participates).
- **Spliterator** defines how a source is split; arrays and `ArrayList` split well, linked lists and `Stream.iterate` poorly.
- **Stateless, non-interfering, side-effect-free** functions are required for correct results.
- **Encounter order**: preserved for ordered sources unless `unordered()` is used; some operations (`forEachOrdered`, `findFirst`, `sorted`) constrain parallelism.
- **Collectors** need an associative combiner (`reduce` identity/accumulator/combiner).

### How It Works
The pipeline recursively splits the source into sub-tasks submitted to the fork-join pool; each processes its chunk; partial results are merged with the combiner.

### Architecture / Internal Mechanics
```
source -> split -> split -> [chunk1 | chunk2 | chunk3 | chunk4] -> workers -> combine -> result
```
Work-stealing balances uneven chunks. All parallel streams in the JVM share the same common pool, so a blocking task in one stream can slow unrelated code.

### Practical Examples
```java
long primes = LongStream.rangeClosed(2, 5_000_000).parallel().filter(Primes::isPrime).count();   // CPU-bound, stateless

// Wrong: shared mutable state
List<Integer> out = new ArrayList<>();
list.parallelStream().forEach(out::add);               // race condition
List<Integer> ok = list.parallelStream().map(this::f).toList();   // use collectors
```
Always measure: for small data or cheap operations, parallelism overhead exceeds the gain.

### Trade-offs & Design Decisions
Appropriate when the dataset is large, per-element work is CPU-heavy and independent, the source splits cheaply, and the machine has spare cores. Not appropriate for blocking I/O, small collections, ordering-sensitive logic, or request-handling code in a server where it competes with other requests for the common pool. An explicit executor (or a custom `ForkJoinPool`) or virtual threads are better for I/O fan-out.

### Failure / Performance Considerations
Races from shared mutation; slower than sequential for small or cheap workloads; blocking I/O starving the common pool and increasing latency across the application; non-associative reductions giving wrong results; ordering costs with `sorted`/`findFirst`; boxing overhead (`Stream<Integer>`).

### Technical Lead Perspective
Default to sequential streams in services; require benchmark evidence (JMH) for `parallel()` and prohibit it on web request threads unless proven safe. Prefer explicit concurrency control for I/O.

### Must Know
What `parallel()` does; the shared common pool; requirements for correctness; when it helps and when it hurts.

### Should Know
Splittability of sources; ordered vs unordered; associative combiners; avoiding shared state.

### Deep Dive
Spliterator characteristics; fork-join task decomposition thresholds; custom pools for parallel streams and their caveats; `Collector.characteristics`.

### Quick Revision Checklist
- [ ] State three conditions where `parallel()` helps
- [ ] Explain why blocking I/O in parallel streams is harmful
- [ ] Fix a shared-mutation bug with a collector
- [ ] Explain the common pool

────────

## 3.10 Virtual Threads

### Concept
**Virtual threads** (final in Java 21, JEP 444) are lightweight threads scheduled by the JVM rather than the OS. When a virtual thread blocks on supported I/O or locks it **unmounts** from its carrier (platform) thread, so thousands or millions of blocking tasks can run on a small number of OS threads, using simple thread-per-task code.

### Core Concepts
- **Carrier thread**: a platform thread (from a ForkJoinPool scheduler) on which a virtual thread is mounted while running.
- **Mounting/unmounting**: a blocked virtual thread releases its carrier.
- **Creation**: `Thread.ofVirtual().start(task)`, `Thread.startVirtualThread(task)`, `Executors.newVirtualThreadPerTaskExecutor()`.
- **Pinning**: a virtual thread stuck to its carrier while blocked. In JDK 21 this occurred when blocking inside `synchronized` or native calls; JEP 491 (JDK 24) removed pinning for `synchronized`, leaving native/foreign calls as remaining cases.
- **Scoped Values**: the preferred alternative to `ThreadLocal` for request context (finalised in JDK 25).
- **Structured concurrency**: still a preview API at the time of writing; check the release you use.
- Spring Boot 3.2+ can run request handling and executors on virtual threads with `spring.threads.virtual.enabled=true`.

### How It Works
The JVM stores a virtual thread's stack as heap objects. On a blocking operation the stack is saved and the carrier is freed to run another virtual thread; when the operation completes, the virtual thread is scheduled again and re-mounted.

### Architecture / Internal Mechanics
```
Virtual threads (millions) --scheduler (ForkJoinPool)--> Carrier platform threads (about #cores) --> OS
        blocking I/O => unmount; completion => remount on any free carrier
```
Virtual threads are cheap to create and should not be pooled. They do not make CPU-bound code faster; they increase the number of *concurrent blocking* tasks supported.

### Practical Examples
```java
try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<String>> fs = urls.stream().map(u -> exec.submit(() -> fetch(u))).toList();
    for (var f : fs) results.add(f.get());
}
Semaphore limit = new Semaphore(20);                  // protect a 20-connection resource
exec.submit(() -> { limit.acquire(); try { return db.query(); } finally { limit.release(); } });
```
The semaphore matters: a database with a 20-connection pool still has 20 connections no matter how many virtual threads exist.

### Trade-offs & Design Decisions
Virtual threads keep the simple blocking style of thread-per-request while scaling like asynchronous code, reducing the need for reactive frameworks for I/O-bound services. They do not remove limits of downstream resources, do not help CPU-bound work, and do not eliminate the need for timeouts, back-pressure and bulkheads. Reactive programming still fits streaming and backpressure-centric designs.

### Failure / Performance Considerations
Unbounded concurrency overwhelming downstream systems (needs semaphores/rate limits); pinning on JDK 21-23 with long `synchronized` blocks around blocking calls (mitigate by using `ReentrantLock` or upgrading); `ThreadLocal` with very many threads costs memory; pooling virtual threads defeats their purpose; CPU-bound loops monopolise carriers; native calls pin; diagnosing with thread dumps in JSON format (`jcmd <pid> Thread.dump_to_file -format=json`) and the `jdk.VirtualThreadPinned` JFR event.

### Technical Lead Perspective
Decide the thread model per service: virtual threads for I/O-heavy request/response services with blocking libraries, platform pools for CPU-bound work, reactive where streaming back-pressure is central. Plan the JDK baseline (JDK 21 versus 24/25 for pinning relief), audit libraries for `synchronized` around I/O and for `ThreadLocal` use, and load-test with realistic downstream latency before switching.

### Must Know
What virtual threads are and why they scale; mounting/unmounting; do not pool them; they do not speed up CPU-bound work; downstream limits still apply.

### Should Know
Pinning history and JEP 491; `Semaphore` for resource limits; Spring Boot property; Scoped Values vs `ThreadLocal`.

### Deep Dive
Continuations and the scheduler; `jdk.virtualThreadScheduler.parallelism` tuning; observability (JSON thread dumps, JFR events); structured concurrency status.

### Quick Revision Checklist
- [ ] Explain how a virtual thread blocks without blocking an OS thread
- [ ] State when virtual threads help and when they do not
- [ ] Explain pinning and what changed in JDK 24
- [ ] Limit concurrency against a constrained resource

────────

## 3.11 Concurrency Best Practices

### Concept
Reliable concurrent systems are built by minimising shared mutable state, bounding resources, making failure and cancellation explicit, and verifying behaviour under load, rather than by clever locking.

### Core Concepts
- Prefer immutability, confinement and message passing over shared state.
- Use high-level utilities (executors, concurrent collections, `BlockingQueue`, `Semaphore`) before low-level primitives.
- **Bound everything**: threads, queues, in-flight requests, retries.
- **Timeouts and cancellation** on every blocking call.
- **Context propagation**: MDC/trace IDs and security context across thread hand-offs.
- **Observability**: pool metrics, queue depth, lock wait, thread counts.

### How It Works
Apply a checklist at design and review time: Who owns each thread and pool? What shared state exists and what guards it? What are the limits and rejection behaviour? What happens on timeout, interruption, shutdown and downstream failure?

### Architecture / Internal Mechanics
Typical layout of a service: a bounded request pool, separate bulkhead pools per downstream dependency, idempotent operations that can be retried, immutable DTOs between threads, and explicit metrics at each boundary (chapter 13 builds on this with circuit breakers and bulkheads).

### Practical Examples
Guideline set for a team:
- Every `ExecutorService` is created in one place, named, bounded, instrumented and shut down.
- No `Executors.newFixedThreadPool`/`newCachedThreadPool` in production code.
- No blocking calls without a timeout.
- Singletons (Spring beans) are stateless or immutable.
- Document the lock for every shared mutable field; keep lock order consistent.
- Tests: stress tests with many threads, `jcstress` for critical lock-free code, and failure injection (slow/failed dependencies).

### Trade-offs & Design Decisions
More concurrency is not always better: it adds contention, memory and complexity. Choose the simplest model that meets the throughput and latency goals (single thread, a bounded pool, async composition, virtual threads, or reactive) and prove it with measurements.

### Failure / Performance Considerations
Thread-pool exhaustion cascades; unbounded queues and retries cause overload spirals; lost context makes incidents hard to diagnose; hidden shared state in static fields or caches; tests passing locally but failing in production because of timing. Mitigate with bulkheads, load shedding, back-pressure, tracing and realistic load tests.

### Technical Lead Perspective
Establish concurrency standards, review checklists and shared libraries (wrapped executors with context propagation and metrics). Mentor engineers on reading thread dumps and on choosing the right model. Require load tests with realistic downstream latency before releasing concurrency changes.

### Must Know
Minimise shared mutable state; bound resources; timeouts everywhere; use high-level concurrency utilities; document thread-safety.

### Should Know
Context propagation; metrics to watch; bulkhead pattern; choosing a concurrency model.

### Deep Dive
Little's Law for sizing (concurrency = throughput x latency); backpressure design; actor and reactive models; deterministic testing of concurrent code.

### Quick Revision Checklist
- [ ] Recite the team rules for pools, queues, timeouts and singletons
- [ ] Choose a concurrency model for a given workload
- [ ] Name the metrics that reveal pool exhaustion
- [ ] Explain Little's Law applied to thread-pool sizing

────────

## References and Verification Notes

- JEP 491 Synchronize Virtual Threads without Pinning, delivered in JDK 24: https://openjdk.org/jeps/491
- Virtual threads were introduced in Java 21 (JEP 444), as stated in JEP 491.
- Scoped Values finalised in JDK 25 (JEP 506) is from an InfoQ article ("Virtual Threads After JDK 24"); it was not checked against the JEP page itself.
- A verification program was compiled and run on OpenJDK 21 (single-core sandbox). Confirmed: `ThreadPoolExecutor(1, 3, queue 1)` handled five blocked tasks as core thread, then queue, then two extra threads, then one rejection; `newFixedThreadPool` used an unbounded `LinkedBlockingQueue` (remaining capacity about 2.1 billion) and stayed at core size with 8 queued; `submit` captured a task exception silently until `Future.get` threw `ExecutionException`; `cancel(true)` returned true on a non-cooperative busy loop; `CompletableFuture` `thenApply`/`thenCompose`, `CompletionException` wrapping, `exceptionally`, and `orTimeout` behaved as described; thread states `NEW`, `TIMED_WAITING`, `BLOCKED`, `TERMINATED` and interruption clearing the flag behaved as described; `ThreadMXBean.findDeadlockedThreads()` detected a two-thread monitor deadlock; `tryLock` with timeout returned false while held; 10,000 virtual-thread tasks completed on `newVirtualThreadPerTaskExecutor`; the check-then-act pattern loaded the value 8 times while `computeIfAbsent` loaded it once.
- **Not reproduced**: the `volatile int` lost-update race. The single-core sandbox produced the correct total (800,000), so the race did not appear; the claim that `volatile` does not make `count++` atomic rests on the JMM specification, not on this run. Common-pool parallelism measured 1 on 1 core.
- Not separately verified: the default thread stack size statement, the "cores + 1" and "cores x (1 + wait/compute)" sizing heuristics (standard guidance, not JDK guarantees), and structured concurrency being a preview API in your target JDK.
