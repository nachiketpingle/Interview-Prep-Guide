# 5. Spring Boot

Each topic below follows the agreed 12-part note structure on its own: Concept, Core Concepts, How It Works, Architecture / Internal Mechanics, Practical Examples, Trade-offs & Design Decisions, Failure / Performance Considerations, Technical Lead Perspective, Must Know, Should Know, Deep Dive, Quick Revision Checklist.

Topics: 5.1 Spring Boot Architecture and Starters · 5.2 Auto-configuration in Spring Boot · 5.3 Application Lifecycle · 5.4 Configuration Properties and Externalized Configuration · 5.5 Profiles and Environment-Specific Configuration · 5.6 Actuator and Health Checks · 5.7 Logging · 5.8 Production Configuration

Version note (as of October 2026): Spring Boot 4.0 and Spring Framework 7.0 were released in November 2025. Boot 4 keeps a Java 17 baseline (Java 25 supported), moves to a Jakarta EE 11 / Servlet 6.1 baseline, and reorganises starters into modules (for example `spring-boot-starter-web` is replaced by `spring-boot-starter-webmvc`). Spring Boot 3.5, the last 3.x line, received free community releases only until June 2026. Examples below apply to both lines unless stated.

────────

## 5.1 Spring Boot Architecture and Starters

### Concept
Spring Boot is an opinionated layer over the Spring Framework that removes setup boilerplate. It provides curated dependency management (**starters** and a bill of materials), **auto-configuration**, an **embedded server**, an executable packaging model, externalised configuration and production-ready operations features (Actuator). Boot does not replace Spring; it configures Spring for you and gets out of the way when you define your own beans.

### Core Concepts
- **Starter**: a dependency descriptor that pulls a compatible set of libraries for a capability (web MVC, data JPA, validation, security, actuator, test). Starters contain no code of their own to speak of; they bring the libraries plus (via the auto-configure module) the configuration.
- **Bill of materials (BOM)** (`spring-boot-dependencies`, used by `spring-boot-starter-parent` or the Gradle plugin): manages versions of hundreds of libraries so they are mutually compatible.
- **`@SpringBootApplication`**: composes `@SpringBootConfiguration`, `@EnableAutoConfiguration` and `@ComponentScan`.
- **Embedded server**: Tomcat by default (Jetty and others available); the application is a plain `java -jar` process.
- **Executable (fat) jar**: nested-jar layout started by Boot's launcher; **layered jars** separate dependencies from application code for better container image caching.
- **Spring Boot CLI, Initializr, DevTools** are development conveniences.

### How It Works
Adding `spring-boot-starter-webmvc` (Boot 4; `spring-boot-starter-web` in Boot 3) brings Spring MVC, Jackson and Tomcat onto the classpath. Auto-configuration notices these classes and configures a `DispatcherServlet`, message converters and an embedded server. The BOM guarantees the versions work together, and your own beans override the defaults.

### Architecture / Internal Mechanics
```
starter (dependency set) --> libraries on classpath --> auto-configuration conditions match --> beans created
parent/BOM ----------------> consistent versions
fat jar: BOOT-INF/classes + BOOT-INF/lib/*.jar + launcher classes
```
Layered jars place layers (`dependencies`, `spring-boot-loader`, `snapshot-dependencies`, `application`) in a defined order so a Docker build can cache the rarely changing layers. Cloud Native Buildpacks (`spring-boot:build-image`, `bootBuildImage`) can build an image without a Dockerfile.

### Practical Examples
```java
@SpringBootApplication
public class OrdersApplication {
    public static void main(String[] args) { SpringApplication.run(OrdersApplication.class, args); }
}
```
```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>4.0.x</version>   <!-- pin an exact released version -->
</parent>
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-webmvc</artifactId></dependency>
```
Overriding a managed version (for example a security fix) is done deliberately through the BOM property, and recorded.

### Trade-offs & Design Decisions
Convention reduces effort and variance across teams but hides behaviour; teams must know how to inspect and override it. Tomcat is a safe default; switch servers only for measured reasons. Native images (GraalVM, Spring AOT) give faster startup and lower memory at the cost of longer builds, reflection/proxy constraints and typically lower peak throughput than JIT-compiled code; evaluate them for scale-to-zero or short-lived workloads rather than adopting by default. Every starter adds auto-configuration, startup time and attack surface.

