# 8. Relational Databases

Each topic below follows the agreed 12-part note structure on its own: Concept, Core Concepts, How It Works, Architecture / Internal Mechanics, Practical Examples, Trade-offs & Design Decisions, Failure / Performance Considerations, Technical Lead Perspective, Must Know, Should Know, Deep Dive, Quick Revision Checklist.

Topics: 8.1 Relational Model, Tables, Keys and Constraints · 8.2 Normalization and Denormalization · 8.3 Indexes and Composite Indexes · 8.4 Joins · 8.5 Transactions and ACID · 8.6 Isolation Levels · 8.7 Locks and Deadlocks · 8.8 Partitioning · 8.9 Replication · 8.10 Query Optimization

Verification note: behaviour in this chapter was reproduced on **PostgreSQL 16** in the authoring sandbox (single node, small synthetic data; see References). Where other engines (MySQL/InnoDB, Oracle, SQL Server) behave differently, that is stated as unverified knowledge.

────────

## 8.1 Relational Model, Tables, Keys and Constraints

### Concept
A relational database stores data as **relations** (tables) of rows with typed columns, and uses **constraints** to make the database itself guarantee integrity. Constraints are the last line of defence: application checks can be bypassed by bugs, concurrent requests and other writers, whereas a constraint is enforced for every writer.

### Core Concepts
- **Table, row, column**; each column has a type and optional constraints.
- **Primary key (PK)**: uniquely identifies a row; implies `NOT NULL` and a unique index.
- **Foreign key (FK)**: a column (or set) that must match a key in another table; actions on parent change: `NO ACTION`/`RESTRICT`, `CASCADE`, `SET NULL`, `SET DEFAULT`.
- **Other constraints**: `UNIQUE`, `NOT NULL`, `CHECK`, exclusion constraints (PostgreSQL).
- **Natural vs surrogate keys**: natural keys come from the business (email, ISBN); surrogate keys are generated (identity/sequence, UUID).
- **NULL**: "unknown/absent"; comparisons with NULL are not true or false but unknown (three-valued logic).

### How It Works
Each write is validated against the constraints inside the transaction; a violation aborts the statement with an error code the application can handle (PostgreSQL SQLSTATE, observed in the sandbox: `23505` unique violation, `23503` foreign-key violation, `23514` check violation, `23502` not-null violation). Referential actions run as part of the write.

