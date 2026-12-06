# Content Coverage

Legend: **Covered (draft)** = every listed subtopic appears under a topic-specific section (verified by an automated keyword check plus manual authoring; no technical review yet). **Not started** = chapter not written.

## Structure note
Chapters 1-13 are written in the per-topic structure (each topic has the full 12-part layout from the spec sample). Chapters 14-45 are not started.

## Known limitations of batch 1
- Chapters 1-10 average ~1,500 words, below the 2,000-4,000 planning guide. They cover each listed subtopic with mechanics, trade-offs, failure modes and lead-level guidance, but several (4, 5, 6, 9, 10) would benefit from deeper worked examples in a later pass.
- Chapters 1-3: code samples compiled and run on OpenJDK 21; JEP-based version claims checked against openjdk.org (see each chapter's References section). Chapter 4 (Spring): code not compiled (Spring libraries unavailable in the sandbox); one claim checked against Spring Boot 2.6 release notes. Chapter 5 (Boot): code not compiled; precedence, Boot 4 baseline and support lifecycle checked against Spring docs and InfoQ. Chapter 6 (Web/REST): Spring code not compiled; offset/keyset pagination behaviour reproduced with SQLite; Idempotency-Key draft status and Spring 7 versioning checked against sources. Chapter 7 (JPA/Transactions): isolation, locking, deadlock, idempotency and index/plan behaviours reproduced on PostgreSQL 16; Hibernate/Spring code not run. Chapter 8 (Relational DBs): constraints, indexes, joins, MVCC, locks, partitioning, streaming replication reproduced on PostgreSQL 16; other engines not tested. Chapter 9 (SQL): logical order, NULLs, CTEs, windows, ranking, plans, extended statistics, sort spill reproduced on PostgreSQL 16; other engines not tested. Chapter 10 (NoSQL): real Redis, moto DynamoDB emulator (not the real service), quorum simulation and PostgreSQL JSONB run; DynamoDB/Cosmos DB/MongoDB limits checked against official docs; MongoDB, Cassandra, graph databases not run. Chapter 11: code not compiled. Chapter 12 (Distributed Systems) and chapter 13 (Resilience): see each chapter's References section. Version-sensitive claims (Java 21/24, Spring Boot 3/4, Spring Framework 7) were written from memory and **not verified against documentation** in this batch.
- The dashboard (`index.html`, `app.js`, `styles.css`) has not been built yet.

## Chapter status

| # | Chapter | Subtopics (from spec) | Status |
|---|---|---|---|
| 1 | Java Fundamentals | JVM/JDK/JRE, bytecode, stack vs heap, JMM, GC, primitives/references, pass-by-value, ==/equals, hashCode, immutability, string pool, String/StringBuilder/StringBuffer, final, static, exceptions (hierarchy, checked/unchecked), generics, enums, records, sealed classes, Optional, functional interfaces, lambdas, streams | Covered (draft, per-topic structure) |
| 2 | Java Collections | hierarchy, List/Set/Map, ArrayList/LinkedList, HashSet/TreeSet, HashMap/LinkedHashMap/TreeMap, ConcurrentHashMap, Queue/Deque, PriorityQueue, Iterator, Comparable vs Comparator, HashMap internals, complexity, choosing a collection | Covered (draft, per-topic structure) |
| 3 | Java Concurrency | process vs thread, lifecycle, Runnable/Callable, ExecutorService, thread pools, Future, CompletableFuture, synchronization, locks, volatile, atomics, race conditions, deadlocks, starvation, thread safety, concurrent collections, parallel streams, virtual threads, best practices | Covered (draft, per-topic structure, code behaviours run on JDK 21) |
| 4 | Spring Core | IoC, DI, constructor injection, bean lifecycle, scopes, component scanning, stereotypes/@Configuration/@Bean, profiles, configuration, auto-configuration, ApplicationContext | Covered (draft, per-topic structure; code not compiled) |
| 5 | Spring Boot | architecture, starters, auto-configuration, lifecycle, configuration properties, profiles, externalized config, Actuator, health checks, logging, production and environment-specific configuration | Covered (draft, per-topic structure; code not compiled) |
| 6 | Spring Web & REST APIs | HTTP, REST, resources, methods, status codes, request lifecycle, DTOs, validation, exception handling, @ControllerAdvice, pagination, sorting, filtering, versioning, idempotency, authN, authZ, rate limiting, compatibility, documentation | Covered (draft, per-topic structure; pagination claims run on SQLite; Spring code not compiled) |
| 7 | Spring Data, JPA & Transactions | JPA, Hibernate, entity lifecycle, persistence context, relationships, lazy vs eager, N+1, JPQL, native queries, repositories, transactions, propagation, isolation, optimistic/pessimistic locking, connection pooling, DB performance | Covered (draft, per-topic structure; DB behaviour reproduced on PostgreSQL 16; Hibernate/Spring code not run) |
| 8 | Relational Databases | relational model, tables, PK, FK, constraints, normalization, denormalization, indexes, composite indexes, joins, transactions, ACID, isolation, locks, deadlocks, partitioning, replication, query optimization | Covered (draft, per-topic structure; behaviour reproduced on PostgreSQL 16 incl. replication and partitioning) |
| 9 | SQL | SELECT, WHERE, JOIN, GROUP BY, HAVING, ORDER BY, aggregation, subqueries, CTEs, window functions, ranking, pagination, optimization, execution plans | Covered (draft, per-topic structure; SQL behaviour reproduced on PostgreSQL 16) |
| 10 | NoSQL | why NoSQL, key-value, document, wide-column, graph, CAP, consistency models, MongoDB, DynamoDB, partition/sort keys, access-pattern design, SQL vs NoSQL, when to use each | Covered (draft, per-topic structure; Redis, DynamoDB emulator, quorum simulation and PostgreSQL JSONB run; docs checked for DynamoDB/Cosmos/MongoDB limits; MongoDB/Cassandra/graph not run) |
| 11 | Microservices Architecture | monolith vs microservices, service boundaries, bounded contexts, ownership, database-per-service, service communication (sync/async), API Gateway, service discovery, configuration, service versioning, distributed transactions, data consistency, deployment, common failure modes | Covered (draft) |
| 12 | Distributed Systems | distributed system characteristics, CAP, consistency, availability, partition tolerance, strong and eventual consistency, distributed transactions, two-phase commit, saga, idempotency, distributed locking, leader election, consensus concepts, network failures, timeouts, retries, partial failures | Covered (draft, per-topic structure; 2PC, in-doubt blocking, advisory-lock election, saga run on PostgreSQL 16; timeouts/idempotency run on a local HTTP server; fencing, retry amplification, clock skew, quorum are own simulations; Raft/Paxos/etcd not run) |
| 13 | Resilience & Fault Tolerance | timeout, retry, exponential backoff, circuit breaker, bulkhead, rate limiting, load shedding, graceful degradation, failover, health checks, cascading failures, retry storms, dependency failures, resilient service design | Covered (draft, per-topic structure; Java 21 HttpClient timeouts and thread-pool starvation run for real; retry, circuit breaker, token bucket, load shedding are own simulations; Resilience4j not run, defaults from Camel docs) |
| 14 | Kafka Fundamentals | see spec | Not started |
| 15 | Kafka Producers | see spec | Not started |
| 16 | Kafka Consumers | see spec | Not started |
| 17 | Kafka Advanced | see spec | Not started |
| 18 | Event-Driven Architecture | see spec | Not started |
| 19 | Docker & Containers | see spec | Not started |
| 20 | Kubernetes Fundamentals | see spec | Not started |
| 21 | Kubernetes Advanced | see spec | Not started |
| 22 | System Design Fundamentals | see spec | Not started |
| 23 | Scalability | see spec | Not started |
| 24 | Caching | see spec | Not started |
| 25 | High Availability & Disaster Recovery | see spec | Not started |
| 26 | Architecture Patterns | see spec | Not started |
| 27 | Design Principles | see spec | Not started |
| 28 | Design Patterns | see spec | Not started |
| 29 | Observability | see spec | Not started |
| 30 | Security | see spec | Not started |
| 31 | Performance Engineering | see spec | Not started |
| 32 | Technically challenging project | see spec | Not started |
| 33 | Architecture/technical decision | see spec | Not started |
| 34 | Technical disagreement | see spec | Not started |
| 35 | Technical debt | see spec | Not started |
| 36 | Production incident | see spec | Not started |
| 37 | Mentoring | see spec | Not started |
| 38 | Technical consistency | see spec | Not started |
| 39 | Delivering under constraints | see spec | Not started |
| 40 | Influence without authority | see spec | Not started |
| 41 | Decision that didn't go as planned | see spec | Not started |
| 42 | Java Coding Fundamentals | see spec | Not started |
| 43 | Data Structures | see spec | Not started |
| 44 | Problem-Solving Patterns | see spec | Not started |
| 45 | Coding Progression | see spec | Not started |