### Failure / Performance Considerations
Version drift when overriding BOM-managed versions; transitive dependencies enabling unexpected auto-configuration; large fat jars and slow image builds when layering is ignored; classpath conflicts when mixing incompatible library versions; upgrade breakage across major versions (renamed starters, removed deprecated APIs, namespace changes).

### Technical Lead Perspective
Provide a shared parent/BOM or platform starter so every service gets the same Java version, logging, metrics, security defaults and dependency policy. Plan major upgrades as projects: dependency audit, deprecation clean-up on the current line first (Boot 4 removed APIs deprecated in 3.x), staged rollout, and a support-lifecycle check. Spring Boot 3.x no longer receives free community releases after June 2026, so services still on 3.x need an upgrade plan or a commercial support decision.

### Must Know
What Boot adds over Spring; starters and the BOM; `@SpringBootApplication` composition; embedded server and executable jar.

### Should Know
Layered jars and buildpacks; overriding managed versions safely; native image trade-offs; support lifecycle awareness.

### Deep Dive
Launcher and nested jar loading; AOT processing; custom starters (autoconfigure module plus starter module); modular Boot 4 starter layout.

### Quick Revision Checklist
- [ ] Explain starters and the BOM and why they reduce version conflicts
- [ ] Decompose `@SpringBootApplication`
- [ ] Describe the executable jar and layered image builds
- [ ] State the Boot 4 baseline changes and the Boot 3.x support status

────────

## 5.2 Auto-configuration in Spring Boot

### Concept
Chapter 4 (4.7) explains the conditional-configuration mechanism. This topic covers how auto-configuration is used and controlled in day-to-day Spring Boot work: understanding what was applied, overriding it, excluding it, and packaging your own for a shared platform.

### Core Concepts
- **Defaults that back off**: Boot-provided beans use `@ConditionalOnMissingBean`, so defining your own bean of the same type replaces the default.
- **Condition annotations** used by Boot: class presence, bean presence/absence, property values, web application type, resource presence.
- **Exclusion**: `@SpringBootApplication(exclude = ...)` or `spring.autoconfigure.exclude`.
- **Conditions evaluation report**: start with `--debug` (or `debug=true`) or inspect the Actuator `conditions` endpoint; shows positive matches, negative matches (with reasons), exclusions and unconditional classes.
- **Custom auto-configuration**: classes annotated `@AutoConfiguration`, registered in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` inside your jar.

### How It Works
During startup `@EnableAutoConfiguration` imports all candidate classes listed in the imports files of jars on the classpath, filters them quickly using class-presence metadata, and then evaluates the remaining conditions after the application's own configuration has been processed. Properties (`spring.datasource.*`, `server.*`) tune the defaults; defining a bean replaces them.

### Architecture / Internal Mechanics
```
user @Configuration beans registered first
auto-configuration candidates (from .imports files) -> pre-filter -> condition evaluation -> beans
                                           result recorded in the ConditionEvaluationReport
