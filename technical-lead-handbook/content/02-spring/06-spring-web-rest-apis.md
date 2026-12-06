# 6. Spring Web & REST APIs

Each topic below follows the agreed 12-part note structure on its own: Concept, Core Concepts, How It Works, Architecture / Internal Mechanics, Practical Examples, Trade-offs & Design Decisions, Failure / Performance Considerations, Technical Lead Perspective, Must Know, Should Know, Deep Dive, Quick Revision Checklist.

Topics: 6.1 HTTP Fundamentals, Methods and Status Codes · 6.2 REST Principles and Resource Design · 6.3 Request/Response Lifecycle in Spring MVC · 6.4 DTOs and Validation · 6.5 Exception Handling and @ControllerAdvice · 6.6 Pagination, Sorting and Filtering · 6.7 API Versioning and Compatibility · 6.8 Idempotency · 6.9 Authentication and Authorization · 6.10 Rate Limiting · 6.11 API Documentation

Scope note: this chapter describes Spring MVC (the servlet-based stack). Spring WebFlux is the reactive alternative and is mentioned only where it changes a decision.

────────

## 6.1 HTTP Fundamentals, Methods and Status Codes

### Concept
HTTP is the request/response protocol under almost every REST API. A request carries a method, a target URI, headers and an optional body; a response carries a status code, headers and an optional body. The semantics (what each method and status code *means*) are defined by the HTTP Semantics specification (RFC 9110), and well-designed APIs rely on those semantics so that clients, caches, proxies and gateways behave correctly.

### Core Concepts
- **Methods**:
  - `GET` read; `HEAD` headers only; `OPTIONS` capabilities.
  - `POST` create or perform a non-idempotent action.
  - `PUT` replace a resource at a known URI.
  - `PATCH` partial update.
  - `DELETE` remove.
- **Safe methods** do not change server state (`GET`, `HEAD`, `OPTIONS`, `TRACE`). **Idempotent methods** have the same intended effect whether sent once or many times (the safe methods plus `PUT` and `DELETE`). `POST` and `PATCH` are not idempotent by definition.
- **Status classes**: 1xx informational, 2xx success, 3xx redirection, 4xx client error, 5xx server error.
- **Frequently used codes**:

| Code | Meaning and typical use |
|---|---|
| 200 OK | success with a body |
| 201 Created | resource created; send `Location` |
| 202 Accepted | accepted for asynchronous processing |
| 204 No Content | success without a body (common for `DELETE`/`PUT`) |
| 304 Not Modified | conditional `GET` matched the cached `ETag` |
| 400 Bad Request | malformed or syntactically invalid request |
| 401 Unauthorized | **unauthenticated** (credentials missing or invalid); include `WWW-Authenticate` |
| 403 Forbidden | authenticated but not permitted |
| 404 Not Found | resource absent (also used to avoid revealing existence) |
| 405 / 415 / 406 | method not allowed / unsupported media type / not acceptable |
| 409 Conflict | state conflict (duplicate, version conflict) |
| 412 Precondition Failed | `If-Match`/`If-Unmodified-Since` failed |
| 422 Unprocessable Content | syntactically valid but semantically invalid |
| 429 Too Many Requests | rate limited; send `Retry-After` |
| 500 / 502 / 503 / 504 | server error / bad gateway / unavailable / gateway timeout |

- **Headers that matter**: `Content-Type`, `Accept`, `Authorization`, `Cache-Control`, `ETag`, `If-Match`, `If-None-Match`, `Location`, `Retry-After`, `traceparent` (trace context).

### How It Works
A client opens a connection (TLS for HTTPS), sends a request, and the server routes it to a handler, which returns a status and body. HTTP/1.1 uses persistent connections; HTTP/2 multiplexes many requests on one connection. Intermediaries (gateways, proxies, CDNs) act on the semantics: they may cache `GET`s and retry idempotent requests, which is why using the right method matters.

### Architecture / Internal Mechanics
```
Client --TLS--> [CDN / gateway / load balancer] --> service
Method semantics => caching (GET), automatic retry safety (idempotent methods), preflight (CORS OPTIONS)
```
Conditional requests: the server returns an `ETag`; the client sends `If-None-Match` to revalidate (304) or `If-Match` to guard an update against lost writes (412 on mismatch).

### Practical Examples
```
POST /api/v1/orders            -> 201 Created, Location: /api/v1/orders/9001
GET  /api/v1/orders/9001       -> 200 OK, ETag: "v3"
PUT  /api/v1/orders/9001 (If-Match: "v3") -> 200/204, or 412 if the order changed since v3
DELETE /api/v1/orders/9001     -> 204 No Content (repeat call: 204 or 404; effect is the same)
```
Choosing between 400 and 422: use 400 when the request cannot be parsed or is structurally wrong; use 422 (or 400, consistently) when it parses but violates business or semantic rules. Pick one convention per API and document it.

### Trade-offs & Design Decisions
Precise status codes help clients, but too many bespoke codes complicate client logic; stay within standard semantics and put detail in the error body. `404` versus `403` for resources the caller may not see is a security trade-off (hiding existence versus clarity). `PUT` (replace) versus `PATCH` (partial) depends on whether clients can send complete representations.

### Failure / Performance Considerations
Returning 200 with an error body defeats monitoring, caching and client libraries; using `GET` for state changes breaks caching and prefetch safety; misusing 401 and 403 confuses clients; retrying non-idempotent `POST`s causes duplicates; missing timeouts at proxies; large payloads without limits; unbounded headers.

### Technical Lead Perspective
Publish a short HTTP usage guide (method semantics, status-code table, error format, conditional-request policy) and enforce it in review and with API linting. Insist that metrics use status classes so error rates are meaningful.

### Must Know
Methods and their safety/idempotency; the common status codes and their correct use (especially 401 vs 403, 201, 204, 409, 429); `Location` on create; stateless request/response model.

### Should Know
`ETag` and conditional requests; 202 for async work; 400 vs 422; CORS preflight with `OPTIONS`; HTTP/2 benefits.

### Deep Dive
Caching directives and validation; content negotiation; HTTP/2 multiplexing and head-of-line blocking; HTTP/3 over QUIC; proxy retry behaviour.

### Quick Revision Checklist
- [ ] Classify each method as safe and/or idempotent
- [ ] Pick the right status for ten given outcomes
- [ ] Explain 401 vs 403 and 400 vs 422
- [ ] Use `ETag` with `If-Match` to prevent lost updates

