# 12. Distributed Systems

Each topic below follows the agreed 12-part note structure on its own: Concept, Core Concepts, How It Works, Architecture / Internal Mechanics, Practical Examples, Trade-offs & Design Decisions, Failure / Performance Considerations, Technical Lead Perspective, Must Know, Should Know, Deep Dive, Quick Revision Checklist.

Topics: 12.1 Distributed System Characteristics · 12.2 Network Failures and Partial Failures · 12.3 CAP Theorem: Consistency, Availability and Partition Tolerance · 12.4 Strong and Eventual Consistency · 12.5 Timeouts and Retries · 12.6 Idempotency · 12.7 Distributed Transactions and Two-Phase Commit · 12.8 Saga Pattern · 12.9 Distributed Locking · 12.10 Leader Election · 12.11 Consensus Concepts

Verification note: behaviours below were exercised in the authoring sandbox where possible. **Real PostgreSQL 16** was used for two-phase commit, in-doubt (blocking) transactions, restart durability, leader election with advisory locks, and a saga implemented across three databases. **A local HTTP server** was used for the timeout/retry/idempotency demonstration. **Simulations of protocols** (fencing tokens, last-writer-wins with clock skew, retry amplification, majority quorums) are my own code and demonstrate the logic, not a real lock service or consensus system. Not run: Raft/Paxos implementations, etcd, ZooKeeper, Kubernetes leases, Redis-based distributed locks beyond the single-instance check in chapter 10.

────────

## 12.1 Distributed System Characteristics

### Concept
A **distributed system** is a set of independent computers that cooperate over a network to appear as one coherent system. Almost every backend service today is one: a service, its database replicas, a message broker, a cache and several downstream APIs. Distribution brings scalability, availability and locality, but it changes the rules: components fail independently, communication is slow and unreliable, and there is no single shared clock or memory.

### Core Concepts
- **Characteristics**: concurrency (many things happen at once), **no global clock**, **independent failure** of nodes and links, **no shared memory** (only message passing), heterogeneity, and no single point from which the whole state can be observed.
- **Goals**: scalability (add nodes), availability (survive failures), latency (place data near users), isolation (contain failures), and sometimes regulatory locality.
- **The eight fallacies of distributed computing**: the network is reliable; latency is zero; bandwidth is infinite; the network is secure; topology does not change; there is one administrator; transport cost is zero; the network is homogeneous. Each false assumption has caused real outages.
- **Safety and liveness**: *safety* means nothing bad happens (no two leaders, no lost committed write); *liveness* means something good eventually happens (requests complete, a leader is elected).
- **Replication and partitioning** are the two basic techniques: copy data for availability and read scale; split data for capacity and write scale.
- **State vs stateless**: stateless components scale and fail over trivially; state needs replication and consistency decisions.

### How It Works
A request crosses several machines: client to load balancer to service to database primary, with a replica, cache and downstream service involved along the way. Each hop can be slow, fail, or return a result the caller never sees. The system's behaviour is the composition of those independent behaviours, which is why correctness must be reasoned about under failure, not only on the happy path.

### Architecture / Internal Mechanics
```
client -> LB -> service A -> DB primary --replicate--> DB replica
                     |-> cache
                     `-> service B -> broker -> consumers
Every arrow is a network call that can: be slow, time out, fail, duplicate, or reorder.
```
Availability compounds multiplicatively in serial dependencies: if a request needs three components each 99.9% available, the best case is about 0.999^3, roughly 99.7%. There is no global clock, so ordering events across nodes needs logical clocks (Lamport, vector, hybrid logical clocks) or a consensus-based log rather than comparing wall-clock timestamps (12.4 shows a simulated loss caused by clock skew).

### Practical Examples
A checkout flow touching an order service, a payment provider and an inventory service has three independent failure domains; the design questions are what happens if the payment call times out after the provider charged the card (12.5, 12.6), how to keep order and inventory consistent without one transaction (12.7, 12.8), and which node performs scheduled jobs exactly once (12.9, 12.10).

### Trade-offs & Design Decisions
Distribution is a cost you accept for a requirement (scale, availability, latency, organisational independence). A single machine with a good database is simpler and often sufficient; add distribution deliberately. Prefer stateless services plus a small number of well-chosen stateful systems that handle replication and consensus for you, instead of building coordination yourself.

### Failure / Performance Considerations
Cascading failures, metastable failures (a system stuck in an overloaded state after the trigger is gone), split brain, thundering herds, retry storms, clock skew and jumps, GC pauses that look like failures, and unbounded queues hiding overload. Tail latency grows with fan-out: the more dependencies a request waits on, the more likely one is slow.

### Technical Lead Perspective
Ask for every design: what are the failure domains, what is the consistency requirement per data flow, what happens on timeout, duplication, reordering and partition, and how do we observe it? Prefer boring, proven building blocks, document the assumptions, and rehearse failure (game days, fault injection).

### Must Know
Characteristics (no shared memory or clock, independent failure); the fallacies; safety vs liveness; replication and partitioning as basic tools; availability arithmetic.

### Should Know
Logical clocks versus wall clocks; stateless vs stateful trade-offs; fan-out and tail latency.

### Deep Dive
Formal models (asynchronous, partially synchronous); failure detectors; the FLP impossibility result (no deterministic consensus in a fully asynchronous system with even one crash failure), which is why practical systems rely on timeouts and randomisation; metastable failure analysis.

### Quick Revision Checklist
- [ ] List the fallacies and a failure each causes
- [ ] Explain safety vs liveness with examples
- [ ] Compute availability of a serial dependency chain
- [ ] Explain why wall-clock ordering across nodes is unreliable

────────

## 12.2 Network Failures and Partial Failures

### Concept
In a single process a call either returns or throws. Across a network there is a third outcome: **you do not know**. A request may be lost, delayed, processed but its response lost, or processed twice. A **partial failure** is when some components fail while others keep working, and it is the defining difficulty of distributed programming.

### Core Concepts
- **Failure modes**: crash (node stops), omission (messages lost), timing (slow responses; GC or CPU pauses), network partition (nodes cannot talk), duplicate and out-of-order delivery, and **Byzantine** behaviour (arbitrary or malicious; usually out of scope for business systems).
- **Gray failure**: a component that is degraded (slow, intermittently failing) but passes health checks; harder to handle than a clean crash.
- **Asymmetric partition**: A can reach B but B cannot reach A.
- **Failure detection**: a node cannot distinguish a dead peer from a slow one; detectors use heartbeats and timeouts and are always *suspicions*, not certainties.
- **Message delivery semantics**: at-most-once (may lose), at-least-once (may duplicate), exactly-once (not achievable as pure delivery; achieved as **effectively-once** processing via at-least-once delivery plus idempotent or deduplicating processing).
- **Idempotent** operations tolerate duplicates (12.6).

### How It Works
Verified with a local HTTP server that processes a request slowly (the side effect happens, the response arrives late): the client's call with a 0.3 s timeout failed with a timeout, the client retried, and the server applied the charge **twice**. The timeout did not mean the first request failed; it only meant the client stopped waiting. The server logged an error when it tried to write the response to a connection the client had already closed (a broken pipe), a typical visible symptom of this ambiguity.

### Architecture / Internal Mechanics
```
client --request--> server  [processes] ----response X----> client (timed out earlier)
 outcomes the client cannot tell apart: request lost | server slow | server processed, response lost | server crashed mid-way