```
Boot's own auto-configuration is declared with `proxyBeanMethods = false` for faster startup and a smaller footprint.

### Practical Examples
```java
@Bean
ObjectMapper objectMapper() { return JsonMapper.builder() /* custom config */ .build(); }   // replaces the default (Jackson types differ by Boot generation)
```
Diagnosis: run `java -jar app.jar --debug` and search the report for the bean in question: it tells you either "matched" with the condition that passed, or "did not match" with the missing class, bean or property.
Exclusion:
```java
@SpringBootApplication(exclude = { DataSourceAutoConfiguration.class })
```

### Trade-offs & Design Decisions
Prefer tuning with properties first, replace a bean when properties are insufficient, and exclude an auto-configuration only when you want the capability absent. A small internal starter with conditional, overridable defaults standardises cross-cutting behaviour (security headers, error format, metrics tags) without copy-paste.

### Failure / Performance Considerations
Surprise beans from transitive dependencies; a custom bean that does not back off a default because of a type mismatch; ordering problems between auto-configurations; excluding a class that other auto-configurations depend on; added startup time from many conditional classes; confusing failures when nobody reads the conditions report.

### Technical Lead Perspective
Make "read the conditions report" a standard debugging step, require explicit exclusions to be commented with a reason, audit transitive dependencies in dependency reviews, and test internal starters with the Boot context runner tools.

### Must Know
How defaults back off; how to see what was auto-configured; how to exclude it; where libraries register auto-configuration.

### Should Know
`@AutoConfiguration` ordering attributes; conditions report sections; properties vs bean override.

### Deep Dive
Pre-filtering with auto-configuration metadata; condition phases (parse vs register); AOT-time condition evaluation; testing with `ApplicationContextRunner`.

### Quick Revision Checklist
- [ ] Use the conditions report to explain a missing or unexpected bean
- [ ] Choose between property, bean override and exclusion
- [ ] Write the registration file entry for a custom auto-configuration

────────

## 5.3 Application Lifecycle

### Concept
`SpringApplication.run(...)` drives a defined start-up sequence and publishes events at each stage, then the application serves traffic, and on shutdown the context closes gracefully. Understanding it explains when configuration is available, when the app is "ready", and what happens to in-flight requests when a pod is stopped.

### Core Concepts
- **Application type detection**: servlet, reactive or none, from the classpath.
- **Listeners and events**: `ApplicationStartingEvent`, `ApplicationEnvironmentPreparedEvent`, `ApplicationContextInitializedEvent`, `ApplicationPreparedEvent`, `ApplicationStartedEvent`, `ApplicationReadyEvent`, `ApplicationFailedEvent`.
- **Availability state**: `LivenessState` (`CORRECT`, `BROKEN`) and `ReadinessState` (`ACCEPTING_TRAFFIC`, `REFUSING_TRAFFIC`), published as `AvailabilityChangeEvent`.
- **Runners**: `ApplicationRunner` and `CommandLineRunner` execute after the context is refreshed and before the app is declared ready.
- **Graceful shutdown**: `server.shutdown=graceful` with `spring.lifecycle.timeout-per-shutdown-phase`.
- **Failure analyzers** turn common startup failures into readable messages.

### How It Works
1. Detect application type; load initializers and listeners.
2. Build and prepare the `Environment` (property sources, profiles).
3. Create the `ApplicationContext`; load bean definitions and auto-configuration.
4. Refresh the context: create singletons and start the embedded web server.
5. Publish `ApplicationStartedEvent`; liveness becomes `CORRECT`.
6. Run `ApplicationRunner`/`CommandLineRunner` beans.
7. Publish `ApplicationReadyEvent`; readiness becomes `ACCEPTING_TRAFFIC`.
On a termination signal (SIGTERM), readiness changes to `REFUSING_TRAFFIC`, the web server stops accepting new requests, in-flight requests are allowed to finish within the timeout, and then the context closes and `@PreDestroy` callbacks run.

### Architecture / Internal Mechanics
```
SIGTERM -> readiness REFUSING_TRAFFIC -> stop accepting new requests -> drain in-flight (timeout) -> close context -> exit
```
In Kubernetes, endpoint removal and SIGTERM delivery happen concurrently, so a short delay (a `preStop` sleep) before shutdown begins helps ensure the load balancer stops routing before the app stops accepting.

### Practical Examples
```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```
```java
@Component
class WarmUp implements ApplicationRunner {
    public void run(ApplicationArguments args) { /* prime caches; keep it short */ }
}
@EventListener(ApplicationReadyEvent.class)
void onReady() { /* start consumers that must not run before the app is ready */ }
```
Set the pod's `terminationGracePeriodSeconds` comfortably above the shutdown timeout.

### Trade-offs & Design Decisions
Heavy work in runners delays readiness; defer non-essential initialisation until after ready or make it lazy. A long shutdown timeout protects long requests but delays rollouts; size it from your real request-duration profile. Check the graceful-shutdown default for your Boot version and set it explicitly rather than assuming.

### Failure / Performance Considerations
Slow startup (classpath scanning, schema validation, remote config, eager clients) causing probe failures; pods killed with in-flight requests when graceful shutdown is not configured or the grace period is too short; message consumers consuming while the app is not yet ready or after readiness drops; failures inside runners aborting startup; startup race conditions between dependent services.

### Technical Lead Perspective
Define standard startup and shutdown behaviour in the platform starter, measure startup time per phase (the `startup` actuator endpoint with `BufferingApplicationStartup`), and test graceful shutdown under load as part of release readiness.

### Must Know
The startup sequence and events; readiness vs liveness states; graceful shutdown mechanics; where runners fit.

### Should Know
Failure analyzers; `ApplicationReadyEvent` usage; Kubernetes termination interplay; startup profiling.

### Deep Dive
`SpringApplicationRunListener`; `SmartLifecycle` phases for starting/stopping consumers; shutdown hook registration; CRaC/CDS to improve startup.

### Quick Revision Checklist
- [ ] Walk through startup to ready, naming the events
- [ ] Explain what happens on SIGTERM in a Boot app
- [ ] Choose runner vs ready-event vs lazy initialisation for a task
- [ ] Align grace period, shutdown timeout and `preStop`

────────

## 5.4 Configuration Properties and Externalized Configuration

### Concept
**Externalized configuration** lets the same build artifact run in any environment by supplying settings from outside the code: files, environment variables, command-line arguments, and platform-provided sources. **`@ConfigurationProperties`** binds those settings to typed, validated Java objects.

### Core Concepts
- **Property sources** and precedence: documented by Boot as an ordered list in which later sources override earlier ones. Verified points: **command-line arguments take precedence over file-based sources**; **profile-specific files override the non-specific files**, and files outside the jar override those inside it; OS environment variables are also a source and can override file values.
- **Relaxed binding**: `my.app.read-timeout`, `my.app.readTimeout`, `MY_APP_READTIMEOUT` and `MY_APP_READ_TIMEOUT` can all bind to one property.
- **`@ConfigurationProperties`** with records or classes; `@Validated` plus Bean Validation; `@DefaultValue`; `Duration`, `DataSize` conversions.
- **`@Value("${key:default}")`** for single values.
- **`spring.config.import`**: import additional sources (`optional:file:./config/`, `configtree:/etc/config/` for Kubernetes mounted values).
- **`SPRING_APPLICATION_JSON`**: inline JSON properties (cannot override with `null`).

### How It Works
Boot loads `application.properties`/`application.yaml` from the classpath and the working directory locations (and config subdirectories), then profile-specific files, merges them with environment and command-line sources, and exposes the result through the `Environment`. The binder converts values into typed objects at startup; failures (missing required value, wrong type, validation violation) stop the application.

### Architecture / Internal Mechanics
```
defaults < config files (jar < outside jar; non-profile < profile) < OS env vars < ... < command-line args
                      \__________ Environment __________/ --> Binder --> @ConfigurationProperties beans
