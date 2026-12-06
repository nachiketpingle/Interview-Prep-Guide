# 4. Spring Core

Each topic below follows the agreed 12-part note structure on its own: Concept, Core Concepts, How It Works, Architecture / Internal Mechanics, Practical Examples, Trade-offs & Design Decisions, Failure / Performance Considerations, Technical Lead Perspective, Must Know, Should Know, Deep Dive, Quick Revision Checklist.

Topics: 4.1 IoC, Dependency Injection and Constructor Injection · 4.2 Application Context · 4.3 Component Scanning and Stereotype/Configuration Annotations · 4.4 Bean Lifecycle (including proxies) · 4.5 Bean Scopes · 4.6 Profiles and Configuration · 4.7 Auto-configuration

────────

## 4.1 IoC, Dependency Injection and Constructor Injection

### Concept
**Inversion of Control (IoC)** means that object creation and wiring are performed by a framework (the container) rather than by the objects themselves. **Dependency Injection (DI)** is the mechanism: collaborators are supplied from outside instead of being created with `new` or looked up. The result is loosely coupled, testable code whose implementations can be swapped by configuration, and a place where cross-cutting behaviour (transactions, security, caching) can be attached through proxies.

### Core Concepts
- **Bean**: an object whose instantiation, assembly and lifecycle are managed by the container.
- **Injection styles**:
  - **Constructor injection**: dependencies passed to the constructor. With a single constructor, `@Autowired` is optional (since Spring 4.3).
  - **Setter injection**: for optional or re-configurable dependencies.
  - **Field injection** (`@Autowired` on a field): works but hides dependencies and needs reflection or the container to test.
- **Candidate resolution**: by type first; ties are resolved with `@Primary`, `@Qualifier("name")`, or a matching bean/parameter name.
- **Collections and maps** of beans can be injected (`List<Validator>`, `Map<String, Validator>`), ordered with `@Order`/`Ordered`.
- **Lazy or optional access**: `ObjectProvider<T>`, `Optional<T>`, `@Lazy`.

### How It Works
At startup the container reads bean definitions, determines each bean's constructor arguments and properties, resolves each dependency from other beans (creating them first when needed), and then instantiates and wires them. Dependencies are therefore ready before a bean is used.

### Architecture / Internal Mechanics
```
Without IoC:  OrderService  --new-->  JdbcOrderRepository    (hard-wired)
With IoC:     OrderService  <--constructor--  container  --creates-->  OrderRepository (interface)
```
The container builds a dependency graph. Constructor injection makes dependencies explicit and lets the container detect cycles at construction time; Spring Boot 2.6 and later prohibit circular references by default (re-enable with `spring.main.allow-circular-references`, which the release notes discourage).

### Practical Examples
```java
@Service
class OrderService {
    private final OrderRepository repo;
    private final PaymentClient payments;

    OrderService(OrderRepository repo, PaymentClient payments) {   // no @Autowired needed
        this.repo = repo;
        this.payments = payments;
    }
}

// Unit test with no Spring at all:
OrderService svc = new OrderService(fakeRepo, fakePayments);
```
Selecting among several implementations:
```java
@Component @Primary class CardPayments implements PaymentClient { }
@Component @Qualifier("wallet") class WalletPayments implements PaymentClient { }
OrderService(@Qualifier("wallet") PaymentClient payments) { ... }
```

### Trade-offs & Design Decisions
Constructor injection is preferred: dependencies are mandatory and visible, fields can be `final`, objects are never half-constructed, and tests do not need the container. Setter injection suits genuinely optional collaborators. Field injection saves typing at the cost of testability and hidden coupling. A constructor with many parameters signals a class with too many responsibilities; splitting the class is the fix, not switching to field injection.

### Failure / Performance Considerations
- `NoSuchBeanDefinitionException`: no candidate (not scanned, wrong profile or condition, missing dependency).
- `NoUniqueBeanDefinitionException`: several candidates without `@Primary`/`@Qualifier`.
- `BeanCurrentlyInCreationException`: circular constructor dependencies.
- Field-injected dependencies that are `null` when objects are created with `new` in tests or by other code.
- Eagerly creating heavy beans slows startup.

### Technical Lead Perspective
Mandate constructor injection and keep business logic in plain Java classes that can be unit-tested without a container. Treat a circular dependency as a design defect to fix (extract a third component or use events), not something to suppress with configuration. Keep interfaces only where there is a real second implementation or a seam for testing.