```
Because the client cannot distinguish these, every operation that crosses the network needs an explicit answer to: "if I do not get a reply, what do I do, and is it safe to repeat?"

### Practical Examples
Payment call times out: do not blindly retry a non-idempotent charge; send it with an idempotency key (12.6) or query the provider for the status of the original attempt. Message consumer crashes after processing but before acknowledging: the broker redelivers, so the handler must tolerate duplicates. Health check passes while the service returns errors slowly: treat latency and error rate as health signals, not just reachability.

### Trade-offs & Design Decisions
Fail fast with timeouts (12.5) rather than waiting forever, but accept that a timeout creates ambiguity that must be resolved by idempotency, status queries or reconciliation. Choose at-least-once delivery with idempotent consumers for most business flows; at-most-once only where loss is acceptable. Build reconciliation jobs for the cases that slip through.

### Failure / Performance Considerations
Unbounded waits holding threads and connections; duplicates causing double effects; reordering breaking assumptions; split brain after partitions heal; retries amplifying load during partial outages; health checks that do not reflect real capability; partitions where each side believes the other has failed.

### Technical Lead Perspective
Review every remote call for timeout, retry policy, idempotency and the "unknown outcome" path. Require an explicit state model for operations that can be in doubt (pending, confirmed, failed, unknown) with reconciliation, and test with injected latency, drops and partitions.

### Must Know
The three outcomes of a remote call; why timeouts create ambiguity; failure modes; delivery semantics and why exactly-once is effectively-once.

### Should Know
Gray failures; asymmetric partitions; failure detectors as suspicions; reconciliation patterns.

### Deep Dive
Phi-accrual failure detectors; two generals problem (no protocol can guarantee agreement over an unreliable channel); Byzantine fault tolerance; network chaos tooling.

### Quick Revision Checklist
- [ ] Explain why a timeout does not mean failure
- [ ] Reproduce a duplicate effect from a retry and fix it
- [ ] Explain at-least-once plus idempotency versus exactly-once
- [ ] Describe a gray failure and how to detect it

────────

## 12.3 CAP Theorem: Consistency, Availability and Partition Tolerance

### Concept
The **CAP theorem** says that when a network **partition** occurs, a distributed data system cannot be both **consistent** (linearizable) and **available** (every request to a non-failing node gets a non-error response). It is a statement about behaviour **during a partition**, and it is often misquoted as "pick any two of three". Partition tolerance is not optional: networks do fail, so the real decision is consistency versus availability when they do. Chapter 10 (10.6) treats the model and quorum arithmetic in detail; this topic explains how to apply it to system design.

### Core Concepts
- **Consistency (C)**: every read receives the most recent write or an error (linearizability), not the ACID notion of consistency.
- **Availability (A)**: every request to a non-failed node receives a response without error, though not necessarily the latest data; stricter than "high uptime".
- **Partition tolerance (P)**: the system keeps operating despite arbitrary message loss between nodes.
- **CP behaviour**: during a partition, refuse or delay requests on the side that cannot guarantee consistency (for example the minority side of a quorum).
- **AP behaviour**: keep answering on both sides and reconcile later (accepting stale reads and conflicting writes).
- **PACELC**: if there is a partition (P), choose availability or consistency (A/C); else (E), choose latency or consistency (L/C). Replication always trades latency for consistency even without failures.
- **Labels are per configuration**: most real systems let you choose per operation.

### How It Works
Two replicas, A and B, are partitioned. A client writes to A. If a client then reads from B: a CP system makes B refuse (or wait) because it cannot confirm it has the latest value; an AP system lets B answer with its older value. After the partition heals, an AP system must merge divergent writes using a conflict-resolution rule (last-writer-wins, vector clocks, CRDTs, application logic).

### Architecture / Internal Mechanics
```
        partition
  [A: has write X] |  [B: does not]
  CP: B returns error/blocks       (consistent, not available on B)
  AP: B returns old value          (available, not consistent)
