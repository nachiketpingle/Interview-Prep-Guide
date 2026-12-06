# 7. Spring Data, JPA & Transactions

Each topic below follows the agreed 12-part note structure on its own: Concept, Core Concepts, How It Works, Architecture / Internal Mechanics, Practical Examples, Trade-offs & Design Decisions, Failure / Performance Considerations, Technical Lead Perspective, Must Know, Should Know, Deep Dive, Quick Revision Checklist.

Topics: 7.1 JPA Fundamentals and Hibernate · 7.2 Entity Lifecycle and Persistence Context · 7.3 Entity Relationships, Lazy vs Eager Loading · 7.4 The N+1 Problem · 7.5 JPQL, Native Queries and Spring Data Repositories · 7.6 Transactions · 7.7 Transaction Propagation · 7.8 Isolation Levels · 7.9 Optimistic and Pessimistic Locking · 7.10 Connection Pooling · 7.11 Database Performance

Verification note: database behaviour described in 7.4, 7.8, 7.9, 7.10 and 7.11 was reproduced on PostgreSQL 16 in the authoring sandbox (see References). Hibernate and Spring Data libraries could not be downloaded there, so Java/Spring code is illustrative and was not compiled.

────────

## 7.1 JPA Fundamentals and Hibernate

### Concept
**JPA** (Jakarta Persistence, formerly Java Persistence API) is a specification for mapping Java objects to relational tables and querying them. **Hibernate** is the dominant JPA implementation (and the default in Spring Boot's JPA starter); **Spring Data JPA** adds repository abstractions on top. An object-relational mapper removes boilerplate JDBC code, but it also hides SQL, so a senior engineer must know what SQL is generated, when, and inside which transaction.

### Core Concepts
- **Entity**: a class annotated `@Entity` mapped to a table; requires an `@Id` and a no-argument constructor (may be protected); should be non-final so the provider can create proxies.
- **Mapping annotations**: `@Table`, `@Column`, `@Id`, `@GeneratedValue`, `@Enumerated`, `@Embedded`/`@Embeddable`, `@Version`.
- **Identifier generation**: `IDENTITY` (database auto-increment), `SEQUENCE` (database sequence, supports batched inserts), `UUID`, assigned.
- **EntityManager**: the JPA API for persistence operations (`persist`, `find`, `merge`, `remove`, `flush`, `createQuery`); Hibernate's native equivalent is `Session`.
- **Persistence unit / EntityManagerFactory**: configuration and shared metadata, created once.
- **Dialect**: database-specific SQL generation.
- **Schema management**: Hibernate can generate schemas (`ddl-auto`), but production schemas should be managed with versioned migrations.

### How It Works
At startup Hibernate scans entities, builds metadata, and prepares SQL for each. At runtime your code works with entity objects; Hibernate tracks changes and translates them into `INSERT`/`UPDATE`/`DELETE` statements, and translates queries (JPQL/HQL, Criteria) into SQL for the configured dialect, binding parameters through JDBC `PreparedStatement`s.

### Architecture / Internal Mechanics
```
Service --> Spring Data repository --> EntityManager (Session) --> persistence context
                                                       |
                                                  JDBC / DataSource (connection pool) --> database
```
Spring Boot auto-configures the `DataSource`, the `EntityManagerFactory` and a `JpaTransactionManager`. A transaction-scoped `EntityManager` proxy is injected so each transaction gets its own persistence context.

### Practical Examples
```java
@Entity
@Table(name = "orders")
class Order {
    @Id @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "order_seq")
    @SequenceGenerator(name = "order_seq", sequenceName = "order_seq", allocationSize = 50)
    private Long id;

    @Version private long version;
    @Enumerated(EnumType.STRING) private OrderStatus status;     // never ORDINAL for persisted enums
    @Column(nullable = false) private BigDecimal total;
    protected Order() {}                                          // required by JPA
}
```
Use `BigDecimal` for money, `Instant`/`OffsetDateTime` for timestamps, and store enums by name.

### Trade-offs & Design Decisions
JPA suits rich domain models with CRUD-style persistence. It is a poorer fit for reporting, bulk operations and highly customised SQL, where jOOQ, `JdbcTemplate`, Spring Data JDBC or plain SQL are often clearer and faster. Using entities directly as the domain model is convenient but couples domain and persistence; a separate persistence model costs mapping code and buys decoupling. Choose schema management consciously: migrations (Flyway or Liquibase) over `ddl-auto=update`.

### Failure / Performance Considerations
Surprising SQL volume from lazy loading and cascades; `ddl-auto` altering a production schema; `IDENTITY` ids disabling JDBC insert batching; entities lacking `equals`/`hashCode` strategy causing collection bugs; mapping enums by ordinal and then reordering constants; time-zone and precision mismatches; a dialect mismatch producing invalid SQL.

### Technical Lead Perspective
Set persistence standards: SQL logging in non-production, migrations only, `LAZY` everywhere, explicit sequences, no entities in API responses, query-count checks in tests for critical paths. Decide per use case whether JPA is the right tool and avoid forcing it onto reporting workloads.

### Must Know
JPA vs Hibernate vs Spring Data; what an entity is; the `EntityManager`; identifier generation strategies and their batching consequences; why SQL visibility matters.

### Should Know
Mapping basics (enums, embeddables, money, time); dialects; `ddl-auto` vs migrations; when not to use JPA.

### Deep Dive
Hibernate bootstrapping and metadata; bytecode enhancement; id optimisers (pooled/pooled-lo); multi-tenancy; the move between Hibernate major versions that accompany Spring Boot generations (check each release's notes).

### Quick Revision Checklist
- [ ] Distinguish JPA, Hibernate and Spring Data JPA
- [ ] Map an entity with a sequence id, version and enum
- [ ] Explain the effect of `IDENTITY` on batching
- [ ] Name three cases where JPA is the wrong tool

────────

## 7.2 Entity Lifecycle and Persistence Context

### Concept
The **persistence context** is the set of entity instances an `EntityManager` is currently managing, acting as a first-level cache and a unit of work. It guarantees one in-memory instance per database row within the context, tracks changes automatically (**dirty checking**), and decides when to emit SQL (**flush**). Most JPA surprises come from not understanding these mechanics.

### Core Concepts
- **Entity states**: *new/transient* (not associated with a context), *managed/persistent* (tracked), *detached* (was managed, context closed or entity evicted), *removed* (scheduled for deletion).
- **Operations**: `persist` (new to managed), `find` (load into the context), `merge` (copy a detached state onto a managed instance and return it), `remove`, `detach`, `refresh`, `flush`, `clear`.
- **First-level cache**: `find` by id returns the same instance within a context without another query.
- **Dirty checking**: Hibernate keeps a snapshot of loaded state and compares it to current state at flush time to generate `UPDATE`s.
- **Flush modes**: `AUTO` (default; flushes before queries that might be affected and at commit) and `COMMIT`.
- **Spring scope**: with `@Transactional`, the persistence context normally lives as long as the transaction.

### How It Works
```java
@Transactional
void rename(Long id, String name) {
    Customer c = repo.findById(id).orElseThrow();   // SELECT; c becomes managed
    c.setName(name);                                // only changes the in-memory object
}                                                   // commit => flush => dirty check => UPDATE customers SET name=? ...
```
No explicit `save` is needed for a managed entity. SQL is issued at flush, not at the moment of the setter call. Hibernate's action queue also orders and batches statements, so a constraint violation can surface at flush or commit, far from the line that caused it.

### Architecture / Internal Mechanics
```
find(id) -> context lookup -> hit: return same instance | miss: SELECT, store entity + loaded-state snapshot
flush    -> compare each managed entity with its snapshot -> queue UPDATEs -> order -> execute
commit   -> flush -> database commit -> context closed
```
Spring Data's `save()` calls `persist` for entities it considers new (no id, or null version on a wrapper-typed `@Version`) and `merge` otherwise. `merge` returns the managed copy; code must use the returned instance, and merging an entity with an assigned id can trigger an extra `SELECT` to decide whether it exists.

### Practical Examples
```java
Order a = em.find(Order.class, 1L);
Order b = em.find(Order.class, 1L);
assert a == b;                       // same instance, one SELECT

@Modifying(clearAutomatically = true)
@Query("update Order o set o.status = 'CANCELLED' where o.createdAt < :cutoff")
int cancelOld(@Param("cutoff") Instant cutoff);   // bulk update bypasses the persistence context
```
Bulk JPQL updates and deletes do not update managed entities in memory, so clear or refresh the context afterwards. For large imports, flush and clear periodically so the context does not grow without bound.

### Trade-offs & Design Decisions
Automatic dirty checking removes boilerplate but adds hidden writes and per-flush cost proportional to the number of managed entities. Keep transactions and contexts small; for read-only work use `@Transactional(readOnly = true)` and projections, which avoid managing entities at all. Detached entities and `merge` are convenient for web forms but can overwrite data with stale state; prefer loading the entity, applying a command, and letting dirty checking update it.

### Failure / Performance Considerations
Unexpected `UPDATE`s from setters called by accident; slow flushes with thousands of managed entities; memory growth in long batch jobs; stale in-memory state after bulk updates; `merge` overwriting concurrent changes; `LazyInitializationException` after the context closes; exceptions at commit hiding the true cause; auto-flush before queries causing surprising SQL ordering.

### Technical Lead Perspective
Teach the lifecycle and flush rules explicitly. Standardise: service-layer transactions, commands applied to loaded entities, read-only transactions for queries, periodic flush/clear in batch jobs, and `StatelessSession` or JDBC batching for large loads. Review code that returns or accepts detached entities across layers.

### Must Know
Entity states; what the persistence context is; dirty checking and when SQL runs; `persist` vs `merge`; first-level cache semantics.

### Should Know
Flush modes; bulk updates bypassing the context; `merge` return value; read-only transactions.

### Deep Dive
Hibernate action queue and statement ordering; `isNew` logic in Spring Data; entity snapshots and bytecode-enhanced dirty tracking; `StatelessSession`; extended persistence contexts.

### Quick Revision Checklist
- [ ] Draw the four entity states and the operations between them
- [ ] Explain why no `save()` is needed in the `rename` example
- [ ] Explain why a constraint error may appear at commit
- [ ] Handle a bulk update and the persistence context correctly

────────

## 7.3 Entity Relationships, Lazy vs Eager Loading

### Concept
Relationships map foreign keys to object references. How and when related data loads (**fetching strategy**) determines how many SQL statements run and whether code fails outside a transaction. Defaults are often wrong for production.

### Core Concepts
- **Associations**: `@ManyToOne`, `@OneToMany`, `@OneToOne`, `@ManyToMany`; **owning side** is the side that holds the foreign key and controls what Hibernate persists; the inverse side uses `mappedBy`.
- **Fetch types**: `LAZY` (load on first access through a proxy or collection wrapper) and `EAGER` (load with the parent). JPA defaults: `@ManyToOne` and `@OneToOne` are EAGER; `@OneToMany` and `@ManyToMany` are LAZY.
- **Cascade** (`PERSIST`, `MERGE`, `REMOVE`, `ALL`) and **`orphanRemoval`**: propagate operations to children; appropriate only for true aggregate ownership.
- **LazyInitializationException**: accessing a lazy association after the persistence context is closed.
- **Join entities**: model `@ManyToMany` with an explicit entity when the link has attributes.
- A lazy `@OneToOne` on the side without the foreign key generally cannot be lazy without bytecode enhancement, because the provider cannot know whether to create a proxy or a null.

### How It Works
For a lazy association Hibernate injects a proxy (for single-valued) or a persistent collection (for collections); the SQL runs when the data is first touched, if the context is still open. EAGER associations are loaded immediately, either by join or by follow-up selects, and eager fetching cannot be switched off per query.

### Architecture / Internal Mechanics
```java
@Entity class Order {
    @Id Long id;
    @ManyToOne(fetch = FetchType.LAZY, optional = false) @JoinColumn(name = "customer_id") Customer customer;   // owning side
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true) List<OrderLine> lines = new ArrayList<>();

    void addLine(OrderLine l) { lines.add(l); l.setOrder(this); }     // keep both sides in sync
}
```
Only the owning side (`OrderLine.order`) writes the foreign key. Forgetting to set it on the owning side leaves a null foreign key even though the collection looks right in memory.

### Practical Examples
Set every association to `LAZY` explicitly and fetch what each use case needs: `JOIN FETCH` in a query, an `@EntityGraph`, or a DTO projection. Avoid `CascadeType.REMOVE`/`ALL` on shared references (for example a `Customer`), and avoid `@ManyToMany` for large sets; model the join as an entity. Use `Set` or a `List` with `@OrderColumn` deliberately; unordered `List` ("bag") semantics affect fetching (see 7.4).

### Trade-offs & Design Decisions
Bidirectional associations are convenient for navigation but double the consistency burden; use unidirectional `@ManyToOne` where navigation from the parent is rarely needed, and query children by parent id instead of mapping huge collections. EAGER defaults make simple code work but produce unpredictable queries; LAZY by default gives control at the cost of needing explicit fetch plans. Open-session-in-view hides lazy loading outside transactions but keeps a database connection through view rendering and hides N+1 (Spring Boot enables it by default and logs a warning; most production services turn it off).

### Failure / Performance Considerations
`LazyInitializationException`; hidden N+1 queries (7.4); cartesian products from fetching several collections; huge collections loaded just to add one element; cascading deletes removing shared data; `equals/hashCode` including lazy associations (triggers loading or recursion); infinite recursion when serialising bidirectional associations to JSON (another reason for DTOs); orphan removal deleting rows unexpectedly.

### Technical Lead Perspective
Standards: LAZY by default, no entities in API responses, cascade only within aggregates, helper methods to maintain both sides, no bidirectional mapping without a reason, and `open-in-view=false`. Review each new relationship for its fetch plan and its effect on queries.

### Must Know
Owning vs inverse side; default fetch types and why to override; `LazyInitializationException` and its proper fixes; cascade and orphan removal scope.

### Should Know
Join entities; helper methods for bidirectional sync; lazy `@OneToOne` limits; open-in-view trade-offs.

### Deep Dive
Proxy mechanics and `Hibernate.initialize`; bytecode enhancement for lazy attributes; `@Fetch` modes; collection semantics (bag, set, list with order column); `@NaturalId`.

### Quick Revision Checklist
- [ ] Identify the owning side and explain why it matters
- [ ] List fetch defaults and set explicit LAZY mappings
- [ ] Fix a `LazyInitializationException` three ways
- [ ] Explain why `open-in-view` is usually disabled

────────

## 7.4 The N+1 Problem

### Concept
The **N+1 problem** occurs when loading *N* parent entities and then lazily loading each one's association issues one query for the parents plus *N* queries for the children (1 + N). It is the most common ORM performance defect and is invisible in code review unless you look at the SQL.

### Core Concepts
- **Trigger**: iterating a collection of parents and touching a lazy association on each (or an EAGER association loaded by follow-up selects).
- **Detection**: SQL logging, Hibernate statistics (`hibernate.generate_statistics`), a datasource proxy that counts statements, query-count assertions in tests, APM traces showing repeated similar queries.
- **Fixes**: `JOIN FETCH`, `@EntityGraph`, batch fetching (`@BatchSize` or `hibernate.default_batch_fetch_size`), subselect fetch, two-step queries, and **DTO projections**.
- **Limits of join fetch**: collection fetch combined with pagination is applied **in memory** by Hibernate (it warns, and the message code varies by version), and fetching multiple `List` (bag) collections raises `MultipleBagFetchException` or produces cartesian products.

### How It Works
```java
List<Order> orders = repo.findAll();              // 1 query: select * from orders
for (Order o : orders) o.getLines().size();       // N queries: select * from order_lines where order_id = ?
```
Join fetch: `select o from Order o join fetch o.lines` runs one query returning parent columns repeated per child row, and Hibernate assembles the object graph. Batch fetching: when a lazy collection is first touched, Hibernate loads the collections for a whole batch of parents using `where order_id in (?, ?, ..., ?)`.

### Architecture / Internal Mechanics
```
N+1:      1 + N round trips        (each ~ network latency + parse + execute)
join:     1 query, rows = sum(children), duplicated parent columns
batch:    1 + ceil(N / batchSize) queries
DTO:      1 query returning exactly the needed columns, no entities managed
```
Round-trip count matters more than rows: each query pays network latency, so cost scales with N even if every query is individually fast.

### Practical Examples
```java
@EntityGraph(attributePaths = "lines")
@Query("select o from Order o where o.status = :s")
List<Order> findWithLines(@Param("s") OrderStatus s);                        // one query via entity graph

@Query("select new com.acme.OrderSummary(o.id, o.status, count(l)) from Order o left join o.lines l group by o.id, o.status")
List<OrderSummary> summaries();                                                // projection, no entities
```
```yaml
spring.jpa.properties.hibernate.default_batch_fetch_size: 50                 # general mitigation
```
Pagination with children: page the parent ids first (a simple paged query), then fetch their collections with a second `where id in (...)` query.

### Trade-offs & Design Decisions
Join fetch is precise but fails with pagination and multiple collections; batch fetching is a safe global mitigation that turns N+1 into about N/batch+1 without changing queries; projections are the best fit for read models and lists; entity graphs give per-use-case fetch plans without query duplication. Pick per use case and measure; do not enable eager fetching globally.

### Failure / Performance Considerations
Latency that scales linearly with list size; connection-pool pressure from many tiny queries; in-memory pagination loading entire result sets (memory and CPU); cartesian explosion from several fetched collections; N+1 introduced silently by new fields in a DTO mapper that touches lazy properties; serialisation of entities triggering lazy loads outside the controller.

### Technical Lead Perspective
Make query counts visible: SQL logging in dev, statistics in staging, and tests that assert the number of statements for key endpoints. Review any loop that touches associations. Provide approved patterns (projection for lists, entity graph for details, batch size default).

### Must Know
What N+1 is and why it happens; how to detect it; fixes and their limits (pagination, multiple bags); preferring projections for read models.

### Should Know
Batch fetching settings; entity graphs; the two-step pagination approach; cost model of round trips.

### Deep Dive
Hibernate fetch profiles and subselect fetching; statement counters in tests; second-level and query caches (and why they are not a first answer); N+1 in serialisation and mappers.

### Quick Revision Checklist
- [ ] Reproduce N+1 in a few lines and count the statements
- [ ] Apply three fixes and name each one's limit
- [ ] Explain in-memory pagination with collection fetch
- [ ] Describe how you would catch N+1 in CI

────────

## 7.5 JPQL, Native Queries and Spring Data Repositories

### Concept
Spring Data JPA turns repository interfaces into working data access code. Queries can be **derived from method names**, written in **JPQL** (an object-oriented query language over entities), or written as **native SQL** when database-specific power is needed. Choosing between them is a decision about portability, expressiveness and control.

### Core Concepts
- **Repository interfaces**: `Repository`, `CrudRepository`, `ListCrudRepository`, `PagingAndSortingRepository`, `JpaRepository`.
- **Derived queries**: `findByStatusAndCreatedAtAfter(...)`, `existsByEmail`, `countByStatus`, `deleteBy...`.
- **`@Query`**: JPQL by default; `nativeQuery = true` for SQL; named parameters (`:name`).
- **Projections**: interface-based (closed/open), class/record DTOs (constructor expressions), dynamic projections.
- **Dynamic queries**: Specifications (Criteria API), Querydsl, query-by-example.
- **Paging and sorting**: `Pageable` returning `Page` (with count query) or `Slice` (no count); scrolling APIs for keyset-style scrolling in recent Spring Data versions.
- **`@Modifying`** for update/delete queries; `@EntityGraph`; `@Lock`; `@Transactional` on repository methods (CRUD methods are transactional by default, reads marked read-only).

### How It Works
At startup Spring Data creates a proxy implementing the repository interface; each method is mapped to a query strategy (derived, `@Query`, named query). Derived queries are parsed from the method name at startup, so errors in names fail fast. Parameters are bound as JDBC parameters, which protects against SQL injection when you use bind parameters rather than string concatenation.

### Architecture / Internal Mechanics
```
OrderRepository (interface) --Spring Data proxy--> SimpleJpaRepository / query lookup strategy
   derived name / @Query / named query --> EntityManager.createQuery --> Hibernate --> SQL
```
JPQL is translated to the dialect's SQL, so it is portable across databases; native queries are passed through nearly verbatim, so they can use window functions, CTEs, JSON operators and hints at the cost of portability and of bypassing some entity-aware behaviour (a native query returning entities needs correct column mapping and does not trigger automatic flush logic the same way for the affected tables unless told).

### Practical Examples
```java
interface OrderRepository extends JpaRepository<Order, Long> {

    List<Order> findByStatusAndCreatedAtAfter(OrderStatus status, Instant after);       // derived

    @Query("select o from Order o join fetch o.customer where o.id = :id")              // JPQL with fetch plan
    Optional<Order> findWithCustomer(@Param("id") Long id);

    @Query(value = """
        select customer_id, sum(total) as revenue
        from orders where created_at >= :from group by customer_id
        order by revenue desc limit 10
        """, nativeQuery = true)
    List<RevenueRow> topCustomers(@Param("from") Instant from);                       // native, interface projection

    @Query(value = "select o from Order o where o.status = :s",
           countQuery = "select count(o) from Order o where o.status = :s")
    Page<Order> page(@Param("s") OrderStatus s, Pageable p);                           // explicit count query
}
```
Use derived queries for simple lookups, JPQL for entity queries with joins and fetch plans, and native SQL for reporting-style queries, ideally returning projections.

### Trade-offs & Design Decisions
Derived methods are concise but become unreadable beyond two or three conditions; prefer `@Query` then. JPQL keeps portability and entity semantics; native SQL gives access to database features. For complex reporting or bulk operations consider jOOQ, `JdbcTemplate` or Spring Data JDBC rather than contorting JPA. Specifications suit dynamic filtering but need index-aware design and whitelisted fields (chapter 6, 6.6).

### Failure / Performance Considerations
Fetch join plus `Pageable` (in-memory paging); `Page` count queries on large tables; native queries returning entities with stale persistence-context state; `@Modifying` queries leaving the context stale; string-concatenated queries (SQL injection); long derived method names hiding logic; returning entities where a projection would avoid loading everything; unbounded `findAll()`.

### Technical Lead Perspective
Define conventions: projections for reads, explicit `countQuery` where needed, no unbounded queries (pageable or limited), native SQL reviewed with `EXPLAIN`, and repository methods named for business intent. Decide where raw SQL tools are preferred.

### Must Know
Derived queries vs JPQL vs native; repository interfaces; `Page` vs `Slice`; projections; parameter binding and injection safety; `@Modifying` effects.

### Should Know
Specifications and Querydsl; entity graphs on queries; transactional defaults of repository methods; scrolling APIs.

### Deep Dive
Query lookup strategies; named queries; result transformers; how derived-query parsing works; Criteria API; database hints; query plan caching.

### Quick Revision Checklist
- [ ] Choose derived, JPQL or native for three given needs
- [ ] Write a paged query with an explicit count query
- [ ] Use an interface projection and explain its benefit
- [ ] Explain why `@Modifying` needs context care

────────

## 7.6 Transactions

### Concept
A **transaction** groups database operations into an atomic unit: all succeed or none do, with defined isolation from other transactions and durable results on commit. Spring's `@Transactional` provides **declarative transaction management** over JDBC, JPA or other resources through a consistent abstraction. Correct transaction boundaries are fundamental to data integrity and to pool and lock behaviour.

### Core Concepts
- **ACID**: atomicity, consistency, isolation, durability (chapter 8).
- **`PlatformTransactionManager`**: abstraction (`JpaTransactionManager`, `DataSourceTransactionManager`); Boot configures one automatically.
- **`@Transactional`** attributes: `propagation`, `isolation`, `readOnly`, `timeout`, `rollbackFor`, `noRollbackFor`, `transactionManager`.
- **Proxy-based**: advice applied through a Spring proxy, so calls must come from outside the bean (chapter 4, 4.4).
- **Rollback rule**: by default a transaction rolls back on unchecked exceptions (`RuntimeException`) and `Error`, **not** on checked exceptions; use `rollbackFor` to change it.
- **Programmatic control**: `TransactionTemplate` for explicit boundaries.
- **Transaction synchronisation**: callbacks around commit, such as `@TransactionalEventListener(phase = AFTER_COMMIT)`.

### How It Works
1. The proxy intercepts the call and asks the transaction manager to begin (or join) a transaction, obtaining a connection from the pool and binding it (and the `EntityManager`) to the current thread.
2. The method runs; all repository calls on that thread use the same connection.
3. On normal return the manager commits (flushing the persistence context first); on a rollback-triggering exception it rolls back.
4. The connection is released to the pool.

### Architecture / Internal Mechanics
```
Controller -> [Proxy: begin tx, bind connection to thread] -> Service method -> Repository calls (same connection)
                                   <- commit / rollback, release connection <-
```
Because the connection is held for the transaction's duration, long transactions hold pool connections and database locks. `readOnly = true` is a hint: Hibernate can skip dirty checking and flush, and some drivers or routing layers can use read replicas, but it does not by itself prevent writes at the database level in all configurations.

### Practical Examples
```java
@Service
class TransferService {
    @Transactional                                              // boundary at the service layer
    void transfer(Long from, Long to, BigDecimal amt) {
        Account a = accounts.findById(from).orElseThrow();
        Account b = accounts.findById(to).orElseThrow();
        a.debit(amt); b.credit(amt);                              // both changes commit or roll back together
    }

    @Transactional(rollbackFor = PaymentDeclinedException.class)   // checked exception should roll back
    void charge(...) throws PaymentDeclinedException { ... }
}
```
Do not call remote services or wait for user input inside a transaction. Publish integration events after commit (or through an outbox, chapter 11, 11.7) rather than inside the transaction.

### Trade-offs & Design Decisions
Place boundaries on service methods representing a business operation, not on controllers (too wide) or repositories (too narrow). Keep transactions short. Read-only transactions for queries are cheap and safer. A single local transaction cannot span multiple services or databases without distributed-transaction machinery, which should generally be avoided in favour of sagas and outboxes.

### Failure / Performance Considerations
`@Transactional` silently ignored (self-invocation, non-public/final method, object not managed by Spring); checked exceptions not rolling back; catching an exception inside a transaction and continuing after the transaction has been marked rollback-only (`UnexpectedRollbackException` at commit); long transactions exhausting the pool; remote calls inside transactions holding locks; lazy loading outside the transaction; transaction timeouts not enforced by every resource.

### Technical Lead Perspective
Define where transactions begin, forbid remote calls inside them, require `rollbackFor` rules for checked exceptions that must roll back, test rollback behaviour, and monitor transaction duration and pool metrics. Teach the proxy limits.

### Must Know
What `@Transactional` does; default rollback rules; boundary placement; proxy/self-invocation limits; keeping transactions short.

### Should Know
`readOnly` semantics; `TransactionTemplate`; `@TransactionalEventListener`; rollback-only marking; timeouts.

### Deep Dive
Transaction synchronisation internals; resource binding with `TransactionSynchronizationManager`; multiple transaction managers; reactive transactions; distributed transaction alternatives.

### Quick Revision Checklist
- [ ] State the default rollback rule and how to change it
- [ ] Explain why a self-invoked `@Transactional` method is not transactional
- [ ] Place transaction boundaries for a three-step business operation
- [ ] Explain the effect of long transactions on the pool

────────

## 7.7 Transaction Propagation

### Concept
**Propagation** defines what happens when a transactional method is called while a transaction is already active (or not). It controls whether the callee joins the caller's transaction, starts its own, or runs without one. Choosing propagation incorrectly produces partial commits, unexpected rollbacks and connection-pool deadlocks.

### Core Concepts
| Value | Behaviour |
|---|---|
| `REQUIRED` (default) | join the current transaction, or start one if none exists |
| `REQUIRES_NEW` | suspend the current transaction and run in a new, independent one (own connection, own commit/rollback) |
| `SUPPORTS` | join if one exists, otherwise run non-transactionally |
| `NOT_SUPPORTED` | suspend the current transaction and run non-transactionally |
| `MANDATORY` | require an existing transaction, else throw |
| `NEVER` | throw if a transaction exists |
| `NESTED` | run inside the current transaction using a JDBC **savepoint**, so the inner work can roll back without rolling back the outer |
- **Rollback-only marking**: when an inner `REQUIRED` method participating in an outer transaction throws a rollback-triggering exception, the shared transaction is marked rollback-only even if the outer code catches the exception; the outer commit then fails with `UnexpectedRollbackException`.
- **Physical vs logical transaction**: with `REQUIRED`, several logical scopes share one physical transaction; with `REQUIRES_NEW` each has its own.

### How It Works
The transaction interceptor checks for an existing transaction bound to the thread. For `REQUIRES_NEW` it suspends the current transaction's resources (connection and persistence context), obtains a second connection, runs the method, commits or rolls back independently, and then resumes the outer transaction. For `NESTED` it creates a savepoint on the same connection; rolling back the nested scope rolls back to the savepoint.

### Architecture / Internal Mechanics
```
outer @Transactional (connection C1)
   |-- REQUIRED inner   -> same connection C1, same transaction
   |-- REQUIRES_NEW     -> suspend C1, open C2, commit/rollback C2, resume C1
   `-- NESTED           -> savepoint on C1
```
`REQUIRES_NEW` needs a second connection while the first is still held. If every pool connection is held by outer transactions that are each waiting for a second connection, the pool deadlocks (all threads waiting for a connection that only waiting threads hold). Savepoint-based `NESTED` is supported by `DataSourceTransactionManager`; with `JpaTransactionManager` it depends on the JPA dialect providing JDBC connection access, and the persistence context is not reverted on a rollback to a savepoint, so verify it for your setup before relying on it.

### Practical Examples
```java
@Service
class OrderService {
    @Transactional
    void place(Order o) {
        orders.save(o);
        audit.record("ORDER_PLACED", o.getId());   // audit uses REQUIRES_NEW: survives even if place() rolls back
    }
}
@Service
class AuditService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    void record(String event, Long id) { auditRepo.save(new AuditEntry(event, id)); }
}
```
`AuditService` must be a **separate bean** from `OrderService`; a call within the same class would bypass the proxy (chapter 4, 4.4) and silently join the outer transaction.

### Trade-offs & Design Decisions
`REQUIRED` fits most service-to-service calls and keeps one atomic unit. `REQUIRES_NEW` suits work that must commit regardless of the outer outcome (audit logs, outbox bookkeeping) but sacrifices atomicity with the main work and uses an extra connection. `NESTED` supports partial rollback where the platform supports it but is rarely needed; modelling the failure explicitly in the domain is usually clearer. Avoid propagation tricks to hide poor boundary design.

### Failure / Performance Considerations
`UnexpectedRollbackException` after swallowing an inner failure; pool exhaustion and deadlock from nested `REQUIRES_NEW`; inner changes committing while the outer transaction later fails (inconsistent business state); `REQUIRES_NEW` not applying due to self-invocation; lost context (the new transaction cannot see uncommitted outer changes under typical isolation levels); `MANDATORY`/`NEVER` throwing in unexpected call paths.

### Technical Lead Perspective
Set a rule: default `REQUIRED`, any `REQUIRES_NEW` needs a comment explaining why independence is required and a check that pool sizing supports it. Review transaction boundaries when composing services, and prefer one transaction per business operation with events/outbox for side effects.

### Must Know
The propagation table with `REQUIRED` vs `REQUIRES_NEW`; rollback-only marking and `UnexpectedRollbackException`; the extra connection of `REQUIRES_NEW`.

### Should Know
`NESTED` savepoints and caveats; `SUPPORTS`/`NOT_SUPPORTED`/`MANDATORY`/`NEVER`; proxy bypass on self-invocation.

### Deep Dive
Transaction suspension internals; savepoint behaviour with Hibernate; pool-deadlock analysis and sizing; interaction with `@Async` and virtual threads (transactions are thread-bound).

### Quick Revision Checklist
- [ ] Explain each propagation value in one line
- [ ] Reproduce and fix `UnexpectedRollbackException`
- [ ] Explain how `REQUIRES_NEW` can exhaust the pool
- [ ] Place an audit write so it survives a rollback

────────

## 7.8 Isolation Levels

### Concept
**Isolation** determines how much a transaction is shielded from the effects of other concurrent transactions. Higher isolation prevents more anomalies but costs concurrency (more blocking, or more aborts that need retry). Spring's `@Transactional(isolation = ...)` asks the database for a level; the *actual* behaviour is defined by the database engine, so names are not portable guarantees.

### Core Concepts
- **Anomalies**: *dirty read* (reading uncommitted data), *non-repeatable read* (same row read twice gives different values), *phantom read* (same predicate returns different rows), *lost update* (concurrent read-modify-write overwrites a change), *write skew* (two transactions read overlapping data and write disjoint rows, breaking an invariant).
- **Standard levels**: `READ_UNCOMMITTED`, `READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE`; Spring also offers `DEFAULT` (use the database default).
- **MVCC**: multiversion concurrency control lets readers see a consistent snapshot without blocking writers (PostgreSQL, MySQL/InnoDB, Oracle).
- **Defaults**: PostgreSQL `READ COMMITTED`; MySQL InnoDB `REPEATABLE READ` (from the engine's documentation, not re-verified here).

### How It Works
Behaviour observed on PostgreSQL 16 (reproduced in the authoring sandbox with concurrent sessions):

| Scenario | READ COMMITTED | REPEATABLE READ | SERIALIZABLE |
|---|---|---|---|
| Re-read a row changed and committed by another transaction | **new value seen** (non-repeatable read) | **same value** (snapshot) | same value |
| Phantom insert by another transaction | possible | **not seen** (PostgreSQL's snapshot isolation) | not seen |
| Dirty read | no (and `READ UNCOMMITTED` behaves as `READ COMMITTED`) | no | no |
| Concurrent read-modify-write of one row (read, then write computed value) | **lost update** (final 1, expected 2) | second transaction **aborted** with SQLSTATE `40001` (serialization failure) | aborted `40001` |
| Write skew (two "on-call" doctors both go off duty) | not shown | **invariant broken** (0 on duty) | one transaction **aborted** `40001`, invariant kept (1 on duty) |
Atomic SQL (`UPDATE ... SET n = n + 1`) gave the correct total (20 of 20) even at `READ COMMITTED`.

### Architecture / Internal Mechanics
```
READ COMMITTED : each statement sees a fresh snapshot of committed data
REPEATABLE READ: the transaction sees one snapshot taken at its first query (PostgreSQL); conflicting writes abort
SERIALIZABLE   : PostgreSQL detects dangerous read-write dependency patterns (SSI) and aborts one transaction
```
Other engines differ: InnoDB's `REPEATABLE READ` uses next-key/gap locks to limit phantoms and behaves differently from PostgreSQL's; Oracle offers `READ COMMITTED` and `SERIALIZABLE` only. Always check the engine's documentation and test critical invariants against it.

### Practical Examples
```java
@Transactional(isolation = Isolation.SERIALIZABLE)          // invariant spanning several rows
@Retryable(retryFor = {CannotSerializeTransactionException.class, ConcurrencyFailureException.class}, maxAttempts = 3)
void goOffCall(String doctor) { ... }
```
Prefer stronger techniques than raising the global level: **atomic statements** (`UPDATE stock SET qty = qty - 1 WHERE sku = ? AND qty > 0`, checking the row count), **unique constraints**, **optimistic locking** (7.9), or **explicit locks** (`SELECT ... FOR UPDATE`) for the specific rows involved. Raise isolation for specific transactions with invariants that span rows, and wrap them in retry logic.

### Trade-offs & Design Decisions
Lower levels maximise throughput but need application-level protection against lost updates and skew. Higher levels simplify reasoning but produce aborts that every caller must retry (idempotently). The right level is the lowest one, combined with explicit techniques, that still preserves the invariants; document which invariant each non-default isolation protects.

### Failure / Performance Considerations
Lost updates in read-modify-write code at `READ COMMITTED`; broken multi-row invariants (write skew) at `REPEATABLE READ`; unhandled `40001` serialization failures and deadlocks surfacing as 500s; long-running transactions at high isolation holding snapshots (bloat in PostgreSQL) and increasing conflict rates; assuming standard-level guarantees are the same across databases; relying on `readOnly` as protection.

### Technical Lead Perspective
Ask for every business operation: what invariant must hold under concurrency, and which mechanism protects it (constraint, atomic SQL, version, lock, isolation)? Build retry handling for serialization failures and deadlocks into the data-access layer, and test concurrency with real databases, not mocks.

### Must Know
The anomalies; the four levels; defaults; that behaviour is engine-specific; lost update and write skew; retry on serialization failure.

### Should Know
MVCC; atomic SQL as a first tool; Spring's `Isolation` options; PostgreSQL's snapshot-based `REPEATABLE READ`.

### Deep Dive
Serializable Snapshot Isolation; predicate and gap locks; InnoDB next-key locking; long snapshots and vacuum; distributed isolation anomalies across services.

### Quick Revision Checklist
- [ ] Define the five anomalies with an example each
- [ ] State what PostgreSQL's `READ COMMITTED` and `REPEATABLE READ` do on a re-read
- [ ] Explain write skew and how `SERIALIZABLE` or a lock fixes it
- [ ] Explain why retries are required for higher isolation

────────

## 7.9 Optimistic and Pessimistic Locking

### Concept
Locking strategies protect data from concurrent modification. **Optimistic locking** assumes conflicts are rare: it lets transactions proceed without locks and detects conflicts at write time using a version. **Pessimistic locking** assumes conflicts are likely: it acquires database locks up front so competing transactions wait.

### Core Concepts
- **Optimistic**: a `@Version` field (integer, long or timestamp) incremented on each update; the update statement includes `WHERE id = ? AND version = ?`; zero rows updated means someone else changed the row, so Hibernate throws an optimistic-lock exception (Spring translates it to `ObjectOptimisticLockingFailureException`).
- **Pessimistic**: `SELECT ... FOR UPDATE` (write lock) or `FOR SHARE`; in JPA via `@Lock(LockModeType.PESSIMISTIC_WRITE)` or `em.lock`; options for lock timeouts, `NOWAIT` and `SKIP LOCKED` (via provider hints).
- **Lock scope**: row-level locks held until the transaction ends.
- **Lost-update protection across requests**: expose the version or an ETag to clients and require it on updates (chapter 6, 6.1/6.8).
- **Alternatives**: atomic SQL updates, unique constraints, serializable isolation.

### How It Works
Behaviour verified on PostgreSQL 16:
- **Optimistic pattern**: the first writer `UPDATE ... WHERE id=1 AND version=0` updated **1** row; a second, stale writer using the same version updated **0** rows, which is the signal for the conflict.
- **Pessimistic**: while one transaction held `SELECT ... FOR UPDATE` on a row, `FOR UPDATE NOWAIT` failed immediately with SQLSTATE `55P03`; `FOR UPDATE SKIP LOCKED` skipped the locked row and claimed the next one; a plain `FOR UPDATE` with `lock_timeout = '300ms'` gave up after about 0.3 seconds with `55P03`.
- **Deadlock**: two transactions updating rows 1 and 2 in opposite orders caused PostgreSQL to abort one with SQLSTATE `40P01`; the other committed.

### Architecture / Internal Mechanics
```
Optimistic:  read (version=3) ... modify ... UPDATE ... WHERE version=3 -> 1 row: OK | 0 rows: conflict -> retry/409
Pessimistic: SELECT ... FOR UPDATE (row lock) ... modify ... COMMIT (lock released)   others wait / fail fast / skip
```
Optimistic locking adds no database locks during the read phase, so it scales for read-heavy, low-contention data. Pessimistic locking serialises writers on hot rows and creates deadlock risk when lock order differs.

### Practical Examples
```java
@Entity class Account { @Id Long id; @Version long version; BigDecimal balance; }
// concurrent update => ObjectOptimisticLockingFailureException => retry the whole transaction or return 409

interface AccountRepo extends JpaRepository<Account, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "3000"))
    @Query("select a from Account a where a.id = :id")
    Optional<Account> lockById(@Param("id") Long id);
}
```
Queue-style workers use `FOR UPDATE SKIP LOCKED` (native query or provider-specific hint) so several consumers can claim different rows. Retry optimistic failures **outside** the transaction (for example `@Retryable` wrapping the `@Transactional` method) so each attempt gets a fresh transaction and fresh data.

### Trade-offs & Design Decisions
| | Optimistic | Pessimistic |
|---|---|---|
| Contention | low | high |
| Cost on conflict | retry/re-do work | waiting, timeouts, deadlocks |
| Database locks | none during the read phase | held until the transaction ends |
| Fits | web updates, most CRUD, long think time | inventory/counters on hot rows, work queues, short critical sections |
For simple counters and stock, an atomic `UPDATE ... WHERE qty > 0` is simpler and faster than either (verified: 12 concurrent decrements on stock 5 produced exactly 5 successes and final quantity 0).

### Failure / Performance Considerations
Retry storms when many writers conflict repeatedly (optimistic under high contention); long pessimistic transactions blocking others; deadlocks from inconsistent lock ordering (`40P01` must be retried); lock waits exhausting threads and pool connections; forgetting `@Version` on a mapped entity; version columns not included in bulk updates; applying optimistic retries inside the failed transaction; lock timeouts not set, causing indefinite waits.

### Technical Lead Perspective
Pick a policy per aggregate based on measured contention; require `@Version` on entities updated from user-facing flows; define retry (count, backoff, idempotency) and lock timeouts; enforce consistent lock ordering; and test concurrent scenarios against the real database with multiple threads.

### Must Know
Optimistic vs pessimistic mechanics; `@Version` and the update-where-version pattern; `FOR UPDATE`, `NOWAIT`, `SKIP LOCKED`; deadlock cause and retry; atomic SQL as an alternative.

### Should Know
Exception translation; retry outside the transaction; lock timeouts; exposing versions in APIs.

### Deep Dive
Lock modes (`OPTIMISTIC_FORCE_INCREMENT`, `PESSIMISTIC_READ/WRITE/FORCE_INCREMENT`); lock escalation and gap locks in other engines; distributed locks and their pitfalls; advisory locks.

### Quick Revision Checklist
- [ ] Explain the SQL behind `@Version`
- [ ] Choose optimistic or pessimistic for three scenarios
- [ ] Use `SKIP LOCKED` for a worker queue
- [ ] Prevent and recover from deadlocks

────────

## 7.10 Connection Pooling

### Concept
Opening a database connection is expensive (network handshake, authentication, server process or thread), so applications keep a **pool** of reusable connections. The pool bounds the number of concurrent database sessions per application instance and is one of the most important capacity controls in a Spring service. Spring Boot uses **HikariCP** by default.

### Core Concepts
- **Pool size**: `maximumPoolSize` (HikariCP default 10) and `minimumIdle` (defaults to the maximum, giving a fixed-size pool).
- **Timeouts**: `connectionTimeout` (how long a caller waits for a connection; default 30 seconds), `idleTimeout`, `maxLifetime` (default 30 minutes; should be shorter than any database or proxy limit), `keepaliveTime`, `validationTimeout`, `leakDetectionThreshold`.
- **Connection lifecycle in Spring**: acquired when a transaction starts (or on first database use), returned when it ends.
- **Database limit**: the server's maximum connections (PostgreSQL's default `max_connections` is 100, as observed on the installed server); the sum of all application instances' pools plus other clients must stay below it.
- **Connection poolers** (PgBouncer, RDS Proxy and similar) multiplex many client connections onto fewer server connections.
- **Metrics**: active, idle, pending threads, acquire time, timeouts (Micrometer exposes `hikaricp.connections.*`).

### How It Works
A thread requests a connection; the pool hands out an idle one or opens a new one up to the maximum; if all are in use, the thread waits up to `connectionTimeout` and then fails with an exception ("Connection is not available, request timed out"). Returning a connection resets it and makes it available again; connections older than `maxLifetime` are retired and replaced.

### Architecture / Internal Mechanics
```
N pods x maximumPoolSize  <=  database max_connections - (admin, migrations, other apps)
Requests (threads) -> [Pool: 10 connections] -> database
                        threads wait when all 10 are busy
