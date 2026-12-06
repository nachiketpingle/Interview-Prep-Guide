# 2. Java Collections

Each topic below follows the agreed 12-part note structure on its own: Concept, Core Concepts, How It Works, Architecture / Internal Mechanics, Practical Examples, Trade-offs & Design Decisions, Failure / Performance Considerations, Technical Lead Perspective, Must Know, Should Know, Deep Dive, Quick Revision Checklist.

Topics: 2.1 Collection Hierarchy, List, Set and Map · 2.2 ArrayList and LinkedList · 2.3 HashSet and TreeSet · 2.4 HashMap Internals · 2.5 LinkedHashMap and TreeMap · 2.6 ConcurrentHashMap · 2.7 Queue, Deque and PriorityQueue · 2.8 Iterator and Fail-Fast Behaviour · 2.9 Comparable vs Comparator · 2.10 Collection Complexity and Choosing the Appropriate Collection

────────

## 2.1 Collection Hierarchy, List, Set and Map

### Concept
The Collections Framework provides standard data structures behind common interfaces, so code depends on *behaviour* (ordered sequence, unique elements, key-value lookup) rather than on a specific implementation. The implementation is then chosen for access pattern, ordering, uniqueness, thread-safety and memory.

### Core Concepts
```
Iterable
 `- Collection
     |- List     ordered, positional access, duplicates allowed
     |- Set      no duplicates (SortedSet / NavigableSet add ordering)
     `- Queue    elements held for processing (Deque: both ends)
Map (not a Collection): key -> value, unique keys (SortedMap / NavigableMap)
```
- **List**: index-based; `ArrayList`, `LinkedList`.
- **Set**: uniqueness by `equals`/`hashCode` (hash sets) or by comparison (`TreeSet`).
- **Map**: `HashMap`, `LinkedHashMap`, `TreeMap`, `ConcurrentHashMap`.
- **Immutable factories** (Java 9+): `List.of`, `Set.of`, `Map.of` reject `null`; `Set.of`/`Map.of` reject duplicates, and their iteration order is deliberately unspecified.
- **Sequenced collections** (Java 21): `SequencedCollection` adds `getFirst()`, `getLast()` and `reversed()` to ordered types.

### How It Works
Programs declare variables with interface types (`List<Order> orders = new ArrayList<>()`). All collections implement `Iterable`, so the enhanced `for` loop works uniformly. Algorithms in `Collections` and `Arrays` (sort, binary search, shuffle) operate on the interfaces.

### Architecture / Internal Mechanics
Implementations are backed by arrays (`ArrayList`, `ArrayDeque`), linked nodes (`LinkedList`), hash tables (`HashMap`, `HashSet` which wraps a `HashMap`), red-black trees (`TreeMap`, `TreeSet`), or binary heaps (`PriorityQueue`). `Map` is not a `Collection` because it stores pairs, but it exposes collection views (`keySet()`, `values()`, `entrySet()`) that write through to the map.

### Practical Examples
```java
List<String> names = new ArrayList<>(List.of("a", "b"));
Set<String> unique = new HashSet<>(names);
Map<String, Integer> counts = new HashMap<>();
names.forEach(n -> counts.merge(n, 1, Integer::sum));
```

### Trade-offs & Design Decisions
Use interface types in signatures and choose the concrete type once at construction. Expose collections from a class carefully: return `List.copyOf` or an unmodifiable view deliberately (a view still reflects later changes of the underlying list; a copy is a snapshot).

### Failure / Performance Considerations
`Arrays.asList` returns a fixed-size list (set allowed, add/remove throws); `subList` is a view that breaks if the parent is structurally modified; relying on `HashSet` or `HashMap` iteration order is a bug; `List.of(...)` throws `NullPointerException` for `null` elements.

### Technical Lead Perspective
Set conventions: interfaces in APIs, no raw types, no exposing internal mutable collections, immutable returns by default. Review any collection whose size grows with input for memory risk.

### Must Know
The hierarchy; semantics of List, Set, Map; Map is not a Collection; unordered vs ordered implementations.

### Should Know
Collection views of maps; immutable factories and their restrictions; `Arrays.asList` and `subList` pitfalls.

### Deep Dive
Java 21 sequenced collections; `Collections.unmodifiable*` vs `copyOf`; spliterators and parallel iteration.