### Must Know
IoC vs DI; constructor vs setter vs field injection and why constructor wins; resolution by type with `@Primary`/`@Qualifier`; what a bean is.

### Should Know
`ObjectProvider`; injecting collections; circular dependency handling; optional single-constructor `@Autowired`.

### Deep Dive
Autowire candidate resolution algorithm; `@Lazy` injection proxies; `@Order` vs `@Priority`; parameter-name matching depends on compiling with `-parameters` in recent Spring versions.

### Quick Revision Checklist
- [ ] Define IoC and DI and distinguish them
- [ ] Justify constructor injection with three reasons
- [ ] Resolve a two-implementation ambiguity
- [ ] Explain why circular dependencies are a design smell

────────

## 4.2 Application Context

### Concept
The **ApplicationContext** is Spring's container. It holds bean definitions and singleton instances, performs dependency injection, and adds enterprise features on top of the basic `BeanFactory`: event publishing, resource loading, internationalisation (message sources), environment and property handling, and automatic registration of post-processors.

### Core Concepts
- **BeanFactory**: the root interface for getting beans; lazy by default.
- **ApplicationContext**: extends it; eagerly creates non-lazy singletons at startup.
- **BeanDefinition**: metadata describing a bean (class, scope, constructor arguments, dependencies, init/destroy methods, lazy flag, primary flag).
- **Environment**: profiles and property sources.
- **BeanFactoryPostProcessor**: modifies bean *definitions* before beans are created.
- **BeanPostProcessor**: modifies bean *instances* during creation.
- **Events**: `ApplicationEvent`, `@EventListener`, `ApplicationEventPublisher`; standard events such as `ContextRefreshedEvent`, `ContextClosedEvent`.
- Common implementations: `AnnotationConfigApplicationContext` (plain Spring), and the web/Boot variants created by `SpringApplication`.

### How It Works
`refresh()` runs a fixed sequence (simplified):
1. Prepare the environment and a fresh bean factory.
2. Register bean definitions (annotation scanning, `@Configuration` classes, `@Import`).
3. Run `BeanFactoryPostProcessor`s (for example resolving property placeholders and processing `@Configuration`/`@Bean` methods).
4. Register `BeanPostProcessor`s.
5. Initialise the message source and event multicaster; start the embedded web server in Boot web apps.
6. Instantiate all remaining non-lazy singletons.
7. Publish `ContextRefreshedEvent`.
On shutdown, `close()` destroys singletons in reverse dependency order and publishes `ContextClosedEvent`.

### Architecture / Internal Mechanics
```
Definitions (metadata)  --BeanFactoryPostProcessors-->  final definitions
final definitions --instantiate + inject + BeanPostProcessors--> singleton cache (name -> instance)
```
The singleton cache maps bean names to instances. Because definitions are processed before instantiation, definition-level features (placeholders, conditional registration, `@Configuration` class processing) run first, and instance-level features (proxies, `@PostConstruct`, `@Autowired` processing) run during creation.

### Practical Examples
```java
try (var ctx = new AnnotationConfigApplicationContext(AppConfig.class)) {
    OrderService svc = ctx.getBean(OrderService.class);
}

@Component
class AuditListener {
    @EventListener
    void on(OrderPlaced e) { /* react */ }          // decoupled notification inside one application
}
applicationEventPublisher.publishEvent(new OrderPlaced(id));
```
In Spring Boot, `ApplicationReadyEvent` signals that the application is started and ready for traffic.

