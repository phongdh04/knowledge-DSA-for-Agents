# Tài Liệu Resilience4j - Phần 8: Spring Boot Integration

## Mục Lục
1. [Giới thiệu](#giới-thiệu)
2. [Dependencies](#dependencies)
3. [Cấu hình Spring Boot 3](#cấu-hình-spring-boot-3)
4. [Cấu hình Spring Boot 2](#cấu-hình-spring-boot-2)
5. [Annotation-based Programming](#annotation-based-programming)
6. [AOP Aspect](#aop-aspect)
7. [Auto-configured Beans](#auto-configured-beans)
8. [Health Indicator](#health-indicator)
9. [Metrics với Micrometer](#metrics-với-micrometer)
10. [Ví dụ thực tế](#ví-dụ-thực-tế)

---

## Giới thiệu

Resilience4j cung cấp tích hợp chính thức với Spring Boot thông qua các starter modules:

| Module | Spring Boot Version |
|--------|---------------------|
| `resilience4j-spring-boot3` | Spring Boot 3.x |
| `resilience4j-spring-boot2` | Spring Boot 2.x |

### Tính Năng Chính

- **Auto-configuration** - Tự động cấu hình beans
- **@CircuitBreaker** - Annotation cho Circuit Breaker
- **@Retry** - Annotation cho Retry
- **@RateLimiter** - Annotation cho Rate Limiter
- **@Bulkhead** - Annotation cho Bulkhead
- **@TimeLimiter** - Annotation cho Time Limiter
- **Health Indicators** - Tích hợp với Spring Actuator
- **Metrics** - Tích hợp với Micrometer

---

## Dependencies

### Maven

#### Spring Boot 3

```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
    <version>2.2.0</version>
</dependency>

<!-- Annotations support -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>

<!-- Actuator for health endpoints -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<!-- Micrometer for metrics -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

#### Spring Boot 2

```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot2</artifactId>
    <version>2.2.0</version>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

### Gradle

```groovy
// Spring Boot 3
implementation 'io.github.resilience4j:resilience4j-spring-boot3:2.2.0'
implementation 'org.springframework.boot:spring-boot-starter-aop'
implementation 'org.springframework.boot:spring-boot-starter-actuator'

// Spring Boot 2
implementation 'io.github.resilience4j:resilience4j-spring-boot2:2.2.0'
implementation 'org.springframework.boot:spring-boot-starter-aop'
implementation 'org.springframework.boot:spring-boot-starter-actuator'
```

---

## Cấu Hình Spring Boot 3

### Application Configuration (application.yml)

```yaml
# ======================
# Circuit Breaker Config
# ======================
resilience4j:
  circuitbreaker:
    configs:
      default:
        register-health-indicator: true
        sliding-window-size: 10
        minimum-number-of-calls: 5
        permitted-number-of-calls-in-half-open-state: 3
        automatic-transition-from-open-to-half-open-enabled: true
        wait-duration-in-open-state: 5s
        failure-rate-threshold: 50
        slow-call-rate-threshold: 80
        slow-call-duration-threshold: 2s
        record-exceptions:
          - java.io.IOException
          - java.util.concurrent.TimeoutException
          - feign.FeignException.ServiceUnavailable
        ignore-exceptions:
          - java.lang.IllegalArgumentException
    instances:
      backendA:
        base-config: default
        sliding-window-size: 100
      backendB:
        base-config: default
        failure-rate-threshold: 60
        wait-duration-in-open-state: 10s

  # ======================
  # Retry Config
  # ======================
  retry:
    configs:
      default:
        max-attempts: 3
        wait-duration: 500ms
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2.0
        retry-exceptions:
          - java.io.IOException
          - java.util.concurrent.TimeoutException
          - feign.FeignException.ServiceUnavailable
        ignore-exceptions:
          - java.lang.IllegalArgumentException
    instances:
      backendA:
        base-config: default
        max-attempts: 5
      backendB:
        base-config: default
        wait-duration: 1s

  # ======================
  # Rate Limiter Config
  # ======================
  ratelimiter:
    configs:
      default:
        register-health-indicator: true
        limit-for-period: 100
        limit-refresh-period: 1s
        timeout-duration: 5s
    instances:
      backendA:
        base-config: default
        limit-for-period: 50
      backendB:
        base-config: default
        limit-for-period: 200

  # ======================
  # Bulkhead Config
  # ======================
  bulkhead:
    configs:
      default:
        max-concurrent-calls: 25
        max-wait-duration: 0ms
    instances:
      backendA:
        base-config: default
        max-concurrent-calls: 50

  # ======================
  # Thread Pool Bulkhead Config
  # ======================
  thread-pool-bulkhead:
    configs:
      default:
        max-thread-pool-size: 10
        core-thread-pool-size: 5
        queue-capacity: 100
        keep-alive-duration: 20ms
    instances:
      backendA:
        base-config: default
        max-thread-pool-size: 20

  # ======================
  # Time Limiter Config
  # ======================
  timelimiter:
    configs:
      default:
        timeout-duration: 10s
        cancel-running-future: true
    instances:
      backendA:
        base-config: default
        timeout-duration: 5s

# ======================
# Spring Actuator Config
# ======================
management:
  endpoints:
    web:
      exposure:
        include: health,prometheus,circuitbreakers,circuitbreakerevents,retries,retrierevents
  endpoint:
    health:
      show-details: always
  health:
    circuitbreakers:
      enabled: true
  metrics:
    tags:
      application: ${spring.application.name}
```

### YAML với Import

```yaml
# application.yml
spring:
  config:
    import: optional:file:./resilience4j-config.yml
```

```yaml
# resilience4j-config.yml
resilience4j:
  circuitbreaker:
    configs:
      default:
        sliding-window-size: 10
    instances:
      backendA:
        sliding-window-size: 20
```

---

## Cấu Hình Spring Boot 2

### Application Configuration (application.yml)

```yaml
# ======================
# Circuit Breaker
# ======================
resilience4j.circuitbreaker:
  configs:
    default:
      registerHealthIndicator: true
      slidingWindowSize: 10
      minimumNumberOfCalls: 5
      permittedNumberOfCallsInHalfOpenState: 3
      automaticTransitionFromOpenToHalfOpenEnabled: true
      waitDurationInOpenState: 5s
      failureRateThreshold: 50
      slowCallRateThreshold: 80
      slowCallDurationThreshold: 2s
  instances:
    backendA:
      baseConfig: default
      slidingWindowSize: 100
    backendB:
      baseConfig: default
      failureRateThreshold: 60

# ======================
# Retry
# ======================
resilience4j.retry:
  configs:
    default:
      maxAttempts: 3
      waitDuration: 500ms
      enableExponentialBackoff: true
      exponentialBackoffMultiplier: 2.0
  instances:
    backendA:
      baseConfig: default
      maxAttempts: 5

# ======================
# Rate Limiter
# ======================
resilience4j.ratelimiter:
  configs:
    default:
      registerHealthIndicator: true
      limitForPeriod: 100
      limitRefreshPeriod: 1s
      timeoutDuration: 5s
  instances:
    backendA:
      baseConfig: default
      limitForPeriod: 50

# ======================
# Spring Boot Actuator
# ======================
management:
  endpoints:
    web:
      exposure:
        include: health,prometheus,circuitbreakers
  endpoint:
    health:
      show-details: always
```

---

## Annotation-based Programming

### @CircuitBreaker

```java
@Service
public class UserService {

    @CircuitBreaker(
        name = "backendA",
        fallbackMethod = "fallback"
    )
    public String getUserData(String userId) {
        return remoteApi.getUser(userId);
    }

    // Fallback method
    private String fallback(String userId, Throwable t) {
        LOG.error("Circuit opened for userId: {}", userId, t);
        return "cached-user-data";
    }
}
```

### @Retry

```java
@Service
public class PaymentService {

    @Retry(
        name = "paymentService",
        fallbackMethod = "fallback"
    )
    public PaymentResult processPayment(Payment payment) {
        return paymentGateway.charge(payment);
    }

    // Fallback với cùng parameters + Throwable
    private PaymentResult fallback(Payment payment, Throwable t) {
        LOG.error("Payment failed after retries", t);
        return PaymentResult.failed("Retry exhausted");
    }

    // Overloaded fallback (nhiều signatures)
    private PaymentResult fallback(Payment payment) {
        return PaymentResult.pending("Please try again later");
    }
}
```

### @RateLimiter

```java
@Service
public class ApiService {

    @RateLimiter(
        name = "default",
        fallbackMethod = "fallback"
    )
    public String callExternalApi(String endpoint) {
        return httpClient.get(endpoint);
    }

    private String fallback(String endpoint, RequestNotPermitted e) {
        return "Rate limited - please try again later";
    }
}
```

### @Bulkhead

```java
@Service
public class ReportService {

    @Bulkhead(
        name = "default",
        fallbackMethod = "fallback"
    )
    public Report generateReport(String reportType) {
        return reportGenerator.create(reportType);
    }

    private Report fallback(String reportType, BulkheadFullException e) {
        return Report.placeholder("Service is busy");
    }
}
```

### @TimeLimiter

```java
@Service
public class AsyncService {

    @TimeLimiter(
        name = "default",
        fallbackMethod = "fallback"
    )
    public CompletableFuture<String> longRunningOperation() {
        return CompletableFuture.supplyAsync(() -> {
            // Long running task
            return "completed";
        });
    }

    private CompletableFuture<String> fallback(Throwable t) {
        return CompletableFuture.completedFuture("Operation timed out");
    }
}
```

### Kết Hợp Nhiều Annotations

```java
@Service
public class ResilientService {

    @CircuitBreaker(name = "backend", fallbackMethod = "fallback")
    @Retry(name = "backend", maxAttempts = 3)
    @RateLimiter(name = "backend")
    @Bulkhead(name = "backend")
    public String complexOperation(String param) {
        return remoteService.call(param);
    }

    private String fallback(String param, Throwable t) {
        return "fallback-result";
    }
}
```

### Async với @TimeLimiter + @Bulkhead

```java
@Service
public class AsyncResilientService {

    @TimeLimiter(name = "asyncService")
    @Bulkhead(name = "asyncService")
    public CompletableFuture<String> asyncOperation() {
        return CompletableFuture.supplyAsync(() -> {
            // Async task
            return "async-result";
        });
    }

    public CompletableFuture<String> fallback(Throwable t) {
        return CompletableFuture.completedFuture("fallback");
    }
}
```

---

## AOP Aspect

### Enable AspectJ

```java
@SpringBootApplication
@EnableAspectJAutoProxy
@EnableRetry  // Nếu dùng Spring Retry
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

### Custom Aspect

```java
@Component
@Aspect
@Slf4j
public class ResilienceAspect {

    @Around("@annotation(circuitBreaker)")
    public Object aroundCircuitBreaker(ProceedingJoinPoint pjp,
                                        CircuitBreaker circuitBreaker) throws Throwable {
        String name = circuitBreaker.name();
        CircuitBreaker cb = circuitBreakerRegistry.circuitBreaker(name);

        return Decorators.ofSupplier(() -> (String) pjp.proceed())
            .withCircuitBreaker(cb)
            .decorate()
            .get();
    }
}
```

---

## Auto-configured Beans

### Các Beans Được Tạo Tự Động

| Bean Type | Description |
|-----------|-------------|
| `CircuitBreakerRegistry` | Registry cho Circuit Breakers |
| `RetryRegistry` | Registry cho Retries |
| `RateLimiterRegistry` | Registry cho Rate Limiters |
| `BulkheadRegistry` | Registry cho Bulkheads |
| `ThreadPoolBulkheadRegistry` | Registry cho ThreadPool Bulkheads |
| `TimeLimiterRegistry` | Registry cho Time Limiters |

### Inject và Sử Dụng

```java
@Service
public class MyService {

    private final CircuitBreaker circuitBreaker;
    private final Retry retry;
    private final RateLimiter rateLimiter;

    public MyService(
            CircuitBreakerRegistry circuitBreakerRegistry,
            RetryRegistry retryRegistry,
            RateLimiterRegistry rateLimiterRegistry) {

        this.circuitBreaker = circuitBreakerRegistry.circuitBreaker("backendA");
        this.retry = retryRegistry.retry("backendA");
        this.rateLimiter = rateLimiterRegistry.ratelimiter("backendA");
    }

    public String call() {
        Supplier<String> operation = () -> remoteService.call();

        Supplier<String> protected = Decorators.ofSupplier(operation)
            .withCircuitBreaker(circuitBreaker)
            .withRetry(retry)
            .withRateLimiter(rateLimiter)
            .decorate();

        return protected.get();
    }
}
```

### Lấy Instance Theo Tên

```java
@Service
public class DynamicService {

    @Autowired
    private CircuitBreakerRegistry circuitBreakerRegistry;

    public void useDynamicInstance() {
        // Lấy instance đã được cấu hình trong application.yml
        CircuitBreaker circuitBreaker = circuitBreakerRegistry
            .circuitBreaker("backendA");

        // Hoặc tạo mới với cấu hình mặc định
        CircuitBreaker newCircuitBreaker = circuitBreakerRegistry
            .circuitBreaker("newInstance");
    }
}
```

---

## Health Indicator

### Actuator Health Endpoint

```
GET /actuator/health
```

```json
{
  "status": "UP",
  "components": {
    "circuitBreakers": {
      "status": "UP",
      "details": {
        "backendA": {
          "status": "UP",
          "circuitState": "CLOSED",
          "failureRate": "0%",
          "slowCallRate": "0%"
        },
        "backendB": {
          "status": "CIRCUIT_OPEN",
          "circuitState": "OPEN",
          "failureRate": "75%",
          "slowCallRate": "20%"
        }
      }
    },
    "rateLimiters": {
      "status": "UP",
      "details": {
        "backendA": {
          "status": "UP",
          "availablePermissions": 100,
          "waitTimeInQueue": "0ms"
        }
      }
    }
  }
}
```

### Circuit Breaker Events Endpoint

```
GET /actuator/circuitbreakerevents
GET /actuator/circuitbreakerevents/backendA
```

### Retry Events Endpoint

```
GET /actuator/retrierevents
GET /actuator/retrierevents/backendA
```

---

## Metrics với Micrometer

### Các Metrics Được Export

#### Circuit Breaker Metrics

| Metric | Description |
|--------|-------------|
| `resilience4j_circuitbreaker_calls` | Số lần gọi (có labels: kind, name, result) |
| `resilience4j_circuitbreaker_state` | Trạng thái hiện tại (1=UP, 0=DOWN) |
| `resilience4j_circuitbreaker_failure_rate` | Tỷ lệ thất bại |
| `resilience4j_circuitbreaker_slow_call_rate` | Tỷ lệ cuộc gọi chậm |

#### Retry Metrics

| Metric | Description |
|--------|-------------|
| `resilience4j_retry_calls` | Số lần gọi (có labels: kind, name, successful) |
| `resilience4j_retry_wait_duration` | Thời gian chờ giữa retries |

#### Rate Limiter Metrics

| Metric | Description |
|--------|-------------|
| `resilience4j_ratelimiter_available_permissions` | Permissions có sẵn |
| `resilience4j_ratelimiter_waiting_threads` | Số threads đang chờ |

#### Bulkhead Metrics

| Metric | Description |
|--------|-------------|
| `resilience4j_bulkhead_available_concurrent_calls` | Calls có sẵn |
| `resilience4j_bulkhead_max_concurrent_calls` | Max calls đồng thời |

### Prometheus Format

```text
# HELP resilience4j_circuitbreaker_calls Total number of calls
# TYPE resilience4j_circuitbreaker_calls counter
resilience4j_circuitbreaker_calls{kind="successful",name="backendA",result="success",} 95.0
resilience4j_circuitbreaker_calls{kind="successful",name="backendA",result="failure",} 5.0
resilience4j_circuitbreaker_calls{kind="not_permitted",name="backendA",} 3.0

# HELP resilience4j_circuitbreaker_state Current circuit breaker state
# TYPE resilience4j_circuitbreaker_state gauge
resilience4j_circuitbreaker_state{name="backendA",state="closed",} 1.0
resilience4j_circuitbreaker_state{name="backendA",state="open",} 0.0
```

### Custom Tags

```yaml
management:
  metrics:
    tags:
      application: my-application
      environment: production
```

---

## Ví Dụ Thực Tế

### 1. Complete Spring Boot 3 Service

```java
// Application.java
@SpringBootApplication
@EnableAspectJAutoProxy
public class ResilienceDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(ResilienceDemoApplication.class, args);
    }
}
```

```java
// ExternalApiService.java
@Service
@Slf4j
public class ExternalApiService {

    @CircuitBreaker(name = "externalApi", fallbackMethod = "fallback")
    @Retry(name = "externalApi", fallbackMethod = "fallback")
    @RateLimiter(name = "externalApi")
    public ExternalResponse callExternalApi(Request request) {
        return externalClient.execute(request);
    }

    private ExternalResponse fallback(Request request, Throwable t) {
        log.error("External API call failed", t);
        return ExternalResponse.cached();
    }
}
```

```java
// AsyncPaymentService.java
@Service
@Slf4j
public class AsyncPaymentService {

    @TimeLimiter(name = "paymentService")
    @Bulkhead(name = "paymentService")
    public CompletableFuture<PaymentResult> processPayment(Payment payment) {
        return CompletableFuture.supplyAsync(() -> {
            // Process payment
            return paymentGateway.charge(payment);
        });
    }

    public CompletableFuture<PaymentResult> fallback(Throwable t) {
        log.error("Payment processing timed out", t);
        return CompletableFuture.completedFuture(
            PaymentResult.pending("Please try again"));
    }
}
```

```java
// ProductService.java
@Service
@Slf4j
public class ProductService {

    private final CircuitBreakerRegistry circuitBreakerRegistry;

    public ProductService(CircuitBreakerRegistry registry) {
        this.circuitBreakerRegistry = registry;
    }

    @CircuitBreaker(name = "productCatalog", fallbackMethod = "getCachedProducts")
    public List<Product> getProducts() {
        return catalogApi.fetchProducts();
    }

    @CircuitBreaker(name = "productSearch", fallbackMethod = "searchFallback")
    public SearchResult searchProducts(String query) {
        return searchEngine.find(query);
    }

    private List<Product> getCachedProducts(Throwable t) {
        log.warn("Returning cached products", t);
        return productCache.getAll();
    }

    private SearchResult searchFallback(String query, Throwable t) {
        log.warn("Search fallback for query: {}", query);
        return SearchResult.empty();
    }
}
```

### 2. Controller với Resilience

```java
@RestController
@RequestMapping("/api/v1/users")
@Slf4j
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public ResponseEntity<User> getUser(@PathVariable String id) {
        try {
            User user = userService.getUserById(id);
            return ResponseEntity.ok(user);
        } catch (Exception e) {
            log.error("Failed to get user", e);
            return ResponseEntity.status(503).build();
        }
    }

    @PostMapping
    @CircuitBreaker(name = "createUser", fallbackMethod = "fallback")
    public ResponseEntity<User> createUser(@RequestBody UserRequest request) {
        User user = userService.createUser(request);
        return ResponseEntity.created(
            URI.create("/api/v1/users/" + user.getId())
        ).body(user);
    }

    private ResponseEntity<User> fallback(UserRequest request, Throwable t) {
        return ResponseEntity.status(503)
            .body(User.placeholder("Service temporarily unavailable"));
    }
}
```

### 3. Unit Test với Resilience4j

```java
@SpringBootTest
class UserServiceTest {

    @Autowired
    private UserService userService;

    @Autowired
    private CircuitBreakerRegistry circuitBreakerRegistry;

    @BeforeEach
    void setUp() {
        // Reset circuit breaker before each test
        circuitBreakerRegistry.circuitBreaker("externalApi").reset();
    }

    @Test
    void shouldReturnCachedDataWhenCircuitOpen() {
        // Given
        when(externalClient.call(any()))
            .thenThrow(new RuntimeException("Service unavailable"));

        // When
        String result = userService.callWithCircuitBreaker();

        // Then
        assertEquals("cached-data", result);
        assertEquals(CircuitBreaker.State.OPEN,
            circuitBreakerRegistry.circuitBreaker("externalApi").getState());
    }

    @Test
    void shouldRetryOnFailure() {
        // Given
        when(externalClient.call(any()))
            .thenThrow(new RuntimeException("Temporary failure"))
            .thenThrow(new RuntimeException("Temporary failure"))
            .thenReturn("success");

        // When
        String result = userService.callWithRetry();

        // Then
        verify(externalClient, times(3)).call(any());
        assertEquals("success", result);
    }
}
```

---

## Tóm Tắt

| Khía cạnh | Chi tiết |
|-----------|----------|
| **Spring Boot 3** | `resilience4j-spring-boot3` |
| **Spring Boot 2** | `resilience4j-spring-boot2` |
| **Annotations** | @CircuitBreaker, @Retry, @RateLimiter, @Bulkhead, @TimeLimiter |
| **Configuration** | YAML-based với cascading configs |
| **Health** | Actuator health indicators |
| **Metrics** | Micrometer integration |
| **Auto-config** | Tự động tạo Registry beans |

---

## Liên Kết

- [Phần 1: Giới thiệu](../00-gioi-thieu.md)
- [Phần 2: Circuit Breaker](../01-circuit-breaker.md)
- [Phần 3: Retry](../02-retry.md)
- [Phần 4: Rate Limiter](../03-rate-limiter.md)
- [Phần 5: Bulkhead](../04-bulkhead.md)
- [Phần 6: TimeLimiter](../05-timelimiter.md)
- [Phần 7: Cache](../06-cache.md)