```
The exact full ordering (system properties, JNDI, servlet parameters, test properties) is in the Boot reference for your version; do not rely on the abbreviated form above for edge cases.

### Practical Examples
```java
@ConfigurationProperties(prefix = "sms")
@Validated
public record SmsProperties(@NotBlank String baseUrl,
                            @DefaultValue("3") @Min(1) int maxRetries,
                            @DefaultValue("5s") Duration timeout) {}
```
```yaml
sms:
  base-url: https://sms.example.test
  max-retries: 5
```
Environment override in a container: `SMS_MAXRETRIES=7` (relaxed binding) replaces the file value. Secrets are mounted or injected from the platform, not stored in application files.

### Trade-offs & Design Decisions
`@ConfigurationProperties` gives grouping, type safety, validation and IDE metadata versus scattered `@Value` strings. Environment variables are universal in containers but limited in naming and structure (lists and maps are awkward); config files mounted from ConfigMaps handle structure better. Dynamic refresh via a config server adds capability and failure modes; immutable configuration with redeploy is simpler and auditable.

### Failure / Performance Considerations
Unexpected override from a higher-precedence source; secrets committed to Git or baked into images; defaults masking missing configuration; required properties discovered at runtime instead of startup (use validation); environment-variable naming errors (underscores and case); configuration drift across environments.

### Technical Lead Perspective
Standardise: typed properties for every integration, validation at startup, one image across environments, secrets only from a manager, and a documented precedence and naming convention. Log (without secrets) the effective profiles and key settings at startup, and expose the `configprops` actuator endpoint only to trusted operators with sanitisation enabled.

### Must Know
Externalized configuration purpose; precedence principles (command line over files, profile over default); `@ConfigurationProperties` vs `@Value`; keep secrets external.

### Should Know
Relaxed binding; `spring.config.import`; validation and fail-fast; Kubernetes config mounting.

### Deep Dive
The Binder and conversion service; config data loading and import mechanics; property source ordering API; encrypting values vs secret managers.

### Quick Revision Checklist
- [ ] State the precedence principles and one example override
- [ ] Bind a nested property group with validation
- [ ] Override a file property with an environment variable
- [ ] Explain why secrets stay out of application files and images

────────

## 5.5 Profiles and Environment-Specific Configuration

### Concept
Spring profiles select which beans and configuration apply in which environment. In Boot, **environment-specific configuration** combines profile-specific files, environment variables and platform-provided values so that the same artifact runs in local, test, staging and production with different settings.

### Core Concepts
- **Activating profiles**: `spring.profiles.active=prod` (property, env var `SPRING_PROFILES_ACTIVE`, or `--spring.profiles.active`); `spring.profiles.include` (always add); **profile groups** (`spring.profiles.group.prod=proddb,prodmq`).
- **Profile-specific files**: `application-{profile}.yml` loaded in addition to `application.yml`; override the non-specific file.
- **Multi-document YAML** with `spring.config.activate.on-profile`.
- **`@Profile`** on beans and configuration classes, including negation (`!local`) and expressions.
- **`spring.config.import`** and **config trees** for mounted platform configuration.
- **Environment variables** with relaxed binding as the standard container override mechanism.

### How It Works
Boot determines active profiles early (before loading config files), then loads the default config files followed by the files for each active profile in order, with later ones overriding earlier ones. Profile-conditioned beans are registered only when their profile matches. Platform configuration (ConfigMaps, Secrets, environment variables) layers on top.

### Architecture / Internal Mechanics
```
application.yml (all envs)  <-- overridden by -->  application-prod.yml  <-- overridden by --> env vars / args from the platform
```
Common layout: shared defaults in the packaged file, small environment differences (URLs, pool sizes, feature toggles) in profile files or platform values, secrets only from the platform.

### Practical Examples
```yaml
# application.yml
logging.level.root: INFO
sms.max-retries: 3
---
spring.config.activate.on-profile: local
logging.level.com.acme: DEBUG
---
spring.config.activate.on-profile: prod
sms.max-retries: 5
```
```java
@Bean @Profile("local") Notifier logNotifier()   { return new LogNotifier(); }
@Bean @Profile("!local") Notifier smsNotifier(SmsProperties p) { return new SmsNotifier(p); }
```
In Kubernetes, set `SPRING_PROFILES_ACTIVE=prod` and mount per-environment values from a ConfigMap; inject credentials from a Secret.

### Trade-offs & Design Decisions
Use profiles for genuinely different wiring (test doubles, local-only tooling) and plain property values for parameter differences. Too many profiles produce combinatorial environments; prefer a small, named set. Avoid environment checks in code (`if (isProd)`); use configuration or feature flags. Keep production-only settings visible and reviewed, since they are not exercised in development.

### Failure / Performance Considerations
Wrong or default profile active in production (for example a local stub bean in production); configuration that is correct in test and absent in production; profile files drifting apart; production secrets accidentally placed in a profile file in Git; untested production-only configuration; relaxed-binding mistakes in env var names.

### Technical Lead Perspective
Define the allowed profiles and what each means, log active profiles at startup, validate required production settings at startup, run a production-like profile in a pre-production environment, and keep the differences between environments small and reviewed.

### Must Know
How profiles are activated and what they select; profile-specific files and their override behaviour; keeping one artifact for all environments.

### Should Know
Profile groups and multi-document YAML; `spring.config.import`; platform ConfigMaps/Secrets mapping.

### Deep Dive
Profile expressions; config data location and ordering; profile activation inside profile files (restrictions); externalised config in GitOps flows.

### Quick Revision Checklist
- [ ] Activate profiles in three ways and in a container
- [ ] Explain override order between common and profile files
- [ ] Decide profile vs plain property for a given difference
- [ ] List safeguards against wrong-profile deployments

────────

## 5.6 Actuator and Health Checks

### Concept
**Spring Boot Actuator** adds production-ready operational endpoints: health, metrics, environment, loggers, thread dumps and more. **Health checks** are how orchestrators and load balancers decide whether to restart a process or send it traffic. Mis-designed health checks are a frequent cause of self-inflicted outages.

### Core Concepts
- **Endpoints**: `health`, `info`, `metrics`, `prometheus` (with the Micrometer registry), `env`, `configprops`, `beans`, `conditions`, `loggers`, `threaddump`, `heapdump`, `startup`, `mappings`.
- **Exposure**: endpoints can be enabled and exposed separately (`management.endpoints.web.exposure.include`); only a minimal set (health) is exposed over HTTP by default.
- **Health indicators** contribute to an aggregated status (`UP`, `DOWN`, `OUT_OF_SERVICE`, `UNKNOWN`); **health groups** select subsets.
- **Kubernetes probes**: `/actuator/health/liveness` and `/actuator/health/readiness`, enabled automatically when running on Kubernetes or via `management.endpoint.health.probes.enabled=true`.
- **Liveness vs readiness vs startup**:
  - *Liveness*: is the process irrecoverably broken (restart it)?
  - *Readiness*: can it serve traffic now (add/remove from load balancing)?
  - *Startup probe*: gives slow-starting applications time before liveness applies.
- **Micrometer**: metrics facade (counters, gauges, timers, distribution summaries); **observation/tracing** integration.
- **Separate management port**: `management.server.port` isolates operational endpoints.

### How It Works
Each health indicator (database, disk space, Kafka, custom) reports a status; the health endpoint aggregates them. The liveness and readiness groups map to the application's availability state, so readiness can change during startup, shutdown or deliberately (refusing traffic).

### Architecture / Internal Mechanics
```
Kubernetes kubelet --> GET /actuator/health/liveness   (fail => restart container)
Service endpoints  --> GET /actuator/health/readiness  (fail => remove from endpoints, no restart)
```
By default the liveness group reflects only internal state, which is deliberate.

### Practical Examples
```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
      show-details: when-authorized
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  server:
    port: 9090
