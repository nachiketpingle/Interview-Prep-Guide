# 13. Resilience & Fault Tolerance

Each topic below follows the agreed 12-part note structure on its own: Concept, Core Concepts, How It Works, Architecture / Internal Mechanics, Practical Examples, Trade-offs & Design Decisions, Failure / Performance Considerations, Technical Lead Perspective, Must Know, Should Know, Deep Dive, Quick Revision Checklist.

Topics: 13.1 Timeouts · 13.2 Retry, Exponential Backoff and Retry Storms · 13.3 Circuit Breaker · 13.4 Bulkhead · 13.5 Rate Limiting · 13.6 Load Shedding · 13.7 Graceful Degradation · 13.8 Failover and Health Checks · 13.9 Cascading Failures and Dependency Failures · 13.10 Resilient Service Design

Verification note: **real runs** in the authoring sandbox: Java 21 `HttpClient` timeout behaviour against a local server that accepts connections but never responds, and thread-pool starvation with real threads. **Own simulations** (discrete or virtual-clock models written for this chapter): retry strategies, circuit breaker, token bucket vs fixed window, load shedding. Simulations demonstrate the logic and the relative effects; they are not measurements of any production system or library. Resilience4j could not be downloaded in the sandbox, so no library code was run; library defaults were taken from documentation found by search (see References).

────────

## 13.1 Timeouts

### Concept
A **timeout** is the maximum time a caller waits for an operation before giving up. It is the most basic resilience mechanism: without it, one slow or hung dependency can hold threads, connections and memory indefinitely and drag the caller down with it. Every network call and every blocking resource acquisition should have a deliberately chosen timeout.

### Core Concepts
- **Kinds**: *connect* timeout (establishing the connection), *read/response* (socket) timeout (waiting for data), *request* or *deadline* timeout (total time allowed), *acquire* timeout (waiting for a pooled connection or a bulkhead slot), *query* timeout (database statement).
- **Deadline propagation**: pass the remaining time budget downstream so deeper calls do not continue after the caller has given up.
- **Timeout hierarchy**: each layer's timeout must be shorter than the layer above it; otherwise the upper layer times out first while the lower layer keeps working.
- **Fail-fast vs wait**: a timeout converts an unbounded wait into a bounded failure the caller can handle (retry, fallback, error).
- **Ambiguity**: a timeout does not mean the operation failed, only that the caller stopped waiting (chapter 12, 12.2).
- **Sizing**: derive from observed latency percentiles of the dependency under normal load (for example somewhat above p99), not from guesses.

### How It Works
Verified with Java 21's built-in `HttpClient` against a local server that accepted the TCP connection and never replied:
- A default client with no timeouts was **still waiting after 2 seconds** (`HttpClient` has no default request timeout; it would wait indefinitely).
- With `HttpRequest.timeout(500 ms)` the call failed with `HttpTimeoutException` after **502 ms**.
- Connecting to a **closed port** failed with `ConnectException` after **8 ms**: connection refusal is a fast failure, whereas a *hang* (accepted but silent, or a black-holed network) is what timeouts exist for.

Verified with real threads (a shared pool of 10 worker threads; 30 requests to a dependency that hangs for 3 s; then one request to an unrelated fast endpoint sharing the pool): the fast endpoint's latency was **8,810 ms** with no timeout (queued behind three rounds of hung calls) and **1,310 ms** when callers gave up after 0.5 s (the timeout in this model is simulated by the caller releasing its thread after 0.5 s). A timeout bounds the damage but does not isolate it; isolation is the bulkhead's job (13.4).

### Architecture / Internal Mechanics
```
user request (deadline 3 s)
  -> service A (budget 3 s) -> service B (budget 2.5 s) -> database (query timeout 2 s)
Each hop timeout < caller's remaining budget. On expiry: cancel work, free resources, return an error or fallback.
```
A timeout frees the *caller's* resources but the callee may still be working (and may complete the side effect), so cancellation should propagate where possible (HTTP/2 reset, gRPC deadlines, JDBC statement cancel) and operations should be idempotent.

### Practical Examples
```java
// Java 11+ HttpClient: set both
HttpClient client = HttpClient.newBuilder().connectTimeout(Duration.ofMillis(300)).build();
HttpRequest req = HttpRequest.newBuilder(uri).timeout(Duration.ofSeconds(2)).GET().build();   // total time for this request

// Spring (illustrative): configure the underlying client factory with connect and read timeouts
RestClient rc = RestClient.builder().requestFactory(factoryWithTimeouts(Duration.ofMillis(300), Duration.ofSeconds(2))).build();
```
Also set: database driver socket and query timeouts, connection-pool acquire timeout (Hikari `connectionTimeout`, chapter 7), Kafka client `request.timeout.ms` and `delivery.timeout.ms`, gateway/proxy timeouts, and `@Transactional(timeout = ...)`.

### Trade-offs & Design Decisions
Too short: false failures when latency briefly spikes, triggering retries and extra load. Too long: threads and connections held, queues grow, users wait. Set per dependency and per operation (a report endpoint may deserve a longer deadline than a lookup). Prefer an end-to-end deadline with per-hop budgets over independent fixed timeouts. Tune from measurements and revisit after changes in dependency behaviour.

### Failure / Performance Considerations
Missing timeouts (the default in many clients is infinite); timeouts longer than the caller's own deadline; the callee continuing work after the caller times out (wasted capacity, duplicate side effects); retry on timeout of a non-idempotent call; timeouts equal at every layer causing all layers to expire together; failing to distinguish fast failures (connection refused) from hangs in policy; clients that apply the timeout to only part of the exchange (for example connect but not read).

### Technical Lead Perspective
Define platform defaults and require explicit timeouts in every client configuration (code review and static checks); document a timeout budget per request path; propagate deadlines; monitor timeout counts and latency percentiles per dependency; test hung (not just failed) dependencies.

### Must Know
Types of timeouts; default clients often have none (verified for `HttpClient`); the hierarchy rule; timeouts create ambiguity; derive values from latency data.

### Should Know
Deadline propagation; acquire timeouts for pools; fast failure vs hang; cancellation semantics.

### Deep Dive
gRPC deadlines; cooperative cancellation (thread interruption, statement cancel); adaptive timeouts; tail-latency analysis and hedging.

### Quick Revision Checklist
- [ ] List the timeouts a single HTTP call to a database-backed service needs
- [ ] Explain why a timeout is not proof of failure
- [ ] Design a timeout budget for a three-hop request
- [ ] Explain why a shared pool needs more than timeouts

────────

## 13.2 Retry, Exponential Backoff and Retry Storms

