# Tài Liệu Resilience4j - Phần 6: TimeLimiter

## Mục Lục
1. [TimeLimiter Là Gì?](#timelimiter-là-gì)
2. [Tại Sao Cần TimeLimiter?](#tại-sao-cần-timelimiter)
3. [TimeLimiter Hoạt Động Như Thế Nào?](#timelimiter-hoạt-động-như-thế-nào)
4. [Tạo TimeLimiterRegistry](#tạo-timelimiterregistry)
5. [Cấu Hình Chi Tiết](#cấu-hình-chi-tiết)
6. [Decorate Functional Interface](#decorate-functional-interface)
7. [Xử Lý Timeout Chi Tiết](#xử-lý-timeout-chi-tiết)
8. [Kết Hợp Với Các Decorators Khác](#kết-hợp-với-các-decorators-khác)
9. [Các Ví Dụ Thực Tế Chi Tiết](#các-ví-dụ-thực-tế-chi-tiết)
10. [Các Lỗi Thường Gặp](#các-lỗi-thường-gặp)
11. [Best Practices Chi Tiết](#best-practices-chi-tiết)

---

## TimeLimiter Là Gì?

### 🍜 Tưởng Tượng Như Thế Này

Hãy tưởng tượng bạn đang gọi món ở nhà hàng:

```
┌─────────────────────────────────────────────────────────────────┐
│               KHÔNG CÓ TIMELIMITER - CHỜ MÃI KHÔNG CÓ ĂN         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Bạn: "Cho tôi 1 phần phở"                                    │
│  Nhân viên: "Vâng, đợi một chút..."                           │
│                                                                 │
│  5 phút... 10 phút... 30 phút... 1 tiếng...                  │
│                                                                 │
│  → Bạn vẫn đói, không có gì xảy ra                            │
│  → Bạn có thể đợi mãi mà không có kết quả                    │
│  → Resource bị blocked                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│               CÓ TIMELIMITER - ĂN TRONG THỜI GIAN HỢP LÝ       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Bạn: "Cho tôi 1 phần phở"                                    │
│  Nhân viên: "Vâng, đợi một chút..."                          │
│                                                                 │
│  ⏱️ 5 phút... Phở đến! ✓                                      │
│                                                                 │
│  → Hoặc nếu quá 10 phút không có phở:                         │
│  → "Xin lỗi, bếp đang bận" → Order khác hoặc ra quán khác    │
│  → Không đợi vô hạn                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Định Nghĩa Kỹ Thuật

> **TimeLimiter** là pattern giới hạn thời gian thực thi của các cuộc gọi. Nếu operation mất quá lâu, TimeLimiter sẽ throw `TimeoutException` hoặc cancel `Future`.

---

## Tại Sao Cần TimeLimiter?

### Các Vấn Đề Không Có TimeLimiter

```
┌─────────────────────────────────────────────────────────────────┐
│                    CÁC VẤN ĐỀ KHÔNG CÓ TIMELIMITER                │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  1. THREAD BLOCKING - LUỒNG BỊ CHẶN                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Request ─► Thread A ──► Database (hang!)                       │
│                                    │                             │
│                                    ▼                             │
│                              Thread A đợi...                   │
│                              Thread A đợi...                   │
│                              Thread A đợi...                   │
│                                                                 │
│  → Thread bị block vô hạn                                     │
│  → Thread pool đầy                                            │
│  → Server không thể xử lý request mới                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  2. RESOURCE LEAK - RÒ RỈ TÀI NGUYÊN                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Request ─► Operation ──► DB Connection ──► HOLD               │
│                  │                           │                   │
│                  │                           ▼                   │
│                  │                     Connection không được      │
│                  │                     giải phóng              │
│                  │                                                   │
│                  ▼                                                   │
│            Operation không kết thúc                              │
│                                                                 │
│  → Connection pool exhausted                                     │
│  → Memory leak                                                  │
│  → System down                                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  3. CASCADE FAILURE - THẤT BẠI DÂY CHUYỀN                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Service A ──► slow ──► Service B ──► slow ──► Service C        │
│       │                                    │                     │
│       │                                    ▼                     │
│       │                              Hệ thống đóng băng        │
│       ▼                                                               │
│  Timeout không kiểm soát                                          │
│  → Tất cả services bị ảnh hưởng                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  4. USER EXPERIENCE - NGƯỜI DÙNG CHỜ MÃI                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  User click "Submit" ──► Request sent ──► ...                    │
│                                                  │                │
│                                                  ▼                │
│                                         User đợi mãi mà không    │
│                                         biết có đang xử lý      │
│                                         hay bị lỗi              │
│                                                                 │
│  → User frustrated                                              │
│  → User refresh trang                                           │
│  → Duplicate requests                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Giải Pháp Với TimeLimiter

```
┌─────────────────────────────────────────────────────────────────┐
│                    CÓ TIMELIMITER                                  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  OPERATION VỚI TIMEOUT 5 GIÂY                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Request ─► Operation ──► ⏱️ 5s timeout                        │
│                                    │                             │
│                    ┌───────────────┼───────────────┐             │
│                    │               │               │             │
│                    ▼               ▼               ▼             │
│              ┌───────────┐ ┌───────────┐ ┌───────────┐         │
│              │ Complete │ │ Complete │ │  TIMEOUT  │         │
│              │   < 5s   │ │   < 5s   │ │   > 5s   │         │
│              └─────┬─────┘ └─────┬─────┘ └─────┬─────┘         │
│                    │               │               │             │
│                    ▼               ▼               ▼             │
│              ┌───────────┐ ┌───────────┐ ┌───────────┐         │
│              │  Return   │ │  Return   │ │   Throw   │         │
│              │  Result   │ │  Result   │ │  Timeout  │         │
│              └───────────┘ └───────────┘ └───────────┘         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## TimeLimiter Hoạt Động Như Thế Nào?

### Blocking vs Non-Blocking

```
┌─────────────────────────────────────────────────────────────────┐
│                    BLOCKING (SYNCHRONOUS)                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Thread                                                 │   │
│  │                                                         │   │
│  │  timeLimiter.executeFutureSupplier(supplier)          │   │
│  │                    │                                    │   │
│  │                    ▼                                    │   │
│  │  ┌─────────────────────────────────────────────────┐  │   │
│  │  │  CompletableFuture.supplyAsync(() -> operation) │  │   │
│  │  │                    │                            │  │   │
│  │  │         ┌──────────┴──────────┐                 │  │   │
│  │  │         ▼                      ▼                 │  │   │
│  │  │   ┌─────────┐          ┌─────────────┐        │  │   │
│  │  │   │Complete │          │   Timeout    │        │  │   │
│  │  │   │  < 5s  │          │   > 5s      │        │  │   │
│  │  │   └────┬────┘          └──────┬──────┘        │  │   │
│  │  │        │                      │                │  │   │
│  │  │        ▼                      ▼                │  │   │
│  │  │   Return result         Throw TimeoutException  │  │   │
│  │  └─────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Thread bị block trong suốt thời gian chờ                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    NON-BLOCKING (ASYNCHRONOUS)                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Thread                                                 │   │
│  │                                                         │   │
│  │  timeLimiter.executeCompletionStage(scheduler, stage)  │   │
│  │                    │                                    │   │
│  │                    ▼                                    │   │
│  │  ┌─────────────────────────────────────────────────┐  │   │
│  │  │  CompletionStage                                  │  │   │
│  │  │                                                 │  │   │
│  │  │  Scheduler.schedule(() -> timeout, 5s)          │  │   │
│  │  │         │                                        │  │   │
│  │  │         ▼                                        │  │   │
│  │  │  ┌──────────────────────────────────────────┐  │  │   │
│  │  │  │  Nếu complete trước 5s:                   │  │  │   │
│  │  │  │     Cancel timeout task                   │  │  │   │
│  │  │  │     Return result                          │  │  │   │
│  │  │  │  Nếu timeout trước:                        │  │  │   │
│  │  │  │     Cancel the operation                   │  │  │   │
│  │  │  │     Complete exceptionally                 │  │  │   │
│  │  │  └──────────────────────────────────────────┘  │  │   │
│  │  │                                                 │  │   │
│  │  └─────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Thread không bị block!                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Flow Chart Chi Tiết

```
╔═══════════════════════════════════════════════════════════════════════╗
║                    TIMELIMITER FLOW                           ║
╚═══════════════════════════════════════════════════════════════════════╝

                    Operation bắt đầu
                        │
                        ▼
┌─────────────────────────────────────────────────────────────────┐
│  1. START TIMER                                                │
│                                                                 │
│  Schedule timeout task với Scheduler                            │
│  Timeout = timeoutDuration                                      │
└─────────────────────────────────────────────────────────────────┘
                        │
                        ▼
            ┌─────────────────────────────┐
            │  2. OPERATION STATUS      │
            └─────────────┬─────────────┘
                          │
          ┌───────────────┼───────────────┐
          │               │               │
          ▼               ▼               ▼
    ┌───────────┐  ┌───────────┐  ┌───────────┐
    │ Complete  │  │ Exception │  │  Timeout  │
    │ (success) │  │           │  │           │
    └─────┬─────┘  └─────┬─────┘  └─────┬─────┘
          │               │               │
          ▼               ▼               ▼
    ┌───────────┐  ┌───────────┐  ┌───────────┐
    │ Cancel    │  │ Cancel    │  │ Cancel    │
    │ timeout   │  │ operation │  │ operation │
    │ task      │  │ (if conf) │  │ (required)│
    └─────┬─────┘  └─────┬─────┘  └───────────┘
          │               │               │
          ▼               ▼               ▼
    ┌─────────────────────────────────────────────────────────┐
    │                    RETURN RESULT                        │
    │                    or THROW EXCEPTION                   │
    └─────────────────────────────────────────────────────────┘
```

### Timeout với Cancel

```
┌─────────────────────────────────────────────────────────────────┐
│                    TIMEOUT + CANCEL                               │
└─────────────────────────────────────────────────────────────────┘

Scenario: Operation takes 10s, timeout is 5s

┌─────────────────────────────────────────────────────────────────┐
│  TIMELINE                                                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  0s        1s        2s        3s        4s        5s        │
│  │         │         │         │         │         │          │
│  │◄─────────────────── Operation starts ──────────────────►│  │
│  │                    (will take 10s)                        │  │
│  │                                                       │    │
│  │                         │◄── Timeout fires! ──►│         │  │
│  │                         │                       │         │  │
│  │                         ▼                       ▼         │  │
│  │              ┌─────────────────┐   ┌─────────────────┐   │  │
│  │              │ 1. Cancel task │   │ 2. Cancel Future│   │  │
│  │              └─────────────────┘   └─────────────────┘   │  │
│  │                                          │               │  │
│  │                                          ▼               │  │
│  │                                 ┌─────────────────┐      │  │
│  │                                 │ TimeoutException│      │  │
│  │                                 │  is thrown     │      │  │
│  │                                 └─────────────────┘      │  │
│  │                                                       │    │
│  6s        7s        8s        9s        10s               │
│  │         │         │         │         │          │
│  │◄──── Operation would complete (but cancelled) ───►│     │
│  │                    │                                     │
│  │                    ▼                                     │
│  │              (Never happens - was cancelled)              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

⚠️ LƯU Ý: Việc cancel Future không đảm bảo operation sẽ dừng ngay.
Nó phụ thuộc vào implementation của operation đó.
```

---

## Tạo TimeLimiterRegistry

### Registry Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        TIMELIMITER REGISTRY                       │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  TimeLimiterRegistry                                             │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  "paymentApi" ──► TimeLimiter #1                       │  │
│  │                        - timeoutDuration: 5s             │  │
│  │                        - cancelRunningFuture: true       │  │
│  │                                                           │  │
│  │  "userApi" ──────► TimeLimiter #2                       │  │
│  │                        - timeoutDuration: 2s             │  │
│  │                        - cancelRunningFuture: true       │  │
│  │                                                           │  │
│  │  "analyticsApi" ─► TimeLimiter #3                      │  │
│  │                        - timeoutDuration: 30s            │  │
│  │                        - cancelRunningFuture: false      │  │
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

TimeLimiterRegistry registry = TimeLimiterRegistry.ofDefaults();

// Cấu hình mặc định:
// - timeoutDuration: 1 second
// - cancelRunningFuture: true


// ═══════════════════════════════════════════════════════════════
// CÁCH 2: VỚI CẤU HÌNH GLOBAL
// ═══════════════════════════════════════════════════════════════

TimeLimiterConfig defaultConfig = TimeLimiterConfig.custom()
    .timeoutDuration(Duration.ofSeconds(5))       // 5 seconds timeout
    .cancelRunningFuture(true)                   // Cancel Future when timeout
    .build();

TimeLimiterRegistry registry = TimeLimiterRegistry.of(defaultConfig);


// ═══════════════════════════════════════════════════════════════
// CÁCH 3: TẠO TRỰC TIẾP
// ═══════════════════════════════════════════════════════════════

TimeLimiter timeLimiter = TimeLimiter.of("myService",
    TimeLimiterConfig.custom()
        .timeoutDuration(Duration.ofSeconds(3))
        .cancelRunningFuture(true)
        .build()
);


// ═══════════════════════════════════════════════════════════════
// CÁCH 4: VỚI EVENT LISTENERS
// ═══════════════════════════════════════════════════════════════

TimeLimiterRegistry registry = TimeLimiterRegistry.custom()
    .withTimeLimiterConfig(TimeLimiterConfig.ofDefaults())
    .addRegistryEventConsumer(new RegistryEventConsumer<TimeLimiter>() {
        @Override
        public void onEntryAddedEvent(EntryAddedEvent<TimeLimiter> event) {
            TimeLimiter tl = event.getAddedEntry();
            System.out.println("✅ TimeLimiter added: " + tl.getName());
        }

        @Override
        public void onEntryRemovedEvent(EntryRemovedEvent<TimeLimiter> event) {
            TimeLimiter tl = event.getRemovedEntry();
            System.out.println("🗑️ TimeLimiter removed: " + tl.getName());
        }
    })
    .build();
```

---

## Cấu Hình Chi Tiết

### Bảng Tham Số Đầy Đủ

| Tham số | Mặc định | Kiểu | Mô tả chi tiết |
|---------|-----------|------|-----------------|
| `timeoutDuration` | 1s | Duration | **Thời gian timeout** - operation phải hoàn thành trong khoảng này |
| `cancelRunningFuture` | true | boolean | **Có cancel Future** đang chạy khi timeout không? |

### Timeout Duration Guidelines

```
┌─────────────────────────────────────────────────────────────────┐
│                    TIMEOUT DURATION GUIDELINES                     │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  Operation Type              │  Recommended Timeout                 │
├─────────────────────────────────────────────────────────────────┤
│  Real-time APIs (< 100ms)   │  100-500ms                        │
│  Standard APIs (100ms-1s)   │  1-5 seconds                       │
│  Slow APIs (1s-10s)         │  5-30 seconds                     │
│  Long-running jobs (> 10s)   │  1-30 minutes                     │
│  Background tasks            │  Variable (30m - 1h)              │
└─────────────────────────────────────────────────────────────────┘

⚠️ LƯU Ý:
- Timeout nên >= 2x trung bình response time
- Để margin cho network latency
- Cân bằng giữa responsiveness và reliability
```

### Ví Dụ Cấu Hình Theo Use Case

#### 1. Real-time API (Fast)

```java
// Các operations cần phản hồi nhanh
TimeLimiterConfig fastConfig = TimeLimiterConfig.custom()
    .timeoutDuration(Duration.ofMillis(200))     // 200ms timeout
    .cancelRunningFuture(true)                   // Cancel ngay
    .build();
```

#### 2. Standard API

```java
// Standard REST API calls
TimeLimiterConfig standardConfig = TimeLimiterConfig.custom()
    .timeoutDuration(Duration.ofSeconds(5))      // 5 seconds timeout
    .cancelRunningFuture(true)                   // Cancel khi timeout
    .build();
```

#### 3. Slow Operations

```java
// File processing, ML inference, etc.
TimeLimiterConfig slowConfig = TimeLimiterConfig.custom()
    .timeoutDuration(Duration.ofMinutes(5))      // 5 minutes timeout
    .cancelRunningFuture(false)                  // Không cancel - để tự kết thúc
    .build();
```

#### 4. Background Jobs

```java
// Background processing - không cancel
TimeLimiterConfig backgroundConfig = TimeLimiterConfig.custom()
    .timeoutDuration(Duration.ofMinutes(30))      // 30 minutes
    .cancelRunningFuture(false)                  // Không cancel
    .build();
```

---

## Decorate Functional Interface

### Decorator Pattern Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    TIMELIMITER DECORATOR                             │
└─────────────────────────────────────────────────────────────────┘

                    ┌─────────────────┐
                    │      User       │
                    └────────┬────────┘
                             │
                             │ call()
                             ▼
                    ┌─────────────────┐
                    │   TimeLimiter   │ ◄── Decorator
                    │                 │
                    │ ┌─────────────┐ │
                    │ │ 1. Start   │ │
                    │ │    timer   │ │
                    │ │ 2. Execute │ │
                    │ │ 3. Cancel  │ │
                    │ │    timer   │ │
                    │ │ 4. Return  │ │
                    │ └─────────────┘ │
                    └────────┬────────┘
                             │
              ┌───────────────┼───────────────┐
              │               │               │
              ▼               ▼               ▼
        ┌───────────┐  ┌───────────┐  ┌───────────┐
        │ Complete  │  │ Exception │  │  Timeout  │
        │   < 5s    │  │           │  │   > 5s    │
        └─────┬─────┘  └─────┬─────┘  └─────┬─────┘
              │               │               │
              ▼               ▼               ▼
        ┌─────────────────────────────────────────────────┐
        │              RETURN / THROW                      │
        └─────────────────────────────────────────────────┘
```

### Non-Blocking (CompletionStage)

```java
// ═══════════════════════════════════════════════════════════════
// COMPLETION STAGE - NON-BLOCKING
// ═══════════════════════════════════════════════════════════════

// Tạo TimeLimiter
TimeLimiter timeLimiter = TimeLimiter.of("myService",
    TimeLimiterConfig.custom()
        .timeoutDuration(Duration.ofSeconds(5))
        .cancelRunningFuture(true)
        .build()
);

// Tạo Scheduler cần thiết
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(3);

// Decorate CompletionStage
CompletionStage<String> decorated = TimeLimiter
    .decorateCompletionStage(timeLimiter, scheduler, () -> asyncOperation());

// Execute
decorated.thenAccept(result -> {
    System.out.println("Result: " + result);
}).exceptionally(ex -> {
    if (ex instanceof TimeoutException) {
        System.out.println("Operation timed out!");
    }
    return null;
});


// ═══════════════════════════════════════════════════════════════
// EXECUTE COMPLETION STAGE
// ═══════════════════════════════════════════════════════════════

CompletableFuture<String> future = timeLimiter
    .executeCompletionStage(
        scheduler,
        () -> CompletableFuture.supplyAsync(() -> service.asyncCall())
    )
    .toCompletableFuture();
```

### Blocking (Future Supplier)

```java
// ═══════════════════════════════════════════════════════════════
// FUTURE SUPPLIER - BLOCKING
// ═══════════════════════════════════════════════════════════════

TimeLimiter timeLimiter = TimeLimiter.of(Duration.ofSeconds(2));

// Blocking execution - thread bị block
String result = timeLimiter.executeFutureSupplier(
    () -> CompletableFuture.supplyAsync(() -> service.call())
);


// ═══════════════════════════════════════════════════════════════
// EXECUTE FUTURE
// ═══════════════════════════════════════════════════════════════

CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> service.call());

// Apply timeout to existing future
String result = timeLimiter.executeFuture(
    future,
    Duration.ofSeconds(5)
);
```

### Decorators Class

```java
// ═══════════════════════════════════════════════════════════════
// VỚI DECORATORS CLASS - HỖ TRỢ MULTIPLE DECORATORS
// ═══════════════════════════════════════════════════════════════

ThreadPoolBulkhead bulkhead = ThreadPoolBulkhead.ofDefaults("service");
TimeLimiter timeLimiter = TimeLimiter.of(Duration.ofSeconds(5));
CircuitBreaker circuitBreaker = CircuitBreaker.ofDefaults("service");
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(3);

Supplier<CompletableFuture<String>> operation = () -> service.asyncCall();

// Decorate với tất cả
Supplier<CompletableFuture<String>> decorated = Decorators
    .ofSupplier(operation)
    .withThreadPoolBulkhead(bulkhead)
    .withTimeLimiter(timeLimiter, scheduler)
    .withCircuitBreaker(circuitBreaker)
    .decorate();

// Execute
CompletableFuture<String> future = decorated.get();

future.thenAccept(result -> {
    System.out.println("Success: " + result);
}).exceptionally(ex -> {
    if (ex instanceof TimeoutException) {
        System.out.println("Timeout!");
    } else if (ex.getCause() instanceof CallNotPermittedException) {
        System.out.println("Circuit breaker open!");
    }
    return null;
});
```

---

## Xử Lý Timeout Chi Tiết

### Exception Handling

```java
// ═══════════════════════════════════════════════════════════════
// TIMEOUT EXCEPTION
// ═══════════════════════════════════════════════════════════════

CompletionStage<String> decorated = TimeLimiter
    .decorateCompletionStage(timeLimiter, scheduler, () -> asyncCall());

decorated
    .thenAccept(result -> {
        System.out.println("Success: " + result);
    })
    .exceptionally(ex -> {
        // Get the root cause
        Throwable cause = ex.getCause();

        if (cause instanceof TimeoutException) {
            System.out.println("Operation timed out!");
            // Handle timeout - có thể retry, fallback, etc.
            return "timeout_fallback";
        } else if (cause instanceof CancellationException) {
            System.out.println("Operation was cancelled!");
            return "cancelled_fallback";
        } else {
            System.out.println("Other error: " + cause.getMessage());
            return "error_fallback";
        }
    });


// ═══════════════════════════════════════════════════════════════
// VỚI TRY MONAD
// ═══════════════════════════════════════════════════════════════

Supplier<CompletableFuture<String>> operation = () ->
    TimeLimiter.decorateCompletionStage(timeLimiter, scheduler, () -> asyncCall());

Try.of(operation)
    .map(CompletableFuture::toCompletableFuture)
    .recover(TimeoutException.class, e -> {
        System.out.println("Timeout!");
        return CompletableFuture.completedFuture("timeout_fallback");
    })
    .recover(CancellationException.class, e -> {
        System.out.println("Cancelled!");
        return CompletableFuture.completedFuture("cancelled_fallback");
    })
    .get();
```

### Graceful Degradation on Timeout

```java
// ═══════════════════════════════════════════════════════════════
// STRATEGY 1: RETURN CACHED/Stale DATA
// ═══════════════════════════════════════════════════════════════

@Service
public class CachedDataService {

    private volatile String cachedData;
    private volatile Instant cacheTime;
    private static final Duration CACHE_MAX_AGE = Duration.ofMinutes(5);

    public String getData() {
        CompletionStage<String> operation = TimeLimiter
            .decorateCompletionStage(timeLimiter, scheduler,
                () -> fetchDataFromExternal());

        return Try.of(() -> operation.toCompletableFuture())
            .recover(TimeoutException.class, e -> {
                // Return stale data if available
                if (cachedData != null && isCacheValid()) {
                    System.out.println("Using stale cache data");
                    return CompletableFuture.completedFuture(cachedData);
                }
                return CompletableFuture.completedFuture("no_data");
            })
            .map(CompletableFuture::join)
            .get();
    }

    private boolean isCacheValid() {
        return cacheTime != null &&
               Duration.between(cacheTime, Instant.now()).compareTo(CACHE_MAX_AGE) < 0;
    }
}


// ═══════════════════════════════════════════════════════════════
// STRATEGY 2: RETURN DEFAULT DATA
// ═══════════════════════════════════════════════════════════════

public String getUserProfile(String userId) {
    CompletionStage<UserProfile> operation = TimeLimiter
        .decorateCompletionStage(timeLimiter, scheduler,
            () -> userService.fetchProfile(userId));

    return Try.of(() -> operation.toCompletableFuture())
        .recover(TimeoutException.class, e -> {
            // Return default profile
            return CompletableFuture.completedFuture(
                UserProfile.defaultProfile(userId)
            );
        })
        .map(CompletableFuture::join)
        .get();
}


// ═══════════════════════════════════════════════════════════════
// STRATEGY 3: RETRY VỚI LONGER TIMEOUT
// ═══════════════════════════════════════════════════════════════

public String fetchWithRetry(String request) {
    try {
        // First attempt with short timeout
        return Try.of(() ->
            TimeLimiter.of(Duration.ofSeconds(2))
                .executeCompletionStage(scheduler,
                    () -> service.asyncCall(request))
                .toCompletableFuture()
        ).recover(TimeoutException.class, e -> {
            // Retry with longer timeout
            return TimeLimiter.of(Duration.ofSeconds(10))
                .executeCompletionStage(scheduler,
                    () -> service.asyncCall(request))
                .toCompletableFuture();
        }).get().join();
    } catch (Exception e) {
        return "fallback_data";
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
│   Request ─► Bulkhead ─► RateLimiter ─► CircuitBreaker ─►       │
│                     TimeLimiter ─► Retry ─► Service             │
│                                                                 │
│   1. BULKHEAD (Đầu tiên)                                     │
│      - Giới hạn concurrent calls                               │
│                                                                 │
│   2. RATE LIMITER                                              │
│      - Giới hạn calls/giây                                     │
│                                                                 │
│   3. CIRCUIT BREAKER                                          │
│      - Kiểm tra circuit state                                   │
│                                                                 │
│   4. TIMELIMITER                                               │
│      - Giới hạn thời gian thực thi                             │
│                                                                 │
│   5. RETRY (Cuối cùng)                                        │
│      - Thực hiện call + retry nếu fail                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Complete Stack Example

```java
// ═══════════════════════════════════════════════════════════════
// FULL STACK: BULKHEAD + TIMELIMITER + CIRCUITBREAKER
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class ResilientAsyncService {

    private final ThreadPoolBulkhead bulkhead;
    private final TimeLimiter timeLimiter;
    private final CircuitBreaker circuitBreaker;
    private final ScheduledExecutorService scheduler;

    public ResilientAsyncService() {
        // Thread Pool Bulkhead - giới hạn concurrent async calls
        this.bulkhead = ThreadPoolBulkhead.of("asyncService",
            ThreadPoolBulkheadConfig.custom()
                .maxThreadPoolSize(10)
                .coreThreadPoolSize(5)
                .queueCapacity(100)
                .build()
        );

        // TimeLimiter - giới hạn thời gian
        this.timeLimiter = TimeLimiter.of("asyncService",
            TimeLimiterConfig.custom()
                .timeoutDuration(Duration.ofSeconds(5))
                .cancelRunningFuture(true)
                .build()
        );

        // CircuitBreaker - bảo vệ against failures
        this.circuitBreaker = CircuitBreaker.of("asyncService",
            CircuitBreakerConfig.custom()
                .failureRateThreshold(50)
                .waitDurationInOpenState(Duration.ofSeconds(30))
                .build()
        );

        // Scheduler cho TimeLimiter
        this.scheduler = Executors.newScheduledThreadPool(3);
    }

    // ═══════════════════════════════════════════════════════════
    // EXECUTE VỚI TẤT CẢ PROTECTIONS
    // ═══════════════════════════════════════════════════════════

    public CompletableFuture<String> callService(String request) {
        Supplier<CompletableFuture<String>> operation = () ->
            CompletableFuture.supplyAsync(() -> service.call(request));

        // Stack decorators
        Supplier<CompletableFuture<String>> decorated = Decorators
            .ofSupplier(operation)
            .withThreadPoolBulkhead(bulkhead)
            .withTimeLimiter(timeLimiter, scheduler)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        // Execute và handle exceptions
        return decorated.get().exceptionally(ex -> {
            Throwable cause = ex.getCause();

            if (cause instanceof TimeoutException) {
                log.warn("Request timed out: {}", request);
                return "timeout_fallback";
            } else if (cause instanceof CallNotPermittedException) {
                log.warn("Circuit breaker open");
                return "circuit_open_fallback";
            } else if (cause instanceof BulkheadFullException) {
                log.warn("Bulkhead full");
                return "bulkhead_fallback";
            }

            log.error("Unexpected error", ex);
            return "error_fallback";
        });
    }
}
```

---

## Các Ví Dụ Thực Tế Chi Tiết

### Ví Dụ 1: REST API Client Với Timeout

```java
// ═══════════════════════════════════════════════════════════════
// REST API VỚI TIMEOUT
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class TimeoutRestClient {

    private final TimeLimiter timeLimiter;
    private final CircuitBreaker circuitBreaker;
    private final RestTemplate restTemplate;
    private final ScheduledExecutorService scheduler;

    public TimeoutRestClient() {
        this.restTemplate = new RestTemplate();

        // TimeLimiter - 5 seconds timeout
        this.timeLimiter = TimeLimiter.of("restClient",
            TimeLimiterConfig.custom()
                .timeoutDuration(Duration.ofSeconds(5))
                .cancelRunningFuture(true)
                .build()
        );

        // CircuitBreaker
        this.circuitBreaker = CircuitBreaker.of("restClient",
            CircuitBreakerConfig.custom()
                .failureRateThreshold(50)
                .waitDurationInOpenState(Duration.ofSeconds(30))
                .build()
        );

        // Scheduler
        this.scheduler = Executors.newScheduledThreadPool(3);

        // Events
        setupEventListeners();
    }

    private void setupEventListeners() {
        circuitBreaker.getEventPublisher()
            .onStateTransition(event -> {
                log.info("Circuit breaker state: {} -> {}",
                    event.getStateTransition().getFromState(),
                    event.getStateTransition().getToState());
            });
    }

    // ═══════════════════════════════════════════════════════════
    // GET VỚI TIMEOUT
    // ═══════════════════════════════════════════════════════════

    public <T> Optional<T> get(String url, Class<T> responseType) {
        Supplier<CompletableFuture<ResponseEntity<T>>> operation = () ->
            CompletableFuture.supplyAsync(() ->
                restTemplate.getForEntity(url, responseType)
            );

        Supplier<CompletableFuture<ResponseEntity<T>>> decorated = Decorators
            .ofSupplier(operation)
            .withTimeLimiter(timeLimiter, scheduler)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        return Try.of(() -> decorated.get().toCompletableFuture())
            .map(future -> {
                try {
                    ResponseEntity<T> response = future.get(6, TimeUnit.SECONDS);
                    if (response.getStatusCode().is2xxSuccessful()) {
                        return Optional.ofNullable(response.getBody());
                    }
                    return Optional.<T>empty();
                } catch (Exception e) {
                    throw new RuntimeException(e);
                }
            })
            .recover(e -> {
                log.error("GET request failed: {}", url, e);
                return Optional.<T>empty();
            })
            .get();
    }

    // ═══════════════════════════════════════════════════════════
    // POST VỚI TIMEOUT
    // ═══════════════════════════════════════════════════════════

    public <T, R> Optional<R> post(String url, T request, Class<R> responseType) {
        Supplier<CompletableFuture<ResponseEntity<R>>> operation = () ->
            CompletableFuture.supplyAsync(() ->
                restTemplate.postForEntity(url, request, responseType)
            );

        Supplier<CompletableFuture<ResponseEntity<R>>> decorated = Decorators
            .ofSupplier(operation)
            .withTimeLimiter(timeLimiter, scheduler)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        return Try.of(() -> decorated.get().toCompletableFuture())
            .map(future -> {
                try {
                    ResponseEntity<R> response = future.get(6, TimeUnit.SECONDS);
                    if (response.getStatusCode().is2xxSuccessful()) {
                        return Optional.ofNullable(response.getBody());
                    }
                    return Optional.<R>empty();
                } catch (Exception e) {
                    throw new RuntimeException(e);
                }
            })
            .recover(e -> {
                log.error("POST request failed: {}", url, e);
                return Optional.<R>empty();
            })
            .get();
    }
}
```

### Ví Dụ 2: Multiple Async Calls Với Timeout

```java
// ═══════════════════════════════════════════════════════════════
// PARALLEL CALLS VỚI TIMEOUT
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class ParallelCallsService {

    private final TimeLimiter userServiceLimiter;
    private final TimeLimiter orderServiceLimiter;
    private final TimeLimiter inventoryServiceLimiter;
    private final ScheduledExecutorService scheduler;

    public ParallelCallsService() {
        this.scheduler = Executors.newScheduledThreadPool(5);

        this.userServiceLimiter = TimeLimiter.of("userService",
            TimeLimiterConfig.custom()
                .timeoutDuration(Duration.ofSeconds(2))
                .cancelRunningFuture(true)
                .build()
        );

        this.orderServiceLimiter = TimeLimiter.of("orderService",
            TimeLimiterConfig.custom()
                .timeoutDuration(Duration.ofSeconds(3))
                .cancelRunningFuture(true)
                .build()
        );

        this.inventoryServiceLimiter = TimeLimiter.of("inventoryService",
            TimeLimiterConfig.custom()
                .timeoutDuration(Duration.ofSeconds(1))
                .cancelRunningFuture(true)
                .build()
        );
    }

    // ═══════════════════════════════════════════════════════════
    // FETCH ALL VỚI TIMEOUT
    // ═══════════════════════════════════════════════════════════

    public CompletableFuture<CustomerDashboard> getDashboard(String userId) {
        // Fetch user (2s timeout)
        CompletionStage<User> userFuture = TimeLimiter
            .decorateCompletionStage(userServiceLimiter, scheduler,
                () -> userService.getUserAsync(userId));

        // Fetch orders (3s timeout)
        CompletionStage<List<Order>> ordersFuture = TimeLimiter
            .decorateCompletionStage(orderServiceLimiter, scheduler,
                () -> orderService.getOrdersAsync(userId));

        // Fetch inventory (1s timeout)
        CompletionStage<Inventory> inventoryFuture = TimeLimiter
            .decorateCompletionStage(inventoryServiceLimiter, scheduler,
                () -> inventoryService.getAsync(userId));

        // Combine all - timeout tổng là 5s
        CompletableFuture<User> userCf = userFuture.toCompletableFuture();
        CompletableFuture<List<Order>> ordersCf = ordersFuture.toCompletableFuture();
        CompletableFuture<Inventory> inventoryCf = inventoryFuture.toCompletableFuture();

        return CompletableFuture.allOf(userCf, ordersCf, inventoryCf)
            .thenApply(v -> new CustomerDashboard(
                getOrNull(userCf),
                getOrNull(ordersCf),
                getOrNull(inventoryCf)
            ))
            .orTimeout(5, TimeUnit.SECONDS)
            .exceptionally(ex -> {
                log.warn("Dashboard fetch failed or timed out", ex);
                return CustomerDashboard.partial(
                    getOrNull(userCf),
                    getOrNull(ordersCf),
                    getOrNull(inventoryCf)
                );
            });
    }

    private <T> T getOrNull(CompletableFuture<T> future) {
        if (future.isDone() && !future.isCompletedExceptionally()) {
            return future.join();
        }
        return null;
    }
}
```

### Ví Dụ 3: Database Query Với Timeout

```java
// ═══════════════════════════════════════════════════════════════
// DATABASE QUERY VỚI TIMEOUT
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class TimeoutDatabaseService {

    private final TimeLimiter timeLimiter;
    private final ScheduledExecutorService scheduler;
    private final JdbcTemplate jdbcTemplate;

    public TimeoutDatabaseService(DataSource dataSource) {
        this.jdbcTemplate = new JdbcTemplate(dataSource);

        this.scheduler = Executors.newScheduledThreadPool(2);

        this.timeLimiter = TimeLimiter.of("database",
            TimeLimiterConfig.custom()
                .timeoutDuration(Duration.ofSeconds(3))
                .cancelRunningFuture(true)
                .build()
        );
    }

    // ═══════════════════════════════════════════════════════════
    // QUERY VỚI TIMEOUT
    // ═══════════════════════════════════════════════════════════

    public Optional<User> findUserById(Long id) {
        Supplier<CompletableFuture<List<User>>> operation = () ->
            CompletableFuture.supplyAsync(() ->
                jdbcTemplate.query(
                    "SELECT * FROM users WHERE id = ?",
                    (rs, rowNum) -> mapUser(rs),
                    id
                )
            );

        Supplier<CompletableFuture<List<User>>> decorated = Decorators
            .ofSupplier(operation)
            .withTimeLimiter(timeLimiter, scheduler)
            .decorate();

        return Try.of(() -> decorated.get().toCompletableFuture())
            .map(future -> {
                try {
                    List<User> users = future.get(4, TimeUnit.SECONDS);
                    return users.isEmpty() ? Optional.empty() :
                           Optional.of(users.get(0));
                } catch (Exception e) {
                    throw new RuntimeException(e);
                }
            })
            .recover(e -> {
                log.error("Database query timed out for user: {}", id, e);
                return Optional.<User>empty();
            })
            .get();
    }

    // ═══════════════════════════════════════════════════════════
    // COMPLEX QUERY VỚI TIMEOUT
    // ═══════════════════════════════════════════════════════════

    public List<Order> findOrdersWithDetails(Long userId) {
        Supplier<CompletableFuture<List<Order>>> operation = () ->
            CompletableFuture.supplyAsync(() ->
                jdbcTemplate.query(
                    """
                    SELECT o.*, i.name as item_name, i.price
                    FROM orders o
                    JOIN items i ON o.item_id = i.id
                    WHERE o.user_id = ?
                    ORDER BY o.created_at DESC
                    """,
                    (rs, rowNum) -> mapOrder(rs),
                    userId
                )
            );

        Supplier<CompletableFuture<List<Order>>> decorated = Decorators
            .ofSupplier(operation)
            .withTimeLimiter(timeLimiter, scheduler)
            .decorate();

        return Try.of(() -> decorated.get().toCompletableFuture())
            .map(future -> {
                try {
                    return future.get(4, TimeUnit.SECONDS);
                } catch (Exception e) {
                    throw new RuntimeException(e);
                }
            })
            .recover(e -> {
                log.error("Complex query timed out", e);
                return Collections.emptyList();
            })
            .get();
    }

    private User mapUser(ResultSet rs) throws SQLException {
        return User.builder()
            .id(rs.getLong("id"))
            .name(rs.getString("name"))
            .email(rs.getString("email"))
            .build();
    }

    private Order mapOrder(ResultSet rs) throws SQLException {
        return Order.builder()
            .id(rs.getLong("id"))
            .userId(rs.getLong("user_id"))
            .itemName(rs.getString("item_name"))
            .price(rs.getBigDecimal("price"))
            .build();
    }
}
```

### Ví Dụ 4: External Service Với Multiple Timeouts

```java
// ═══════════════════════════════════════════════════════════════
// EXTERNAL SERVICES VỚI TIERS CỦA TIMEOUT
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class TieredTimeoutService {

    // Tier 1: Critical - Very short timeout
    private final TimeLimiter criticalLimiter;
    private final ScheduledExecutorService criticalScheduler;

    // Tier 2: Important - Medium timeout
    private final TimeLimiter importantLimiter;
    private final ScheduledExecutorService importantScheduler;

    // Tier 3: Background - Long timeout
    private final TimeLimiter backgroundLimiter;
    private final ScheduledExecutorService backgroundScheduler;

    public TieredTimeoutService() {
        // Critical - 500ms timeout
        this.criticalScheduler = Executors.newScheduledThreadPool(2);
        this.criticalLimiter = TimeLimiter.of("critical",
            TimeLimiterConfig.custom()
                .timeoutDuration(Duration.ofMillis(500))
                .cancelRunningFuture(true)
                .build()
        );

        // Important - 5s timeout
        this.importantScheduler = Executors.newScheduledThreadPool(3);
        this.importantLimiter = TimeLimiter.of("important",
            TimeLimiterConfig.custom()
                .timeoutDuration(Duration.ofSeconds(5))
                .cancelRunningFuture(true)
                .build()
        );

        // Background - 30s timeout
        this.backgroundScheduler = Executors.newScheduledThreadPool(2);
        this.backgroundLimiter = TimeLimiter.of("background",
            TimeLimiterConfig.custom()
                .timeoutDuration(Duration.ofSeconds(30))
                .cancelRunningFuture(false)  // Don't cancel background tasks
                .build()
        );
    }

    // ═══════════════════════════════════════════════════════════
    // CRITICAL: Auth, Payment validation
    // ═══════════════════════════════════════════════════════════

    public CompletableFuture<Boolean> validateSession(String sessionId) {
        CompletionStage<Boolean> operation = TimeLimiter
            .decorateCompletionStage(criticalLimiter, criticalScheduler,
                () -> authService.validateAsync(sessionId));

        return operation.toCompletableFuture()
            .orTimeout(1, TimeUnit.SECONDS)
            .exceptionally(ex -> {
                log.error("Session validation timed out");
                return false;  // Default to invalid on timeout
            });
    }

    // ═══════════════════════════════════════════════════════════
    // IMPORTANT: Data fetching, user profile
    // ═══════════════════════════════════════════════════════════

    public CompletableFuture<UserProfile> getUserProfile(String userId) {
        CompletionStage<UserProfile> operation = TimeLimiter
            .decorateCompletionStage(importantLimiter, importantScheduler,
                () -> profileService.fetchAsync(userId));

        return operation.toCompletableFuture()
            .exceptionally(ex -> {
                if (ex instanceof TimeoutException) {
                    log.warn("Profile fetch timed out for: {}", userId);
                    return UserProfile.anonymous();
                }
                return null;
            });
    }

    // ═══════════════════════════════════════════════════════════
    // BACKGROUND: Report generation, data export
    // ═══════════════════════════════════════════════════════════

    public CompletableFuture<Report> generateReport(String reportId) {
        CompletionStage<Report> operation = TimeLimiter
            .decorateCompletionStage(backgroundLimiter, backgroundScheduler,
                () -> reportService.generateAsync(reportId));

        return operation.toCompletableFuture()
            .thenApply(report -> {
                log.info("Report generated: {}", reportId);
                return report;
            })
            .exceptionally(ex -> {
                log.error("Report generation failed: {}", reportId, ex);
                throw new RuntimeException("Report generation failed", ex);
            });
    }
}
```

---

## Các Lỗi Thường Gặp

### 1. Timeout Quá Ngắn

```java
// ❌ SAI: Timeout quá ngắn
.timeoutDuration(Duration.ofMillis(1))  // Gần như chắc chắn timeout

// ✅ ĐÚNG: Dựa trên SLA
.timeoutDuration(Duration.ofSeconds(5))  // Standard
```

### 2. Không Cancel Future

```java
// ❌ SAI: Không cancel khi operation không hỗ trợ
.cancelRunningFuture(false)  // Resource leak!

// ✅ ĐÚNG: Cancel để giải phóng tài nguyên
.cancelRunningFuture(true)
```

### 3. Scheduler Quá Nhỏ

```java
// ❌ SAI: Scheduler quá nhỏ
Executors.newScheduledThreadPool(1)  // Bottleneck!

// ✅ ĐÚNG: Đủ cho concurrent operations
Executors.newScheduledThreadPool(
    Runtime.getRuntime().availableProcessors()
)
```

### 4. Không Xử Lý Timeout

```java
// ❌ SAI: Không handle TimeoutException
CompletionStage<String> result = TimeLimiter
    .decorateCompletionStage(timeLimiter, scheduler, () -> asyncCall());

// ✅ ĐÚNG: Luôn có fallback
CompletionStage<String> result = TimeLimiter
    .decorateCompletionStage(timeLimiter, scheduler, () -> asyncCall())
    .exceptionally(ex -> {
        if (ex instanceof TimeoutException) {
            return "timeout_fallback";
        }
        return "error_fallback";
    });
```

### 5. Không Shutdown Scheduler

```java
// ❌ SAI: Không shutdown scheduler
scheduler = Executors.newScheduledThreadPool(3);
// ... sử dụng xong nhưng không shutdown

// ✅ ĐÚNG: Shutdown khi done
@PreDestroy
public void shutdown() {
    scheduler.shutdown();
    try {
        if (!scheduler.awaitTermination(10, TimeUnit.SECONDS)) {
            scheduler.shutdownNow();
        }
    } catch (InterruptedException e) {
        scheduler.shutdownNow();
    }
}
```

---

## Best Practices Chi Tiết

### 1. Chọn Timeout Đúng

```
┌─────────────────────────────────────────────────────────────────┐
│                    TIMEOUT SELECTION GUIDELINES                    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  Step 1: Đo lường trung bình response time                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Average Response Time = T (VD: 500ms)                          │
│                                                                 │
│  Step 2: Thêm margin cho variance                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Timeout = T × 2-3 (VD: 1000ms - 1500ms)                       │
│                                                                 │
│  Step 3: Cân bằng                                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Quá ngắn: False timeouts, poor UX                             │
│  Quá dài: Không bảo vệ được gì                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2. Scheduler Management

```java
// ═══════════════════════════════════════════════════════════════
// SHARED SCHEDULER POOL
// ═══════════════════════════════════════════════════════════════

@Service
public class SchedulerProvider {

    private static final int SCHEDULER_POOL_SIZE =
        Runtime.getRuntime().availableProcessors();

    private final ScheduledExecutorService scheduler =
        Executors.newScheduledThreadPool(SCHEDULER_POOL_SIZE);

    public ScheduledExecutorService getScheduler() {
        return scheduler;
    }

    @PreDestroy
    public void shutdown() {
        scheduler.shutdown();
        try {
            if (!scheduler.awaitTermination(30, TimeUnit.SECONDS)) {
                scheduler.shutdownNow();
            }
        } catch (InterruptedException e) {
            scheduler.shutdownNow();
            Thread.currentThread().interrupt();
        }
    }
}


// ═══════════════════════════════════════════════════════════════
// DEDICATED SCHEDULER CHO MỖI TIMELIMITER
// ═══════════════════════════════════════════════════════════════

public class TimeLimiterFactory {

    private final Map<String, TimeLimiterConfig> configs = Map.of(
        "fast", TimeLimiterConfig.custom()
            .timeoutDuration(Duration.ofMillis(200))
            .cancelRunningFuture(true)
            .build(),
        "standard", TimeLimiterConfig.custom()
            .timeoutDuration(Duration.ofSeconds(5))
            .cancelRunningFuture(true)
            .build(),
        "slow", TimeLimiterConfig.custom()
            .timeoutDuration(Duration.ofMinutes(5))
            .cancelRunningFuture(false)
            .build()
    );

    private final Map<String, ScheduledExecutorService> schedulers = new HashMap<>();

    public TimeLimiter create(String name) {
        return TimeLimiter.of(name, configs.getOrDefault(name, configs.get("standard")));
    }

    public ScheduledExecutorService getScheduler(String name) {
        return schedulers.computeIfAbsent(name,
            k -> Executors.newScheduledThreadPool(2));
    }

    public void shutdown() {
        schedulers.values().forEach(ScheduledExecutorService::shutdown);
    }
}
```

### 3. Monitoring

```java
// ═══════════════════════════════════════════════════════════════
// METRICS VỚI MICROMETER
// ═══════════════════════════════════════════════════════════════

@Service
public class TimeLimiterMonitoring {

    private final MeterRegistry meterRegistry;

    public TimeLimiterMonitoring(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
    }

    public void monitor(TimeLimiter timeLimiter) {
        TimeLimiterMetrics.of(timeLimiter)
            .bindTo(meterRegistry);
    }

    // Manual metrics
    public void recordTimeout(String serviceName) {
        Counter.builder("timelimiter.timeouts")
            .tag("service", serviceName)
            .register(meterRegistry)
            .increment();
    }

    public void recordSuccess(String serviceName, Duration duration) {
        Timer.builder("timelimiter.calls")
            .tag("service", serviceName)
            .tag("result", "success")
            .register(meterRegistry)
            .record(duration);
    }
}
```

### 4. Checklist Trước Khi Deploy

- [ ] Đặt timeout phù hợp với SLA
- [ ] Cấu hình cancelRunningFuture đúng
- [ ] Scheduler có đủ size
- [ ] Xử lý TimeoutException trong exception handling
- [ ] Monitor timeout metrics
- [ ] Shutdown scheduler khi application stop
- [ ] Test với slow/mock service
- [ ] Document timeout behavior

---

## Tóm Tắt

### Các Khái Niệm Quan Trọng

| Khái niệm | Mô tả |
|-----------|--------|
| **TimeLimiter** | Pattern giới hạn thời gian thực thi |
| **timeoutDuration** | Thời gian timeout tối đa |
| **cancelRunningFuture** | Có cancel Future khi timeout |
| **Scheduler** | Executor để schedule timeout task |
| **TimeoutException** | Exception khi operation timeout |

### Blocking vs Non-Blocking

| Aspect | Blocking | Non-Blocking |
|--------|----------|--------------|
| Thread bị block | Có | Không |
| Cần Scheduler | Không | Có |
| Use case | Sync code | Async/Reactive |
| API | `executeFutureSupplier()` | `executeCompletionStage()` |

### Timeout Guidelines

| Operation | Timeout |
|-----------|---------|
| Real-time | 100-500ms |
| Standard API | 1-5s |
| Slow operations | 5-30s |
| Background jobs | 30m-1h |

---

## Liên Kết

- [Phần 1: Giới thiệu](../00-gioi-thieu.md)
- [Phần 2: Circuit Breaker](../01-circuit-breaker.md)
- [Phần 3: Retry](../02-retry.md)
- [Phần 4: Rate Limiter](../03-rate-limiter.md)
- [Phần 5: Bulkhead](../04-bulkhead.md)
- [Phần 7: Cache](../06-cache.md)
