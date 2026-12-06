# 9. SQL

Each topic below follows the agreed 12-part note structure on its own: Concept, Core Concepts, How It Works, Architecture / Internal Mechanics, Practical Examples, Trade-offs & Design Decisions, Failure / Performance Considerations, Technical Lead Perspective, Must Know, Should Know, Deep Dive, Quick Revision Checklist.

Topics: 9.1 SELECT, WHERE and ORDER BY · 9.2 JOIN · 9.3 GROUP BY, HAVING and Aggregation · 9.4 Subqueries · 9.5 CTEs · 9.6 Window Functions · 9.7 Ranking · 9.8 Pagination · 9.9 Query Optimization · 9.10 Execution Plans

Verification note: SQL behaviour in this chapter was reproduced on **PostgreSQL 16** (see References). Syntax shown is PostgreSQL-flavoured; where other engines differ, that is stated and marked unverified.

Sample data used in examples: `emp(id, name, dept, mgr, salary, hired)` with seven rows, one NULL salary and one NULL department; `orders(id, customer_id, status, created_at, total)`; `customers(id, country)`.

────────

## 9.1 SELECT, WHERE and ORDER BY

### Concept
SQL is **declarative**: a query describes the result, and the optimiser chooses how to compute it. Writing correct SQL therefore depends on knowing the **logical order of evaluation** (which is not the written order) and the **three-valued logic** around NULL.

### Core Concepts
- **Written order**: `SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY ... LIMIT`.
- **Logical order**: `FROM`/`JOIN` then `WHERE` then `GROUP BY` then `HAVING` then `SELECT` (including window functions) then `DISTINCT` then `ORDER BY` then `LIMIT/OFFSET`.
- **Three-valued logic**: a comparison involving NULL is *unknown*, not true or false; `WHERE` keeps only rows where the condition is true.
- **`IS NULL`/`IS NOT NULL`** test for NULL; `IS DISTINCT FROM` compares treating NULLs as equal.
- **`ORDER BY`**: without it, row order is not guaranteed. NULL placement is engine-specific (PostgreSQL sorts NULLs as the largest value: last in ascending, first in descending; `NULLS FIRST/LAST` overrides).
- **`LIMIT n`** (PostgreSQL/MySQL) or the standard `FETCH FIRST n ROWS ONLY`.

### How It Works
The logical order explains behaviour verified on PostgreSQL 16:
- `SELECT salary*2 AS dbl FROM emp WHERE dbl > 100` fails (`42703`, column does not exist) because `WHERE` runs before `SELECT` defines the alias, while `ORDER BY dbl` works because it runs after.
- `WHERE count(*) > 1` fails (`42803`): aggregates exist only after grouping, so use `HAVING`.
- `WHERE salary = NULL` matched **0** rows; `WHERE salary IS NULL` matched 1.
- Aggregates ignore NULLs: over 7 rows with one NULL salary, `count(*) = 7`, `count(salary) = 6`, `avg(salary) = 135.00` (average of six values).
- Ascending order put the NULL salary last; descending put it first.

### Architecture / Internal Mechanics
```
FROM/JOIN -> WHERE (row filter) -> GROUP BY -> HAVING (group filter) -> SELECT (expressions, windows) -> DISTINCT -> ORDER BY -> LIMIT
```
The optimiser may physically reorder work (push filters below joins, use indexes to avoid sorting) as long as the result equals the logical semantics. `SELECT *` prevents index-only plans and transfers unneeded data.

### Practical Examples
```sql
SELECT id, name, salary * 12 AS annual
FROM emp
WHERE dept = 'ENG' AND salary IS NOT NULL
ORDER BY annual DESC, id            -- alias allowed here; id breaks ties deterministically
LIMIT 10;

-- NULL-safe comparison
SELECT * FROM emp WHERE mgr IS DISTINCT FROM 1;   -- includes rows where mgr is NULL
```
Date ranges: use half-open intervals (`created_at >= '2026-01-01' AND created_at < '2026-02-01'`), which are index-friendly and avoid end-of-day errors.

### Trade-offs & Design Decisions
Select only the needed columns (less I/O, enables covering indexes) and name columns explicitly in application queries so schema changes do not alter results. Put NULL handling in the schema (`NOT NULL`, defaults) where the data model allows. Prefer `FETCH FIRST` for portability where supported; accept `LIMIT` where the engine is fixed.

### Failure / Performance Considerations
Comparing with `= NULL`; relying on implicit ordering; `ORDER BY` on a non-unique column producing unstable pages; functions on columns in `WHERE` preventing index use (9.9); `SELECT *` in production code; implicit type casts; time-zone mistakes with timestamps; case-sensitivity and collation differences between engines.

### Technical Lead Perspective
Set query standards: explicit columns, deterministic ordering with a tie-breaker, half-open time ranges, parameterised queries only (never string concatenation), and NULL-handling conventions in schema design. Review queries against the logical order when results look wrong.

### Must Know
Logical evaluation order; why aliases and aggregates behave as above; NULL three-valued logic and aggregate NULL handling; ordering is not guaranteed without `ORDER BY`.

### Should Know
`IS DISTINCT FROM`; NULL ordering rules; `LIMIT` vs `FETCH FIRST`; half-open ranges.

### Deep Dive
Three-valued logic in `CASE`, `IN` and `NOT IN`; collations and locale-aware ordering; type coercion rules; optimiser transformations that preserve logical semantics.

### Quick Revision Checklist
- [ ] Recite the logical order and use it to explain alias errors
- [ ] Explain `= NULL`, `IS NULL`, and `IS DISTINCT FROM`
- [ ] Predict `count(*)`, `count(col)` and `avg(col)` with NULLs
- [ ] Write deterministic ordering

────────

## 9.2 JOIN

### Concept
`JOIN` combines rows from tables on a condition. Chapter 8 (8.4) covers join semantics and algorithms; this topic covers the SQL constructs you write and the pitfalls in their use.