### Quick Revision Checklist
- [ ] Draw the hierarchy and place Map correctly
- [ ] Distinguish List, Set, Map semantics
- [ ] Explain view vs copy

────────

## 2.2 ArrayList and LinkedList

### Concept
Both implement `List`. `ArrayList` stores elements in a resizable array; `LinkedList` stores them in doubly linked nodes. Their different memory layouts produce very different performance, which often contradicts textbook claims.

### Core Concepts
- **ArrayList**: backed by `Object[]`; `get(i)` O(1); append amortised O(1); insert/remove in the middle O(n) (shifting).
- **LinkedList**: doubly linked nodes; also implements `Deque`; insert/remove at a known node O(1) but reaching index *i* is O(n).
- **Capacity vs size**: an `ArrayList` has spare capacity; it grows by about 1.5x when full.
- **Cache locality**: contiguous memory is much friendlier to CPU caches.

### How It Works
`ArrayList.add(e)`: if the array is full, allocate a larger array (about 1.5x) and copy elements, then store the element. `add(index, e)` shifts later elements. `LinkedList.add(e)` creates a node and links it at the tail; `get(i)` walks from the nearer end.

### Architecture / Internal Mechanics
```
ArrayList:  [e0][e1][e2][e3][ ][ ]      contiguous array + size
LinkedList: head <-> n0 <-> n1 <-> n2 <-> tail   each node = object header + 3 references
```
A `LinkedList` node costs an object plus two links per element, so memory and GC overhead are higher, and traversal causes cache misses.

### Practical Examples
```java
List<Order> list = new ArrayList<>(expectedSize);   // pre-size to avoid regrowth
list.removeIf(o -> o.isCancelled());                // single pass, no repeated shifting
```
For queue or stack behaviour use `ArrayDeque`, not `LinkedList`.

### Trade-offs & Design Decisions
The claim "LinkedList is better for inserts" rarely holds in practice because locating the position is O(n) and cache effects dominate; `ArrayList` is the default. `LinkedList` is only justified when using an iterator's `add/remove` while traversing very large lists with frequent middle edits, and even then measure first.

### Failure / Performance Considerations
Repeated `remove(0)` on an `ArrayList` is O(n) each; `list.contains` inside loops is O(n²) (use a `Set`); `remove(int)` vs `remove(Object)` confusion on `List<Integer>`; unbounded growth; copying large arrays during resize (pre-size when size is known).

### Technical Lead Perspective
Default to `ArrayList`, flag `LinkedList` in reviews unless there is a measured reason, and watch for O(n²) patterns that only appear at production data volumes.

### Must Know
Backing structures; complexity of get/add/insert/remove; why `ArrayList` is the default.

### Should Know
Growth behaviour and pre-sizing; `ArrayDeque` as the better queue/stack; `removeIf`.

### Deep Dive
Cache locality and memory overhead; `modCount`; `Vector` and `CopyOnWriteArrayList` differences.

### Quick Revision Checklist
- [ ] State the complexity table for both
- [ ] Explain why `LinkedList` is rarely the right answer
- [ ] Fix a `contains`-in-loop pattern

────────

## 2.3 HashSet and TreeSet

### Concept
A `Set` holds unique elements. `HashSet` provides fast membership testing without ordering; `TreeSet` keeps elements sorted and supports range operations; `LinkedHashSet` preserves insertion order.

### Core Concepts
- **HashSet**: backed by a `HashMap` (elements are keys); average O(1) `add/contains/remove`; no ordering guarantee.
- **LinkedHashSet**: hash set plus a linked list; insertion-ordered iteration.
- **TreeSet**: backed by a `TreeMap` (red-black tree); O(log n) operations; sorted by natural ordering or a `Comparator`; implements `NavigableSet` (`floor`, `ceiling`, `higher`, `lower`, `subSet`, `headSet`, `tailSet`).
- **Uniqueness**: `equals`/`hashCode` for hash sets; `compareTo`/`compare` returning 0 for `TreeSet`.

### How It Works
`HashSet.add(e)` delegates to `map.put(e, PRESENT)`; it returns false if an equal element already exists. `TreeSet.add(e)` descends the tree comparing elements and inserts at the correct position, rebalancing if needed.

### Architecture / Internal Mechanics
In a `TreeSet`, two elements with `compare == 0` are the same element even if `equals` says otherwise. If the comparator is inconsistent with `equals`, elements can silently disappear. Elements must be mutually comparable, otherwise `ClassCastException`.