────────

## 6.2 REST Principles and Resource Design

### Concept
REST (Representational State Transfer) is an architectural style for networked systems. In practice, "REST API" usually means a resource-oriented HTTP API: nouns as URIs, standard methods, stateless requests, and representations (usually JSON). Good resource design makes an API predictable, cacheable and evolvable.

### Core Concepts
- **Constraints**: client-server, **stateless**, cacheable, uniform interface, layered system (and optional code-on-demand).
- **Resource**: a named concept (`order`, `customer`) identified by a URI; a **representation** (JSON) is its current state as transferred.
- **Collections and items**: `/orders` and `/orders/{id}`; sub-resources `/orders/{id}/items`.
- **Naming**: plural nouns, lowercase, hyphenated; avoid verbs in paths except for genuine actions (`POST /orders/{id}/cancel`).
- **Richardson maturity levels**: 0 single endpoint; 1 resources; 2 HTTP verbs and status codes; 3 hypermedia (HATEOAS). Most production APIs are level 2.
- **Statelessness**: each request carries what the server needs (for example a token); no server-side session is required between requests, which is what enables horizontal scaling.

### How It Works
Clients discover URIs from documentation (or links, in hypermedia APIs), then use standard methods against them. The server maps a method plus URI to a handler, loads state from storage, and returns a representation and status code.

### Architecture / Internal Mechanics
```
GET    /orders?status=PAID&page=0     collection (filter/page)
POST   /orders                        create
GET    /orders/{id}                   item
PUT    /orders/{id}                   replace
PATCH  /orders/{id}                   partial update
DELETE /orders/{id}                   remove
POST   /orders/{id}/cancel            action that is not plain CRUD
```
Statelessness means any instance behind the load balancer can serve any request.

### Practical Examples
Modelling a "transfer money" operation: either treat the transfer as a resource (`POST /transfers` creating a `transfer` with its own id and status, which supports idempotency and later retrieval) or as an action. The resource approach usually fits auditing and asynchronous processing better than `POST /accounts/1/withdraw-and-deposit`.

### Trade-offs & Design Decisions
Strict REST (hypermedia) maximises evolvability but is rarely worth its client complexity; level 2 with a published contract is the pragmatic default. Resource-oriented design suits CRUD-like domains; command-style actions or RPC (gRPC) suit operations that are not naturally resources. Nested URIs express ownership but deep nesting is brittle; prefer shallow URIs with filters. REST versus GraphQL versus gRPC: REST for broad public use and HTTP caching, gRPC for typed internal low-latency calls, GraphQL for flexible client-driven reads at the cost of caching and server complexity.

### Failure / Performance Considerations
Chatty APIs needing many calls per screen; over-fetching; inconsistent naming; verbs in URIs; leaking internal ids or database structure; session state sneaking in (breaking horizontal scaling); resources too coarse, making large payloads.

### Technical Lead Perspective
Create API guidelines (naming, plural nouns, filtering parameters, error format, pagination, versioning) and a review process; design resources from consumer use cases; avoid exposing the database schema directly.

### Must Know
The REST constraints; resource and representation; URI naming; statelessness and why it enables scaling; Richardson level 2.

### Should Know
Modelling actions as resources; HATEOAS trade-offs; REST vs gRPC vs GraphQL.

### Deep Dive
Hypermedia formats; cacheability design; resource granularity and aggregates (DDD); API-first design.

### Quick Revision Checklist
- [ ] List the REST constraints and explain statelessness
- [ ] Design URIs for a given domain, including one action
- [ ] Justify level 2 over level 3
- [ ] Compare REST, gRPC and GraphQL

────────

## 6.3 Request/Response Lifecycle in Spring MVC

### Concept
Spring MVC maps HTTP requests to Java handler methods through a front controller, the `DispatcherServlet`. Knowing the pipeline tells you where each cross-cutting concern belongs (filters, interceptors, argument resolution, message conversion, exception handling) and where time and threads are spent.

### Core Concepts
- **Servlet container** (embedded Tomcat) with a worker thread per request in the classic model.
- **Filters** (`jakarta.servlet.Filter`): wrap the whole servlet processing (security, logging, CORS, compression).
- **`DispatcherServlet`**: front controller.
- **`HandlerMapping`**: finds the controller method for the request.
- **`HandlerAdapter`**: invokes it, using **argument resolvers** (`@PathVariable`, `@RequestParam`, `@RequestBody`, `@RequestHeader`, `@Valid`) and **return value handlers**.
- **`HttpMessageConverter`**s: (de)serialise bodies (Jackson for JSON).
- **`HandlerInterceptor`**: `preHandle`, `postHandle`, `afterCompletion`, aware of the matched handler.
- **`HandlerExceptionResolver`**s and `@ControllerAdvice`: turn exceptions into responses.
- `@RestController` = `@Controller` + `@ResponseBody`.

### How It Works
1. The container accepts the request and assigns a thread.
2. Filters run (for example Spring Security, tracing, request logging).
3. `DispatcherServlet` picks the handler via `HandlerMapping`.
4. Interceptors' `preHandle` run.
5. Arguments are resolved: path/query values converted, the body deserialised, validation applied.
6. The controller method executes (service and repository calls).
7. The return value is converted to the response body by a message converter, with content negotiation using `Accept`.
8. If an exception occurs, exception resolvers produce the response.
9. Interceptor completion callbacks run; filters unwind; the response is flushed.

