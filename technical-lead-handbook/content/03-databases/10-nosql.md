# 10. NoSQL

Each topic below follows the agreed 12-part note structure on its own: Concept, Core Concepts, How It Works, Architecture / Internal Mechanics, Practical Examples, Trade-offs & Design Decisions, Failure / Performance Considerations, Technical Lead Perspective, Must Know, Should Know, Deep Dive, Quick Revision Checklist.

Topics: 10.1 Why NoSQL · 10.2 Key-Value Databases · 10.3 Document Databases · 10.4 Wide-Column Databases · 10.5 Graph Databases · 10.6 CAP Theorem and Consistency Models · 10.7 MongoDB Concepts · 10.8 DynamoDB Concepts, Partition Keys and Sort Keys · 10.9 Access-Pattern-Driven Design · 10.10 SQL vs NoSQL and When to Use Each

Verification note: what was run and what was only read is stated throughout. Run for this chapter: a real **Redis 7.0.15** server, a **DynamoDB API emulator** (moto; it reproduces API semantics but is not the real service and does not enforce every real limit), a **quorum-rule simulation**, and **PostgreSQL 16 JSONB**. Checked against official documentation: DynamoDB limits (AWS docs), Cosmos DB partitioning (Microsoft docs), MongoDB document-size and transaction facts (MongoDB docs). Not run: MongoDB, Cassandra, Cosmos DB, any graph database.

────────

## 10.1 Why NoSQL

### Concept
"NoSQL" is an umbrella for non-relational databases that arose to serve workloads relational systems handled awkwardly or expensively at scale: very high write throughput, horizontal scaling by partitioning, flexible or evolving structure, low-latency access by key, and data shaped as graphs. Their common design move is to give up some relational capabilities (ad hoc joins, flexible queries, multi-row transactions) in exchange for scale, predictability or a data model that matches the problem. The defining discipline is **designing the data around access patterns**, not around entities.

### Core Concepts
- **Families**: key-value, document, wide-column, graph (10.2 to 10.5); also time-series, search and vector stores, which are specialised relatives.
- **Horizontal scaling**: data is partitioned (sharded) across nodes by a key; capacity grows by adding nodes.
- **Schema flexibility**: structure is carried by the data and enforced by the application, by optional validation, or not at all.
- **Tunable consistency and availability**: many systems let each operation choose its consistency level (10.6).
- **Denormalisation by design**: data is duplicated to serve each read path without joins.
- **BASE** ("basically available, soft state, eventually consistent") is a rhetorical counterpart to ACID, not a precise guarantee; always ask what a specific system actually guarantees.
- **Reasons that justify NoSQL**: scale beyond one node, global distribution, predictable single-digit-millisecond key access, naturally hierarchical documents, relationship traversal depth. **Reasons that do not**: avoiding schema design, following fashion, or assuming relational databases cannot scale.

### How It Works
A typical NoSQL write routes by the partition key to the node(s) owning that key's hash range, writes to a replica set, and returns according to the requested durability or consistency level. A typical read goes the same way and is expected to touch one partition. Queries that cannot name the partition key must fan out to all partitions or use a secondary index, which is why the key and the access patterns drive the design.

### Architecture / Internal Mechanics
```
client -> router/coordinator -> hash(partition key) -> owning node(s) -> replicas
cost model: key lookups and single-partition range reads are cheap; scatter-gather queries and cross-partition transactions are expensive or unsupported
```
Many NoSQL stores use log-structured merge (LSM) trees for write-heavy workloads (append to memory and a log, flush sorted files, compact later), versus the B-trees typical of relational engines (8.3), trading read amplification and compaction work for fast writes.

### Practical Examples
A shopping-cart service needing millisecond reads by cart id and enormous peak write rates fits a key-value or document store. A reporting database with unpredictable, ad hoc, multi-table queries fits a relational or analytical database. A fraud-detection feature that follows five hops of relationships fits a graph database, or a relational recursive query at modest depth (chapter 9, 9.5 verified a recursive hierarchy query on PostgreSQL).

### Trade-offs & Design Decisions
You gain scale, predictable latency and fit-to-shape; you lose ad hoc query flexibility, join power, uniform transactions and (often) the safety net of enforced schema. Operational complexity can rise (more systems, different failure modes), and so does the risk that access patterns change and force data reshaping. A single well-tuned relational database serves a very large share of workloads; choose NoSQL for a **named requirement**.

### Failure / Performance Considerations
Choosing a store before knowing the access patterns; hot partitions from skewed keys; unbounded growth of a partition or document; stale reads from eventual consistency surprising users; cost surprises under per-request pricing models; schema drift across documents; consistency bugs from application-level cross-record invariants; operational skills gaps; data duplicated across stores drifting apart.

### Technical Lead Perspective
Require a written justification (requirement, expected scale, access patterns, consistency needs, operational model) before introducing a NoSQL store; treat the key design as an architectural decision with an ADR; plan the migration path if patterns change; define the source of truth when data lives in several stores.

### Must Know
What NoSQL families exist and what trade-off they make; access-pattern-driven design; horizontal scaling by partition key; that valid reasons are concrete requirements.

### Should Know
LSM vs B-tree trade-offs; BASE as a slogan; fan-out cost; operational impact of added stores.

### Deep Dive
Consistent hashing and rebalancing; compaction strategies; multi-region replication models; cost models (per-request vs provisioned).

### Quick Revision Checklist
- [ ] State three valid and three invalid reasons to choose NoSQL
- [ ] Explain why the partition key defines what is cheap
- [ ] Describe LSM vs B-tree write trade-offs
- [ ] Explain why a single relational database is often enough

────────

## 10.2 Key-Value Databases

### Concept
A **key-value store** maps a unique key to an opaque value and offers very fast get/put/delete by key, with the store knowing little or nothing about the value's structure. It is the simplest NoSQL model and underlies caches, sessions, counters, rate limiters, feature flags and queues. Redis is the best-known example; DynamoDB, Riak and etcd also expose key-oriented models.

### Core Concepts
- **Operations**: `GET`, `SET`, `DEL`, plus atomic server-side operations (`INCR`, `SETNX`/`SET ... NX`, compare-and-set).
- **Value types**: opaque blobs in pure key-value stores; Redis adds strings, hashes, lists, sets, sorted sets, streams and more.
- **TTL/expiry**: keys can expire automatically.
- **Eviction**: when memory is full, a configured policy removes keys, or writes fail.
- **Persistence**: Redis offers snapshots (RDB) and an append-only file (AOF); caches often disable or relax durability.
- **Atomicity**: single-key operations are atomic; Redis executes commands on a single thread per instance, and `MULTI/EXEC` with `WATCH` provides optimistic transactions.
- **Distribution**: client-side or cluster hashing of keys to nodes (Redis Cluster uses hash slots).