### Practical Examples
```java
Set<String> seen = new HashSet<>();
for (String id : ids) if (!seen.add(id)) duplicates.add(id);   // add() returns false on duplicate

NavigableSet<Integer> prices = new TreeSet<>(List.of(10, 20, 40));
prices.ceiling(25);   // 40, smallest element >= 25
```

### Trade-offs & Design Decisions
`HashSet` for membership and de-duplication; `TreeSet` when sorted iteration or range/nearest queries are needed; `LinkedHashSet` when order must be stable. Use `EnumSet` for enums (a compact bit-set implementation).

### Failure / Performance Considerations
Mutating an element's fields used in `hashCode`/`compareTo` after insertion corrupts the set; poor `hashCode` degrades performance; `TreeSet` with a comparator ignoring a field drops "duplicates" unexpectedly; iterating a `HashSet` and expecting stable order.

### Technical Lead Perspective
Require immutable or effectively immutable element types in sets, and review comparators used in sorted sets for consistency with `equals`.

### Must Know
Which implementation gives which guarantee; HashSet is backed by HashMap; TreeSet complexity and ordering; uniqueness rules.

### Should Know
`NavigableSet` operations; `LinkedHashSet`; `EnumSet`; comparator/equals consistency.

### Deep Dive
Red-black tree invariants; hash set resizing; `ConcurrentSkipListSet` for concurrent sorted sets.

### Quick Revision Checklist
- [ ] Explain how `HashSet` uses `HashMap`
- [ ] Explain TreeSet uniqueness via comparison
- [ ] Choose between the three set types

────────

## 2.4 HashMap Internals

### Concept
`HashMap` is the default key-value structure, providing average O(1) lookup using a hash table. Understanding its internals explains the `equals`/`hashCode` contract, resizing cost, and why it is not thread-safe.

### Core Concepts
- **Table of buckets**: an array whose length is a power of two.
- **Hash spreading**: `h ^ (h >>> 16)` mixes high bits into low bits.
- **Index**: `(n - 1) & hash`.
- **Load factor** (default 0.75) and **threshold** `capacity * loadFactor`.
- **Collision handling**: linked chain in a bucket; converted to a **red-black tree** when a chain reaches 8 entries and the table length is at least 64 (otherwise the table is resized instead), reverting at 6.
- One `null` key is allowed.

### How It Works
1. `put(k, v)`: compute `hash`, find bucket index.
2. Empty bucket: store a node.
3. Otherwise compare hash then `equals` along the chain (or tree); replace the value on a match, else append.
4. If `size > threshold`, **resize**: double the table and redistribute entries (each entry stays in the same index or moves by the old capacity).
5. `get(k)`: same bucket search.

### Architecture / Internal Mechanics
```
table: [0] -> null
       [1] -> (k1,v1) -> (k5,v5)         chain
       [2] -> TreeNode root ...          treeified bin (chain length >= 8, table >= 64)
       ...
```
Tree bins limit worst-case lookups to O(log n) and mitigate hash-collision attacks. Keys implementing `Comparable` help tree ordering. Iteration order depends on table layout and can change after a resize.

### Practical Examples
```java
Map<String, Integer> m = new HashMap<>(1 << 10);        // or HashMap.newHashMap(expected) in Java 19+
m.merge(word, 1, Integer::sum);                         // counting
m.computeIfAbsent(key, k -> new ArrayList<>()).add(v);  // grouping
```
Pre-size with `expected / 0.75 + 1` to avoid repeated resizing.

### Trade-offs & Design Decisions
Hash maps trade memory (sparse table, node objects) for O(1) access. A larger initial capacity avoids resize pauses but wastes memory; a lower load factor reduces collisions but uses more memory. When ordering or range queries matter, use `LinkedHashMap` or `TreeMap`.

### Failure / Performance Considerations
- Missing or inconsistent `equals`/`hashCode` makes entries unfindable.
- Mutable keys changed after insertion are lost.
- A constant or poor `hashCode` creates long chains.
- Resizing is O(n) and can cause latency spikes.
- **Not thread-safe**: concurrent use can lose updates or corrupt structure (historically infinite loops during concurrent resize in Java 7); use `ConcurrentHashMap` or external synchronisation.
- Unbounded maps used as caches leak memory.

