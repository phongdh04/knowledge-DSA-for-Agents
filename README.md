# Tài Liệu Resilience4j & Redisson Tiếng Việt

Đây là bộ tài liệu hướng dẫn chi tiết về **Resilience4j** (Fault Tolerance cho Java) và **Redisson** (Distributed Systems với Redis), được viết bằng tiếng Việt.

## Mục Lục Chính

### Resilience4j - Fault Tolerance

| File | Mô tả | Dòng Code |
|------|--------|-----------|
| [00-gioi-thieu.md](./00-gioi-thieu.md) | Tổng quan & so sánh với Hystrix | ~100 |
| [01-circuit-breaker.md](./01-circuit-breaker.md) | Circuit Breaker pattern | ~3500 |
| [02-retry.md](./02-retry.md) | Retry pattern | ~2300 |
| [03-rate-limiter.md](./03-rate-limiter.md) | Rate Limiter pattern | ~1800 |
| [04-bulkhead.md](./04-bulkhead.md) | Bulkhead pattern | ~2100 |
| [05-timelimiter.md](./05-timelimiter.md) | Time Limiter pattern | ~1900 |
| [06-cache.md](./06-cache.md) | Cache abstraction | ~600 |
| [07-spring-boot.md](./07-spring-boot.md) | Spring Boot Integration | ~950 |

### Redisson - Distributed Systems

| File | Mô tả | Dòng Code |
|------|--------|-----------|
| [../redisson.md](../redisson.md) | Distributed Locks & Rate Limiting | ~2000 |

---

## Tổng Quan

### Resilience4j

**Resilience4j** là thư viện **fault tolerance nhẹ** được thiết kế cho **functional programming**, cung cấp các decorators để bảo vệ ứng dụng khỏi các lỗi:

| Module | Mô tả |
|--------|--------|
| **Circuit Breaker** | Ngăn cascading failures bằng cách ngắt circuit khi có quá nhiều failures |
| **Retry** | Tự động thử lại các cuộc gọi thất bại với chiến lược backoff |
| **Rate Limiter** | Giới hạn số lượng requests trong một khoảng thời gian |
| **Bulkhead** | Giới hạn số lượng concurrent executions |
| **TimeLimiter** | Giới hạn thời gian thực thi của các cuộc gọi |
| **Cache** | Cache kết quả của các cuộc gọi |

### Redisson

**Redisson** là thư viện Redis-based cung cấp các distributed objects and services:

| Tính năng | Mô tả |
|-----------|--------|
| **Distributed Locks** | RLock, FairLock, ReadWriteLock, MultiLock |
| **Rate Limiter** | RRateLimiter với nhiều chiến lược |
| **Semaphore** | Distributed semaphore |
| **Collections** | RMap, RList, RSet, RQueue |

---

## Quick Start

### Resilience4j

```xml
<!-- Maven -->
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-all</artifactId>
    <version>2.2.0</version>
</dependency>
```

```java
// Tạo CircuitBreaker
CircuitBreaker circuitBreaker = CircuitBreaker.ofDefaults("backendService");
Retry retry = Retry.ofDefaults("backendService");
Bulkhead bulkhead = Bulkhead.ofDefaults("backendService");

Supplier<String> supplier = () -> backendService.doSomething();

// Decorate với nhiều decorators
Supplier<String> decoratedSupplier = Decorators.ofSupplier(supplier)
    .withCircuitBreaker(circuitBreaker)
    .withBulkhead(bulkhead)
    .withRetry(retry)
    .decorate();

// Execute với fallback
String result = Try.of(decoratedSupplier)
    .recover(throwable -> "Fallback value")
    .get();
```

### Redisson

```xml
<!-- Maven -->
<dependency>
    <groupId>org.redisson</groupId>
    <artifactId>redisson</artifactId>
    <version>3.27.0</version>
</dependency>
```

```java
// Tạo Redisson Client
Config config = new Config();
config.useSingleServer()
    .setAddress("redis://127.0.0.1:6379");

RedissonClient redisson = Redisson.create(config);

// Distributed Lock
RLock lock = redisson.getLock("myLock");

try {
    if (lock.tryLock(10, 30, TimeUnit.SECONDS)) {
        try {
            // Critical section
        } finally {
            lock.unlock();
        }
    }
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}

// Rate Limiter
RRateLimiter limiter = redisson.getRateLimiter("myLimiter");
limiter.trySetRate(RateType.OVERALL, 10, 1, RateIntervalUnit.SECONDS);

if (limiter.tryAcquire()) {
    // Process request
}
```

---

## Cấu Trúc Dự Án Tài Liệu

```
docs/
├── README.md                    # File này - Tổng quan
├── redisson.md                 # Redisson documentation
│
└── resilience4j/
    ├── README.md              # File này - Resilience4j overview
    ├── 00-gioi-thieu.md       # Giới thiệu + So sánh Hystrix
    ├── 01-circuit-breaker.md   # Circuit Breaker chi tiết
    ├── 02-retry.md           # Retry chi tiết
    ├── 03-rate-limiter.md     # Rate Limiter chi tiết
    ├── 04-bulkhead.md        # Bulkhead chi tiết
    ├── 05-timelimiter.md     # TimeLimiter chi tiết
    ├── 06-cache.md           # Cache chi tiết
    └── 07-spring-boot.md     # Spring Boot Integration
```