### Core Concepts
- **Syntax**: `INNER JOIN ... ON`, `LEFT/RIGHT/FULL [OUTER] JOIN`, `CROSS JOIN`, `JOIN ... USING (col)` (merges the shared column), `NATURAL JOIN` (avoid: implicit columns).
- **Self-join**: a table joined to itself (employee to manager).
- **Semi-join** (`EXISTS`, `IN`) keeps left rows with at least one match; **anti-join** (`NOT EXISTS`) keeps rows with none.
- **`LATERAL`**: a subquery on the right side that can reference columns from the left side, per row (top-N per group, set-returning functions).
- **Join conditions vs filters**: for outer joins, a filter on the nullable side belongs in `ON` to preserve unmatched rows.

### How It Works
Verified on PostgreSQL 16:
```sql
-- self join: employee and manager
SELECT e.name, m.name AS manager FROM emp e LEFT JOIN emp m ON m.id = e.mgr;
--  ('Ada', NULL), ('Bo', 'Ada'), ('Cy', 'Ada') ...

-- LATERAL: top 2 salaries per department
SELECT d.dept, x.name
FROM (SELECT DISTINCT dept FROM emp WHERE dept IS NOT NULL) d
CROSS JOIN LATERAL (
  SELECT name FROM emp e WHERE e.dept = d.dept ORDER BY salary DESC NULLS LAST LIMIT 2) x;
--  ('ENG','Ada'), ('ENG','Bo'), ('OPS','Di'), ('OPS','Ed')
```
Also verified (chapter 8): a left join with the nullable-side filter in `WHERE` returned 0 rows, with the filter in `ON` returned 1,000 rows; and `NOT IN` over a set containing NULL returned no rows.

### Architecture / Internal Mechanics
Logically, `FROM a JOIN b ON cond` forms the matching pairs; outer joins then add unmatched rows padded with NULLs; `WHERE` filters afterwards. `LATERAL` is evaluated as a correlated subquery per left row (often as a nested loop with an index on the correlated column).

### Practical Examples
```sql
-- customers with no orders (anti-join), NULL-safe
SELECT c.id FROM customers c WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);

-- count only PAID orders but keep all customers
SELECT c.id, COUNT(o.id) FROM customers c LEFT JOIN orders o ON o.customer_id = c.id AND o.status = 'PAID' GROUP BY c.id;

-- aggregate the many-side before joining to avoid inflated sums
SELECT c.id, COALESCE(s.total, 0) FROM customers c
LEFT JOIN (SELECT customer_id, SUM(total) AS total FROM orders GROUP BY customer_id) s ON s.customer_id = c.id;
```

### Trade-offs & Design Decisions
Prefer explicit `ON` conditions over `NATURAL JOIN`. Use `EXISTS` for presence tests (clear intent, NULL-safe for the anti case). Use `LATERAL` for per-group top-N when an index supports it; window functions (9.6) are an alternative that scans more rows. Avoid wide joins in ORM-generated queries (chapter 7).

### Failure / Performance Considerations
Accidental cross joins (missing `ON`); duplicate rows from joining on non-unique keys; filter placement turning outer joins into inner joins; joining on unindexed or differently typed columns; aggregating after a one-to-many join; `NOT IN` with nullable columns; `SELECT DISTINCT` used to hide duplicate-producing joins.

### Technical Lead Perspective
Review joins for key uniqueness, cardinality, filter placement and indexes; ban `NATURAL JOIN`; ask for row-count sanity checks on new reports; use `EXPLAIN` for joins on large tables.

### Must Know
Join types and syntax; self-joins; `EXISTS`/`NOT EXISTS`; `ON` vs `WHERE` for outer joins.

### Should Know
`USING`; `LATERAL`; aggregate-before-join; join cardinality.

### Deep Dive
Join elimination; lateral join plans; join order and statistics; set-returning functions in `FROM`.

### Quick Revision Checklist
- [ ] Write a self-join and an anti-join
- [ ] Place filters correctly in an outer join
- [ ] Write a top-N-per-group with `LATERAL`
- [ ] Avoid aggregate inflation from one-to-many joins

────────

## 9.3 GROUP BY, HAVING and Aggregation

### Concept
Aggregation reduces many rows to summary values. `GROUP BY` defines the groups; aggregate functions compute per group; `HAVING` filters groups after aggregation.

### Core Concepts
- **Aggregates**: `COUNT(*)`, `COUNT(col)` (non-NULL), `COUNT(DISTINCT col)`, `SUM`, `AVG`, `MIN`, `MAX`, `STRING_AGG`/`GROUP_CONCAT`, `ARRAY_AGG`, `BOOL_AND/OR`.
- **Grouping rule**: every non-aggregated selected column must appear in `GROUP BY` (or be functionally dependent on the grouped primary key in PostgreSQL). Verified: selecting `name` while grouping by `dept` failed with `42803`.
- **`HAVING`** filters groups; **`WHERE`** filters rows before grouping.
- **NULL grouping**: all NULLs form one group (verified: `('ENG',3), ('OPS',3), (NULL,1)`); aggregates ignore NULL inputs.
- **Conditional aggregation**: `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` or `COUNT(*) FILTER (WHERE ...)` (PostgreSQL; equals the `CASE` form, verified: both gave 3).
- **Grouping sets**: `GROUPING SETS`, `ROLLUP`, `CUBE` for subtotals.

### How It Works
```sql
SELECT dept, COUNT(*) AS n, SUM(salary) AS payroll
FROM emp
WHERE salary IS NOT NULL            -- row filter first
GROUP BY dept
HAVING SUM(salary) > 300            -- group filter after aggregation
ORDER BY dept;
-- verified result: ('ENG', 3, 500) only; OPS summed to 220 and was filtered out
```
The database forms groups (by hashing or sorting on the grouping key), computes each aggregate, then applies `HAVING`.