### Technical Lead Perspective
Insist on immutable keys with correct `equals`/`hashCode`, pre-sizing for large known maps, bounded caches (Caffeine or LRU `LinkedHashMap`), and `ConcurrentHashMap` for shared state.

### Must Know
Put/get flow; index calculation; collisions and treeification; load factor and resize; the `equals`/`hashCode` contract; not thread-safe.

### Should Know
Pre-sizing; `merge/computeIfAbsent`; iteration order instability; `null` handling.

### Deep Dive
Hash spreading rationale; resize split of entries into low/high lists; treeify thresholds; `Comparable` keys in tree bins; hash flooding.

### Quick Revision Checklist
- [ ] Walk through `put` including collision and resize
- [ ] Explain treeification thresholds
- [ ] Explain why mutable keys break the map
- [ ] Explain why `HashMap` is unsafe under concurrency

────────

## 2.5 LinkedHashMap and TreeMap

### Concept
These maps add ordering to the map contract: `LinkedHashMap` preserves insertion (or access) order using a hash table plus a linked list; `TreeMap` keeps keys sorted using a red-black tree.

### Core Concepts
- **LinkedHashMap**: hash map with a doubly linked list through entries; O(1) operations; iteration in insertion order, or **access order** when constructed with `accessOrder = true`.
- **`removeEldestEntry`**: hook called after insertion, enabling a simple LRU cache.
- **TreeMap**: sorted by natural ordering or `Comparator`; O(log n) operations; `NavigableMap` methods (`firstKey`, `floorEntry`, `ceilingKey`, `subMap`, `headMap`, `tailMap`, `descendingMap`).
- **No `null` keys** in `TreeMap` with natural ordering.

### How It Works
`LinkedHashMap` performs normal hash-table placement and also appends the entry to a linked list; in access-order mode each `get` moves the entry to the end. `TreeMap.put` navigates the tree by comparison, inserting and rebalancing.

### Architecture / Internal Mechanics
```
LinkedHashMap: hash table (lookup) + doubly linked list (order)
TreeMap:       red-black tree ordered by key; height ~ log2(n)
```
`TreeMap` determines key equality by `compare == 0`, not by `equals`.

### Practical Examples
```java
class LruCache<K,V> extends LinkedHashMap<K,V> {
    private final int max;
    LruCache(int max) { super(16, 0.75f, true); this.max = max; }
    @Override protected boolean removeEldestEntry(Map.Entry<K,V> e) { return size() > max; }
}

TreeMap<Instant, Event> byTime = new TreeMap<>();
byTime.floorEntry(now);        // latest event at or before now
```
The LRU cache above is single-threaded; wrap it with synchronisation or use a caching library for concurrent use.

### Trade-offs & Design Decisions
`LinkedHashMap` costs extra memory per entry for predictable ordering; `TreeMap` costs O(log n) per operation for sorted access and range queries. Prefer a library cache (Caffeine) for production caching with TTL and concurrency.

### Failure / Performance Considerations
Comparator inconsistent with `equals` loses entries in `TreeMap`; LRU maps are not thread-safe; access-order mode makes `get` a structural modification (concurrent iteration problems); sorted maps with expensive comparators slow down.

### Technical Lead Perspective
Use ordered maps only where order is a requirement, document that requirement, and avoid hand-rolled caches in production code.

### Must Know
What each ordering means and its cost; `TreeMap` navigation; LRU via `LinkedHashMap`.

### Should Know
`NavigableMap` operations; comparator consistency; `null` restrictions.

### Deep Dive
Red-black tree rotations; `ConcurrentSkipListMap` as concurrent sorted map; access-order mechanics.

### Quick Revision Checklist
- [ ] Explain insertion order vs access order
- [ ] Implement an LRU with `LinkedHashMap`
- [ ] Use `floorEntry`/`ceilingEntry` for nearest-key queries

────────

## 2.6 ConcurrentHashMap

### Concept
`ConcurrentHashMap` is a thread-safe hash map designed for high concurrency: reads are non-blocking and writes to different parts of the table rarely contend. It exists because a plain `HashMap` is unsafe under concurrent access and `Collections.synchronizedMap` serialises every operation behind one lock.