### How It Works
Verified on a real Redis 7.0.15 server:
- **Atomic counter**: 10 threads each calling `INCR` 1,000 times produced exactly **10,000** (the increment happens server-side, so there is no lost update).
- **Lock primitive**: among 10 concurrent clients issuing `SET lock <owner> NX EX 5`, exactly **1** succeeded.
- **Expiry**: a key set with `EX 1` had TTL 1 s and a value immediately, and returned nothing after about 1.3 s.
- **Optimistic transaction**: a `WATCH`ed key modified by another client before `EXEC` caused a `WatchError`, so the transaction did not apply and had to be retried.
- **Eviction default**: the default `maxmemory-policy` was `noeviction` and `maxmemory` was `0` (unlimited), so with an unbounded default a Redis used as a cache needs an explicit memory limit and eviction policy, otherwise it grows until the host runs out of memory (or, when a limit is set with `noeviction`, writes begin to fail).

### Architecture / Internal Mechanics
```
Redis: single-threaded command execution per instance -> each command atomic; I/O may use threads
Memory-resident data structures + optional RDB snapshot / AOF log for durability
Replication: asynchronous primary -> replicas by default (failover can lose the most recent writes)
```
Because the data set must fit in memory (or be partitioned across nodes), capacity planning is about memory and key count, not disk.

### Practical Examples
```java
// cache-aside with TTL
String v = redis.get(key);
if (v == null) { v = loadFromDb(id); redis.setex(key, 300, v); }

// idempotency / dedupe key: first writer wins
boolean first = redis.set("evt:" + eventId, "1", SetParams.setParams().nx().ex(86_400)) != null;

// rate limiting counter
long n = redis.incr("rl:" + clientId + ":" + minute); if (n == 1) redis.expire("rl:" + clientId + ":" + minute, 60);
```
A lock built on `SET NX EX` is **not by itself safe** against pauses and failover: if the holder stalls past the TTL, a second holder can enter, so use fencing tokens or rely on database constraints for correctness-critical mutual exclusion; use such locks for efficiency, not safety.

### Trade-offs & Design Decisions
Key-value stores give the lowest latency and simplest scaling but offer no queries beyond the key (or the structures the store adds). As a **cache** (rebuildable data) the durability requirements are low; as a **system of record**, choose durability and replication settings deliberately (AOF, replicas, persistence of the managed service) and accept that most key-value stores lack relational integrity.

### Failure / Performance Considerations
Unbounded memory growth without TTLs or a limit; cache stampede (many clients rebuilding an expired hot key at once); big keys or huge collections blocking the single thread; `KEYS *` on large instances (use incremental `SCAN`); replication lag and failover write loss; hot keys concentrating load on one node; stale cache data after database changes; treating the cache as the only copy.

### Technical Lead Perspective
Define what the store is for (cache vs primary data), set memory limits, eviction and TTL policy, monitoring (memory, evictions, hit rate, latency), key naming and ownership conventions, and failure behaviour (what the application does when the cache is down). Do not use distributed locks as the sole guard of an invariant.

### Must Know
Key-value model and operations; atomic server-side operations; TTL and eviction; cache-aside; the lock caveat.

### Should Know
Redis persistence options; optimistic `WATCH`; default eviction setting; hot keys and stampedes.

### Deep Dive
Redis Cluster slots and resharding; replication and failover semantics; fencing tokens and lock safety debates; DynamoDB as key-value at scale.

### Quick Revision Checklist
- [ ] Use `INCR` and `SET NX EX` correctly and explain atomicity
- [ ] Choose eviction and memory settings for a cache
- [ ] Explain why a TTL lock is not a safe mutex
- [ ] Describe cache stampede and a mitigation

────────

## 10.3 Document Databases

### Concept
A **document database** stores self-describing, typically JSON-like documents grouped into collections, and can index and query inside the documents. It suits data naturally shaped as nested aggregates (an order with its lines and addresses), where reads and writes touch the whole aggregate together. Examples: MongoDB, Azure Cosmos DB (SQL/NoSQL API), Couchbase, Firestore.

### Core Concepts
- **Document**: a nested structure of fields, arrays and sub-documents with a unique `_id`/`id`.
- **Collection/container**: a group of documents; no fixed schema by default, but **schema validation** can be applied.
- **Aggregate-oriented design**: store data that is read and changed together in one document, making single-document operations atomic and avoiding joins.
- **Embed vs reference**: embed child data that belongs to the parent and is read with it; reference data that is large, shared, or changes independently.
- **Rich indexing**: secondary, compound, multikey (arrays), text, geospatial, TTL.
- **Document size limits** (MongoDB: 16 MB per BSON document, verified in MongoDB documentation).
- **Relational databases can also store documents**: PostgreSQL `jsonb`.