### Architecture / Internal Mechanics
Plan nodes: `HashAggregate` (hash table of groups; needs memory proportional to group count), `GroupAggregate` (requires sorted input; can stream, and can use an index order), and `Partial/Finalize` aggregates in parallel plans. `COUNT(*)` in PostgreSQL must scan visible rows (MVCC); on a 200,000-row table it used an index-only scan of about 20 ms, so it is O(n), not instantaneous; engines differ (some keep row counts for certain tables).

### Practical Examples
```sql
-- pivot with conditional aggregation in one pass
SELECT customer_id,
       COUNT(*) FILTER (WHERE status = 'PAID')      AS paid,
       COUNT(*) FILTER (WHERE status = 'CANCELLED') AS cancelled,
       SUM(total) FILTER (WHERE status = 'PAID')    AS revenue
FROM orders
GROUP BY customer_id;

-- subtotals
SELECT dept, status, COUNT(*) FROM orders_by_dept GROUP BY ROLLUP (dept, status);
```

### Trade-offs & Design Decisions
Aggregating in the database moves less data than fetching rows. Pre-aggregation (summary tables, materialised views) speeds repeated reports at the cost of freshness. `COUNT(DISTINCT)` is costly on large sets (sort or hash); approximate counts (HyperLogLog) may suffice. Put filters in `WHERE` rather than `HAVING` whenever they do not depend on aggregates (less data to group).

### Failure / Performance Considerations
`HAVING` used for row filters (processing too many rows); NULL surprises (`AVG` over NULLs, `COUNT(col)` vs `COUNT(*)`); aggregation after joins duplicating rows; large `HashAggregate` spilling to disk; `COUNT(*)` used for existence checks (use `EXISTS`); grouping by high-cardinality keys producing huge result sets.

### Technical Lead Perspective
Review aggregate queries for correct filter placement and NULL semantics; provide summary/read-model strategies for heavy reporting and push reports to replicas or a warehouse; establish definitions for business metrics once and reuse them.

### Must Know
Grouping rule; `WHERE` vs `HAVING`; aggregate NULL behaviour; conditional aggregation; `COUNT` variants.

### Should Know
`ROLLUP`/`CUBE`; `HashAggregate` vs `GroupAggregate`; `COUNT(*)` cost; `FILTER`.

### Deep Dive
Parallel aggregation; grouping sets internals; approximate aggregates; materialised-view refresh strategies.

### Quick Revision Checklist
- [ ] Explain `WHERE` vs `HAVING` with an example
- [ ] Predict aggregate results with NULLs
- [ ] Write a conditional-aggregation pivot
- [ ] Choose `EXISTS` over `COUNT(*)` for presence checks

────────

## 9.4 Subqueries

### Concept
A **subquery** is a query nested inside another. It can supply a single value (scalar), a list of values, a set of rows, or a correlated check. Subqueries make complex logic composable but are a frequent source of both correctness and performance problems.

