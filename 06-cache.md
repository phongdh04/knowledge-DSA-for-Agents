# Tài Liệu Resilience4j - Phần 7: Cache

## Mục Lục
1. [Giới thiệu](#giới-thiệu)
2. [Cấu hình Cache](#cấu-hình-cache)
3. [Decorate Functional Interface](#decorate-functional-interface)
4. [Xử lý Events](#xử-lý-events)
5. [Implementations](#implementations)
6. [Ví dụ thực tế](#ví-dụ-thực-tế)
7. [Best Practices](#best-practices)

---

## Giới thiệu

Cache là module cho phép cache kết quả của các cuộc gọi để:
- **Giảm latency** - trả về kết quả đã cache thay vì gọi lại
- **Giảm tải** - giảm số lượng calls đến backend
- **Improve availability** - có dữ liệu fallback khi backend down
- **Tiết kiệm chi phí** - giảm API calls (thường tính phí theo số lượng)

### Cache Abstraction

Resilience4j sử dụng **JCache (JSR-107)** làm abstraction layer, cho phép:
- Sử dụng bất kỳ JCache implementation nào
- Dễ dàng swap giữa các providers

### Khi Nào Sử Dụng Cache

| Use Case | Ví dụ |
|----------|-------|
| Expensive computations | Kết quả tính toán phức tạp |
| External API calls | Kết quả API không thay đổi thường xuyên |
| Database queries | Kết quả query reference data |
| Static data | Configuration, lookup tables |

### Các Implementation JCache Phổ Biến

| Provider | Đặc điểm |
|----------|----------|
| **Ehcache 3** | Phổ biến, production-ready |
| **Caffeine** | Hiệu năng cao, eviction policies |
| **Hazelcast** | Distributed caching |
| **Infinispan** | Enterprise, distributed |
| **Redis** (via Redisson) | Distributed, persistent |

> ⚠️ **Cảnh báo:** Không nên sử dụng JCache Reference Implementation trong production vì có vấn đề về concurrency. Hãy sử dụng Ehcache, Caffeine, Redisson, Hazelcast, Ignite hoặc các implementations khác.

---

## Cấu Hình Cache

### Khởi Tạo JCache Instance

#### Ehcache 3

```groovy
// build.gradle
implementation 'org.ehcache:ehcache:3.7.1'
```

```java
// Tạo CacheManager
CacheManager cacheManager = Caching.getCachingProvider().getCacheManager();

// Tạo Cache
javax.cache.Cache<String, String> cacheInstance = cacheManager
  .createCache("booksCache", 
    new MutableConfiguration<String, String>()
      .setTypes(String.class, String.class)
      .setStoreByValue(false)
      .setExpiryPolicyFactory(ExpiryPolicyFactoryBuilder
        .noExpiry()));
```

#### Caffeine

```groovy
// build.gradle
implementation 'com.github.ben-manes.caffeine:jcache:2.9.0'
implementation 'com.github.ben-manes.caffeine:caffeine:2.9.0'
```

```java
CaffeineCacheManager cacheManager = new CaffeineCacheManager();
cacheManager.registerCache("booksCache", Caffeine.newBuilder()
  .maximumSize(10_000)
  .expireAfterWrite(Duration.ofMinutes(10))
  .build());

javax.cache.Cache<String, Book> cache = cacheManager.getCache("booksCache");
```

### Wrap Với Resilience4j Cache

```java
// Tạo JCache instance
javax.cache.Cache<String, String> cacheInstance = Caching
  .getCache("cacheName", String.class, String.class);

// Wrap với Resilience4j Cache
Cache cacheContext = Cache.of(cacheInstance);
```

---

## Decorate Functional Interface

### Decorate Supplier

```java
// Tạo Cache context
Cache cacheContext = Cache.of(cacheInstance);

// Decorate Supplier
CheckedFunction1<String, String> cachedFunction = Decorators
  .ofCheckedSupplier(() -> backendService.doSomething())
  .withCache(cacheContext)
  .decorate();

// Sử dụng với cache key
String value = Try.of(() -> cachedFunction.apply("cacheKey")).get();
```

### Decorate Callable

```java
CheckedFunction1<String, Result> cachedFunction = Decorators
  .ofCheckedCallable(() -> service.call())
  .withCache(cacheContext)
  .decorate();

Result result = cachedFunction.apply("key");
```

### Decorate Các Loại Khác

```java
// Supplier
Supplier<String> supplier = () -> service.get();

// Callable
Callable<String> callable = () -> service.get();

// Với Decorators.ofSupplier
Supplier<String> cachedSupplier = Decorators.ofSupplier(supplier)
  .withCache(cacheContext)
  .decorate();

// Với Decorators.ofCallable
Callable<String> cachedCallable = Decorators.ofCallable(callable)
  .withCache(cacheContext)
  .decorate();
```

### Decorator Methods Trực Tiếp

```java
// Decorate Supplier
Supplier<String> cachedSupplier = Cache.decorateSupplier(cache, () -> service.get());

// Decorate Callable
Callable<String> cachedCallable = Cache.decorateCallable(cache, () -> service.get());

// Decorate Function
Function<String, String> cachedFunction = Cache.decorateFunction(
  cache, 
  key -> service.getByKey(key)
);
```

---

## Xử Lý Events

### Cache Events

```java
cacheContext.getEventPublisher()
  .onCacheHit(event -> {
    LOG.info("Cache HIT for key: {}", event.getKey());
    LOG.info("  Creation time: {}", event.getCreationTime());
  })
  .onCacheMiss(event -> {
    LOG.info("Cache MISS for key: {}", event.getKey());
    LOG.info("  Creation time: {}", event.getCreationTime());
  })
  .onError(event -> {
    LOG.error("Cache ERROR for key: {}", event.getKey());
    LOG.error("  Error: {}", event.getThrowable().getMessage());
  });
```

### CacheEvent Details

| Field | Mô tả |
|-------|-------|
| `eventType` | CACHE_HIT, CACHE_MISS, ERROR |
| `key` | Cache key |
| `creationTime` | Thời gian tạo event |
| `throwable` | Exception nếu có lỗi |

---

## Implementations

### 1. Ehcache

```java
// Tạo Ehcache CacheManager
CacheManager cacheManager = Caching.getCachingProvider().getCacheManager();

// Cấu hình Cache
javax.cache.Cache<String, Book> booksCache = cacheManager
  .createCache("booksCache", 
    new MutableConfiguration<String, Book>()
      .setTypes(String.class, Book.class)
      .setReadThrough(true)      // Đọc qua backend nếu miss
      .setWriteThrough(true)     // Ghi qua backend khi update
      .setExpiryPolicyFactory(ExpiryPolicyFactoryBuilder
        .noExpiry()));

// Wrap với Resilience4j
Cache<Book> cache = Cache.of(booksCache);
```

### 2. Caffeine

```java
// Tạo Caffeine Cache
Cache<String, Book> caffeineCache = Caffeine.newBuilder()
  .maximumSize(10_000)
  .expireAfterWrite(Duration.ofMinutes(30))
  .recordStats()  // Enable statistics
  .build();

// Wrap thành JCache (cần caffeine-jcache)
javax.cache.Cache<String, Book> jcache = CaffeineCacheBuilder
  .newCachingProvider(caffeineCache)
  .buildCache("booksCache");

Cache<Book> cache = Cache.of(jcache);
```

### 3. Hazelcast (Distributed)

```java
// Tạo Hazelcast Instance
HazelcastInstance instance = Hazelcast.newHazelcastInstance();

// Lấy Distributed Cache
IMap<String, Book> map = instance.getMap("booksCache");

// Wrap thành JCache
javax.cache.Cache<String, Book> cache = 
  map.getCacheService().createCache("booksCache", new Configuration());

Cache<Book> resilienceCache = Cache.of(cache);
```

### 4. Redis (via Redisson)

```java
// Tạo Redisson Client
Config config = new Config();
config.useSingleServer()
  .setAddress("redis://127.0.0.1:6379");

RedissonClient redisson = Redisson.create(config);

// Lấy RMap
RMap<String, Book> map = redisson.getMap("booksCache");

// Wrap với JCache adapter nếu cần
Cache<Book> cache = Cache.of(jcacheAdapter);
```

---

## Ví Dụ Thực Tế

### 1. REST API Caching

```java
@Service
public class UserService {

  private final Cache<User> userCache;
  private final CircuitBreaker circuitBreaker;

  public UserService() {
    // Khởi tạo Ehcache
    CacheManager cacheManager = Caching.getCachingProvider().getCacheManager();
    javax.cache.Cache<String, User> jcache = cacheManager
      .createCache("users", new MutableConfiguration<String, User>()
        .setTypes(String.class, User.class)
        .setExpiryPolicyFactory(ExpiryPolicyFactoryBuilder
          .toExpiryPolicy(Duration.ofMinutes(10), Duration.ofMinutes(5))));

    this.userCache = Cache.of(jcache);
    this.circuitBreaker = CircuitBreaker.ofDefaults("userService");
  }

  public Optional<User> getUser(String userId) {
    Supplier<Optional<User>> operation = () -> {
      User user = userRepository.findById(userId);
      return Optional.ofNullable(user);
    };

    Supplier<Optional<User>> decorated = Decorators.ofSupplier(operation)
      .withCache(userCache, key -> key)  // Key mapper
      .withCircuitBreaker(circuitBreaker)
      .decorate();

    try {
      return decorated.get().apply(userId);
    } catch (Exception e) {
      LOG.error("Failed to get user", e);
      return Optional.empty();
    }
  }
}
```

### 2. API Response Caching

```java
@Service
public class ExternalApiService {

  private final Cache<String> apiResponseCache;

  public ExternalApiService() {
    CacheManager cacheManager = Caching.getCachingProvider().getCacheManager();
    javax.cache.Cache<String, String> jcache = cacheManager
      .createCache("apiResponses", new MutableConfiguration<String, String>()
        .setTypes(String.class, String.class)
        .setExpiryPolicyFactory(ExpiryPolicyFactoryBuilder
          .noExpiry()));  // TTL được quản lý thủ công

    this.apiResponseCache = Cache.of(jcache);
  }

  public String callApi(String endpoint, Map<String, String> params) {
    String cacheKey = generateCacheKey(endpoint, params);

    Supplier<String> operation = () -> httpClient.get(endpoint, params);

    Supplier<String> cached = Decorators.ofSupplier(operation)
      .withCache(apiResponseCache, key -> cacheKey)
      .decorate();

    return cached.get();
  }

  private String generateCacheKey(String endpoint, Map<String, String> params) {
    return endpoint + ":" + params.entrySet().stream()
      .sorted(Map.Entry.comparingByKey())
      .map(e -> e.getKey() + "=" + e.getValue())
      .collect(Collectors.joining("&"));
  }

  // Invalidate cache khi cần
  public void invalidateCache(String endpoint) {
    // Xóa tất cả keys bắt đầu với endpoint
    apiResponseCache.getDelegate().removeIf(
      key -> ((String) key).startsWith(endpoint));
  }
}
```

### 3. Database Query Caching

```java
@Service
public class ProductService {

  private final Cache<Product> productCache;

  public ProductService() {
    CacheManager cacheManager = Caching.getCachingProvider().getCacheManager();
    javax.cache.Cache<Long, Product> jcache = cacheManager
      .createCache("products", new MutableConfiguration<Long, Product>()
        .setTypes(Long.class, Product.class)
        .setReadThrough(true)  // Tự động load từ DB khi miss
        .setExpiryPolicyFactory(ExpiryPolicyFactoryBuilder
          .toExpiryPolicy(Duration.ofHours(1), Duration.ofMinutes(30))));

    this.productCache = Cache.of(jcache);
  }

  public Optional<Product> getProduct(Long productId) {
    // Cache sẽ tự động check cache trước
    // Nếu miss và readThrough=true, sẽ gọi supplier
    Supplier<Product> operation = () -> productRepository.findById(productId);

    Supplier<Product> cached = Decorators.ofSupplier(operation)
      .withCache(productCache, id -> id)
      .decorate();

    return Optional.ofNullable(cached.get().apply(productId));
  }
}
```

### 4. Kết Hợp Với Full Stack

```java
@Service
public class CatalogService {

  private final Cache<Product> productCache;
  private final CircuitBreaker circuitBreaker;
  private final Retry retry;
  private final RateLimiter rateLimiter;

  public CatalogService() {
    // Cache setup
    CacheManager cacheManager = Caching.getCachingProvider().getCacheManager();
    javax.cache.Cache<String, Product> jcache = cacheManager
      .createCache("products", new MutableConfiguration<String, Product>()
        .setTypes(String.class, Product.class)
        .setExpiryPolicyFactory(ExpiryPolicyFactoryBuilder
          .noExpiry()));

    this.productCache = Cache.of(jcache);

    // Resilience setup
    this.circuitBreaker = CircuitBreaker.ofDefaults("catalog");
    this.retry = Retry.ofDefaults("catalog");
    this.rateLimiter = RateLimiter.ofDefaults("catalog");
  }

  public Optional<Product> getProduct(String sku) {
    Supplier<Optional<Product>> operation = () -> 
      Optional.ofNullable(catalogApi.getProduct(sku));

    Supplier<Optional<Product>> protected = Decorators.ofSupplier(operation)
      .withCache(productCache, key -> sku)  // Cache
      .withRateLimiter(rateLimiter)          // Rate limit
      .withCircuitBreaker(circuitBreaker)    // Circuit breaker
      .withRetry(retry)                      // Retry
      .decorate();

    try {
      return protected.get().apply(sku);
    } catch (Exception e) {
      LOG.error("Failed to get product", e);
      return Optional.empty();
    }
  }
}
```

---

## Best Practices

### 1. Chọn TTL Phù Hợp

```java
// Data thay đổi thường xuyên
.setExpiryPolicyFactory(ExpiryPolicyFactoryBuilder
  .createExpiryPolicy(Duration.ofMinutes(5), Duration.ZERO, Duration.ZERO))

// Data ít thay đổi
.setExpiryPolicyFactory(ExpiryPolicyFactoryBuilder
  .createExpiryPolicy(Duration.ofHours(24), Duration.ofHours(1), Duration.ZERO))

// Reference data (không bao giờ hết hạn)
.setExpiryPolicyFactory(ExpiryPolicyFactoryBuilder.noExpiry())
```

### 2. Cache Key Design

```java
// Tốt: Key có ý nghĩa, unique
String key = "user:" + userId + ":profile";
String key = "product:" + sku + ":v" + version;
String key = generateHash(endpoint + sortedParams);

// Không tốt: Key quá dài hoặc không unique
String key = request.toString();  // Có thể trùng lặp
String key = UUID.randomUUID().toString();  // Mỗi lần khác nhau
```

### 3. Xử Lý Cache Failures

```java
Decorators.ofSupplier(operation)
  .withCache(cache)
  .decorate()
  .get();

// Cache failures không nên làm crash application
// Nếu cache lỗi, supplier vẫn được gọi
```

### 4. Cache Invalidation

```java
// Invalidate single key
cache.getDelegate().remove("key");

// Invalidate by pattern
cache.getDelegate().removeAll(keys -> keys.stream()
  .anyMatch(k -> k.startsWith("prefix:")));

// Clear all
cache.getDelegate().clear();
```

### 5. Monitor Cache Hit Ratio

```java
// Với Ehcache statistics
Statistics statistics = cache.getDelegate().unwrap(Statistics.class);

System.out.println("Cache hits: " + statistics.getCacheHits());
System.out.println("Cache misses: " + statistics.getCacheMisses());
System.out.println("Hit ratio: " + statistics.getHitRatio());

// Với Micrometer
CacheMetrics.of(cacheContext)
  .bindTo(meterRegistry);
```

### 6. Memory Considerations

```java
// Ehcache - giới hạn memory
javax.cache.configuration.CacheConfiguration<String, Object> config = 
  new MutableConfiguration<String, Object>()
    .setResourceConstraints(
      new ResourceConstraints()
        .setHeapMemoryAllocation(
          HeapResourceConfigurationBuilder
            .withResourceUnit(ResourceUnit.MEBIBYTES, 100)
            .build()))
    .setExpiryPolicyFactory(ExpiryPolicyFactoryBuilder.noExpiry());

// Caffeine - giới hạn size
Caffeine.newBuilder()
  .maximumSize(10_000)
  .maximumWeight(100_000)
  .weigher((key, value) -> estimateSize(value))
  .build();
```

---

## Cache Eviction Policies

### TTL-based

```java
// Ehcache
ExpiryPolicyFactoryBuilder.noExpiry();
ExpiryPolicyFactoryBuilder.toExpiryPolicy(
  Duration.ofMinutes(10),  // access
  Duration.ofMinutes(5),   // update
  Duration.ofHours(1)       // create
);
```

### LRU/LFU/FIFO

```java
// Caffeine eviction
Caffeine.newBuilder()
  .maximumSize(10_000)
  .build();

// Ehcache
new MutableConfiguration<>()
  .setResourceConstraints(
    new ResourceConstraints()
      .setHeapMemoryAllocation(
        HeapResourceConfigurationBuilder
          .withResourceUnit(ResourceUnit.MEBIBYTES, 100)
          .build()));
```

---

## Tóm Tắt

| Khái niệm | Mô tả |
|-----------|-------|
| **Cache** | Abstraction cho JCache |
| **JCache** | JSR-107 cache standard |
| **Cache Hit** | Key found in cache |
| **Cache Miss** | Key not found |
| **TTL** | Time to live |
| **Read-through** | Load from backend on miss |
| **Write-through** | Write to backend on update |

---

## Liên Kết

- [Phần 1: Giới thiệu](../00-gioi-thieu.md)
- [Phần 2: Circuit Breaker](../01-circuit-breaker.md)
- [Phần 3: Retry](../02-retry.md)
- [Phần 4: Rate Limiter](../03-rate-limiter.md)
- [Phần 5: Bulkhead](../04-bulkhead.md)
- [Phần 6: TimeLimiter](../05-timelimiter.md)
- [Phần 8: Spring Boot Integration](../07-spring-boot.md)