```
Quorum systems encode the choice: with replication factor N, write quorum W and read quorum R, `R + W > N` forces overlap so a read sees the latest acknowledged write (simulated in chapter 10: stale reads possible exactly when `R + W <= N` for N = 3). Consensus-based systems (12.11) choose consistency: only the side holding a majority makes progress.

### Practical Examples
Account balances and inventory reservation usually need CP behaviour (reject or queue during partitions). A social feed, product catalogue cache or "like" counter can be AP. Within one product the choice varies by feature: show possibly stale product details while requiring strongly consistent stock decrement at checkout.

### Trade-offs & Design Decisions
CP gives simple reasoning but reduces availability in partitions and costs latency across regions. AP stays available and low-latency but needs conflict resolution and tolerance of anomalies. Choose the weakest consistency that preserves the business invariant, per data flow, and make the user-visible behaviour explicit (pending states, retries, "eventually shows").

### Failure / Performance Considerations
Assuming a database labelled "CP" or "AP" behaves that way under all settings; hidden AP behaviour (async replication) in components assumed strongly consistent; conflict resolution that silently discards data; partitions that isolate a leader (old leader still serving) causing split brain without fencing; cross-region strong consistency causing latency spikes and unavailability during region isolation.

### Technical Lead Perspective
For each data flow record the required consistency, the datastore's actual guarantee under the configured settings, the partition behaviour, and the compensating logic. Do not rely on vendor labels; test with induced partitions and replica lag.

### Must Know
CAP stated correctly (consistent or available during a partition); not "pick two"; CAP consistency is linearizability; PACELC; per-flow decisions.

### Should Know
CP vs AP behaviours; quorum overlap; conflict resolution options; examples of each choice.

### Deep Dive
Linearizability vs serializability; formal proof by Gilbert and Lynch; harvest and yield trade-offs; CRDTs; multi-region design patterns.

### Quick Revision Checklist
- [ ] State CAP precisely and correct the "pick two" misconception
- [ ] Describe CP and AP behaviour in a partition with an example
- [ ] Explain PACELC and the latency trade-off without partitions
- [ ] Choose CP or AP for five features

────────

## 12.4 Strong and Eventual Consistency

### Concept
**Strong consistency** (linearizability) makes a replicated system behave as if there were a single copy and operations took effect instantaneously at one point in real time: after a write completes, every subsequent read sees it. **Eventual consistency** only guarantees that if updates stop, all replicas converge; in the meantime reads may be stale or differ between replicas. Between them lie useful intermediate guarantees.

### Core Concepts
- **Linearizable (strong)**, **sequential**, **causal**, **session guarantees** (read-your-writes, monotonic reads, monotonic writes, writes-follow-reads), **eventual**.
- **Serializability** is a *transaction* isolation property; linearizability is a *single-object recency* property; "strict serializability" combines both.
- **Staleness bounds**: bounded staleness (at most K versions or T time behind).
- **Convergence** requires a deterministic conflict-resolution rule when writes conflict: last-writer-wins (LWW), vector clocks plus application merge, or **CRDTs** (data types designed to merge without conflict).
- **Anti-entropy** mechanisms (read repair, background repair, Merkle trees) converge replicas.
- **Replication styles**: single-leader (strong consistency possible via the leader; async followers lag), multi-leader and leaderless (quorum) designs.

### How It Works
Verified earlier on PostgreSQL 16 (chapter 8, 8.9): with asynchronous streaming replication, a row committed on the primary was **not visible on the replica** while replay was paused (primary 2 rows, replica 1 row) and appeared after replay resumed, a concrete eventual-consistency window. A simulation here shows the danger of **last-writer-wins with clock skew**: node A wrote at time T+10; node B performed a *later* write in real time, but its clock ran 5 seconds behind, so it carried a smaller timestamp; the merge kept A's earlier write and **silently discarded B's later one**.

### Architecture / Internal Mechanics
```
Strong:    write acknowledged only when a quorum/leader+sync replicas have it; reads go to the leader or use a quorum overlap
Eventual:  write acknowledged by one replica; others updated asynchronously; conflicts merged by rule
Session:   route a user's reads to a replica that has seen their last write (token/LSN/timestamp), or to the primary
```
Wall-clock timestamps are unreliable for ordering (skew, jumps from NTP corrections). Logical clocks (Lamport counters), vector clocks and hybrid logical clocks give ordering that does not depend on synchronised physical time; some systems use specialised clock hardware and bounded uncertainty to provide external consistency.

### Practical Examples
Read-your-writes after profile update: read the primary for a short window or until the replica's replay position passes the write's position. A shopping cart merged across replicas (union of items) tolerates concurrent updates; a bank balance does not and needs a single serialisation point. Counters can be CRDTs (grow-only or PN-counters) to avoid conflicts.

### Trade-offs & Design Decisions
Strong consistency costs latency (coordination across replicas or regions), reduces availability under partitions, and limits write throughput; eventual consistency scales and stays available but moves complexity into the application and the product (users may see stale data or conflicts). Use strong consistency for invariants (money, uniqueness, inventory) and eventual for derived or tolerant data (feeds, caches, analytics). LWW is simple but loses data under concurrency and skew; prefer version vectors, CRDTs or explicit merge when data loss is unacceptable.

### Failure / Performance Considerations
Read-after-write anomalies; users seeing time go backwards (non-monotonic reads from different replicas); lost updates from LWW and clock skew; unbounded replica lag; conflicting concurrent writes producing divergent copies; assuming a "strongly consistent" setting applies to all operations or indexes (for example secondary indexes that are eventually consistent).

### Technical Lead Perspective
Document the consistency model of each datastore and flow; define staleness tolerance in product terms; require idempotency and conflict handling for eventually consistent paths; avoid wall-clock LWW for anything valuable; test read-after-write behaviour against replicas.

### Must Know
Strong vs eventual; linearizability vs serializability; read-your-writes and monotonic reads; the risk of LWW and clock skew.

### Should Know
Causal consistency; CRDTs; anti-entropy; session tokens for replica routing.

### Deep Dive
Hybrid logical clocks; TrueTime-style bounded uncertainty; vector clock growth; consistency checking (linearizability checkers, Jepsen testing).

### Quick Revision Checklist
- [ ] Define the consistency models from strong to eventual
- [ ] Explain how LWW with clock skew loses a write
- [ ] Describe a read-your-writes mechanism over replicas
- [ ] Decide strong vs eventual for four data types

────────

## 12.5 Timeouts and Retries

### Concept
A **timeout** bounds how long a caller waits for a response; a **retry** repeats a failed or timed-out request. Together they are the first line of defence against slow or failing dependencies, and also one of the most common ways a system makes an outage worse. Chapter 13 covers the resilience patterns built on them (circuit breakers, bulkheads, load shedding); this topic covers the distributed-systems semantics.

### Core Concepts
- **Timeout types**: connect, read/response, overall request **deadline**; set at every network boundary (HTTP clients, database drivers, message clients, gateways).
- **Deadline propagation**: pass the remaining time budget downstream so a deep call chain does not do work for a caller that has already given up.
- **Retry policy**: which errors are retried (transient, idempotent-safe), maximum attempts, **exponential backoff** with **jitter** (randomised delay), maximum delay, and a **retry budget** (cap retries as a fraction of traffic).
- **Idempotency requirement**: retry only operations that are idempotent or protected with an idempotency key (12.6).
- **Hedged requests**: send a duplicate request after a delay to cut tail latency (only for safe, idempotent reads).
- **Amplification**: retries at several layers multiply.

### How It Works
Retry amplification measured (counting calls that reach a failing backend, with up to 3 attempts per layer): **3 layers each retrying 3 times produced 27 backend calls for one user request; 4 layers produced 81; retrying only at the edge produced 3.** With real traffic that multiplication can turn a partial outage into a total one. The earlier local-server demonstration (12.2) showed the other danger: the timeout fired while the server was still working, so the retry duplicated the side effect.

### Architecture / Internal Mechanics
```
delay_n = min(cap, base * 2^n) then randomised (full jitter: random(0, delay_n))
retry only if: transient error AND operation idempotent AND attempts < max AND budget available AND deadline not exceeded
```
Without jitter, many clients that failed together retry together (synchronised retry waves). Timeouts should be derived from observed latency percentiles (for example slightly above the dependency's p99 under normal load) and must be shorter than the caller's own deadline; otherwise queues and threads fill with doomed requests.

### Practical Examples
```java
// illustrative policy (library-independent)
Retry retry = Retry.of("payments", RetryConfig.custom()
    .maxAttempts(3)
    .waitDuration(Duration.ofMillis(100))
    .intervalFunction(IntervalFunction.ofExponentialRandomBackoff(100, 2.0, 0.5))
    .retryOnException(e -> e instanceof IOException || e instanceof TimeoutException)
    .build());