```
Custom indicator:
```java
@Component
class QueueDepthHealth implements HealthIndicator {
    public Health health() { return depth() < LIMIT ? Health.up().build() : Health.outOfService().withDetail("depth", depth()).build(); }
}
```
Metrics to watch per service: request rate, error rate and latency percentiles (RED), JVM memory/GC/threads, datasource pool usage (active, pending, timeouts), executor queue sizes, consumer lag where relevant.

### Trade-offs & Design Decisions
Do **not** put external dependencies (database, downstream APIs) into the liveness check: a shared dependency outage would make every instance "unhealthy" and trigger mass restarts that worsen the incident. Put critical dependencies in readiness only if removing the instance from rotation is the right response (otherwise degrade gracefully). Health checks must be fast, cached when they call dependencies, and bounded by timeouts. Exposing sensitive endpoints is a security risk: `env`, `configprops`, `heapdump`, `threaddump` and `beans` can reveal secrets and internals.

### Failure / Performance Considerations
Restart storms from dependency-based liveness; readiness flapping from slow or flaky indicators; health endpoint load from aggressive polling combined with expensive checks; sensitive endpoints reachable publicly; high-cardinality metric tags (user ids, URLs with ids) overwhelming the metrics backend; missing metrics for pools and queues, so saturation is invisible.

### Technical Lead Perspective
Publish a health-check standard (what liveness and readiness each contain, timeouts, caching), secure and segregate Actuator (separate port, authentication, minimal exposure), standardise metric names and tags in the platform starter, and tie dashboards and alerts to SLOs rather than raw resource numbers.

### Must Know
Actuator purpose; liveness vs readiness vs startup semantics and why liveness excludes external dependencies; securing endpoints; Micrometer basics.

### Should Know
Health groups; custom indicators; metrics to monitor; separate management port.

### Deep Dive
Availability state events; readiness gating of message consumers; Micrometer meter filters and cardinality control; observation API and tracing; Actuator endpoint security with Spring Security.

### Quick Revision Checklist
- [ ] Define the three probe types and what each triggers
- [ ] Explain why dependency checks do not belong in liveness
- [ ] List sensitive endpoints and how to protect them
- [ ] Name the key metrics for a service

────────

## 5.7 Logging

### Concept
Logging is the primary record of what a production service did. Spring Boot configures a logging framework (Logback by default through `spring-boot-starter-logging`, using SLF4J as the API) with sensible defaults and externalised controls, and integrates with tracing so logs can be correlated across services.

### Core Concepts
- **SLF4J** facade and **Logback** implementation (Log4j2 is an alternative starter).
- **Levels**: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`; configured per package: `logging.level.com.acme.orders=DEBUG`.
- **Configuration**: `logging.*` properties, or `logback-spring.xml` for advanced needs (profile-aware).
- **MDC (Mapped Diagnostic Context)**: per-thread key/value context (correlation ID, user ID) added to every log line.
- **Structured logging**: JSON log output for log pipelines; built into Boot from version 3.4 (`logging.structured.format.console`), otherwise via encoders such as Logstash Logback Encoder.
- **Correlation/trace IDs**: with Micrometer Tracing, `traceId` and `spanId` appear in the MDC and log pattern.
- **Dynamic level changes** at runtime through the Actuator `loggers` endpoint.