### Concept
A **retry** repeats an operation that failed, on the assumption the failure was transient (a dropped packet, a restarting instance, a brief overload). Done well, retries convert transient faults into successes. Done badly, they multiply load on an already struggling service and turn a partial failure into an outage (a **retry storm**). The tools are **backoff**, **jitter**, **limits** and **budgets**, applied only to operations that are safe to repeat.

### Core Concepts
- **When to retry**: transient errors (timeouts, connection resets, 503, 429 with `Retry-After`), on **idempotent** operations or those protected by idempotency keys (chapter 12, 12.6).
- **When not to retry**: validation errors (4xx other than 408/429), authentication failures, non-idempotent operations without a key, errors that indicate overload when the dependency has asked you to back off.
- **Exponential backoff**: delay grows geometrically (`base * 2^attempt`), capped at a maximum.
- **Jitter**: randomise the delay so clients do not retry in lockstep (**full jitter**: random between 0 and the backoff value).
- **Limits**: maximum attempts, maximum total time (deadline), and **retry budgets** (retries allowed only as a small fraction of recent requests).
- **Retry at one layer**: retries at several layers multiply (chapter 12, 12.5: 3 layers x 3 attempts gave 27 backend calls, 4 layers gave 81).
- **Honour `Retry-After`** and server hints.

### How It Works
Simulated (own discrete model): 1,000 clients hit a server that can serve 100 requests per tick at the same moment; failures are retried by four strategies:

| Strategy | Total requests sent | Max load in any later tick | Ticks until all done |
|---|---|---|---|
| Immediate retry | 5,500 | 900 | 10 |
| Fixed 5-tick delay | 5,500 | 900 | 46 |
| Exponential backoff, no jitter | 5,500 | 900 | 319 |
| Exponential backoff with full jitter | **3,002** | **537** | 33 |

Without jitter every failed client retries at the same moment, so the same synchronised wave returns again and again (identical totals and peaks; only the spacing changes). Full jitter spreads the retries, cutting total wasted requests by about 45% and the worst retry wave by about 40%. Immediate retry finishes fastest in this toy model only because the simulated server wastes no work on rejected requests; in a real system every rejected request still costs the server CPU, connections and queue slots, so wasted requests matter. (The model is simplified; it shows relative behaviour, not real timings.)

### Architecture / Internal Mechanics
```
delay = random(0, min(cap, base * 2^attempt))            // full jitter
retry if: error is transient AND operation is idempotent AND attempts < max AND within deadline AND retry budget allows
```
A **retry budget** (for example, retries may not exceed 10% of requests over a window) bounds amplification during a widespread failure: when most calls are failing, the budget is exhausted quickly and retries stop, preventing the dependency from being buried. Circuit breakers (13.3) complement budgets by stopping calls entirely while a dependency is unhealthy.

### Practical Examples
```java
// illustrative (library-independent)
for (int attempt = 0; attempt < MAX; attempt++) {
    try { return call(); }
    catch (TransientException e) {
        if (attempt == MAX - 1 || deadline.isExpired()) throw e;
        long cap = Math.min(MAX_DELAY_MS, BASE_MS << attempt);
        Thread.sleep(ThreadLocalRandom.current().nextLong(cap + 1));   // full jitter
    }
}
```
Message consumers: retry with backoff, then send to a dead-letter queue after the limit (chapter 16). HTTP clients: honour `Retry-After` on 429/503. Database deadlock and serialization failures: retry the whole transaction (chapter 7, 7.8).

### Trade-offs & Design Decisions
More attempts raise success rates for transient faults but increase latency and load; choose small limits (often two or three attempts). Retry at the layer that owns the idempotency decision, usually closest to the caller, and avoid duplicating retries in SDKs, proxies and service meshes (audit all layers; some SDKs retry by default). Combine with timeouts, circuit breakers and budgets; consider hedged requests only for safe reads.

### Failure / Performance Considerations
Retry storms and metastable failures where retry load keeps the dependency overloaded after the original fault has gone; synchronised waves without jitter; multiplicative retries across layers; retrying non-idempotent operations (duplicate side effects); retrying permanent errors; retry delays holding threads and connections; unbounded retry queues in consumers; clients ignoring `Retry-After`.

### Technical Lead Perspective
Set organisation-wide retry defaults (attempts, backoff, jitter, budget), audit every layer for hidden retries, require idempotency analysis for any retried operation, and monitor retry rates as a leading indicator (a rising retry ratio signals trouble before error rates do). Load-test retry behaviour with injected failures.

### Must Know
Exponential backoff with jitter; retry only idempotent operations; amplification across layers; retry storms; honour `Retry-After`.

### Should Know
Retry budgets; hedged requests; dead-letter after limits; transient vs permanent classification.

### Deep Dive
Metastable failure analysis; adaptive retry throttling (token buckets); decorrelated jitter variants; retry behaviour in gRPC and service meshes.

### Quick Revision Checklist
- [ ] Write a retry policy with backoff, full jitter, limits and a deadline
- [ ] Explain why no-jitter exponential backoff still produces synchronised waves
- [ ] Compute amplification from retries at several layers
- [ ] List error classes that must not be retried

────────

## 13.3 Circuit Breaker

### Concept
A **circuit breaker** wraps calls to a dependency and, when it observes that too many calls are failing or too slow, **stops calling it for a while** and fails immediately instead. This protects the caller's resources (threads, connections, latency) and gives the struggling dependency room to recover. It is named after the electrical device, and it is the main defence against **cascading failure** from a sick dependency.

### Core Concepts
- **States**: **CLOSED** (calls pass through; outcomes are recorded), **OPEN** (calls are rejected immediately without contacting the dependency), **HALF_OPEN** (after a wait, a limited number of probe calls are allowed; if they succeed the breaker closes, if they fail it reopens).
- **Trip condition**: failure rate (and/or slow-call rate) over a **sliding window** (count-based or time-based) exceeding a threshold, with a minimum number of calls before judging.
- **Resilience4j documented defaults** (as reproduced in Apache Camel's Resilience4j configuration documentation): failure rate threshold 50%, sliding window size 100 calls, minimum number of calls 100, wait duration in open state 60 seconds, permitted calls in half-open state 10, slow call duration threshold 60 seconds. (These come from Camel's documentation of the library's options, not from Resilience4j's own site; check your version.)
- **Fallback**: what to return when the breaker is open (cached value, default, error).
- **Per-dependency (and sometimes per-operation) breakers**; metrics for state changes and rejected calls.
- **Service-mesh outlier detection/ejection** provides similar behaviour at the proxy layer.

### How It Works
Simulated with my own breaker implementation on a virtual clock: 50 calls per second for 100 s; the dependency is down from t = 20 s to t = 60 s, and each failed call costs the caller 2 s of thread time (a timeout). Breaker settings: window of 20 calls, 50% threshold, 5 s open wait, 3 probe calls.