### Architecture / Internal Mechanics
```
request -> Filters -> DispatcherServlet -> HandlerMapping -> Interceptors.pre -> ArgumentResolvers/Converters
        -> Controller -> ReturnValueHandler/Converter -> Interceptors.post -> Filters -> response
                                   \__ exception => HandlerExceptionResolvers / @ControllerAdvice
```
Filters see every request including static resources and errors; interceptors only see requests dispatched to MVC handlers. The thread-per-request model means a blocked thread is a scarce resource (Tomcat's default pool is bounded); asynchronous return types (`Callable`, `DeferredResult`, `CompletableFuture`) release the container thread while work continues, and virtual threads (chapter 3, 3.10) change the cost of blocking.

### Practical Examples
```java
@RestController
@RequestMapping("/api/v1/orders")
class OrderController {
    private final OrderService service;
    OrderController(OrderService service) { this.service = service; }

    @GetMapping("/{id}")
    OrderResponse get(@PathVariable long id) { return service.get(id); }

    @PostMapping
    ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderRequest req) {
        OrderResponse r = service.create(req);
        return ResponseEntity.created(URI.create("/api/v1/orders/" + r.id())).body(r);
    }
}
```
Cross-cutting placement: authentication in the security filter chain, request/trace ids in a filter, per-handler timing in an interceptor, validation in argument resolution, error mapping in `@ControllerAdvice`.

### Trade-offs & Design Decisions
Filter versus interceptor: filters for container-level and security concerns (all requests); interceptors for MVC-specific concerns that need the handler. Keep controllers thin: translate HTTP to a service call and back; business logic lives in services. Blocking MVC with a bounded pool is simple and fast for most workloads; reactive WebFlux suits streaming and very high concurrency with non-blocking stacks end to end.

### Failure / Performance Considerations
Thread exhaustion when downstream calls lack timeouts; large request/response bodies held in memory; slow serialisation of large object graphs; an exception thrown in a filter bypassing `@ControllerAdvice` (it only handles exceptions from MVC handlers); double reading of the request body in filters; duplicated cross-cutting logic across controllers.

### Technical Lead Perspective
Define where each cross-cutting concern lives and keep controllers free of business logic and persistence details. Set server limits (threads, request size, timeouts), instrument latency per endpoint, and review controllers for blocking calls and missing timeouts.

### Must Know
The pipeline order; filters vs interceptors; message converters and content negotiation; thread-per-request implications; controller thinness.

### Should Know
Argument resolvers; async return types; `@ControllerAdvice` scope; `ResponseEntity`.

### Deep Dive
`HandlerMapping`/`HandlerAdapter` internals; custom argument resolvers and converters; streaming responses; async dispatch; MVC vs WebFlux.

### Quick Revision Checklist
- [ ] Trace a request through filters, DispatcherServlet, controller and back
- [ ] Place five cross-cutting concerns in the right layer
- [ ] Explain why a filter's exception does not reach `@ControllerAdvice`
- [ ] Explain thread-per-request limits

────────

## 6.4 DTOs and Validation

### Concept
A **DTO (Data Transfer Object)** is a class (often a record) that defines exactly what crosses the API boundary, separate from persistence entities and domain objects. **Validation** checks that incoming data meets syntactic and semantic rules before it reaches business logic. Together they protect the API contract and the system's invariants.

### Core Concepts
- **Why not expose entities**: leaks internal fields and schema, ties the API to the database, risks lazy-loading errors and over-posting (mass assignment of fields the client should not set), and makes contract evolution hard.
- **Request vs response DTOs**: separate shapes for create, update and read.
- **Mapping**: manual, MapStruct (compile-time generated), or ModelMapper (reflection-based).
- **Bean Validation** (`jakarta.validation`): `@NotNull`, `@NotBlank`, `@Size`, `@Min`, `@Max`, `@Email`, `@Pattern`, `@Past`, `@Valid` (cascade into nested objects), custom constraints, validation groups.
- **`@Valid`** on a `@RequestBody` triggers validation and raises `MethodArgumentNotValidException` on failure; **`@Validated`** on a class enables constraints on method parameters such as `@PathVariable`/`@RequestParam`, and recent Spring versions have built-in method validation for controller parameters.
- **Layers of validation**: syntax and format at the edge; business rules in the domain/service layer; integrity constraints in the database.

### How It Works
Jackson deserialises JSON into the DTO; the validator checks constraints; violations collect into an error object, handled by an exception handler (6.5). Mapping code then converts the DTO to a domain command or entity. Responses go the other way, mapping domain results to response DTOs.

### Architecture / Internal Mechanics
```
JSON -> Jackson -> RequestDTO -> @Valid -> Controller -> mapper -> domain/service -> entity
entity -> mapper -> ResponseDTO -> Jackson -> JSON
```
Unknown JSON properties: Spring Boot's auto-configured Jackson mapper is lenient about them by default (it does not fail on unknown properties), which supports the tolerant-reader approach; strict mode can be enabled when rejecting unknown fields is a requirement.

### Practical Examples
```java
public record CreateOrderRequest(
    @NotBlank String customerId,
    @NotEmpty List<@Valid Item> items,
    @Size(max = 200) String note) {
    public record Item(@NotBlank String sku, @Min(1) int quantity) {}
}

public record OrderResponse(long id, String status, BigDecimal total, Instant createdAt) {}
```
Custom rule example: a `@ValidCurrency` constraint backed by a validator class, or a cross-field check expressed in the service layer (for instance "end date after start date").

### Trade-offs & Design Decisions
DTO mapping adds code, but it buys decoupling and safe evolution; a generated mapper (MapStruct) reduces boilerplate and catches mismatches at compile time. Validate at the boundary for fast feedback, but do not rely on it alone: services can be called from messaging or batch paths, and invariants belong in the domain too. Return all field errors at once rather than one at a time.

### Failure / Performance Considerations
Mass assignment through entity binding; validation skipped because `@Valid` is missing on a nested object or parameter; inconsistent error shapes; expensive custom validators calling remote services on every request; `BigDecimal`/date/time deserialisation surprises (use ISO-8601, `Instant`, `BigDecimal` for money); polymorphic deserialisation security issues if enabled without restrictions; enum unknown values failing deserialisation.

### Technical Lead Perspective
Mandate DTOs at API boundaries, shared validation conventions and error format, and tests for validation rules. Review any controller that accepts or returns an entity. Keep validation messages stable and, where needed, localised.

### Must Know
Why DTOs instead of entities; Bean Validation annotations and `@Valid`; where each kind of validation belongs.

### Should Know
MapStruct; custom constraints; validation groups; money, date and enum handling in JSON.

### Deep Dive
Jackson configuration and modules; method validation in Spring 6.1+; cross-field validation; schema validation of JSON; Jackson major-version changes in recent Boot generations.

### Quick Revision Checklist
- [ ] Give four reasons not to expose entities
- [ ] Write a request record with nested validation
- [ ] Explain `@Valid` vs `@Validated`
- [ ] Place syntax, business and integrity validation in the right layers

────────

## 6.5 Exception Handling and @ControllerAdvice

### Concept
Consistent error handling turns failures into predictable, informative, safe HTTP responses. Spring centralises this with `@ExceptionHandler` methods, usually collected in a `@ControllerAdvice` (or `@RestControllerAdvice`) class, and a standard error body format.

### Core Concepts
- **`@ExceptionHandler`**: a method handling specific exception types for one controller or, inside `@ControllerAdvice`, for all controllers.
- **`@RestControllerAdvice`** = `@ControllerAdvice` + `@ResponseBody`.
- **`ResponseStatusException`** and `@ResponseStatus` for simple cases.
- **`ResponseEntityExceptionHandler`**: base class mapping Spring MVC's standard exceptions.
- **Problem Details**: RFC 9457 (obsoletes RFC 7807), media type `application/problem+json`, with fields `type`, `title`, `status`, `detail`, `instance` plus extensions; Spring models it as `ProblemDetail`.
- **Exception resolvers**: `ExceptionHandlerExceptionResolver`, `ResponseStatusExceptionResolver`, `DefaultHandlerExceptionResolver` run in order.
- **Exception taxonomy**: validation errors, not-found, conflict, authentication/authorisation failures, downstream failures, unexpected errors.

### How It Works
When a handler throws, the resolvers look for an `@ExceptionHandler` whose declared type matches (most specific wins) in the controller, then in advice classes (ordered with `@Order`). The handler returns a body and status. Anything unhandled falls through to Boot's default error handling.

### Architecture / Internal Mechanics
```
Controller throws OrderNotFound -> ExceptionHandlerExceptionResolver -> @RestControllerAdvice.handle(OrderNotFound) -> 404 problem+json
Unknown exception              -> catch-all handler -> 500 with correlation id (no internals)
```
Exceptions from filters and from outside MVC (for example in security filters) do not pass through `@ControllerAdvice`; security has its own entry point and access-denied handlers.

### Practical Examples
```java
@RestControllerAdvice
class ApiExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    ProblemDetail validation(MethodArgumentNotValidException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Validation failed");
        pd.setProperty("errors", ex.getBindingResult().getFieldErrors().stream()
            .map(f -> Map.of("field", f.getField(), "message", String.valueOf(f.getDefaultMessage()))).toList());
        return pd;
    }

    @ExceptionHandler(OrderNotFoundException.class)
    ProblemDetail notFound(OrderNotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }

    @ExceptionHandler(Exception.class)
    ProblemDetail unexpected(Exception ex) {
        String id = UUID.randomUUID().toString();
        log.error("unexpected error id={}", id, ex);                       // full detail in logs only
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "Unexpected error");
        pd.setProperty("errorId", id);
        return pd;
    }
}
```
Domain exceptions (`OrderNotFoundException`, `InsufficientStockException`) are unchecked classes in the domain layer, mapped here to HTTP statuses so the domain stays HTTP-agnostic.

### Trade-offs & Design Decisions
One advice class per API (or per module) keeps mapping consistent; avoid scattering handlers across controllers. Use specific domain exceptions for expected business outcomes and reserve generic handlers for the unexpected. A `Result` type can replace exceptions for common business outcomes at the cost of more explicit plumbing (chapter 1, 1.10). Include a correlation or trace id in error responses so support can find the logs.

### Failure / Performance Considerations
Leaking stack traces, SQL or internal class names to clients; swallowing exceptions in handlers without logging; logging the same exception at every layer; inconsistent error shapes across services; mapping everything to 500 or 400; handler order ambiguity; exceptions from filters returning HTML error pages from the container; high-volume `4xx` log noise at `ERROR` level.

### Technical Lead Perspective
Define a company-wide error contract (Problem Details fields, error codes, trace id), ship it in a shared library, and test error responses in contract tests. Set logging policy (`WARN`/`INFO` for client errors, `ERROR` for server faults) and make sure alerts key off 5xx rates.

### Must Know
`@ExceptionHandler` and `@RestControllerAdvice`; centralised, consistent error format; no internal details in responses; the limits (filters not covered).

### Should Know
Problem Details (RFC 9457) and Spring's `ProblemDetail`; `ResponseEntityExceptionHandler`; domain exceptions vs HTTP concerns; security handlers.

### Deep Dive
Resolver chain and ordering; localisation of error messages; error codes taxonomy; exception handling for async and streaming responses.

### Quick Revision Checklist
- [ ] Write an advice class mapping validation, not-found and unexpected errors
- [ ] Describe the Problem Details fields
- [ ] Explain which exceptions `@ControllerAdvice` cannot see
- [ ] State what must never appear in an error body

────────

## 6.6 Pagination, Sorting and Filtering

### Concept
Collection endpoints must not return unbounded data. **Pagination** returns results in pages, **sorting** orders them, and **filtering** narrows them. The design affects performance, consistency under concurrent changes, and API stability.

### Core Concepts
- **Offset pagination**: `page`/`size` (or `offset`/`limit`); simple, supports jumping to any page; cost grows with depth because the database still walks the skipped rows; results can **duplicate or skip items** if rows are inserted or deleted between requests.
- **Keyset (seek/cursor) pagination**: continue *after* the last seen key (`WHERE (created_at, id) < (?, ?) ORDER BY created_at DESC, id DESC LIMIT n`); stable under concurrent inserts and constant cost per page with a suitable index; no random page access; needs a deterministic, unique sort key.
- **Spring Data**: `Pageable`/`Page` (includes a total count query) and `Slice` (no count), plus scrolling APIs (`ScrollPosition`, `Window`) for keyset-style paging in recent Spring Data versions.
- **Sorting**: client-chosen field and direction (`sort=createdAt,desc`), always with a deterministic tie-breaker (the id).
- **Filtering**: simple equality/range query parameters; richer query languages (RSQL, OData, Specifications/Querydsl) add power and risk.
- **Metadata**: next cursor, page info, optional total count; `Link` headers are an alternative.

### How It Works
Offset: `SELECT ... ORDER BY ... LIMIT :size OFFSET :page*:size`. Keyset: the client sends the cursor from the previous response (an opaque encoding of the last row's sort keys), and the query uses it as a lower bound. Filters become `WHERE` clauses, ideally covered by indexes that match filter and sort columns.

### Architecture / Internal Mechanics
```
Offset page 2 (size 3):  skip 3 rows, return next 3   -> after 2 new rows are inserted at the head, page 2 repeats items from page 1
Keyset page 2:           WHERE (created_at,id) < last seen -> unaffected by new rows at the head
```
A composite index on `(created_at, id)` serves the keyset query and its ordering without a separate sort step.

### Practical Examples
```java
@GetMapping
Page<OrderSummary> list(@RequestParam(defaultValue = "0") int page,
                        @RequestParam(defaultValue = "20") int size,
                        @RequestParam(defaultValue = "createdAt,desc") String sort) {
    int capped = Math.min(size, 100);                         // cap page size
    return service.list(PageRequest.of(page, capped, parseSort(sort)));   // whitelist sortable fields in parseSort
}
```
Keyset query in SQL:
```sql
SELECT id, created_at FROM orders
WHERE (created_at, id) < (:lastCreatedAt, :lastId)
ORDER BY created_at DESC, id DESC
LIMIT :size;
```
Return the cursor (for example an opaque Base64 of `lastCreatedAt` and `lastId`) in the response.

### Trade-offs & Design Decisions
Offset is appropriate for small datasets and UIs needing page numbers; keyset for large or fast-changing data, infinite scroll, and exports. The total count (`Page`) costs an extra query that can be expensive on big tables; return `Slice`/`hasNext` when a total is not needed. Whitelist filterable and sortable fields to prevent arbitrary column access and unindexed sorts; avoid inventing a general query language unless required.

### Failure / Performance Considerations
Deep `OFFSET` scans; unbounded `size` parameters; non-deterministic sorting causing duplicates or missing rows across pages; sorting or filtering on unindexed columns; count queries dominating latency; fetch-join plus pagination causing in-memory pagination in JPA (chapter 7); filter injection (SQL/JPQL built from strings); exposing internal column names.

### Technical Lead Perspective
Set API standards: maximum page size, default sort with tie-breaker, cursor format, how totals are provided, and the whitelist mechanism. Require an index review for every new filter or sort, and load-test list endpoints with realistic data volume.

### Must Know
Offset vs keyset and their trade-offs; capped page size; deterministic ordering; whitelisted sort and filter fields.

### Should Know
`Page` vs `Slice`; cost of count queries; cursor design; index matching sort and filter.

### Deep Dive
Seek method and row-value comparison support across databases; cursor signing/encoding; consistency windows; search engines for complex filtering.

### Quick Revision Checklist
- [ ] Explain why offset pagination can repeat or skip items
- [ ] Write a keyset query and its index
- [ ] Cap and validate page size and sort fields
- [ ] Decide when a total count is worth its cost

────────

## 6.7 API Versioning and Compatibility

### Concept
An API is a contract with consumers you may not control. **Compatibility** is the discipline of changing the API without breaking existing clients; **versioning** is the mechanism for introducing changes that cannot be made compatibly. In most systems the right default is to evolve compatibly and version rarely.

### Core Concepts
- **Backward-compatible (non-breaking) changes**: adding optional request fields, adding response fields, adding endpoints, adding enum values *only if clients tolerate unknown values*.
- **Breaking changes**: removing or renaming fields or endpoints, changing a field's type or meaning, making an optional field required, tightening validation, changing status codes or error formats, changing default behaviour.
- **Tolerant reader** (Postel's law): consumers ignore unknown fields and unknown enum values; producers send only documented behaviour.
- **Versioning strategies**: URI path (`/v1/orders`), request header (`X-API-Version`), query parameter, or media type (`Accept: application/vnd.acme.v2+json`). Spring Framework 7 adds first-class API versioning support in the MVC stack covering these approaches (path, header, query parameter and media-type).
- **Deprecation**: marking and sunsetting old versions with the `Deprecation` and `Sunset` headers and documentation.
- **Contract testing**: consumer-driven contracts (Pact, Spring Cloud Contract) and OpenAPI diffing in CI.

### How It Works
Changes are classified before merge. Compatible changes ship under the current version. For a breaking change the team introduces `v2` alongside `v1`, communicates a deprecation timeline, measures how many clients still call `v1` (per-version metrics and client identification), supports both during the window, and finally retires `v1`.

### Architecture / Internal Mechanics
```
clients(v1) --> /v1/orders --> controller v1 --\
                                                 >-- shared service layer (one domain model)
clients(v2) --> /v2/orders --> controller v2 --/
```
Keep one domain and service layer; version only the API layer (DTOs and mapping). Duplicating the whole stack per version multiplies maintenance. In event-driven systems the same rules apply to message schemas (chapter 17).

### Practical Examples
```java
@RestController @RequestMapping("/api/v1/orders")
class OrderControllerV1 { /* returns OrderResponseV1 */ }

@RestController @RequestMapping("/api/v2/orders")
class OrderControllerV2 { /* returns OrderResponseV2 with money as {amount, currency} */ }
```
Evolving without a new version: adding `estimatedDelivery` to `OrderResponse` is compatible; changing `total` from a number to an object is breaking. Deprecation response headers:
```
Deprecation: true
Sunset: Wed, 31 Dec 2026 23:59:59 GMT
Link: </api/v2/orders>; rel="successor-version"
```
(Header formats follow their respective specifications; confirm exact syntax when implementing.)

### Trade-offs & Design Decisions
| Strategy | Pros | Cons |
|---|---|---|
| URI path | visible, easy to route/cache/test | URIs change; resource identity per version |
| Header / media type | stable URIs, purer REST | harder to test and discover, caching needs `Vary` |
| Query parameter | simple | easy to omit; cache-key issues |
Versioning the whole API (`/v1`) is simple; versioning per resource or per media type is finer but more complex. Prefer additive evolution and expand/contract thinking: add the new, migrate consumers, remove the old.

### Failure / Performance Considerations
Unannounced breaking changes failing consumers at deploy; strict client deserialisers breaking on added fields; enum additions breaking switch statements in clients; versions never retired, accumulating cost; behaviour changes without schema changes (semantic breaks) escaping detection; inconsistent versioning across services.

### Technical Lead Perspective
Define the compatibility policy (what counts as breaking), the deprecation window, version usage tracking, and automated checks (OpenAPI diff, contract tests) in CI. Treat public API changes as product decisions requiring consumer communication; require a rollback-safe rollout (old and new running together).

### Must Know
Compatible vs breaking changes; tolerant reader; versioning strategies and trade-offs; deprecation process.

### Should Know
Contract testing; version only the API layer; enum evolution; header-based deprecation signals.

### Deep Dive
Spring Framework 7 versioning support; `Vary` and caching with header versioning; schema evolution for JSON/Avro/Protobuf; consumer-driven contract workflows.

### Quick Revision Checklist
- [ ] Classify ten changes as compatible or breaking
- [ ] Compare path, header and media-type versioning
- [ ] Describe retiring an old version safely
- [ ] Explain tolerant reader and why enums are risky

────────

## 6.8 Idempotency

### Concept
Networks fail in ways that leave the client unsure whether a request succeeded. Clients (and gateways and SDKs) therefore retry, and **idempotency** makes retries safe: repeating a request has the same effect as sending it once. `GET`, `PUT` and `DELETE` are idempotent by HTTP semantics; `POST` and `PATCH` are not, so APIs that create resources or move money need an explicit mechanism.

### Core Concepts
- **Idempotent operation**: same intended end state however many times it is applied (not necessarily the same response).
- **Idempotency key**: a client-generated unique value (typically a UUID) identifying one logical operation, sent in the `Idempotency-Key` request header. This header is an IETF Internet-Draft from the HTTP API working group (draft version 07 as of October 2025), not a finished standard, but it is a widely used convention.
- **Request fingerprint**: a hash of the request payload stored with the key to detect misuse (same key, different body).
- **Idempotency store**: a table or cache holding key, fingerprint, status (in-progress/completed) and the stored response.
- **Natural idempotency**: using business keys with unique constraints (an order reference supplied by the client), or `PUT` to a client-chosen id.
- **Optimistic concurrency**: `ETag`/`If-Match` or a version field guards updates against lost updates, a different problem from duplicate creation.

### How It Works
1. The client sends `POST /payments` with `Idempotency-Key: K`.
2. The server atomically inserts `K` into the store (unique constraint). If the insert succeeds, it processes the request and stores the response with `K`.
3. If the client retries with the same key, the server finds `K`: if completed, it returns the stored response; if still in progress, it returns a conflict/`409` (or waits briefly); if the fingerprint differs, it rejects the request (the draft suggests an error status such as 422 for key reuse with a different payload).
4. Keys expire after a retention period.

### Architecture / Internal Mechanics
```
POST + key -> [tx: insert key (unique) + perform business write + store response] -> response
retry + key -> lookup key -> return stored response (no second business write)
```
The key insertion and the business write must be in the **same database transaction**, otherwise a crash between them leaves either a duplicate or a lost operation. For work spanning services use the outbox and idempotent consumers (chapter 11, 11.7).

### Practical Examples
```java
@PostMapping("/payments")
ResponseEntity<PaymentResponse> pay(@RequestHeader("Idempotency-Key") String key,
                                    @Valid @RequestBody PayRequest req) {
    return service.payOnce(key, req);        // inside one @Transactional method
}

@Transactional
ResponseEntity<PaymentResponse> payOnce(String key, PayRequest req) {
    Optional<StoredResponse> existing = store.find(key);
    if (existing.isPresent()) {
        if (!existing.get().fingerprint().equals(hash(req))) throw new KeyReuseException();   // map to 422
        return existing.get().asResponse();                                                  // same answer again
    }
    PaymentResponse r = doCharge(req);
    store.insert(key, hash(req), r);          // unique constraint on key guards the race
    return ResponseEntity.status(201).body(r);
}
```
Two concurrent requests with the same key: one insert wins; the other hits the unique constraint and should re-read and return the winner's stored result (or `409` while it is in progress).

### Trade-offs & Design Decisions
Database-backed stores give atomicity with the business write; caches (Redis) are faster but need care for atomicity and durability. Natural keys are simpler when the client can generate meaningful ids. Requiring the header on all create/payment operations is stricter and safer; making it optional leaves duplicate risk. Retention must outlast the client's retry window.

### Failure / Performance Considerations
Check-then-insert races without a unique constraint; key store and business write in different transactions; stored responses leaking data to a different user using the same key (scope keys per authenticated client); unbounded store growth (needs TTL cleanup); retrying non-idempotent calls blindly at gateways or SDKs; treating idempotency as exactly-once delivery of messages (it is safe re-processing, not a delivery guarantee).

### Technical Lead Perspective
Identify which operations must be idempotent (payments, order creation, provisioning), standardise the header, store schema and semantics in a shared component, scope keys per client, define retention, and require retry policies that only retry idempotent operations. Test with duplicate and concurrent requests.

### Must Know
Why retries happen; idempotent HTTP methods; the idempotency-key pattern and its atomicity requirement; scope and expiry.

### Should Know
Request fingerprints; natural idempotency; optimistic concurrency vs idempotency; consumer-side idempotency.

### Deep Dive
In-progress handling and recovery after crashes; distributed idempotency stores; the IETF draft's status and details; exactly-once misconceptions (chapter 17).

### Quick Revision Checklist
- [ ] Explain why `POST` needs an idempotency mechanism
- [ ] Describe the key flow including the concurrent-duplicate case
- [ ] State why key insert and business write share a transaction
- [ ] Distinguish idempotency keys from ETags

────────

## 6.9 Authentication and Authorization

### Concept
**Authentication** establishes *who* is calling; **authorization** decides *what* they may do. APIs are attacked constantly, so these two concerns are central design topics, not add-ons. In Spring, **Spring Security** provides a filter chain implementing both, including OAuth 2.0/OpenID Connect resource-server support for token-based APIs.

### Core Concepts
- **Authentication mechanisms**: HTTP Basic (over TLS, simple clients), API keys (identify an application; weak on their own), session cookies (browser apps), **OAuth 2.0 access tokens** (commonly **JWTs**) issued by an authorisation server and presented as `Authorization: Bearer <token>`, and mutual TLS for service-to-service.
- **Resource server**: the API validating tokens. For JWTs it verifies the signature using the issuer's published keys (JWKS), and the issuer, expiry, and (explicitly configured) audience.
- **Authorization levels**:
  - **Coarse-grained**: roles/scopes per endpoint (`hasAuthority('SCOPE_orders:write')`), via `HttpSecurity` rules or method security (`@PreAuthorize`).
  - **Fine-grained / object-level**: does *this* user own *this* order? This is where most real vulnerabilities occur.
- **BOLA/IDOR** (Broken Object Level Authorization): the top-ranked item in the OWASP API Security Top 10 (2023 edition); accessing another user's object by changing an identifier.
- **CSRF**: relevant for cookie-based sessions; not for stateless bearer-token APIs. **CORS**: browser cross-origin policy; configure narrowly.
- **Principle of least privilege**, short-lived tokens, and **service identity** for machine clients.

### How It Works
Requests pass through the `SecurityFilterChain`: authentication filters extract and validate credentials, produce an `Authentication` stored in the `SecurityContext`, and authorization filters or method interceptors check permissions before the controller runs. Authentication failures yield 401; authorization failures yield 403. These are handled by security's own entry point and access-denied handler, not by `@ControllerAdvice`.

### Architecture / Internal Mechanics
```
Client --Bearer JWT--> [Security filter chain: verify signature/iss/exp/aud -> Authentication]
                       -> [authorize: scope/role] -> Controller -> Service [object-level check] -> data
```
Validating a JWT locally needs no call to the authorisation server per request (keys are cached and rotated), but tokens cannot be revoked instantly; use short lifetimes and refresh tokens, or introspection for opaque tokens when immediate revocation matters.

### Practical Examples
```java
@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    return http
        .csrf(csrf -> csrf.disable())                                   // stateless bearer-token API (no cookie session)
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(a -> a
            .requestMatchers("/actuator/health/**").permitAll()
            .requestMatchers(HttpMethod.GET, "/api/v1/orders/**").hasAuthority("SCOPE_orders:read")
            .requestMatchers("/api/v1/orders/**").hasAuthority("SCOPE_orders:write")
            .anyRequest().denyAll())                                    // default deny
        .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))
        .build();
}

// Object-level check in the service layer:
Order order = repo.findById(id).orElseThrow(OrderNotFound::new);
if (!order.customerId().equals(currentUser.id())) throw new AccessDeniedException("not your order");
```
Query-level scoping (`findByIdAndCustomerId`) is safer than load-then-check because it cannot be forgotten on one path. Spring Security's default JWT validation covers signature and timestamps; validating the audience requires adding an explicit validator.

### Trade-offs & Design Decisions
Local JWT validation scales and avoids a central bottleneck but delays revocation; opaque tokens with introspection allow instant revocation at the cost of a network call (cacheable). Centralising authentication at a gateway simplifies services but services should still validate tokens and enforce authorisation (defence in depth). Role-based versus attribute/policy-based access control: roles are simple; policies handle ownership and context. Do not build your own token or crypto scheme.

### Failure / Performance Considerations
Missing object-level checks (BOLA); trusting client-supplied user ids; accepting tokens without audience/issuer checks; long-lived tokens; secrets or tokens in logs or URLs; overly permissive CORS (`*` with credentials); `permitAll` accidents; 401/403 confusion; JWKS endpoint outages or key-rotation failures; CSRF disabled on cookie-authenticated apps; privilege escalation through mass assignment of role fields.

### Technical Lead Perspective
Adopt default-deny, central security configuration in a shared library, mandatory object-level authorisation tests, token validation standards (issuer, audience, lifetime), secret management, security headers, dependency scanning, and periodic threat modelling and penetration testing. Chapter 30 covers security in depth.

### Must Know
Authentication vs authorization; bearer tokens and JWT validation basics; 401 vs 403; role/scope checks and object-level checks; BOLA; CSRF vs stateless APIs.

### Should Know
Spring Security filter chain; method security; opaque vs JWT; CORS; defence in depth with gateway plus service checks.

### Deep Dive
OAuth 2.0 flows (authorization code with PKCE, client credentials); OIDC; token revocation and rotation; JWKS caching; fine-grained policy engines.

### Quick Revision Checklist
- [ ] Distinguish authentication and authorization with an example
- [ ] List what a resource server must validate on a JWT
- [ ] Explain BOLA and a design that prevents it
- [ ] Explain why CSRF protection differs for bearer-token APIs

────────

## 6.10 Rate Limiting

### Concept
**Rate limiting** restricts how many requests a client can make in a time window. It protects services from abuse and accidental overload, enforces fair use and quotas, and limits the damage from misbehaving clients. It is distinct from **load shedding** (dropping work to protect the service when it is overloaded, regardless of who is calling) and from **back-pressure**.

### Core Concepts
- **Algorithms**:
  - **Fixed window**: counter per time window; simple but allows bursts at window edges.
  - **Sliding window** (log or counter): smoother, more precise, more state.
  - **Token bucket**: tokens refill at a steady rate up to a capacity; each request consumes a token; allows controlled bursts.
  - **Leaky bucket**: queue drained at a fixed rate; smooths traffic.
- **Keys**: per client/API key, user, IP, tenant, endpoint, or a combination.
- **Response**: `429 Too Many Requests` with `Retry-After`; some APIs also expose remaining quota headers (conventions vary; a standard for rate-limit headers is still in IETF draft form).
- **Placement**: edge/gateway or ingress (cheapest, protects everything), in the service (fine-grained, business-aware), and on outbound calls to protect dependencies (client-side limiters, bulkheads).
- **Distributed state**: multiple instances need shared counters (Redis, gateway-managed) or approximate local limiting.

### How It Works
For a token bucket: each key has a bucket with capacity *C* and refill rate *r* tokens/second. A request takes a token if available; otherwise it is rejected (or delayed). Implementations compute refill lazily from timestamps, so no timer is needed per key.

### Architecture / Internal Mechanics
```
Client -> [Gateway: coarse per-client limit] -> [Service: per-endpoint/tenant limit, Redis-backed] -> handler
                                     over limit -> 429 + Retry-After
```
With N replicas and a per-instance limit, the effective global limit is roughly N times the per-instance value unless state is shared.

### Practical Examples
Token bucket parameters: capacity 20, refill 10 per second allows a burst of 20 requests then a sustained 10/s per client. In Spring, common options are the gateway's built-in limiter (Spring Cloud Gateway with a Redis-backed limiter, or a managed API gateway policy), Bucket4j, or Resilience4j `RateLimiter`. A simple servlet filter pattern:
```java
if (!limiter.tryConsume(clientKey)) {
    response.setStatus(429);
    response.setHeader("Retry-After", "1");
    return;
}
chain.doFilter(request, response);
```
Different limits for different cost: reads vs writes, or expensive search endpoints.

### Trade-offs & Design Decisions
Edge limits are simple and protect everything but are coarse; in-service limits can use business context but cost CPU and shared state. Strict limits protect capacity but may hurt legitimate bursts (token bucket helps). Distributed counters add latency and a dependency (what happens if Redis is down: fail open or fail closed?). Rate limiting does not replace capacity planning, autoscaling or load shedding.

### Failure / Performance Considerations
Limits keyed on IP penalising users behind NAT or proxies; trusting spoofable headers (`X-Forwarded-For`) for keys; the limiter store becoming a bottleneck or single point of failure; clients retrying immediately on 429 and amplifying load (they should honour `Retry-After` with backoff and jitter); inconsistent limits across instances; unbounded key cardinality in memory.

### Technical Lead Perspective
Define limit tiers per client class, where each limit is enforced, the failure mode of the limiter, and client guidance (retry with backoff). Combine with timeouts, bulkheads and load shedding (chapter 13). Monitor 429 rates per client and per endpoint, and alert on sustained throttling.

### Must Know
Purpose of rate limiting; token bucket and window algorithms; 429 with `Retry-After`; where to enforce; difference from load shedding.

### Should Know
Distributed vs local counters; per-key strategy; client retry behaviour; fail-open vs fail-closed.

### Deep Dive
Redis-based atomic implementations (Lua scripts); GCRA; adaptive limits; quota vs rate limits; draft standards for rate-limit headers.

### Quick Revision Checklist
- [ ] Explain token bucket with capacity and refill rate
- [ ] Contrast rate limiting, load shedding and back-pressure
- [ ] Choose limiter placement and key for a scenario
- [ ] Describe correct client behaviour on 429

────────

## 6.11 API Documentation

### Concept
API documentation is part of the contract. Machine-readable specifications (OpenAPI) enable generated documentation, client and server stubs, validation, mock servers and automated compatibility checks, and keep documentation from drifting away from behaviour.

### Core Concepts
- **OpenAPI Specification (OAS)**: a language-agnostic description of HTTP APIs (paths, operations, schemas, security, examples), in YAML or JSON.
- **Code-first**: generate the spec from annotated code (springdoc-openapi in Spring Boot exposes the spec, typically at `/v3/api-docs`, and Swagger UI).
- **Contract-first (design-first)**: write the spec first, review it, generate stubs/interfaces and clients (OpenAPI Generator).
- **Documentation content**: authentication, error format, pagination, idempotency, rate limits, examples, versioning/deprecation, changelog.
- **Tooling**: linting (Spectral), breaking-change detection (spec diffing tools), mocking, contract tests.
- **Related specs**: AsyncAPI for event/message APIs; JSON Schema for payloads.

### How It Works
In code-first, annotations and type information produce the spec at build or runtime; the spec is published as an artefact. In contract-first, the spec is the source of truth: CI lints it, diffs it against the previous version for breaking changes, and generates server interfaces that the implementation must satisfy.

### Architecture / Internal Mechanics
```
spec (OpenAPI) --lint--> --diff vs last release (breaking?) --> publish docs/portal --> generate clients/mocks
code-first: controllers + DTO annotations --generate--> spec
contract-first: spec --generate--> controller interfaces + DTOs
```
A spec generated from code reflects implementation, including accidental exposure of internal fields, so review the generated output as an API change.

### Practical Examples
```java
@Operation(summary = "Create an order", description = "Idempotent when Idempotency-Key is supplied")
@ApiResponses({
  @ApiResponse(responseCode = "201", description = "Created"),
  @ApiResponse(responseCode = "422", description = "Idempotency key reused with a different payload",
               content = @Content(mediaType = "application/problem+json"))
})
@PostMapping
ResponseEntity<OrderResponse> create(...) { ... }
```
CI steps: lint the spec; diff against the last published spec and fail on breaking changes; publish to an internal developer portal; run consumer contract tests.

### Trade-offs & Design Decisions
Code-first is faster for single-team services but the contract emerges from implementation; contract-first improves cross-team alignment and review but needs discipline to keep code and spec synchronised (generated interfaces help). Hand-written documentation drifts; generated documentation needs human-written descriptions and examples to be useful. Public APIs warrant a portal and changelog; internal ones still need an accurate spec.

### Failure / Performance Considerations
Specs out of date with behaviour; undocumented error responses and auth requirements; leaking internal or admin endpoints in public docs; exposing Swagger UI and `/v3/api-docs` unauthenticated in production when the API is private; huge specs slowing tooling; examples that do not match real payloads.

### Technical Lead Perspective
Make the OpenAPI spec a required, reviewed, versioned artefact; automate lint and breaking-change checks; secure or disable documentation endpoints per environment; assign ownership of docs; and treat missing documentation of errors, auth, pagination and idempotency as incomplete work.

### Must Know
What OpenAPI is and why it matters; code-first vs contract-first; documenting errors, auth and pagination; CI checks for breaking changes.

### Should Know
springdoc-openapi; generated clients and stubs; spec linting; securing documentation endpoints.

### Deep Dive
Schema composition (`oneOf`, `allOf`); spec-driven testing and mock servers; AsyncAPI; API portals and governance.

### Quick Revision Checklist
- [ ] Compare code-first and contract-first
- [ ] List what the docs must cover beyond endpoints
- [ ] Describe a CI pipeline that prevents breaking spec changes
- [ ] Explain why documentation endpoints may need protection

────────

## References and Verification Notes

- Verified in this authoring session:
  - The `Idempotency-Key` header is an Internet-Draft of the IETF HTTP API working group (draft-ietf-httpapi-idempotency-key-header, version 07 dated October 2025), not a published RFC: https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
  - Offset-pagination duplicates and keyset-pagination stability were reproduced with SQLite: after two rows were inserted at the head between page requests, offset page 2 repeated two items from page 1, while keyset page 2 returned no duplicates and its query plan used a covering index.
  - Spring Framework 7 adds first-class API versioning (path, header, query parameter, media type), per InfoQ's report on the Spring Framework 7 and Spring Boot 4 releases: https://www.infoq.com/news/2025/11/spring-7-spring-boot-4
- **No Spring code in this chapter was compiled or run** (Spring libraries could not be downloaded in the authoring sandbox); samples are illustrative.
- Not separately verified against the specifications or documentation: the full RFC 9110 method and status-code semantics and the 422 "Unprocessable Content" name; RFC 9457 obsoleting RFC 7807 and `ProblemDetail` details; Spring Boot's default of not failing on unknown JSON properties; Spring 6.1 built-in controller method validation; Spring Data scrolling APIs; `Deprecation`/`Sunset` header syntax; the OWASP API Security Top 10 (2023) ranking of BOLA; Spring Security's default JWT validation scope (signature/timestamps; audience needs a validator); springdoc default paths; the status of IETF rate-limit header drafts.