```
A common guideline from the HikariCP project is that a **small pool saturates a database** and that more connections than the database can usefully run concurrently reduce throughput; size from database capacity and measured latency, not from the number of web threads. Little's Law links them: required connections about equals queries per second multiplied by average connection hold time.

### Practical Examples
```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      connection-timeout: 3000          # fail fast instead of 30 s
      max-lifetime: 1500000             # below DB/proxy idle limits
      leak-detection-threshold: 20000   # log suspected leaks in non-prod
```
Budget example: 10 replicas x pool 20 = 200 connections, which exceeds a database limit of 100, so either shrink pools, reduce replicas, or add a pooler. Autoscaling multiplies pool usage, so include the maximum replica count in the calculation.

### Trade-offs & Design Decisions
Bigger pools tolerate slow queries but overload the database; smaller pools protect it but create queueing in the application. Short `connectionTimeout` fails fast and sheds load; long timeouts hold threads. A pooler externalises multiplexing at the cost of an extra component and some features (session state, prepared-statement modes). Virtual threads increase the number of concurrent requesters, so the pool limit (or a semaphore) becomes the explicit concurrency limiter for database work.

### Failure / Performance Considerations
**Pool exhaustion**: request threads waiting for connections while the database looks idle, caused by long transactions, remote calls inside transactions, connection leaks, `REQUIRES_NEW` nesting, or open-session-in-view holding connections through rendering. **Database overload** from too many instance-pool connections. **Stale connections** after network or database failover if `maxLifetime` and keepalive are mis-set. Slow acquire times appear as latency without slow SQL.

### Technical Lead Perspective
Own a global connection budget per database, document each service's pool size and maximum replicas, expose and alert on pending threads and acquire time, enable leak detection outside production, and review code for connections held across slow operations. Include failover tests in release readiness.

### Must Know
Why pools exist; the key HikariCP settings and defaults; how pool exhaustion presents and its causes; the multi-instance connection budget.

### Should Know
Timeout settings and `maxLifetime` rules; poolers; metrics; relation to thread counts and virtual threads.

### Deep Dive
Pool sizing models; Hikari internals (concurrent bag, housekeeping); prepared-statement caching; failover behaviour; read/write splitting and replica routing.

### Quick Revision Checklist
- [ ] Compute a connection budget across replicas against a database limit
- [ ] List four causes of pool exhaustion
- [ ] Set `connectionTimeout` and `maxLifetime` sensibly and justify them
- [ ] Name the metrics to alert on

────────

## 7.11 Database Performance

### Concept
Database performance in a Spring/JPA system is the sum of query efficiency, round-trip count, transaction and lock behaviour, pool configuration and data-access patterns. Most problems are found by measuring: identifying the slow or repeated statement, inspecting its plan, and fixing the access pattern, index or query.

### Core Concepts
- **Measure first**: slow-query log, `pg_stat_statements` (PostgreSQL), APM traces, Hibernate statistics, statement counters in tests.
- **Execution plans**: `EXPLAIN (ANALYZE, BUFFERS)` shows scan types, join methods, estimated vs actual rows and timing (chapter 9).
- **Indexes** matching filters, joins and ordering; **sargable** predicates (no function wrapped around an indexed column).
- **Round trips**: N+1, chatty loops, unbatched writes.
- **Batching**: `hibernate.jdbc.batch_size`, `order_inserts`, `order_updates`; sequence-based ids (identity ids prevent Hibernate from batching inserts); the PostgreSQL JDBC `reWriteBatchedInserts` option.
- **Fetch only what is needed**: projections, pagination, `readOnly` transactions.
- **Caching**: second-level and query caches for read-mostly data with invalidation cost; application caches (chapter 24).

### How It Works
The workflow: (1) find the offender with metrics; (2) reproduce with realistic data volume; (3) read the plan; (4) change one thing (index, query, fetch plan, batching); (5) re-measure; (6) add a regression guard (query-count test, plan check, dashboard).

### Architecture / Internal Mechanics
Measurements from the authoring sandbox (PostgreSQL 16, a 200,000-row `orders` table; illustrative of relative effects on this machine, not benchmarks of your system):

| Case | Before | After |
|---|---|---|
| Filter on foreign-key column `customer_id` | sequential scan, about 10.5 ms | composite index `(customer_id, created_at desc)`: about 0.05 ms, no sort step |
| Predicate `date_trunc('day', created_at) = ...` | scans the table, about 95 ms | equivalent range `created_at >= ... and < ...`: index scan, about 0.7 ms |
| Page 7,500 via `OFFSET 150000 LIMIT 20` | about 82 ms (reads and discards 150,000 rows) | keyset query with a matching index `(created_at desc, id desc)`: about 0.07 ms, index-only scan |
| 500 per-customer count queries (N+1) on localhost | about 72 ms for 501 round trips | one grouped query about 14 ms (real network latency widens the gap) |
A nuance observed in the run: with only a composite index available, PostgreSQL still used it for a filter on its non-leading column by scanning the index, which shows the "leftmost prefix" rule describes efficient seeks rather than a hard prohibition; do not rely on non-leading-column use.

### Practical Examples
```yaml
spring.jpa.properties.hibernate:
  jdbc.batch_size: 50
  order_inserts: true
  order_updates: true
  default_batch_fetch_size: 50