| | No breaker | With breaker |
|---|---|---|
| Calls reaching the dependency | 5,000 | 3,008 (about 3,000 are the healthy-period calls; **only about 8 calls hit the dependency during the 40 s outage**) |
| Caller thread-seconds spent | 4,030 | **64** |
| Behaviour | every call waits for the timeout | OPEN at t = 20.2 s; probes every 5 s fail; **CLOSED at t = 60.2 s**, just after recovery |

During the outage the breaker rejected about 1,992 calls instantly, saving roughly 4,000 thread-seconds of blocked callers, and it noticed recovery within one open-period (here 0.2 s after the dependency healed; in general up to the open wait).

### Architecture / Internal Mechanics
```
CLOSED --(failure/slow rate >= threshold over window, min calls met)--> OPEN
OPEN   --(wait duration elapsed)--> HALF_OPEN
HALF_OPEN --(probe calls succeed)--> CLOSED
HALF_OPEN --(a probe fails / rate exceeded)--> OPEN
```
Placement: the breaker typically wraps the call, and the retry policy is arranged so that breaker rejections are not retried (the decoration order is library-specific; confirm it for your library version). It must be **per dependency or logical target**, otherwise one failing endpoint can trip calls to healthy ones.

### Practical Examples
```java
// illustrative Resilience4j-style configuration (library not run in the sandbox)
CircuitBreakerConfig cfg = CircuitBreakerConfig.custom()
    .failureRateThreshold(50)
    .slowCallRateThreshold(80).slowCallDurationThreshold(Duration.ofSeconds(2))
    .slidingWindowType(SlidingWindowType.COUNT_BASED).slidingWindowSize(50).minimumNumberOfCalls(20)
    .waitDurationInOpenState(Duration.ofSeconds(30)).permittedNumberOfCallsInHalfOpenState(5)
    .build();
// usage: circuitBreaker.executeSupplier(() -> paymentClient.charge(req));  fallback: cached/queued/error response
```
Typical fallbacks: return cached or default data for reads, queue the work for later, or return a clear "temporarily unavailable" error that clients can handle.

### Trade-offs & Design Decisions
Sensitive thresholds react quickly but trip on noise; lax thresholds protect less. Short open waits recover quickly but re-expose a fragile dependency; long waits prolong the outage you caused yourself. Count-based windows suit steady traffic; time-based windows suit variable traffic. The default values (large windows and minimum call counts) mean a low-traffic service may never accumulate enough calls to trip; tune minimum calls and window per dependency. A breaker is not a substitute for timeouts, bulkheads and fixing the dependency.

### Failure / Performance Considerations
Breakers that never trip (minimum calls too high for the traffic) or trip too easily; one breaker shared across unrelated operations; business errors (4xx) counted as failures; retries and breakers misordered so rejections are retried; half-open probes overwhelming a recovering dependency; fallbacks that fail or return stale data unsafely; many instances each with their own breaker state causing uneven behaviour; lack of visibility into state changes.

### Technical Lead Perspective
Standardise breaker configuration templates per dependency class (critical, non-critical), define what counts as a failure, require fallbacks or explicit error contracts, expose state and rejected-call metrics with alerts, and test the breaker in failure drills (kill or slow the dependency and watch the transitions).

### Must Know
The three states and transitions; sliding window and thresholds; why breakers protect the caller and the dependency; fallbacks; breaker vs retry vs timeout roles.

### Should Know
Slow-call detection; per-dependency scoping; documented defaults and the minimum-calls pitfall; mesh-level alternatives.

### Deep Dive
Decoration order of resilience patterns; adaptive concurrency limits; half-open probing strategies; breaker state sharing vs per-instance state; Hystrix's history and the move to Resilience4j (maintenance-mode status of Hystrix is from general knowledge, not verified here).

### Quick Revision Checklist
- [ ] Draw the state machine and name the transition conditions
- [ ] Explain the minimum-calls pitfall for low-traffic services
- [ ] Choose what counts as a failure for an HTTP dependency
- [ ] Design a fallback for a read and for a write

────────

## 13.4 Bulkhead

### Concept
A **bulkhead** isolates resources so that a failure or slowdown in one part of a system cannot exhaust capacity needed by another, like the watertight compartments of a ship. In software it means separate thread pools, connection pools, semaphores or even separate processes or clusters for different dependencies, tenants or workloads, each with its own limit.