### How It Works
Application code logs through SLF4J; Logback applies level filters and appenders (console, file, rolling file); in containers the convention is to log to standard output and let the platform collect it. MDC values are thread-bound, so they must be propagated across thread hand-offs explicitly (chapter 3).

### Architecture / Internal Mechanics
```
app code --SLF4J--> Logback (levels, appenders, encoder) --> stdout --> node agent (for example Fluent Bit) --> log backend
MDC: traceId, spanId, requestId, tenant   (propagated through filters and wrapped executors)
```
Asynchronous appenders decouple request threads from slow I/O but can drop or block when full, depending on configuration.

### Practical Examples
```java
private static final Logger log = LoggerFactory.getLogger(OrderService.class);
log.info("order placed orderId={} customerId={} total={}", order.id(), order.customerId(), order.total());   // placeholders, no string concatenation
log.error("payment failed orderId={}", order.id(), ex);                                                    // exception as last argument keeps the stack trace
```
```yaml
logging:
  level:
    root: INFO
    com.acme.orders: INFO
  structured:
    format:
      console: ecs        # Spring Boot 3.4+; other formats include logstash and gelf
```

### Trade-offs & Design Decisions
JSON logs are machine-friendly but harder to read locally (use a human-readable profile for development). Verbose levels aid diagnosis but cost CPU, I/O and money; keep `INFO` as the production default and raise levels temporarily per package. Log events with stable key=value fields and IDs rather than free-form prose, and decide a retention and sampling policy.

