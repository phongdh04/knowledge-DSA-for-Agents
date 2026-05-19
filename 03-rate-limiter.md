# Tài Liệu Resilience4j - Phần 4: Rate Limiter

## Mục Lục
1. [Rate Limiter Là Gì?](#rate-limiter-là-gì)
2. [Tại Sao Cần Rate Limiter?](#tại-sao-cần-rate-limiter)
3. [Các Loại Rate Limiting](#các-loại-rate-limiting)
4. [Cơ Chế Bên Trong Chi Tiết](#cơ-chế-bên-trong-chi-tiết)
5. [Tạo RateLimiterRegistry](#tạo-ratelimiterregistry)
6. [Cấu Hình Chi Tiết](#cấu-hình-chi-tiết)
7. [Decorate Functional Interface](#decorate-functional-interface)
8. [Thay Đổi Cấu Hình Runtime](#thay-đổi-cấu-hình-runtime)
9. [Xử Lý Events Chi Tiết](#xử-lý-events-chi-tiết)
10. [Implementations Chi Tiết](#implementations-chi-tiết)
11. [Các Ví Dụ Thực Tế Chi Tiết](#các-ví-dụ-thực-tế-chi-tiết)
12. [Các Lỗi Thường Gặp](#các-lỗi-thường-gặp)
13. [Best Practices Chi Tiết](#best-practices-chi-tiết)

---

## Rate Limiter Là Gì?

### 🍜 Tưởng Tượng Như Thế Này

Hãy tưởng tượng bạn đang vào siêu thị:

```
┌─────────────────────────────────────────────────────────────────┐
│                     KHÔNG CÓ RATE LIMITER                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  🚪🚪🚪🚪🚪🚪🚪🚪🚪🚪🚪🚪🚪🚪🚪🚪🚪🚪🚪🚪  │
│  ════════════════════════════════════════════════════           │
│  ═════        SẢNH SIÊU THỊ         ═════                     │
│  ════════════════════════════════════════════════════           │
│                                                                 │
│  Mọi người cùng vào một lúc...                               │
│  → Quá đông, không ai mua được gì                            │
│  → Nhân viên quá tải                                           │
│  → Siêu thị phải đóng cửa                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                     CÓ RATE LIMITER                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  🚪  ──►  ⏱️  ──►  🚪  ──►  ⏱️  ──►  🚪                    │
│  (permit)       (wait)       (permit)       (wait)             │
│                                                                 │
│  ════════════════════════════════════════════════════           │
│  ═════        SẢNH SIÊU THỊ         ═════                     │
│  ════════════════════════════════════════════════════           │
│                                                                 │
│  Mỗi lúc chỉ một số người được vào...                        │
│  → Mọi người mua được hàng                                    │
│  → Nhân viên không quá tải                                     │
│  → Siêu thị hoạt động tốt                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Định Nghĩa Kỹ Thuật

> **Rate Limiter** là pattern giới hạn số lượng operations có thể thực hiện trong một khoảng thời gian.

---

## Tại Sao Cần Rate Limiter?

### Các Vấn Đề Không Có Rate Limiter

```
┌─────────────────────────────────────────────────────────────────┐
│                    CÁC VẤN ĐỀ KHÔNG CÓ RATE LIMITER               │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  1. OVERLOAD - QUÁ TẢI                                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  User A ──► Request ──► Service                                  │
│  User B ──► Request ──► Service                                  │
│  User C ──► Request ──► Service                                  │
│  ...                                                             │
│  User Z ──► Request ──► Service                                  │
│                                                                 │
│  → 1000 requests cùng lúc                                        │
│  → Server memory/CPU overload                                    │
│  → Service crash                                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  2. CASCADING FAILURES                                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  User A ──► Request ──► API ──► Database                       │
│  User B ──► Request ──► API ──► Database                       │
│  ...       ──► Request ──► API ──► Database                       │
│                                                                 │
│  → Database overloaded                                           │
│  → Responses slow down                                          │
│  → Timeouts occur                                               │
│  → Clients retry                                                │
│  → Even MORE load                                               │
│  → Database DOWN                                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  3. EXTERNAL API VIOLATION                                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Your App ──► 1000 requests ──► External API                    │
│                                               (limit: 100/s)     │
│  → 429 Too Many Requests                                        │
│  → API key banned                                               │
│  → Service unavailable                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Giải Pháp Với Rate Limiter

```
┌─────────────────────────────────────────────────────────────────┐
│                    CÓ RATE LIMITER                               │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  THÀNH PHẦN                                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Request ─► RATE LIMITER ─► ✓ Permitted ──► Service            │
│                    │                                            │
│                    │ (if limit exceeded)                        │
│                    ▼                                            │
│               ⏱️ Wait / Reject                                  │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Rate Limiter Rules:                                    │   │
│  │  - limitForPeriod: 100                                │   │
│  │  - limitRefreshPeriod: 1 second                      │   │
│  │  - timeoutDuration: 5 seconds                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Các Loại Rate Limiting

### 1. Fixed Window (Cửa sổ cố định)

```
┌─────────────────────────────────────────────────────────────────┐
│                    FIXED WINDOW                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Window size: 1 second                                         │
│  Limit: 100 requests                                           │
│                                                                 │
│  │ Window 1 │ Window 2 │ Window 3 │                         │
│  │  0-1s    │   1-2s   │   2-3s   │                         │
│  ├───────────┼───────────┼───────────┤                         │
│  │  ████ 98 │  ██████  │  ██ 25   │                         │
│  │  requests │  100 req │  requests │                         │
│  └───────────┴───────────┴───────────┘                         │
│                                                                 │
│  PROS: ✓ Đơn giản                                            │
│  CONS: ✗ Có thể exceed limit ở boundary                       │
│         (VD: 100 req cuối window 1 + 100 req đầu window 2)  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2. Sliding Window Log (Cửa sổ trượt với log)

```
┌─────────────────────────────────────────────────────────────────┐
│                    SLIDING WINDOW LOG                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Window: rolling 60 seconds                                     │
│  Limit: 1000 requests                                          │
│                                                                 │
│  Current time: T                                                │
│  Valid requests: T-60s to T                                     │
│                                                                 │
│  ├─────────── invalid ───────────┤├──── valid ────┤            │
│  │                              ││               │            │
│  T-60s                        T-10s         T              │
│                                                                 │
│  PROS: ✓ Chính xác tuyệt đối                                │
│  CONS: ✗ Cần lưu trữ tất cả timestamps                       │
│         ✗ Memory tăng theo số requests                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3. Token Bucket ⭐ (Phổ biến nhất)

```
┌─────────────────────────────────────────────────────────────────┐
│                    TOKEN BUCKET                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Bucket capacity: 100 tokens                                    │
│  Refill rate: 10 tokens/second                                 │
│                                                                 │
│  Initial:    [████████████████████] 100 tokens                  │
│                                                                 │
│  After 1s:   [██████████████████      ] 90 tokens               │
│              └── refilled 10 ──┘                                │
│                                                                 │
│  After 5s:   [                          ] 50 tokens           │
│              └─ refilled 50 total ─┘                           │
│                                                                 │
│  Each request consumes 1 token:                                │
│  Request ──► Need token ──► ✓ Got token ──► Process          │
│                                     │                          │
│                                     ▼                          │
│                              ✗ No token (wait/refill)           │
│                                                                 │
│  PROS: ✓ Cho phép burst                                       │
│         ✓ Memory constant                                       │
│  CONS: ✗ Phức tạp hơn                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4. Leaky Bucket

```
┌─────────────────────────────────────────────────────────────────┐
│                    LEAKY BUCKET                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Bucket drains at: 10 requests/second                          │
│                                                                 │
│  ┌──────────┐     drip      ┌──────────┐                       │
│  │  Queue   │ ──────────► │  Service  │                       │
│  │  (incoming│             │           │                       │
│  │  requests)│             │ 10 req/s  │                       │
│  └──────────┘             └──────────┘                       │
│                                                                 │
│  Requests arrive: ████ ████ ████ ████ ████                │
│                     │                    │                        │
│                     ▼                    ▼                        │
│               Queue fills          Queue overflow → Reject       │
│                                                                 │
│  PROS: ✓ Smooth output rate                                    │
│         ✓ Prevents burst                                        │
│  CONS: ✗ Latency cho requests đợi trong queue                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5. Sliding Window Counter

```
┌─────────────────────────────────────────────────────────────────┐
│                    SLIDING WINDOW COUNTER                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Window size: 60 seconds (divided into 6 buckets of 10s)       │
│  Limit: 100 requests/minute                                     │
│                                                                 │
│  Buckets:  [ 0 ][ 1 ][ 2 ][ 3 ][ 4 ][ 5 ]                     │
│            T-60s                            T                   │
│                                                                 │
│  Count = sum(buckets[1..5]) + weighted count(bucket[0])       │
│        = bucket1 + bucket2 + bucket3 + bucket4 + bucket5       │
│          + (remaining_time/10s) * bucket0                       │
│                                                                 │
│  PROS: ✓ Memory efficient (không lưu timestamps)           │
│         ✓ Chính xác hơn fixed window                          │
│  CONS: ✗ Cần nhiều buckets                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Cơ Chế Bên Trong Chi Tiết

### AtomicRateLimiter Flow

```
╔═══════════════════════════════════════════════════════════════════════╗
║                    ATOMIC RATE LIMITER FLOW                        ║
╚═══════════════════════════════════════════════════════════════════════╝

┌─────────────────────────────────────────────────────────────────┐
│  1. REQUEST ARRIVES                                            │
└─────────────────────────────────────────────────────────────────┘

                    Request
                        │
                        ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. CHECK STATE (AtomicReference)                               │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │  AtomicReference<State>                                  │   │
│  │                                                           │   │
│  │  State {                                                 │   │
│  │    activeCycle: 12345                                   │   │
│  │    activePermissions: 95                                 │   │
│  │    nanosToWait: 0                                        │   │
│  │  }                                                        │   │
│  └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. COMPUTE NEW STATE                                           │
└─────────────────────────────────────────────────────────────────┘

    If currentCycle == activeCycle:
        If activePermissions > 0:
            newPermissions = activePermissions - 1
            return PERMIT
        Else:
            return WAIT(nanosToWait)
    Else (new cycle):
        newPermissions = limitForPeriod
        return PERMIT

                        │
            ┌───────────┴───────────┐
            ▼                       ▼
    ┌───────────────┐       ┌───────────────┐
    │  PERMIT ✓    │       │  WAIT/DENY  │
    └───────┬───────┘       └───────┬───────┘
            │                       │
            ▼                       ▼
    ┌───────────────┐       ┌───────────────┐
    │ Update State │       │ Return to    │
    │ (atomic)    │       │ caller      │
    └───────────────┘       └───────────────┘

                        │
                        ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. WAIT IF NEEDED                                              │
│                                                                 │
│  If PERMIT:                                                    │
│      Execute operation                                          │
│                                                                 │
│  If WAIT:                                                       │
│      Thread.sleep(nanosToWait)                                  │
│      Retry check state                                          │
│                                                                 │
│  If DENY:                                                        │
│      Throw RequestNotPermittedException                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Timeline Minh Họa

```
┌─────────────────────────────────────────────────────────────────┐
│  VÍ DỤ: limitForPeriod = 5, limitRefreshPeriod = 1s             │
└─────────────────────────────────────────────────────────────────┘

Time:     0ms          200ms         400ms         600ms         800ms        1000ms
          │             │             │             │             │             │
          ▼             ▼             ▼             ▼             ▼             ▼
      ┌───────────────────────────────────────────────────────────────────────┐
      │ CYCLE 1 (0-1000ms)              │ CYCLE 2 (1000-2000ms)               │
      ├───────────────────────────────┼───────────────────────────────────────┤
      │ Permits: 5 4 3 2 1 0 0 0 0 0 │ Permits: 5 4 3 2 1 0             │
      │           ↑     ↑     ↑           │           ↑     ↑                 │
      │           │     │     │           │           │     │                 │
      │        Req1 Req2 Req3 Req4 Req5 │        Req1 Req2               │
      │        (perm) (perm) (wait) (deny)│        (perm) (perm)             │
      └───────────────────────────────────────────────────────────────────────┘

Legend:
- R1, R2, ... = Requests
- Permits shown = remaining permissions in current cycle
```

---

## Tạo RateLimiterRegistry

### Registry Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        RATE LIMITER REGISTRY                     │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  RateLimiterRegistry                                              │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  "paymentApi" ──► RateLimiter #1                     │  │
│  │                        - limitForPeriod: 100            │  │
│  │                        - limitRefreshPeriod: 1s        │  │
│  │                        - availablePermissions: 45     │  │
│  │                                                           │  │
│  │  "userApi" ──────► RateLimiter #2                     │  │
│  │                        - limitForPeriod: 50             │  │
│  │                        - limitRefreshPeriod: 1s        │  │
│  │                        - availablePermissions: 12       │  │
│  │                                                           │  │
│  │  "analyticsApi" ─► RateLimiter #3                     │  │
│  │                        - limitForPeriod: 1000           │  │
│  │                        - limitRefreshPeriod: 1m         │  │
│  │                        - availablePermissions: 450       │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                         │                                       │
│                         │ ConcurrentHashMap (thread-safe)       │
│                         ▼                                       │
└─────────────────────────────────────────────────────────────────┘
```

### Các Cách Tạo Registry

```java
// ═══════════════════════════════════════════════════════════════
// CÁCH 1: MẶC ĐỊNH
// ═══════════════════════════════════════════════════════════════

RateLimiterRegistry registry = RateLimiterRegistry.ofDefaults();

// Cấu hình mặc định:
// - timeoutDuration: 5 seconds
// - limitRefreshPeriod: 500 nanoseconds
// - limitForPeriod: 50


// ═══════════════════════════════════════════════════════════════
// CÁCH 2: VỚI CẤU HÌNH GLOBAL
// ═══════════════════════════════════════════════════════════════

RateLimiterConfig defaultConfig = RateLimiterConfig.custom()
    .limitRefreshPeriod(Duration.ofSeconds(1))   // Refresh mỗi 1s
    .limitForPeriod(100)                         // 100 requests/giây
    .timeoutDuration(Duration.ofSeconds(5))      // Chờ tối đa 5s
    .build();

RateLimiterRegistry registry = RateLimiterRegistry.of(defaultConfig);


// ═══════════════════════════════════════════════════════════════
// CÁCH 3: VỚI EVENT LISTENERS
// ═══════════════════════════════════════════════════════════════

RateLimiterRegistry registry = RateLimiterRegistry.custom()
    .withRateLimiterConfig(RateLimiterConfig.ofDefaults())
    .addRegistryEventConsumer(new RegistryEventConsumer<RateLimiter>() {
        @Override
        public void onEntryAddedEvent(EntryAddedEvent<RateLimiter> event) {
            RateLimiter rl = event.getAddedEntry();
            System.out.println("✅ RateLimiter added: " + rl.getName());
        }

        @Override
        public void onEntryRemovedEvent(EntryRemovedEvent<RateLimiter> event) {
            RateLimiter rl = event.getRemovedEntry();
            System.out.println("🗑️ RateLimiter removed: " + rl.getName());
        }
    })
    .withTags(Map.of("environment", "production"))
    .build();
```

---

## Cấu Hình Chi Tiết

### Bảng Tham Số Đầy Đủ

| Tham số | Mặc định | Kiểu | Mô tả chi tiết |
|---------|-----------|------|-----------------|
| `timeoutDuration` | 5s | Duration | **Thời gian chờ** tối đa để lấy permission |
| `limitRefreshPeriod` | 500ns | Duration | **Chu kỳ refresh** permissions |
| `limitForPeriod` | 50 | int | **Số permissions** có sẵn mỗi cycle |

### Ví Dụ Cấu Hình Theo Use Case

#### 1. External API (100 req/s)

```java
// Cấu hình cho external API - theo spec của API đó
RateLimiterConfig externalApiConfig = RateLimiterConfig.custom()
    .limitRefreshPeriod(Duration.ofSeconds(1))   // Refresh mỗi giây
    .limitForPeriod(100)                        // 100 requests/giây
    .timeoutDuration(Duration.ofSeconds(5))      // Chờ tối đa 5s
    .build();
```

#### 2. Internal Service (1000 req/s)

```java
// Cấu hình cho internal service - thoải mái hơn
RateLimiterConfig internalConfig = RateLimiterConfig.custom()
    .limitRefreshPeriod(Duration.ofMillis(100))  // Refresh mỗi 100ms
    .limitForPeriod(100)                        // 100 requests/100ms = 1000/s
    .timeoutDuration(Duration.ofSeconds(10))     // Chờ lâu hơn
    .build();
```

#### 3. Expensive Operation (10 req/s)

```java
// Cấu hình cho operation tốn kém
RateLimiterConfig expensiveConfig = RateLimiterConfig.custom()
    .limitRefreshPeriod(Duration.ofSeconds(1))   // Refresh mỗi giây
    .limitForPeriod(10)                        // 10 requests/giây
    .timeoutDuration(Duration.ofSeconds(30))    // Chờ lâu nếu cần
    .build();
```

#### 4. User-Based Limiting (5 req/user/s)

```java
// Mỗi user có RateLimiter riêng
public class UserRateLimiterService {

    private final RateLimiterRegistry registry;

    public UserRateLimiterService() {
        RateLimiterConfig userConfig = RateLimiterConfig.custom()
            .limitRefreshPeriod(Duration.ofSeconds(1))
            .limitForPeriod(5)                     // 5 requests/giây/user
            .timeoutDuration(Duration.ofSeconds(10))
            .build();

        this.registry = RateLimiterRegistry.of(userConfig);
    }

    public <T> T executeForUser(String userId, Supplier<T> operation) {
        RateLimiter rateLimiter = registry.ratelimiter("user-" + userId);

        Supplier<T> decorated = Decorators.ofSupplier(operation)
            .withRateLimiter(rateLimiter)
            .decorate();

        return Try.of(decorated)
            .recover(RequestNotPermitted.class, e ->
                handleRateLimitExceeded(userId))
            .get();
    }

    private <T> T handleRateLimitExceeded(String userId) {
        // Xử lý khi user bị rate limit
        throw new RateLimitExceededException("User " + userId + " exceeded rate limit");
    }
}
```

---

## Decorate Functional Interface

### Decorator Pattern Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    RATE LIMITER DECORATOR                          │
└─────────────────────────────────────────────────────────────────┘

                    ┌─────────────────┐
                    │      User       │
                    └────────┬────────┘
                             │
                             │ call()
                             ▼
                    ┌─────────────────┐
                    │   RateLimiter   │ ◄── Decorator
                    │                 │
                    │ ┌─────────────┐ │
                    │ │ Check:     │ │
                    │ │ Permission │ │
                    │ │ Available? │ │
                    │ └─────────────┘ │
                    └────────┬────────┘
                             │
              ┌───────────────┼───────────────┐
              │               │               │
              ▼               ▼               ▼
        ┌───────────┐  ┌───────────┐  ┌───────────┐
        │  PERMIT   │  │   WAIT    │  │   DENY    │
        │    ✓       │  │    ⏱️     │  │    ✗       │
        └─────┬─────┘  └─────┬─────┘  └─────┬─────┘
              │              │              │
              ▼              ▼              ▼
        ┌───────────┐  ┌───────────┐  ┌───────────┐
        │ Execute    │  │ Sleep +   │  │ Exception │
        │ operation  │  │ Execute   │  │ (Request  │
        │            │  │ operation │  │  Not      │
        └───────────┘  └───────────┘  │ Permitted)│
                                       └───────────┘
```

### Các Loại Functional Interface

```java
// ═══════════════════════════════════════════════════════════════
// 1. SUPPLIER - Trả về giá trị
// ═══════════════════════════════════════════════════════════════

RateLimiter rateLimiter = RateLimiter.ofDefaults("api");

Supplier<String> limitedSupplier = RateLimiter
    .decorateSupplier(rateLimiter, () -> externalService.call());

String result = limitedSupplier.get();


// ═══════════════════════════════════════════════════════════════
// 2. CALLABLE - Giống Supplier nhưng throw exception
// ═══════════════════════════════════════════════════════════════

Callable<String> limitedCallable = RateLimiter
    .decorateCallable(rateLimiter, () -> externalService.call());


// ═══════════════════════════════════════════════════════════════
// 3. RUNNABLE - Không trả về
// ═══════════════════════════════════════════════════════════════

Runnable limitedRunnable = RateLimiter
    .decorateRunnable(rateLimiter, () -> {
        // operation
    });


// ═══════════════════════════════════════════════════════════════
// 4. CONSUMER - Nhận tham số
// ═══════════════════════════════════════════════════════════════

Consumer<String> limitedConsumer = RateLimiter
    .decorateConsumer(rateLimiter, (input) -> {
        // operation with input
    });


// ═══════════════════════════════════════════════════════════════
// 5. FUNCTION - Nhận tham số, trả về giá trị
// ═══════════════════════════════════════════════════════════════

Function<String, Result> limitedFunction = RateLimiter
    .decorateFunction(rateLimiter, (input) -> {
        return externalService.process(input);
    });
```

### Sử Dụng Với Try Monad

```java
// ═══════════════════════════════════════════════════════════════
// VÍ DỤ CƠ BẢN
// ═══════════════════════════════════════════════════════════════

Supplier<String> operation = () -> externalService.call();

Supplier<String> limited = RateLimiter
    .decorateSupplier(rateLimiter, operation);

// Thực thi với fallback
String result = Try.of(limited)
    .recover(RequestNotPermitted.class, e -> {
        // Rate limit exceeded
        logger.warn("Rate limit exceeded");
        return "rate_limited_fallback";
    })
    .get();


// ═══════════════════════════════════════════════════════════════
// VÍ DỤ VỚI RETRY
// ═══════════════════════════════════════════════════════════════

Supplier<String> operation = () -> externalService.call();

Supplier<String> protected = Decorators.ofSupplier(operation)
    .withRateLimiter(rateLimiter)              // 1. Rate limit
    .withRetry(retry)                          // 2. Retry
    .decorate();

String result = Try.of(protected)
    .recover(RequestNotPermitted.class, e ->
        "rate_limited_after_retry")
    .recover(MaxRetriesExceededException.class, e ->
        "max_retries_exceeded")
    .get();
```

---

## Thay Đổi Cấu Hình Runtime

### Dynamic Configuration

```java
// ═══════════════════════════════════════════════════════════════
// THAY ĐỔI limitForPeriod
// ═══════════════════════════════════════════════════════════════

RateLimiter rateLimiter = RateLimiter.ofDefaults("api");

// Thay đổi limit cho cycle tiếp theo
rateLimiter.changeLimitForPeriod(200);  // Tăng lên 200
rateLimiter.changeLimitForPeriod(50);   // Giảm xuống 50

// Ví dụ: Tăng limit khi có event đặc biệt
public void onBlackFriday() {
    rateLimiter.changeLimitForPeriod(1000);  // Tăng 10x
}

public void onNormalDay() {
    rateLimiter.changeLimitForPeriod(100);   // Quay về bình thường
}


// ═══════════════════════════════════════════════════════════════
// THAY ĐỔI timeoutDuration
// ═══════════════════════════════════════════════════════════════

rateLimiter.changeTimeoutDuration(Duration.ofSeconds(30));  // Chờ lâu hơn

// Ví dụ: Giảm timeout trong peak hours
public void onPeakHours() {
    rateLimiter.changeTimeoutDuration(Duration.ofMillis(500));  // Nhanh fail hơn
}


// ═══════════════════════════════════════════════════════════════
// LẤY TRẠNG THÁI HIỆN TẠI
// ═══════════════════════════════════════════════════════════════

RateLimiterMetrics metrics = rateLimiter.getMetrics();

System.out.println("Available permissions: " + metrics.getAvailablePermissions());
System.out.println("Name: " + rateLimiter.getName());
System.out.println("Config: " + rateLimiter.getRateLimiterConfig());
```

---

## Xử Lý Events Chi Tiết

### Event Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    RATE LIMITER EVENT FLOW                       │
└─────────────────────────────────────────────────────────────────┘

                    ┌─────────────────┐
                    │   RateLimiter   │
                    └────────┬────────┘
                             │
                    ┌────────┴────────┐
                    │                 │
                    ▼                 ▼
            ┌───────────┐     ┌───────────┐
            │ SUCCESS   │     │ FAILURE   │
            │ EVENT    │     │ EVENT    │
            └─────┬─────┘     └─────┬─────┘
                  │                 │
                  ▼                 ▼
         ┌─────────────┐   ┌─────────────┐
         │ Log success │   │   Log warn  │
         │ Update      │   │   Alert    │
         │ metrics     │   │   Metrics  │
         └─────────────┘   └─────────────┘
```

### Các Loại Events

```java
// ═══════════════════════════════════════════════════════════════
// 1. SUCCESS EVENT - Khi lấy được permission
// ═══════════════════════════════════════════════════════════════

rateLimiter.getEventPublisher()
    .onSuccess(event -> {
        // Thông tin:
        String name = event.getRateLimiterName();
        long availablePerms = event.getAvailablePermissions();
        Duration waitTime = event.getAcquirePermissionDuration();

        logger.debug("✅ {}: permission acquired in {}ms, {} remaining",
            name,
            waitTime.toMillis(),
            availablePerms);

        // Metrics
        metrics.record("ratelimiter.success", name);
    });


// ═══════════════════════════════════════════════════════════════
// 2. FAILURE EVENT - Khi bị từ chối
// ═══════════════════════════════════════════════════════════════

rateLimiter.getEventPublisher()
    .onFailure(event -> {
        String name = event.getRateLimiterName();
        Duration waitTime = event.getWaitThreadDuration();

        logger.warn("❌ {}: permission denied after {}ms wait",
            name,
            waitTime.toMillis());

        // Alert
        alertService.sendRateLimitAlert(name);

        // Metrics
        metrics.record("ratelimiter.denied", name);
    });


// ═══════════════════════════════════════════════════════════════
// 3. ALL EVENTS
// ═══════════════════════════════════════════════════════════════

rateLimiter.getEventPublisher()
    .onEvent(event -> {
        RateLimiterEventType type = event.getEventType();

        switch (type) {
            case SUCCESS:
                handleSuccess(event);
                break;
            case FAILED_ACQUIRE:
                handleFailure(event);
                break;
        }
    });
```

### Sử Dụng Với Reactive Streams

```java
// ═══════════════════════════════════════════════════════════════
// VỚI PROJECT REACTOR
// ═══════════════════════════════════════════════════════════════

ReactorRateLimiter transformer = new ReactorRateLimiter();

transformer.toFlux(rateLimiter.getEventPublisher())
    .filter(event -> event.getEventType() == FAILED_ACQUIRE)
    .subscribe(event -> {
        logger.warn("Rate limit exceeded for: {}", event.getRateLimiterName());
        alertService.notifyRateLimit(event.getRateLimiterName());
    });


// ═══════════════════════════════════════════════════════════════
// VỚI RXJAVA
// ═══════════════════════════════════════════════════════════════

RxJava2RateLimiter rxTransformer = new RxJava2RateLimiter();

rxTransformer.toFlowable(rateLimiter.getEventPublisher())
    .filter(event -> event.getEventType() == FAILED_ACQUIRE)
    .subscribe(event -> {
        // Handle rate limit exceeded
    });
```

---

## Implementations Chi Tiết

### 1. AtomicRateLimiter (Mặc định)

```
┌─────────────────────────────────────────────────────────────────┐
│                    ATOMIC RATE LIMITER                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  AtomicReference<State>                                 │   │
│  │                                                         │   │
│  │  class State implements Supplier<State> {              │   │
│  │    private final long activeCycle;                     │   │
│  │    private final long activePermissions;               │   │
│  │    private final long nanosToWait;                      │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  State transitions: Immutable (tạo new state thay vì mutate)  │
│                                                                 │
│  Operations: Lock-free với CAS (Compare-And-Swap)              │
│                                                                 │
│  │ Step 1: Read current state                                │   │
│  │ Step 2: Compute new state                                  │   │
│  │ Step 3: CAS(currentState, newState)                       │   │
│  │          └─► Nếu thành công → done                        │   │
│  │          └─► Nếu fail → retry từ Step 1                  │   │
│                                                                 │
│  PERFORMANCE: O(1) - không blocking                           │
│  MEMORY: O(1) - chỉ lưu 3 longs                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2. SemaphoreBasedRateLimiter

```
┌─────────────────────────────────────────────────────────────────┐
│                    SEMAPHORE-BASED RATE LIMITER                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Semaphore(limitForPeriod)                             │   │
│  │                                                         │   │
│  │  ┌─────────────────────────────────────────────────┐   │   │
│  │  │  Scheduler (refresh every limitRefreshPeriod) │   │   │
│  │  │                                                 │   │   │
│  │  │  scheduler.scheduleAtFixedRate(() -> {         │   │   │
│  │  │    semaphore.release(limitForPeriod);            │   │   │
│  │  │  }, 0, limitRefreshPeriod, TimeUnit);          │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Operations: acquire() / tryAcquire() với timeout              │
│                                                                 │
│  PERFORMANCE: Phụ thuộc vào Semaphore implementation         │
│  MEMORY: O(n) - queue capacity                                │
│                                                                 │
│  USE CASES:                                                     │
│  - Testing                                                      │
│  - Simple scenarios                                             │
│  - Khi cần queue-based backpressure                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### So Sánh Implementations

| Aspect | AtomicRateLimiter | SemaphoreBasedRateLimiter |
|--------|-------------------|--------------------------|
| **Performance** | O(1), lock-free | Phụ thuộc impl |
| **Memory** | O(1) | O(n) |
| **Precision** | Cao | Thấp đến trung bình |
| **Backpressure** | Immediate reject | Queue-based |
| **Use Case** | Production | Testing/Simple |

---

## Các Ví Dụ Thực Tế Chi Tiết

### Ví Dụ 1: External API Client Với Rate Limiter

```java
// ═══════════════════════════════════════════════════════════════
// RATE LIMITED EXTERNAL API CLIENT
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class RateLimitedApiClient {

    private final RestTemplate restTemplate;
    private final RateLimiter rateLimiter;
    private final CircuitBreaker circuitBreaker;
    private final Retry retry;

    public RateLimitedApiClient() {
        this.restTemplate = new RestTemplate();

        // 1. Rate Limiter - theo spec của API
        RateLimiterConfig rateLimitConfig = RateLimiterConfig.custom()
            .limitRefreshPeriod(Duration.ofSeconds(1))  // Refresh mỗi giây
            .limitForPeriod(100)                         // 100 requests/s
            .timeoutDuration(Duration.ofSeconds(5))      // Chờ tối đa 5s
            .build();
        this.rateLimiter = RateLimiter.of("externalApi", rateLimitConfig);

        // 2. Circuit Breaker
        CircuitBreakerConfig circuitConfig = CircuitBreakerConfig.custom()
            .failureRateThreshold(50)
            .waitDurationInOpenState(Duration.ofSeconds(30))
            .build();
        this.circuitBreaker = CircuitBreaker.of("externalApi", circuitConfig);

        // 3. Retry
        RetryConfig retryConfig = RetryConfig.custom()
            .maxAttempts(3)
            .waitDuration(Duration.ofMillis(500))
            .intervalFunction(IntervalFunction.ofExponentialBackoff(500, 2.0))
            .retryExceptions(IOException.class, TimeoutException.class)
            .build();
        this.retry = Retry.of("externalApi", retryConfig);

        // Events
        setupEventListeners();
    }

    private void setupEventListeners() {
        rateLimiter.getEventPublisher()
            .onSuccess(event -> {
                log.debug("Rate limit OK: {} remaining",
                    event.getAvailablePermissions());
            });

        rateLimiter.getEventPublisher()
            .onFailure(event -> {
                log.warn("Rate limit exceeded for: {}",
                    event.getRateLimiterName());
            });
    }

    // ═══════════════════════════════════════════════════════════
    // CÁC PHƯƠNG THỨC GỌI API
    // ═══════════════════════════════════════════════════════════

    public <T> Optional<T> get(String url, Class<T> responseType) {
        Supplier<ResponseEntity<T>> operation = () ->
            restTemplate.getForEntity(url, responseType);

        Supplier<ResponseEntity<T>> decorated = Decorators.ofSupplier(operation)
            .withRateLimiter(rateLimiter)
            .withCircuitBreaker(circuitBreaker)
            .withRetry(retry)
            .decorate();

        return Try.of(decorated)
            .map(response -> {
                if (response.getStatusCode().is2xxSuccessful()) {
                    return Optional.ofNullable(response.getBody());
                }
                return Optional.<T>empty();
            })
            .recover(RequestNotPermitted.class, e -> {
                // Rate limit exceeded
                log.warn("Rate limit exceeded for: {}", url);
                return Optional.<T>empty();
            })
            .recover(CallNotPermittedException.class, e -> {
                // Circuit open
                log.warn("Circuit breaker open for: {}", url);
                return Optional.<T>empty();
            })
            .get();
    }

    public <T, R> Optional<R> post(String url, T request,
                                    Class<R> responseType) {
        Supplier<ResponseEntity<R>> operation = () ->
            restTemplate.postForEntity(url, request, responseType);

        Supplier<ResponseEntity<R>> decorated = Decorators.ofSupplier(operation)
            .withRateLimiter(rateLimiter)
            .withCircuitBreaker(circuitBreaker)
            .withRetry(retry)
            .decorate();

        return Try.of(decorated)
            .map(response -> {
                if (response.getStatusCode().is2xxSuccessful()) {
                    return Optional.ofNullable(response.getBody());
                }
                return Optional.<R>empty();
            })
            .recover(e -> Optional.<R>empty())
            .get();
    }
}
```

### Ví Dụ 2: Multi-Tenant Rate Limiting

```java
// ═══════════════════════════════════════════════════════════════
// MULTI-TENANT RATE LIMITING
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class MultiTenantRateLimiter {

    // Tier configurations
    private static final Map<String, RateLimiterConfig> TIER_CONFIGS = Map.of(
        "free", RateLimiterConfig.custom()
            .limitRefreshPeriod(Duration.ofSeconds(1))
            .limitForPeriod(10)
            .timeoutDuration(Duration.ofSeconds(5))
            .build(),
        "basic", RateLimiterConfig.custom()
            .limitRefreshPeriod(Duration.ofSeconds(1))
            .limitForPeriod(100)
            .timeoutDuration(Duration.ofSeconds(10))
            .build(),
        "premium", RateLimiterConfig.custom()
            .limitRefreshPeriod(Duration.ofSeconds(1))
            .limitForPeriod(1000)
            .timeoutDuration(Duration.ofSeconds(30))
            .build()
    );

    private final RateLimiterRegistry registry;
    private final Map<String, RateLimiter> tenantLimiters = new ConcurrentHashMap<>();

    public MultiTenantRateLimiter() {
        this.registry = RateLimiterRegistry.ofDefaults();
    }

    public <T> T executeForTenant(String tenantId, String tier,
                                   Supplier<T> operation) {
        // Lấy hoặc tạo RateLimiter cho tenant
        RateLimiter rateLimiter = tenantLimiters.computeIfAbsent(
            tenantId,
            id -> createTenantLimiter(id, tier)
        );

        Supplier<T> decorated = Decorators.ofSupplier(operation)
            .withRateLimiter(rateLimiter)
            .decorate();

        return Try.of(decorated)
            .recover(RequestNotPermitted.class, e -> {
                log.warn("Rate limit exceeded for tenant: {}", tenantId);
                throw new TenantRateLimitExceededException(
                    "Tenant " + tenantId + " exceeded rate limit (tier: " + tier + ")");
            })
            .get();
    }

    private RateLimiter createTenantLimiter(String tenantId, String tier) {
        RateLimiterConfig config = TIER_CONFIGS.getOrDefault(
            tier,
            TIER_CONFIGS.get("free")
        );

        return registry.ratelimiter("tenant-" + tenantId, config);
    }

    // Upgrade/Downgrade tenant tier
    public void updateTier(String tenantId, String newTier) {
        tenantLimiters.remove(tenantId);
        createTenantLimiter(tenantId, newTier);
        log.info("Tenant {} tier updated to {}", tenantId, newTier);
    }

    // Lấy metrics cho monitoring
    public Map<String, RateLimiterMetrics> getAllMetrics() {
        Map<String, RateLimiterMetrics> metrics = new HashMap<>();
        tenantLimiters.forEach((tenantId, limiter) -> {
            metrics.put(tenantId, limiter.getMetrics());
        });
        return metrics;
    }
}
```

### Ví Dụ 3: Adaptive Rate Limiting

```java
// ═══════════════════════════════════════════════════════════════
// ADAPTIVE RATE LIMITING
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class AdaptiveRateLimiter {

    private final RateLimiter rateLimiter;
    private final AtomicInteger currentLimit;

    // Thresholds
    private static final int MIN_LIMIT = 10;
    private static final int MAX_LIMIT = 1000;
    private static final int DECREASE_THRESHOLD = 0.8;  // 80% success rate
    private static final int INCREASE_THRESHOLD = 0.95;   // 95% success rate

    public AdaptiveRateLimiter() {
        this.currentLimit = new AtomicInteger(100);
        this.rateLimiter = RateLimiter.of("adaptive",
            RateLimiterConfig.custom()
                .limitRefreshPeriod(Duration.ofSeconds(1))
                .limitForPeriod(100)
                .timeoutDuration(Duration.ofSeconds(5))
                .build()
        );

        // Monitor và adjust
        scheduleAdjustment();
    }

    private void scheduleAdjustment() {
        Executors.newSingleThreadScheduledExecutor()
            .scheduleAtFixedRate(this::adjustLimit, 10, 10, TimeUnit.SECONDS);
    }

    private void adjustLimit() {
        RateLimiterMetrics metrics = rateLimiter.getMetrics();
        long success = metrics.getNumberOfSuccessfulCalls();
        long failed = metrics.getNumberOfFailedCalls();
        long total = success + failed;

        if (total == 0) return;

        double successRate = (double) success / total;

        int current = currentLimit.get();
        int newLimit;

        if (successRate < DECREASE_THRESHOLD) {
            // Decrease limit
            newLimit = Math.max(MIN_LIMIT, (int) (current * 0.8));
            log.info("Decreasing rate limit: {} -> {}", current, newLimit);
        } else if (successRate > INCREASE_THRESHOLD) {
            // Increase limit
            newLimit = Math.min(MAX_LIMIT, (int) (current * 1.2));
            log.info("Increasing rate limit: {} -> {}", current, newLimit);
        } else {
            return;  // No change
        }

        if (newLimit != current) {
            currentLimit.set(newLimit);
            rateLimiter.changeLimitForPeriod(newLimit);
        }
    }

    public <T> T execute(Supplier<T> operation) {
        Supplier<T> decorated = RateLimiter.decorateSupplier(rateLimiter, operation);
        return Try.of(decorated).recover(e -> null).get();
    }
}
```

### Ví Dụ 4: Rate Limiter Cho Batch Operations

```java
// ═══════════════════════════════════════════════════════════════
// BATCH PROCESSING VỚI RATE LIMITER
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class RateLimitedBatchProcessor {

    private final RateLimiter rateLimiter;

    public RateLimitedBatchProcessor() {
        // Giới hạn batch operations
        this.rateLimiter = RateLimiter.of("batch",
            RateLimiterConfig.custom()
                .limitRefreshPeriod(Duration.ofSeconds(1))
                .limitForPeriod(10)    // 10 batches/giây
                .timeoutDuration(Duration.ofSeconds(60))
                .build()
        );
    }

    public <T> List<BatchResult<T>> processBatch(
            List<T> items,
            Function<T, T> processor) {

        List<BatchResult<T>> results = new ArrayList<>();

        for (T item : items) {
            Supplier<T> operation = () -> processor.apply(item);

            Supplier<T> limited = Decorators.ofSupplier(operation)
                .withRateLimiter(rateLimiter)
                .decorate();

            BatchResult<T> result = Try.of(limited)
                .map(Try::get)
                .onSuccess(v -> log.debug("Processed item successfully"))
                .recover(e -> {
                    log.warn("Failed to process item", e);
                    return null;
                })
                .fold(
                    success -> new BatchResult<>(success, true, null),
                    failure -> new BatchResult<>(null, false, failure)
                );

            results.add(result);
        }

        return results;
    }

    // Parallel batch processing
    public <T> CompletableFuture<List<BatchResult<T>>> processBatchAsync(
            List<T> items,
            Function<T, T> processor,
            int parallelism) {

        return CompletableFuture.supplyAsync(() -> {
            ExecutorService executor = Executors.newFixedThreadPool(parallelism);

            List<CompletableFuture<BatchResult<T>>> futures = items.stream()
                .map(item -> CompletableFuture.supplyAsync(
                    () -> processSingle(item, processor),
                    executor
                ))
                .collect(Collectors.toList());

            return futures.stream()
                .map(CompletableFuture::join)
                .collect(Collectors.toList());
        });
    }

    private <T> BatchResult<T> processSingle(T item, Function<T, T> processor) {
        Supplier<T> operation = () -> processor.apply(item);
        Supplier<T> limited = Decorators.ofSupplier(operation)
            .withRateLimiter(rateLimiter)
            .decorate();

        return Try.of(limited)
            .fold(
                success -> new BatchResult<>(success, true, null),
                failure -> new BatchResult<>(null, false, failure)
            );
    }
}

record BatchResult<T>(T item, boolean success, Throwable error) {}
```

---

## Các Lỗi Thường Gặp

### 1. Timeout Quá Ngắn

```java
// ❌ SAI: Timeout quá ngắn
.timeoutDuration(Duration.ofMillis(1))
// → Thread fail gần như ngay lập tức

// ✅ ĐÚNG: Timeout phù hợp
.timeoutDuration(Duration.ofSeconds(5))
```

### 2. Limit Quá Cao/Thấp

```java
// ❌ SAI: Limit quá cao
.limitForPeriod(100000)  // Có thể overload downstream

// ❌ SAI: Limit quá thấp
.limitForPeriod(1)       // 1 request/s - quá chậm

// ✅ ĐÚNG: Theo spec của downstream
.limitForPeriod(100)     // Theo API limit thực tế
```

### 3. Refresh Period Quá Lớn

```java
// ❌ SAI: Refresh period lớn
.limitRefreshPeriod(Duration.ofSeconds(60))  // Refresh mỗi phút
.limitForPeriod(100)                       // 100 requests/phút = 1.6/s!

// ✅ ĐÚNG: Refresh nhỏ cho precision
.limitRefreshPeriod(Duration.ofMillis(100))  // Refresh 10 lần/giây
.limitForPeriod(10)                         // 10/100ms = 100/s
```

### 4. Không Có Fallback

```java
// ❌ SAI: Không handle rate limit
String result = RateLimiter.decorateSupplier(limiter, operation).get();

// ✅ ĐÚNG: Luôn có fallback
String result = Try.of(() ->
        RateLimiter.decorateSupplier(limiter, operation).get())
    .recover(RequestNotPermitted.class, e -> {
        log.warn("Rate limit exceeded");
        return "rate_limited_fallback";
    })
    .get();
```

### 5. Không Monitor

```java
// ❌ SAI: Không tracking
RateLimiter.ofDefaults("api");

// ✅ ĐÚNG: Luôn monitor
RateLimiter rateLimiter = RateLimiter.of("api", config);
rateLimiter.getEventPublisher()
    .onFailure(event -> {
        alertService.sendAlert("Rate limit exceeded: " + event.getRateLimiterName());
    });
```

---

## Best Practices Chi Tiết

### 1. Chọn Limit Đúng

```
┌─────────────────────────────────────────────────────────────────┐
│                    RATE LIMIT GUIDELINES                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  External API          │  Limit              │  Notes              │
│  ─────────────────────┼────────────────────┼─────────────────   │
│  Public APIs           │  10-100 req/s     │  Theo spec API     │
│  OAuth/Auth APIs       │  5-20 req/s       │  Security sensitive │
│  Search APIs          │  20-50 req/s      │  Expensive         │
│  Data APIs           │  50-200 req/s     │  Varies            │
│  ─────────────────────┼────────────────────┼─────────────────   │
│                                                                 │
│  Internal Services     │  Limit             │  Notes              │
│  ─────────────────────┼────────────────────┼─────────────────   │
│  Database operations  │  100-500 req/s    │  Connection pool   │
│  File operations     │  10-50 req/s      │  I/O bound         │
│  Cache operations   │  1000+ req/s     │  Fast, in-memory   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2. Chọn Refresh Period

```
┌─────────────────────────────────────────────────────────────────┐
│                    REFRESH PERIOD GUIDELINES                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Precision needed?       │  Refresh Period                       │
│  ────────────────────────┼────────────────────                   │
│  High (exact limit)      │  100ms - 1s                        │
│  Medium                  │  1s - 10s                           │
│  Low                     │  10s - 60s                          │
│                                                                 │
│  ⚠️ Càng nhỏ = càng chính xác = càng tốn resources            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3. Monitoring Checklist

```java
// Luôn đăng ký these events:
rateLimiter.getEventPublisher()
    .onSuccess(event -> {
        // Success rate
        metrics.record("ratelimiter.success");
    });

rateLimiter.getEventPublisher()
    .onFailure(event -> {
        // Denied rate
        metrics.record("ratelimiter.denied");

        // Alert
        alertService.send(
            "Rate Limit Alert",
            "Service: " + event.getRateLimiterName() +
            ", Wait time: " + event.getWaitThreadDuration()
        );
    });
```

### 4. Checklist Trước Khi Deploy

- [ ] Đặt limit phù hợp với downstream capacity
- [ ] Đặt refresh period cho precision cần thiết
- [ ] Đặt timeout đủ để handle queuing
- [ ] Monitor success/failure rates
- [ ] Có alert khi failure rate cao
- [ ] Test với load thực tế
- [ ] Document rate limits cho consumers

---

## Tóm Tắt

### Các Khái Niệm Quan Trọng

| Khái niệm | Mô tả |
|-----------|--------|
| **Rate Limiter** | Giới hạn số requests trong thời gian |
| **timeoutDuration** | Thời gian chờ permission |
| **limitRefreshPeriod** | Chu kỳ refresh permissions |
| **limitForPeriod** | Số permissions mỗi cycle |
| **AtomicRateLimiter** | Lock-free, O(1) |
| **SemaphoreBasedRateLimiter** | Queue-based |

### So Sánh Algorithms

| Algorithm | Pros | Cons | Use Case |
|-----------|------|------|----------|
| Fixed Window | Đơn giản | Boundary spikes | Simple limits |
| Token Bucket | Burst-friendly | Phức tạp | **Production** ⭐ |
| Leaky Bucket | Smooth output | Latency | Rate shaping |
| Sliding Window | Chính xác | Memory | Exact limits |

---

## Liên Kết

- [Phần 1: Giới thiệu](../00-gioi-thieu.md)
- [Phần 2: Circuit Breaker](../01-circuit-breaker.md)
- [Phần 3: Retry](../02-retry.md)
- [Phần 5: Bulkhead](../04-bulkhead.md)
- [Phần 6: TimeLimiter](../05-timelimiter.md)
- [Phần 7: Cache](../06-cache.md)