### How It Works
A write replaces or modifies a document (or fields within it) atomically; a read fetches documents by key or by indexed fields. Queries on non-indexed fields scan the collection. Updating several documents is not atomic unless the database offers multi-document transactions, which have performance costs (MongoDB's documentation says multi-document transactions generally cost more than single-document writes and should not replace good schema design).

### Architecture / Internal Mechanics
Documents are stored in a binary representation (BSON in MongoDB). Indexes are B-tree variants over field paths. Verified on PostgreSQL 16 with 100,000 `jsonb` documents: a containment query (`body @> '{"customer":{"id":7}}'`) ran as a sequential scan in about 28.5 ms, and in about 0.2 ms after adding a **GIN index** (`jsonb_path_ops`); aggregation over a JSON field worked (`GROUP BY body->'customer'->>'tier'`); invalid JSON was rejected (`22P02`); a `CHECK (body ? 'customer')` constraint enforced a minimal document shape (`23514` on violation); and a two-insert transaction rolled back atomically. A relational database with `jsonb` is therefore a credible document store when you also need joins, constraints and ACID.

### Practical Examples
```json
{
  "_id": "order-9001",
  "customerId": "c42",
  "status": "PAID",
  "items": [ { "sku": "S1", "qty": 2, "price": 9.99 } ],
  "shipTo": { "city": "Halifax", "country": "CA" },
  "createdAt": "2026-10-22T10:00:00Z"
}
```
One read returns the whole order; updating `status` is atomic. Unbounded arrays (every event ever for a customer inside one document) should instead be separate documents with the parent id.

### Trade-offs & Design Decisions
Documents match aggregates and evolve easily, but many-to-many relationships, cross-document integrity and reporting are harder; data duplicated across documents must be kept consistent by the application. Flexible schemas move validation to code, so use schema validation and versioned documents. Choose embedding for tightly owned, bounded children; referencing for shared or growing ones.

### Failure / Performance Considerations
Unbounded arrays growing a document towards the size limit and making every update rewrite a huge document; inconsistent document shapes breaking readers; missing indexes causing collection scans; cross-document invariants violated by concurrent writers; large documents inflating memory use; accidental schema drift across services.

### Technical Lead Perspective
Insist on schema validation and a documented document-shape contract, bounded-array rules, index review against real queries, versioning of document schemas, and a decision record explaining why a document store beats relational `jsonb` for the case.

### Must Know
Document and aggregate model; embed vs reference; single-document atomicity; index dependence of queries; size limits.

### Should Know
Schema validation; unbounded-array anti-pattern; `jsonb` as an alternative; multi-document transaction cost.

### Deep Dive
BSON vs JSON; multikey index behaviour; schema versioning patterns; change streams and CDC.

### Quick Revision Checklist
- [ ] Model an order as a document and justify each embed/reference
- [ ] Explain why unbounded arrays are dangerous
- [ ] Compare a document store with PostgreSQL `jsonb`
- [ ] Describe enforcing document shape

────────

## 10.4 Wide-Column Databases

### Concept
**Wide-column (column-family) stores** such as Apache Cassandra, ScyllaDB, HBase and Google Bigtable organise data into tables whose rows are located by a **partition key** and ordered within the partition by **clustering columns**, with sparse, flexible columns. They are designed for very high write throughput, linear horizontal scaling and multi-datacenter replication, and they require **query-first** data modelling.

### Core Concepts
- **Partition key**: hashed to place the partition on nodes; all rows with the same partition key are stored together.
- **Clustering columns**: define the sort order of rows within a partition and support range reads inside a partition.
- **Query-first modelling**: tables are designed per query, often duplicating data across several tables; there are no joins.
- **LSM-tree storage**: writes go to a commit log and an in-memory table, flushed to immutable sorted files and merged by **compaction**.
- **Tunable consistency** (Cassandra): per-operation levels such as `ONE`, `QUORUM`, `LOCAL_QUORUM`, `ALL` over a replication factor.
- **Tombstones**: deletes are written as markers and removed later by compaction.
- **No general transactions**; lightweight conditional operations exist for narrow cases.

### How It Works
A write hashes the partition key to find the replica nodes, appends to each replica's commit log and memtable, and acknowledges according to the consistency level. A read for a partition key goes to the owning replicas and merges data from memtables and several files, so reads are efficient when confined to one partition and ordered by clustering columns. Replica repair mechanisms (hinted handoff, read repair, anti-entropy repair) converge replicas.

### Architecture / Internal Mechanics
```
CREATE TABLE events_by_user (user_id uuid, ts timestamp, type text, payload text,
  PRIMARY KEY ((user_id), ts)) WITH CLUSTERING ORDER BY (ts DESC);
-- partition key: user_id   clustering column: ts (newest first)
```
This CQL sketch shows the model: one partition per user, rows sorted by time descending, enabling `WHERE user_id = ? LIMIT 20` as a single-partition read. Queries without the partition key are not supported efficiently by design.

### Practical Examples
Time-series and event data (telemetry, activity feeds, message history) fit: a partition per device or user, optionally bucketed by day or month (`PRIMARY KEY ((user_id, day), ts)`) so partitions stay bounded. A second table keyed differently serves a second query (for example events by type and day), written by the application in the same logical operation.

### Trade-offs & Design Decisions
Excellent write scalability and availability across data centres in exchange for rigid, upfront query design, denormalisation, eventual consistency by default and operational complexity (repair, compaction, tuning). Ad hoc queries, joins, strong multi-row transactions and flexible secondary access are weak. Managed services (Bigtable, Keyspaces, Astra, Cosmos DB Cassandra API) reduce operations but keep the modelling constraints.

### Failure / Performance Considerations
Unbounded or very large partitions (hot, slow, heavy compactions) when the partition key lacks a time or bucket component; hot partitions from skewed keys; tombstone accumulation making reads slow after many deletes; read-before-write patterns that fight the LSM design; inconsistent copies when the application fails to write all query tables; compaction and repair load; wide scans that hit many partitions.

### Technical Lead Perspective
Require a query catalogue before schema design, bounded-partition proof, a plan for writing multiple tables consistently (idempotent writes, retries), delete and TTL strategy, repair and compaction operations ownership, and capacity tests with realistic partition sizes.

### Must Know
Partition key vs clustering columns; query-first design; LSM write path; tunable consistency; no joins; unbounded-partition risk.

### Should Know
Tombstones and TTL; bucketing; quorum levels; managed alternatives.

### Deep Dive
Compaction strategies; token ring and virtual nodes; gossip, hinted handoff, repair; lightweight transactions; wide-column vs document trade-offs. (Not run in this authoring environment; details above are from general knowledge of the architecture and should be checked against current documentation before use in an interview.)

### Quick Revision Checklist
- [ ] Design a table for a given query with partition and clustering keys
- [ ] Explain how to bound partitions
- [ ] Explain the LSM write path and tombstones
- [ ] State what Cassandra gives up versus a relational database

────────

## 10.5 Graph Databases

### Concept
A **graph database** stores **nodes** (entities) and **edges** (relationships), both with properties, and optimises **traversal**: following relationships across many hops. Examples: Neo4j (property graph, Cypher query language), Amazon Neptune, JanusGraph, and RDF stores. They fit domains where the connections are the point: social networks, recommendations, fraud rings, knowledge graphs, network and dependency analysis, access-control graphs.

### Core Concepts
- **Property graph**: nodes with labels and properties; directed, typed edges with properties.
- **Traversal**: starting from nodes and expanding along edges to a given depth or pattern.
- **Query languages**: Cypher (and the ISO GQL standard), Gremlin, SPARQL (RDF).
- **Native graph storage**: storage laid out so relationship hops are pointer-following rather than index joins.
- **Relational alternative**: join tables plus recursive queries; adequate for shallow or moderate-size graphs (chapter 9, 9.5 verified a recursive hierarchy traversal and cycle handling on PostgreSQL).
- **Modelling**: relationships are first-class; model verbs as edge types.

### How It Works
A query such as "friends of friends who like X" starts at a node, expands edges for two hops, filters by property, and returns results, with the cost proportional to the portion of the graph actually traversed rather than the total size or table sizes. In a relational model the same query is several self-joins whose cost depends on join sizes and indexes, and which deepens with each hop.

### Architecture / Internal Mechanics
```
(:Person {id:1})-[:FRIEND]->(:Person)-[:FRIEND]->(:Person)-[:LIKES]->(:Product {sku:'S1'})
MATCH (a:Person {id:1})-[:FRIEND*2]->(b)-[:LIKES]->(p:Product {sku:'S1'}) RETURN DISTINCT b
```
Cypher shown is illustrative. Graph engines keep adjacency information close to nodes; supernodes (nodes with millions of edges) and very large traversals are the main performance hazards.

### Practical Examples
Fraud detection: find accounts sharing devices, addresses or payment instruments within three hops of a flagged account. Recommendations: products bought by people who bought what you bought. Dependency analysis: all services transitively depending on a failing component (also expressible with a recursive CTE for moderate depth).

### Trade-offs & Design Decisions
Graph databases make deep and variable-depth relationship queries natural and fast; they are weaker for bulk analytics, simple tabular reporting and horizontally scaling a single huge graph across machines (partitioning graphs is hard because traversals cross partitions). Often a relational or document system remains the system of record, with a graph projection fed by events for relationship queries.

### Failure / Performance Considerations
Supernodes causing explosive traversals; unbounded variable-length paths; modelling everything as a graph when queries are tabular; write-heavy workloads on a single-instance engine; keeping the graph consistent with the system of record; query plans that expand too early without filters.

### Technical Lead Perspective
Ask whether the questions are really about multi-hop relationships; prototype with a recursive SQL query first at the expected depth; treat the graph as a derived store with a defined refresh mechanism; set traversal depth and result limits; plan operations and skills.

### Must Know
Nodes, edges, properties; traversal advantage over multi-join queries; when a graph is appropriate; typical weaknesses.

### Should Know
Cypher/Gremlin concepts; supernodes; graph as derived store; recursive CTE alternative.

### Deep Dive
Native vs non-native graph storage; graph partitioning; graph algorithms (centrality, community detection); RDF vs property graphs. (No graph database was run in this authoring environment; this topic rests on general knowledge and the PostgreSQL recursive-query verification in chapter 9.)

### Quick Revision Checklist
- [ ] State three problem types that suit graph databases
- [ ] Compare a four-hop traversal in a graph vs relational joins
- [ ] Explain the supernode problem
- [ ] Explain why a graph is often a derived store

────────

## 10.6 CAP Theorem and Consistency Models

### Concept
The **CAP theorem** (Brewer's conjecture, proved by Gilbert and Lynch) states that in a distributed system, when a **network partition** occurs, you must choose between **consistency** (every read sees the latest write; formally linearizability) and **availability** (every request to a non-failing node receives a non-error response). Since partitions cannot be ruled out in real networks, the practical choice is **C versus A during a partition**. It is a statement about the failure case, not a menu of three properties to pick two from at all times. **PACELC** extends it: if there is a **P**artition choose **A** or **C**; **E**lse (normal operation) choose **L**atency or **C**onsistency.

### Core Concepts
- **Consistency models, strongest to weakest**:
  - **Linearizable (strong)**: operations appear to take effect atomically at a single point in real time.
  - **Sequential** and **serializable** (for transactions).
  - **Causal**: causally related operations are seen in order.
  - **Session guarantees**: read-your-writes, monotonic reads, monotonic writes, writes-follow-reads.
  - **Eventual**: replicas converge if updates stop.
- **Replication factor N**, **write quorum W**, **read quorum R**: if `R + W > N`, every read quorum overlaps every write quorum, so a read includes at least one replica holding the latest acknowledged write.
- **Conflict resolution** in multi-writer systems: last-writer-wins by timestamp, vector clocks, CRDTs, application merge.
- **"CP" and "AP" labels** are simplifications; many systems are configurable per operation, and the labels depend on settings.
- **Consistency in CAP is not the same as ACID's "C"**, and CAP availability is stricter than "high uptime".

### How It Works
Quorum rule simulated exhaustively over all replica subsets (N = 3; a simulation of the rule, not of any real database):

| W | R | R + W | Stale read possible? |
|---|---|---|---|
| 1 | 1 | 2 (<= N) | **yes** |
| 1 | 2 | 3 (<= N) | **yes** |
| 2 | 1 | 3 (<= N) | **yes** |
| 2 | 2 | 4 (> N) | **no** |
| 3 | 1 | 4 (> N) | **no** |
| 1 | 3 | 4 (> N) | **no** |
Overlap guarantees the read set contains the latest write only if the read can identify the newest version (by version number or timestamp) and writes have actually reached W replicas; sloppy quorums, hinted handoff, concurrent writes and clock issues weaken the guarantee in real systems.

### Architecture / Internal Mechanics
```
Partition: replicas split into two groups that cannot talk
  CP behaviour: the minority side refuses requests (consistent, unavailable there)
  AP behaviour: both sides answer (available, may diverge; reconcile after healing)
No partition (PACELC "else"): synchronous replication = higher latency, stronger consistency; asynchronous = lower latency, possible staleness
```
Verified on the DynamoDB emulator: asking for a strongly consistent read on a **global secondary index** was rejected with a `ValidationException` (AWS documents GSIs as eventually consistent; the emulator mirrors this, and the real-service behaviour should be confirmed in AWS documentation). Verified on PostgreSQL (chapter 8, 8.9): an asynchronous streaming replica returned a **stale read** while replay was paused and caught up afterwards, an example of the "else latency vs consistency" trade-off.

### Practical Examples
- **DynamoDB**: reads are eventually consistent by default; a strongly consistent read can be requested on the base table (not on GSIs). **Cassandra**: choose consistency per query (`QUORUM` for read and write gives overlap with RF 3). **MongoDB**: write concern (`w: "majority"`), read concern (`"majority"`, `"linearizable"`) and read preference control the trade-off. **Cosmos DB** offers five defined levels (strong, bounded staleness, session, consistent prefix, eventual) with session consistency commonly the default (from documentation knowledge, not verified here).
- Product-level handling: show "pending" states, route a user's reads to the primary after their own write, make operations idempotent, and decide per feature how stale is acceptable.

### Trade-offs & Design Decisions
Strong consistency simplifies reasoning but costs latency (cross-region round trips), availability during partitions, and throughput. Eventual consistency scales and stays available but pushes conflict handling and anomaly tolerance into the application. Choose per use case: account balances and inventory reservations lean strong; feeds, counters and recommendations tolerate eventual. Use the weakest model that preserves the business invariants.

### Failure / Performance Considerations
Read-after-write surprises from replicas; lost updates under last-writer-wins with clock skew; divergent replicas after partitions; assuming quorum settings give transactions; mixing consistency levels incorrectly (`R + W <= N`) and getting stale reads; cross-region strong consistency causing latency spikes; misreading vendor marketing claims about consistency.

### Technical Lead Perspective
Document the consistency requirement of each data flow, the store's actual guarantee under the chosen settings, the behaviour during failover and partition, and the compensating application logic. Test with failure injection (partitions, replica lag) rather than assuming.

### Must Know
CAP stated correctly (partition-time choice); PACELC; strong vs eventual; `R + W > N`; the difference between CAP and ACID consistency.

### Should Know
Causal and session guarantees; conflict resolution strategies; per-operation consistency in real systems; stale-read mitigations.

### Deep Dive
Linearizability vs serializability; Jepsen-style testing; vector clocks and CRDTs; consensus (Raft, Paxos) and why it gives CP behaviour; sloppy quorums; clock synchronisation.

### Quick Revision Checklist
- [ ] State CAP precisely and explain why "pick two" is misleading
- [ ] Apply `R + W > N` to three configurations
- [ ] Choose a consistency level for five features and justify each
- [ ] Describe a read-your-writes strategy over replicas

────────

## 10.7 MongoDB Concepts

### Concept
MongoDB is the most widely used **document database**: it stores BSON documents in collections, offers rich indexing and an aggregation pipeline, scales reads with replica sets and scales data with sharding, and provides single-document atomicity plus multi-document transactions. This topic explains its core concepts and the design rules that keep it performant. (MongoDB was not run in this authoring environment; facts below marked "documented" were checked against MongoDB documentation, others are general knowledge to confirm against current docs.)

### Core Concepts
- **Document** (BSON), **collection**, **database**; `_id` primary key (default `ObjectId`).
- **Document size limit**: 16 MB per BSON document (documented).
- **Atomicity**: single-document operations are atomic (documented). **Multi-document transactions**: introduced in MongoDB 4.0 for replica sets and 4.2 for sharded clusters (documented); MongoDB's own guidance says they carry a greater performance cost than single-document writes and should not replace good schema design (documented).
- **Indexes**: single-field, compound (prefix rule applies), multikey (arrays), text, geospatial, TTL, partial, unique; queries without a usable index scan the collection.
- **Aggregation pipeline**: staged processing (`$match`, `$group`, `$project`, `$sort`, `$lookup` for joins, `$unwind`).
- **Replica set**: a primary and secondaries; automatic election on primary failure requires a majority of voting members.
- **Read/write concerns and preference**: `w: "majority"` waits for majority acknowledgement; `readConcern` levels; secondary reads may be stale.
- **Sharding**: horizontal partitioning by **shard key**; chunks are balanced across shards. Archived MongoDB documentation states that the shard key cannot be changed once set and that shard key values are immutable; **newer versions added ways to refine a shard key (4.4) and to reshard a collection (5.0)**, so check the documentation for the version in use (these version details are from general knowledge, not verified here).
- **Schema validation** (`$jsonSchema`), **change streams** (CDC).

### How It Works
A client connects to a replica set; writes go to the primary and replicate to secondaries via the oplog; with `w: "majority"` the write is acknowledged once a majority has it, surviving a primary failover. In a sharded cluster, `mongos` routers direct operations by shard key to the right shard; queries without the shard key are broadcast to all shards (scatter-gather).

### Architecture / Internal Mechanics
```
app -> mongos (router) -> shard 1 (replica set) | shard 2 (replica set) | ...
                          config servers hold the shard map
Shard key choice: high cardinality, even distribution, matches common query filters; monotonically increasing keys (timestamps, ObjectId) concentrate writes on one shard
```
Transactions use snapshot isolation within the transaction and are bounded by time and oplog size limits (documented as production considerations).

### Practical Examples
```javascript
db.orders.createIndex({ customerId: 1, createdAt: -1 });       // serves customerId filter + newest-first sort
db.orders.find({ customerId: "c42" }).sort({ createdAt: -1 }).limit(20);

db.orders.aggregate([
  { $match: { status: "PAID", createdAt: { $gte: ISODate("2026-10-01") } } },
  { $group: { _id: "$customerId", revenue: { $sum: "$total" } } },
  { $sort: { revenue: -1 } }, { $limit: 10 }
]);

db.orders.insertOne({ ... }, { writeConcern: { w: "majority" } });
```
Model rule: embed bounded child data (order lines), reference unbounded or shared data (customer, product catalogue), and keep frequently updated counters out of large documents.

### Trade-offs & Design Decisions
MongoDB gives flexible modelling and good developer ergonomics; the costs are application-enforced integrity, weaker joins (`$lookup` is not a relational join engine), and the need to plan sharding keys early. Using multi-document transactions heavily signals a schema or database-choice problem. Pick read/write concerns per operation: majority for important writes, lower for telemetry.

### Failure / Performance Considerations
Collection scans from missing indexes; unbounded arrays pushing documents towards 16 MB; hot shards from monotonic shard keys; scatter-gather queries across shards; stale reads from secondaries; large transactions hitting size and time limits; write conflicts aborting transactions; replication lag and rollback of writes acknowledged only by the primary after failover (when not using majority); working set exceeding memory.

### Technical Lead Perspective
Require index design against real query patterns, schema validation, explicit write/read concerns by data class, a shard-key decision record (or avoidance of sharding by sizing), bounded document growth, monitoring (replication lag, cache pressure, slow queries), and backup/restore rehearsal.

### Must Know
Document and collection model; embed vs reference; 16 MB limit; single-document atomicity; replica set and elections; write concern majority; shard key importance; indexes and compound-index prefixes.

### Should Know
Aggregation pipeline; transactions (versions and cost); read preference and staleness; change streams.

### Deep Dive
WiredTiger storage engine and cache; oplog; chunk migration and balancer; resharding and shard-key refinement; time-series collections; Atlas-specific features.

### Quick Revision Checklist
- [ ] Model a one-to-many relationship in MongoDB with embed/reference rationale
- [ ] Design an index for a filter plus sort
- [ ] Explain `w: "majority"` and what it protects
- [ ] Explain what makes a good shard key and what makes a bad one

────────

## 10.8 DynamoDB Concepts, Partition Keys and Sort Keys

### Concept
**Amazon DynamoDB** is a fully managed key-value and document database that provides single-digit-millisecond access at any scale, provided the data model matches its access paths. Its central concept is the **primary key**: a **partition key** (hashed to choose the physical partition) and an optional **sort key** (orders items within a partition and supports range queries). The same partitioning principles apply in Azure Cosmos DB, Cassandra and similar stores.

### Core Concepts
- **Table, item, attribute**; items are schemaless apart from the key attributes.
- **Primary key**: partition key alone, or partition key + sort key (composite).
- **`Query`**: reads items for one partition key value, optionally with a sort-key condition (`=`, `<`, `between`, `begins_with`), ordered by sort key, with `ScanIndexForward` and `Limit`; efficient.
- **`Scan`**: reads the whole table; a `FilterExpression` is applied after reading, so it does not reduce what is read or charged; avoid on request paths.
- **Secondary indexes**: **GSI** (alternate partition and sort keys; its own capacity; eventually consistent) and **LSI** (same partition key, different sort key; created with the table).
- **Conditional writes** (`ConditionExpression`) for optimistic concurrency and idempotency; **transactions** (`TransactWriteItems`, `TransactGetItems`) for atomic multi-item operations.
- **Capacity modes**: on-demand or provisioned; read and write capacity units.
- **Limits (AWS documentation)**: item size up to **400 KB**; `BatchWriteItem` up to **25** put/delete requests and 16 MB per call; `BatchGetItem` up to 100 items; `TransactWriteItems` up to **100** actions per request (a third-party page still quotes 25, which AWS API documentation contradicts).
- **Reserved words** cannot be used unaliased in expressions (use `ExpressionAttributeNames`).
- **Hot partitions**: a partition has finite throughput, so skewed key access throttles requests regardless of table-level capacity (a secondary source quotes 3,000 read and 1,000 write capacity units per partition; confirm current figures in AWS documentation, which also describes adaptive capacity).

### How It Works
Verified on the moto DynamoDB emulator with a table keyed `PK` (partition) and `SK` (sort), and a GSI on `GSI1PK`/`GSI1SK`, holding 3 customers with a profile item and 5 orders each (18 items):
- `Query PK = "CUSTOMER#2" AND begins_with(SK, "ORDER#")` with `ScanIndexForward=False, Limit=2` returned the two newest orders (`ORDER#2026-10-05#o25`, `ORDER#2026-10-04#o24`) and a `LastEvaluatedKey` indicating more pages.
- A `Query` without the partition key condition was rejected (`ValidationException`).
- A `Scan` with a filter returned `Count = 3` but `ScannedCount = 18`: the filter ran after reading every item.
- Using the attribute name `total` directly in an expression failed (`ValidationException`: reserved word); aliasing it with `#t` worked.
- A second `PutItem` with `attribute_not_exists(PK)` on an existing key failed with `ConditionalCheckFailedException` (the basis of idempotent creates and optimistic locking).
- A GSI query for `STATUS#PAID` returned the paid orders across all customers (9 items), an access pattern the base table could not serve.
- A strongly consistent read against the GSI was rejected (`ValidationException`).
- A transaction whose second action had a failing condition raised `TransactionCanceledException` and the first action did **not** persist (atomic all-or-nothing).
- The emulator rejected a 401 KB item (`ValidationException`) but **accepted** a 26-item `BatchWriteItem`, which AWS documents as exceeding the 25-request limit; an emulator reproduces API semantics but does not enforce every real limit, so it is not a substitute for testing against the real service.

### Architecture / Internal Mechanics
```
hash(partition key) -> physical partition (storage + throughput limits per partition)
within a partition: items sorted by sort key -> range queries are contiguous reads
GSI: a separately partitioned copy of selected attributes, updated asynchronously from the base table
```
Because the partition key determines placement, a key with few distinct values or a hot value concentrates load on one partition.

**Cosmos DB equivalent (Microsoft documentation)**: each **logical partition** (all items sharing a partition key value) can hold up to **20 GB**; each **physical partition** supports up to **10,000 RU/s**, so a logical partition is also limited to 10,000 RU/s; data is placed by **hashing the partition key**; partition key values are **immutable**; **hierarchical partition keys** can avoid the 20 GB limit; a very large tenant that hits 20 GB or its throughput share is the typical failure case.

### Practical Examples
```
PK=CUSTOMER#42   SK=PROFILE                      name, email
PK=CUSTOMER#42   SK=ORDER#2026-10-12#o9981       status, total, GSI1PK=STATUS#PAID, GSI1SK=2026-10-12
  -> Query PK=CUSTOMER#42 AND begins_with(SK,'ORDER#') ScanIndexForward=false Limit=20     (latest 20 orders)
  -> Query GSI1 GSI1PK=STATUS#PAID AND GSI1SK between :from and :to                       (ops view)
```
Idempotent create: `PutItem ... ConditionExpression attribute_not_exists(PK)`; optimistic update: `UpdateItem ... ConditionExpression version = :v` with `SET version = :v + 1`.

### Trade-offs & Design Decisions
Choose partition keys with **high cardinality and even access**; avoid low-cardinality keys (status, date alone). Use the sort key to group related items and enable range queries; embed denormalised attributes needed for display. GSIs add access patterns at the cost of write amplification, eventual consistency and capacity; LSIs cap per-partition collection size (a secondary source says 10 GB per partition key value) and must be defined at table creation. On-demand capacity suits unpredictable traffic; provisioned with auto scaling suits steady traffic and lower cost. Consider write sharding (suffix `#0..N`) for extremely hot keys.

### Failure / Performance Considerations
Hot partitions and throttling (retry with backoff; fix the key); `Scan` on request paths; large items near 400 KB; unbounded item collections; GSI back-pressure throttling base-table writes when the index is under-provisioned; eventual-consistency surprises on GSIs; expression gotchas (reserved words); unprocessed items in batch operations that must be retried; costs rising with inefficient access patterns.

### Technical Lead Perspective
Review the access-pattern table and key design before building; require a hot-key analysis, GSI justification, idempotent write design, capacity mode decision and cost estimate; plan data migration paths for new access patterns; test against the real service (not only an emulator) for limits and throttling.

### Must Know
Partition and sort key roles; `Query` vs `Scan`; GSI vs LSI; conditional writes; item size limit; hot partitions; strongly consistent reads and their limits.

### Should Know
Transactions; batch limits; on-demand vs provisioned; write sharding; reserved words; Cosmos DB's 20 GB logical partition and immutable partition key.

### Deep Dive
Adaptive capacity; partition splitting; DynamoDB Streams and CDC; TTL; global tables and conflict resolution; cost modelling of RCU/WCU and RU/s.

### Quick Revision Checklist
- [ ] Pick partition and sort keys for three access patterns and spot a hot-key risk
- [ ] Explain why a filtered `Scan` still reads everything
- [ ] Write idempotent-create and optimistic-update conditions
- [ ] State the Cosmos DB partition limits and the immutability rule

────────

## 10.9 Access-Pattern-Driven Design

### Concept
In NoSQL (especially DynamoDB, Cassandra, Cosmos DB and MongoDB at scale) you **model data from the questions you will ask**, not from the entities you have. The workflow is: list the access patterns with their volumes and consistency needs, choose partition and sort keys that serve each pattern with a single-partition read, add secondary indexes or duplicated data for the rest, and verify the design against the pattern list. The risk: access patterns that appear later may need new indexes, copies or a migration.

### Core Concepts
- **Access-pattern table**: each pattern with inputs, output, frequency, latency target, consistency need.
- **Key design**: partition key chooses the unit of distribution; sort key arranges items for range reads.
- **Denormalisation and duplication**: store data where it is read; accept update fan-out.
- **Single-table design** (DynamoDB): several entity types in one table with generic key names (`PK`, `SK`, `GSI1PK`...) so one `Query` returns related items; efficient and cheap but harder to read, evolve and explain.
- **Index overloading**: reusing one GSI for several patterns through key prefixes.
- **Write sharding**, **bucketing** (time buckets, hash suffix) to bound partitions and spread hot keys.
- **Item collections** and **adjacency lists** for relationships.

### How It Works
Worked example (the verified model from 10.8):

| # | Access pattern | Key use |
|---|---|---|
| 1 | Get customer profile | `PK=CUSTOMER#id`, `SK=PROFILE` |
| 2 | Latest 20 orders for a customer | `Query PK=CUSTOMER#id AND begins_with(SK,'ORDER#')`, descending, `Limit 20` |
| 3 | Orders by status and date for operations | GSI1: `GSI1PK=STATUS#PAID`, `GSI1SK=date` |
| 4 | Create order exactly once | conditional `PutItem attribute_not_exists(PK)` |
| 5 | Place order and decrement stock atomically | `TransactWriteItems` across two items |
Each pattern is answered with a single `Query` or conditional write; none needs a `Scan`.

### Architecture / Internal Mechanics
```
Pattern -> key condition -> single partition (or one GSI partition) -> contiguous sorted read
A pattern with no key path => Scan (reads everything) or a new GSI / duplicated copy
```
A hot status value (`STATUS#PAID` receiving most writes) concentrates load on one GSI partition; fix by sharding the index key (`STATUS#PAID#<0..9>`) and querying all shards, or by choosing a different index key.

### Practical Examples
MongoDB equivalent: an `orders` collection with indexes `{customerId:1, createdAt:-1}` (pattern 2) and `{status:1, createdAt:-1}` (pattern 3), embedding order lines. Cassandra equivalent: `orders_by_customer` (partition `customer_id`, clustering `created_at DESC`) and `orders_by_status_day` (partition `(status, day)`, clustering `created_at`). Migration scenario (relational to a NoSQL store): inventory all queries from the relational system (including reports), map each to a key path, decide duplication, design idempotent upserts and dual-write or CDC for cutover, estimate cost (read/write units) per pattern, and run old and new in parallel with verification before switching.

### Trade-offs & Design Decisions
Single-table design minimises requests and cost but is hard for newcomers and rigid under change; multi-table designs are clearer and more flexible at a modest cost. More indexes serve more patterns but amplify writes. Pre-computing aggregates (counters, rollups) trades write work and consistency for read speed. If requirements are exploratory or analytical, a relational or analytical store is a better primary.

### Failure / Performance Considerations
Unanticipated patterns forcing scans or migrations; hot partitions from poor keys; update fan-out inconsistencies across duplicated copies; unbounded item collections; hidden costs of GSIs; patterns served by filter expressions that still read everything; schema drift across entity types in one table; lack of documentation making single-table designs unmaintainable.

### Technical Lead Perspective
Make the access-pattern table a reviewed design artefact; require key-design reviews, a hot-key analysis, an explicit plan for new patterns (index, copy, or stream-fed read model), cost estimates and documentation of every key format. Separate transactional access from analytics via CDC into a warehouse.

### Must Know
The workflow from access patterns to keys; why `Scan` and filters are not access paths; key and index design for common patterns; denormalisation consequences.

### Should Know
Single-table design pros/cons; write sharding and bucketing; index overloading; migration planning.

### Deep Dive
Adjacency lists and graph-like modelling in key-value stores; materialised read models via streams; schema evolution of key formats; multi-tenant key strategies.

### Quick Revision Checklist
- [ ] Build an access-pattern table and map each pattern to keys
- [ ] Spot a hot partition in a design and shard it
- [ ] Explain the trade-offs of single-table design
- [ ] Plan the addition of a new access pattern

────────

## 10.10 SQL vs NoSQL and When to Use Each

### Concept
Relational (SQL) and NoSQL databases solve overlapping but different problems. The decision should rest on **data shape, access patterns, consistency and transaction needs, scale and operational context**, not on fashion. Many systems use both (**polyglot persistence**) with one clear source of truth.

### Core Concepts
| Concern | Relational | NoSQL |
|---|---|---|
| Schema | enforced, evolves by migration | flexible; validation optional or in the application |
| Queries | ad hoc, joins, aggregation (SQL) | designed in advance around keys; limited joins |
| Transactions | multi-row ACID is the norm | often single-item or single-partition; limited cross-partition support |
| Scaling | vertical, read replicas; sharding is complex | horizontal by partition key by design |
| Consistency | strong by default | tunable; frequently eventual by default |
| Integrity | constraints, foreign keys | application-enforced |
| Cost model | capacity-based | often per-request or per-provisioned-unit |
| Best fit | complex relationships, reporting, strict integrity | massive scale, simple access paths, flexible or hierarchical data, global distribution |
- **Middle ground**: relational databases with `jsonb` (verified in 10.3) provide document storage with indexes, constraints and transactions; some NoSQL systems add SQL-like query layers and limited transactions.
- **Polyglot persistence**: a relational system of record, a cache, a search index, and one or more NoSQL stores for specific workloads, kept in sync by events or CDC.
- **Newer distributed SQL** systems aim to combine SQL and horizontal scale; evaluate their consistency and operational maturity case by case.

### How It Works
Decision procedure:
1. List access patterns, volumes, latency targets and growth.
2. Identify invariants that need transactions or constraints.
3. Decide the consistency required per flow.
4. Check whether a single relational database (with replicas, partitioning, caching) meets the requirement; if so, prefer it.
5. If not, choose the store family that matches the dominant access pattern and design keys from the patterns (10.9).
6. Define the source of truth and how other stores are fed (events, CDC, outbox, chapter 11, 11.7).

### Architecture / Internal Mechanics
```
OLTP system of record (relational) --CDC/outbox--> cache (key-value) | search index | document/wide-column read store | warehouse | graph
```
Each derived store is rebuildable from the source of truth, which limits consistency risk.

### Practical Examples
- Orders, payments and inventory with strict invariants: relational (or a NoSQL store with conditional writes/transactions if scale demands, carefully designed).
- Session and rate-limit state: key-value (Redis), rebuildable.
- User profile aggregates read as a whole at very high scale: document store.
- Event/telemetry ingestion at huge write volume with queries by device and time: wide-column or time-series.
- Relationship-heavy fraud analysis: graph projection fed from the system of record.
- Audit logging with high write volume and a single access path by key and time: a partitioned NoSQL container is a natural fit, provided partition keys, idempotent upserts and cost are designed up front.

### Trade-offs & Design Decisions
More stores mean more operational surface, more skills, more consistency edges and more failure modes; fewer stores mean less specialisation. Prefer the simplest architecture that meets measured requirements and revisit when requirements change. Document the decision, its assumptions and the revisit triggers.

### Failure / Performance Considerations
Premature NoSQL adoption without access-pattern clarity; abandoned integrity because "the database is schemaless"; dual-write inconsistencies between stores; cross-store reporting that is impossible or slow; cost surprises under per-request pricing; vendor lock-in; migrating later when patterns change; and the opposite failure, forcing a relational database to carry workloads (huge write streams, global low-latency key access) it was not designed for.

### Technical Lead Perspective
Run a lightweight architecture review for any new datastore: requirement fit, consistency analysis, operability, skills, cost at 10x, security and compliance, backup and recovery, and exit strategy. Keep a single owner of each fact (source of truth) and automate propagation. Communicate trade-offs to stakeholders in terms of delivery speed, cost and risk.

### Must Know
The comparison table; selection criteria; polyglot persistence with a source of truth; relational `jsonb` as an alternative; that valid NoSQL reasons are concrete.

### Should Know
Per-store typical use cases; CDC/outbox propagation; cost models; distributed SQL as an option.

### Deep Dive
Migration strategies between stores; consistency across derived stores; data governance across polyglot systems; evaluation methodology (workload replay, failure testing).

### Quick Revision Checklist
- [ ] Recite the comparison dimensions
- [ ] Choose a store for six workloads and justify each
- [ ] Explain polyglot persistence and the source-of-truth rule
- [ ] Argue for or against NoSQL for a given requirement

────────

## References and Verification Notes

- **Run for this chapter**:
  - **Redis 7.0.15 (real server)**: 10 threads x 1,000 `INCR` gave 10,000; `SET NX EX` lock had exactly 1 winner among 10; TTL expiry; `WATCH`/`MULTI` raising `WatchError` when the key changed; default `maxmemory-policy = noeviction`, `maxmemory = 0`.
  - **Quorum rule simulation** (N = 3, exhaustive over replica subsets): stale read possible when `R + W <= N`, impossible when `R + W > N`.
  - **DynamoDB emulator (moto 5.2.5)**: `Query` with `begins_with` and descending order with `Limit` and `LastEvaluatedKey`; `Query` without the partition key rejected; `Scan` with filter `Count 3` vs `ScannedCount 18`; reserved-word error for `total`; conditional put failure `ConditionalCheckFailedException`; GSI query (9 items); strongly consistent read on a GSI rejected; failing transaction condition raised `TransactionCanceledException` and nothing persisted; a 401 KB item rejected; a 26-item `BatchWriteItem` **accepted** by the emulator even though AWS documents a 25-request limit (the emulator does not enforce every real limit).
  - **PostgreSQL 16 `jsonb`**: containment query 28.5 ms (sequential scan) vs 0.2 ms with a GIN `jsonb_path_ops` index; JSON field aggregation; invalid JSON `22P02`; `CHECK` on JSON shape `23514`; atomic rollback of a multi-insert transaction.
- **Checked against official documentation (found via web search)**:
  - AWS DynamoDB API documentation: `BatchWriteItem` up to 25 put/delete requests and 16 MB per call; items up to 400 KB; `BatchGetItem` up to 100 items; `TransactWriteItems` up to 100 actions (AWS SDK documentation text; a third-party page quoting 25 conflicts with it). Per-partition 3,000 RCU / 1,000 WCU and the 10 GB LSI partition-key-value limit come from a third-party page only (https://dynobase.dev/dynamodb-limits/) and were not confirmed in AWS documentation.
  - Microsoft Cosmos DB partitioning documentation (https://learn.microsoft.com/azure/cosmos-db/partitioning-overview): 20 GB per logical partition; 10,000 RU/s per physical partition (hence per logical partition); hash-based partitioning; partition key values immutable; hierarchical partition keys; physical partition maximum storage 50 GB.
  - MongoDB documentation: 16 MB BSON document limit; single-document atomicity; multi-document transactions introduced in 4.0 (replica sets) and 4.2 (sharded clusters); guidance that multi-document transactions have greater performance cost and should not replace schema design; archived 3.0-era documentation says the shard key cannot be changed once set (newer versions that allow refining and resharding are noted from general knowledge, unverified).
- **Not run and not checked against documentation**: any behaviour of MongoDB, Cassandra, ScyllaDB, HBase, Bigtable, Neo4j or other graph databases, real DynamoDB or Cosmos DB services (including the five Cosmos consistency levels, DynamoDB GSI consistency in the real service, adaptive capacity, and real throttling); Redis persistence (RDB/AOF), replication and cluster behaviour; the distributed-lock safety debate; the claim that a native graph store outperforms relational joins on a given workload; all cost statements.
- The DynamoDB and Cosmos DB numbers are documented limits as of the search date and can change; confirm against current service documentation before relying on them.