```
Timeouts everywhere: HTTP client connect 500 ms and read 2 s, database query timeout, message-producer `delivery.timeout.ms`, gateway timeout aligned with downstream timeouts. Idempotent GET can be retried by the client; POST needs an idempotency key.

### Trade-offs & Design Decisions
Short timeouts protect resources but cause false failures when latency spikes; long timeouts hold resources and amplify queues. Retries improve success on transient faults but increase load and latency; limit them, retry at one layer (usually closest to the caller that owns the idempotency decision), and add budgets and circuit breakers. Prefer failing fast and degrading gracefully over waiting.

### Failure / Performance Considerations
Retry storms and metastable failures; missing timeouts exhausting thread pools; timeouts longer than upstream deadlines; retrying non-idempotent operations; synchronised retries without jitter; retrying errors that will never succeed (4xx validation); hedging overload; timeouts that fire while work continues (resource still consumed server-side).

### Technical Lead Perspective
Publish platform defaults (timeouts, retry counts, backoff, jitter, budgets), enforce them in shared client libraries or the mesh, require a documented timeout hierarchy per request path, and monitor retry rates and timeouts as leading indicators. Load-test with injected slowness to find amplification.

### Must Know
Timeouts at every boundary; the ambiguity they create; exponential backoff with jitter; retry only idempotent operations; amplification across layers.

### Should Know
Deadline propagation; retry budgets; hedged requests; timeout selection from percentiles.

### Deep Dive
Adaptive concurrency limits; metastable failure dynamics; server-side cancellation; token-bucket retry throttling.

### Quick Revision Checklist
- [ ] Compute backend calls from layered retries
- [ ] Write a retry policy with backoff, jitter, and limits
- [ ] Explain deadline propagation
- [ ] List what must not be retried

────────

## 12.6 Idempotency

### Concept
An operation is **idempotent** if performing it many times has the same effect as performing it once. Because networks force retries and brokers redeliver (12.2, 12.5), idempotency is the main tool for turning *at-least-once* delivery into **effectively-once** processing. Chapter 6 (6.8) covers the HTTP API view; this topic covers the general mechanisms across APIs, messaging and workflows.

### Core Concepts
- **Naturally idempotent**: setting a value (`PUT`, `SET x = 5`), deleting by key, upsert by unique key.
- **Not idempotent**: appending, incrementing (`balance = balance + 10`), creating with generated ids, sending an email.
- **Idempotency key**: a client- or producer-generated unique id of one logical operation; the receiver records it with the result.
- **Deduplication store**: a table or cache of processed keys, with a **unique constraint** to resolve races, and a retention window longer than the longest retry or redelivery interval.
- **Inbox/outbox**: record processed message ids in the same transaction as the business effect (inbox); publish events via the transactional outbox (chapter 11, 11.7).
- **Versioned or conditional writes**: `WHERE version = ?`, compare-and-set; ignore stale or duplicate updates.
- **Exactly-once** as a property of the *effect*, achieved by at-least-once delivery plus idempotent processing.

### How It Works
Verified: with the same slow-server scenario as 12.2, sending the request with an `Idempotency-Key` header made the retry return the stored result and the server applied the charge **once**; without the key it applied it twice. In PostgreSQL (chapters 7 and 8), ten concurrent `INSERT ... ON CONFLICT DO NOTHING` statements on one key gave exactly one winner, which is the race-safe core of a deduplication store.

### Architecture / Internal Mechanics
```
receive(key, request):
  BEGIN
    inserted = INSERT INTO processed(key) VALUES (key) ON CONFLICT DO NOTHING   -- unique constraint decides the race
    if inserted: perform business effect (same transaction); store result
    else:        load and return stored result (no second effect)
  COMMIT
```
The key insertion and the business effect must commit atomically; otherwise a crash between them either repeats the effect or loses it. Effects on external systems (email, payment provider) cannot join the database transaction, so use the provider's own idempotency keys, or record intent first and execute through a retried, idempotent worker.

### Practical Examples
```sql
CREATE TABLE processed_messages (message_id text PRIMARY KEY, processed_at timestamptz DEFAULT now(), result jsonb);
-- consumer: INSERT ... ON CONFLICT DO NOTHING; if no row inserted -> duplicate, skip.
-- state-based alternative: UPDATE orders SET status='PAID' WHERE id=? AND status='PENDING'   (re-running does nothing)
```
Turning an increment into an idempotent update: store events keyed by id and compute the balance, or write `SET balance = :new WHERE version = :v` rather than `balance = balance + 10`.

### Trade-offs & Design Decisions
Idempotency keys give strong safety at the cost of a store and retention management; natural idempotency (state-based updates, upserts) costs nothing but is not always possible. Scope keys per client or tenant to prevent cross-user leaks. Choose retention from the maximum redelivery and retry window; expire old keys.

### Failure / Performance Considerations
Check-then-insert races without a unique constraint; dedupe store and effect in different transactions; keys reused with different payloads (detect with a request fingerprint); unbounded store growth; duplicates outside the retention window; treating idempotency as protection against all anomalies (it does not fix ordering or lost updates); compensating actions that are not themselves idempotent.

### Technical Lead Perspective
Classify operations by idempotency, standardise the key format and store in shared infrastructure, require idempotent consumers for every at-least-once source, define retention, and test with duplicate, reordered and concurrent deliveries.

### Must Know
Definition and examples; idempotency keys and the unique-constraint pattern; atomicity of the dedupe record with the effect; effectively-once.

### Should Know
State-based and versioned writes; inbox/outbox; fingerprinting; retention sizing.

### Deep Dive
Idempotent producers and transactions in brokers (chapter 17); deduplication windows in stream processors; idempotence of compensations; commutative and CRDT operations.

### Quick Revision Checklist
- [ ] Classify five operations as naturally idempotent or not
- [ ] Implement a race-safe dedupe with a unique constraint
- [ ] Explain why the key and effect share a transaction
- [ ] Define effectively-once

────────

## 12.7 Distributed Transactions and Two-Phase Commit

### Concept
A **distributed transaction** updates data in more than one independent resource (databases, queues) so that either all updates take effect or none do. The classic protocol is **two-phase commit (2PC)**: a **coordinator** first asks every participant to **prepare** (vote), and only if all vote yes does it tell them to **commit**. 2PC gives atomicity across resources, but it blocks when the coordinator fails and it lowers availability, which is why microservice architectures generally avoid it (chapter 11, 11.7) in favour of sagas and outboxes.

### Core Concepts
- **Participants** (resource managers) and a **coordinator** (transaction manager).
- **Phase 1 (prepare/vote)**: each participant makes its changes durable but not yet visible, holds its locks, and votes *yes* (it promises it can commit) or *no*.
- **Phase 2 (commit or abort)**: the coordinator logs its decision, then tells all participants to commit (if all voted yes) or abort.
- **In-doubt (uncertain) state**: after voting yes, a participant cannot unilaterally commit or abort; it must wait for the coordinator's decision.
- **Standards**: XA (X/Open) and Java's JTA implement 2PC across databases and JMS brokers.
- **Three-phase commit** reduces blocking under strong timing assumptions but is rarely used; **consensus-replicated 2PC** (the coordinator or participants replicated with Paxos/Raft, as in some distributed SQL systems) removes the single point of failure.

### How It Works
Verified on real PostgreSQL 16 across two databases using `PREPARE TRANSACTION`:
- **Success path**: each database executed its update and `PREPARE TRANSACTION`; after phase 1 other sessions still saw the old balances (100 and 0); after `COMMIT PREPARED` on both, the balances became 70 and 30 (a 30-unit transfer applied atomically across both).
- **A participant votes no**: database B's update violated a `CHECK` constraint, so it could not prepare (SQLSTATE `23514`); the coordinator then issued `ROLLBACK PREPARED` on database A, leaving both balances unchanged.
- **Identifier rule**: prepared-transaction identifiers are unique across the whole cluster in PostgreSQL, so a real coordinator assigns one per participant (for example `xfer1_a`, `xfer1_b`).
- **Prerequisite**: `max_prepared_transactions` defaults to 0 (observed) and must be raised (it required a server restart) before `PREPARE TRANSACTION` works.

### Architecture / Internal Mechanics
```
Coordinator                 Participant A            Participant B
  |--prepare------------------->|                        |
  |--prepare-------------------------------------------->|
  |<--vote yes (changes durable, locks held)--|           |
  |<--vote yes-------------------------------------------|
  |  [log decision: COMMIT]                                |
  |--commit-------------------->|                          |
  |--commit---------------------------------------------->|