```
```java
// bulk load: sequence ids + batching + periodic clear
for (int i = 0; i < rows.size(); i++) {
    em.persist(rows.get(i));
    if (i % 50 == 0) { em.flush(); em.clear(); }
}
```
Add a regression test asserting the statement count for a list endpoint using a datasource-proxy or Hibernate statistics.

### Trade-offs & Design Decisions
Indexes speed reads but slow writes and use storage; add them for proven access paths and drop unused ones. Caching removes load but adds invalidation complexity and stale reads. Denormalised read models and projections trade write complexity for read speed. When JPA is the wrong abstraction for a workload (reporting, bulk), use SQL directly. Scale up and tune before sharding or splitting databases.

### Failure / Performance Considerations
Missing foreign-key indexes (slow joins and slow deletes on the parent); function-wrapped or implicitly cast predicates; stale statistics producing bad plans; deep `OFFSET`; N+1 and chatty access; unbounded result sets; long transactions and lock waits; unbatched inserts; large persistence contexts; reports running on the OLTP primary; plan changes after data growth.

### Technical Lead Perspective
Require `EXPLAIN` evidence for significant queries and index changes, query-count tests for critical endpoints, dashboards for slow queries and pool metrics, and capacity reviews with realistic data volumes. Define when to move read workloads to replicas or a warehouse, and keep migrations safe for rolling deploys.

### Must Know
The measure-then-fix workflow; indexing for filter, join and sort; sargable predicates; N+1; pagination costs; batching and sequence ids; pool and transaction effects.

### Should Know
Reading a plan; statistics and `ANALYZE`; projections; caching trade-offs; replica usage.

### Deep Dive
Planner cost model; index-only scans and covering indexes; partitioning; vacuum and bloat; prepared-statement behaviour; parallel query; workload isolation.

### Quick Revision Checklist
- [ ] Describe the diagnose-fix-verify loop with specific tools
- [ ] Turn a non-sargable predicate into a sargable one
- [ ] Explain why keyset beats deep offset
- [ ] List five Hibernate/JDBC settings and practices for write performance

────────

## References and Verification Notes

- **Reproduced on PostgreSQL 16.13 in the authoring sandbox** (concurrent sessions via Python `psycopg2`): non-repeatable read at `READ COMMITTED` vs stable snapshot at `REPEATABLE READ`; no phantom at PostgreSQL's `REPEATABLE READ`; `READ UNCOMMITTED` not allowing dirty reads; lost update at `READ COMMITTED` (final 1, expected 2) and abort `40001` at `REPEATABLE READ`; atomic `UPDATE n = n + 1` giving 20 of 20; write skew at `REPEATABLE READ` (0 on duty) and abort `40001` at `SERIALIZABLE` (1 on duty); version-guarded `UPDATE` returning 1 then 0 updated rows; `FOR UPDATE NOWAIT` and lock timeout giving `55P03`; `SKIP LOCKED` claiming the next row; deadlock abort `40P01`; unique-constraint idempotency claim with exactly one winner among 10 concurrent inserts; atomic stock decrement (5 of 12 succeeded on stock 5); PostgreSQL defaults `max_connections = 100` and `default_transaction_isolation = read committed`.
- **Plan and timing observations** (200,000 rows, single-node sandbox; relative effects only): see the table in 7.11.
- **Not run**: Hibernate and Spring Data libraries could not be downloaded, so no Java/JPA/Spring code in this chapter was compiled or executed; the Java samples, Hibernate behaviours (dirty checking, flush, fetch defaults, in-memory pagination with collection fetch, `MultipleBagFetchException`, identity-id batching limits, savepoint behaviour with `JpaTransactionManager`) and Spring Data features (derived queries, scrolling APIs, `@Modifying` effects) are from knowledge of the documented behaviour and were not executed here.
- **Verified against the HikariCP configuration documentation (github.com/brettwooldridge/HikariCP wiki, Configuration)**: `maximumPoolSize` default 10; `minimumIdle` defaults to the same as `maximumPoolSize`; `connectionTimeout` default 30000 ms; `idleTimeout` default 600000 ms (applies only when `minimumIdle` is less than the maximum); `maxLifetime` default 1800000 ms; `leakDetectionThreshold` default 0 (disabled).
- **Not separately verified against documentation**: the HikariCP project's pool-sizing guidance; MySQL InnoDB's default `REPEATABLE READ` behaviour and Oracle's supported levels; Hibernate warning message codes for in-memory pagination; Spring Boot's default `open-in-view=true`; Spring translation of optimistic-lock exceptions; the `jakarta.persistence.lock.timeout` hint mechanics for `SKIP LOCKED`.