### Core Concepts
- **Fine-grained concurrency**: since Java 8, an insert into an empty bin uses a compare-and-swap (CAS); modifying a non-empty bin synchronises on that bin's first node. Reads use `volatile` reads without locking.
- **No `null` keys or values**: with concurrent access `get(k) == null` could not distinguish "absent" from "mapped to null".
- **Atomic compound operations**: `putIfAbsent`, `computeIfAbsent`, `computeIfPresent`, `compute`, `merge`, `replace`.
- **Weakly consistent iterators**: never throw `ConcurrentModificationException`; may or may not reflect concurrent updates.
- **`size()`** is an estimate under concurrent updates (`mappingCount()` returns a `long`).
- Bulk operations: `forEach`, `reduce`, `search` with a parallelism threshold.

### How It Works
`put(k, v)`: compute the hash; if the table is uninitialised, initialise it; if the target bin is empty, CAS the new node in; otherwise lock the first node of the bin, walk or tree-walk it, and insert or replace. Resizing is cooperative: several threads may help transfer bins to the new table.

### Architecture / Internal Mechanics
```
table: [bin0][bin1][bin2]...     per-bin locking (first node) + CAS for empty bins
Size counting: striped counter cells (like LongAdder) to avoid a single hot counter
```
Atomicity is per operation. A sequence of calls is not atomic: `if (!map.containsKey(k)) map.put(k, v)` is a race.

### Practical Examples
```java
ConcurrentHashMap<String, LongAdder> counters = new ConcurrentHashMap<>();
counters.computeIfAbsent(key, k -> new LongAdder()).increment();   // atomic per key
Map<String,Integer> totals = new ConcurrentHashMap<>();
totals.merge(user, amount, Integer::sum);
```
Keep the function passed to `compute*` short, side-effect free, and never modify the same map inside it (risk of deadlock or `IllegalStateException`).

### Trade-offs & Design Decisions
| Option | Characteristic |
|---|---|
| `HashMap` + external lock | simple, serialises all access |
| `Collections.synchronizedMap` | one lock; compound operations still need external locking |
| `ConcurrentHashMap` | high read/write concurrency; per-operation atomicity |
| `ConcurrentSkipListMap` | concurrent and sorted, O(log n) |
| `CopyOnWriteArrayList`/Set | read-mostly, writes copy the array |
For multi-key invariants (transfer between two accounts) no concurrent map is enough; use locks or a transactional store.

### Failure / Performance Considerations
Check-then-act races using `get` then `put`; long-running `compute` functions holding a bin lock; hot keys still contend on one bin; using `size()` for logic; unbounded growth (it is not a cache); `null` values throwing `NullPointerException`; treating iteration as a snapshot.

### Technical Lead Perspective
Require atomic map methods rather than check-then-act, keep compute lambdas tiny, and bound any shared map used as a cache. Document which invariants the map does and does not protect.

### Must Know
Why it exists; no nulls; atomic compound methods; weakly consistent iteration; per-operation (not multi-operation) atomicity.

### Should Know
`LongAdder` values; `size()` semantics; compute function rules; alternatives (synchronized map, skip list, copy-on-write).

### Deep Dive
CAS and bin locking, `sizeCtl`, cooperative resize, counter cells, treeification under concurrency; Java 7 segment design versus Java 8+.

### Quick Revision Checklist
- [ ] Explain why `HashMap` is unsafe and how `ConcurrentHashMap` differs
- [ ] Fix a check-then-act race with `merge` or `computeIfAbsent`
- [ ] Explain why nulls are forbidden
- [ ] State what its iterators guarantee

────────

## 2.7 Queue, Deque and PriorityQueue

### Concept
A `Queue` holds elements for processing, typically first-in-first-out. A `Deque` supports insertion and removal at both ends, serving as queue and stack. `PriorityQueue` orders elements by priority rather than arrival.

### Core Concepts
- **Queue methods in two forms**: throwing (`add`, `remove`, `element`) and special-value (`offer`, `poll`, `peek`).
- **ArrayDeque**: resizable circular array; the preferred general stack and queue; no `null` elements; not thread-safe.
- **LinkedList** also implements `Deque` but has higher overhead.
- **PriorityQueue**: binary min-heap by natural ordering or a `Comparator`; `offer`/`poll` O(log n), `peek` O(1), `contains`/`remove(Object)` O(n); iteration order is not sorted.
- **Blocking queues** (`java.util.concurrent`): `ArrayBlockingQueue` (bounded), `LinkedBlockingQueue` (optionally bounded), `PriorityBlockingQueue`, `SynchronousQueue` (hand-off), `DelayQueue`; `ConcurrentLinkedQueue` is lock-free and unbounded.
- **Stack**: use `Deque` (`push`/`pop`), not the legacy `Stack` class.