```
**Blocking** (verified): after a participant prepared a transaction that updated a row, and the "coordinator" did not send phase 2, another session's `UPDATE` of that row failed with a lock timeout (`55P03`). After the participant's **server was restarted**, the prepared transaction was **still present** (prepared transactions are durable) and the row was **still locked** (the second `UPDATE` again timed out) until the coordinator finally issued `ROLLBACK PREPARED`, after which the other session proceeded. An in-doubt participant therefore holds locks, possibly indefinitely, until it hears the decision.

### Practical Examples
A JTA transaction updating an order database and publishing a JMS message uses XA so both commit or neither does (the message appears only if the database commit succeeds). In PostgreSQL, `PREPARE TRANSACTION` is the participant side; PostgreSQL's documentation positions it for use by an external transaction manager rather than by applications directly (from documentation knowledge, not verified here). Alternatives for the same need: the **transactional outbox** (write the event in the same local transaction and publish it afterwards), sagas (12.8), or avoiding the cross-resource update by redesigning ownership boundaries.

### Trade-offs & Design Decisions
| Option | Atomicity | Availability | Complexity |
|---|---|---|---|
| 2PC / XA | strong across resources | participants block on coordinator failure; locks held through both phases | coordinator, recovery logs, resource support |
| Saga | eventual, compensating | high | compensation design, no isolation |
| Outbox + idempotent consumer | atomic local write + reliable publish | high | relay, duplicates tolerated |
2PC suits a small number of homogeneous, reliable resources under one administrative domain (for example two databases in a data centre) where strong atomicity is a hard requirement; it fits poorly across services, across networks with failures, or with brokers and databases that do not support it. It also lengthens transactions (locks held across a network round trip plus decision logging), reducing throughput.

### Failure / Performance Considerations
Coordinator crash after prepare leaves participants in doubt, holding locks and blocking other work (verified); heuristic decisions (an operator forces commit or rollback on a participant) can break atomicity; orphaned prepared transactions accumulate and bloat or block (monitor `pg_prepared_xacts`); latency of two round trips plus log forces; lock contention; coordinator recovery complexity; unsupported participants (many cloud services and brokers).

### Technical Lead Perspective
Default to avoiding distributed transactions: redesign boundaries so one service owns each invariant, use outbox and sagas for cross-service flows, and use 2PC only with a clear need, a proven transaction manager, monitoring for in-doubt transactions, and a recovery runbook. Document which resources support XA.

### Must Know
Two phases and the coordinator's role; why 2PC blocks; in-doubt state and held locks; why microservices avoid it; alternatives (saga, outbox).

### Should Know
XA/JTA; heuristic outcomes; three-phase commit's limits; consensus-replicated 2PC in distributed SQL.

### Deep Dive
Coordinator logging and recovery; presumed-abort optimisations; Paxos Commit; Spanner-style 2PC over Paxos groups; operational handling of orphaned prepared transactions.

### Quick Revision Checklist
- [ ] Walk through both phases and the failure of each participant
- [ ] Explain exactly why 2PC blocks and what is held
- [ ] Compare 2PC, saga and outbox
- [ ] Name signs of orphaned prepared transactions and how to resolve them

────────

## 12.8 Saga Pattern

### Concept
A **saga** achieves a business operation spanning several services by a sequence of **local transactions**, each committing independently, with **compensating transactions** that semantically undo completed steps if a later step fails. Sagas trade atomicity and isolation for availability and loose coupling: there is no global lock, the system is briefly in intermediate states, and failure handling is explicit business logic.

### Core Concepts
- **Local transaction per step** (reserve stock, charge payment, confirm order).
- **Compensating transaction**: a business-level undo (release stock, refund), not a database rollback; it can also fail and must be retried until it succeeds; some actions cannot be undone (a sent email), which are placed last or made reversible by design.
- **Coordination styles**: **orchestration** (a coordinator/state machine tells each service what to do and handles failure) and **choreography** (services react to each other's events; no central controller).
- **Pivot transaction**: the step after which the saga must complete forward (point of no return); steps before it need compensations, steps after must be retryable.
- **Semantic locks/state flags**: mark records as "pending" so other transactions know they are mid-saga.
- **ACD, not ACID**: sagas provide atomicity (eventually), consistency and durability but **no isolation**: other transactions can observe intermediate states.
- **Idempotent steps and compensations**, correlated by a saga id.

### How It Works
Implemented and run against real PostgreSQL 16 with three separate "service" databases (orders, stock, payments), orchestrated in code (my own demonstration implementation):
- **Success** (saga `s1`, quantity 3, amount 50): order created as `PENDING`, stock reserved (10 to 7), payment recorded, order set to `CONFIRMED`.
- **Failure and compensation** (saga `s2`, quantity 4, amount 500): stock reserved, payment **declined**, so the orchestrator released the reservation and set the order `CANCELLED`; stock returned to 7 and only `s1` had a charge.
- **Idempotent compensation**: calling the release step twice more left stock at 7.
- **Idempotent retry**: re-running saga `s1` after it had succeeded left stock at 7 (reservation and charge keyed by saga id with `ON CONFLICT DO NOTHING`).

### Architecture / Internal Mechanics
```
Orchestrated:  Orchestrator -> reserve stock -> charge payment -> confirm order
                     on failure at step k: run compensations for steps k-1..1 in reverse, each retried until success