### Core Concepts
- **Scalar subquery**: must return at most one row and one column. Verified: a scalar subquery returning several rows raised `21000` ("more than one row returned by a subquery used as an expression").
- **Row/table subquery** in `FROM` (derived table) or `IN`/`ANY`/`ALL`.
- **Correlated subquery**: references the outer query; logically evaluated per outer row (verified example: employees earning above their department's average returned Ada and Di).
- **`EXISTS`/`NOT EXISTS`**: semi/anti-join tests; stop at the first match.
- **`IN` vs `EXISTS`**: equivalent for non-NULL data; `NOT IN` differs when the subquery can return NULL.
- **Subquery in `SELECT`** list (scalar, per row) and in `WHERE`.

### How It Works
```sql
SELECT name FROM emp e
WHERE salary > (SELECT AVG(salary) FROM emp x WHERE x.dept = e.dept);   -- correlated
```
Modern planners often **decorrelate** such queries into joins or aggregations; when they cannot, a correlated subquery effectively re-runs per outer row (a nested loop), which is fast only with an index on the correlated column.

### Architecture / Internal Mechanics
Observed on PostgreSQL 16: `EXISTS (SELECT 1 FROM orders ...)` and `id IN (SELECT customer_id FROM orders ...)` both produced the same plan, a `Nested Loop Semi Join` with an index-only scan on the inner side. (The two timings measured in one run differed, but the plans were identical; the difference was caching on the first run, so timings from single cold executions should not be compared.)

### Practical Examples
```sql
-- derived table: top customers with their latest order date
SELECT c.id, t.last_order
FROM customers c
JOIN (SELECT customer_id, MAX(created_at) AS last_order FROM orders GROUP BY customer_id) t ON t.customer_id = c.id;

-- NULL-safe anti-join
SELECT id FROM customers c WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
```
Rewrite a per-row scalar subquery in `SELECT` as a join to a pre-aggregated derived table when it is slow.

### Trade-offs & Design Decisions
Subqueries read naturally for "has/has not" tests (`EXISTS`) and derived tables; joins and window functions often express the same logic with better plans. CTEs (9.5) name intermediate steps for readability. Prefer the formulation that is clearest, then verify the plan.

### Failure / Performance Considerations
Scalar subqueries returning multiple rows; `NOT IN` with NULLs returning nothing; correlated subqueries without an index on the correlation column; subqueries in the select list executing per row; deeply nested queries that are hard to read and optimise; assuming `IN` and `EXISTS` always perform differently (modern optimisers usually treat them alike).

### Technical Lead Perspective
Prefer `EXISTS`/`NOT EXISTS`, forbid `NOT IN` on nullable columns, and require plan review for correlated subqueries on large tables. Encourage restructuring complex nested queries into named steps.

### Must Know
Scalar, derived-table, `IN`, `EXISTS`, correlated subqueries; `NOT IN` NULL trap.

### Should Know
Decorrelation; `ANY/ALL`; per-row subquery cost; rewriting to joins.

### Deep Dive
Subquery flattening and pull-up; semi/anti join planning; lateral subqueries; optimiser limitations in other engines.

### Quick Revision Checklist
- [ ] Identify each subquery type in a sample query
- [ ] Rewrite a correlated subquery as a join
- [ ] Explain the `NOT IN` NULL trap
- [ ] Explain why timings of single cold runs mislead

────────

## 9.5 CTEs

### Concept
A **Common Table Expression** (`WITH` clause) names an intermediate result for use later in the same statement. CTEs improve readability, allow reuse within a statement, and (as **recursive CTEs**) enable hierarchy and graph traversal in SQL.

### Core Concepts
- **Non-recursive CTE**: `WITH name AS (query) SELECT ... FROM name`.
- **Recursive CTE**: an anchor query `UNION ALL` a recursive term referencing the CTE; iterates until no new rows.
- **Materialisation**: PostgreSQL 12 and later **inlines** a non-recursive, side-effect-free CTE that is referenced once (planned as part of the main query); `MATERIALIZED` forces it to be computed once and stored, `NOT MATERIALIZED` forces inlining. Older versions and other engines may always materialise.
- **Data-modifying CTEs** (PostgreSQL): `WITH ins AS (INSERT ... RETURNING ...)`.
- **Cycle handling**: `CYCLE` clause (PostgreSQL 14+) or manual path tracking.

### How It Works
Verified on PostgreSQL 16:
```sql
WITH RECURSIVE t AS (
  SELECT id, mgr, 1 AS depth FROM emp WHERE mgr IS NULL           -- anchor
  UNION ALL
  SELECT e.id, e.mgr, t.depth + 1 FROM emp e JOIN t ON e.mgr = t.id -- recursive step
)
SELECT id, depth FROM t ORDER BY id;
-- (1,1) (2,2) (3,2) (4,2) (5,3) (6,3) (7,3)
```
A recursive traversal over a graph containing a cycle (rows 1 to 2 and 2 to 1) **did not terminate** and was stopped by a statement timeout (`57014`); adding a `CYCLE a SET is_cycle USING path` clause stopped the recursion and marked the repeated row (`is_cycle = true`).

Inlining vs materialising: for `WITH s AS (SELECT customer_id, count(*) ... GROUP BY customer_id) SELECT * FROM s WHERE customer_id = 5`, the default plan had **no CTE node** and applied the filter inside the aggregation (an index-only scan for customer 5), whereas `AS MATERIALIZED` computed the full aggregation (1,000 groups) and then scanned the CTE result. The structure is what matters here; the individual timings in that run were affected by caching.

### Architecture / Internal Mechanics
A recursive CTE executes a working table: the anchor seeds it; each iteration joins the previous iteration's new rows to the recursive term and appends results; `UNION` (without `ALL`) would also remove duplicates, which can itself stop some cycles. Materialised CTE results live in memory or temporary storage and have no indexes or statistics of their own.

### Practical Examples
```sql
WITH recent AS (
  SELECT customer_id, SUM(total) AS spend FROM orders WHERE created_at >= now() - interval '30 days' GROUP BY customer_id
), ranked AS (
  SELECT customer_id, spend, RANK() OVER (ORDER BY spend DESC) AS rk FROM recent
)
SELECT * FROM ranked WHERE rk <= 10;
```
Hierarchies: bill of materials, organisation charts, category trees; paths via `ARRAY[id]` accumulation.

### Trade-offs & Design Decisions
CTEs make long queries readable, but forcing materialisation can block predicate pushdown and be slower; letting the planner inline is usually better, and engines differ, so check your version. Recursive CTEs are powerful but can run long; add depth limits or cycle detection. For very deep or frequent hierarchy queries consider closure tables, materialised paths or a graph store.

### Failure / Performance Considerations
Infinite recursion on cyclic data; materialised CTEs preventing index use; large intermediate results held in memory or spilled; assuming CTEs are always inlined (or never); referencing an expensive CTE several times (PostgreSQL materialises a CTE referenced more than once by default, while other engines may inline and recompute it; check your engine); data-modifying CTE ordering surprises.

### Technical Lead Perspective
Use CTEs for clarity; verify the plan on the production engine and version; require cycle and depth guards on recursive queries; avoid CTEs as optimisation fences unless deliberate and commented.

### Must Know
CTE syntax and purpose; recursive CTE anatomy; cycle risk and protection; materialisation behaviour is engine- and version-specific.

### Should Know
`MATERIALIZED`/`NOT MATERIALIZED`; data-modifying CTEs; alternatives for hierarchies.

### Deep Dive
Working-table algorithm; search order (`SEARCH BREADTH/DEPTH FIRST`); closure tables and nested sets; recursive query limits in other engines.

### Quick Revision Checklist
- [ ] Write a recursive CTE for an org chart
- [ ] Prevent an infinite recursion
- [ ] Explain inlining vs materialisation and its performance effect
- [ ] Choose between a CTE, subquery and view

────────

## 9.6 Window Functions

### Concept
**Window functions** compute a value for each row using a set of related rows (its *window*) **without collapsing rows** the way `GROUP BY` does. They enable running totals, moving averages, previous/next-row comparisons, ranking and per-group calculations in a single pass.

### Core Concepts
- **Syntax**: `function(...) OVER (PARTITION BY ... ORDER BY ... frame)`; a named window can be reused (`WINDOW w AS (...)`).
- **Aggregate windows**: `SUM`, `AVG`, `COUNT`, `MIN`, `MAX` over a window.
- **Navigation**: `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`, `NTH_VALUE`.
- **Frames**: `ROWS` (physical row offsets) vs `RANGE` (peer rows with equal ordering values) vs `GROUPS`; boundaries `UNBOUNDED PRECEDING`, `n PRECEDING`, `CURRENT ROW`, `n FOLLOWING`, `UNBOUNDED FOLLOWING`.
- **Default frame**: with `ORDER BY`, `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`; without `ORDER BY`, the whole partition.
- **Evaluation point**: after `WHERE`, `GROUP BY` and `HAVING`; so window functions cannot appear in `WHERE` (verified: `42P20`).

### How It Works
Verified on PostgreSQL 16 (ENG department: Ada 200, Bo 150, Cy 150):
- `LAG`/`LEAD`: for Ada, Bo, Cy ordered by id, `lag(salary)` gave NULL, 200, 150 and `lead(salary)` gave 150, 150, 120.
- **Running total with the default frame** over `ORDER BY salary`: Bo 150 and Cy 150 both showed **300** (peers with equal ordering values share the same running value), Ada 500. With an explicit `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` and a unique ordering (`salary, id`), the totals became 150, 300, 500.
- **`LAST_VALUE`** with the default frame returned the *current row's* value (Ada, Bo, Cy), because the frame ends at the current row; with `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` it returned Cy for every row.

### Architecture / Internal Mechanics
The executor sorts rows by partition and order keys (or uses an index providing that order) and computes functions over the frame (`WindowAgg` node), possibly with incremental algorithms for running frames. Each distinct partition/order specification needs its own sort unless it is compatible with another.

### Practical Examples
```sql
-- running total and percentage of department payroll
SELECT name, dept, salary,
       SUM(salary) OVER (PARTITION BY dept ORDER BY hired ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running,
       salary * 100.0 / SUM(salary) OVER (PARTITION BY dept) AS pct_of_dept
FROM emp WHERE salary IS NOT NULL;

-- month-over-month change
SELECT month, revenue, revenue - LAG(revenue) OVER (ORDER BY month) AS delta
FROM (SELECT date_trunc('month', created_at) AS month, SUM(total) AS revenue FROM orders GROUP BY 1) m;
```
Filtering on a window result requires a subquery or CTE because of the evaluation order.

### Trade-offs & Design Decisions
Window functions replace self-joins and correlated subqueries for ranking and running calculations, usually clearer and faster. They require sorting, so wide partitions or many distinct windows cost memory and time. Prefer `ROWS` frames for deterministic running totals; use `RANGE` only when peer semantics are intended.

### Failure / Performance Considerations
The default-frame surprises (`LAST_VALUE`, ties in running totals); non-deterministic results when the `ORDER BY` has ties; large partitions spilling sorts to disk; trying to use window functions in `WHERE`/`HAVING`; many windows with different orderings causing repeated sorts; NULL ordering within windows.

### Technical Lead Perspective
Review window queries for explicit frames and deterministic ordering, provide shared patterns for common analytics, and check plans for sort spill on large partitions.

### Must Know
`OVER (PARTITION BY ... ORDER BY ...)`; difference from `GROUP BY`; `LAG/LEAD`; running totals; evaluation order.

### Should Know
Frame types and defaults; `ROWS` vs `RANGE`; named windows; `FIRST_VALUE/LAST_VALUE` pitfalls.

### Deep Dive
`GROUPS` frames and exclusion; window sort sharing; incremental window aggregation; engine-specific limits.

### Quick Revision Checklist
- [ ] Explain why a default-frame `LAST_VALUE` returns the current row
- [ ] Write a running total with an explicit frame
- [ ] Explain why a window function cannot be in `WHERE`
- [ ] Compute a period-over-period delta with `LAG`

────────

## 9.7 Ranking

### Concept
**Ranking** assigns positions to rows within an ordered set or partition, to answer "top N", "latest per group", "second highest" and de-duplication questions. SQL provides several ranking functions whose behaviour differs on ties.

### Core Concepts
- **`ROW_NUMBER()`**: unique sequence 1..n; ties broken arbitrarily unless the order is deterministic.
- **`RANK()`**: ties share a rank, and following ranks skip (1, 2, 2, 4).
- **`DENSE_RANK()`**: ties share a rank without gaps (1, 2, 2, 3).
- **`NTILE(n)`**: splits ordered rows into *n* buckets; **`PERCENT_RANK`**, **`CUME_DIST`** for relative position.
- **Top-N per group** patterns: ranking in a subquery, `LATERAL ... LIMIT`, or PostgreSQL's `DISTINCT ON`.

### How It Works
Verified on PostgreSQL 16 (ENG ordered by salary descending: 200, 150, 150):

| name | salary | ROW_NUMBER | RANK | DENSE_RANK |
|---|---|---|---|---|
| Ada | 200 | 1 | 1 | 1 |
| Bo | 150 | 2 | 2 | 2 |
| Cy | 150 | 3 | 2 | 2 |

Rank values are computed after `WHERE`/`GROUP BY` and must be filtered in an outer query.

### Architecture / Internal Mechanics
Ranking functions are window functions (9.6): the input is sorted by partition and order columns, and the rank counter advances per row or per peer group. A top-N per group via `ROW_NUMBER` ranks *all* rows per group before filtering, whereas `LATERAL ... ORDER BY ... LIMIT n` with a suitable index reads only the top *n* per group.

### Practical Examples
```sql
-- latest order per customer (deterministic: tie-break by id)
SELECT * FROM (
  SELECT o.*, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at DESC, id DESC) AS rn
  FROM orders o) t
WHERE rn = 1;

-- top 3 products per category, keeping ties
SELECT * FROM (
  SELECT category, product, revenue, DENSE_RANK() OVER (PARTITION BY category ORDER BY revenue DESC) AS r
  FROM product_revenue) t
WHERE r <= 3;

-- PostgreSQL shortcut (verified: same result as ROW_NUMBER = 1 on the sample)
SELECT DISTINCT ON (dept) dept, name FROM emp WHERE dept IS NOT NULL ORDER BY dept, salary DESC NULLS LAST, id;

-- remove duplicates keeping the earliest row
DELETE FROM users u USING (
  SELECT id, ROW_NUMBER() OVER (PARTITION BY lower(email) ORDER BY created_at, id) rn FROM users) d
WHERE u.id = d.id AND d.rn > 1;
```
The "second highest salary" question: `DENSE_RANK() = 2` (handles ties) versus `OFFSET 1 LIMIT 1` after `DISTINCT`.

### Trade-offs & Design Decisions
Choose by tie semantics: `ROW_NUMBER` for exactly one row per group, `RANK`/`DENSE_RANK` to keep ties. `DISTINCT ON` is concise but PostgreSQL-specific. `LATERAL` with an index scales better for small *n* over many groups; `ROW_NUMBER` is portable and clear.

### Failure / Performance Considerations
Non-deterministic `ROW_NUMBER` when the order has ties (different results across runs); using `RANK` when gap-free ranks are needed; ranking entire large tables to keep one row per group; NULLs sorting unexpectedly (use `NULLS LAST`); forgetting that the filter must wrap the ranking query.

### Technical Lead Perspective
Require deterministic tie-breakers in ranking queries, document tie semantics in business rules, and choose between `ROW_NUMBER`, `LATERAL` and `DISTINCT ON` based on portability and data volume.

### Must Know
`ROW_NUMBER` vs `RANK` vs `DENSE_RANK`; top-N and latest-per-group patterns; deterministic tie-breaking.

### Should Know
`NTILE`; `DISTINCT ON`; `LATERAL` alternative; de-duplication pattern.

### Deep Dive
Index support for ranking (partition+order index); percent rank and distribution functions; ranking at scale and approximate top-K.

### Quick Revision Checklist
- [ ] Fill in the three ranking columns for a tied set
- [ ] Write latest-per-group and top-N-per-group queries
- [ ] Solve "second highest" correctly with ties
- [ ] Remove duplicates keeping one row

────────

## 9.8 Pagination

### Concept
Returning an entire result set is rarely acceptable. **Pagination** returns results in pages with a stable order. The method chosen affects performance, consistency under concurrent writes and API design (chapter 6, 6.6 covers the API side).

### Core Concepts
- **Offset pagination**: `LIMIT n OFFSET m` (or standard `OFFSET m ROWS FETCH FIRST n ROWS ONLY`; SQL Server uses `OFFSET/FETCH`).
- **Keyset (seek) pagination**: continue after the last seen sort key using a row-value comparison: `WHERE (created_at, id) < (:last_created, :last_id) ORDER BY created_at DESC, id DESC LIMIT n`.
- **Deterministic order**: the `ORDER BY` must be total (add a unique tie-breaker such as the id).
- **Total counts**: a separate `COUNT(*)` query, costly on large tables.

### How It Works
Reproduced with SQLite and PostgreSQL:
- After two new rows were inserted at the head of the ordering between page requests, offset page 2 **repeated two items from page 1**, while keyset page 2 had **no duplicates**.
- **Cost**: on a 200,000-row table in PostgreSQL, `OFFSET 150000 LIMIT 20` took about 82 ms (the database reads and discards 150,000 index entries), while the equivalent keyset query with an index on `(created_at DESC, id DESC)` took about 0.07 ms using an index scan with no sort.

### Architecture / Internal Mechanics
```
OFFSET m : walk the ordered rows, skip m, return n        -> cost grows with m
Keyset   : seek directly to the last seen key, read n     -> cost independent of depth (needs a matching index)
```
The matching index must have the same columns and directions as the `ORDER BY` for the seek and ordering to be satisfied without a sort. Row-value comparison `(a, b) < (x, y)` is standard SQL and used here on PostgreSQL; support and optimisation vary by engine (MySQL accepts row constructors, but its optimiser handling is weaker than a spelled-out `a < x OR (a = x AND b < y)` form, from documentation knowledge, not verified here).

### Practical Examples
```sql
-- page 1
SELECT id, created_at FROM orders ORDER BY created_at DESC, id DESC LIMIT 20;
-- next page: values taken from the last row of the previous page
SELECT id, created_at FROM orders
WHERE (created_at, id) < ('2026-10-22 10:00:00+00', 98765)
ORDER BY created_at DESC, id DESC LIMIT 20;
```
Return an opaque cursor (encoded last keys); for numbered pages or "jump to page 50" use offset with a capped depth, or search.

### Trade-offs & Design Decisions
Offset: simple, random access, but slow when deep and unstable under writes. Keyset: fast and stable, but forward/backward only, requires a unique ordering and a supporting index, and complicates arbitrary sorting. Skip the total count unless needed (return `hasNext` instead), or cache an approximate count.

### Failure / Performance Considerations
Deep offsets scanning huge ranges; non-unique ordering producing duplicates or skipped rows; missing index causing a sort per page; unbounded page size; counting on every request; keyset with nullable sort columns needing explicit null handling; sorting by user-chosen columns without indexes.

### Technical Lead Perspective
Set API/data-access rules: capped page size, mandatory tie-breaker, keyset for large or growing lists and exports, offset only for small bounded sets, and an index review for every paginated query.

### Must Know
Offset vs keyset mechanics, cost and consistency; deterministic ordering; index requirement for keyset.

### Should Know
Row-value comparison; cursor design; avoiding total counts; standard `FETCH FIRST` syntax.

### Deep Dive
Bidirectional keyset paging; handling NULLs in cursors; consistent snapshots across pages; search-engine pagination limits.

### Quick Revision Checklist
- [ ] Explain why offset can repeat or skip rows
- [ ] Write a keyset query and its index
- [ ] Choose a tie-breaker and handle NULLs
- [ ] Decide when to show a total count

────────

## 9.9 Query Optimization

### Concept
Optimising SQL means reducing the work the database does for a required result: fewer rows read, fewer round trips, no unnecessary sorting, and a plan the index structure can serve. It is evidence-driven: measure, read the plan, change one thing, measure again. (Chapter 8, 8.10 covers the operational workflow and index design; this topic covers query-level techniques.)

### Core Concepts
- **Sargable predicates** (search-argument-able): conditions an index can use. Wrapping the column in a function (`date_trunc('day', created_at) = ...`) or an implicit cast defeats the index; rewrite as a range on the bare column.
- **Select only needed columns**; avoid `SELECT *` (enables index-only scans, reduces transfer).
- **Avoid N+1** and per-row queries; batch with `IN`, joins or grouped queries.
- **Push filtering into the database**; return aggregates, not raw rows.
- **Avoid unnecessary work**: needless `ORDER BY`, `DISTINCT`, `UNION` (vs `UNION ALL`), `COUNT(*)` for existence checks (use `EXISTS`).
- **Statistics**: accurate cardinality estimates drive good plans (9.10).
- **Set-based over row-by-row**; bulk operations (`INSERT ... SELECT`, multi-row `INSERT`, `COPY`, `INSERT ... ON CONFLICT`).

### How It Works
Verified on PostgreSQL 16 (200,000-row tables; relative effects, not benchmarks):

| Technique | Observation |
|---|---|
| Sargable rewrite of `date_trunc('day', created_at) = ...` into a range | about 95 ms (table scan) down to about 0.7 ms (index range scan) |
| Index the filtered foreign-key column | sequential scan about 10.5 ms down to about 0.05 ms |
| Keyset instead of deep offset | about 82 ms down to about 0.07 ms |
| One grouped query instead of 500 per-key queries | about 72 ms of round trips down to about 14 ms on localhost |
| `OR` across two **separately indexed** columns | **`BitmapOr` of two bitmap index scans** (0.27 ms) in PostgreSQL; `OR` is *not* inherently index-hostile there, but it fails when one side is not indexable or not sargable (other engines may differ) |
| `EXISTS` vs `IN (subquery)` | identical `Nested Loop Semi Join` plans; no reason to prefer one for speed |
| `COUNT(*)` | O(n): about 20 ms for 200,000 rows even via an index-only scan (MVCC must check visibility) |

### Architecture / Internal Mechanics
The optimiser transforms your query (flattening subqueries, pushing predicates, choosing join order) but cannot undo constructs that hide information, such as functions on columns, type mismatches or opaque expressions. Anything that makes the planner's estimates wrong (stale statistics, correlated columns, parameter-sensitive data skew) can make it choose a poor plan even for a well-written query.

### Practical Examples
```sql
-- before: not sargable
WHERE date_trunc('day', created_at) = date_trunc('day', now())
-- after: sargable half-open range
WHERE created_at >= date_trunc('day', now()) AND created_at < date_trunc('day', now()) + interval '1 day'

-- before: counting to test existence
SELECT COUNT(*) > 0 FROM orders WHERE customer_id = :id;
-- after
SELECT EXISTS (SELECT 1 FROM orders WHERE customer_id = :id);

-- before: UNION removes duplicates (sort/hash cost)
SELECT id FROM a UNION SELECT id FROM b;
-- after, when duplicates are impossible or acceptable
SELECT id FROM a UNION ALL SELECT id FROM b;
```
Bulk write: `INSERT ... ON CONFLICT DO UPDATE` for upserts; batch multi-row inserts; avoid per-row round trips.

### Trade-offs & Design Decisions
Rewriting for performance should not sacrifice clarity without evidence. Indexes help reads but cost writes (chapter 8, 8.3). Caching and denormalised read models remove load but add staleness. Query hints and forced plans are brittle; prefer fixing statistics, structure and predicates. Optimise the heaviest statements by total time (frequency times duration), not the most visible.

### Failure / Performance Considerations
Tuning on tiny or fully cached data; comparing single cold timings; function-wrapped columns; implicit casts and collation mismatches; `OR` conditions where one side is unindexed; `DISTINCT` hiding join duplication; large `IN` lists; correlated subqueries per row; unbounded results; leading-wildcard `LIKE`; plan changes after data growth.

### Technical Lead Perspective
Insist on plan evidence for changes, production-like data volumes and repeated measurements (warm and cold). Maintain a shortlist of banned patterns (`SELECT *` in services, `NOT IN` on nullable columns, functions on indexed columns), review the top-N statements regularly, and treat performance regressions as defects with owners.

### Must Know
Sargability; select-only-needed-columns; avoiding N+1 and row-by-row work; `EXISTS` for existence; `UNION ALL`; keyset pagination; measure with plans.

### Should Know
`OR` behaviour in your engine; `COUNT(*)` cost; bulk-write techniques; statistics dependence.

### Deep Dive
Cardinality estimation and extended statistics; parameter sniffing and generic vs custom plans; partition-wise operations; materialised views and incremental refresh.

### Quick Revision Checklist
- [ ] Rewrite five non-sargable predicates
- [ ] Replace an N+1 loop with one set-based query
- [ ] Explain why timings from single cold runs mislead
- [ ] Explain the PostgreSQL `OR` behaviour and its limits

────────

## 9.10 Execution Plans

### Concept
An **execution plan** is the tree of operations the database will run (or ran) for a query. Reading plans is the core diagnostic skill for SQL performance: it shows which indexes were used, how tables were joined, where time went, and whether the planner's estimates matched reality.

### Core Concepts
- **`EXPLAIN`**: shows the estimated plan without running the query. **`EXPLAIN ANALYZE`** (PostgreSQL) runs it and adds actual rows, loops and timings; add `BUFFERS` for I/O. Other engines: `EXPLAIN FORMAT=JSON`/`EXPLAIN ANALYZE` (MySQL 8), `EXPLAIN PLAN`/`DBMS_XPLAN` (Oracle), execution plans in SSMS (SQL Server).
- **Plan nodes**: sequential/full scan, index scan, bitmap scan, index-only scan; nested loop, hash join, merge join; sort, aggregate (hash/group), window aggregate, limit, CTE scan; parallel nodes (`Gather`).
- **Cost**: unitless estimate used to compare plans, **not** milliseconds.
- **Estimated vs actual rows**: the key signal; large gaps indicate bad statistics or modelling error.
- **Loops**: an inner node's `actual time` and `rows` are per loop; multiply by loops for totals.
- **Side effects**: `EXPLAIN ANALYZE` actually executes the statement. Verified: wrapping `EXPLAIN ANALYZE INSERT` in a transaction inserted a row (visible before rollback); plain `EXPLAIN` inserted nothing.

### How It Works
Read a plan from the innermost (most indented) nodes outward: leaf scans produce rows; joins combine; sorts, aggregates and limits shape the result. Compare each node's estimated and actual rows, note scan types on big tables, and find the node consuming most of the time.

### Architecture / Internal Mechanics
Observed on PostgreSQL 16:
- **Bad estimate from correlated columns**: for `WHERE city = 'C7' AND zip = 'Z7'` on 100,000 rows where city and zip are perfectly correlated, the planner estimated **8 rows** (it multiplied independent selectivities) while **1,000** matched. After `CREATE STATISTICS addr_dep (dependencies) ON city, zip FROM addr` and `ANALYZE`, the estimate became **990**. Bad estimates like this can flip join methods and join order in larger queries.
- **Sort spill to disk**: sorting 200,000 rows with `work_mem = '64kB'` reported `Sort Method: external merge  Disk: 6800kB` (about 380 ms in that run); with `work_mem = '256MB'` it reported `quicksort  Memory: 23582kB` (about 118 ms).
- **Inlining visible in plans**: a single-use CTE appeared as no separate node (filter pushed down), while `MATERIALIZED` produced a `CTE Scan` over a full aggregation (9.5).
- **Index usage**: index-only scans reported heap fetches (0 after `VACUUM`); `BitmapOr` combined two indexes for an `OR`.

### Practical Examples
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT c.id, COUNT(*) FROM customers c JOIN orders o ON o.customer_id = c.id
WHERE o.created_at >= now() - interval '7 days' GROUP BY c.id;
-- Checklist when reading:
-- 1. Seq Scan on a big table with a selective filter?            -> index or sargability problem
-- 2. rows=estimated vs actual rows=... differ by 10x or more?    -> statistics / ANALYZE / extended statistics
-- 3. Sort Method: external merge Disk?                           -> work_mem or an index that provides order
-- 4. Nested Loop with a large outer side and loops in the thousands? -> missing index or wrong join choice
-- 5. Buffers: shared read high?                                  -> cold cache or too much data touched
```
Run `EXPLAIN ANALYZE` for data-changing statements inside a transaction you roll back, and prefer a replica or copy for production investigations. Use `auto_explain` and `pg_stat_statements` to capture slow plans in production.

### Trade-offs & Design Decisions
`EXPLAIN` is safe and fast but estimated; `EXPLAIN ANALYZE` is accurate but executes the query and adds timing overhead. Plans depend on data distribution, parameters and cache state, so a plan from a development database may not match production. Forcing plans (hints, setting toggles) can help diagnosis but should not be relied on in production code.

### Failure / Performance Considerations
Misreading cost as time; ignoring `loops`; judging by one run; plans changing after statistics refresh or data growth; parameter-sensitive plans (a prepared statement's generic plan differs from a value-specific plan); running `EXPLAIN ANALYZE` on destructive statements without a transaction; comparing plans from different data volumes; relying on timings from the first (cold) run.

### Technical Lead Perspective
Teach the team to read plans, require plans in performance-related reviews, store baseline plans for critical queries, monitor plan regressions (slow-query logs, `pg_stat_statements`), and keep statistics healthy (autovacuum/analyze, extended statistics where columns correlate).

### Must Know
`EXPLAIN` vs `EXPLAIN ANALYZE`; main scan and join node types; estimated vs actual rows; cost is not time; `ANALYZE` executes the statement.

### Should Know
`BUFFERS`; loops; sort and hash spill indicators; extended statistics; engine-specific plan tools.

### Deep Dive
Planner cost model and cardinality estimation; generic vs custom plans for prepared statements; parallel plan nodes; adaptive and plan-stability features in other engines.

### Quick Revision Checklist
- [ ] Read a plan bottom-up and name where time is spent
- [ ] Spot a bad estimate and propose a fix
- [ ] Spot a spilled sort and fix it two ways
- [ ] Run `EXPLAIN ANALYZE` safely on a write statement

────────

## References and Verification Notes

- **Reproduced on PostgreSQL 16.13 in the authoring sandbox** (single node, synthetic data, scripts via Python `psycopg2`):
  - Logical-order errors (`42703` alias in `WHERE`, `42803` aggregate in `WHERE` and ungrouped column), `= NULL` vs `IS NULL`, aggregate NULL handling (`count(*)` 7, `count(salary)` 6, `avg` 135.00), NULL sort placement, NULL grouping, `HAVING`, `FILTER` equal to `CASE`.
  - Scalar-subquery error `21000`; correlated-subquery result; `EXISTS` vs `IN` identical semi-join plans.
  - Recursive CTE hierarchy; infinite recursion stopped only by `statement_timeout` (`57014`); `CYCLE` clause behaviour; CTE inlining vs `MATERIALIZED` plan structure.
  - `ROW_NUMBER`/`RANK`/`DENSE_RANK` with ties; `LAG`/`LEAD`; default-frame running total and `LAST_VALUE`; window function in `WHERE` (`42P20`); `DISTINCT ON`; self-join; `LATERAL` top-N.
  - `OR` across indexed columns planned as `BitmapOr`; `COUNT(*)` O(n) with an index-only scan; extended statistics changing an estimate from 8 to 990 (actual 1,000); sort spill (`external merge Disk: 6800kB`) vs in-memory; `EXPLAIN ANALYZE` executing an `INSERT`.
  - Pagination and sargability measurements are from chapters 6, 7 and 8 runs (offset duplicates and keyset stability verified with SQLite; deep offset vs keyset about 82 ms vs about 0.07 ms on PostgreSQL).
- **Not reproduced**: any behaviour of MySQL, Oracle, SQL Server (NULL ordering defaults, CTE materialisation, row-value comparison optimisation, plan tools); `FETCH FIRST` portability; `GROUPING SETS`/`ROLLUP` output; `auto_explain`/`pg_stat_statements` usage; parameter-sensitive (generic vs custom) plan behaviour.
- Timings from single runs in a small sandbox are affected by caching (a cold-run EXISTS timing of about 677 ms vs about 4.5 ms for the identical-plan IN query was an artefact); they illustrate relative effects only and are not benchmarks.