### How It Works
`ArrayDeque` keeps head and tail indices over a circular array, doubling when full. `PriorityQueue` stores a complete binary tree in an array: insertion appends and sifts up; `poll` removes the root, moves the last element to the root and sifts down.

### Architecture / Internal Mechanics
```
Heap array: [1, 3, 2, 7, 4]      parent(i) = (i-1)/2, children 2i+1, 2i+2
poll() -> 1 ; last element moves to root and sifts down
```
Blocking queues provide back-pressure: producers block (or are rejected) when full, consumers block when empty.

### Practical Examples
```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1); stack.pop();

PriorityQueue<Map.Entry<String,Integer>> heap =
    new PriorityQueue<>(Map.Entry.comparingByValue());     // top-K: keep the K largest
for (var e : counts.entrySet()) { heap.offer(e); if (heap.size() > k) heap.poll(); }
```
The bounded min-heap gives O(n log k) instead of sorting all n entries.

### Trade-offs & Design Decisions
`ArrayDeque` over `LinkedList` for single-threaded queues and stacks; a bounded `ArrayBlockingQueue` for producer-consumer with back-pressure; `PriorityQueue` for scheduling and top-K but not for sorted iteration or fast removal. Unbounded queues hide overload.

### Failure / Performance Considerations
An unbounded `LinkedBlockingQueue` (default capacity `Integer.MAX_VALUE`) can exhaust memory under overload; assuming `PriorityQueue` iteration is sorted; `PriorityQueue` is not thread-safe; mutating an element's priority in place corrupts heap order; `ArrayDeque` rejects `null`.

### Technical Lead Perspective
Require bounded queues and an explicit rejection or back-pressure policy in concurrent pipelines, and review thread-pool queue choices (chapter 3).

### Must Know
Queue vs Deque; `ArrayDeque` as stack/queue; `PriorityQueue` heap behaviour and complexities; blocking vs non-blocking queues.

### Should Know
Method pairs (`offer/poll/peek`); top-K pattern; bounded vs unbounded; legacy `Stack`.

### Deep Dive
Heap sift operations; `DelayQueue` and scheduling; lock-free queue algorithms; `SynchronousQueue` in `newCachedThreadPool`.

### Quick Revision Checklist
- [ ] Choose a queue implementation for a scenario
- [ ] State `PriorityQueue` complexities and iteration caveat
- [ ] Implement top-K with a bounded heap
- [ ] Explain why unbounded queues are risky

────────

## 2.8 Iterator and Fail-Fast Behaviour

### Concept
An `Iterator` provides a uniform way to traverse a collection and optionally remove elements during traversal. Most collections are **fail-fast**: they detect structural modification during iteration and throw `ConcurrentModificationException`.

### Core Concepts
- `Iterator`: `hasNext()`, `next()`, `remove()`; `ListIterator` adds bidirectional traversal and `add`/`set`.
- **`modCount`**: a counter of structural modifications maintained by `ArrayList`, `HashMap` and others.
- **Fail-fast**: the iterator compares its expected modification count with the collection's; a mismatch throws `ConcurrentModificationException` on a best-effort basis.
- **Weakly consistent** iterators (concurrent collections) never throw it and may or may not reflect concurrent changes.
- **Snapshot** iterators (`CopyOnWriteArrayList`) iterate a fixed copy.

### How It Works
Creating an iterator records `expectedModCount = modCount`. Each `next()` checks equality. Removing via `iterator.remove()` updates both counters, so it is safe; calling `list.remove()` during a for-each loop changes only `modCount`, so the next `next()` throws.

### Architecture / Internal Mechanics
```java
for (String s : list) { if (s.isEmpty()) list.remove(s); }   // throws on the next iteration
```
Fail-fast is a bug-detection aid, not a thread-safety mechanism: it is not guaranteed even in single-threaded misuse (removing the second-to-last element can skip the check) and gives no guarantee across threads.

### Practical Examples
```java
list.removeIf(String::isEmpty);                         // preferred
Iterator<String> it = list.iterator();
while (it.hasNext()) if (it.next().isEmpty()) it.remove();   // safe explicit removal
Map<String,Integer> m = new HashMap<>();
m.entrySet().removeIf(e -> e.getValue() == 0);
```