### Architecture / Internal Mechanics
Primary keys and unique constraints are implemented with unique indexes. **PostgreSQL does not automatically index foreign-key columns** (verified: no index existed on the child's FK column); an unindexed FK makes joins and parent deletes scan the child table. In **InnoDB (MySQL)**, a foreign key requires an index on the referencing column and creates one if missing (from the engine documentation, not re-verified here), and the table itself is stored as a clustered B-tree on the primary key.

Key choice has physical effects. In the sandbox, 200,000 rows with a **random UUIDv4** primary key produced a primary-key index about twice the size of a sequential `bigserial` key (8.6 MB vs 4.4 MB) and inserted roughly twice as slowly (0.88 s vs 0.39 s); random keys scatter inserts across the B-tree, causing page splits and poor cache locality. Time-ordered identifiers (UUIDv7, ULID, sequences) avoid most of this.

### Practical Examples
```sql
CREATE TABLE customers (
  id    BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email TEXT   NOT NULL UNIQUE,
  age   INT    CHECK (age >= 0)
);
CREATE TABLE orders (
  id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id BIGINT NOT NULL REFERENCES customers(id) ON DELETE RESTRICT,
  status      TEXT   NOT NULL CHECK (status IN ('NEW','PAID','SHIPPED','CANCELLED'))
);
CREATE INDEX idx_orders_customer ON orders (customer_id);   -- FK index added explicitly
```
Observed: in PostgreSQL a `UNIQUE` column accepts multiple `NULL`s (NULLs are not considered equal), so use `NOT NULL` where uniqueness must be total; deleting a parent with children raised `23503` under the default action.

### Trade-offs & Design Decisions
Surrogate keys are stable and compact but carry no meaning; natural keys avoid an extra lookup but change over time. UUIDs help distributed id generation and hide enumeration but cost index locality unless time-ordered. `ON DELETE CASCADE` is convenient but can delete large graphs unexpectedly; prefer `RESTRICT` and explicit workflows for important data (or soft delete with its own costs). Constraints add write-time validation cost, which is almost always worth paying.

### Failure / Performance Considerations
Missing FK indexes (slow joins, slow parent deletes and lock-heavy cascades); duplicates slipping in because uniqueness was "checked in code"; unexpected NULL semantics (`NOT IN` with NULLs, multiple NULLs in unique columns); wide primary keys inflating every index in clustered engines; cascade deletes locking many rows; constraint errors surfacing as generic 500s instead of mapped 409s.

### Technical Lead Perspective
Insist that invariants live in constraints (uniqueness, referential integrity, valid values), not only in application code; review each schema change for keys, indexes on FKs and nullability; define the key strategy (identity/sequence vs time-ordered UUID) per system; and map constraint violations to meaningful API errors.

### Must Know
Keys and constraints and why the database should enforce them; PK, FK, UNIQUE, CHECK, NOT NULL; FK indexing responsibility; NULL semantics; surrogate vs natural keys.

### Should Know
Referential actions; UUID vs sequence trade-offs; constraint error codes; exclusion and partial unique constraints.

### Deep Dive
Deferrable constraints; clustered vs heap storage and key width; identity vs sequence internals; temporal and exclusion constraints; soft-delete patterns and their uniqueness issues.

### Quick Revision Checklist
- [ ] Define each constraint type and give an error code
- [ ] Explain why FK columns need an index in PostgreSQL
- [ ] Explain the UUIDv4 vs sequential key effect on an index
- [ ] Explain NULL behaviour in `UNIQUE` and `NOT IN`

────────

## 8.2 Normalization and Denormalization

### Concept
**Normalization** organises tables so each fact is stored once, preventing update, insert and delete anomalies. **Denormalization** deliberately duplicates or pre-computes data to speed reads, at the cost of keeping copies consistent. Good designs normalise first and denormalise only for measured needs.

### Core Concepts
- **Functional dependency**: column set A determines column B.
- **1NF**: atomic values; no repeating groups.
- **2NF**: every non-key attribute depends on the whole key (matters for composite keys).
- **3NF**: no non-key attribute depends on another non-key attribute ("the key, the whole key, and nothing but the key"); **BCNF** is a stricter form.
- **Anomalies**: *update* (change a fact in one place but not another), *insert* (cannot record a fact without an unrelated one), *delete* (losing a fact when deleting unrelated data).
- **Denormalization techniques**: duplicated columns (a name snapshot on an invoice), precomputed aggregates (order totals, counters), summary/rollup tables, materialised views, JSON columns, read models fed by events.

### How It Works
Normalising an `orders` table that stores customer name and address in every row: extract `customers`, reference by id. The address now changes in one place. A read that needs both uses a join. Denormalising later might copy the customer's name into the order as a snapshot (which is also the correct business behaviour for historical invoices).

### Architecture / Internal Mechanics
```
Unnormalised: orders(id, customer_name, customer_email, product_name, product_price, ...)  -> repeated, inconsistent
Normalised:   customers(id, name, email)  orders(id, customer_id)  order_lines(order_id, product_id, qty, unit_price)  products(id, name, price)
```
Note `unit_price` on the line is intentionally a **snapshot** of the price at order time: it is not a redundant copy but a different fact (the price paid), a frequent source of confusion between "duplication" and "history".

### Practical Examples
Maintaining a denormalised `orders.total`:
```sql
-- recompute from lines on every change (single writer path), or maintain incrementally in the same transaction
UPDATE orders SET total = (SELECT COALESCE(SUM(qty * unit_price),0) FROM order_lines WHERE order_id = :id) WHERE id = :id;
```
For heavy reads, build a read model (materialised view or event-fed table) refreshed asynchronously, and document its staleness.

### Trade-offs & Design Decisions
Normalised schemas give integrity and smaller writes; denormalised ones give faster reads and simpler queries but need synchronisation (triggers, application code, jobs, events) and tolerate staleness. OLTP systems generally favour normalisation; analytics favours dimensional (star) models; microservices replicate reference data across service databases (chapter 11, 11.3). Over-normalisation produces join-heavy queries; premature denormalisation produces inconsistent data.

### Failure / Performance Considerations
Drift between source and copies; copies updated in some code paths but not others; summary tables that block writers; stale read models surprising users; join explosions in highly normalised schemas without indexes; JSON columns hiding structure and defeating constraints and statistics.

### Technical Lead Perspective
Start from the domain and access patterns, normalise to 3NF, then denormalise with a documented owner of the source of truth, the update mechanism and the acceptable staleness for each copy. Review every duplicated column for who writes it.

### Must Know
1NF-3NF definitions; the three anomalies; why and how to denormalise; snapshot vs duplicate.

### Should Know
BCNF; materialised views; star schema; read models; consistency mechanisms for copies.

### Deep Dive
4NF/5NF and join dependencies; temporal data modelling; event-sourced read models; trade-offs of JSON/JSONB columns.

### Quick Revision Checklist
- [ ] Normalise a sample table to 3NF and name the anomalies removed
- [ ] Give two justified denormalisations and how each is kept consistent
- [ ] Explain a price snapshot vs a redundant copy

────────

## 8.3 Indexes and Composite Indexes

### Concept
An **index** is a separate data structure that lets the database find rows without scanning the whole table, at the price of extra storage and slower writes. Index design is the single most effective performance lever in most OLTP systems.

### Core Concepts
- **B-tree** (default): balanced tree; supports equality, range, `ORDER BY`, and prefix matching; lookup O(log n).
- **Other types** (PostgreSQL): hash, GIN (arrays, JSONB, full text), GiST (geometric, ranges), BRIN (huge naturally ordered tables).
- **Clustered vs heap storage**: in InnoDB the table is the primary-key B-tree and secondary indexes store the primary key; PostgreSQL stores rows in a heap and indexes point to row locations.
- **Composite index**: multiple columns in a defined order.
- **Covering index** (`INCLUDE`): contains all columns needed so the query is answered from the index (**index-only scan**).
- **Partial index**: only rows matching a predicate; **expression index**: on a computed value.
- **Selectivity**: the fraction of rows a predicate matches; high selectivity (few rows) favours indexes.
- **Sargable predicates**: conditions the index can use directly (no function wrapped around the indexed column).

### How It Works
For a query the planner estimates costs for sequential scan versus available indexes using table statistics and picks the cheapest plan. An index scan descends the tree to the first match and walks leaf pages; a bitmap scan collects matches then reads heap pages in order; an index-only scan skips the heap when the visibility map shows pages are all-visible.

### Architecture / Internal Mechanics
Observed on PostgreSQL 16 (200,000-row table, composite index on `(customer_id, status, created_at)`):

| Query | Plan observed |
|---|---|
| `customer_id = 5` | bitmap index scan on the composite index (0.33 ms) |
| `customer_id = 5 AND status = 'PAID'` | index condition on both columns (0.08 ms) |
| `status = 'PAID' AND created_at > ...` (no leading column) | **parallel sequential scan**, about 23 ms |
| `customer_id = 5 AND created_at > ...` (skips `status`) | index condition on both, but the skipped middle column makes the scan wider than a perfect match |
| `LIKE 'user12%'` with an ordinary index | **sequential scan** (16 ms) in this database's collation |
| same query with an index using `text_pattern_ops` | index scan on a range condition (2.5 ms) |
| `LIKE '%12@example.com'` (leading wildcard) | sequential scan (21 ms) |
| `lower(email) = ...` with an expression index on `lower(email)` | index scan (0.04 ms) |
| `status = 'NEW' AND created_at > ...` with a partial index `WHERE status = 'NEW'` | index scan (0.17 ms); partial index 744 kB vs 7,656 kB for the full composite index |
| `SELECT customer_id, total ... WHERE customer_id = 7` with `INCLUDE (total)` | **index-only scan**, 0 heap fetches (after `VACUUM`) |

**Leftmost-prefix rule**: a composite index is ordered by its first column, then the next, so efficient seeks require constraints on a *prefix* of the columns. Predicates only on later columns cannot seek and here led to a sequential scan. (PostgreSQL can sometimes scan a whole composite index with a non-leading condition; do not design around that.)

### Practical Examples
```sql
-- serves: WHERE customer_id = ? ORDER BY created_at DESC LIMIT 20   (no sort step)
CREATE INDEX idx_orders_cust_created ON orders (customer_id, created_at DESC);

-- covering index for a hot read
CREATE INDEX idx_orders_cust_cover ON orders (customer_id) INCLUDE (total);

-- prefix LIKE on text in PostgreSQL with a non-C collation
CREATE INDEX idx_users_email_pat ON users (email text_pattern_ops);

-- hot subset
CREATE INDEX idx_orders_open ON orders (created_at) WHERE status = 'NEW';
```
Column order rule of thumb: equality columns first, then the range or sort column; within equality columns, put the most commonly filtered or most selective first, but let real query patterns decide.

### Trade-offs & Design Decisions
Each index speeds some reads and slows every insert, update and delete touching its columns, and consumes memory and disk (the composite index above was 7.6 MB for 200,000 rows). Prefer a few well-chosen composite and partial indexes over many single-column ones; drop unused indexes (check usage statistics). Covering indexes avoid heap lookups but are wider. Indexing low-cardinality columns alone (booleans) rarely helps unless combined or partial.

### Failure / Performance Considerations
Predicates that cannot use the index (function on the column, leading wildcard, mismatched collation/operator class, implicit casts, `OR` across columns); missing FK indexes; stale statistics causing bad plans; too many indexes slowing writes and bloating storage; index bloat from heavy updates and deletes; creating indexes on a busy table without the non-blocking option (`CREATE INDEX CONCURRENTLY` in PostgreSQL, online DDL in other engines); wide or random keys hurting index locality.

### Technical Lead Perspective
Require `EXPLAIN` evidence in reviews for new indexes and slow queries, track index usage and remove unused ones, define index conventions for FKs and common filters, schedule concurrent index builds for large tables, and watch write amplification on write-heavy tables.

### Must Know
B-tree behaviour; leftmost-prefix rule and column order; covering, partial and expression indexes; sargability; the write-cost trade-off.

### Should Know
Operator classes and collations for `LIKE`; index-only scans and the visibility map; index types beyond B-tree; clustered vs heap storage.

### Deep Dive
Page splits and fill factor; BRIN and GIN internals; planner statistics and cardinality estimation; skip scans in other engines; index maintenance and bloat.

### Quick Revision Checklist
- [ ] Choose column order for a composite index from a set of queries
- [ ] List five predicate patterns that defeat an index
- [ ] Explain covering vs partial vs expression indexes
- [ ] Explain index cost on writes

────────

## 8.4 Joins

### Concept
A **join** combines rows from two or more tables based on a condition. Join correctness (which rows survive) and join cost (how the database executes it) are both common sources of defects and performance problems.

### Core Concepts
- **Types**: `INNER` (matching rows only), `LEFT/RIGHT OUTER` (keep all rows of one side, NULLs for no match), `FULL OUTER`, `CROSS` (every combination), self-join, semi-join (`EXISTS`) and anti-join (`NOT EXISTS`).
- **Physical algorithms** chosen by the planner:
  - **Nested loop**: for each outer row probe the inner side; good with a small outer set and an indexed inner lookup.
  - **Hash join**: build a hash table of one input, probe with the other; good for large unsorted inputs and equality conditions.
  - **Merge join**: both inputs sorted on the join key; good when already ordered (or cheap to sort).
- **Join order** and **cardinality estimates** determine cost.
- **One-to-many multiplication**: joining to a many-side repeats parent columns, inflating aggregates.

### How It Works
The planner enumerates join orders and algorithms using statistics and chooses the lowest estimated cost. Outer-join semantics are applied logically before `WHERE`.

### Architecture / Internal Mechanics
Verified on PostgreSQL 16:
- **Filter placement with an outer join**: with 1,000 customers left-joined to orders, a condition that no order meets gave **0 rows** when placed in `WHERE` (the outer join effectively became an inner join) but **1,000 rows** when placed in the `ON` clause (each customer kept with NULL order columns).
- **`NOT IN` with a NULL** in the subquery returned **0 rows** where the intuitive answer was 1, because `x NOT IN (..., NULL)` is never true; `NOT EXISTS` avoids this trap.
- **Forcing algorithms** (settings that disable the others) on a 200,000-row-by-1,000-row join showed three different plan nodes: nested loop about 137 ms, hash join about 85 ms, merge join about 89 ms. These are forced, small-scale, relative figures that illustrate that the choice matters; the planner normally picks for you.

### Practical Examples
```sql
-- keep all customers, count only PAID orders: condition belongs in ON
SELECT c.id, COUNT(o.id) AS paid_orders
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id AND o.status = 'PAID'
GROUP BY c.id;

-- anti-join without the NULL trap
SELECT c.id FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);

-- avoid inflated sums: aggregate the many side first
SELECT c.id, c.name, COALESCE(s.total, 0)
FROM customers c LEFT JOIN (SELECT customer_id, SUM(total) AS total FROM orders GROUP BY customer_id) s ON s.customer_id = c.id;
```

### Trade-offs & Design Decisions
Joins keep data normalised but cost CPU and memory; denormalisation, read models or caching trade this for staleness. Prefer `EXISTS`/`NOT EXISTS` for semi- and anti-joins. Let the planner choose algorithms; use hints or settings only as a last resort and with documentation. Keep join keys indexed and of identical types to avoid casts.

### Failure / Performance Considerations
Accidental cross joins and duplicated rows from joining on non-unique columns; outer joins silently converted to inner by `WHERE` filters; `NOT IN` with NULLs; joins on unindexed or differently typed columns; very large hash joins spilling to disk; bad cardinality estimates choosing nested loops over millions of rows; join explosions in ORM-generated queries (chapter 7).

### Technical Lead Perspective
Review queries with joins for correct join conditions and filter placement, expected row counts and indexes on join keys; encourage CTE/subquery aggregation before joining; require plan evidence for joins on large tables.

### Must Know
Join types and their results; outer-join `ON` vs `WHERE`; nested loop, hash and merge joins and when each wins; `EXISTS` vs `NOT IN`.

### Should Know
One-to-many aggregation pitfalls; join order and statistics; semi/anti-joins; spilling to disk.

### Deep Dive
Cost-based join ordering; join elimination and predicate pushdown; parallel joins; distributed join strategies (broadcast/shuffle).

### Quick Revision Checklist
- [ ] Predict the row counts for WHERE vs ON filters in a left join
- [ ] Rewrite `NOT IN` safely
- [ ] Describe when each join algorithm is chosen
- [ ] Avoid aggregate inflation from one-to-many joins

────────

## 8.5 Transactions and ACID

### Concept
A **transaction** is a unit of work that the database executes atomically and in isolation, with durable results. **ACID** names its guarantees; each has a concrete mechanism, and each depends partly on configuration and application design.

### Core Concepts
- **Atomicity**: all statements succeed or none take effect. Mechanism: undo information (old row versions in MVCC systems, undo logs) and rollback.
- **Consistency**: a transaction moves the database from one valid state to another with respect to its constraints; application-level invariants also require correct code and appropriate isolation.
- **Isolation**: concurrent transactions do not see each other's intermediate states beyond what the isolation level permits (8.6).
- **Durability**: once committed, changes survive crashes. Mechanism: the **write-ahead log (WAL)**: changes are written to the log and flushed to stable storage (`fsync`) before commit returns; data pages are written later and recovered from the log after a crash.
- **Savepoints**: partial rollback points inside a transaction.
- **Autocommit**: each statement is its own transaction unless a transaction is opened explicitly.
- **MVCC (multiversion concurrency control)**: each write creates a new row version; readers see a snapshot without blocking writers.

### How It Works
`BEGIN` starts a transaction; statements execute against a snapshot and acquire locks as needed; `COMMIT` writes a commit record to the WAL and flushes it (when `synchronous_commit` is on) before acknowledging; `ROLLBACK` discards the work. On crash recovery the database replays the log to restore committed changes and ignore uncommitted ones.

### Architecture / Internal Mechanics
Observed PostgreSQL defaults in the sandbox: `fsync = on`, `synchronous_commit = on`, `wal_level = replica`. Turning `synchronous_commit` off lets the server acknowledge before the WAL flush, trading a small window of possible loss of the last transactions after a crash (not corruption) for lower latency. Replication adds durability across nodes depending on whether replicas are synchronous (8.9).

**MVCC and long transactions** (verified): after three full-table updates, 30,000 dead row versions remained uncleanable by `VACUUM` while a long-running `REPEATABLE READ` transaction was open (it might still need them); after that transaction ended and `VACUUM` ran, dead tuples dropped to 0. Long transactions therefore cause table and index bloat and slow queries, not just lock problems.

### Practical Examples
```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;                       -- both or neither

SAVEPOINT before_optional;    -- partial rollback
...
ROLLBACK TO before_optional;
```
Application rules: keep transactions short; do not hold them open across user interaction or remote calls; handle serialization failures and deadlocks with retries; use idempotent operations where retry is possible (chapter 6, 6.8).

### Trade-offs & Design Decisions
Strong durability (synchronous commit, synchronous replication) costs latency; relaxing it speeds writes at the risk of losing recent commits on failure, acceptable for some data (metrics) and not others (payments). Larger transactions amortise commit cost but hold locks and snapshots longer. Distributed transactions across databases (two-phase commit) are costly; prefer local transactions with sagas/outboxes (chapter 11, 11.7).

### Failure / Performance Considerations
Long and idle-in-transaction sessions causing bloat and lock queues; commit latency dominated by WAL flush on slow storage; WAL growth when archiving or replication lags; lost updates and write skew from misunderstood isolation (8.6); large transactions causing replication lag; assuming a committed transaction is durable when `fsync` or synchronous commit has been disabled; partial application failures inside one logical operation spanning several transactions.

### Technical Lead Perspective
Define transaction boundaries per business operation, alert on long-running and idle-in-transaction sessions, set durability settings deliberately per data class, test crash and failover scenarios, and review any operation that spans multiple transactions or systems for compensation logic.

### Must Know
The four ACID properties with mechanisms (WAL for durability, undo/MVCC for atomicity); MVCC basics; commit/rollback; why transactions must be short.

### Should Know
Savepoints; `synchronous_commit` trade-off; bloat from long transactions; autocommit.

### Deep Dive
WAL and checkpoints; crash recovery (redo/undo); group commit; two-phase commit; transaction ID wraparound (PostgreSQL).

### Quick Revision Checklist
- [ ] Explain each ACID property and its mechanism
- [ ] Explain how WAL provides durability
- [ ] Explain why long transactions cause bloat
- [ ] State the effect of disabling synchronous commit

────────

## 8.6 Isolation Levels

### Concept
**Isolation levels** define how much concurrent transactions can observe of each other. Stronger isolation prevents more anomalies but costs concurrency (more blocking, or more aborted transactions that must be retried). The SQL standard names four levels, but engines implement them differently, so the names are not portable guarantees; the behaviour of *your* database is what matters.

### Core Concepts
- **Anomalies**: *dirty read*, *non-repeatable read*, *phantom read*, *lost update*, *write skew* (definitions in chapter 7, 7.8).
- **Levels**: `READ UNCOMMITTED`, `READ COMMITTED`, `REPEATABLE READ`, `SERIALIZABLE`.
- **Snapshot isolation (SI)**: each transaction reads from a consistent snapshot; conflicting concurrent writes to the same row are detected (first-updater-wins). SI prevents most anomalies but still allows write skew.
- **Serializable Snapshot Isolation (SSI)**: PostgreSQL's `SERIALIZABLE`; SI plus detection of dangerous read-write dependency patterns, aborting one transaction.
- **Lock-based serializability** (other engines): range/predicate/next-key locks that block rather than abort.
- **Defaults**: PostgreSQL `READ COMMITTED` (verified); MySQL InnoDB `REPEATABLE READ`; Oracle `READ COMMITTED`; SQL Server `READ COMMITTED` (the last three from engine documentation, not re-verified here).

### How It Works
Reproduced on PostgreSQL 16 with concurrent sessions:

| Scenario | READ COMMITTED | REPEATABLE READ | SERIALIZABLE |
|---|---|---|---|
| Re-read a row another transaction updated and committed | **new value** (non-repeatable read) | **old value** (snapshot) | old value |
| Count rows after another transaction inserted a matching row | changes | **unchanged** (no phantom in PostgreSQL's RR) | unchanged |
| Reading uncommitted data | not possible; `READ UNCOMMITTED` behaves as `READ COMMITTED` | not possible | not possible |
| Two concurrent read-then-write increments of one row | **lost update**: final value 1, expected 2 | second transaction **aborted**, SQLSTATE `40001` | aborted `40001` |
| Write skew (two on-call doctors each go off duty after checking that two are on duty) | not applicable here | **invariant broken**: 0 on duty | one transaction **aborted** `40001`; 1 on duty |
| Atomic `UPDATE n = n + 1` (20 concurrent) | correct (20) | correct | correct |

### Architecture / Internal Mechanics
```
READ COMMITTED : new snapshot per statement
REPEATABLE READ: one snapshot per transaction (taken at its first query); update of a row changed since the snapshot => serialization failure
SERIALIZABLE   : snapshot + tracking of read/write dependencies; abort when a dangerous structure appears
```
InnoDB's `REPEATABLE READ` combines a snapshot for plain reads with next-key and gap locks for locking reads and writes, so it blocks different things than PostgreSQL does and its phantom behaviour differs (from engine documentation, unverified here). Serialization failures and deadlocks are normal operating conditions of higher isolation: the application must retry the whole transaction.

### Practical Examples
```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;
SELECT count(*) FROM oncall WHERE on_duty;           -- reads
UPDATE oncall SET on_duty = false WHERE name = 'a';   -- may abort with 40001; caller retries
COMMIT;
```
First tools, in order: (1) atomic statements and constraints; (2) a version column or `SELECT ... FOR UPDATE` on the rows involved; (3) a higher isolation level for specific transactions, with retries.

### Trade-offs & Design Decisions
`READ COMMITTED` maximises concurrency and is adequate when each statement is atomic and invariants are enforced by constraints or locks. `REPEATABLE READ` gives consistent multi-statement reads (reports) but needs conflict handling. `SERIALIZABLE` simplifies reasoning about multi-row invariants at the cost of aborts and retry logic. Choose per transaction, and document the invariant each non-default level protects.

### Failure / Performance Considerations
Lost updates and write skew from read-modify-write logic at lower levels; unhandled `40001`/`40P01` errors reaching users; long-running snapshots at higher isolation causing bloat; assuming standard names mean identical behaviour across engines; high abort rates under contention; reporting transactions at `SERIALIZABLE` conflicting with writers unnecessarily (use `READ ONLY DEFERRABLE` where supported).

### Technical Lead Perspective
For each critical operation, state the invariant and the mechanism protecting it; standardise retry handling for serialization failures and deadlocks in the data-access layer; test concurrency against the production engine; avoid raising the global isolation level as a blanket fix.

### Must Know
The anomalies and levels; engine-specific behaviour (PostgreSQL results above); lost update and write skew; retry requirement.

### Should Know
Snapshot isolation vs serializable; MVCC; atomic SQL and locking reads as lighter tools; InnoDB differences.

### Deep Dive
SSI algorithm and predicate locks; gap and next-key locks; read-only deferrable transactions; isolation in distributed databases (external consistency, snapshot timestamps).

### Quick Revision Checklist
- [ ] Define the five anomalies and which level prevents each in PostgreSQL
- [ ] Reproduce a lost update and fix it three ways
- [ ] Explain write skew and the fix
- [ ] Explain why retries are mandatory at higher isolation

────────

## 8.7 Locks and Deadlocks

### Concept
Databases use **locks** to coordinate concurrent access to rows and tables. Locks give correctness but create waiting, and waiting creates two classic production problems: **lock contention** (queues behind a slow holder) and **deadlock** (a cycle of waiters).

### Core Concepts
- **Row-level locks**: acquired by writes (`UPDATE`, `DELETE`) and explicitly by `SELECT ... FOR UPDATE` / `FOR SHARE`; held until the transaction ends. Options: `NOWAIT` (fail immediately), `SKIP LOCKED` (skip locked rows), lock timeouts.
- **Table-level locks**: taken by DDL and some operations; modes range from weak (`ACCESS SHARE` taken by plain `SELECT`) to `ACCESS EXCLUSIVE` (taken by most `ALTER TABLE` forms), which conflicts with everything.
- **MVCC** means plain reads do not block writes and writes do not block plain reads, but they still take weak table locks that conflict with `ACCESS EXCLUSIVE`.
- **Deadlock**: transactions each hold a lock another needs. The engine detects the cycle and aborts one victim (PostgreSQL SQLSTATE `40P01`).
- **Lock queue**: lock requests are granted in order of arrival for conflicting modes, so a waiting strong lock also blocks later weak ones.

### How It Works
Observed on PostgreSQL 16:
- A transaction holding `FOR UPDATE` on a row: `FOR UPDATE NOWAIT` from another session failed immediately with `55P03`; `FOR UPDATE SKIP LOCKED` skipped it and returned the next row; plain `FOR UPDATE` with `lock_timeout = '300ms'` gave up after about 0.3 s with `55P03`.
- **Deadlock**: two transactions updating rows 1 and 2 in opposite order; one was aborted with `40P01` and the other committed.
- **DDL lock queue**: with a transaction holding a weak lock on a table after a `SELECT`, an `ALTER TABLE ... ADD COLUMN` waited for it; a *new* plain `SELECT` issued meanwhile was **blocked behind the waiting ALTER** (it timed out after 1 s with `55P03`), even though plain selects normally do not block. After the first transaction committed, the `ALTER` completed. One idle open transaction plus one migration can therefore stall all traffic to a table.

### Architecture / Internal Mechanics
```
Tx A holds row 1, wants row 2   |   Tx B holds row 2, wants row 1   => deadlock detected after deadlock_timeout; one aborted
Tx A (open, ACCESS SHARE) <- ALTER TABLE waits (ACCESS EXCLUSIVE) <- every later SELECT queues behind the ALTER
```
Deadlock detection runs after a short wait (PostgreSQL `deadlock_timeout`, default 1 second), not instantly. Lock information is visible in `pg_locks` and `pg_stat_activity`.

### Practical Examples
```sql
-- consistent ordering avoids deadlocks between transfers
UPDATE accounts SET balance = balance + :d WHERE id = LEAST(:a, :b) ...   -- always touch the lower id first

-- safe migration on a busy table: fail fast instead of queueing everyone
SET lock_timeout = '2s';
ALTER TABLE orders ADD COLUMN note text;     -- retry later if it times out

-- worker queue
SELECT id FROM jobs WHERE status = 'NEW' ORDER BY id FOR UPDATE SKIP LOCKED LIMIT 10;
```

### Trade-offs & Design Decisions
Pessimistic locks protect hot rows but serialise work; optimistic versions avoid locks but retry on conflict (chapter 7, 7.9). Lock timeouts convert indefinite waits into handleable errors but need retry logic. Coarser locks are simpler but reduce concurrency; fine-grained locks increase deadlock risk unless ordering is consistent.

### Failure / Performance Considerations
Long transactions and `idle in transaction` sessions holding locks; DDL queue stalls; deadlocks from inconsistent update order, unindexed foreign keys (more rows locked or scanned), or foreign-key checks on parent rows; hot-row contention on counters; lock waits exhausting application pools; missing `lock_timeout`/`statement_timeout`/`idle_in_transaction_session_timeout` settings; retry loops that retry non-idempotent work.

### Technical Lead Perspective
Set timeouts (`lock_timeout`, `statement_timeout`, `idle_in_transaction_session_timeout`) as defaults; require migrations to use lock timeouts and run in low-traffic windows or with online-DDL techniques; define lock-ordering conventions; monitor blocked sessions and deadlock counts; and build retry for deadlock victims.

### Must Know
Row vs table locks; deadlock definition, detection and prevention; `FOR UPDATE`, `NOWAIT`, `SKIP LOCKED`; lock timeouts; the DDL queue effect.

### Should Know
MVCC and read/write blocking; `pg_locks`/`pg_stat_activity`; lock ordering; foreign-key locking effects.

### Deep Dive
Lock modes and conflict matrix; advisory locks; gap/next-key locks (InnoDB); lock escalation (other engines); online schema change tools.

### Quick Revision Checklist
- [ ] Explain deadlock cause and prevention
- [ ] Explain why a migration can block plain reads
- [ ] Use `SKIP LOCKED` for a queue
- [ ] List the timeouts you would configure by default

────────

## 8.8 Partitioning

### Concept
**Partitioning** splits one large logical table into smaller physical pieces (partitions) inside a single database, using a partition key. It improves manageability (retention, maintenance) and can improve query performance through **partition pruning**, but it is not a substitute for indexing, and it is not sharding.

### Core Concepts
- **Methods**: range (dates, ids), list (regions, tenants), hash (even spread).
- **Partition key**: the column(s) deciding placement.
- **Pruning**: the planner skips partitions that cannot match the predicate.
- **Local indexes**: indexes are created per partition.
- **Constraints**: unique and primary-key constraints on a partitioned table must include the partition key in PostgreSQL.
- **Sub-partitioning**, default partitions, and attach/detach operations.
- **Partitioning vs sharding**: partitioning stays within one database server; sharding distributes data across servers with application or middleware routing (chapter 23).

### How It Works
Verified on PostgreSQL 16 with an events table partitioned by month (90,000 rows):
- A query with a date range inside February scanned **only the February partition**.
- A query not mentioning the partition key (`WHERE payload = 'p'`) scanned **all 3 partitions**.
- `ALTER TABLE ... ADD PRIMARY KEY (id)` was rejected (SQLSTATE `0A000`: a unique constraint on a partitioned table must include all partitioning columns); a primary key on `(id, ts)` was accepted.
- Retention: detaching and dropping a month's partition took about 4 ms, versus a row-by-row `DELETE` that would generate large write, WAL and vacuum work.

### Architecture / Internal Mechanics
```
ev (partitioned by ts)
 |- ev_2026_01  |- ev_2026_02  |- ev_2026_03        each is a real table with its own indexes
WHERE ts in Feb  => planner prunes to ev_2026_02
```
Pruning works at plan time for constants and at execution time for parameters in many cases. Too many partitions increase planning time and catalogue overhead.

### Practical Examples
```sql
CREATE TABLE events (
  id bigint, ts timestamptz NOT NULL, payload text,
  PRIMARY KEY (id, ts)                                 -- must include the partition key
) PARTITION BY RANGE (ts);
CREATE TABLE events_2026_11 PARTITION OF events FOR VALUES FROM ('2026-11-01') TO ('2026-12-01');

-- retention
ALTER TABLE events DETACH PARTITION events_2026_01;
DROP TABLE events_2026_01;
```
Automate creation of future partitions (extensions such as pg_partman or scheduled jobs) so inserts never fail for lack of a partition.

### Trade-offs & Design Decisions
Partitioning helps with very large, time-oriented or tenant-oriented tables: cheap retention, faster maintenance (vacuum, reindex per partition), smaller indexes, and pruned scans. It adds operational work and constraints (unique keys include the partition key; queries must filter on the key to benefit), and cross-partition queries can be slower. Do it for demonstrated need, usually in the tens or hundreds of millions of rows or when retention requires it; first try proper indexes, archiving and scaling up.

### Failure / Performance Considerations
Queries without the partition key scanning every partition; too many small partitions; missing future partition causing insert errors; unique-constraint design mistakes (global uniqueness not enforceable without the key); skewed partitions (hot partition); foreign keys to and from partitioned tables with limits that vary by version; migrating an existing table into partitions requiring careful, often online, procedures.

### Technical Lead Perspective
Require a stated access pattern and retention policy before partitioning; choose the key from the dominant filter (usually time or tenant); automate partition lifecycle with monitoring; test pruning with `EXPLAIN`; and distinguish partitioning from sharding in capacity discussions.

### Must Know
What partitioning is and its types; pruning; constraint rules; retention benefit; difference from sharding.

### Should Know
Local indexes; partition lifecycle automation; costs of too many partitions; hash partitioning for spread.

### Deep Dive
Runtime pruning; partition-wise joins and aggregates; sub-partitioning; online conversion of existing tables; foreign-key limits.

### Quick Revision Checklist
- [ ] Choose a partition key and type for a given workload
- [ ] Show how a query is pruned and one that is not
- [ ] Explain why the primary key must include the partition key
- [ ] Describe an automated retention process

────────

## 8.9 Replication

### Concept
**Replication** copies data from a primary database to one or more replicas to provide **high availability** (failover), **read scaling** and sometimes geographic locality or analytics offloading. The key trade-off is between **durability/consistency** and **latency/availability**, expressed as synchronous versus asynchronous replication.

### Core Concepts
- **Physical (streaming) replication**: ships the WAL (or binlog equivalent) so replicas are byte-for-byte copies; replicas are read-only (hot standby).
- **Logical replication**: replicates row changes by table; allows selective replication, version upgrades and heterogeneous consumers (change data capture).
- **Asynchronous**: the primary acknowledges commit without waiting for replicas; replicas lag; failover can lose the most recent commits.
- **Synchronous**: the primary waits for one or more replicas to confirm (flush or apply) before acknowledging; stronger durability, higher commit latency, and availability depends on the replicas.
- **Replication lag**: delay between commit on the primary and visibility on a replica.
- **Failover/promotion**, **split-brain** (two primaries), and **fencing**.
- **Read-your-writes** consistency when reading from replicas.

### How It Works
Reproduced with a PostgreSQL 16 primary and a streaming replica on the same machine:
- The primary reported the replica as `streaming` with `sync_state = async` (default asynchronous replication; `synchronous_standby_names` was empty).
- A row committed on the primary appeared on the replica shortly afterwards.
- A write on the replica was rejected with SQLSTATE `25006` (cannot execute INSERT in a read-only transaction).
- With replay on the replica paused, a row inserted on the primary was **not visible on the replica** (primary count 2, replica count 1): a stale read; after resuming replay the replica caught up (count 2).

### Architecture / Internal Mechanics
```
Primary --WAL stream--> Replica 1 (async) --> reads
        \--WAL stream--> Replica 2 (sync)  --> commit waits for its acknowledgement
Failover: promote a replica, redirect clients, fence the old primary
```
Lag arises from network delay, replay speed (long-running queries on replicas can delay replay or be cancelled by recovery conflicts), and large transactions. With asynchronous replication a failover promotes a replica that may be missing the last commits.

### Practical Examples
Read routing in an application: send writes and read-your-writes reads to the primary; send tolerant reads (reports, lists) to replicas. After a write, read from the primary for a short window or until the replica's replay position passes the write (using LSN/GTID tracking) to avoid showing users stale data. Monitoring: replication lag in seconds and bytes, replica state, WAL retention on the primary for lagging replicas.

### Trade-offs & Design Decisions
| Mode | Durability on failover | Commit latency | Availability coupling |
|---|---|---|---|
| Asynchronous | may lose recent commits | lowest | primary unaffected by replica loss |
| Synchronous (1 replica) | no loss of acknowledged commits if that replica survives | higher | writes stall if the sync replica is unavailable (unless quorum/fallback) |
| Quorum synchronous | tolerates loss of some replicas | moderate | needs a majority |
Replicas scale reads but not writes; one primary remains the write bottleneck. Managed services (cloud databases) provide failover automation, but you must still design for stale reads and failover pauses. Cross-region replication adds latency and a larger loss window.

### Failure / Performance Considerations
Stale reads and read-after-write anomalies; replica lag spiking during bulk changes or long queries on the replica; WAL accumulating on the primary for a lagging or dead replica (disk full); split-brain after failover without fencing; failover that promotes a lagging replica; clients with cached connections still writing to the old primary; schema migrations that break replication or lag it heavily; backups taken from replicas that lag.

### Technical Lead Perspective
Decide RPO/RTO per system (chapter 25), choose sync/async accordingly, and document stale-read behaviour in the product. Test failover regularly, including application reconnection. Monitor lag and WAL retention, define read-routing rules, and make sure migrations are replication-safe.

### Must Know
Purpose of replication; async vs sync trade-off; replication lag and stale reads; read-only replicas; failover and split-brain risk.

### Should Know
Physical vs logical replication; read-your-writes handling; quorum synchronous replication; monitoring lag and WAL retention.

### Deep Dive
WAL shipping mechanics and replication slots; recovery conflicts; consensus-based failover managers; multi-primary and conflict resolution; CDC from logical replication.

### Quick Revision Checklist
- [ ] Contrast async and sync replication with RPO consequences
- [ ] Describe a stale-read scenario and a mitigation
- [ ] Explain split-brain and fencing
- [ ] List what to monitor on a replicated setup

────────

## 8.10 Query Optimization

### Concept
Query optimisation is a disciplined loop: **find** the slow or expensive statement, **understand** its execution plan, **change** one thing (query, index, statistics, schema, access pattern) and **verify** the effect on realistic data. Most gains come from indexes, from removing needless work (round trips, rows, columns) and from fixing bad estimates.

### Core Concepts
- **Cost-based optimiser**: chooses a plan from estimated costs using table statistics (row counts, value distributions); bad estimates cause bad plans.
- **`EXPLAIN` and `EXPLAIN ANALYZE`**: estimated plan vs actual execution with timings (and `BUFFERS` for I/O); compare estimated and actual row counts.
- **Statistics maintenance**: `ANALYZE`/autovacuum keep statistics current.
- **Common plan nodes**: sequential scan, index scan, bitmap scan, index-only scan, nested loop/hash/merge join, sort, aggregate.
- **Where to look first**: slow-query log, `pg_stat_statements`, APM, application query counts.
- **Cache effects**: first run vs cached run differ; compare like with like.

### How It Works
Workflow: (1) identify the top statements by total time (frequency x duration); (2) run `EXPLAIN (ANALYZE, BUFFERS)` on production-like data; (3) look for large row-count mismatches, sequential scans on big tables with selective filters, sorts spilling to disk, nested loops over large outer sets, repeated subplans; (4) apply a fix; (5) re-measure; (6) record the baseline and add a regression check.

### Architecture / Internal Mechanics
Effects measured on PostgreSQL 16 (200,000-row tables, single node; relative, not benchmarks):

| Change | Before | After |
|---|---|---|
| Add index on a foreign-key filter column | sequential scan, about 10.5 ms | index lookup, about 0.05 ms |
| Replace `date_trunc('day', created_at) = ...` with an equivalent range predicate | about 95 ms (cannot use the index) | about 0.7 ms (index range scan) |
| Replace deep `OFFSET 150000` with keyset pagination and a matching index | about 82 ms | about 0.07 ms |
| Replace 500 per-key queries (N+1) with one grouped query | about 72 ms | about 14 ms on localhost; network latency widens the gap |
| Index prefix `LIKE` with an operator-class index (non-C collation) | sequential scan, 16 ms | index range scan, 2.5 ms |
| Covering index | index scan plus heap fetches | index-only scan, 0 heap fetches |
Other levers: select only needed columns, batch writes, avoid unnecessary sorting and `DISTINCT`, replace correlated subqueries with joins or `EXISTS`, update statistics, use partial and expression indexes, cache or precompute for hot read paths.

### Practical Examples
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id FROM orders WHERE (created_at, id) < (:lastCreated, :lastId)
ORDER BY created_at DESC, id DESC LIMIT 20;
-- Look for: Index Scan/Only Scan (no Sort node), actual rows close to estimates, low buffer reads
```
Regression guard: keep slow-query thresholds in alerts, assert statement counts for key endpoints, and store plans for critical queries in review.

### Trade-offs & Design Decisions
Index and rewrite first; denormalise, cache or add replicas only when the access pattern requires it. Query hints and forced plans are brittle and engine-specific; prefer fixing statistics and structure. Optimising for one query can harm others (write cost of an extra index); optimise the workload, not a single statement. Beware benchmarks on tiny or cached data.

### Failure / Performance Considerations
Optimising the wrong query (not the top consumer); tuning on development-sized data; plan changes after data growth or stale statistics; parameter-sensitive plans (a plan good for one value, bad for another); sorts and hashes spilling to disk when memory settings are too low; hidden application-side causes (N+1, large result sets); lock waits mistaken for slow queries; index additions that block writes without the online option.

### Technical Lead Perspective
Create a performance practice: dashboards of top queries, a slow-query review cadence, `EXPLAIN` evidence in pull requests, production-like test data, and ownership of query performance by the service team. Decide when to step outside the OLTP database (search index, warehouse, cache, read model).

### Must Know
The find-understand-change-verify loop; reading `EXPLAIN`; indexes and sargability; estimated vs actual rows; keyset vs offset; avoiding round trips.

### Should Know
Statistics and `ANALYZE`; plan node meanings; spill-to-disk indicators; parameter-sensitive plans; batching.

### Deep Dive
Planner cost model and cardinality estimation; extended statistics; join ordering; parallel query; plan stability and regression tooling.

### Quick Revision Checklist
- [ ] Describe the optimisation loop with specific tools
- [ ] Read a plan and spot a bad estimate or misused scan
- [ ] Rewrite a non-sargable predicate
- [ ] Choose between an index, a rewrite and a read model

────────

## References and Verification Notes

- **Reproduced on PostgreSQL 16.13 in the authoring sandbox** (single node, small synthetic tables, scripts run through Python `psycopg2`):
  - Constraint error codes `23505`, `23503`, `23514`, `23502`; multiple NULLs accepted in a `UNIQUE` column; no automatic index on foreign-key columns.
  - UUIDv4 primary key vs `bigserial` for 200,000 rows: index 8.6 MB vs 4.4 MB; insert time 0.88 s vs 0.39 s.
  - Index behaviours in 8.3 (leading-column use, no-leading-column sequential scan, `LIKE` with and without `text_pattern_ops`, leading wildcard, expression index, partial index sizes, covering index-only scan with 0 heap fetches).
  - Outer join `WHERE` vs `ON` (0 vs 1,000 rows); `NOT IN` with NULL returning 0 rows; forced join algorithms (nested loop about 137 ms, hash about 85 ms, merge about 89 ms).
  - MVCC: 30,000 dead tuples retained while a long `REPEATABLE READ` transaction was open, 0 after it ended and `VACUUM` ran.
  - Locking: `NOWAIT`/`SKIP LOCKED`/lock timeout (`55P03`), deadlock (`40P01`), DDL lock queue blocking a later plain `SELECT`.
  - Isolation behaviours in 8.6 (also in chapter 7, 7.8), including lost update, write skew and `40001` aborts.
  - Partition pruning, constraint rule (`0A000`), detach/drop retention (about 4 ms).
  - Streaming replication on a second local instance: `streaming`/`async`, read-only replica (`25006`), stale read with paused replay and catch-up after resume.
  - Defaults observed: `fsync = on`, `synchronous_commit = on`, `wal_level = replica`, `max_connections = 100`, default isolation `read committed`.
- **Not reproduced**: any behaviour of MySQL/InnoDB, Oracle or SQL Server (default isolation levels, InnoDB clustered storage, gap locks, FK auto-indexing, Oracle supported levels); logical replication; synchronous replication and failover tooling; `deadlock_timeout` default of 1 second (from documentation knowledge); UUIDv7 behaviour. The 'leftmost-prefix' discussion reflects what was observed in PostgreSQL, where a non-leading-only predicate led to a sequential scan.
- Timings are from a small single-node sandbox and show relative effects only; they are not benchmarks of any production system.