Choreographed: OrderCreated -> (Stock) StockReserved -> (Payment) PaymentCompleted -> (Order) Confirmed
                     failures publish events that trigger compensations (PaymentFailed -> Stock releases)
State: persisted saga log/state machine so the saga resumes after a crash
```
The orchestrator must itself be durable: it persists each step's state and uses the outbox so that "step done" and "next command sent" are atomic. Compensation order is the reverse of execution order, and compensations must not depend on information that is no longer available.

### Practical Examples
Order placement: create order (pending) -> reserve stock -> authorise payment -> confirm. Travel booking: flight, hotel, car; cancel each on failure. Provisioning: create tenant, create database, configure DNS; compensations delete resources. Frameworks and engines: workflow engines (Temporal, Camunda, AWS Step Functions) or libraries (Axon, Eventuate) implement durable orchestration; hand-rolled state machines with a database and an outbox also work.

### Trade-offs & Design Decisions
| | Orchestration | Choreography |
|---|---|---|
| Visibility | central, explicit flow, easy to monitor and test | flow implicit in event handlers |
| Coupling | services coupled to the orchestrator | loosely coupled, but cyclic event dependencies can grow |
| Complexity | orchestrator logic and its durability | harder to understand as steps increase |
Choose orchestration for complex or long flows needing timeouts and visibility; choreography for short, simple reactions. Handle lack of isolation with semantic locks, versioning, commutative operations, or re-reading and re-validating; accept and communicate intermediate states in the product ("pending").

### Failure / Performance Considerations
Compensation failing or being impossible; duplicate events and commands without idempotency; out-of-order events; lost orchestrator state; half-finished sagas left stuck (need timeouts, dead-letter handling and manual repair tools); dirty reads of intermediate states by other transactions; cyclic dependencies in choreography; long-running sagas holding semantic locks; lack of observability across steps.

### Technical Lead Perspective
Model each flow explicitly (steps, compensations, pivot, timeouts, failure of compensation), require idempotency and correlation ids, build tooling for inspecting and repairing stuck sagas, add metrics (saga duration, failure and compensation rates), and test every failure point, including crashes between steps. Decide per flow how the business tolerates intermediate states.

### Must Know
Local transactions plus compensations; orchestration vs choreography; no isolation; idempotent steps and compensations; need for durable saga state; why sagas replace 2PC in microservices.

### Should Know
Pivot transactions; semantic locks; handling failed compensations; outbox integration; workflow engines.

### Deep Dive
Formal saga theory (Garcia-Molina and Salem); countermeasures for isolation anomalies; saga state machine design; event sourcing with sagas; timeouts and escalation.

### Quick Revision Checklist
- [ ] Design a three-step saga with compensations and name the pivot
- [ ] Explain why sagas lack isolation and one mitigation
- [ ] Compare orchestration and choreography
- [ ] Explain how to make compensations idempotent

────────

## 12.9 Distributed Locking

### Concept
A **distributed lock** gives mutual exclusion across processes on different machines, for example "only one node runs this job" or "only one writer updates this resource". It is much harder than an in-process lock because the lock holder can pause, crash or be partitioned *while believing it still holds the lock*. Distributed locks are best used for **efficiency** (avoid duplicate work) and only with extra safeguards for **correctness**.

### Core Concepts
- **Lease/TTL**: the lock expires automatically after a time so a crashed holder does not block everyone forever.
- **The unsafe pause problem**: a holder stalls (GC pause, VM freeze, network delay) longer than its lease, the lock is granted to another client, and the first client resumes and acts as though it still holds the lock.
- **Fencing token**: a monotonically increasing number issued with each lock grant; the protected resource rejects operations carrying a token older than the highest it has seen.
- **Lock services**: ZooKeeper/etcd/Consul (consensus-backed, ephemeral nodes or leases), database locks (row locks, `SELECT ... FOR UPDATE`, **advisory locks**), Redis (`SET key value NX PX ttl`), Kubernetes Lease objects.
- **Single-instance Redis lock**: atomic acquire with `SET NX EX`; the multi-node Redlock algorithm is debated for safety.
- **Session-bound locks**: released when the holder's connection or session dies.

### How It Works
Verified:
- **Redis** (real server, chapter 10): among 10 concurrent clients issuing `SET lock <owner> NX EX 5`, exactly one acquired the lock.
- **PostgreSQL advisory lock** (real): the first connection's `pg_try_advisory_lock(4242)` returned true; a second connection's returned false while the first held it; after the first connection was closed, the second acquired it, so session-scoped locks are released automatically when the holder dies.
- **Fencing** (simulation of the protocol with my own lock service and resource, not a production lock): client A obtained token 1 with a 0.2 s lease and stalled for 0.3 s; client B obtained token 2 and wrote; when A resumed and wrote, a resource **without** fencing accepted A's stale write and ended with A's value, while a resource **with** fencing rejected it (`stale token 1 < 2`) and kept B's value.

### Architecture / Internal Mechanics
```
Client A: acquire(token 1, lease 0.2s) ---- pause (GC/partition) ----> write(token 1)   <- stale
Client B: ................ lease expired -> acquire(token 2) -> write(token 2) accepted
Resource: remembers max token seen; rejects token < max  => safe even though the lease expired
```
Safety therefore comes from the **resource** checking the token, not from the lock service's promise of exclusivity. Timing assumptions (leases, clocks, bounded pauses) cannot make a lock safe by themselves in an asynchronous system.

### Practical Examples
Scheduled job on N instances: acquire a lock (database advisory lock, ShedLock-style table lock, or a Kubernetes Lease) before running; if the job is idempotent, a rare double execution is harmless. Resource update: prefer **optimistic concurrency** (`UPDATE ... WHERE version = ?`) or a **unique constraint** over a lock. For correctness-critical exclusivity use a consensus-backed service with fencing tokens, and have the protected store enforce them.

### Trade-offs & Design Decisions
Avoid distributed locks where an alternative exists: idempotent operations, optimistic concurrency, unique constraints, partitioning work so each key has one owner (for example Kafka partitions assign a key to one consumer), or leader election (12.10). Use locks for efficiency with a lease and idempotent work; add fencing for correctness. A database lock is simple and reliable when all contenders already use that database but ties availability to it. Redis single-instance locks are fast but lose locks on failover (asynchronous replication) and are unsafe for correctness without fencing.

### Failure / Performance Considerations
Lease expiry during a long operation (holder continues unaware); clock jumps affecting leases; lock service partition or failover; lost lock after cache failover; thundering herd on release; deadlocks from multiple locks; forgotten releases; holders crashing with long TTLs delaying recovery; locks guarding non-idempotent external effects.

### Technical Lead Perspective
Challenge every proposed distributed lock: can idempotency, a constraint, optimistic concurrency or key-ownership remove the need? If a lock remains, state whether it is for efficiency or correctness, choose the backing system accordingly, set leases from measured pause distributions, require fencing tokens for correctness uses, and monitor lock wait and expiry rates.

### Must Know
Why distributed locks are hard (pause, lease expiry); lease/TTL; fencing tokens; efficiency vs correctness; alternatives (optimistic concurrency, unique constraints).

### Should Know
Advisory locks and session-bound release; Redis `SET NX PX` semantics and failover limits; ZooKeeper/etcd lock recipes; Kubernetes Lease.

### Deep Dive
The Redlock safety debate (clock-assumption critique versus the algorithm's author's response); linearizable lock services; ZooKeeper ephemeral sequential nodes; consensus and fencing in storage systems.

### Quick Revision Checklist
- [ ] Explain the stalled-holder scenario and how fencing fixes it
- [ ] Choose a lock backing store for an efficiency use and a correctness use
- [ ] Replace a lock with optimistic concurrency in an example
- [ ] State what a TTL does and does not guarantee

────────

## 12.10 Leader Election

### Concept
**Leader election** selects one node among several to perform a role that must have a single owner at a time: the write primary of a replicated database, the singleton scheduler, the controller of a cluster, the owner of a partition. It lets a system have one decision-maker without a permanent single point of failure, because when the leader fails another node takes over. The hard parts are detecting failure correctly and ensuring the old leader cannot keep acting (avoiding **split brain**).

### Core Concepts
- **Election mechanisms**: consensus protocols (Raft, Paxos, ZAB) where the leader is chosen by majority vote in numbered **terms/epochs**; lock/lease-based election using a coordination service (ZooKeeper ephemeral nodes, etcd leases, Kubernetes `Lease` objects, database advisory locks); simple rank-based algorithms (bully, ring) in small trusted clusters.
- **Lease**: leadership is valid for a limited time and must be renewed (heartbeat).
- **Epoch/term/fencing token**: a monotonically increasing number identifying a leadership period; followers and resources reject commands from older epochs.
- **Split brain**: two nodes both act as leader (for example after a partition, or after a leader stalls past its lease).
- **Failure detection** by timeouts: trade-off between fast failover (short timeouts, false positives) and stability (long timeouts, slow failover).
- **Leader's responsibilities**: serialise writes, assign work, or hold the authoritative state; followers redirect or replicate.

### How It Works
Verified with a real PostgreSQL 16 advisory lock as an election primitive: node 1's `pg_try_advisory_lock(4242)` returned true (leader); node 2's returned false while node 1 held it (follower); when node 1's connection was closed (simulating node death), node 2's next attempt returned true, so leadership moved automatically because session-scoped advisory locks are released with the session. In a consensus system the same outcome follows from votes: a follower that stops hearing the leader's heartbeats becomes a candidate, increments the term, and wins if a majority votes for it.

### Architecture / Internal Mechanics
```
Raft-style: follower --(no heartbeat within election timeout)--> candidate (term+1) --majority votes--> leader
Lease-based: node tries to create/renew lease key with TTL; holder renews before expiry; on expiry another node acquires
Fencing: every action carries (term/epoch); stores and followers reject lower epochs, so a stale leader cannot corrupt state
```
Leadership correctness requires that two leaders never act on the same state concurrently; with leases alone a paused leader can resume and act (12.9), so systems pair elections with fencing or with quorum-based writes (a leader that cannot reach a majority cannot commit).

### Practical Examples
Kubernetes controllers and many operators use a `Lease` object for leader election so only one replica reconciles. Database failover tools (Patroni with etcd or Consul, managed cloud databases) elect a new primary and fence the old one. Kafka (KRaft) uses a Raft-based controller quorum and per-partition leaders. In application code, a simple pattern for "exactly one scheduler" is a database advisory lock held by the active instance, with all others retrying periodically, plus idempotent jobs for safety.

### Trade-offs & Design Decisions
Use an existing consensus-backed service (etcd, ZooKeeper, a managed database's election) instead of implementing election yourself. Database-lock election is simple and adequate when a shared database is already a dependency, but the database becomes critical for liveness. Tune timeouts to the environment: aggressive timeouts cause flapping leadership under GC pauses or network jitter; conservative ones lengthen outages. Always pair leadership with fencing for resources that must not see two writers.

### Failure / Performance Considerations
Split brain from lease expiry or partitions; flapping leadership (frequent re-elections); long failover when timeouts are conservative; election storms; a minority partition electing a leader without quorum in naive implementations; clients caching the old leader's address; stale leader continuing background work; coordinator service outage making leadership impossible; thundering herd of followers contacting the coordinator.

### Technical Lead Perspective
Decide who owns leadership (platform election service vs application code), document failover time targets and tested behaviour, require fencing for leader-owned resources, instrument leadership changes, and rehearse failover (kill the leader, partition it, pause it). Avoid inventing election algorithms.

### Must Know
Purpose of leader election; lease/heartbeat mechanism; epoch/term and fencing; split brain; consensus vs lock-based election.

### Should Know
Raft election in outline; database advisory-lock election; Kubernetes Lease; timeout trade-offs.

### Deep Dive
Raft election timeout randomisation and log up-to-date checks; leader leases and read optimisations; Paxos variants; multi-region leaders; fencing in storage systems.

### Quick Revision Checklist
- [ ] Describe lease-based and consensus-based election
- [ ] Explain split brain and how fencing prevents harm
- [ ] Choose an election approach for a singleton job and for a database primary
- [ ] Describe timeout trade-offs

────────

## 12.11 Consensus Concepts

### Concept
**Consensus** is the problem of getting a group of nodes, some of which may fail, to agree on a value (or on an ordered log of values) so that all non-failed nodes decide the same thing. It is the foundation of strongly consistent replication, leader election, configuration stores, locks and distributed transactions. Production consensus protocols include **Paxos** (and Multi-Paxos), **Raft**, **ZAB** (ZooKeeper) and **Viewstamped Replication**.

### Core Concepts
- **Properties**: *agreement* (no two nodes decide differently), *validity* (the decided value was proposed), *termination/liveness* (non-faulty nodes eventually decide).
- **FLP impossibility**: in a fully asynchronous network, no deterministic consensus protocol can guarantee termination if even one node may crash. Practical protocols keep **safety** always and obtain **liveness** under partial synchrony (timeouts, randomised elections).
- **Majority quorums**: decisions need acknowledgement from a majority of the `N` nodes, so two decisions always overlap in at least one node. A cluster of `N = 2f + 1` nodes tolerates `f` crash failures.
- **Replicated log / state machine replication**: nodes apply the same ordered commands to identical deterministic state machines.
- **Raft in outline**: leader election in terms; the leader appends client commands to its log and replicates them; an entry is **committed** when stored on a majority; followers apply committed entries in order; log-matching and election restrictions preserve safety.
- **Where it appears**: etcd (Raft), ZooKeeper (ZAB), Consul (Raft), Kafka KRaft controllers (Raft-based), CockroachDB and others (Raft per range), Spanner (Paxos).
- **Crash-fault vs Byzantine**: these protocols tolerate crashes and message loss, not malicious nodes (Byzantine fault tolerance needs `3f + 1` nodes).

### How It Works
Simulated exhaustively over live-node subsets (a calculation of the majority rule, not a consensus implementation): `N = 3` tolerates **1** failure, `N = 4` tolerates **1**, `N = 5` tolerates **2**, `N = 7` tolerates **3**. An even-sized cluster tolerates no more failures than the next smaller odd size, which is why consensus clusters use odd sizes (3 or 5, rarely 7: more nodes increase fault tolerance but also commit latency and traffic). With the majority unreachable (for example two of three nodes down), the cluster **stops accepting writes** rather than risk divergence: it chooses consistency over availability (CP, 12.3).

### Architecture / Internal Mechanics
```
client -> leader: command
leader: append to log (index i, term t) -> replicate to followers
majority acknowledged -> entry committed -> leader applies, replies; followers apply when told commit index
leader fails -> follower times out -> candidate (term+1) -> wins majority vote only if its log is up to date -> new leader continues
```
Safety rests on quorum overlap: any new leader's election quorum overlaps any previous commit quorum, and the election rule ensures the new leader has all committed entries. Each commit costs at least one round trip to a majority, so consensus adds latency (cross-region quorums especially) and limits throughput per consensus group; large systems shard data into many independent consensus groups.

### Practical Examples
Use consensus indirectly: store configuration, leader leases and small metadata in etcd or ZooKeeper; use a database with built-in consensus replication for strongly consistent data; let Kafka manage controller quorum. Do not store high-volume data in a consensus store; it is designed for small, critical state. Operational rules: odd cluster sizes; place nodes in separate failure domains (zones); keep quorum reachable; monitor leader changes, commit latency and disk fsync times (consensus logs are fsync-bound).

### Trade-offs & Design Decisions
Consensus gives strong guarantees (linearizable operations, safe leadership) at the cost of latency, majority availability and operational care (disk performance, membership changes, backups). Weaker alternatives (quorum reads/writes without a log, CRDTs, single-leader with asynchronous replication) are cheaper but offer weaker guarantees. Do not implement consensus yourself; use mature implementations and understand their failure behaviour.

### Failure / Performance Considerations
Loss of majority halts writes; slow disks (fsync) causing election timeouts and leader flapping; clock or network jitter triggering unnecessary elections; cross-region quorum latency; cluster membership changes done unsafely; split-brain risk if consensus is mixed with assumptions it does not provide (for example caching leadership beyond the lease); backup and restore of consensus state; storing too much data; version upgrades done node-by-node incorrectly.

### Technical Lead Perspective
Know where consensus sits in your stack (databases, coordination services, brokers), what happens on losing quorum, and the recovery procedure. Require odd-sized clusters across failure domains, monitoring of leader stability and commit latency, tested backup/restore, and a rule that application teams do not build ad hoc consensus or locking on unsuitable stores.

### Must Know
What consensus solves; majority quorums and `2f + 1`; leader and replicated log in Raft terms; why odd sizes; loss of majority stops writes; relationship to CAP (CP); FLP idea.

### Should Know
Paxos vs Raft at a high level; where consensus appears in common systems; latency costs and sharding of consensus groups; crash vs Byzantine faults.

### Deep Dive
Raft log matching and commitment rules; Multi-Paxos; membership changes (joint consensus); leader leases and linearizable reads; consensus with witnesses and flexible quorums; performance engineering of consensus logs. (Raft/Paxos were not implemented or run here; this topic rests on the verified majority arithmetic and general knowledge of the protocols.)

### Quick Revision Checklist
- [ ] State agreement, validity and termination and the FLP result
- [ ] Compute fault tolerance for cluster sizes 3, 4, 5, 7
- [ ] Walk through a Raft commit and a leader failure
- [ ] Explain why losing a majority halts writes (CP)

────────

## References and Verification Notes

- **Run on real PostgreSQL 16.13 (sandbox, Python `psycopg2`)**:
  - Two-phase commit with `PREPARE TRANSACTION` across two databases: phase-1 state invisible to others (balances 100 and 0), `COMMIT PREPARED` applying a transfer (70 and 30), a no vote (`23514`) followed by `ROLLBACK PREPARED`, cluster-wide uniqueness of prepared-transaction identifiers (error when reusing one name in two databases), default `max_prepared_transactions = 0` and the need to raise it with a restart.
  - In-doubt blocking: a prepared transaction left undecided caused another session's update to time out (`55P03`), the prepared transaction and its lock **survived a server restart**, and the lock was released only after `ROLLBACK PREPARED`.
  - Leader election and lock release using `pg_try_advisory_lock`: second node failed to acquire while the first held it and acquired it after the first connection closed.
  - Saga across three databases (orders, stock, payments): success, failure with compensation, idempotent compensation re-run, idempotent saga retry (own demonstration code).
- **Run with a local HTTP server (Python)**: a slow server applied a charge twice when the client timed out and retried without a key, and once with an `Idempotency-Key`; the server also hit a broken pipe writing to the abandoned connection.
- **Simulations of protocol logic (own code; not real systems)**: retry amplification (27 calls for 3 layers x 3 attempts, 81 for 4 layers, 3 at the edge only); fencing-token lock service and resource (stale write accepted without fencing, rejected with it); last-writer-wins losing a later write under a 5-second clock skew; majority fault tolerance for N = 3, 4, 5, 7.
- **Cross-references to earlier verified runs**: Redis `SET NX EX` single winner among 10 and PostgreSQL asynchronous replica stale read (chapters 10 and 8); quorum overlap rule `R + W > N` simulation (chapter 10).
- **Not run and not checked against documentation**: any Raft or Paxos implementation, etcd, ZooKeeper, Consul, Kubernetes Lease behaviour, Redis Redlock, XA/JTA transaction managers, workflow engines; the statement that PostgreSQL documentation positions `PREPARE TRANSACTION` for external transaction managers; FLP, Gilbert-Lynch and Garcia-Molina and Salem results (cited from general knowledge); the list of systems using Raft/Paxos/ZAB (including Kafka KRaft) and the Byzantine `3f + 1` bound.