### Trade-offs & Design Decisions
Use `removeIf`, iterator removal, or collect changes and apply them afterwards. For shared collections across threads use concurrent collections or synchronise the whole iteration; copy-on-write collections suit rare writes and many reads.

### Failure / Performance Considerations
`ConcurrentModificationException` in loops and under concurrent access; iterating a synchronised collection without holding its lock; stale views from weakly consistent iterators; very large copy-on-write arrays making writes expensive.

### Technical Lead Perspective
Treat any `ConcurrentModificationException` in production as a defect to fix, not to catch. Standardise on `removeIf` and stream-based transformations.

### Must Know
What fail-fast means and why it occurs; safe removal techniques; difference from weakly consistent iterators.

### Should Know
`ListIterator`; `modCount`; iterating synchronised wrappers correctly.

### Deep Dive
Spliterator and characteristics; why fail-fast is best-effort; copy-on-write snapshot semantics.

### Quick Revision Checklist
- [ ] Explain why removing inside for-each throws
- [ ] Show three safe ways to remove during traversal
- [ ] Compare fail-fast, weakly consistent and snapshot iterators

────────

## 2.9 Comparable vs Comparator

### Concept
Sorting and ordered collections need an ordering relation. `Comparable` defines a class's single **natural ordering**; `Comparator` defines **external** orderings that can differ per use.

### Core Concepts
- `Comparable<T>`: `int compareTo(T other)`; one natural ordering per class (for example `String`, `Integer`, `LocalDate`).
- `Comparator<T>`: `int compare(T a, T b)`; many orderings; composable with `comparing`, `thenComparing`, `reversed`, `nullsFirst`.
- **Contract**: sign symmetry (`sgn(compare(a,b)) == -sgn(compare(b,a))`), transitivity, consistency; recommended **consistent with equals** (`compare == 0` iff `equals`).

### How It Works
`Collections.sort`, `List.sort`, `Arrays.sort` for objects use TimSort (stable, O(n log n)); `TreeMap`, `TreeSet`, `PriorityQueue` consult the ordering when inserting. Primitive arrays use dual-pivot quicksort (not stable, irrelevant for primitives).

### Architecture / Internal Mechanics
Stability means equal elements keep relative order, which allows multi-pass sorting. An inconsistent comparator can cause `IllegalArgumentException: Comparison method violates its general contract` in TimSort, or silently lose elements in sorted sets.

### Practical Examples
```java
record Person(String last, String first, int age) {}
Comparator<Person> byName = Comparator.comparing(Person::last)
                                      .thenComparing(Person::first)
                                      .thenComparingInt(Person::age);
people.sort(byName.reversed());

// Avoid: (a, b) -> a.age() - b.age()   // overflows for extreme values
Comparator.comparingInt(Person::age)     // correct
```

### Trade-offs & Design Decisions
Implement `Comparable` only when a single obvious natural order exists; otherwise supply comparators. Keep comparators stateless and consistent. Null handling must be explicit (`Comparator.nullsFirst`).

### Failure / Performance Considerations
Subtraction-based comparisons overflow; floating-point `NaN` and `-0.0` need `Double.compare`; comparators with side effects or non-transitive logic corrupt sorts; expensive key extraction repeated for every comparison (precompute keys); sorted sets dropping "duplicates" due to inconsistent comparators.

### Technical Lead Perspective
Encourage `Comparator.comparing` chains, review any `compareTo` for consistency with `equals`, and ban subtraction comparators.

### Must Know
Difference between the two; how to build multi-field comparators; contract and consistency with `equals`.

### Should Know
TimSort stability; null handling; `comparingInt` and primitives; overflow pitfall.

### Deep Dive
TimSort runs and merging; comparator contract exception; ordering floating-point values; locale-aware `Collator`.

### Quick Revision Checklist
- [ ] Write a multi-field comparator
- [ ] Explain why `a - b` is wrong
- [ ] Explain consistency with `equals` in sorted sets

────────

## 2.10 Collection Complexity and Choosing the Appropriate Collection

### Concept
Choosing a collection is a design decision based on the dominant operations, ordering and uniqueness needs, concurrency, and memory. Complexity figures guide the choice but real performance also depends on constant factors, memory layout and data size.