### Core Concepts
- **Thread-pool bulkhead**: a dedicated pool per dependency (work runs on the dedicated pool; the caller's thread is not blocked beyond the hand-off).
- **Semaphore bulkhead**: limits the number of concurrent calls without extra threads (works well with virtual threads).
- **Connection-pool partitioning**: separate pools per downstream or priority class.
- **Process-, pod-, cluster- and cell-level isolation**: different services, namespaces, or whole independent "cells" so failures and noisy tenants stay contained.
- **Resource quotas**: Kubernetes CPU and memory limits and namespace quotas are infrastructure bulkheads.
- **Resilience4j documented defaults** (Camel's documentation of the library's options): maximum concurrent calls 25 and maximum wait duration 0 (reject immediately when full) for the semaphore bulkhead.
- **Sizing**: concurrency needed by Little's Law: *concurrent calls = arrival rate x average latency*.

### How It Works
Verified with real threads (pool of 10, 30 requests to a hung dependency, then one request to an unrelated fast endpoint):
- **Shared pool, no timeout**: the fast endpoint waited **8,810 ms** (queued behind hung calls).
- **Shared pool with a 0.5 s caller timeout**: **1,310 ms**.
- **Separate pools (bulkhead)**: **11 ms**: the fast endpoint was unaffected by the hung dependency because it had its own capacity.

When the bulkhead for the slow dependency is full, further calls to it are rejected immediately (or wait briefly) while everything else continues.

### Architecture / Internal Mechanics
```
              +-- pool A (10)  ---> slow dependency   (saturates, rejects excess)
requests ---> |
              +-- pool B (10)  ---> fast dependency   (unaffected)
```
A bulkhead limits **concurrency**, not rate; it caps how much of the system one dependency can consume. It pairs naturally with timeouts (so slots are released) and circuit breakers (so slots are not wasted on a dependency known to be down).

### Practical Examples
```java
// semaphore bulkhead, illustrative
Bulkhead paymentsBulkhead = Bulkhead.of("payments", BulkheadConfig.custom().maxConcurrentCalls(20).maxWaitDuration(Duration.ZERO).build());
// dedicated executors per dependency
ExecutorService paymentsPool = new ThreadPoolExecutor(10, 10, 0, SECONDS, new ArrayBlockingQueue<>(20), namedThreads("payments"), new AbortPolicy());
```
Separate connection pools for OLTP and reporting queries; separate worker groups for interactive and batch traffic; per-tenant concurrency limits to contain noisy neighbours; critical and non-critical dependencies in different pools.

### Trade-offs & Design Decisions
Isolation costs capacity efficiency (resources reserved but idle) and configuration; too many small pools waste capacity and complicate tuning, too few lose isolation. Choose boundaries along failure domains (dependency, tenant, priority). Semaphore bulkheads are cheaper (no thread hand-off) but do not isolate blocked threads' stack usage on platform threads; thread-pool bulkheads isolate more strongly but add context switching and lose thread-local context. With virtual threads, semaphores are the natural bulkhead.

### Failure / Performance Considerations
Pools sized by guesswork (too small rejects healthy traffic, too large offers no protection); rejected requests without a meaningful fallback or error; context (MDC, security, transaction) lost across thread-pool hand-offs; queues in front of bulkheads hiding saturation; a shared downstream (a database) behind separate pools still being the common bottleneck; configuration drift; reserved capacity wasted.

### Technical Lead Perspective
Define isolation boundaries explicitly in design reviews (dependency, tenant, priority), size bulkheads from measured latency and rate, expose saturation and rejection metrics, and test with a hung dependency to confirm that unrelated functions remain healthy.

### Must Know
Purpose of isolation; thread-pool vs semaphore bulkheads; sizing from arrival rate times latency; combination with timeouts and breakers.

### Should Know
Infrastructure-level bulkheads (quotas, namespaces); cell architecture; context propagation caveats; reserved capacity trade-off.

### Deep Dive
Cell-based architecture and shuffle sharding; adaptive concurrency limits; priority-aware isolation; bulkheads with virtual threads.

### Quick Revision Checklist
- [ ] Explain how one hung dependency exhausts a shared pool
- [ ] Size a bulkhead with Little's Law
- [ ] Compare thread-pool and semaphore bulkheads
- [ ] Name three levels at which bulkheads can be applied

────────

## 13.5 Rate Limiting

### Concept
**Rate limiting** caps the number of requests a client or caller may make in a period. As a resilience tool it protects a service from overload by badly behaved or overly aggressive clients, enforces fairness and quotas, and limits the damage a runaway client (or a retry storm) can do. Chapter 6 (6.10) covers API-level rate limiting; this topic covers it as part of fault tolerance and compares algorithms.

### Core Concepts
- **Algorithms**: fixed window, sliding window (log or counter), token bucket, leaky bucket.
- **Token bucket**: tokens refill at rate *r* up to capacity *C*; each request consumes a token; permits bursts up to *C* and a sustained rate *r*.
- **Dimensions**: per client, user, API key, tenant, IP, endpoint, or global.
- **Placement**: edge gateway, in-service, and on outbound calls (client-side limiting to protect a dependency).
- **Response**: `429 Too Many Requests` with `Retry-After`; clients must back off (13.2).
- **Distributed enforcement**: shared counters (Redis, gateway) or approximate local limits.
- **Rate limiting vs load shedding vs backpressure**: rate limiting is *per-caller policy*; load shedding is *global self-protection* (13.6); backpressure signals upstream to slow down.

### How It Works
Simulated (own code), limit 100 requests per second:
- **Window-boundary burst**: 200 requests arriving within 0.2 s straddling a window edge (100 just before and 100 just after) were **all 200 allowed by a fixed-window limiter** (twice the intended limit within a fraction of a second), whereas a token bucket (rate 100/s, capacity 100) allowed **119** (the burst capacity plus refill).
- **Sustained overload**: a steady 500 requests/s for 4 s against a token bucket with rate 100/s and burst 20 allowed **419 of 2,000** (about 105 per second sustained: 20 burst tokens plus 100/s over 4 s).

### Architecture / Internal Mechanics
```
tokens = min(capacity, tokens + elapsed * rate); if tokens >= 1: tokens -= 1; allow; else reject (429)
```
Fixed windows are cheap (one counter per window) but allow up to twice the limit at boundaries; token buckets and sliding windows smooth this at slightly higher cost. In a distributed setting the limiter state must be atomic and shared (for example a Lua script or atomic increment in Redis) or accepted as approximate with per-instance limits (effective global limit approximately instances x per-instance limit).

### Practical Examples
Per-client limits at the gateway (tiers by plan); a global limiter in front of an expensive endpoint; client-side limiters when calling a vendor API with a quota; Resilience4j `RateLimiter` or Bucket4j in-process; per-tenant limits to contain noisy neighbours (a bulkhead-like effect on rate rather than concurrency). Clients honour `Retry-After` with jittered backoff.

### Trade-offs & Design Decisions
Strict limits protect capacity but may reject legitimate bursts; token buckets allow controlled bursts. Edge limits are cheap and broad; in-service limits understand business cost (expensive vs cheap calls). Define behaviour when the limiter's store fails: fail open (risk overload) or fail closed (risk rejecting everyone). Rate limits complement, not replace, capacity planning, autoscaling and load shedding.

### Failure / Performance Considerations
Limits keyed on spoofable headers or shared IPs; limiter store becoming a bottleneck or single point of failure; inconsistent limits across instances; clients retrying instantly on 429; limits set without regard to the real downstream capacity; unfair limits across tenants; clock issues with time-window algorithms.

### Technical Lead Perspective
Define limit tiers and where each is enforced, the algorithm and burst policy, the limiter's failure mode, and client guidance. Monitor 429 rates per client, alert on sustained throttling, and verify with load tests that downstream limits hold when clients hit their limits simultaneously.

### Must Know
Token bucket and window algorithms and their burst behaviour; fixed-window boundary problem; 429 and `Retry-After`; placement options; difference from load shedding.

### Should Know
Distributed limiter design; per-tenant limits; fail-open vs fail-closed; client-side limiting.

### Deep Dive
GCRA and leaky-bucket as a meter; Redis atomic implementations; adaptive rate limits; quota systems and burst credits.

### Quick Revision Checklist
- [ ] Explain why a fixed window can allow twice the limit
- [ ] Choose token-bucket parameters for a rate and burst
- [ ] Describe distributed rate limiting options
- [ ] Distinguish rate limiting, load shedding and backpressure

────────

## 13.6 Load Shedding

### Concept
**Load shedding** is a service deliberately rejecting some work when it is overloaded so that it can keep serving the rest well. Under overload a system that accepts everything queues everything, latency explodes, clients time out and retry, and useful throughput collapses. Shedding converts that into a bounded, predictable degradation: some requests fail fast, the rest succeed quickly.

### Core Concepts
- **Overload**: arrival rate exceeds service capacity for long enough that queues build.
- **Admission control**: decide at the door whether to accept a request, based on current load (queue length, concurrency, CPU, latency).
- **Bounded queues**: a queue with a maximum size; beyond it, reject.
- **Prioritisation**: shed low-priority or optional work first (background, batch, non-critical endpoints); protect critical paths.
- **Signals**: queue depth, in-flight requests, p99 latency, CPU/memory, error rate; **adaptive concurrency limits** adjust the allowed concurrency automatically.
- **Rejection response**: `503 Service Unavailable` (or 429) with `Retry-After`, returned quickly and cheaply.
- **Shed early**: reject at the edge or before expensive work (before deserialising large bodies, hitting the database or calling dependencies).
- **LIFO or deadline-aware queues**: serve the newest requests (whose clients are still waiting) and drop those already past their deadline.

### How It Works
Simulated (own model): arrivals at 120 requests per second against a server that can serve 100 per second for 60 seconds (sustained 20% overload).

| Policy | Served | Rejected | Latency p50 / p99 / max |
|---|---|---|---|
| Unbounded FIFO queue | 7,200 | 0 | 6.0 s / 11.9 s / 12.0 s |
| Shed when more than 50 requests in the system | 6,050 | 1,150 (16%) | 0.51 s / 0.51 s / 0.51 s |

With the unbounded queue every request is accepted but latency grows linearly (the backlog grows by 20 requests every second, so the last request waits about 12 s), by which time most clients would have timed out and retried, wasting the work. With shedding the queue is capped at about 50 requests (50 / 100 per second = 0.5 s of delay), so accepted requests are fast; the rejected fraction (16%) matches the excess load (1 - 100/120 = 16.7%).

### Architecture / Internal Mechanics
```
request -> admission check (in-flight < limit AND queue < max AND priority allowed?) -> yes: process | no: reject immediately (503 + Retry-After)
Little's Law: concurrency L = throughput lambda x latency W   -> a concurrency limit caps latency growth at a given throughput
```
Shedding must be **cheap**: the rejection path must cost far less than processing, otherwise the shedder itself falls over. It works best at the outermost layer that can identify request class.

### Practical Examples
Tomcat's bounded accept queue and thread pool (`server.tomcat.threads.max`, `accept-count`) shed by refusing connections once full (chapter 5); a servlet filter returning 503 when in-flight requests exceed a limit; a gateway or mesh with a concurrency or pending-request limit; message consumers that stop fetching when processing lags (backpressure); dropping analytics or recommendation calls first under load; priority queues so checkout traffic outranks browsing.

### Trade-offs & Design Decisions
Shedding rejects some users deliberately, which is better than slowing everyone and then failing; the question is **whom** to reject and how clients react (they must back off, not hammer). Static limits are simple but need tuning; adaptive limits track capacity changes but are more complex. Combine with autoscaling (which is too slow to absorb a sudden spike) and rate limiting (13.5; per-caller fairness) rather than choosing one.

### Failure / Performance Considerations
Unbounded queues hiding overload until memory fails; shedding too late (after expensive work); shedding the wrong traffic (critical requests rejected, optional work served); clients retrying immediately and sustaining overload; metastable failures where retries keep the system overloaded after the original spike has ended; health checks that remove overloaded instances from rotation, pushing more load onto the rest; thresholds that flap.

### Technical Lead Perspective
Define a load-shedding policy per service: the signal, the threshold, priority classes, the rejection response, and the expected client behaviour. Replace unbounded queues with bounded ones, load-test beyond capacity (not just to it) and verify graceful behaviour, and monitor rejection rates and latency of accepted requests.

### Must Know
Why accepting everything under overload is harmful; bounded queues and admission control; prioritisation; fast cheap rejection; difference from rate limiting and backpressure.

### Should Know
Adaptive concurrency limits; LIFO/deadline-aware queues; Little's Law; interaction with retries and autoscaling.

### Deep Dive
Metastable failures; AIMD and gradient-based concurrency limiters; CoDel-style queue management; priority inversion; shedding in message-driven systems.

### Quick Revision Checklist
- [ ] Explain why an unbounded queue makes overload worse
- [ ] Choose a shedding signal and threshold for a service
- [ ] Decide what to shed first in a checkout system
- [ ] Explain how clients should respond to a 503 with `Retry-After`

────────

## 13.7 Graceful Degradation

### Concept
**Graceful degradation** means that when a dependency or resource fails, the system keeps providing a **reduced but useful** service instead of failing completely. Product pages without recommendations, checkout with a delayed confirmation email, search that returns cached results: each trades full functionality for continued availability. It is the product-level counterpart of the technical patterns in this chapter.

### Core Concepts
- **Critical vs non-critical dependencies**: classify each dependency by what the user can do without it.
- **Degradation techniques**:
  - **Fallback values**: defaults, empty results, generic content.
  - **Stale data**: serve cached or last-known-good data (with an indication of staleness).
  - **Reduced functionality**: disable optional features (feature flags, kill switches).
  - **Deferred work**: accept the request and process later (queue), showing a "pending" state.
  - **Static or precomputed responses**: serve from a CDN or snapshot.
  - **Fail-open vs fail-closed**: whether a failed check allows (open) or blocks (closed) the action; security and money checks usually fail closed, optional enrichment fails open.
- **Partial results**: return what succeeded and mark what is missing.
- **Kill switches and feature flags**: turn off expensive or failing features quickly.
- **Degradation modes tested and observable**: it must be possible to see and rehearse the degraded state.

### How It Works
A request handler calls its dependencies through timeouts, breakers and bulkheads; when a non-critical dependency fails or is rejected, the handler substitutes a fallback and continues. Metrics record each fallback use so degradation is visible rather than silently masking an outage.

### Architecture / Internal Mechanics
```
GET /product/42
  core data (database)       -> required: on failure return error
  price service              -> required: on failure serve cached price with "as of" time, or hide buy button
  recommendations service    -> optional: on failure/open breaker return []   (page still renders)
  reviews service            -> optional: on failure show "reviews unavailable"
```
Each branch has its own timeout, breaker and bulkhead so that a slow optional dependency cannot consume the request's whole time budget; optional calls can run in parallel with a short deadline and be dropped if late.

### Practical Examples
```java
Recommendations recs;
try { recs = recsBreaker.executeSupplier(() -> recsClient.forProduct(id)); }   // short timeout configured on the client
catch (CallNotPermittedException | TimeoutException | RuntimeException e) {
    metrics.counter("fallback.recommendations").increment();
    recs = Recommendations.empty();                                               // degrade: page renders without them
}
```
Other examples: a read-only mode during a database failover (writes return a clear temporary-unavailable message); serving cached search results when the search cluster is down; accepting orders into a queue when the payment provider is unavailable and confirming later; disabling expensive features under load via a flag.

### Trade-offs & Design Decisions
Degradation improves availability but adds code paths that must be tested, and can hide failures if not monitored. Serving stale data requires deciding acceptable staleness and labelling it. Fallbacks must be simpler and more reliable than the primary path (a fallback that calls another remote service is another failure point). For correctness-critical operations (payments, authorisation) failing clearly is often better than degrading silently.

### Failure / Performance Considerations
Fallbacks that fail or are themselves slow; silent degradation unnoticed by operators (no metrics or alerts); stale or default data causing incorrect business behaviour (wrong prices, wrong inventory); degraded modes never exercised until an incident; cache stampedes when many requests fall back to the same expensive path; feature flags that cannot be flipped under duress; cascading degradation (a fallback increasing load on another system).

### Technical Lead Perspective
Make degradation a design requirement: for each dependency decide critical or optional, the fallback, the user-visible behaviour and the owner. Require metrics and alerts on fallback usage, test degraded modes in game days, and keep a runbook of kill switches. Agree with product owners what "reduced service" means.

### Must Know
Critical vs non-critical dependencies; fallback, stale data, deferral and feature-flag techniques; fail-open vs fail-closed; need for observability of fallbacks.

### Should Know
Partial results; read-only modes; static/cached responses; testing degraded modes.

### Deep Dive
Harvest/yield trade-offs; priority-based degradation under overload; brownout techniques (reducing quality to keep latency); progressive feature shedding.

### Quick Revision Checklist
- [ ] Classify the dependencies of a product page as critical or optional
- [ ] Design a fallback and its metric for each optional dependency
- [ ] Decide fail-open or fail-closed for three checks
- [ ] Explain how you would test a degraded mode

────────

## 13.8 Failover and Health Checks

### Concept
**Failover** is switching service from a failed component to a standby so that service continues: a database replica promoted to primary, traffic redirected to another instance, zone or region. **Health checks** are how the system decides a component has failed or is ready for traffic. Together they determine recovery time (RTO) and data loss (RPO), and mistakes in either cause outages that are worse than the failure they were meant to handle.

### Core Concepts
- **Redundancy models**: *active-active* (all nodes serve traffic; capacity must absorb loss), *active-passive* (standby takes over; cold, warm or hot), *N+1* capacity.
- **Failover scopes**: instance, zone, region; automatic vs manual (a human decision is sometimes safer for data-loss-prone failovers).
- **Failure detection time**: roughly `check interval x failure threshold` plus propagation (DNS TTL, load-balancer deregistration, connection draining).
- **Health check types**: *liveness* (is the process broken beyond recovery; restart it), *readiness* (can it serve traffic now; remove it from load balancing), *startup* (is it still starting) (chapter 5, 5.6); load-balancer checks (TCP, HTTP); deep vs shallow checks.
- **Data aspects**: replication lag and synchronous vs asynchronous replication determine possible data loss on failover (chapter 8, 8.9); **fencing** prevents the old primary acting after failover (chapter 12, 12.10).
- **Failback**: returning to the original primary, often riskier than failover.
- **Split brain**: two active primaries after a partition or a premature failover.

### How It Works
A monitor (load balancer, orchestrator, database failover manager) probes each node; after N consecutive failures it marks the node unhealthy. For stateless instances the load balancer stops routing to it. For a database primary a failover manager elects and promotes a replica, redirects clients, and fences the old node. Verified building blocks from earlier chapters: on PostgreSQL 16 an asynchronous replica served stale data while replay was paused (chapter 8, 8.9), so promoting a lagging replica loses the most recent commits; and an advisory-lock election moved leadership automatically when the leader's connection died (chapter 12, 12.10).

### Architecture / Internal Mechanics
```
Client -> DNS/LB -> [Zone A: instances + primary DB] | [Zone B: instances + replica DB]
Health check: probe every 5 s, unhealthy after 3 failures  => detection ~15 s (+ DNS TTL / connection draining)
Failover: promote replica -> repoint writers -> fence old primary -> verify -> alert
```
Recovery objectives drive design: lower RTO means hotter standbys and faster detection (with more false positives); lower RPO means synchronous replication (with higher write latency and dependence on the standby).

### Practical Examples
Kubernetes: readiness removes a pod from the Service endpoints; liveness restarts the container; a startup probe protects slow JVMs. Load balancers: HTTP health endpoint returning 200 only when the instance can serve. Databases: managed services with automatic failover across zones, or Patroni-style managers with a consensus store. DNS failover with short TTLs for regional redirection (but clients and resolvers may cache beyond TTL).

### Trade-offs & Design Decisions
**Do not include external dependencies (database, downstream APIs) in liveness checks**: a shared dependency outage would make every instance fail its liveness check and be restarted repeatedly, deepening the incident. Use readiness (or degrade gracefully) for dependency awareness, and keep checks fast, cached and bounded by timeouts. Aggressive thresholds fail over quickly but flap on transient blips; conservative ones prolong outages. Automatic failover reduces RTO but can cause split brain or data loss if triggered wrongly; require fencing and quorum-based decisions.

### Failure / Performance Considerations
Restart storms from dependency-based liveness; flapping from sensitive checks; health endpoints that pass while the service is functionally broken (shallow) or fail because an unrelated dependency is slow (too deep); failing over to a replica that is lagging or undersized for full load; both zones believing the other is down; clients and DNS caches still pointing at the old primary; capacity loss on failover pushing the surviving instances into overload (N+1 not provisioned); untested failover paths failing in the real event; long failback with data divergence.

### Technical Lead Perspective
State RTO and RPO per system and verify them by rehearsal (kill a node, a zone; promote a replica) at regular intervals. Publish health-check standards (what liveness, readiness and startup contain, timeouts, caching), provision N+1 capacity, require fencing for stateful failover, and keep runbooks for manual failover and failback.

### Must Know
Active-active vs active-passive; detection time arithmetic; liveness vs readiness and why liveness excludes external dependencies; RTO/RPO and replication lag; split brain and fencing.

### Should Know
Deep vs shallow checks; DNS caching effects; N+1 capacity; failback risks; automatic vs manual failover.

### Deep Dive
Consensus-based failover managers; multi-region architectures (active-active with conflict resolution); graceful connection draining; health-check design under partial failures; chaos testing of failover.

### Quick Revision Checklist
- [ ] Compute failure detection time for a given probe configuration
- [ ] Explain why dependency checks do not belong in liveness
- [ ] Describe a database failover with fencing and its RPO
- [ ] List what to rehearse in a failover drill

────────

## 13.9 Cascading Failures and Dependency Failures

### Concept
A **cascading failure** is a failure that spreads: one component's problem causes failures in the components that depend on it, which cause failures in theirs, until much of the system is down. Most large outages are cascades rather than single failures. **Dependency failures** (a downstream service, database, cache or third-party API becoming slow or unavailable) are the usual trigger, and the *response* of callers (waiting, retrying, restarting) is usually what turns a local problem into a global one.

### Core Concepts
- **Mechanisms of cascade**:
  - **Resource exhaustion**: threads, connections, memory, file descriptors held by calls to a slow dependency (13.1, 13.4).
  - **Retry amplification** and retry storms (13.2).
  - **Load redistribution**: a failed instance's traffic lands on survivors, overloading them in turn (N+1 violated).
  - **Thundering herd**: many clients or caches hit a recovering dependency simultaneously (cache expiry, restart, reconnect storms).
  - **Health-check-induced failures**: removing overloaded instances or restarting healthy ones (13.8).
  - **Queue growth** hiding overload until memory or latency fails (13.6).
- **Metastable failure**: a self-sustaining overload state that persists after the trigger is gone because retries and backlog keep load above capacity.
- **Critical-path vs optional dependencies**; **blast radius** (how much one failure affects); **shared fate** (components sharing a database, cache, cluster or network).
- **Availability arithmetic**: serial dependencies multiply availability; fan-out increases the chance that at least one dependency is slow (tail latency).

### How It Works
Chain observed across this chapter's experiments: a hung dependency plus a shared pool left an unrelated fast endpoint waiting **8.8 s** instead of 11 ms (13.1, 13.4); layered retries turned one failing call into **27 or 81** backend calls (chapter 12, 12.5); synchronised retries sent the same wave back repeatedly while jittered retries cut wasted load by about 45% (13.2); a breaker cut caller thread-seconds spent on a dead dependency from **4,030 to 64** (13.3); and an unbounded queue under 20% overload pushed latency to **12 s** while shedding kept accepted requests at 0.5 s (13.6). Each mechanism is simple; the failures arise when they combine.

### Architecture / Internal Mechanics
```
slow dependency -> callers hold threads (no timeout) -> pool exhausted -> callers' callers time out -> they retry (x3 x3) -> dependency buried
                -> health checks fail -> instances restarted/removed -> survivors overloaded -> cache cold after restart -> herd on database ...
Defences, in layers: timeouts -> bulkheads -> circuit breakers -> retry budgets/jitter -> load shedding -> graceful degradation -> capacity headroom
```
Defence in depth matters because each mechanism covers a different part of the cascade; no single pattern prevents it. Capacity planning (N+1, headroom for failover) and deployment safety (canaries, gradual rollouts, fast rollback) prevent many triggers.

### Practical Examples
Dependency classification for a checkout service (illustrative design, not measured values):

| Dependency | Criticality | Timeout | Retry | Breaker | Bulkhead | Fallback |
|---|---|---|---|---|---|---|
| Orders database | critical | 2 s | transaction retry on deadlock only | no (connection pool limits) | pool | fail with clear error |
| Payment provider | critical | 3 s | none without idempotency key; then 1 retry | yes | 20 concurrent | queue and confirm later |
| Inventory service | critical | 1 s | 1 retry (idempotent read) | yes | 30 | fail checkout item |
| Recommendations | optional | 200 ms | none | yes | 10 | empty list |
| Email notification | optional | async | broker retries | n/a | n/a | deferred via queue |
Failure drills: slow one dependency by 10 seconds, kill one instance under load, expire the cache at peak, and confirm the system degrades as designed.

### Trade-offs & Design Decisions
More defences mean more configuration and more ways to misconfigure (documented in practice: stacked retries and breakers with unclear order create surprises); keep policies standardised and few, and test them together. Capacity headroom costs money but is the simplest defence against load redistribution. Prefer asynchronous, queue-based coupling for non-critical flows so their failures do not enter the request path.

### Failure / Performance Considerations
Hidden dependencies (library calling a remote service, shared infrastructure) discovered only during an outage; dependency cycles; correlated failures (shared zone, DNS, certificate expiry, configuration push) bypassing redundancy; a safety mechanism (health check, autoscaler, retry) amplifying the failure; recovery failures (cold caches, thundering herds, connection storms) after the trigger is resolved; lack of observability across hops to locate the origin.

### Technical Lead Perspective
Maintain a dependency map with criticality, SLOs and owners; require a failure analysis for each new dependency (what happens when it is slow, down or wrong); standardise resilience configuration; run regular game days and automated fault injection (latency, errors, pod kill, zone loss); invest in distributed tracing and per-dependency metrics; and write post-incident reviews that fix systemic causes (missing timeout, unbounded queue) rather than individual mistakes.

### Must Know
How cascades form (exhaustion, retries, redistribution, herds); metastable failures; layered defences and their roles; classification of critical vs optional dependencies; blast radius.

### Should Know
Availability arithmetic; shared-fate risks; recovery-phase failures; dependency maps and failure drills.

### Deep Dive
Metastable failure frameworks; correlated-failure analysis; chaos engineering practice and tooling; cell-based architecture for blast-radius reduction; Amdahl-style limits of redundancy.

### Quick Revision Checklist
- [ ] Trace a cascade from a slow dependency to a global outage
- [ ] List the layered defences and the part of the cascade each stops
- [ ] Classify and design policies for five dependencies
- [ ] Describe three fault-injection experiments you would run

────────

## 13.10 Resilient Service Design

### Concept
Resilient service design is the discipline of building services that **keep meeting their objectives under failure, overload and change**. It combines the mechanisms in this chapter with sound architecture (statelessness, idempotency, bounded resources, asynchronous decoupling) and with operational practice (observability, SLOs, drills, safe deployments). It is a set of design rules and review questions, not one library.

### Core Concepts
- **Design principles**:
  - **Bound everything**: threads, queues, connections, retries, request sizes, time.
  - **Fail fast and visibly**: timeouts, explicit errors, metrics.
  - **Isolate failure domains**: bulkheads, cells, separate pools.
  - **Make operations idempotent** so retries and redelivery are safe (chapter 12, 12.6).
  - **Prefer asynchronous coupling** for non-critical or latency-tolerant flows (queues, events).
  - **Stay stateless** where possible; externalise state to systems with defined consistency and replication.
  - **Degrade gracefully** with defined fallbacks.
  - **Provision headroom** (N+1, autoscaling with limits).
  - **Deploy safely**: canaries, gradual rollout, fast rollback, backward-compatible migrations.
- **SLIs/SLOs and error budgets** (chapter 29) turn reliability into measurable targets and drive trade-offs between feature work and reliability work.
- **Observability**: per-dependency latency, error and saturation metrics; tracing; structured logs with correlation ids.
- **Operational readiness**: runbooks, on-call, alerts tied to symptoms, game days.
- **Resilience pattern composition**: timeouts, bulkheads, breakers, retries, rate limits and shedding must be applied in a deliberate order and kept consistent; library-specific decoration order should be documented for your stack.

### How It Works
Apply a repeatable review to each service and each dependency: (1) list the dependencies and classify them; (2) set timeouts and a deadline budget; (3) decide retry eligibility and idempotency; (4) isolate with bulkheads; (5) add breakers where sustained failure is possible; (6) define fallbacks and the degraded user experience; (7) bound queues and define shedding; (8) define health checks and failover behaviour; (9) add metrics, alerts and runbooks; (10) test with fault injection and load beyond capacity.

### Architecture / Internal Mechanics
```
request -> [rate limit / admission control] -> [deadline budget]
        -> per dependency: [bulkhead] -> [timeout] -> [breaker] -> [retry (idempotent only, jittered, budgeted)] -> call
        -> fallback / degraded response on failure
cross-cutting: health & readiness, metrics/traces, bounded queues, graceful shutdown, safe deployment
```
Order matters and differs between libraries; what matters for design is the principle that retries must be counted by the breaker, timeouts bound each attempt and the whole call, and rejections from breakers or bulkheads are not retried.

### Practical Examples
A resilient checkout service: request deadline 3 s; payment call behind a breaker and bulkhead with an idempotency key and one jittered retry; inventory reads with a short timeout; recommendations optional with a 200 ms budget and an empty fallback; outbox-based publishing of order events so downstream outages do not block checkout (chapter 11, 11.7); readiness depends on the database pool but liveness only on process health; bounded request queue with 503 shedding; autoscaling plus N+1 headroom; a runbook for payment-provider outage (queue orders, notify, reconcile). Verification: a game day that slows the payment provider and kills a pod under load.

### Trade-offs & Design Decisions
Resilience costs complexity, capacity and development effort; spend it where failure is expensive (critical paths, revenue, safety) and keep simple, uniform defaults elsewhere. Prefer fewer, well-understood mechanisms applied consistently over many bespoke ones. Choose redundancy levels from business RTO/RPO and cost. Build versus buy: use mature libraries or mesh features for patterns rather than writing them, but understand their defaults (for example a default minimum number of calls of 100 for a circuit breaker means low-traffic callers may never trip it).

### Failure / Performance Considerations
Anti-patterns: no timeouts; retries at every layer; unbounded queues and pools; shared pools across dependencies; liveness checks calling dependencies; synchronous chains for non-critical work; fallbacks never tested; resilience libraries configured with copied defaults; capacity planned for the average rather than the failure case; deployments that cannot be rolled back; alerts on causes rather than symptoms. Over-engineering: breakers and bulkheads on every internal call without evidence, making behaviour opaque.

### Technical Lead Perspective
Own the resilience standard: a template (timeouts, retry, breaker, bulkhead, shedding defaults), a design-review checklist, a shared client library or mesh policy, a dependency map, SLOs with error budgets, and a regular fault-injection programme. Coach the team to ask in every design review: what happens when this is slow, down, wrong, duplicated, or overloaded? Track resilience incidents and close systemic gaps.

### Must Know
The design principles (bound everything, isolate, fail fast, idempotency, degrade, headroom, safe deployments); the review sequence; why mechanisms must be composed deliberately; SLOs and drills as verification.

### Should Know
Pattern ordering considerations; async decoupling; cell architecture; error budgets; runbook content.

### Deep Dive
Resilience engineering (adaptive capacity, learning from incidents); chaos engineering practice; capacity modelling and queueing theory; mesh-level resilience policies; multi-region designs.

### Quick Revision Checklist
- [ ] Walk through the ten-step review for a service with three dependencies
- [ ] List ten resilience anti-patterns
- [ ] Explain how timeouts, bulkheads, breakers, retries and shedding compose
- [ ] Describe a game day that validates a resilience design

────────

## References and Verification Notes

- **Run in the authoring sandbox**:
  - **Java 21 `HttpClient`** against a local server that accepted TCP connections and never responded: default client no request timeout (still waiting after 2 s); `HttpRequest.timeout(500 ms)` gave `HttpTimeoutException` after 502 ms; closed port gave `ConnectException` after 8 ms.
  - **Real threads** (pool of 10, 30 requests to a 3 s-hung dependency, then one fast-endpoint request): shared pool 8,810 ms, shared pool with 0.5 s caller timeout 1,310 ms (timeout modelled by the caller releasing its thread), separate pools 11 ms.
- **Own simulations (discrete or virtual-clock; they demonstrate logic, not real systems)**:
  - Retry strategies for 1,000 clients vs capacity 100 per tick: totals 5,500 / 5,500 / 5,500 / 3,002 requests; later-tick peaks 900 / 900 / 900 / 537; completion ticks 10 / 46 / 319 / 33 for immediate, fixed, exponential without jitter, exponential with full jitter.
  - Circuit breaker on a virtual clock (window 20, 50% threshold, 5 s open, 3 probes; 50 calls/s; dependency down 20 s to 60 s; 2 s cost per failed call): dependency calls 5,000 vs 3,008, caller thread-seconds 4,030 vs 64, closed again at 60.2 s.
  - Token bucket vs fixed window: 200 requests straddling a window edge, fixed window allowed 200, token bucket (100/s, cap 100) allowed 119; steady 500/s for 4 s vs bucket (100/s, burst 20) allowed 419 of 2,000.
  - Load shedding (arrival 120/s, service 100/s, 60 s): unbounded queue p50 6.0 s, p99 11.9 s, max 12.0 s; shedding at more than 50 in system: 16% rejected, latency 0.51 s.
  - Retry amplification of 27 and 81 backend calls (chapter 12 run).
- **Checked against documentation found by search (secondary source)**: Resilience4j defaults as reproduced in Apache Camel's Resilience4j configuration pages (https://camel.apache.org/components/next/eips/resilience4jConfiguration-eip.html and versioned variants): failure rate threshold 50%, sliding window size 100, minimum number of calls 100, wait duration in open state 60 s, permitted calls in half-open state 10, slow call duration threshold 60 s (60,000 ms), bulkhead maximum concurrent calls 25 and maximum wait 0. These are Camel's statements about the library's options, not Resilience4j's own documentation.
- **Not run and not verified**: Resilience4j, Spring Cloud CircuitBreaker or any resilience library code (not downloadable in the sandbox); the library decoration order of retry, breaker, rate limiter, time limiter and bulkhead; Resilience4j Retry defaults; Hystrix's maintenance status; Kubernetes probe semantics and Tomcat accept-queue behaviour (from earlier chapters' general knowledge); real load-shedding or adaptive-concurrency implementations; real failover (promotion, DNS TTL behaviour); metastable failure research cited from general knowledge; the illustrative dependency table values (timeouts, limits) are design examples, not measurements.