---

## Các Khái Niệm Quan Trọng

### Decorator Pattern (Resilience4j)

Resilience4j sử dụng **decorator pattern** cho phép stack nhiều decorators:

```java
// Thứ tự: Bulkhead → RateLimiter → CircuitBreaker → Retry
Supplier<String> fullyDecorated = Decorators.ofSupplier(supplier)
    .withBulkhead(bulkhead)           // 1. Giới hạn concurrency
    .withRateLimiter(rateLimiter)     // 2. Giới hạn rate
    .withCircuitBreaker(cb)           // 3. Circuit breaker
    .withRetry(retry)                 // 4. Retry
    .decorate();
```

### Distributed Lock Pattern (Redisson)

Redisson cung cấp distributed locks với **Lock Watchdog**:

```java
// Lock với watchdog (auto-extend)
lock.lock();  // Watchdog tự động prolong

// Lock với lease time (KHUYẾN NGHỊ)
lock.tryLock(waitTime, leaseTime, TimeUnit);

// Always unlock trong finally
try {
    if (lock.tryLock(10, 30, TimeUnit.SECONDS)) {
        try {
            // Critical section
        } finally {
            if (lock.isHeldByCurrentThread()) {
                lock.unlock();
            }
        }
    }
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}
```

### Registry Pattern

```java
// CircuitBreakerRegistry
CircuitBreakerRegistry registry = CircuitBreakerRegistry.ofDefaults();
CircuitBreaker cb = registry.circuitBreaker("name");

// Với cấu hình tùy chỉnh
CircuitBreakerConfig config = CircuitBreakerConfig.custom()
    .failureRateThreshold(50)
    .waitDurationInOpenState(Duration.ofSeconds(10))
    .build();

registry.addConfiguration("custom", config);
CircuitBreaker customCb = registry.circuitBreaker("name", "custom");
```

---

## So Sánh Resilience4j vs Redisson

| Aspect | Resilience4j | Redisson |
|--------|-------------|----------|
| **Scope** | In-process | Distributed (multi-instance) |
| **Locks** | Thread-based | Redis-based distributed |
| **Rate Limiting** | In-process | Redis-based distributed |
| **Use Case** | Microservices fault tolerance | Distributed coordination |
| **State** | Shared trong process | Shared across processes |

### Khi Nào Dùng?

```
┌─────────────────────────────────────────────────────────────────┐
│                    DECISION FLOWCHART                             │
└─────────────────────────────────────────────────────────────────┘

                    Bắt đầu
                       │
                       ▼
           ┌─────────────────────────┐
           │ Cần lock/rate limit    │
           │ giữa multiple instances?│
           └───────────┬─────────────┘
                       │
          ┌────────────┴────────────┐
          │YES                        │NO
          ▼                          ▼
┌─────────────────┐       ┌─────────────────┐
│     REDISSON    │       │    RESILIENCE4J  │
│                 │       │                 │
│ - RLock        │       │ - CircuitBreaker │
│ - RRateLimiter │       │ - Retry          │
│ - RSemaphore   │       │ - RateLimiter    │
│                 │       │ - Bulkhead       │
└─────────────────┘       │ - TimeLimiter    │
                           └─────────────────┘
```

---

## Event Handling

### Resilience4j

```java
circuitBreaker.getEventPublisher()
    .onSuccess(event -> logger.info("Success"))
    .onError(event -> logger.info("Error: {}", event.getThrowable()))
    .onStateTransition(event -> logger.info("State: {} -> {}",
        event.getStateTransition().getFromState(),
        event.getStateTransition().getToState()));

retry.getEventPublisher()
    .onRetry(event -> logger.warn("Retry #{}", event.getNumberOfRetryAttempts()));
```

### Redisson

```java
// Redisson không có built-in event publisher như Resilience4j
// Cần tự implement monitoring

RLock lock = redisson.getLock("myLock");
log.info("Lock is locked: {}", lock.isLocked());
log.info("Remaining TTL: {}ms", lock.remainTimeToLive());
```

---

## Tài Nguyên Bổ Sung

### Resilience4j
- [Trang chính thức](https://resilience4j.readme.io)
- [GitHub Repository](https://github.com/resilience4j/resilience4j)
- [Javadoc](https://resilience4j.github.io/resilience4j/)

### Redisson
- [Trang chính thức](https://redisson.org/)
- [Redisson Pro](https://redisson.pro/)
- [GitHub Repository](https://github.com/redisson/redisson)
- [Documentation](https://github.com/redisson/redisson/wiki)

---

## Tổng Kích Thước Tài Liệu

| File | Kích thước |
|------|------------|
| 01-circuit-breaker.md | ~170KB |
| 02-retry.md | ~112KB |
| 04-bulkhead.md | ~87KB |
| 05-timelimiter.md | ~86KB |
| 03-rate-limiter.md | ~83KB |
| 07-spring-boot.md | ~24KB |
| redisson.md | ~65KB |
| **Tổng cộng** | **~627KB** |

---

## License

Tài liệu này được tạo dựa trên tài liệu chính thức của Resilience4j và Redisson.