### Core Concepts
- **Big-O** per operation (average unless stated).
- **Amortised cost**: average over a sequence (`ArrayList.add`).
- **Constant factors and locality**: arrays often beat pointer structures.
- **Decision inputs**: lookup pattern, ordering, uniqueness, range queries, concurrency, expected size, memory budget.

### How It Works
| Structure | get / contains | add | remove | Notes |
|---|---|---|---|---|
| ArrayList | O(1) by index; O(n) search | O(1) amortised at end | O(n) | cache-friendly |
| LinkedList | O(n) | O(1) at ends or known node | O(1) at known node | high memory |
| HashSet / HashMap | O(1) average | O(1) average | O(1) average | O(log n) worst case with treeified bins; unordered |
| LinkedHashMap/Set | O(1) | O(1) | O(1) | insertion/access order |
| TreeSet / TreeMap | O(log n) | O(log n) | O(log n) | sorted, range queries |
| ArrayDeque | O(1) at ends | O(1) | O(1) at ends | best stack/queue |
| PriorityQueue | O(1) peek | O(log n) | O(log n) poll; O(n) arbitrary remove | heap |
| ConcurrentHashMap | O(1) average | O(1) average | O(1) average | thread-safe per operation |

### Architecture / Internal Mechanics
Decision flow:
```
Need key -> value?  yes: ordered by key? sorted -> TreeMap; insertion/access -> LinkedHashMap; none -> HashMap
                                         shared across threads -> ConcurrentHashMap
Need uniqueness?    yes: same choices as above using Set variants
Need sequence?      index access -> ArrayList; queue/stack -> ArrayDeque; priority -> PriorityQueue
```

### Practical Examples
Counting events per user: `HashMap` (or `ConcurrentHashMap` with `merge`). Latest value at or before a time: `TreeMap.floorEntry`. De-duplicating IDs while keeping first-seen order: `LinkedHashSet`. Task scheduling by priority: `PriorityQueue` (or `PriorityBlockingQueue` across threads). Membership checks inside a loop over a large list: convert the list to a `HashSet`.

### Trade-offs & Design Decisions
Prefer simple defaults (`ArrayList`, `HashMap`, `HashSet`, `ArrayDeque`) and change on measured need. Primitive-heavy data can justify arrays or specialised libraries because boxed collections cost memory (`List<Integer>`). Immutable collections give safety; mutable ones give speed of in-place change. For very large datasets consider streaming, paging or external stores rather than holding everything in memory.

### Failure / Performance Considerations
O(n²) patterns appear only at production sizes (`list.contains` in loops, `remove(0)` in loops); unbounded collections cause `OutOfMemoryError`; boxing overhead; resizing spikes; relying on unspecified iteration order; returning huge collections from services instead of paginating.

### Technical Lead Perspective
Ask "what happens at 100x the data?" for each collection that grows with input. Require bounded caches, pagination for large results, and justification (with measurements) for non-default choices. Make ordering and thread-safety requirements explicit in code and tests.

### Must Know
The complexity table; default choices; how to select by access pattern, ordering and concurrency.

### Should Know
Amortised cost; cache locality; boxing overhead; immutable vs mutable trade-offs.

### Deep Dive
Memory footprint per structure; primitive collection libraries; skip lists and lock-free structures; benchmarking collections with JMH.

### Quick Revision Checklist
- [ ] Recite the complexity table
- [ ] Choose a collection for five given scenarios and justify each
- [ ] Identify an O(n²) collection misuse and fix it
- [ ] State when not to use the default structure

────────

## References and Verification Notes

- Code samples in this chapter (LRU via `LinkedHashMap`, `TreeSet.ceiling`, `TreeMap.floorEntry`, `ConcurrentHashMap` `merge`/`computeIfAbsent` and null rejection, `ArrayDeque` null rejection, top-K with `PriorityQueue`, fail-fast `ConcurrentModificationException`, `removeIf`, `remove(int)` vs `remove(Object)`, `Arrays.asList`/`List.of`/`Set.of` restrictions, multi-field `Comparator`, `HashMap.newHashMap`, `SequencedCollection`, view vs `List.copyOf`) were compiled and run on OpenJDK 21 and behaved as described.
- Not separately verified against source or documentation: the treeify thresholds (8 and 64, untreeify at 6), `ArrayList` growth of about 1.5x, and the Java version in which `HashMap.newHashMap` was introduced (it exists on JDK 21; "Java 19+" is from memory).