### Failure / Performance Considerations
Logging secrets or personal data (tokens, card numbers, full request bodies); logging in tight loops; string concatenation or expensive argument computation even when the level is disabled; logging and rethrowing the same exception at every layer (duplicate noise); log volume overwhelming the pipeline; missing correlation IDs across async hops; blocking I/O in synchronous appenders under load; unbounded local log files filling container disks.

### Technical Lead Perspective
Define logging standards (fields, levels, no sensitive data, one place to log an error), provide them in the platform starter, and verify them in reviews and tests. Ensure trace/correlation IDs flow through every service and through messaging headers, and that log-based alerts have owners.

### Must Know
SLF4J + Logback in Boot; levels and per-package configuration; parameterised logging; MDC and correlation IDs; never log secrets.

### Should Know
Structured logging; runtime level changes; async appenders; avoiding duplicate error logging.

### Deep Dive
Logback configuration and profiles; Log4j2 vs Logback; context propagation with virtual threads and executors; sampling and log-volume cost control.

### Quick Revision Checklist
- [ ] Configure levels per package and change them at runtime
- [ ] Write a log statement with placeholders and an exception
- [ ] Explain MDC and how it is propagated
- [ ] List what must never appear in logs

────────

## 5.8 Production Configuration

### Concept
Production configuration is the set of settings and practices that make a Boot application safe, observable and resilient under real load: resource limits, timeouts, connection pools, shutdown behaviour, security of operational endpoints, schema management and consistent environment handling.

### Core Concepts
- **Resources**: container CPU/memory requests and limits; JVM sizing relative to the container (chapter 1, 1.2).
- **Server tuning**: embedded Tomcat thread pool, connection and accept queue settings (`server.tomcat.threads.max`, `server.tomcat.accept-count`, `server.tomcat.max-connections`); or virtual threads (`spring.threads.virtual.enabled=true` on supported Boot and Java versions).
- **Timeouts**: connect/read timeouts on every outbound client (`RestClient`, `WebClient`, JDBC, Kafka), and server-side request timeouts at the gateway.
- **Connection pools**: HikariCP size, `connectionTimeout`, `maxLifetime` shorter than infrastructure idle timeouts.
- **Persistence**: `spring.jpa.open-in-view=false`; no `ddl-auto` schema generation in production; versioned migrations (Flyway or Liquibase).
- **Shutdown**: graceful shutdown settings (5.3).
- **Observability**: probes, metrics, structured logs, tracing.
- **Security**: secured Actuator, TLS, secrets from a manager, dependency vulnerability scanning.
- **Fail fast**: validated configuration at startup.

### How It Works
These settings are applied through properties and platform manifests and validated by load tests and failure drills before release. The goal is that when something slows or fails, the service degrades predictably instead of cascading.

