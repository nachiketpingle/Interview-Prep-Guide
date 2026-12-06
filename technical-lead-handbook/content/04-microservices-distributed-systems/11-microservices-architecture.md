# 11. Microservices Architecture

Each topic below follows the agreed 12-part note structure on its own: Concept, Core Concepts, How It Works, Architecture / Internal Mechanics, Practical Examples, Trade-offs & Design Decisions, Failure / Performance Considerations, Technical Lead Perspective, Must Know, Should Know, Deep Dive, Quick Revision Checklist.

Topics: 11.1 Monolith vs Microservices · 11.2 Service Boundaries, Bounded Contexts and Ownership · 11.3 Database per Service · 11.4 Service Communication (Synchronous and Asynchronous) · 11.5 API Gateway, Service Discovery and Configuration · 11.6 Service Versioning · 11.7 Distributed Transactions and Data Consistency · 11.8 Microservice Deployment · 11.9 Common Failure Modes

────────

## 11.1 Monolith vs Microservices

### Concept
A **monolith** is deployed as a single unit; a **microservices** system is a set of independently deployable services, each owning a business capability and its data and communicating over the network. The point of microservices is independent change and deployment by independent teams, not small code size. The cost is that method calls become network calls and local transactions become distributed consistency problems.

### Core Concepts
- **Independent deployability**: a service can be released without releasing others. If it cannot, it is not really a microservice.
- **Modular monolith**: one deployable with strictly enforced internal module boundaries.
- **Distributed monolith**: services that are deployed separately but must change and release together (shared database, lockstep releases, long synchronous chains). It combines the costs of both styles.
- **Conway's Law**: system structure tends to mirror the communication structure of the organisation.

### How It Works
Teams decompose the system by business capability. Each service has its own repository, pipeline, runtime and data store. Calls between services travel over HTTP/gRPC or through a broker. The platform (container orchestrator, gateway, observability stack) supplies shared capabilities so each team does not rebuild them.

### Architecture / Internal Mechanics
```
Monolith:   [ UI | Orders | Billing | Inventory ] -- one process -- one DB
Services:   Client -> Gateway -> [Orders]--DB   [Billing]--DB   [Inventory]--DB
                                      \__ events via broker __/
```
In a monolith a call such as `billing.charge(order)` is an in-process call inside one ACID transaction. Between services the same call crosses a network: it can time out, be retried, be duplicated, or succeed while the response is lost, and the two data stores can no longer be updated atomically.

### Practical Examples
An e-commerce team of 8 with one product and weekly releases usually gains little from 15 services. A company with 12 teams where checkout must scale 20x at peak while the admin portal does not, and where teams block each other's releases, has a real case. A common middle path is to keep a modular monolith and extract only the module with distinct scaling or release needs.

### Trade-offs & Design Decisions
| Dimension | Monolith | Microservices |
|---|---|---|
| Deployment | whole app | per service |
| Scaling | whole app | per service |
| Data | shared schema, ACID | database per service, eventual consistency |
| Fault isolation | weak unless designed | strong only if timeouts and bulkheads exist |
| Testing | in-process | contract and integration tests needed |
| Operations | simple | needs CI/CD, observability, orchestration maturity |
Choose microservices for organisational scale, distinct scaling or availability needs, or isolation requirements. Start modular and extract on evidence.

### Failure / Performance Considerations
Splitting too finely or by technical layer ("controller service", "DAO service") yields chatty calls and coupled releases. Each hop adds serialisation and network latency, and tail latency (p99) compounds across a call chain. Operational load (pipelines, dashboards, on-call) grows with service count.

### Technical Lead Perspective
Ask what concrete problem microservices solve here, whether delivery and observability maturity exist, and whether a modular monolith meets the need more cheaply. Record the decision and revisit criteria in an architecture decision record. Prefer incremental extraction (strangler pattern, chapter 26) over a rewrite.

### Must Know
Trade-off table; modular monolith alternative; distributed monolith definition; independent deployability as the defining property.

### Should Know
Conway's Law and team alignment; strangler-style migration; platform team model.

