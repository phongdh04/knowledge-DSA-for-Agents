# Tài Liệu Resilience4j - Phần 3: Retry

## Mục Lục
1. [Retry Là Gì? (Giải Thích Đơn Giản)](#retry-là-gì-giải-thích-đơn-giản)
2. [Tại Sao Cần Retry?](#tại-sao-cần-retry)
3. [Retry Hoạt Động Như Thế Nào?](#retry-hoạt-động-như-thế-nào)
4. [Các Chiến Lược Backoff](#các-chiến-lược-backoff)
5. [Tạo RetryRegistry](#tạo-retryregistry)
6. [Cấu Hình Chi Tiết](#cấu-hình-chi-tiết)
7. [Interval Functions Chi Tiết](#interval-functions-chi-tiết)
8. [Decorate Functional Interface](#decorate-functional-interface)
9. [Xử Lý Events Chi Tiết](#xử-lý-events-chi-tiết)
10. [Các Ví Dụ Thực Tế Chi Tiết](#các-ví-dụ-thực-tế-chi-tiết)
11. [Kết Hợp Với Các Decorators Khác](#kết-hợp-với-các-decorators-khác)
12. [Các Lỗi Thường Gặp](#các-lỗi-thường-gặp)
13. [Best Practices Chi Tiết](#best-practices-chi-tiết)

---

## Retry Là Gì? (Giải Thích Đơn Giản)

### 🍜 Tưởng Tượng Như Thế Này

Hãy tưởng tượng bạn đang gọi điện cho một người bạn:

```
┌─────────────────────────────────────────────────────────────────┐
│                     KHÔNG CÓ RETRY                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Bạn gọi ──► Không ai nghe máy ──► Gọi lần 2 ──► FAIL       │
│                         │                                        │
│                         ▼                                        │
│                   Bạn từ bỏ, mất liên lạc                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                     CÓ RETRY                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Lần 1: Bạn gọi ──► Không ai nghe máy ──► Chờ 1 phút        │
│                                                             │    │
│  Lần 2: Bạn gọi ──► Không ai nghe máy ──► Chờ 2 phút        │
│                                                             │    │
│  Lần 3: Bạn gọi ──► Bạn kia nghe máy ──► Nói chuyện ✓      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Định Nghĩa Kỹ Thuật

> **Retry** là pattern cho phép tự động **thử lại** các cuộc gọi thất bại với các chiến lược chờ (backoff) khác nhau.

---

## Tại Sao Cần Retry?

### Các Loại Lỗi Tạm Thời (Transient Errors)

```
┌─────────────────────────────────────────────────────────────────┐
│                    CÁC LOẠI LỖI TẠM THỜI                       │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  1. NETWORK ISSUES (Vấn đề mạng)                                │
├─────────────────────────────────────────────────────────────────┤
│  - Timeout khi mạng chậm                                        │
│  - Connection refused (server đang khởi động)                   │
│  - Packet loss (mất gói tin)                                    │
│  - DNS resolution failure                                       │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  2. SERVICE TEMPORARILY UNAVAILABLE (Service tạm thời nghỉ)    │
├─────────────────────────────────────────────────────────────────┤
│  - 503 Service Unavailable                                      │
│  - 502 Bad Gateway                                             │
│  - 504 Gateway Timeout                                         │
│  - Server đang deploy/restart                                  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  3. RESOURCE CONTENTION (Tranh chấp tài nguyên)               │
├─────────────────────────────────────────────────────────────────┤
│  - 429 Too Many Requests (Rate limiting)                       │
│  - 503 Service Unavailable (server bận)                       │
│  - Database connection pool exhausted                            │
│  - Lock contention                                             │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  4. PARTIAL FAILURES (Thất bại một phần)                       │
├─────────────────────────────────────────────────────────────────┤
│  - Timeout nhưng operation đã hoàn thành                       │
│  - Partial write success                                        │
│  - Eventual consistency issues                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Bảng Quyết Định: Retry Hay Không?

```
┌─────────────────────────────────────────────────────────────────┐
│                    RETRY DECISION MATRIX                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Loại Lỗi                    │  Retry?  │  Lý do              │
│  ────────────────────────────┼──────────┼────────────────────  │
│  Timeout                      │    ✓     │  Có thể thành công  │
│  Connection refused           │    ✓     │  Server đang khởi   │
│  503 Service Unavailable     │    ✓     │  Tạm thời bận       │
│  429 Too Many Requests       │    ✓     │  Chờ rồi retry      │
│  500 Internal Server Error   │    ✓     │  Có thể đã fix      │
│  502 Bad Gateway            │    ✓     │  Proxy issue         │
│  504 Gateway Timeout         │    ✓     │  Timeout ngắn       │
│  ────────────────────────────┼──────────┼────────────────────  │
│  400 Bad Request            │    ✗      │  Data lỗi           │
│  401 Unauthorized           │    ✗      │  Cần auth lại       │
│  403 Forbidden              │    ✗      │  Không có quyền    │
│  404 Not Found              │    ✗      │  Resource không có  │
│  409 Conflict               │    ?      │  Tùy trường hợp    │
│  422 Unprocessable Entity   │    ✗      │  Validation lỗi    │
│  500 Bug in code            │    ?      │  Có thể retry      │
│  ────────────────────────────┼──────────┼────────────────────  │
│  OutOfMemoryError          │    ✗      │  Nghiêm trọng      │
│  IllegalArgumentException    │    ✗      │  Bug trong code     │
│  SQLException               │    ?      │  Tùy loại           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Retry Hoạt Động Như Thế Nào?

### Flow Chart Chi Tiết

```
╔═══════════════════════════════════════════════════════════════════════╗
║                          RETRY FLOW DIAGRAM                          ║
╚═══════════════════════════════════════════════════════════════════════╝

                        ┌──────────────────┐
                        │     BẮT ĐẦU       │
                        │  Gọi operation   │
                        └────────┬─────────┘
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │  Attempt #1            │
                    │  Thực thi operation    │
                    └────────────┬───────────┘
                                 │
                    ┌────────────┴────────────┐
                    │                         │
                    ▼                         ▼
           ┌─────────────┐           ┌─────────────┐
           │  SUCCESS    │           │   FAILURE   │
           │    ✓        │           │     ✗      │
           └──────┬──────┘           └──────┬──────┘
                  │                         │
                  ▼                         │
         ┌──────────────────┐              │
         │  Trả về kết quả  │              │
         │    ✓ THÀNH CÔNG   │              │
         └──────────────────┘              │
                                          ▼
                            ┌────────────────────────────┐
                            │  Attempt < maxAttempts?    │
                            └─────────────┬──────────────┘
                                          │
                         ┌────────────────┴────────────────┐
                         │                                 │
                         ▼                                 ▼
               ┌─────────────────┐             ┌─────────────────┐
               │      YES         │             │       NO         │
               │  (Còn retries)  │             │ (Hết retries)  │
               └────────┬────────┘             └────────┬────────┘
                        │                                 │
                        ▼                                 ▼
              ┌──────────────────┐            ┌──────────────────┐
              │  Chờ backoff     │            │  throw exception  │
              │  (Interval)       │            │  hoặc            │
              └────────┬──────────┘            │  fallback        │
                       │                      └──────────────────┘
                       │
                       ▼
             ┌────────────────────────┐
             │  Attempt #2, #3...    │
             │  (Tăng attempt count) │
             └────────────┬───────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │   Kiểm tra     │
                 │   result/exception│
                 └────────┬────────┘
                          │
              ┌───────────┴───────────┐
              │                       │
              ▼                       ▼
     ┌─────────────┐          ┌─────────────┐
     │   SUCCESS   │          │    FAIL     │
     │     ✓       │          │      ✗      │
     └──────┬──────┘          └──────┬──────┘
            │                         │
            ▼                         │
    ┌──────────────┐                 │
    │ Trả về kết  │                 │
    │ quả thành   │                 │
    │ công        │                 │
    └──────────────┘                 │
                                    ▼
                          (Quay lại kiểm tra
                           attempt < maxAttempts?)
```

### Timeline Minh Họa

```
TIME AXIS:  0s ─────────────────────────────────────────────────►

┌─────────────────────────────────────────────────────────────────┐
│                     VỚI maxAttempts = 3, waitDuration = 1s       │
└─────────────────────────────────────────────────────────────────┘

│ Attempt 1          │ Wait 1s │ Attempt 2       │ Wait 1s │ Attempt 3 │
├────────────────────┼─────────┼─────────────────┼─────────┼───────────┤
│                    │         │                 │         │           │
│ ✗ FAIL             │    ⏱    │ ✗ FAIL          │    ⏱    │ ✓ SUCCESS  │
│ (Timeout)          │  1 sec  │ (Connection)    │  1 sec  │ (OK!)     │
│                    │         │                 │         │           │
└────────────────────┴─────────┴─────────────────┴─────────┴───────────┘

Total time: ~2 seconds (bao gồm 2 lần retry)


┌─────────────────────────────────────────────────────────────────┐
│              VỚI EXPONENTIAL BACKOFF (multiplier = 2)          │
└─────────────────────────────────────────────────────────────────┘

│ Attempt 1    │ Wait 0.5s │ Attempt 2      │ Wait 1s │ Attempt 3       │ Wait 2s │ Attempt 4 │
├──────────────┼────────────┼────────────────┼─────────┼─────────────────┼─────────┼───────────┤
│              │            │                 │         │                   │         │           │
│ ✗ FAIL       │    ⏱       │ ✗ FAIL          │    ⏱    │ ✗ FAIL            │    ⏱    │ ✓ SUCCESS  │
│              │   0.5s    │                 │   1s    │                   │   2s    │           │
└──────────────┴────────────┴─────────────────┴─────────┴─────────────────┴─────────┴───────────┘

Total time: ~3.5 seconds
Wait times: 0.5s → 1s → 2s → ...
```

---

## Các Chiến Lược Backoff

### 1. Fixed Interval (Khoảng chờ cố định)

```
┌─────────────────────────────────────────────────────────────────┐
│                    FIXED INTERVAL                                │
│                                                                 │
│  Cấu hình: waitDuration = 1 giây                              │
│                                                                 │
│  Timeline:                                                      │
│  ├────┤├────┤├────┤├────┤├────┤                             │
│  0s   1s   2s   3s   4s   5s                                   │
│  │    │    │    │    │    │                                    │
│  └────┴────┴────┴────┴────                                        │
│  Attempts: 1    2    3    4    5                                │
│                                                                 │
│  PROS: ✓ Đơn giản                                              │
│  CONS: ✗ Có thể gây "Thundering Herd" khi nhiều clients       │
│         cùng retry cùng lúc                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2. Linear Backoff (Tăng tuyến tính)

```
┌─────────────────────────────────────────────────────────────────┐
│                    LINEAR BACKOFF                                │
│                                                                 │
│  Cấu hình: waitDuration = 1s, multiplier = 1                   │
│                                                                 │
│  Timeline:                                                      │
│  ├─────┤├─────┤├─────┤├─────┤├─────┤                           │
│  0s    1s    2s    3s    4s    5s                              │
│  │     │     │     │     │     │                                │
│  └─────┴─────┴─────┴─────┴─────�                                  │
│  Attempts: 1    2    3    4    5                               │
│  Wait:     1s   1s   1s   1s   1s  ← Cố định                  │
│                                                                 │
│  NOTE: Linear = Fixed trong trường hợp này                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3. Exponential Backoff (Tăng theo số mũ) ⭐ PHỔ BIẾN NHẤT

```
┌─────────────────────────────────────────────────────────────────┐
│                    EXPONENTIAL BACKOFF                            │
│                                                                 │
│  Cấu hình: initialInterval = 500ms, multiplier = 2             │
│                                                                 │
│  Timeline:                                                      │
│  ├──────┤├────────┤├──────────┤├──────────┤├──────────┤        │
│  0s    0.5s   1.5s     3.5s     7.5s     15.5s                │
│  │      │      │        │        │        │                    │
│  └──────┴──────┴────────┴────────┴────────┘                    │
│  Attempts: 1    2      3        4        5                     │
│  Wait:     -    0.5s   1s       2s       4s                   │
│                                                                 │
│  Công thức: wait = initialInterval * (multiplier ^ attempt)     │
│                                                                 │
│  │ Attempt │ Wait (ms) │ Cumulative (ms) │                       │
│  ├─────────┼───────────┼─────────────────┤                       │
│  │    1    │     -     │        0        │                       │
│  │    2    │   500     │      500        │                       │
│  │    3    │  1000     │     1500        │                       │
│  │    4    │  2000     │     3500        │                       │
│  │    5    │  4000     │     7500        │                       │
│                                                                 │
│  PROS: ✓ Giảm thundering herd                                   │
│        ✓ Cho backend thời gian phục hồi                         │
│  CONS: ✗ Có thể chậm cho user                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4. Exponential Backoff Với Jitter (Ngẫu nhiên) ⭐ KHUYẾN NGHỊ

```
┌─────────────────────────────────────────────────────────────────┐
│              EXPONENTIAL BACKOFF VỚI JITTER                       │
│                                                                 │
│  Cấu hình: initialInterval = 500ms, multiplier = 2, jitter    │
│                                                                 │
│  Timeline:                                                      │
│  ├──────┤├───────┤├─────────┤├──────────┤├───────────┤        │
│  0s     0.3s    1.2s     2.8s     6.5s      13.0s               │
│  │      │       │        │        │         │                   │
│  └──────┴───────┴────────┴────────┴──────────┘                   │
│  Attempts: 1    2      3        4        5                      │
│  Wait:     -    0.3s   0.9s     1.6s     6.5s  ← NGẪU NHIÊN   │
│            │    ±25%    ±25%     ±25%     ±25%                  │
│                                                                 │
│  Công thức: wait = random(0.75, 1.25) * baseWait               │
│                                                                 │
│  │ Attempt │ Base Wait │ Random Factor │ Actual Wait │          │
│  ├──────────┼───────────┼───────────────┼─────────────┤          │
│  │    1     │     -     │       -       │      -      │          │
│  │    2     │   500ms   │   0.75-1.25   │  375-625ms │          │
│  │    3     │  1000ms   │   0.75-1.25   │ 750-1250ms │          │
│  │    4     │  2000ms   │   0.75-1.25   │1500-2500ms │          │
│                                                                 │
│  PROS: ✓ Tốt nhất để tránh thundering herd                     │
│        ✓ Stochastic - các clients retry ở các thời điểm khác   │
│  CONS: ✗ Khó predict khi nào sẽ retry thành công             │
│                                                                 │
│  ⭐ KHUYẾN NGHỊ SỬ DỤNG CHO PRODUCTION!                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tạo RetryRegistry

### RetryRegistry Là Gì?

```
┌─────────────────────────────────────────────────────────────────┐
│                        RETRY REGISTRY                             │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  RetryRegistry                                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  "paymentService" ──► Retry #1                          │  │
│  │                         - Max Attempts: 5               │  │
│  │                         - Wait Duration: 1s              │  │
│  │                         - Retry Count: 2                 │  │
│  │                                                           │  │
│  │  "userService" ─────► Retry #2                          │  │
│  │                         - Max Attempts: 3                 │  │
│  │                         - Wait Duration: 500ms            │  │
│  │                         - Retry Count: 0                  │  │
│  │                                                           │  │
│  │  "notificationService" ──► Retry #3                     │  │
│  │                         - Max Attempts: 2                 │  │
│  │                         - Wait Duration: 2s               │  │
│  │                         - Retry Count: 1                  │  │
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

RetryRegistry registry = RetryRegistry.ofDefaults();

// Cấu hình mặc định:
// - maxAttempts: 3
// - waitDuration: 500ms
// - intervalFunction: fixed interval


// ═══════════════════════════════════════════════════════════════
// CÁCH 2: VỚI CẤU HÌNH GLOBAL
// ═══════════════════════════════════════════════════════════════

RetryConfig defaultConfig = RetryConfig.custom()
    .maxAttempts(3)
    .waitDuration(Duration.ofMillis(500))
    .retryExceptions(IOException.class, TimeoutException.class)
    .build();

RetryRegistry registry = RetryRegistry.of(defaultConfig);


// ═══════════════════════════════════════════════════════════════
// CÁCH 3: VỚI EVENT CONSUMER
// ═══════════════════════════════════════════════════════════════

RetryRegistry registry = RetryRegistry.custom()
    .withRetryConfig(RetryConfig.ofDefaults())
    .addRegistryEventConsumer(new RetryEventConsumer() {
        @Override
        public void onEntryAddedEvent(EntryAddedEvent<Retry> event) {
            Retry retry = event.getAddedEntry();
            System.out.println("✅ Retry added: " + retry.getName());
        }

        @Override
        public void onEntryRemovedEvent(EntryRemovedEvent<Retry> event) {
            Retry retry = event.getRemovedEntry();
            System.out.println("🗑️ Retry removed: " + retry.getName());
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
| `maxAttempts` | 3 | int | **Số lần thử tối đa** (bao gồm lần đầu). VD: 3 = 1 lần đầu + 2 lần retry |
| `waitDuration` | 500ms | Duration | **Thời gian chờ cố định** giữa các lần retry |
| `intervalFunction` | fixed | Function | **Function tính thời gian chờ** (có thể custom) |
| `intervalBiFunction` | - | BiFunction | **Function nâng cao** tính based on attempt + result/exception |
| `retryOnResultPredicate` | `result -> false` | Predicate | **Custom logic** để quyết định retry dựa trên result |
| `retryExceptionPredicate` | `throwable -> true` | Predicate | **Custom logic** để quyết định retry dựa trên exception |
| `retryExceptions` | [] | List<Class> | **Danh sách exceptions** sẽ được retry |
| `ignoreExceptions` | [] | List<Class> | **Exceptions bị bỏ qua** - không retry |
| `failAfterMaxAttempts` | false | boolean | **Có throw exception** khi hết retries không? |

### Ví Dụ Cấu Hình Theo Use Case

#### 1. Cho External API (HTTP)

```java
// Cấu hình cho external API - conservative
RetryConfig externalApiConfig = RetryConfig.custom()
    .maxAttempts(5)                              // Thử 5 lần
    .waitDuration(Duration.ofSeconds(2))      // Chờ 2s
    .intervalFunction(IntervalFunction.ofExponentialBackoff(
        IntervalFunction.DEFAULT_INITIAL_INTERVAL,  // 500ms
        2.0                                       // multiplier
    ))
    .retryExceptions(
        IOException.class,                       // Network errors
        SocketTimeoutException.class,             // Timeouts
        ConnectException.class                    // Connection issues
    )
    .retryOnResult(response -> {
        // Retry nếu là 5xx hoặc 429
        int status = response.getStatusCode();
        return status >= 500 || status == 429;
    })
    .ignoreExceptions(
        HttpClientErrorException.BadRequest.class,  // 400
        HttpClientErrorException.Unauthorized.class, // 401
        HttpClientErrorException.Forbidden.class     // 403
    )
    .failAfterMaxAttempts(true)                   // Throw khi hết retries
    .build();
```

#### 2. Cho Database

```java
// Cấu hình cho database - nghiêm ngặt hơn
RetryConfig databaseConfig = RetryConfig.custom()
    .maxAttempts(3)                              // Ít retries hơn
    .waitDuration(Duration.ofMillis(100))       // Chờ ngắn
    .intervalFunction(IntervalFunction.ofExponentialBackoff(100, 2.0))
    .retryExceptions(
        TransientDataAccessException.class,      // Transient DB errors
        TransientDataAccessResourceException.class,
        CannotAcquireLockException.class,        // Lock contention
        DeadlockLoserDataAccessException.class,  // Deadlock
        DataAccessResourceFailureException.class // Connection lost
    )
    .ignoreExceptions(
        DataIntegrityViolationException.class,    // Data lỗi - không retry
        DataRetrievalFailureException.class,    // Not found
        IncorrectResultSizeDataAccessException.class
    )
    .build();
```

#### 3. Cho Message Queue

```java
// Cấu hình cho message processing
RetryConfig messageConfig = RetryConfig.custom()
    .maxAttempts(10)                            // Nhiều retries vì message quan trọng
    .waitDuration(Duration.ofSeconds(30))       // Chờ lâu
    .intervalFunction(IntervalFunction.ofExponentialBackoff(
        Duration.ofSeconds(1).toMillis(),       // Bắt đầu 1s
        2.0                                       // Nhân đôi
    ))
    .retryExceptions(
        MessageProcessingException.class,
        MessageAckException.class,
        SerializationException.class
    )
    .failAfterMaxAttempts(false)                // Không throw, để handler quyết định
    .build();
```

#### 4. Cho File Operations

```java
// Cấu hình cho file I/O
RetryConfig fileConfig = RetryConfig.custom()
    .maxAttempts(3)
    .waitDuration(Duration.ofMillis(200))
    .intervalFunction(IntervalFunction.ofRandomized())
    .retryExceptions(
        IOException.class,
        FileNotFoundException.class
    )
    .build();
```

---

## Interval Functions Chi Tiết

### Các Loại IntervalFunction

#### 1. Fixed Interval (Mặc định)

```java
// Thời gian chờ cố định
IntervalFunction fixed = IntervalFunction.of(Duration.ofSeconds(2));

// Result:
// Attempt 1: immediate
// Attempt 2: wait 2s
// Attempt 3: wait 2s
// Attempt 4: wait 2s
```

#### 2. Exponential Backoff

```java
// Exponential backoff với jitter ngẫu nhiên
IntervalFunction exponential = IntervalFunction
    .ofExponentialBackoff(
        Duration.ofMillis(500),  // Initial interval
        2.0                       // Multiplier
    );

// Result:
// Attempt 1: immediate
// Attempt 2: wait 500ms * 2^0 = 500ms (có thể ±25%)
// Attempt 3: wait 500ms * 2^1 = 1000ms (có thể ±25%)
// Attempt 4: wait 500ms * 2^2 = 2000ms (có thể ±25%)
```

#### 3. Randomized (Ngẫu nhiên)

```java
// Thêm yếu tố ngẫu nhiên để tránh thundering herd
IntervalFunction random = IntervalFunction.ofRandomized();

// Base interval * (0.5 to 1.5)
// Ví dụ: base = 1s
// Attempt 2: 500ms - 1500ms
// Attempt 3: 500ms - 1500ms
```

#### 4. Combined: Exponential + Random

```java
// Kết hợp cả hai - ⭐ KHUYẾN NGHỊ CHO PRODUCTION
IntervalFunction combined = IntervalFunction
    .ofExponentialBackoff(Duration.ofMillis(500), 2.0)
    .withRandomized(true);

// Result với random factor ±25%:
// Attempt 1: immediate
// Attempt 2: 375ms - 625ms (500 * 0.75 - 500 * 1.25)
// Attempt 3: 750ms - 1250ms (1000 * 0.75 - 1000 * 1.25)
// Attempt 4: 1500ms - 2500ms (2000 * 0.75 - 2000 * 1.25)
```

#### 5. Custom Interval BiFunction (Nâng cao)

```java
// Tính interval dựa trên attempt và result/exception
RetryConfig config = RetryConfig.custom()
    .maxAttempts(5)
    .intervalBiFunction((attempt, either) -> {
        // Dựa trên attempt number
        if (attempt <= 2) {
            return Duration.ofMillis(100);  // Nhanh cho 2 lần đầu
        } else if (attempt <= 4) {
            return Duration.ofSeconds(1);   // Chậm hơn cho 2 lần giữa
        } else {
            return Duration.ofSeconds(10);  // Rất chậm cho lần cuối
        }
    })
    .build();


// Với result/exception context
IntervalBiFunction advanced = (attempt, either) -> {
    return either.fold(
        // Left = Exception
        exception -> {
            if (exception instanceof TimeoutException) {
                return Duration.ofMillis(100);  // Nhanh cho timeout
            } else if (exception instanceof IOException) {
                return Duration.ofSeconds(1);    // Chậm hơn cho IO
            }
            return Duration.ofSeconds(5);      // Mặc định
        },
        // Right = Result
        result -> {
            if (result.isFailure()) {
                return Duration.ofMillis(500);  // Retry nhanh cho failure
            }
            return Duration.ZERO;               // Không retry cho success
        }
    );
};
```

---

## Decorate Functional Interface

### Decorator Pattern Với Retry

```
┌─────────────────────────────────────────────────────────────────┐
│                    RETRY DECORATOR PATTERN                       │
└─────────────────────────────────────────────────────────────────┘

                    ┌─────────────────┐
                    │      User       │
                    └────────┬────────┘
                             │
                             │ call()
                             ▼
                    ┌─────────────────┐
                    │     Retry       │ ◄── Decorator
                    │ ┌─────────────┐ │
                    │ │  attempt=1  │ │
                    │ │  attempt=2  │ │
                    │ │  attempt=3  │ │
                    │ └─────────────┘ │
                    └────────┬────────┘
                             │
                             │ call()
                             ▼
                    ┌─────────────────┐
                    │    Service       │
                    └────────┬────────┘
                             │
            ┌─────────────────┼─────────────────┐
            │                 │                 │
            ▼                 ▼                 ▼
       Success!           Fail!              Fail!
       Return result   Wait + Retry 1     Wait + Retry 2
                                        (Retry 3...) or Fail
```

### Các Loại Functional Interface

```java
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 1. SUPPLIER - Trả về giá trị, không nhận tham số
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Supplier<String> supplier = () -> "Hello";

// Decorate
Supplier<String> retryableSupplier = Retry
    .decorateSupplier(retry, supplier);

// Thực thi
String result = retryableSupplier.get();


// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 2. CALLABLE - Giống Supplier nhưng có thể throw exception
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Callable<String> callable = () -> {
    if (Math.random() > 0.7) {
        throw new IOException("Connection failed");
    }
    return "Success";
};

// Decorate
Callable<String> retryableCallable = Retry
    .decorateCallable(retry, callable);


// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 3. RUNNABLE - Không trả về giá trị
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Runnable runnable = () -> {
    System.out.println("Executing task...");
    sendEmail();
};

// Decorate
Runnable retryableRunnable = Retry
    .decorateRunnable(retry, runnable);


// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 4. CONSUMER - Nhận tham số, không trả về
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Consumer<String> consumer = (message) -> {
    System.out.println("Processing: " + message);
    sendNotification(message);
};

// Decorate
Consumer<String> retryableConsumer = Retry
    .decorateConsumer(retry, consumer);


// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 5. FUNCTION - Nhận tham số, trả về giá trị
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Function<String, String> function = (input) -> {
    return externalService.process(input);
};

// Decorate
Function<String, String> retryableFunction = Retry
    .decorateFunction(retry, function);
```

### Sử Dụng Với Try Monad

```java
// ═══════════════════════════════════════════════════════════════
// VÍ DỤ CƠ BẢN VỚI TRY MONAD
// ═══════════════════════════════════════════════════════════════

// Tạo Retry
Retry retry = Retry.ofDefaults("myService");

// Tạo operation có thể fail
Supplier<String> operation = () -> {
    if (Math.random() < 0.5) {
        throw new IOException("Connection failed");
    }
    return "Operation successful!";
};

// Decorate với Retry
CheckedFunction0<String> decorated = Retry
    .decorateCheckedSupplier(retry, operation);

// Thực thi với Try
Try<String> result = Try.of(decorated)
    .recover(throwable -> {
        // Xử lý khi tất cả retries thất bại
        if (throwable instanceof MaxRetriesExceededException) {
            return "Max retries exceeded - using fallback";
        }
        return "Error: " + throwable.getMessage();
    });

// Kiểm tra
if (result.isSuccess()) {
    System.out.println("Result: " + result.get());
}


// ═══════════════════════════════════════════════════════════════
// VÍ DỤ VỚI MAPPING VÀ TRANSFORMATION
// ═══════════════════════════════════════════════════════════════

Supplier<User> fetchUser = () -> userService.getUser(id);

Supplier<User> decorated = Retry
    .decorateSupplier(retry, fetchUser);

User user = Try.of(decorated)
    .map(user -> {
        // Transform user data
        user.setName(user.getName().toUpperCase());
        return user;
    })
    .recover(e -> User.defaultUser())
    .get();
```

---

## Xử Lý Events Chi Tiết

### Event System Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    RETRY EVENT SYSTEM                             │
└─────────────────────────────────────────────────────────────────┘

                    ┌─────────────────┐
                    │     Retry       │
                    └────────┬────────┘
                             │
                    ┌────────┴────────┐
                    │                 │
                    ▼                 ▼
            ┌───────────┐     ┌───────────┐
            │  Success  │     │   Error   │
            │   Event   │     │   Event   │
            └───────────┘     └─────┬─────┘
                                   │
                       ┌───────────┴───────────┐
                       │                       │
                       ▼                       ▼
               ┌─────────────┐       ┌─────────────┐
               │   Retry     │       │   Error     │
               │   Event    │       │   Event     │
               └──────┬──────┘       └──────┬──────┘
                      │                       │
                      │              ┌─────────┴─────────┐
                      │              │                 │
                      ▼              ▼                 ▼
              ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
              │   Log to    │ │   Update   │ │   Alert    │
              │   Metrics   │ │   Dashboard │ │   if High  │
              └─────────────┘ └─────────────┘ └─────────────┘
```

### Các Loại Events Chi Tiết

```java
// ═══════════════════════════════════════════════════════════════
// 1. RETRY EVENT - Khi retry được thực hiện
// ═══════════════════════════════════════════════════════════════

retry.getEventPublisher()
    .onRetry(event -> {
        // Thông tin trong event:
        String name = event.getName();                        // Tên retry
        int attempt = event.getNumberOfRetryAttempts();       // Số lần retry (1, 2, 3...)
        Duration waitInterval = event.getWaitInterval();      // Thời gian chờ
        Throwable throwable = event.getLastThrowable();        // Exception
        Instant createTime = event.getCreationTime();         // Thời điểm

        // Log
        logger.warn("🔄 Retry #{} for {} after {}ms. Error: {}",
            attempt,
            name,
            waitInterval.toMillis(),
            throwable.getMessage());

        // Metrics
        metricsService.recordRetry(name, attempt);
    });


// ═══════════════════════════════════════════════════════════════
// 2. SUCCESS EVENT - Khi thành công sau retries
// ═══════════════════════════════════════════════════════════════

retry.getEventPublisher()
    .onSuccess(event -> {
        String name = event.getName();
        int totalAttempts = event.getNumberOfRetryAttempts();  // Bao gồm lần đầu
        Duration totalDuration = event.getElapsedDuration();    // Tổng thời gian

        logger.info("✅ {} succeeded after {} attempt(s) in {}ms",
            name,
            totalAttempts,
            totalDuration.toMillis());

        // Metrics
        metricsService.recordSuccess(name, totalAttempts);
    });


// ═══════════════════════════════════════════════════════════════
// 3. ERROR EVENT - Khi tất cả retries thất bại
// ═══════════════════════════════════════════════════════════════

retry.getEventPublisher()
    .onError(event -> {
        String name = event.getName();
        int totalAttempts = event.getNumberOfRetryAttempts();
        Throwable throwable = event.getLastThrowable();

        logger.error("❌ {} failed after {} attempts. Last error: {}",
            name,
            totalAttempts,
            throwable.getMessage(),
            throwable);

        // Alert
        alertService.sendAlert(
            "Retry Failed",
            name + " failed after " + totalAttempts + " attempts"
        );
    });


// ═══════════════════════════════════════════════════════════════
// 4. IGNORED ERROR EVENT - Khi exception bị ignore
// ═══════════════════════════════════════════════════════════════

retry.getEventPublisher()
    .onIgnoredError(event -> {
        logger.debug("⚠️ {}: Ignored error: {}",
            event.getName(),
            event.getLastThrowable().getMessage());
    });


// ═══════════════════════════════════════════════════════════════
// 5. RETRY EVENT (tổng hợp) - Bắt tất cả retry events
// ═══════════════════════════════════════════════════════════════

retry.getEventPublisher()
    .onRetryEvent(event -> {
        RetryEventType type = event.getEventType();

        switch (type) {
            case SUCCESS:
                logger.info("📗 {}: Success", event.getName());
                break;
            case ERROR:
                logger.error("📕 {}: Error", event.getName());
                break;
            case RETRY:
                logger.warn("📙 {}: Retrying...", event.getName());
                break;
            case IGNORED_ERROR:
                logger.debug("📘 {}: Ignored", event.getName());
                break;
        }
    });
```

### Sử Dụng CircularEventConsumer

```java
// Tạo buffer để lưu events
CircularEventConsumer<RetryEvent> buffer =
    new CircularEventConsumer<>(100);

retry.getEventPublisher().onRetryEvent(buffer);

// Lấy các events
List<RetryEvent> events = buffer.getBufferedEvents();

// Phân tích
long totalRetries = events.stream()
    .filter(e -> e.getEventType() == RetryEventType.RETRY)
    .count();

long totalErrors = events.stream()
    .filter(e -> e.getEventType() == RetryEventType.ERROR)
    .count();

double retryRate = (double) totalRetries / events.size();
```

---

## Các Ví Dụ Thực Tế Chi Tiết

### Ví Dụ 1: REST API Call Với Retry

```java
// ═══════════════════════════════════════════════════════════════
// REST API VỚI RETRY - VÍ DỤ HOÀN CHỈNH
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class RetryableRestClient {

    private final RestTemplate restTemplate;
    private final Retry retry;

    public RetryableRestClient() {
        this.restTemplate = new RestTemplate();

        // Cấu hình Retry
        RetryConfig config = RetryConfig.custom()
            .maxAttempts(3)
            .waitDuration(Duration.ofSeconds(1))
            .intervalFunction(IntervalFunction
                .ofExponentialBackoff(500, 2.0)
                .withRandomized(true))

            // Retry với các exceptions
            .retryExceptions(
                ResourceAccessException.class,      // Connection issues
                SocketTimeoutException.class,       // Timeout
                ConnectTimeoutException.class,      // Connection timeout
                HttpServerErrorException.class      // 5xx errors
            )

            // Retry với certain HTTP status
            .retryOnResult(response -> {
                int status = ((ResponseEntity<?>) response)
                    .getStatusCodeValue();
                return status == 503 ||  // Service Unavailable
                       status == 502 ||  // Bad Gateway
                       status == 504 ||  // Gateway Timeout
                       status == 429;    // Too Many Requests
            })

            // Không retry với these
            .ignoreExceptions(
                HttpClientErrorException.BadRequest.class,    // 400
                HttpClientErrorException.Unauthorized.class,   // 401
                HttpClientErrorException.Forbidden.class,      // 403
                HttpClientErrorException.NotFound.class       // 404
            )

            .failAfterMaxAttempts(true)
            .build();

        this.retry = Retry.of("restClient", config);

        // Đăng ký events
        setupEventListeners();
    }

    private void setupEventListeners() {
        retry.getEventPublisher()
            .onRetry(event -> {
                log.warn("Retrying call #{} after error: {}",
                    event.getNumberOfRetryAttempts(),
                    event.getLastThrowable().getMessage());
            });

        retry.getEventPublisher()
            .onSuccess(event -> {
                log.info("Call succeeded after {} attempts",
                    event.getNumberOfRetryAttempts());
            });

        retry.getEventPublisher()
            .onError(event -> {
                log.error("All retries exhausted after {} attempts",
                    event.getNumberOfRetryAttempts());
            });
    }

    // ═══════════════════════════════════════════════════════════
    // CÁC PHƯƠNG THỨC GỌI API
    // ═══════════════════════════════════════════════════════════

    public <T> Optional<T> get(String url, Class<T> responseType) {
        Supplier<ResponseEntity<T>> operation = () ->
            restTemplate.getForEntity(url, responseType);

        CheckedSupplier<ResponseEntity<T>> decorated = Retry
            .decorateCheckedSupplier(retry, operation);

        return Try.of(decorated)
            .map(response -> {
                if (response.getStatusCode().is2xxSuccessful()) {
                    return Optional.ofNullable(response.getBody());
                }
                return Optional.<T>empty();
            })
            .recover(e -> {
                log.error("Failed to fetch from {}", url, e);
                return Optional.<T>empty();
            })
            .get();
    }

    public <T, R> Optional<R> post(String url, T request,
                                    Class<R> responseType) {
        Supplier<ResponseEntity<R>> operation = () ->
            restTemplate.postForEntity(url, request, responseType);

        CheckedSupplier<ResponseEntity<R>> decorated = Retry
            .decorateCheckedSupplier(retry, operation);

        return Try.of(decorated)
            .map(response -> {
                if (response.getStatusCode().is2xxSuccessful()) {
                    return Optional.ofNullable(response.getBody());
                }
                return Optional.<R>empty();
            })
            .recover(e -> {
                log.error("Failed to POST to {}", url, e);
                return Optional.<R>empty();
            })
            .get();
    }

    public <T> boolean put(String url, T request) {
        Runnable operation = () ->
            restTemplate.put(url, request);

        CheckedRunnable decorated = Retry
            .decorateCheckedRunnable(retry, operation);

        return Try.run(decorated)
            .isSuccess();
    }

    public boolean delete(String url) {
        Runnable operation = () ->
            restTemplate.delete(url);

        CheckedRunnable decorated = Retry
            .decorateCheckedRunnable(retry, operation);

        return Try.run(decorated)
            .isSuccess();
    }
}
```

### Ví Dụ 2: Database Operations Với Retry

```java
// ═══════════════════════════════════════════════════════════════
// DATABASE VỚI RETRY - XỬ LÝ DEADLOCK VÀ TRANSIENT ERRORS
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class RetryableDatabaseService {

    private final JdbcTemplate jdbcTemplate;
    private final Retry retry;

    public RetryableDatabaseService(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;

        // Cấu hình cho database
        RetryConfig config = RetryConfig.custom()
            .maxAttempts(5)                              // Nhiều retries cho DB
            .waitDuration(Duration.ofMillis(100))        // Chờ ngắn
            .intervalFunction(IntervalFunction
                .ofExponentialBackoff(50, 2.0))          // Bắt đầu 50ms

            // Các exceptions database cần retry
            .retryExceptions(
                TransientDataAccessException.class,
                TransientDataAccessResourceException.class,
                CannotAcquireLockException.class,          // Lock contention
                DeadlockLoserDataAccessException.class,   // Deadlock
                DataAccessResourceFailureException.class,  // Connection lost
                UncategorizedDataAccessException.class,    // Uncategorized
                TransientRowAccessException.class         // Row access issues
            )

            // Không retry các lỗi data
            .ignoreExceptions(
                DataIntegrityViolationException.class,    // Constraint violation
                DataRetrievalFailureException.class,      // Not found
                IncorrectResultSizeDataAccessException.class, // Wrong size
                TypeMismatchDataAccessException.class,    // Type mismatch
                InvalidResultSetAccessException.class      // ResultSet issues
            )

            .failAfterMaxAttempts(false)                   // Không throw
            .build();

        this.retry = Retry.of("database", config);

        // Events
        retry.getEventPublisher()
            .onRetry(event -> {
                log.warn("Database operation retry #{}: {}",
                    event.getNumberOfRetryAttempts(),
                    event.getLastThrowable().getMessage());
            });
    }

    // ═══════════════════════════════════════════════════════════
    // TRANSACTION VỚI RETRY
    // ═══════════════════════════════════════════════════════════

    @Transactional
    public void transferMoney(Long fromAccount, Long toAccount,
                             BigDecimal amount) {
        Runnable operation = () -> {
            // Deduct from source
            jdbcTemplate.update(
                "UPDATE accounts SET balance = balance - ? WHERE id = ?",
                amount, fromAccount);

            // Add to destination
            jdbcTemplate.update(
                "UPDATE accounts SET balance = balance + ? WHERE id = ?",
                amount, toAccount);
        };

        CheckedRunnable decorated = Retry
            .decorateCheckedRunnable(retry, operation);

        Try.run(decorated)
            .onFailure(e -> {
                log.error("Money transfer failed after retries", e);
                throw new TransferException("Transfer failed", e);
            })
            .get();
    }

    // ═══════════════════════════════════════════════════════════
    // QUERY VỚI RETRY
    // ═══════════════════════════════════════════════════════════

    public Optional<User> findUserById(Long id) {
        Supplier<List<User>> operation = () ->
            jdbcTemplate.query(
                "SELECT * FROM users WHERE id = ?",
                (rs, rowNum) -> mapUser(rs),
                id
            );

        CheckedSupplier<List<User>> decorated = Retry
            .decorateCheckedSupplier(retry, operation);

        return Try.of(decorated)
            .map(users -> users.isEmpty() ?
                Optional.empty() : Optional.of(users.get(0)))
            .recover(e -> {
                log.error("Error finding user by id: {}", id, e);
                return Optional.<User>empty();
            })
            .get();
    }

    public List<User> findUsersByRole(String role) {
        Supplier<List<User>> operation = () ->
            jdbcTemplate.query(
                "SELECT * FROM users WHERE role = ?",
                (rs, rowNum) -> mapUser(rs),
                role
            );

        CheckedSupplier<List<User>> decorated = Retry
            .decorateCheckedSupplier(retry, operation);

        return Try.of(decorated)
            .recover(e -> {
                log.error("Error finding users by role: {}", role, e);
                return Collections.emptyList();
            })
            .get();
    }

    // Helper
    private User mapUser(ResultSet rs) throws SQLException {
        return User.builder()
            .id(rs.getLong("id"))
            .name(rs.getString("name"))
            .email(rs.getString("email"))
            .role(rs.getString("role"))
            .build();
    }
}
```

### Ví Dụ 3: Message Processing Với Retry

```java
// ═══════════════════════════════════════════════════════════════
// MESSAGE QUEUE VỚI RETRY - XỬ LÝ KAFKA/RABBITMQ
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class RetryableMessageProcessor {

    private final MessageListenerContainer container;
    private final Retry retry;

    public RetryableMessageProcessor(MessageListenerContainer container) {
        this.container = container;

        // Cấu hình cho message processing
        RetryConfig config = RetryConfig.custom()
            .maxAttempts(10)                             // Nhiều retries vì message quan trọng
            .waitDuration(Duration.ofSeconds(30))       // Chờ lâu
            .intervalFunction(IntervalFunction
                .ofExponentialBackoff(
                    Duration.ofSeconds(1).toMillis(),
                    2.0))

            .retryExceptions(
                MessageProcessingException.class,
                MessageDeserializationException.class,
                ConnectionException.class,
                AmqpException.class                    // AMQP errors
            )

            .failAfterMaxAttempts(false)               // Không throw, để handle riêng
            .build();

        this.retry = Retry.of("messageProcessor", config);

        // Events
        retry.getEventPublisher()
            .onRetry(event -> {
                log.warn("Message processing retry #{}: {}",
                    event.getNumberOfRetryAttempts(),
                    event.getLastThrowable().getMessage());
            });

        retry.getEventPublisher()
            .onError(event -> {
                log.error("Message processing failed after {} attempts",
                    event.getNumberOfRetryAttempts());
                // Gửi đến dead letter queue
            });
    }

    // ═══════════════════════════════════════════════════════════
    // PROCESS MESSAGE VỚI RETRY
    // ═══════════════════════════════════════════════════════════

    @RabbitListener(queues = "order-queue")
    public void processOrderMessage(Message message) {
        Supplier<Boolean> operation = () -> {
            Order order = deserialize(message);
            processOrder(order);
            return true;
        };

        CheckedSupplier<Boolean> decorated = Retry
            .decorateCheckedSupplier(retry, operation);

        Try.of(decorated)
            .onSuccess(v -> {
                log.info("Order processed successfully: {}",
                    message.getId());
                acknowledge(message);
            })
            .onFailure(e -> {
                log.error("Order processing failed", e);
                handleFailure(message, e);
            })
            .get();
    }

    // ═══════════════════════════════════════════════════════════
    // BATCH PROCESSING VỚI RETRY
    // ═══════════════════════════════════════════════════════════

    public BatchResult processBatch(List<Message> messages) {
        Supplier<BatchResult> operation = () -> {
            BatchResult result = new BatchResult();

            for (Message message : messages) {
                try {
                    processSingleMessage(message);
                    result.incrementSuccess();
                } catch (Exception e) {
                    result.incrementFailure();
                    handleFailure(message, e);
                }
            }

            return result;
        };

        CheckedSupplier<BatchResult> decorated = Retry
            .decorateCheckedSupplier(retry, operation);

        return Try.of(decorated)
            .recover(e -> {
                log.error("Batch processing failed", e);
                return BatchResult.failed(messages.size());
            })
            .get();
    }

    // Helpers
    private Order deserialize(Message message) {
        // Deserialize message
        return new Order();
    }

    private void processOrder(Order order) {
        // Process logic
    }

    private void acknowledge(Message message) {
        message.ack();
    }

    private void handleFailure(Message message, Throwable e) {
        // Retry count exceeded
        message.deadLetter(e.getMessage());
    }
}
```

### Ví Dụ 4: Exponential Backoff Với Custom Logic

```java
// ═══════════════════════════════════════════════════════════════
// CUSTOM BACKOFF STRATEGY - ĐỦ CÁC LOẠI
// ═══════════════════════════════════════════════════════════════

@Service
public class CustomBackoffService {

    // ═══════════════════════════════════════════════════════════
    // STRATEGY 1: EXPONENTIAL VỚI CAP (Giới hạn max wait)
    // ═══════════════════════════════════════════════════════════

    public RetryConfig exponentialWithCap() {
        IntervalFunction intervalFn = attempt -> {
            long baseInterval = 500;  // 500ms
            long maxInterval = 5000;  // 5s max
            long multiplier = 2;

            long interval = (long) (baseInterval * Math.pow(multiplier, attempt - 1));
            return Math.min(interval, maxInterval);
        };

        return RetryConfig.custom()
            .maxAttempts(5)
            .intervalFunction(intervalFn)
            .retryExceptions(IOException.class)
            .build();

        // Wait times: 500ms → 1000ms → 2000ms → 4000ms → 5000ms (capped)
    }

    // ═══════════════════════════════════════════════════════════
    // STRATEGY 2: FIBONACCI BACKOFF
    // ═══════════════════════════════════════════════════════════

    public RetryConfig fibonacciBackoff() {
        IntervalFunction intervalFn = attempt -> {
            // Fibonacci: 1, 1, 2, 3, 5, 8, 13, 21, 34, 55...
            long fib = fibonacci(attempt);
            return Duration.ofMillis(fib * 100);
        };

        return RetryConfig.custom()
            .maxAttempts(10)
            .intervalFunction(intervalFn)
            .retryExceptions(IOException.class)
            .build();
    }

    private long fibonacci(int n) {
        if (n <= 1) return 1;
        return fibonacci(n - 1) + fibonacci(n - 2);
    }

    // ═══════════════════════════════════════════════════════════
    // STRATEGY 3: RESPONSIVE WINDOW (Thời gian thực)
    // ═══════════════════════════════════════════════════════════

    public RetryConfig responsiveBackoff() {
        IntervalBiFunction intervalFn = (attempt, either) -> {
            // Dựa trên exception type
            Duration base = either.fold(
                ex -> {
                    if (ex instanceof TimeoutException) {
                        return Duration.ofMillis(100);
                    } else if (ex instanceof ConnectException) {
                        return Duration.ofSeconds(1);
                    } else if (ex instanceof IOException) {
                        return Duration.ofMillis(500);
                    }
                    return Duration.ofSeconds(2);
                },
                result -> Duration.ofMillis(200)
            );

            // Exponential
            long multiplier = (long) Math.pow(2, attempt - 1);
            return Duration.ofMillis(base.toMillis() * multiplier);
        };

        return RetryConfig.custom()
            .maxAttempts(5)
            .intervalBiFunction(intervalFn)
            .retryExceptions(Exception.class)
            .build();
    }

    // ═══════════════════════════════════════════════════════════
    // STRATEGY 4: ADAPTIVE (Tự điều chỉnh)
    // ═══════════════════════════════════════════════════════════

    @Service
    public static class AdaptiveRetryService {
        private final Map<String, List<Long>> retryHistory = new ConcurrentHashMap<>();

        public RetryConfig adaptiveBackoff() {
            IntervalFunction intervalFn = attempt -> {
                // Tính toán dựa trên lịch sử
                // (Đơn giản hóa - trong thực tế cần phức tạp hơn)
                return Duration.ofMillis(500 * (long) Math.pow(2, attempt - 1));
            };

            return RetryConfig.custom()
                .maxAttempts(5)
                .intervalFunction(intervalFn)
                .retryExceptions(IOException.class)
                .build();
        }

        public void recordSuccess(String operation) {
            retryHistory.computeIfAbsent(operation, k -> new ArrayList<>())
                .add(0L);  // 0 retries
        }

        public void recordFailure(String operation, int retries) {
            retryHistory.computeIfAbsent(operation, k -> new ArrayList<>())
                .add((long) retries);
        }
    }
}
```

### Ví Dụ 5: Kết Hợp Nhiều Decorators

```java
// ═══════════════════════════════════════════════════════════════
// FULL STACK: BULKHEAD + RATE LIMITER + CIRCUIT BREAKER + RETRY
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class ResilientServiceCaller {

    private final Bulkhead bulkhead;
    private final RateLimiter rateLimiter;
    private final CircuitBreaker circuitBreaker;
    private final Retry retry;

    public ResilientServiceCaller() {
        // 1. BULKHEAD - Giới hạn concurrency
        BulkheadConfig bulkheadConfig = BulkheadConfig.custom()
            .maxConcurrentCalls(10)
            .maxWaitDuration(Duration.ofMillis(100))
            .build();
        this.bulkhead = Bulkhead.of("service", bulkheadConfig);

        // 2. RATE LIMITER - Giới hạn requests/giây
        RateLimiterConfig rateLimiterConfig = RateLimiterConfig.custom()
            .limitForPeriod(100)
            .limitRefreshPeriod(Duration.ofSeconds(1))
            .timeoutDuration(Duration.ofMillis(500))
            .build();
        this.rateLimiter = RateLimiter.of("service", rateLimiterConfig);

        // 3. CIRCUIT BREAKER - Ngăn cascade failures
        CircuitBreakerConfig circuitConfig = CircuitBreakerConfig.custom()
            .failureRateThreshold(50)
            .waitDurationInOpenState(Duration.ofSeconds(30))
            .slidingWindowSize(100)
            .build();
        this.circuitBreaker = CircuitBreaker.of("service", circuitConfig);

        // 4. RETRY - Thử lại transient failures
        RetryConfig retryConfig = RetryConfig.custom()
            .maxAttempts(3)
            .waitDuration(Duration.ofMillis(500))
            .intervalFunction(IntervalFunction
                .ofExponentialBackoff(500, 2.0)
                .withRandomized(true))
            .retryExceptions(
                IOException.class,
                SocketTimeoutException.class
            )
            .build();
        this.retry = Retry.of("service", retryConfig);
    }

    // ═══════════════════════════════════════════════════════════
    // GỌI SERVICE VỚI TẤT CẢ PROTECTIONS
    // ═══════════════════════════════════════════════════════════

    public String callService(String request) {
        // Tạo operation
        Supplier<String> operation = () -> externalService.call(request);

        // Stack tất cả decorators - THỨ TỰ QUAN TRỌNG!
        Supplier<String> decorated = Decorators.ofSupplier(operation)
            .withBulkhead(bulkhead)                    // 1. Giới hạn concurrency
            .withRateLimiter(rateLimiter)              // 2. Giới hạn rate
            .withCircuitBreaker(circuitBreaker)       // 3. Bảo vệ against failures
            .withRetry(retry)                         // 4. Retry transient errors
            .decorate();

        // Thực thi với fallbacks
        return Try.of(decorated)
            // Fallback khi Bulkhead đầy
            .recover(BulkheadFullException.class, e -> {
                log.warn("Bulkhead full, returning fallback");
                return "bulkhead_fallback";
            })
            // Fallback khi Rate Limiter exceeded
            .recover(RequestNotPermitted.class, e -> {
                log.warn("Rate limit exceeded, returning fallback");
                return "rate_limit_fallback";
            })
            // Fallback khi Circuit Breaker open
            .recover(CallNotPermittedException.class, e -> {
                log.warn("Circuit breaker open, returning fallback");
                return "circuit_open_fallback";
            })
            // Fallback khi Retry exhausted
            .recover(MaxRetriesExceededException.class, e -> {
                log.error("Max retries exceeded");
                return "retry_exhausted_fallback";
            })
            // Fallback chung
            .recover(e -> {
                log.error("Unexpected error", e);
                return "generic_fallback";
            })
            .get();
    }

    // ═══════════════════════════════════════════════════════════
    // CÁC TRƯỜNG HỢP SỬ DỤNG KHÁC NHAU
    // ═══════════════════════════════════════════════════════════

    // Chỉ Retry + Circuit Breaker (đơn giản hơn)
    public String callSimple(String request) {
        Supplier<String> operation = () -> service.call(request);

        return Decorators.ofSupplier(operation)
            .withCircuitBreaker(circuitBreaker)
            .withRetry(retry)
            .decorate()
            .get();
    }

    // Chỉ Retry (không có protections khác)
    public String callWithRetryOnly(String request) {
        Supplier<String> operation = () -> service.call(request);

        return Retry.decorateSupplier(retry, operation).get();
    }

    // Full protection với fallback khác nhau
    public Response callWithDetailedFallback(String request) {
        Supplier<Response> operation = () -> service.call(request);

        Supplier<Response> decorated = Decorators.ofSupplier(operation)
            .withBulkhead(bulkhead)
            .withRateLimiter(rateLimiter)
            .withCircuitBreaker(circuitBreaker)
            .withRetry(retry)
            .decorate();

        return Try.of(decorated)
            .recover(BulkheadFullException.class, e ->
                Response.busy("Service is busy, please try again"))
            .recover(RequestNotPermitted.class, e ->
                Response.rateLimited("Rate limit exceeded"))
            .recover(CallNotPermittedException.class, e ->
                Response.unavailable("Service temporarily unavailable"))
            .recover(MaxRetriesExceededException.class, e ->
                Response.failed("Service failed after retries"))
            .recover(e -> Response.error(e.getMessage()))
            .get();
    }
}
```

### Ví Dụ 6: Retry Với Result Checking

```java
// ═══════════════════════════════════════════════════════════════
// RETRY DỰA TRÊN RESULT - KHÔNG CHỈ EXCEPTION
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class ResultBasedRetryService {

    private final Retry retry;

    public ResultBasedRetryService() {
        // Cấu hình retry dựa trên cả result và exception
        RetryConfig config = RetryConfig.custom()
            .maxAttempts(5)
            .waitDuration(Duration.ofSeconds(1))
            .intervalFunction(IntervalFunction.ofExponentialBackoff(500, 2.0))

            // Retry với certain exceptions
            .retryExceptions(
                IOException.class,
                SocketTimeoutException.class
            )

            // Retry với certain results
            .retryOnResult(result -> {
                if (result instanceof ApiResponse apiResponse) {
                    // Retry nếu status = PENDING
                    if (apiResponse.getStatus() == ApiStatus.PENDING) {
                        return true;
                    }
                    // Retry nếu là 5xx từ external API
                    if (apiResponse.isServerError()) {
                        return true;
                    }
                }
                return false;
            })

            .failAfterMaxAttempts(true)
            .build();

        this.retry = Retry.of("resultBasedRetry", config);
    }

    // ═══════════════════════════════════════════════════════════
    // VÍ DỤ 1: POLLING API
    // ═══════════════════════════════════════════════════════════

    public JobResult pollJobStatus(String jobId) {
        Supplier<JobResult> operation = () -> {
            JobResult result = apiClient.checkJobStatus(jobId);

            // Nếu job đang xử lý, retry
            if (result.getStatus() == JobStatus.PROCESSING) {
                throw new RetryableException("Job still processing");
            }

            return result;
        };

        CheckedSupplier<JobResult> decorated = Retry
            .decorateCheckedSupplier(retry, operation);

        return Try.of(decorated)
            .recover(e -> {
                log.error("Job polling failed for: {}", jobId, e);
                return JobResult.timeout(jobId);
            })
            .get();
    }

    // ═══════════════════════════════════════════════════════════
    // VÍ DỤ 2: EVENTUAL CONSISTENCY
    // ═══════════════════════════════════════════════════════════

    public UserAccount createUserAccount(UserRequest request) {
        Supplier<ApiResponse<UserAccount>> operation = () ->
            apiClient.createAccount(request);

        CheckedSupplier<ApiResponse<UserAccount>> decorated = Retry
            .decorateCheckedSupplier(retry, operation);

        return Try.of(decorated)
            .map(response -> {
                // Retry nếu resource chưa sẵn sàng
                if (response.getStatus() == 201 &&
                    response.getData().getStatus() == AccountStatus.PENDING) {
                    // Throw exception để trigger retry
                    throw new RetryableException("Account pending");
                }
                return response.getData();
            })
            .recover(e -> {
                log.error("Account creation failed", e);
                return null;
            })
            .get();
    }

    // ═══════════════════════════════════════════════════════════
    // VÍ DỤ 3: SEARCH VỚI RETRY ON EMPTY RESULT
    // ═══════════════════════════════════════════════════════════

    public SearchResult searchProducts(String query, int page) {
        RetryConfig searchConfig = RetryConfig.custom()
            .maxAttempts(3)
            .waitDuration(Duration.ofMillis(500))

            // Retry với certain conditions
            .retryOnResult(result -> {
                // Retry nếu kết quả trống (có thể indexing chưa xong)
                if (result.getProducts().isEmpty() &&
                    result.getTotalHits() == 0) {
                    return true;
                }
                // Retry nếu search service đang bận
                if (result.getStatus() == SearchStatus.SLOW) {
                    return true;
                }
                return false;
            })

            .retryExceptions(IOException.class)
            .failAfterMaxAttempts(true)
            .build();

        Retry searchRetry = Retry.of("search", searchConfig);

        Supplier<SearchResult> operation = () ->
            searchService.search(query, page);

        CheckedSupplier<SearchResult> decorated = Retry
            .decorateCheckedSupplier(searchRetry, operation);

        return Try.of(decorated)
            .recover(e -> SearchResult.empty())
            .get();
    }
}
```

### Ví Dụ 7: Testing Retry

```java
// ═══════════════════════════════════════════════════════════════
// UNIT TESTS CHO RETRY
// ═══════════════════════════════════════════════════════════════

@ExtendWith(MockitoExtension.class)
class RetryServiceTest {

    @Mock
    private ExternalService externalService;

    private Retry retry;
    private RetryService service;

    @BeforeEach
    void setUp() {
        RetryConfig config = RetryConfig.custom()
            .maxAttempts(3)
            .waitDuration(Duration.ofMillis(100))
            .retryExceptions(RuntimeException.class)
            .build();

        retry = Retry.of("testRetry", config);
        service = new RetryService(externalService, retry);
    }

    // ═══════════════════════════════════════════════════════════
    // TEST 1: SUCCESS ON FIRST ATTEMPT
    // ═══════════════════════════════════════════════════════════

    @Test
    void shouldReturnResultOnFirstSuccess() {
        // Given
        when(externalService.call()).thenReturn("success");

        // When
        String result = service.call();

        // Then
        assertEquals("success", result);
        verify(externalService, times(1)).call();
    }

    // ═══════════════════════════════════════════════════════════
    // TEST 2: RETRY ON FAILURE - SUCCESS ON SECOND ATTEMPT
    // ═══════════════════════════════════════════════════════════

    @Test
    void shouldRetryOnFailureAndSucceed() {
        // Given
        when(externalService.call())
            .thenThrow(new RuntimeException("Error 1"))
            .thenReturn("success");

        // When
        String result = service.call();

        // Then
        assertEquals("success", result);
        verify(externalService, times(2)).call();
    }

    // ═══════════════════════════════════════════════════════════
    // TEST 3: RETRY EXHAUSTED - THROW MAX RETRIES EXCEPTION
    // ═══════════════════════════════════════════════════════════

    @Test
    void shouldThrowAfterMaxRetries() {
        // Given
        when(externalService.call())
            .thenThrow(new RuntimeException("Error 1"))
            .thenThrow(new RuntimeException("Error 2"))
            .thenThrow(new RuntimeException("Error 3"));

        // When/Then
        assertThrows(MaxRetriesExceededException.class, () -> service.call());

        // Verify called 3 times
        verify(externalService, times(3)).call();
    }

    // ═══════════════════════════════════════════════════════════
    // TEST 4: NOT RETRY ON IGNORED EXCEPTION
    // ═══════════════════════════════════════════════════════════

    @Test
    void shouldNotRetryOnIgnoredException() {
        // Given
        RetryConfig config = RetryConfig.custom()
            .maxAttempts(3)
            .retryExceptions(RuntimeException.class)
            .ignoreExceptions(IllegalArgumentException.class)
            .build();

        Retry customRetry = Retry.of("customRetry", config);

        when(externalService.call())
            .thenThrow(new IllegalArgumentException("Bad argument"));

        // When/Then
        assertThrows(IllegalArgumentException.class,
            () -> new RetryService(externalService, customRetry).call());

        // Verify called only once (no retry)
        verify(externalService, times(1)).call();
    }

    // ═══════════════════════════════════════════════════════════
    // TEST 5: EVENTS ARE PUBLISHED
    // ═══════════════════════════════════════════════════════════

    @Test
    void shouldPublishRetryEvents() {
        // Given
        AtomicInteger retryCount = new AtomicInteger(0);
        retry.getEventPublisher().onRetry(event -> {
            retryCount.incrementAndGet();
        });

        when(externalService.call())
            .thenThrow(new RuntimeException("Error 1"))
            .thenReturn("success");

        // When
        service.call();

        // Then
        assertEquals(1, retryCount.get());
    }

    // ═══════════════════════════════════════════════════════════
    // TEST 6: EXPONENTIAL BACKOFF TIMING
    // ═══════════════════════════════════════════════════════════

    @Test
    void shouldWaitExponentialTimeBetweenRetries() {
        // Given
        RetryConfig config = RetryConfig.custom()
            .maxAttempts(3)
            .waitDuration(Duration.ofMillis(100))
            .intervalFunction(IntervalFunction.ofExponentialBackoff(100, 2.0))
            .retryExceptions(RuntimeException.class)
            .build();

        Retry customRetry = Retry.of("backoffTest", config);

        when(externalService.call())
            .thenThrow(new RuntimeException("Error"))
            .thenReturn("success");

        // When
        long startTime = System.currentTimeMillis();
        new RetryService(externalService, customRetry).call();
        long elapsed = System.currentTimeMillis() - startTime;

        // Then - should wait at least 100ms (base interval)
        assertTrue(elapsed >= 100);
    }
}
```

---

## Kết Hợp Với Các Decorators Khác

### Thứ Tự Decorators Quan Trọng

```
┌─────────────────────────────────────────────────────────────────┐
│              THỨ TỰ DECORATORS - TỪ NGOÀI VÀO TRONG             │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   Request ─► Bulkhead ─► RateLimiter ─► CircuitBreaker ─► Retry │
│                                                                 │
│   1. BULKHEAD (Đầu tiên - outermost)                         │
│      - Giới hạn số lượng concurrent calls                     │
│      - Nếu đầy → reject ngay → không gọi gì cả               │
│                                                                 │
│   2. RATE LIMITER                                              │
│      - Giới hạn số lượng calls/giây                           │
│      - Nếu vượt limit → reject → không gọi gì cả              │
│                                                                 │
│   3. CIRCUIT BREAKER                                           │
│      - Kiểm tra circuit state                                  │
│      - Nếu OPEN → reject → không gọi gì cả                    │
│                                                                 │
│   4. RETRY (Gần nhất - innermost)                             │
│      - Thực hiện call thực sự                                  │
│      - Nếu fail → retry theo cấu hình                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

⚠️ LƯU Ý QUAN TRỌNG: Thứ tự ảnh hưởng đến hiệu suất!

- Nếu Bulkhead đầu → Từ chối sớm, không tốn resource cho các decorators trong
- Nếu Retry đầu → Retry ngay cả khi có thể từ chối ở Rate Limiter
```

### Code Example

```java
Supplier<String> operation = () -> externalService.call();

// ĐÚNG: Thứ tự từ ngoài vào trong
Supplier<String> protected = Decorators.ofSupplier(operation)
    .withBulkhead(bulkhead)           // 1. Kiểm tra concurrency trước
    .withRateLimiter(rateLimiter)   // 2. Kiểm tra rate limit
    .withCircuitBreaker(circuitBreaker) // 3. Kiểm tra circuit
    .withRetry(retry)                 // 4. Thực hiện với retry
    .decorate();
```

---

## Các Lỗi Thường Gặp

### 1. Retry Quá Nhiều Lần

```java
// ❌ SAI: Retry quá nhiều
RetryConfig badConfig = RetryConfig.custom()
    .maxAttempts(100)                    // Quá nhiều!
    .waitDuration(Duration.ofSeconds(1))
    .build();

// ✅ ĐÚNG: Giới hạn hợp lý
RetryConfig goodConfig = RetryConfig.custom()
    .maxAttempts(3)                     // 3-5 là đủ cho hầu hết cases
    .waitDuration(Duration.ofSeconds(1))
    .build();
```

### 2. Không Retry Transient Errors Đúng

```java
// ❌ SAI: Retry tất cả exceptions
.retryExceptions(Exception.class)     // Quá rộng!

// ✅ ĐÚNG: Chỉ retry transient errors
.retryExceptions(
    IOException.class,                 // Network
    SocketTimeoutException.class,       // Timeout
    ServiceUnavailableException.class   // Temporary
)
.ignoreExceptions(
    IllegalArgumentException.class,     // Client error
    AuthenticationException.class      // Auth error
)
```

### 3. Không Có Exponential Backoff

```java
// ❌ SAI: Fixed interval gây thundering herd
.waitDuration(Duration.ofSeconds(1))    // Tất cả clients retry cùng lúc

// ✅ ĐÚNG: Exponential với jitter
.intervalFunction(IntervalFunction
    .ofExponentialBackoff(500, 2.0)
    .withRandomized(true))
```

### 4. Retry Operations Không Idempotent

```java
// ❌ SAI: Retry operation không idempotent
.retryExceptions(IOException.class)
// operation = POST /createOrder
// Retry → Có thể tạo 3 orders!

// ✅ ĐÚNG: Chỉ retry idempotent operations
.retryExceptions(IOException.class)
// operation = GET /order/{id} hoặc DELETE /order/{id}
```

### 5. Không Có Fallback

```java
// ❌ SAI: Không handle khi retry exhausted
String result = Retry.decorateSupplier(retry, operation).get();

// ✅ ĐÚNG: Luôn có fallback
String result = Try.of(() ->
        Retry.decorateSupplier(retry, operation).get())
    .recover(e -> "fallback_value")
    .get();
```

---

## Best Practices Chi Tiết

### 1. Chọn maxAttempts Theo Use Case

```
┌─────────────────────────────────────────────────────────────────┐
│                    MAX ATTEMPTS GUIDELINES                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Use Case                    │  maxAttempts │  Notes              │
│  ───────────────────────────┼───────────────┼─────────────────  │
│  REST API (External)        │    3-5       │  Backend có thể    │
│                             │               │  đang restart       │
│  Database                   │    3-5        │  Transient locks    │
│  Message Queue              │    5-10       │  Message quan trọng │
│  File I/O                   │    2-3        │  Thường là perm    │
│  DNS Lookup                │    3          │  DNS có thể cache   │
│  Payment Gateway           │    1-2        │  Không retry tài    │
│                             │               │  chính              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2. Chọn Wait Duration

```
┌─────────────────────────────────────────────────────────────────┐
│                    WAIT DURATION GUIDELINES                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Backend Type          │  Initial Wait │  Max Wait              │
│  ──────────────────────┼───────────────┼───────────────        │
│  In-memory service     │    10-50ms   │    500ms               │
│  Local network        │    50-200ms   │    2s                  │
│  External API          │    500-1s    │    10-30s              │
│  Database              │    20-100ms   │    1s                  │
│  Message Queue         │    1-5s      │    30-60s             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3. Luôn Dùng Exponential Backoff

```java
// ⭐ KHUYẾN NGHỊ: Exponential với jitter
.intervalFunction(IntervalFunction
    .ofExponentialBackoff(500, 2.0)
    .withRandomized(true))

// Công thức:
// wait = baseInterval * (multiplier ^ attempt) * random(0.5, 1.5)
```

### 4. Monitoring Retry Metrics

```java
retry.getEventPublisher()
    .onRetry(event -> {
        // Log metrics
        metricsService.record("retry.attempts",
            Map.of(
                "service", event.getName(),
                "attempt", String.valueOf(event.getNumberOfRetryAttempts())
            ));
    });

retry.getEventPublisher()
    .onError(event -> {
        // Alert
        alertService.send("Retry Failed",
            event.getName() + " failed after " +
            event.getNumberOfRetryAttempts() + " attempts");
    });
```

### 5. Checklist Trước Khi Deploy

- [ ] Chọn maxAttempts phù hợp với use case
- [ ] Sử dụng exponential backoff với jitter
- [ ] Cấu hình đúng retryExceptions và ignoreExceptions
- [ ] Đảm bảo operation là idempotent
- [ ] Có fallback khi retry exhausted
- [ ] Monitor retry metrics và alerts
- [ ] Test với các trường hợp fail
- [ ] Test với thundering herd scenarios

---

## Tóm Tắt

### Các Khái Niệm Quan Trọng

| Khái niệm | Mô tả |
|-----------|--------|
| **Retry** | Tự động thử lại cuộc gọi thất bại |
| **maxAttempts** | Số lần thử tối đa (bao gồm lần đầu) |
| **waitDuration** | Thời gian chờ giữa các retries |
| **Backoff** | Chiến lược tính thời gian chờ |
| **Exponential Backoff** | Thời gian chờ tăng theo số mũ |
| **Jitter** | Yếu tố ngẫu nhiên để tránh thundering herd |
| **Transient Error** | Lỗi tạm thời, có thể thử lại |

### So Sánh Backoff Strategies

| Strategy | Pros | Cons | Use Case |
|----------|------|------|----------|
| Fixed | Đơn giản | Thundering herd | Test, internal |
| Linear | Predictable | Không adaptive | Rarely used |
| Exponential | Adaptive | Có thể chậm | **Phổ biến** |
| Exponential + Jitter | Adaptive + spread | Không predict | **Production** ⭐ |

### Thứ Tự Decorators

```
Request → Bulkhead → RateLimiter → CircuitBreaker → Retry → Service
              ↓            ↓            ↓              ↓
         Concurrency    Rate limit    Failures      Retry
```

---

## Liên Kết

- [Phần 1: Giới thiệu](../00-gioi-thieu.md)
- [Phần 2: Circuit Breaker](../01-circuit-breaker.md)
- [Phần 4: Rate Limiter](../03-rate-limiter.md)
- [Phần 5: Bulkhead](../04-bulkhead.md)
- [Phần 6: TimeLimiter](../05-timelimiter.md)
- [Phần 7: Cache](../06-cache.md)