### Architecture / Internal Mechanics
```
Request -> gateway timeout -> server threads (bounded) -> client timeouts -> pool (bounded) -> DB (max connections)
Total pool size across all replicas must stay below the database's connection limit.
```
Thread pool size, pool sizes, timeouts and retry policies must be considered together; adding replicas multiplies every bounded resource.

### Practical Examples
```yaml
server:
  shutdown: graceful
  tomcat:
    threads:
      max: 200            # verify defaults for your Boot version before tuning
spring:
  jpa:
    open-in-view: false
  datasource:
    hikari:
      maximum-pool-size: 20
      connection-timeout: 3000
      max-lifetime: 1500000   # below DB/proxy idle timeout
management:
  endpoints.web.exposure.include: health,info,prometheus
```
Production checklist: graceful shutdown on; probes defined with a startup probe for slow starts; resource requests/limits set; `MaxRAMPercentage` configured; timeouts on all clients; retries only on idempotent calls with backoff; pool sizes budgeted against the database; Actuator secured; migrations versioned; JSON logs with trace IDs; dependency scan in CI; rollback path tested.

### Trade-offs & Design Decisions
Larger thread and connection pools raise concurrency but can overload databases and increase memory; smaller pools protect dependencies but queue requests. Aggressive timeouts protect threads but create false failures if set below realistic latency. Resource limits that are too low cause CPU throttling (slowing JIT and GC) or OOM kills; too high waste capacity. Choose values from measurement under realistic load, not defaults or folklore.

### Failure / Performance Considerations
Connection pool exhaustion (long transactions, leaks, pool larger than DB allows across replicas); thread exhaustion from missing timeouts; `open-in-view` holding connections for the whole request; schema auto-updates altering production data structures; OOM-kill from heap plus native memory exceeding limits; cold-start latency spikes after deploys; Actuator endpoints exposed publicly; configuration that differs unnoticed between staging and production.

### Technical Lead Perspective
Own a production-readiness checklist and enforce it through a service template and pipeline gates; require load and failure testing (slow dependency, dependency down, pod kill) for new services; track a global connection budget per database; review capacity and cost; and keep runbooks, dashboards and alerts part of "done".

### Must Know
The production checklist items and why each exists; timeouts everywhere; pool sizing against the database limit; graceful shutdown; securing Actuator; versioned schema migrations; `open-in-view` off.

### Should Know
Tomcat thread and queue settings; virtual-thread option; JVM container sizing; fail-fast validation; rollback and migration compatibility.

### Deep Dive
Capacity planning with Little's Law; CPU throttling effects on JVM; connection pool behaviour under failover; progressive delivery gates tied to SLO metrics; startup optimisation (CDS, AOT).

### Quick Revision Checklist
- [ ] List ten production settings or practices and the failure each prevents
- [ ] Budget connection pools across replicas against a database limit
- [ ] Explain why `open-in-view` is disabled
- [ ] Describe a production-readiness gate and who owns it

────────

## References and Verification Notes

- Verified against Spring documentation and release material found by search: command-line properties take precedence over file-based sources; profile-specific application files override non-specific ones and files outside the jar override those inside; the `AutoConfiguration.imports` registration file (see chapter 4); Spring Boot 4.0 requires Java 17 or later (Java 25 supported), Jakarta EE 11, Servlet 6.1, Spring Framework 7.x, and modular starters (`spring-boot-starter-web` replaced by `spring-boot-starter-webmvc`); Spring Boot 4.0 and Spring Framework 7.0 were released in November 2025 (InfoQ); Spring Boot 3.5, the last 3.x release, receives free releases until June 2026 (InfoQ).
- Sources: https://docs.spring.io/spring-boot/reference/features/external-config.html, https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide, https://www.infoq.com/news/2025/11/spring-7-spring-boot-4
- **No code in this chapter was compiled or run** (Spring libraries could not be downloaded in the authoring sandbox); the samples are illustrative.
- Not separately verified against documentation: the exact complete property-source order beyond the points above; that only `health` is exposed over HTTP by default; automatic enabling of probes on Kubernetes; the order of lifecycle events and availability-state changes as listed; built-in structured logging from Boot 3.4; the Tomcat default thread/queue values and graceful-shutdown default for your Boot version; the `startup` endpoint requiring `BufferingApplicationStartup`.