### Deep Dive
Cell-based architecture to limit blast radius; cost modelling of service count (pipelines, on-call, infrastructure); organisational patterns (Team Topologies).

### Quick Revision Checklist
- [ ] Argue for and against microservices for a given system
- [ ] Define distributed monolith and its symptoms
- [ ] Explain the modular monolith alternative

────────

## 11.2 Service Boundaries, Bounded Contexts and Ownership

### Concept
A service boundary decides which data and behaviour live together. Good boundaries make most changes local to one service; bad ones force coordinated releases. **Domain-Driven Design (DDD)** provides tools for finding them, and **ownership** assigns a team to run each service.

### Core Concepts
- **Bounded context**: a boundary inside which one domain model and vocabulary are consistent. "Customer" differs for Billing (payment terms), Support (tickets) and Marketing (segments, consent).
- **Context map**: relationships between contexts (upstream/downstream, customer-supplier, shared kernel, conformist).
- **Anti-corruption layer (ACL)**: a translation layer that stops an external or legacy model leaking into yours.
- **Aggregate**: entities changed together under one root, with invariants enforced in one transaction. An aggregate must not span services.
- **Cohesion and coupling**: keep things that change together together; minimise cross-service change.
- **Ownership**: the owning team builds, runs, secures and supports the service ("you build it, you run it").

### How It Works
Boundaries are discovered by modelling the domain (Event Storming workshops with domain experts), analysing change history (which files change together), and checking team structure. Start coarse; split when evidence shows pressure (different change rates, scaling needs, team contention). Record ownership in a service catalogue (owner, repository, runbook, dashboards, dependencies, tier).

### Architecture / Internal Mechanics
```
 Sales context          Billing context         Support context
 Customer{segment}  ->  Customer{taxId,terms}   Customer{tickets}
        \__ context map: Sales upstream of Billing (ACL on Billing side) __/
```
Each context keeps its own model of "customer" and exchanges only the data needed, via an API or events, translated at the boundary.

### Practical Examples
Good boundary: "Payments" owns authorisation, capture and refund logic and its tables; Orders asks it to charge and receives the outcome. Bad boundary: a "Customer Service" that every other service must call to read any customer field, producing chains and shared change.

### Trade-offs & Design Decisions
Fine-grained services increase autonomy but also network calls and operational overhead; coarse ones reduce overhead but limit independent scaling and team autonomy. Merging badly split services is harder than splitting a good one later, so bias toward coarser first.

### Failure / Performance Considerations
Warning signs: a typical feature touches several services; call chains of 3+ synchronous hops; shared libraries containing business logic; services that cannot be tested without others running; services with no clear owner. These show up as slow delivery and cascading failures.

### Technical Lead Perspective
Review boundaries using change-coupling evidence, not diagrams alone. Insist each service has a named owner and an on-call rotation. Align team boundaries with service boundaries, and treat shared ownership as a risk.

### Must Know
Bounded context; cohesion/coupling; what ownership means; signs of bad boundaries.

### Should Know
Context mapping; ACL; aggregates stay inside one service; service catalogue.

### Deep Dive
Event Storming; strategic vs tactical DDD; shared kernel risks; evolving boundaries through merges and splits.

### Quick Revision Checklist
- [ ] Define bounded context with an example
- [ ] List five signs of a bad boundary
- [ ] Explain an anti-corruption layer
- [ ] State what "owning" a service involves

────────

## 11.3 Database per Service

### Concept
Each service owns its data store and exposes data only through its API or events. No other service reads or writes its tables. This is what allows a service to change its schema and deploy independently.

### Core Concepts
- **Logical ownership**: separation of access and responsibility; the physical server may be shared with separate schemas and credentials as a cost compromise.
- **No cross-service joins or foreign keys.**
- **API composition**: an aggregator calls several services and combines results.
- **CQRS read model**: a query-optimised copy built from events.
- **Replicated reference data**: a read-only local copy kept current by events.
- **Polyglot persistence**: each service may choose a suitable store.