### Trade-offs & Design Decisions
Application events decouple components within one JVM but are synchronous by default (listeners run on the publisher's thread, and an exception can propagate to it); use `@Async` listeners or a broker for cross-service or resilient processing. Avoid calling `getBean` from application code (service-locator style); inject dependencies instead. Eager singleton creation finds wiring errors at startup (fail fast) at the cost of startup time; `@Lazy` defers cost but moves failures to first use.

### Failure / Performance Considerations
Slow startup from large classpath scans, many auto-configurations and heavy `@PostConstruct` work; wiring errors reported only at first use when beans are lazy; `@EventListener` exceptions affecting publishers; multiple contexts (parent/child, for example in some web setups) leading to confusing bean visibility; memory held by singleton caches.

### Technical Lead Perspective
Keep application startup observable (startup steps, time per phase), avoid slow work in constructors and `@PostConstruct`, and prefer failing fast at startup. Set rules for when events are acceptable versus explicit calls, and avoid hidden coupling through listeners.

### Must Know
What the ApplicationContext adds to `BeanFactory`; bean definitions vs instances; the broad `refresh` sequence; events.

### Should Know
BeanFactoryPostProcessor vs BeanPostProcessor timing; eager vs lazy singleton creation; `@EventListener`; context shutdown.

### Deep Dive
Detailed `refresh()` steps; three-level singleton cache and early references; hierarchical contexts; `SmartLifecycle` start/stop phases; `ApplicationStartup` instrumentation.

### Quick Revision Checklist
- [ ] Contrast `BeanFactory` and `ApplicationContext`
- [ ] Order the container refresh steps at a high level
- [ ] Explain definition-time vs instance-time processing
- [ ] Explain why application events are synchronous by default

────────

## 4.3 Component Scanning and Stereotype/Configuration Annotations

### Concept
Spring discovers beans either by **scanning** the classpath for annotated classes or by **explicit Java configuration** (`@Configuration` classes with `@Bean` methods). The stereotype annotations describe a class's role, and a few carry real behaviour.

### Core Concepts
- **`@Component`**: generic managed bean.
- **`@Service`**: business-layer component (semantic marker; no extra behaviour).
- **`@Repository`**: persistence component; enables **exception translation** into Spring's `DataAccessException` hierarchy (via a persistence exception translation post-processor, registered automatically in Spring Boot).
- **`@Controller` / `@RestController`**: web layer (`@RestController` = `@Controller` + `@ResponseBody`).
- **`@Configuration`**: a class declaring beans; **`@Bean`**: a method whose return value is registered as a bean.
- **`@ComponentScan`**: base packages to scan; included in `@SpringBootApplication`, scanning the annotated class's package and sub-packages.
- **`@Import`**, **`@ImportResource`**, and conditional annotations (`@Conditional...`, `@Profile`) compose configuration.

### How It Works
Scanning finds classes with stereotype annotations under the base packages and registers bean definitions with default names (the uncapitalised class name). `@Configuration` classes are processed as `BeanFactoryPostProcessor` input: each `@Bean` method becomes a bean definition whose factory method is that method; method parameters are injected.

### Architecture / Internal Mechanics
Full `@Configuration` classes are enhanced with CGLIB so that calling one `@Bean` method from another returns the container's singleton rather than creating a new object. With `@Configuration(proxyBeanMethods = false)` ("lite" mode), no proxy is created, avoiding the overhead; inter-bean calls then create new instances, so dependencies should be taken as method parameters. Spring Boot's own auto-configuration classes use `proxyBeanMethods = false`.

### Practical Examples
```java
@Configuration(proxyBeanMethods = false)
class ClientConfig {
    @Bean
    RestClient paymentsClient(RestClient.Builder builder, PaymentsProperties props) {   // dependencies as parameters
        return builder.baseUrl(props.baseUrl()).build();
    }
}

@Repository
class JdbcOrderRepository implements OrderRepository { /* DataAccessException translation applies */ }
```
Use `@Bean` for classes you cannot annotate (third-party libraries) or when construction logic is conditional; use stereotypes for your own classes.

### Trade-offs & Design Decisions
Scanning is concise but implicit (beans outside the scanned packages silently do not exist); explicit `@Bean` configuration is clearer for third-party wiring and conditional setup. Use the stereotype that matches the layer for readability and tooling, remembering that only `@Repository` (exception translation) and the web stereotypes add behaviour.

### Failure / Performance Considerations
Beans in packages above or beside the main class are not scanned; two beans with the same default name conflict; calling `@Bean` methods directly in lite mode creates duplicates; very broad scanning slows startup; `new`-created objects are not managed, so annotations such as `@Transactional` do nothing on them.

### Technical Lead Perspective
Fix a package layout convention so scanning is predictable (application class at the root package), keep configuration classes small and focused, and review `@Bean` methods for hidden side effects. Prefer `proxyBeanMethods = false` unless inter-method calls are deliberate.

### Must Know
Stereotype annotations and what each means; `@Configuration` + `@Bean`; component scanning and its package rule; `@Repository` exception translation.

### Should Know
Bean naming; lite vs full configuration mode; `@Import`; third-party classes via `@Bean`.

### Deep Dive
`ConfigurationClassPostProcessor`; CGLIB enhancement of configuration classes; `ImportSelector`/`ImportBeanDefinitionRegistrar`; `@Conditional` evaluation phases.

### Quick Revision Checklist
- [ ] Distinguish the four stereotypes and what behaviour each adds
- [ ] Explain why a bean might not be found by scanning
- [ ] Explain `proxyBeanMethods`
- [ ] Choose between scanning and `@Bean`

────────

## 4.4 Bean Lifecycle

### Concept
The bean lifecycle is the ordered sequence of steps from instantiation to destruction. Knowing it explains when dependencies are available, where initialisation logic belongs, and, crucially, where **proxies** are created, which accounts for much of Spring's "magic" and its surprises.

### Core Concepts
- **Instantiation** (constructor or factory method) and **property/dependency population**.
- **Aware callbacks**: `BeanNameAware`, `BeanFactoryAware`, `ApplicationContextAware`.
- **BeanPostProcessor** hooks: before and after initialisation.
- **Initialisation callbacks**: `@PostConstruct`, `InitializingBean.afterPropertiesSet()`, custom `initMethod`.
- **Destruction callbacks**: `@PreDestroy`, `DisposableBean.destroy()`, custom `destroyMethod`.
- **Proxies**: JDK dynamic proxies (interface based) or CGLIB subclass proxies (class based, the Spring Boot default).
- **AOP vocabulary**: aspect, advice (before, after, around), pointcut, join point (a method execution in Spring AOP).

### How It Works
1. Instantiate the bean.
2. Inject dependencies.
3. Aware callbacks.
4. `BeanPostProcessor.postProcessBeforeInitialization` (this is where `@PostConstruct` is processed).
5. `afterPropertiesSet()` and custom init method.
6. `BeanPostProcessor.postProcessAfterInitialization`: **AOP auto-proxy creators wrap the bean here**; the object placed in the container may be a proxy rather than the original.
7. Bean ready for use.
8. On shutdown: `@PreDestroy`, `destroy()`, custom destroy method (singletons only; the container does not call destruction callbacks for prototype beans).

### Architecture / Internal Mechanics
```
Caller --> [Proxy: begin tx / check security / cache lookup] --> Target bean method --> [Proxy: commit / cache put]
```
`@Transactional`, `@Cacheable`, `@Async`, `@Retryable` and method security are implemented as advice applied through such proxies. Consequences follow directly:
- **Self-invocation** (`this.other()` within the same class) bypasses the proxy, so the advice does not run.
- Only calls that reach the proxy from outside are intercepted; proxied methods must be overridable (non-private, non-final, non-static for CGLIB).
- `final` classes or methods cannot be CGLIB-proxied.
- Objects created with `new` are not Spring beans and receive no advice.
Fixes: move the method to another bean, inject the other bean, or use AspectJ weaving.

### Practical Examples
```java
@Service
class ReportService {
    private final ReportRepository repo;
    private Map<String, Template> templates;

    ReportService(ReportRepository repo) { this.repo = repo; }

    @PostConstruct                       // dependencies are injected by now
    void loadTemplates() { templates = repo.loadTemplates(); }

    @PreDestroy
    void flush() { /* release resources */ }

    @Transactional
    public void generate(Long id) { ... }

    public void generateAll(List<Long> ids) {
        ids.forEach(this::generate);      // self-invocation: the @Transactional advice is NOT applied
    }
}
```

### Trade-offs & Design Decisions
Put dependency-free setup in constructors and dependency-using setup in `@PostConstruct`; keep both fast. Avoid blocking or remote calls during initialisation (they delay startup and complicate failure handling); use `ApplicationReadyEvent` or lazy initialisation for heavy work. Prefer constructor injection so that the bean is complete when constructed. Custom `BeanPostProcessor`s are powerful but affect every bean, so use them sparingly.

### Failure / Performance Considerations
Transactions, caching or async silently not applied because of self-invocation, non-public or final methods, or non-managed objects; `NullPointerException` if code uses injected fields inside a field-injection constructor; slow or failing `@PostConstruct` preventing startup; resource leaks if destruction callbacks are missing; `BeanPostProcessor` beans themselves being instantiated early and not receiving full processing.

### Technical Lead Perspective
Document which cross-cutting behaviours are proxy-based and teach the self-invocation rule, since it is among the most common production surprises. Review any `@Transactional`/`@Async`/`@Cacheable` on private, final or self-invoked methods. Keep initialisation light, and ensure graceful shutdown releases resources.

### Must Know
The ordered lifecycle steps; `@PostConstruct`/`@PreDestroy`; proxy creation after initialisation; the self-invocation pitfall and its fixes.

### Should Know
JDK vs CGLIB proxies; `BeanPostProcessor` vs `BeanFactoryPostProcessor`; why prototypes are not destroyed by the container; AOP terminology.

### Deep Dive
`AbstractAutoProxyCreator`; early references for circular singletons (three-level cache); `SmartInitializingSingleton`; AspectJ weaving modes; AOT processing and proxy generation for native images.

### Quick Revision Checklist
- [ ] Recite the lifecycle order and mark where proxies are created
- [ ] Explain self-invocation and give two fixes
- [ ] Explain why `@PostConstruct` runs after injection
- [ ] Explain why a `final` method may not receive advice

────────

## 4.5 Bean Scopes

### Concept
A bean's **scope** defines how many instances the container creates and how long they live. The scope determines thread-safety requirements and lifetime of state.

### Core Concepts
- **singleton** (default): one shared instance per container (per `ApplicationContext`, not per JVM, and not the GoF singleton pattern).
- **prototype**: a new instance each time the bean is requested.
- **Web scopes**: `request` (one per HTTP request), `session`, `application`, and `websocket`; available only in web-aware contexts.
- **Custom scopes** can be registered (for example per thread or per tenant).
- **Scoped proxy**: a proxy injected into a longer-lived bean that resolves the current scoped instance on each call (`proxyMode = ScopedProxyMode.TARGET_CLASS`).

### How It Works
For singletons the container creates the instance once (eagerly at startup unless lazy) and caches it. For prototypes it creates a fresh instance on each lookup or injection point resolution and then **hands it over**: the container does not manage its later lifecycle and does not call destruction callbacks. Web-scoped beans are created and stored in the request or session attributes.

### Architecture / Internal Mechanics
Injecting a prototype into a singleton resolves it **once**, when the singleton is created, so the singleton keeps that one instance for its lifetime. To get a new instance each time, inject an `ObjectProvider<T>` (or `Provider<T>`), use `@Lookup` method injection, or use a scoped proxy.

### Practical Examples
```java
@Component
@Scope("prototype")
class ReportBuilder { /* holds per-report mutable state */ }

@Service
class ReportService {
    private final ObjectProvider<ReportBuilder> builders;
    ReportService(ObjectProvider<ReportBuilder> builders) { this.builders = builders; }
    Report build() { return builders.getObject().build(); }     // new builder each call
}

@Component
@RequestScope                                                    // = @Scope(value="request", proxyMode=TARGET_CLASS)
class RequestContext { String correlationId; }
```

### Trade-offs & Design Decisions
Keep singletons **stateless** (or immutable, or explicitly thread-safe): they are shared across all threads, so mutable instance fields are concurrency bugs (chapter 3). Use prototype or request scope for per-use state. Scoped proxies add indirection and proxy-related limits; often passing the data as a method argument is simpler than request-scoped beans.

### Failure / Performance Considerations
Mutable state in singletons causing data leaks between requests and race conditions; the prototype-in-singleton trap; request-scoped beans injected without a proxy failing outside a request (`IllegalStateException: No thread-bound request`); prototype beans holding resources never released because the container does not destroy them; per-request bean creation overhead.

### Technical Lead Perspective
Adopt "singletons are stateless" as a review rule, and require explicit justification for non-singleton scopes. Prefer passing request data explicitly (or using a framework context such as security or MDC) to broad request-scoped state.

### Must Know
Singleton vs prototype; singleton is per container; singletons must be thread-safe; the prototype-in-singleton problem and fixes.

### Should Know
Web scopes; scoped proxies; no destruction callbacks for prototypes; `ObjectProvider`.

### Deep Dive
Custom scope implementation (`Scope` interface); scope and lifecycle callbacks; scoped proxies and CGLIB limitations; scope with virtual threads and `ThreadLocal`-based scopes.

### Quick Revision Checklist
- [ ] List the scopes and their lifetimes
- [ ] Explain why singletons must be stateless
- [ ] Reproduce and fix the prototype-in-singleton trap
- [ ] Explain when a scoped proxy is needed

────────

## 4.6 Profiles and Configuration

### Concept
**Profiles** switch groups of beans and configuration on or off for different environments. **Configuration** is the set of values (URLs, timeouts, credentials, feature settings) that must differ between environments without changing code or rebuilding the artifact.

### Core Concepts
- **Profiles**: `@Profile("prod")`, `@Profile("!local")`, profile expressions; activated with `spring.profiles.active` (property, environment variable, or command line); profile groups (`spring.profiles.group.<name>`).
- **Environment**: abstraction over profiles and **property sources**; resolves `${...}` placeholders.
- **Property sources**: command-line arguments, environment variables, system properties, configuration files, and defaults, in a defined precedence order (higher sources override lower ones).
- **`@Value("${key:default}")`**: injects a single value.
- **`@ConfigurationProperties`**: binds a group of properties to a typed class, with relaxed binding, validation (`@Validated`) and metadata.
- **`@PropertySource`**: adds a properties file in plain Spring (Spring Boot has its own configuration file loading).

### How It Works
At startup the Environment collects property sources in precedence order and the active profiles. Bean definitions annotated with `@Profile` are registered only if the profile matches. `@ConfigurationProperties` binding converts properties (relaxed names such as `my.app.timeout` from `MY_APP_TIMEOUT`) into typed fields and fails startup on conversion or validation errors.

### Architecture / Internal Mechanics
```
CLI args > env vars > profile-specific files > default files > code defaults     (simplified precedence)
                 |
          Environment --> @Value / @ConfigurationProperties / @ConditionalOnProperty
```
The detailed order is documented per Spring Boot version; chapter 5 covers Boot's externalised configuration.

### Practical Examples
```java
@ConfigurationProperties(prefix = "sms")
@Validated
public record SmsProperties(@NotBlank String baseUrl,
                            @DefaultValue("3") @Min(1) int maxRetries,
                            Duration timeout) {}

@Configuration
class NotifierConfig {
    @Bean @Profile("local") Notifier logNotifier() { return new LogNotifier(); }
    @Bean @Profile("!local") Notifier smsNotifier(SmsProperties p) { return new SmsNotifier(p); }
}
```
Enable the binding with `@ConfigurationPropertiesScan` or `@EnableConfigurationProperties`. Supply secrets from the platform (for example Kubernetes Secrets or a vault), not from files in source control.

### Trade-offs & Design Decisions
Profiles are good for coarse environment differences and test doubles; do not multiply them into combinatorial matrices, and avoid `if (profile == prod)` logic in code. Prefer environment-specific *values* over environment-specific *beans* when only parameters differ. `@ConfigurationProperties` gives type safety, grouping and validation compared with scattered `@Value`s. Remote configuration servers add runtime flexibility but also failure modes; immutable configuration with redeploy is simpler.

### Failure / Performance Considerations
Wrong profile active in production (a test bean in production); missing property discovered at runtime; secrets committed to repositories or baked into images; properties overridden by an unexpected higher-precedence source; silent `@Value` defaults hiding misconfiguration; configuration drift between environments.

### Technical Lead Perspective
Validate configuration at startup and fail fast, keep one image for all environments, store secrets in a manager, document property precedence for the team, and log the active profiles at startup. Review new profiles for necessity.

### Must Know
Purpose and activation of profiles; `Environment` and property source precedence; `@Value` vs `@ConfigurationProperties`; keep secrets out of code.

### Should Know
Profile expressions and groups; relaxed binding; validation; fail-fast on missing config.

### Deep Dive
`PropertySource` ordering API; `@ConditionalOnProperty`; config-data imports; property placeholder resolution; encrypted properties and secret managers.

### Quick Revision Checklist
- [ ] Activate a profile three different ways
- [ ] State the general precedence of property sources
- [ ] Explain why `@ConfigurationProperties` beats scattered `@Value`
- [ ] Describe handling of secrets per environment

────────

## 4.7 Auto-configuration

### Concept
**Auto-configuration** (a Spring Boot feature built on Spring's conditional configuration) creates sensible default beans based on what is on the classpath, the properties set and the beans you define. It is the mechanism behind "add a starter and it just works", and it always backs off when you define your own bean.

### Core Concepts
- **Auto-configuration classes** annotated with `@AutoConfiguration`, listed in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` inside the library's jar.
- **Conditions**: `@ConditionalOnClass`, `@ConditionalOnMissingClass`, `@ConditionalOnBean`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`, `@ConditionalOnWebApplication`, `@ConditionalOnResource`.
- **Back-off**: `@ConditionalOnMissingBean` makes a default bean apply only if the user has not defined one.
- **`@EnableAutoConfiguration`** (part of `@SpringBootApplication`) triggers loading; individual classes can be excluded with `exclude` or `spring.autoconfigure.exclude`.
- **Ordering**: `@AutoConfigureBefore` / `@AutoConfigureAfter` / `@AutoConfigureOrder`.
- **Conditions report**: run with `--debug` (or the Actuator `conditions` endpoint) to see what matched and why.

### How It Works
At startup Boot imports the candidate auto-configuration classes, processes them after the user's own configuration, and evaluates each class's conditions. Classes whose conditions pass register their beans; for example, with a JDBC driver and `spring.datasource.url` present and no user `DataSource`, Boot creates a pooled `DataSource`.

### Architecture / Internal Mechanics
```
imports file (all candidates) --> user configuration first --> evaluate @Conditional... --> register matching beans
                                                                  `-- @ConditionalOnMissingBean: skip if user bean exists
```
User-defined beans are registered before auto-configuration is evaluated, which is why `@ConditionalOnMissingBean` can detect them. Earlier Boot versions registered candidates through `spring.factories`; Spring Boot 3 uses the `.imports` file.

### Practical Examples
A minimal custom auto-configuration in a shared library:
```java
@AutoConfiguration
@ConditionalOnClass(AuditClient.class)
@EnableConfigurationProperties(AuditProperties.class)
public class AuditAutoConfiguration {
    @Bean
    @ConditionalOnMissingBean
    AuditClient auditClient(AuditProperties props) { return new AuditClient(props.endpoint()); }
}
```
List the class in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` and teams get consistent behaviour by adding the dependency. Debug with `java -jar app.jar --debug`.

### Trade-offs & Design Decisions
Auto-configuration removes boilerplate and standardises defaults, but hides behaviour and can bring in unwanted beans, startup cost and attack surface. Provide your own bean when defaults do not fit rather than fighting properties. A shared internal starter (logging, metrics, security defaults, error format) is a good use of custom auto-configuration; keep each one small and conditional.

### Failure / Performance Considerations
Unexpected beans created because of a transitive dependency on the classpath; two auto-configurations conflicting; slow startup from many conditional evaluations and eager beans; a user bean of the wrong type failing to back off the default; hard-to-diagnose behaviour when nobody reads the conditions report.

### Technical Lead Perspective
Teach the team to read the conditions report, exclude unneeded auto-configurations explicitly, and audit transitive dependencies. Maintain a small, well-documented internal starter instead of copy-pasted configuration, and test it with the Boot context-runner test utilities.

### Must Know
What auto-configuration is; conditions and back-off; how it is triggered; how to see what was applied.

### Should Know
Excluding auto-configurations; ordering annotations; the imports file mechanism; difference from component scanning.

### Deep Dive
Condition evaluation phases (parse vs register); `ImportSelector` behind `@EnableAutoConfiguration`; writing and testing custom starters; AOT/native-image considerations for conditions evaluated at build time.

### Quick Revision Checklist
- [ ] Explain how a default bean backs off to a user bean
- [ ] Show where a library registers its auto-configuration
- [ ] Use the conditions report to explain why a bean exists
- [ ] Exclude an unwanted auto-configuration

────────

## References and Verification Notes

- Verified against the Spring Boot 2.6 release notes (github.com/spring-projects/spring-boot wiki): circular references between beans are prohibited by default from Spring Boot 2.6 and can be re-allowed with `spring.main.allow-circular-references`.
- Spring libraries could not be downloaded in the authoring sandbox, so **no Spring code in this chapter was compiled or run**. The samples are illustrative.
- Also verified against the Spring Boot reference documentation: Spring Boot looks for `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` in jars and `@AutoConfiguration` is the annotation for auto-configuration classes (https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html).
- Not separately verified against documentation: optional `@Autowired` on a single constructor (Spring 4.3), `AutoConfiguration.imports` replacing `spring.factories` as a change in Boot 3 (the file's existence is verified, the history is from memory), `@Repository` exception translation being registered automatically by Boot, the `-parameters` requirement for parameter-name matching, and the exact refresh step order (simplified here).