### How It Works
When Orders needs a customer's name, it either calls Customers at request time, or keeps a local copy of the few fields it needs, updated when Customers publishes `CustomerUpdated`. Reporting uses a derived path (change data capture or events into a warehouse), not queries across service databases.

### Architecture / Internal Mechanics
```
Orders --> orders_db            Customers --> customers_db
   ^  (no direct access)             |
   +---- CustomerUpdated event <-----+   (Orders keeps customer_name copy)
```

### Practical Examples
An orders table stores `customer_id` (no foreign key to another service's table) plus `customer_name_snapshot` captured at order time, which is often the correct business behaviour anyway (an invoice should keep the name used when issued).

### Trade-offs & Design Decisions
| Option | Benefit | Cost |
|---|---|---|
| Runtime API call | always current | latency, availability coupling |
| Local replicated copy | fast, resilient | staleness, sync logic |
| Shared schema | simple joins | couples releases, a distributed monolith |
Duplication is usually cheaper than runtime coupling, but each copy needs a defined source of truth and acceptable staleness.

### Failure / Performance Considerations
Cross-service queries become N+1 call patterns; copies drift if events are lost or reordered; a shared schema write by several services breaks isolation; reporting directly on production service databases harms OLTP performance.

### Technical Lead Perspective
Forbid cross-service table access in reviews and database permissions. For every replicated field, name the owner and acceptable lag. Plan reporting and search through events or CDC from the start.

### Must Know
Why the rule exists; no joins/FKs across services; composition vs replication.

### Should Know
CQRS read models; logical vs physical separation; snapshotting data at transaction time.

### Deep Dive
Event-carried state transfer vs thin events; CDC with Debezium; database decomposition from a monolith with dual writes and verification.

### Quick Revision Checklist
- [ ] Explain how to query across services without joins
- [ ] Compare API call, local copy and shared schema
- [ ] Describe how reporting is handled

────────

## 11.4 Service Communication (Synchronous and Asynchronous)

### Concept
Services interact either **synchronously** (the caller waits for a response) or **asynchronously** (the caller hands off a message and continues). The choice determines coupling, latency, failure behaviour and consistency.

### Core Concepts
- **Synchronous**: REST/HTTP+JSON, gRPC (HTTP/2, Protobuf, streaming), GraphQL for client aggregation.
- **Asynchronous**: broker-based messaging (Kafka, RabbitMQ, Azure Service Bus).
- **Temporal coupling**: the callee must be available at call time (synchronous).
- **Command vs event**: a command asks one service to act; an event states a fact for any subscriber.
- **Idempotency**: repeating an operation has the same effect as doing it once.

### How It Works
Synchronous: client sends a request, blocks (or awaits) until response or timeout. Asynchronous: producer writes a message to a broker; consumers read it later, possibly several, at their own pace; the broker buffers.

### Architecture / Internal Mechanics
```
Sync:  A --req--> B --req--> C        (latency adds; availability multiplies)
Async: A --event--> [broker] --> B, C (A does not wait; B and C process independently)
```
Availability arithmetic: if a request needs three serial dependencies each 99.9% available, the best case is about 0.999^3 ≈ 99.7%.

### Practical Examples
Use a synchronous call to fetch a price the user is looking at now. Use an event `OrderPlaced` so Inventory, Notification and Analytics react independently. A long-running report returns `202 Accepted` with a status resource, rather than holding an HTTP request open.

### Trade-offs & Design Decisions
| | Synchronous | Asynchronous |
|---|---|---|
| Coupling | temporal | decoupled in time |
| Consistency | simpler | eventual |
| Failure | cascades without protection | buffered, resilient to outages |
| Debugging | straightforward | harder; needs tracing |
| Requirements | timeouts, retries, circuit breakers | idempotent consumers, ordering, schema discipline |
Avoid long synchronous chains; avoid request/reply over queues unless buffering is truly needed.

### Failure / Performance Considerations
Synchronous: missing timeouts exhaust threads and propagate failure upstream; blind retries cause retry storms. Asynchronous: duplicate and out-of-order delivery, poison messages, consumer lag, broker outages. Both: tail-latency growth with fan-out.

### Technical Lead Perspective
Set platform defaults: mandatory timeouts, bounded retries with exponential backoff and jitter on idempotent operations only, circuit breakers (chapter 13), correlation IDs, and a rule for when events are used instead of calls. Review call graphs for chain depth.

### Must Know
Sync vs async trade-offs; temporal coupling; command vs event; why consumers must be idempotent; protections for synchronous calls.

### Should Know
gRPC vs REST; availability arithmetic; 202 Accepted pattern; ordering by key.

### Deep Dive
Deadline propagation; delivery semantics (at-most/at-least/exactly-once, chapters 15 to 17); service mesh retries; head-of-line blocking with HTTP/2.

### Quick Revision Checklist
- [ ] Choose sync or async for a scenario and justify
- [ ] List protections each style needs
- [ ] Compute availability of a serial chain

────────

## 11.5 API Gateway, Service Discovery and Configuration

### Concept
Three platform concerns let many services work together: a **gateway** is the controlled entry point for external clients; **service discovery** lets callers find instances whose addresses change; **configuration** is supplied from outside the build artifact.

### Core Concepts
- **API Gateway**: routing, TLS termination, authentication, rate limiting, transformation, aggregation, caching, observability.
- **Backend-for-Frontend (BFF)**: a gateway/service tailored per client type.
- **Service mesh**: sidecar or ambient proxies providing mTLS, retries, traffic splitting and telemetry for internal traffic.
- **Client-side vs server-side discovery.**
- **Twelve-factor configuration**: config in the environment, not in the image.

### How It Works
Gateway: a client request is authenticated, rate-limited and routed to a backend service. Discovery in Kubernetes: a `Service` provides a stable virtual IP and DNS name (`orders.<namespace>.svc.cluster.local`); the cluster's networking balances across ready Pods chosen by label selector, and readiness probes decide which Pods receive traffic. Configuration: ConfigMaps, Secrets and a secret manager (for example Azure Key Vault or HashiCorp Vault) are injected as environment variables or mounted files.

### Architecture / Internal Mechanics
```
Client -> Gateway (authn, rate limit, route) -> Service DNS -> Pod A / Pod B (ready only)
                                                      ^
                                           readiness probe controls membership
```
Connection-level load balancing can pin long-lived HTTP/2 or gRPC connections to one Pod, so use a client-side or mesh balancer, or periodic reconnects, when this matters.

### Practical Examples
A gateway validates a JWT, applies a per-client rate limit and routes `/orders/**` to the orders service; a mobile BFF aggregates three calls into one response. Configuration: the same image runs in test and production, with different ConfigMaps and secrets.

### Trade-offs & Design Decisions
Gateway: central policy versus a bottleneck and possible logic accumulation; keep it thin and redundant. Mesh versus library-based resilience (Resilience4j): the mesh supports polyglot and central policy but adds an operational layer. On Kubernetes, Eureka or Consul are usually unnecessary. A config server adds moving parts; immutable configuration plus redeploy is often simpler.

### Failure / Performance Considerations
Gateway outage or misconfiguration blocks all traffic; business logic in the gateway becomes a change bottleneck; stale discovery entries cause failed calls; secrets committed to source or baked into images leak; invalid config discovered at runtime instead of startup.

### Technical Lead Perspective
Deploy the gateway redundantly with its own SLO; keep business logic out; adopt a mesh only for a clear need (mTLS everywhere, traffic shaping). Require fail-fast configuration validation, secrets from a manager, and auditable, versioned configuration changes.

### Must Know
Gateway responsibilities and risks; Kubernetes Service discovery; externalised configuration and secret handling.

### Should Know
BFF; mesh purpose and cost; readiness controlling traffic; gRPC balancing caveat; feature flags versus configuration.

### Deep Dive
Gateway API vs Ingress; mTLS identity (for example SPIFFE); sidecar vs ambient mesh; config reload strategies; zero-trust networking.

### Quick Revision Checklist
- [ ] List gateway responsibilities and its main risks
- [ ] Explain discovery in Kubernetes end to end
- [ ] Explain why config and secrets stay out of images

────────

## 11.6 Service Versioning

### Concept
Services deploy independently, so for a period different versions of producers and consumers coexist. Versioning is the discipline of changing a contract (API or event) without breaking the other side.

### Core Concepts
- **Backward-compatible change**: adding optional fields or endpoints.
- **Breaking change**: removing or renaming fields, changing types or meaning, tightening validation.
- **Tolerant reader**: consumers ignore unknown fields.
- **Consumer-driven contract tests** (Pact, Spring Cloud Contract).
- **Expand/contract** database migration.
- **Deprecation window.**

### How It Works
Make additive changes by default. If a breaking change is unavoidable, publish a new version (`/v2` or a new event schema version), run both, migrate consumers, measure remaining use of the old version, then retire it after an announced window. For databases: add new structure (expand), deploy code that writes both and reads the new, backfill, switch, then remove the old (contract).

### Architecture / Internal Mechanics
```
Deploy N:   v1 clients ---> service (supports v1 and v2) <--- v2 clients
Schema:     old column + new column both present during rollout
```
Because rolling deployments run two versions at once, the database schema must work for both adjacent code versions.

### Practical Examples
Renaming `phone` to `mobile`: add `mobile` (populated alongside `phone`), migrate consumers, then remove `phone` once usage metrics reach zero. A producer pipeline runs consumer contract tests and fails if a known consumer would break.

### Trade-offs & Design Decisions
URI versioning is visible and simple; header/media-type versioning keeps URIs stable but is harder to test and cache. Supporting multiple versions costs maintenance, so deprecate deliberately. For events, use a schema registry with compatibility rules (chapter 17).

### Failure / Performance Considerations
Unannounced breaking changes fail consumers at deploy; strict clients that reject unknown fields break on additive changes; atomic code-plus-schema switches make rollback unsafe; old versions never retired accumulate cost.

### Technical Lead Perspective
Define the compatibility policy, deprecation window and usage tracking. Run contract tests in CI and treat public contract changes as product decisions with a plan. Require backward-compatible migrations so rollbacks stay safe.

### Must Know
Compatible vs breaking changes; tolerant reader; versioning approaches; expand/contract.

### Should Know
Contract testing; deprecation headers (`Deprecation`, `Sunset`); usage metrics per version.

### Deep Dive
Schema evolution rules for Avro/Protobuf (chapter 17); event upcasting; parallel-run verification.

### Quick Revision Checklist
- [ ] Classify a change as compatible or breaking
- [ ] Describe expand/contract step by step
- [ ] Explain how to retire an old version safely

────────

## 11.7 Distributed Transactions and Data Consistency

### Concept
A business operation spanning services cannot rely on one ACID transaction because each service owns its database. The architecture must achieve consistency differently, usually **eventual consistency** with explicit failure handling.

### Core Concepts
- **Two-phase commit (2PC/XA)**: a coordinator asks participants to prepare, then commit.
- **Saga**: a sequence of local transactions with **compensating transactions** on failure; **choreography** (event-driven) or **orchestration** (coordinator).
- **Dual-write problem**: updating a database and publishing a message cannot be made atomic without help.
- **Transactional outbox**: write the event to an outbox table in the same local transaction; a relay publishes it.
- **Idempotent consumer / inbox**: dedupe by message id.
- **Eventual consistency.**

### How It Works
Saga: each step commits locally and emits an event or command; if a later step fails, earlier steps are undone by compensating actions (release stock, refund). Outbox: the service writes business data and an outbox row atomically; a poller or CDC (for example Debezium) publishes unsent rows to the broker, giving at-least-once delivery. Consumers record processed ids under a unique constraint so redelivery is harmless.

### Architecture / Internal Mechanics
```
Order Service: [local tx: order(PENDING) + outbox(OrderCreated)] --relay--> broker
Inventory: consume -> reserve -> StockReserved | StockRejected
Payment:   consume StockReserved -> charge -> PaymentCompleted | PaymentFailed
Order:     PaymentCompleted -> CONFIRMED ; failure -> CANCELLED + compensate
```
2PC holds locks across participants until the coordinator decides, so a coordinator failure can block them, and availability suffers; many modern stores and brokers do not support it, so it is generally avoided across services.

### Practical Examples
```java
@Transactional
public Order create(CreateOrder cmd) {
    Order o = orders.save(Order.pending(cmd));
    outbox.save(new OutboxEvent("OrderCreated", o.getId(), json(o)));  // same transaction
    return o;
}
```
Illustrative sketch: a separate relay publishes unsent rows and marks them sent. Use the order id as the message key so events for one order stay ordered within a partition. Consumers dedupe by event id.

### Trade-offs & Design Decisions
| Approach | Strength | Weakness |
|---|---|---|
| 2PC | strong atomicity | blocking, availability, limited support |
| Choreographed saga | loose coupling | flow is hard to see as services grow |
| Orchestrated saga | visible, testable, timeouts | central coordinator logic |
| Outbox | reliable publish | extra table and relay, at-least-once |
Compensation is business-level, not a technical rollback, and some actions (a sent email) cannot be undone.

### Failure / Performance Considerations
Lost or duplicated events without outbox and idempotency; compensation failures; partial states visible to users; out-of-order events producing wrong final state (use keys and version checks); relay lag; poison messages blocking a partition.

### Technical Lead Perspective
Make consistency a product conversation: define acceptable staleness, show pending states, use reservations with expiry. Choose orchestration for complex multi-step flows and choreography for simple reactions. Require outbox plus idempotent consumers for any cross-service state change, and test failure paths, not only the happy path.

### Must Know
Why 2PC is avoided; saga with compensation; outbox and the dual-write problem; idempotent consumers; eventual consistency.

### Should Know
Choreography vs orchestration; message keys for ordering; semantic locks and reservations.

### Deep Dive
Pivot transactions and compensation ordering; CDC vs polling outbox; exactly-once claims versus application-level idempotency (chapter 17); saga timeouts and state machines.

### Quick Revision Checklist
- [ ] Explain the dual-write problem and the outbox fix
- [ ] Walk through a saga with a failure and compensation
- [ ] Compare choreography and orchestration
- [ ] State why consumers must be idempotent

────────

## 11.8 Microservice Deployment

### Concept
Deployment turns many independently built services into running, observable, safely changeable systems. Independent pipelines and safe release strategies are prerequisites of service independence.

### Core Concepts
- **Immutable container images** deployed by an orchestrator (Kubernetes Deployments, chapters 19 to 21).
- **CI/CD per service.**
- **Release strategies**: rolling, blue-green, canary; **feature flags** separate deploy from release.
- **Infrastructure as code** and **GitOps** (Argo CD, Flux).
- **Platform engineering / paved road.**

### How It Works
A commit triggers build, unit and contract tests, image scan, and deploy to a lower environment, then automated promotion. Kubernetes performs a rolling update by replacing Pods gradually, gated by readiness probes. Canary: route a small share of traffic to the new version, compare error and latency metrics, then widen or roll back. Blue-green: bring up a full parallel environment, then switch traffic.

### Architecture / Internal Mechanics
```
Git -> CI (build/test/scan) -> image registry -> GitOps/CD -> cluster
                                                   |
          rolling / canary / blue-green  <-- metrics gate (errors, latency)
```
Rollback must be fast and rehearsed, and any database change must be backward compatible so rolling back code does not break against the new schema.

### Practical Examples
A canary sends a small percentage of traffic to version N+1; an automated check on error rate and p99 latency promotes or aborts. Probes: readiness controls traffic; a startup probe protects slow-starting JVMs; graceful shutdown drains in-flight requests (chapter 5).

### Trade-offs & Design Decisions
Rolling is simple but offers a slower rollback; blue-green gives fast rollback at double capacity cost; canary gives the best risk control but needs good metrics and traffic routing. Feature flags reduce deploy risk but add flag-cleanup debt.

### Failure / Performance Considerations
Failed readiness gating sends traffic to unready Pods; non-backward-compatible migrations block rollback; configuration drift between environments; resource limits too low causing throttling or OOM kills; slow JVM warm-up after deploy causing latency spikes.

### Technical Lead Perspective
Require a service template (pipeline, probes, resource settings, dashboards, runbook) before production. Define promotion gates and automatic rollback criteria. Track deployment frequency, change failure rate and recovery time to verify that independence is real.

### Must Know
Per-service pipelines; rolling vs blue-green vs canary; readiness and rollback; backward-compatible migrations.

### Should Know
GitOps; feature flags; infrastructure as code; golden-path templates.

### Deep Dive
Progressive delivery tooling; traffic shifting via mesh or ingress; deployment metrics (DORA); multi-region rollout ordering.

### Quick Revision Checklist
- [ ] Compare the three release strategies and their costs
- [ ] Explain what makes rollback safe
- [ ] List what a service template must include

────────

## 11.9 Common Failure Modes

### Concept
Microservices fail in characteristic ways that arise from distribution: partial failure, network unreliability, and coupling that is not visible on diagrams. Knowing the patterns lets a lead design against them.

### Core Concepts
- **Cascading failure**: a slow dependency exhausts resources upstream.
- **Retry storm**: synchronised retries amplify load on a struggling service.
- **Distributed monolith.**
- **Dual-write inconsistency.**
- **Duplicate and out-of-order messages.**
- **Blast radius**: how much a single fault affects.

### How It Works
Typical chain: a downstream service slows; callers without timeouts hold threads and connections; thread pools fill; callers become slow; their callers repeat the pattern. Clients retrying at each layer multiply the traffic, which prevents recovery.

### Architecture / Internal Mechanics
```
Client -> A -> B -> C(slow)
 retries x3 at each layer => up to 27 calls reach C for one user request
```
Protections form layers: per-call timeouts, bounded retries with backoff and jitter at a single layer, circuit breakers, bulkheads (separate pools per dependency), and load shedding (chapter 13).

### Practical Examples
| Failure mode | Cause | Mitigation |
|---|---|---|
| Distributed monolith | shared DB, lockstep releases | own data, async events, redraw boundaries |
| Cascading failure | no timeouts, shared pools | timeouts, circuit breakers, bulkheads |
| Retry storm | retries at every layer | backoff with jitter, retry budgets |
| Chatty calls | fine-grained loops | batch endpoints, read models, caching |
| Dual-write gap | DB commit and publish not atomic | outbox/CDC |
| Duplicates/out-of-order | at-least-once delivery | idempotency, keys, version checks |
| Contract break | incompatible change | contract tests, compatibility rules |
| Observability gap | no correlation IDs | trace propagation, per-hop metrics |
| Large blast radius | shared cluster, DB or broker | quotas, namespaces, isolation |

### Trade-offs & Design Decisions
Protection mechanisms add configuration and tuning (timeout values, breaker thresholds), and aggressive retries trade latency for success rate. Isolation (separate pools, clusters, cells) costs resources.

### Failure / Performance Considerations
Tail latency compounds across hops; one noisy tenant can degrade a shared resource; hidden synchronous dependencies appear only under load; incident diagnosis is slow without tracing. Measure end-to-end latency budgets per request path.

### Technical Lead Perspective
For each dependency ask what happens when it is slow, down, or wrong, and define the degraded behaviour with the product owner. Run failure drills (fault injection, game days). Require tracing and per-dependency RED metrics (rate, errors, duration) before production.

### Must Know
Cascading failure, retry storm, distributed monolith, dual-write; the mitigation for each.

### Should Know
Blast radius and isolation; retry budgets; latency budgets; chatty-call patterns.

### Deep Dive
Chaos engineering; metastable failures; adaptive concurrency limits; cell-based isolation.

### Quick Revision Checklist
- [ ] Explain how one slow service takes down others
- [ ] Explain retry amplification with numbers
- [ ] Name a mitigation for each failure mode in the table
