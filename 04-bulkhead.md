# Tài Liệu Resilience4j - Phần 5: Bulkhead

## Mục Lục
1. [Bulkhead Là Gì?](#bulkhead-là-gì)
2. [Tại Sao Cần Bulkhead?](#tại-sao-cần-bulkhead)
3. [Các Loại Bulkhead Chi Tiết](#các-loại-bulkhead-chi-tiết)
4. [SemaphoreBulkhead Hoạt Động Như Thế Nào?](#semaphorebulkhead-hoạt-động-như-thế-nào)
5. [ThreadPoolBulkhead Hoạt Động Như Thế Nào?](#threadpoolbulkhead-hoạt-động-như-thế-nào)
6. [Tạo BulkheadRegistry](#tạo-bulkheadregistry)
7. [Cấu Hình Chi Tiết](#cấu-hình-chi-tiết)
8. [Decorate Functional Interface](#decorate-functional-interface)
9. [Xử Lý Events Chi Tiết](#xử-lý-events-chi-tiết)
10. [Kết Hợp Với Các Decorators Khác](#kết-hợp-với-các-decorators-khác)
11. [Các Ví Dụ Thực Tế Chi Tiết](#các-ví-dụ-thực-tế-chi-tiết)
12. [Các Lỗi Thường Gặp](#các-lỗi-thường-gặp)
13. [Best Practices Chi Tiết](#best-practices-chi-tiết)

---

## Bulkhead Là Gì?

### 🍜 Tưởng Tượng Như Thế Này

Hãy tưởng tượng bạn đang ở trong một chiếc tàu:

```
┌─────────────────────────────────────────────────────────────────┐
│               KHÔNG CÓ BULKHEAD - TÀU BỊ CHÌM                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                    🚢 CHIẾC TÀU                                 │
│                    ┌─────────────────┐                         │
│                    │     🚢 🚢 🚢     │                         │
│                    │     🚢 🚢 🚢     │  ← Tất cả đổ về một phía  │
│                    │     🚢 🚢 🚢     │                         │
│                    └─────────────────┘                         │
│                                                                 │
│  → Tàu nghiêng → Lật → Chìm!                                   │
│  → Một phần hỏng → Toàn bộ tàu hỏng                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│               CÓ BULKHEAD - TÀU AN TOÀN                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│         ┌─────────┐         ┌─────────┐         ┌─────────┐  │
│         │ BULKHEAD│         │ BULKHEAD│         │ BULKHEAD│  │
│         │   #1    │         │   #2    │         │   #3    │  │
│         │ 🚢 🚢  │         │ 🚢 🚢  │         │ 🚢 🚢  │  │
│         └─────────┘         └─────────┘         └─────────┘  │
│                                                                 │
│  → Nếu một phần hỏng → Chỉ phần đó bị ảnh hưởng                  │
│  → Các phần khác vẫn hoạt động bình thường                      │
│  → Tàu không bị chìm                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Định Nghĩa Kỹ Thuật

> **Bulkhead** là pattern giới hạn số lượng concurrent executions để **cô lập** (isolate) các phần của hệ thống với nhau.

---

## Tại Sao Cần Bulkhead?

### Các Vấn Đề Không Có Bulkhead

```
┌─────────────────────────────────────────────────────────────────┐
│                    CÁC VẤN ĐỀ KHÔNG CÓ BULKHEAD                  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  1. RESOURCE EXHAUSTION - HẾT TÀI NGUYÊN                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Thread Pool (10 threads)                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ T1 │ T2 │ T3 │ T4 │ T5 │ T6 │ T7 │ T8 │ T9 │ T10 │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                      │
│         ▼                                                      │
│  ┌───────────────────────────────────────────────────────┐   │
│  │ Service A ──► 10 threads (hết)                        │   │
│  │ Service B ──► 0 threads (chờ vô hạn) ❌               │   │
│  │ Service C ──► 0 threads (chờ vô hạn) ❌               │   │
│  └───────────────────────────────────────────────────────┘   │
│                                                                 │
│  → Service A chiếm hết threads                                 │
│  → Service B, C không hoạt động được                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  2. CASCADE FAILURE - THẤT BẠI DÂY CHUYỀN                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Request ─► Service A ─► Database                               │
│                    │                                            │
│                    ▼                                            │
│              Service B ─► Database 2                            │
│                    │                                            │
│                    ▼                                            │
│              Service C ─► Database 3                            │
│                                                                 │
│  → Database 1 bị overload                                     │
│  → Service A chậm → timeout                                   │
│  → Gây overload cho Database 2, 3                            │
│  → Toàn bộ hệ thống down                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  3. NOISY NEIGHBOR - HÀNG XÓM ỒN ÀO                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Shared Connection Pool (100 connections)                      │
│  ┌───────────────────────────────────────────────────────┐   │
│  │ Service A: 95 connections (95%)                    │   │
│  │ Service B: 3 connections (3%)  ← Thiếu!           │   │
│  │ Service C: 2 connections (2%)  ← Thiếu!           │   │
│  └───────────────────────────────────────────────────────┘   │
│                                                                 │
│  → Service A dùng quá nhiều                                   │
│  → Service B, C không đủ                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Giải Pháp Với Bulkhead

```
┌─────────────────────────────────────────────────────────────────┐
│                    CÓ BULKHEAD                                    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  MỖI SERVICE CÓ POOL RIÊNG                                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Thread Pool cho Service A (max 5)                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ A1 │ A2 │ A3 │ A4 │ A5 │                         │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                                 │
│  Thread Pool cho Service B (max 3)                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ B1 │ B2 │ B3 │                                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                                 │
│  Thread Pool cho Service C (max 2)                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ C1 │ C2 │                                            │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                                 │
│  → Service A không thể chiếm của Service B, C                 │
│  → Isolation hoàn toàn                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Các Loại Bulkhead Chi Tiết

### So Sánh Tổng Quan

```
┌─────────────────────────────────────────────────────────────────┐
│              SO SÁNH HAI LOẠI BULKHEAD                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │                SEMAPHORE BULKHEAD                          │   │
│  ├───────────────────────────────────────────────────────────┤   │
│  │  - Sử dụng Semaphore để đếm permits                    │   │
│  │  - Caller's thread thực thi operation                   │   │
│  │  - Đơn giản, lightweight                               │   │
│  │  - Phù hợp: Sync operations                            │   │
│  └───────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │              THREAD POOL BULKHEAD                        │   │
│  ├───────────────────────────────────────────────────────────┤   │
│  │  - Sử dụng Thread Pool + Queue                       │   │
│  │  - Bulkhead's threads thực thi operation               │   │
│  │  - Hỗ trợ async tự nhiên                              │   │
│  │  - Phù hợp: Async/Future operations                    │   │
│  └───────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Khi Nào Dùng Loại Nào?

```
┌─────────────────────────────────────────────────────────────────┐
│              DECISION FLOWCHART                                   │
└─────────────────────────────────────────────────────────────────┘

                    Bắt đầu
                       │
                       ▼
           ┌─────────────────────────┐
           │ Operation là async    │
           │ (CompletableFuture)? │
           └───────────┬───────────┘
                       │
          ┌──────────┴──────────┐
          │YES                    │NO
          ▼                        ▼
┌─────────────────┐    ┌─────────────────────┐
│ThreadPoolBulkhead│    │ Cần native async    │
│                 │    │ support?           │
└────────┬────────┘    └──────────┬──────────┘
         │                         │
         │                         ├──────────┐
         │                         │YES       │NO
         │                         ▼          ▼
         │              ┌─────────────────┐ ┌─────────────────┐
         │              │ThreadPoolBulkhead│ │SemaphoreBulkhead│
         │              │                 │ │                 │
         │              └─────────────────┘ └─────────────────┘
         │                         │          │
         └─────────────────────────┴──────────┘
```

---

## SemaphoreBulkhead Hoạt Động Như Thế Nào?

### Semaphore Là Gì?

```
┌─────────────────────────────────────────────────────────────────┐
│                    SEMAPHORE - ĐẾM BƯỚC                           │
└─────────────────────────────────────────────────────────────────┘

Semaphore = Đèn hiệu giao thông cho threads

┌─────────────────────────────────────────────────────────────┐
│  Semaphore với 3 permits                                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────┐                                                │
│  │ Semaphore│   permits = 3                                  │
│  │ [●][●][●]│   (3 đèn xanh)                               │
│  └──────────┘                                                │
│                                                              │
│  Thread A muốn vào:                                           │
│  ┌──────────┐                                                │
│  │ Semaphore│   acquire() = 1 permit                         │
│  │ [○][●][●]│   permits = 2                                 │
│  └──────────┘   Thread A đi vào                             │
│                                                              │
│  Thread B muốn vào:                                           │
│  ┌──────────┐                                                │
│  │ Semaphore│   acquire() = 1 permit                         │
│  │ [○][○][●]│   permits = 1                                 │
│  └──────────┘   Thread B đi vào                             │
│                                                              │
│  Thread C muốn vào:                                           │
│  ┌──────────┐                                                │
│  │ Semaphore│   acquire() = 1 permit                         │
│  │ [○][○][○]│   permits = 0                                 │
│  └──────────┘   Thread C phải đợi!                          │
│                                                              │
│  Thread A ra:                                                 │
│  ┌──────────┐                                                │
│  │ Semaphore│   release() = 1 permit                         │
│  │ [○][○][●]│   permits = 1                                 │
│  └──────────┘   Thread C được vào                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Flow Chart Chi Tiết

```
╔═══════════════════════════════════════════════════════════════════════╗
║                    SEMAPHORE BULKHEAD FLOW                    ║
╚═══════════════════════════════════════════════════════════════════════╝

                    Request đến
                        │
                        ▼
            ┌─────────────────────────────┐
            │ Semaphore.acquire()       │
            │ (lấy 1 permit)          │
            └─────────────┬─────────────┘
                          │
            ┌─────────────┴─────────────┐
            │                           │
            ▼                           ▼
    ┌───────────────┐           ┌───────────────┐
    │ Permit       │           │ No permit    │
    │ available    │           │ available    │
    │ (permits > 0)│           │ (permits = 0)│
    └───────┬───────┘           └───────┬───────┘
            │                           │
            ▼                           ▼
    ┌───────────────┐           ┌─────────────────────┐
    │ Thực thi    │           │ maxWaitDuration    │
    │ operation    │           │ > 0?              │
    └───────┬───────┘           └─────────┬───────────┘
            │                           │
            │                           ├────────────┐
            │                           ▼                      ▼
            │                 ┌────────────────┐    ┌────────────────┐
            │                 │ YES            │    │ NO             │
            │                 │ (có chờ)       │    │ (từ chối ngay) │
            │                 └───────┬────────┘    └───────┬────────┘
            │                         │                      │
            │                         ▼                      ▼
            │                 ┌────────────────┐    ┌─────────────────┐
            │                 │ Thread.sleep() │    │ throw          │
            │                 │ (đợi)          │    │ BulkheadFull    │
            │                 └───────┬────────┘    │ Exception     │
            │                         │              └─────────────────┘
            │                         ▼
            │                 ┌────────────────┐
            │                 │ Retry acquire()│
            │                 └───────┬────────┘
            │                         │
            │                         ▼
            │                 (quay lại kiểm tra permits)
            │
            ▼
    ┌───────────────┐
    │ Thực thi    │
    │ operation    │
    └───────┬───────┘
            │
            ▼
    ┌───────────────┐
    │ Semaphore    │
    │ .release()   │  ← Luôn luôn release!
    └───────┬───────┘
            │
            ▼
        Hoàn thành
```

### Timeline Minh Họa

```
┌─────────────────────────────────────────────────────────────────┐
│  VÍ DỤ: maxConcurrentCalls = 3, maxWaitDuration = 2s                  │
└─────────────────────────────────────────────────────────────────┘

Thread A ────►│acquire││execute││release│────────────────────────►
                    │         │         │
Thread B ────►│acquire││execute││release│────────────────────────►
                    │         │         │
Thread C ────►│acquire││execute││release│────────────────────────►
                    │         │         │
Thread D ────►│acquire│ (đợi 2s) │(từ chối - exceeded wait)│
                    │                    │
                    │                    ▼
                    │             BulkheadFullException
                    
Time:        0      1      2      3      4      5      6      7
             │──────│──────│──────│──────│──────│──────│──────│
```

---

## ThreadPoolBulkhead Hoạt Động Như Thế Nào?

### Cấu Trúc

```
┌─────────────────────────────────────────────────────────────────┐
│                THREAD POOL BULKHEAD STRUCTURE                     │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│    ┌─────────────────────────────────────────────────────────┐  │
│    │                   THREAD POOL BULKHEAD                   │  │
│    ├─────────────────────────────────────────────────────────┤  │
│    │                                                         │  │
│    │  ┌─────────────────────────────────────────────────┐  │  │
│    │  │              BOUNDED QUEUE                      │  │  │
│    │  │  ┌─────┬─────┬─────┬─────┬─────┐              │  │  │
│    │  │  │Task1│Task2│Task3│Task4│ ... │              │  │  │
│    │  │  └─────┴─────┴─────┴─────┴─────┘              │  │  │
│    │  └─────────────────────────────────────────────────┘  │  │
│    │                         │                              │  │
│    │                         ▼                              │  │
│    │  ┌─────────────────────────────────────────────────┐  │  │
│    │  │              THREAD POOL                         │  │  │
│    │  │  ┌─────────┬─────────┬─────────┐               │  │  │
│    │  │  │Thread 1 │Thread 2 │Thread 3 │  ...         │  │  │
│    │  │  └─────────┴─────────┴─────────┘               │  │  │
│    │  │       │           │           │                │  │  │
│    │  │       ▼           ▼           ▼                │  │  │
│    │  │    [Task1]    [Task2]    [Task3]              │  │  │
│    │  └─────────────────────────────────────────────────┘  │  │
│    │                                                         │  │
│    └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Flow Chart Chi Tiết

```
╔═══════════════════════════════════════════════════════════════════════╗
║                THREAD POOL BULKHEAD FLOW                    ║
╚═══════════════════════════════════════════════════════════════════════╝

                    Request đến
                        │
                        ▼
            ┌─────────────────────────────┐
            │ Thread pool + queue      │
            │ capacity available?      │
            └─────────────┬─────────────┘
                          │
        ┌─────────────────┴─────────────────┐
        │YES                              │NO
        ▼                                ▼
┌───────────────┐               ┌─────────────────────┐
│ Thêm task    │               │ Queue đầy           │
│ vào queue    │               │ Reject task         │
└───────┬───────┘               └─────────┬───────────┘
        │                                 │
        ▼                                 ▼
┌───────────────┐               ┌─────────────────────┐
│ Thread pool  │               │ BulkheadFull       │
│ xử lý task  │               │ Exception         │
└───────┬───────┘               └─────────────────────┘
        │
        ▼
┌───────────────┐
│ Future/Result │
│ được trả về   │
└───────────────┘
```

### Queue Overflow Scenarios

```
┌─────────────────────────────────────────────────────────────────┐
│                QUEUE OVERFLOW SCENARIOS                           │
└─────────────────────────────────────────────────────────────────┘

SCENARIO 1: Queue có chỗ
┌─────────────────────────────────────────────────────────────────┐
│  Thread Pool: [  ] [  ] [  ]                                    │
│  Queue:      [T4] [T5] [T6]                                    │
│              ▲                                                  │
│              └── Task mới được thêm vào queue                   │
│                                                                 │
│  Result: Task được xử lý sau                                    │
└─────────────────────────────────────────────────────────────────┘

SCENARIO 2: Queue đầy
┌─────────────────────────────────────────────────────────────────┐
│  Thread Pool: [T1] [T2] [T3]  (full)                           │
│  Queue:      [T4] [T5] [T6]  (full)                           │
│              ▲                                                  │
│              └── Task mới ──► REJECTED!                        │
│                               BulkheadFullException              │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tạo BulkheadRegistry

### Registry Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        BULKHEAD REGISTRY                          │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  BulkheadRegistry                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  "paymentService" ──► SemaphoreBulkhead #1              │  │
│  │                        - maxConcurrentCalls: 10          │  │
│  │                        - availableCalls: 7               │  │
│  │                                                           │  │
│  │  "userService" ─────► SemaphoreBulkhead #2               │  │
│  │                        - maxConcurrentCalls: 20          │  │
│  │                        - availableCalls: 15              │  │
│  │                                                           │  │
│  │  "asyncService" ───► ThreadPoolBulkhead #3              │  │
│  │                        - maxPoolSize: 10                 │  │
│  │                        - queueCapacity: 100               │  │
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
// SEMAPHORE BULKHEAD REGISTRY
// ═══════════════════════════════════════════════════════════════

// Cách 1: Mặc định
BulkheadRegistry registry = BulkheadRegistry.ofDefaults();

// Cách 2: Với cấu hình global
BulkheadConfig defaultConfig = BulkheadConfig.custom()
    .maxConcurrentCalls(50)
    .maxWaitDuration(Duration.ofMillis(100))
    .build();

BulkheadRegistry registry = BulkheadRegistry.of(defaultConfig);

// Cách 3: Với event listeners
BulkheadRegistry registry = BulkheadRegistry.custom()
    .withBulkheadConfig(BulkheadConfig.ofDefaults())
    .addRegistryEventConsumer(new RegistryEventConsumer<Bulkhead>() {
        @Override
        public void onEntryAddedEvent(EntryAddedEvent<Bulkhead> event) {
            System.out.println("✅ Bulkhead added: " + event.getAddedEntry().getName());
        }

        @Override
        public void onEntryRemovedEvent(EntryRemovedEvent<Bulkhead> event) {
            System.out.println("🗑️ Bulkhead removed: " + event.getRemovedEntry().getName());
        }
    })
    .build();


// ═══════════════════════════════════════════════════════════════
// THREAD POOL BULKHEAD REGISTRY
// ═══════════════════════════════════════════════════════════════

// Cách 1: Mặc định
ThreadPoolBulkheadRegistry threadPoolRegistry = ThreadPoolBulkheadRegistry.ofDefaults();

// Cách 2: Với cấu hình
ThreadPoolBulkheadConfig defaultConfig = ThreadPoolBulkheadConfig.custom()
    .maxThreadPoolSize(10)
    .coreThreadPoolSize(5)
    .queueCapacity(100)
    .build();

ThreadPoolBulkheadRegistry registry = ThreadPoolBulkheadRegistry.of(defaultConfig);
```

---

## Cấu Hình Chi Tiết

### SemaphoreBulkhead Config

| Tham số | Mặc định | Kiểu | Mô tả chi tiết |
|---------|-----------|------|-----------------|
| `maxConcurrentCalls` | 25 | int | **Số calls đồng thời tối đa** được phép |
| `maxWaitDuration` | 0ms | Duration | **Thời gian chờ tối đa** khi bulkhead đầy. 0 = từ chối ngay |
| `writableStackTraceEnabled` | true | boolean | **Có tạo stack trace** khi throw exception |

### ThreadPoolBulkhead Config

| Tham số | Mặc định | Kiểu | Mô tả chi tiết |
|---------|-----------|------|-----------------|
| `maxThreadPoolSize` | CPUs | int | **Số threads tối đa** trong pool |
| `coreThreadPoolSize` | CPUs - 1 | int | **Số core threads** (không bị terminate) |
| `queueCapacity` | 100 | int | **Dung lượng queue** để buffer tasks |
| `keepAliveDuration` | 20ms | Duration | **Thời gian** threads idle trước khi terminate |
| `writableStackTraceEnabled` | true | boolean | **Stack trace** khi throw exception |

### Ví Dụ Cấu Hình Theo Use Case

#### 1. Database Connection Pool

```java
// Bảo vệ database connection pool
BulkheadConfig databaseConfig = BulkheadConfig.custom()
    .maxConcurrentCalls(20)                          // 20 connections tối đa
    .maxWaitDuration(Duration.ofMillis(500))          // Chờ tối đa 500ms
    .writableStackTraceEnabled(false)                // Không cần stack trace
    .build();
```

#### 2. External API Calls

```java
// Giới hạn concurrent calls đến external API
BulkheadConfig apiConfig = BulkheadConfig.custom()
    .maxConcurrentCalls(10)                          // 10 concurrent requests
    .maxWaitDuration(Duration.ofSeconds(5))         // Chờ tối đa 5s
    .build();
```

#### 3. Expensive Operations

```java
// Operation tốn kém (video processing, ML inference)
BulkheadConfig expensiveConfig = BulkheadConfig.custom()
    .maxConcurrentCalls(2)                           // Chỉ 2 tasks cùng lúc
    .maxWaitDuration(Duration.ofMinutes(10))         // Chờ đến 10 phút
    .build();
```

#### 4. Fast Operations (Reject Immediately)

```java
// Operations nhanh - reject ngay nếu đầy
BulkheadConfig fastConfig = BulkheadConfig.custom()
    .maxConcurrentCalls(100)
    .maxWaitDuration(Duration.ofMillis(0))           // Không chờ!
    .build();
```

### ThreadPoolBulkhead Sizing Guidelines

```java
// ═══════════════════════════════════════════════════════════════
// CPU-BOUND TASKS
// ═══════════════════════════════════════════════════════════════

ThreadPoolBulkheadConfig cpuBoundConfig = ThreadPoolBulkheadConfig.custom()
    .maxThreadPoolSize(Runtime.getRuntime().availableProcessors())
    .coreThreadPoolSize(Runtime.getRuntime().availableProcessors())
    .queueCapacity(100)
    .build();

// Ví dụ: Image processing, Encryption, Data compression


// ═══════════════════════════════════════════════════════════════
// I/O-BOUND TASKS
// ═══════════════════════════════════════════════════════════════

ThreadPoolBulkheadConfig ioBoundConfig = ThreadPoolBulkheadConfig.custom()
    .maxThreadPoolSize(100)                          // Nhiều hơn CPUs
    .coreThreadPoolSize(50)                          // Core threads
    .queueCapacity(500)                              // Lớn hơn queue
    .keepAliveDuration(Duration.ofSeconds(60))        // Timeout lâu hơn
    .build();

// Ví dụ: API calls, Database queries, File I/O


// ═══════════════════════════════════════════════════════════════
// MIXED TASKS
// ═══════════════════════════════════════════════════════════════

ThreadPoolBulkheadConfig mixedConfig = ThreadPoolBulkheadConfig.custom()
    .maxThreadPoolSize(50)                           // 2-4x CPUs
    .coreThreadPoolSize(25)                          // 1-2x CPUs
    .queueCapacity(200)
    .keepAliveDuration(Duration.ofSeconds(30))
    .build();
```

---

## Decorate Functional Interface

### Decorator Pattern Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    SEMAPHORE BULKHEAD DECORATOR                    │
└─────────────────────────────────────────────────────────────────┘

                    ┌─────────────────┐
                    │      User       │
                    └────────┬────────┘
                             │
                             │ call()
                             ▼
                    ┌─────────────────┐
                    │   Semaphore     │ ◄── Decorator
                    │                 │
                    │ acquire() ──► permit available?              │
                    │                 │
                    │    │           │
                    │    │ YES ──► execute()
                    │    │                 │
                    │    │ NO ──► wait() / reject
                    │                 │
                    └────────┬────────┘
                             │
                             │ release()
                             ▼
                    ┌─────────────────┐
                    │    Service      │
                    └─────────────────┘
```

### SemaphoreBulkhead Decorators

```java
// ═══════════════════════════════════════════════════════════════
// 1. SUPPLIER
// ═══════════════════════════════════════════════════════════════

Bulkhead bulkhead = Bulkhead.of("myService", config);

Supplier<String> limitedSupplier = Bulkhead
    .decorateSupplier(bulkhead, () -> "result");

String result = limitedSupplier.get();


// ═══════════════════════════════════════════════════════════════
// 2. CALLABLE
// ═══════════════════════════════════════════════════════════════

Callable<String> limitedCallable = Bulkhead
    .decorateCallable(bulkhead, () -> service.call());


// ═══════════════════════════════════════════════════════════════
// 3. RUNNABLE
// ═══════════════════════════════════════════════════════════════

Runnable limitedRunnable = Bulkhead
    .decorateRunnable(bulkhead, () -> {
        // operation
    });


// ═══════════════════════════════════════════════════════════════
// 4. CONSUMER
// ═══════════════════════════════════════════════════════════════

Consumer<String> limitedConsumer = Bulkhead
    .decorateConsumer(bulkhead, (input) -> {
        // process input
    });


// ═══════════════════════════════════════════════════════════════
// 5. FUNCTION
// ═══════════════════════════════════════════════════════════════

Function<String, Result> limitedFunction = Bulkhead
    .decorateFunction(bulkhead, (input) -> {
        return service.process(input);
    });
```

### ThreadPoolBulkhead Decorators

```java
// ═══════════════════════════════════════════════════════════════
// THREAD POOL BULKHEAD - CHỈ HỖ TRỢ COMPLETIONSTAGE
// ═══════════════════════════════════════════════════════════════

ThreadPoolBulkheadConfig config = ThreadPoolBulkheadConfig.custom()
    .maxThreadPoolSize(10)
    .coreThreadPoolSize(5)
    .queueCapacity(20)
    .build();

ThreadPoolBulkhead bulkhead = ThreadPoolBulkhead.of("asyncService", config);

// Execute Supplier - trả về CompletionStage
CompletionStage<String> future = ThreadPoolBulkhead
    .executeSupplier(bulkhead, () -> service.asyncCall());

// Xử lý kết quả
future.thenAccept(result -> {
    System.out.println("Result: " + result);
}).exceptionally(ex -> {
    if (ex.getCause() instanceof BulkheadFullException) {
        return handleBulkheadFull();
    }
    return handleOtherError(ex);
});


// Decorate CompletionStage
CompletionStage<String> decorated = ThreadPoolBulkhead
    .decorateCompletionStage(bulkhead, () -> service.asyncCall());
```

### Sử Dụng Với Try Monad

```java
// ═══════════════════════════════════════════════════════════════
// VÍ DỤ CƠ BẢN
// ═══════════════════════════════════════════════════════════════

Supplier<String> limited = Bulkhead
    .decorateSupplier(bulkhead, () -> service.call());

String result = Try.of(limited)
    .recover(BulkheadFullException.class, e -> {
        logger.warn("Bulkhead full, returning fallback");
        return "bulkhead_fallback";
    })
    .get();


// ═══════════════════════════════════════════════════════════════
// VÍ DỤ VỚI CHAINING
// ═══════════════════════════════════════════════════════════════

Supplier<User> fetchUser = Bulkhead
    .decorateSupplier(userBulkhead, () -> userService.getUser(id));

Supplier<List<Order>> fetchOrders = Bulkhead
    .decorateSupplier(orderBulkhead, () -> orderService.getOrders(userId));

// Chain các operations
String dashboard = Try.of(fetchUser)
    .map(user -> "<h1>Hello " + user.getName() + "</h1>")
    .flatMap(html -> Try.of(() -> html + fetchOrders.get()))
    .recover(e -> "<h1>Error</h1>")
    .get();
```

---

## Xử Lý Events Chi Tiết

### Event Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    BULKHEAD EVENT FLOW                         │
└─────────────────────────────────────────────────────────────────┘

                    ┌─────────────────┐
                    │   Bulkhead      │
                    └────────┬────────┘
                             │
                    ┌────────┴────────┐
                    │                 │
                    ▼                 ▼
            ┌───────────┐     ┌───────────┐
            │ PERMITTED │     │ REJECTED │
            │ EVENT    │     │ EVENT    │
            └─────┬─────┘     └─────┬─────┘
                  │                 │
                  ▼                 ▼
          ┌───────────┐     ┌───────────┐
          │ Call      │     │ Log warn │
          │ executed  │     │ Alert    │
          └─────┬─────┘     └───────────┘
                │
                ▼
          ┌───────────┐
          │ FINISHED │
          │ EVENT   │
          └───────────┘
```

### Các Loại Events

```java
// ═══════════════════════════════════════════════════════════════
// 1. CALL PERMITTED - Khi call được phép thực thi
// ═══════════════════════════════════════════════════════════════

bulkhead.getEventPublisher()
    .onCallPermitted(event -> {
        String name = event.getBulkheadName();
        Duration duration = event.getElapsedDuration();

        logger.debug("✅ {}: call permitted after {}ms",
            name,
            duration.toMillis());

        metrics.record("bulkhead.permitted", name);
    });


// ═══════════════════════════════════════════════════════════════
// 2. CALL REJECTED - Khi call bị từ chối
// ═══════════════════════════════════════════════════════════════

bulkhead.getEventPublisher()
    .onCallRejected(event -> {
        String name = event.getBulkheadName();

        logger.warn("❌ {}: call rejected - bulkhead full",
            name);

        // Alert
        alertService.sendAlert(
            "Bulkhead Rejected",
            name + " is rejecting calls"
        );

        metrics.record("bulkhead.rejected", name);
    });


// ═══════════════════════════════════════════════════════════════
// 3. CALL FINISHED - Khi call hoàn thành
// ═══════════════════════════════════════════════════════════════

bulkhead.getEventPublisher()
    .onCallFinished(event -> {
        Duration duration = event.getElapsedDuration();

        logger.debug("📋 {}: call finished in {}ms",
            event.getBulkheadName(),
            duration.toMillis());

        metrics.record("bulkhead.finished", event.getBulkheadName());
    });


// ═══════════════════════════════════════════════════════════════
// 4. ALL EVENTS
// ═══════════════════════════════════════════════════════════════

bulkhead.getEventPublisher()
    .onEvent(event -> {
        BulkheadEventType type = event.getEventType();

        switch (type) {
            case CALL_PERMITTED:
                handlePermitted(event);
                break;
            case CALL_REJECTED:
                handleRejected(event);
                break;
            case CALL_FINISHED:
                handleFinished(event);
                break;
        }
    });
```

### ThreadPoolBulkhead Events

```java
// ═══════════════════════════════════════════════════════════════
// THREAD POOL BULKHEAD EVENTS
// ═══════════════════════════════════════════════════════════════

bulkhead.getEventPublisher()
    .onCallPermitted(event -> {
        logger.debug("ThreadPool {}: task permitted",
            event.getBulkheadName());
    });

bulkhead.getEventPublisher()
    .onCallRejected(event -> {
        logger.warn("ThreadPool {}: task rejected - queue full",
            event.getBulkheadName());
    });

bulkhead.getEventPublisher()
    .onCallFinished(event -> {
        logger.debug("ThreadPool {}: task finished",
            event.getBulkheadName());
    });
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
│   1. BULKHEAD (Đầu tiên)                                     │
│      - Giới hạn concurrent calls                               │
│      - Nếu đầy → reject ngay → không gọi gì cả                   │
│                                                                 │
│   2. RATE LIMITER                                              │
│      - Giới hạn calls/giây                                     │
│      - Nếu vượt limit → wait/reject                           │
│                                                                 │
│   3. CIRCUIT BREAKER                                          │
│      - Kiểm tra circuit state                                   │
│      - Nếu OPEN → reject                                       │
│                                                                 │
│   4. RETRY (Cuối cùng)                                        │
│      - Thực hiện call + retry nếu fail                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Code Example

```java
// Tạo các decorators
Bulkhead bulkhead = Bulkhead.ofDefaults("service");
RateLimiter rateLimiter = RateLimiter.ofDefaults("service");
CircuitBreaker circuitBreaker = CircuitBreaker.ofDefaults("service");
Retry retry = Retry.ofDefaults("service");

// Thực hiện call
Supplier<String> operation = () -> service.call();

// Stack decorators
Supplier<String> protected = Decorators.ofSupplier(operation)
    .withBulkhead(bulkhead)                    // 1. Giới hạn concurrency
    .withRateLimiter(rateLimiter)              // 2. Giới hạn rate
    .withCircuitBreaker(circuitBreaker)       // 3. Bảo vệ against failures
    .withRetry(retry)                         // 4. Retry khi cần
    .decorate();

// Thực thi với fallbacks
String result = Try.of(protected)
    .recover(BulkheadFullException.class, e -> "bulkhead_fallback")
    .recover(RequestNotPermitted.class, e -> "rate_limit_fallback")
    .recover(CallNotPermittedException.class, e -> "circuit_open_fallback")
    .recover(MaxRetriesExceededException.class, e -> "retry_exhausted")
    .get();
```

---

## Các Ví Dụ Thực Tế Chi Tiết

### Ví Dụ 1: Microservices Với Bulkhead Isolation

```java
// ═══════════════════════════════════════════════════════════════
// MỖI SERVICE CÓ BULKHEAD RIÊNG
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class IsolatedServiceClient {

    private final Bulkhead userServiceBulkhead;
    private final Bulkhead orderServiceBulkhead;
    private final Bulkhead paymentServiceBulkhead;
    private final Bulkhead notificationServiceBulkhead;

    public IsolatedServiceClient() {
        // User Service - Critical
        this.userServiceBulkhead = Bulkhead.of("userService",
            BulkheadConfig.custom()
                .maxConcurrentCalls(20)
                .maxWaitDuration(Duration.ofSeconds(5))
                .build());

        // Order Service - Medium priority
        this.orderServiceBulkhead = Bulkhead.of("orderService",
            BulkheadConfig.custom()
                .maxConcurrentCalls(50)
                .maxWaitDuration(Duration.ofSeconds(10))
                .build());

        // Payment Service - Very Critical
        this.paymentServiceBulkhead = Bulkhead.of("paymentService",
            BulkheadConfig.custom()
                .maxConcurrentCalls(10)
                .maxWaitDuration(Duration.ofSeconds(2))
                .build());

        // Notification Service - Low priority
        this.notificationServiceBulkhead = Bulkhead.of("notificationService",
            BulkheadConfig.custom()
                .maxConcurrentCalls(100)
                .maxWaitDuration(Duration.ZERO)  // Reject immediately
                .build());
    }

    // ═══════════════════════════════════════════════════════════
    // USER SERVICE
    // ═══════════════════════════════════════════════════════════

    public Optional<User> getUser(String userId) {
        Supplier<Optional<User>> operation = () ->
            Optional.ofNullable(userServiceClient.getUser(userId));

        Supplier<Optional<User>> limited = Decorators.ofSupplier(operation)
            .withBulkhead(userServiceBulkhead)
            .decorate();

        return Try.of(limited)
            .recover(e -> {
                log.warn("User service failed", e);
                return Optional.empty();
            })
            .get();
    }

    // ═══════════════════════════════════════════════════════════
    // ORDER SERVICE
    // ═══════════════════════════════════════════════════════════

    public List<Order> getOrders(String userId) {
        Supplier<List<Order>> operation = () ->
            orderServiceClient.getOrders(userId);

        Supplier<List<Order>> limited = Decorators.ofSupplier(operation)
            .withBulkhead(orderServiceBulkhead)
            .decorate();

        return Try.of(limited)
            .recover(e -> {
                log.warn("Order service failed", e);
                return Collections.emptyList();
            })
            .get();
    }

    // ═══════════════════════════════════════════════════════════
    // PAYMENT SERVICE
    // ═══════════════════════════════════════════════════════════

    public PaymentResult processPayment(Payment payment) {
        Supplier<PaymentResult> operation = () ->
            paymentServiceClient.charge(payment.getAmount());

        Supplier<PaymentResult> limited = Decorators.ofSupplier(operation)
            .withBulkhead(paymentServiceBulkhead)
            .decorate();

        return Try.of(limited)
            .recover(BulkheadFullException.class, e -> {
                log.error("Payment service overloaded", e);
                return PaymentResult.declined("Service busy");
            })
            .get();
    }

    // ═══════════════════════════════════════════════════════════
    // NOTIFICATION SERVICE - Best effort
    // ═══════════════════════════════════════════════════════════

    public void sendNotification(String message) {
        Runnable operation = () ->
            notificationServiceClient.send(message);

        Runnable limited = Decorators.ofRunnable(operation)
            .withBulkhead(notificationServiceBulkhead)
            .decorate();

        // Fire and forget - không chờ
        Try.run(limited)
            .onFailure(e -> log.warn("Notification failed: {}", e.getMessage()));
    }
}
```

### Ví Dụ 2: Database Connection Pool Protection

```java
// ═══════════════════════════════════════════════════════════════
// BẢO VỆ DATABASE CONNECTION POOL
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class BulkheadDatabaseService {

    private final Bulkhead bulkhead;
    private final JdbcTemplate jdbcTemplate;

    public BulkheadDatabaseService(DataSource dataSource) {
        this.jdbcTemplate = new JdbcTemplate(dataSource);

        // Cấu hình bulkhead theo connection pool size
        HikariConfig config = new HikariConfig();
        int poolSize = config.getMaximumPoolSize();

        this.bulkhead = Bulkhead.of("database",
            BulkheadConfig.custom()
                .maxConcurrentCalls(poolSize)              // = connection pool size
                .maxWaitDuration(Duration.ofMillis(500))   // Short wait
                .writableStackTraceEnabled(false)
                .build());
    }

    // ═══════════════════════════════════════════════════════════
    // QUERIES VỚI BULKHEAD
    // ═══════════════════════════════════════════════════════════

    public Optional<User> findUserById(Long id) {
        Supplier<List<User>> operation = () ->
            jdbcTemplate.query(
                "SELECT * FROM users WHERE id = ?",
                (rs, rowNum) -> mapUser(rs),
                id
            );

        Supplier<List<User>> limited = Decorators.ofSupplier(operation)
            .withBulkhead(bulkhead)
            .decorate();

        return Try.of(limited)
            .map(users -> users.isEmpty() ? Optional.empty() : Optional.of(users.get(0)))
            .recover(e -> {
                log.error("Database query failed", e);
                return Optional.empty();
            })
            .get();
    }

    public void updateUser(User user) {
        Runnable operation = () ->
            jdbcTemplate.update(
                "UPDATE users SET name = ? WHERE id = ?",
                user.getName(), user.getId()
            );

        Runnable limited = Decorators.ofRunnable(operation)
            .withBulkhead(bulkhead)
            .decorate();

        Try.run(limited)
            .onFailure(e -> log.error("Database update failed", e))
            .get();
    }

    private User mapUser(ResultSet rs) throws SQLException {
        return User.builder()
            .id(rs.getLong("id"))
            .name(rs.getString("name"))
            .email(rs.getString("email"))
            .build();
    }
}
```

### Ví Dụ 3: Async Processing Với ThreadPoolBulkhead

```java
// ═══════════════════════════════════════════════════════════════
// ASYNC PROCESSING VỚI THREAD POOL BULKHEAD
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class AsyncProcessingService {

    private final ThreadPoolBulkhead bulkhead;

    public AsyncProcessingService() {
        this.bulkhead = ThreadPoolBulkhead.of("asyncProcessor",
            ThreadPoolBulkheadConfig.custom()
                .maxThreadPoolSize(10)
                .coreThreadPoolSize(5)
                .queueCapacity(100)
                .keepAliveDuration(Duration.ofSeconds(30))
                .build());

        // Events
        setupEventListeners();
    }

    private void setupEventListeners() {
        bulkhead.getEventPublisher()
            .onCallRejected(event -> {
                log.error("❌ {}: task rejected - queue full",
                    event.getBulkheadName());
            });
    }

    // ═══════════════════════════════════════════════════════════
    // PARALLEL TASKS
    // ═══════════════════════════════════════════════════════════

    public CompletableFuture<Dashboard> buildDashboard(String userId) {
        // Fetch user
        CompletionStage<User> userFuture = ThreadPoolBulkhead
            .executeSupplier(bulkhead,
                () -> userService.getUser(userId));

        // Fetch orders
        CompletionStage<List<Order>> ordersFuture = ThreadPoolBulkhead
            .executeSupplier(bulkhead,
                () -> orderService.getOrders(userId));

        // Fetch recommendations
        CompletionStage<List<Product>> recsFuture = ThreadPoolBulkhead
            .executeSupplier(bulkhead,
                () -> recommendationService.getRecommendations(userId));

        // Combine all
        return CompletableFuture.allOf(
            toCompletable(userFuture),
            toCompletable(ordersFuture),
            toCompletable(recsFuture)
        ).thenApply(v -> {
            User user = toCompletable(userFuture).join();
            List<Order> orders = toCompletable(ordersFuture).join();
            List<Product> recs = toCompletable(recsFuture).join();

            return new Dashboard(user, orders, recs);
        }).exceptionally(ex -> {
            log.error("Dashboard building failed", ex);
            return Dashboard.empty();
        });
    }

    // ═══════════════════════════════════════════════════════════
    // BATCH PROCESSING
    // ═══════════════════════════════════════════════════════════

    public CompletionStage<List<ProcessResult>> processBatch(
            List<WorkItem> items) {

        List<CompletionStage<ProcessResult>> futures = items.stream()
            .map(item -> ThreadPoolBulkhead
                .executeSupplier(bulkhead, () -> processItem(item)))
            .collect(Collectors.toList());

        return CompletableFuture.allOf(
            futures.stream()
                .map(this::toCompletable)
                .toArray(CompletableFuture[]::new)
        ).thenApply(v -> futures.stream()
            .map(this::toCompletable)
            .map(CompletableFuture::join)
            .collect(Collectors.toList()));
    }

    private <T> CompletableFuture<T> toCompletable(CompletionStage<T> stage) {
        return stage.toCompletableFuture();
    }

    private ProcessResult processItem(WorkItem item) {
        // Process logic
        return new ProcessResult(item.getId(), true);
    }
}
```

### Ví Dụ 4: Monitoring Dashboard

```java
// ═══════════════════════════════════════════════════════════════
// MONITORING DASHBOARD
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class BulkheadMonitoringService {

    private final BulkheadRegistry bulkheadRegistry;
    private final MeterRegistry meterRegistry;

    public BulkheadMonitoringService(
            BulkheadRegistry bulkheadRegistry,
            MeterRegistry meterRegistry) {
        this.bulkheadRegistry = bulkheadRegistry;
        this.meterRegistry = meterRegistry;

        setupMetrics();
    }

    private void setupMetrics() {
        bulkheadRegistry.getAllBulkheads().forEach(bulkhead -> {
            String name = bulkhead.getName();

            // Gauge cho available calls
            Gauge.builder("bulkhead.available", bulkhead,
                    b -> b.getMetrics().getAvailableConcurrentCalls())
                .tag("name", name)
                .description("Available concurrent calls")
                .register(meterRegistry);

            // Gauge cho max calls
            Gauge.builder("bulkhead.max", bulkhead,
                    b -> b.getMetrics().getMaxConcurrentCalls())
                .tag("name", name)
                .description("Maximum concurrent calls")
                .register(meterRegistry);

            // Counter cho rejected calls
            bulkhead.getEventPublisher()
                .onCallRejected(event -> {
                    Counter.builder("bulkhead.rejected.total")
                        .tag("name", name)
                        .register(meterRegistry)
                        .increment();
                });
        });
    }

    @GetMapping("/api/bulkhead/status")
    public List<BulkheadStatus> getAllStatuses() {
        return bulkheadRegistry.getAllBulkheads().stream()
            .map(b -> new BulkheadStatus(
                b.getName(),
                b.getMetrics().getAvailableConcurrentCalls(),
                b.getMetrics().getMaxConcurrentCalls()
            ))
            .collect(Collectors.toList());
    }
}

record BulkheadStatus(
    String name,
    long availableCalls,
    long maxCalls
) {}
```

---

## Các Lỗi Thường Gặp

### 1. maxConcurrentCalls Quá Nhỏ

```java
// ❌ SAI: Quá nhỏ - throughput thấp
BulkheadConfig.of(1);  // Chỉ 1 concurrent call!

// ✅ ĐÚNG: Dựa trên downstream capacity
BulkheadConfig.custom()
    .maxConcurrentCalls(50)  // Theo connection pool size
    .build();
```

### 2. maxWaitDuration Quá Ngắn

```java
// ❌ SAI: Không đủ thời gian chờ
.maxWaitDuration(Duration.ofMillis(10))  // Quá ngắn!

// ✅ ĐÚNG: Đủ thời gian cho operation
.maxWaitDuration(Duration.ofSeconds(5))  // Hợp lý
```

### 3. ThreadPoolBulkhead Queue Quá Nhỏ

```java
// ❌ SAI: Queue quá nhỏ - reject sớm
ThreadPoolBulkheadConfig.custom()
    .queueCapacity(10)  // Quá nhỏ!
    .build();

// ✅ ĐÚNG: Queue đủ lớn
ThreadPoolBulkheadConfig.custom()
    .queueCapacity(500)  // Hoặc Unlimited
    .build();
```

### 4. Không Có Fallback

```java
// ❌ SAI: Không handle BulkheadFullException
String result = Bulkhead.decorateSupplier(bulkhead, operation).get();

// ✅ ĐÚNG: Luôn có fallback
String result = Try.of(() ->
        Bulkhead.decorateSupplier(bulkhead, operation).get())
    .recover(BulkheadFullException.class, e -> "bulkhead_fallback")
    .get();
```

### 5. Quên Release (Không Xảy Ra Với Resilience4j)

```java
// ✅ Resilience4j tự động release
// Không cần lo như với Semaphore thuần

Bulkhead.decorateSupplier(bulkhead, () -> service.call())
    .get();  // Tự động release khi hoàn thành
```

---

## Best Practices Chi Tiết

### 1. Sizing Bulkhead

```
┌─────────────────────────────────────────────────────────────────┐
│                    BULKHEAD SIZING GUIDELINES                     │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  Resource Type           │  Recommended maxConcurrentCalls         │
├─────────────────────────────────────────────────────────────────┤
│  Database connections   │  = connection pool size              │
│  External API calls      │  Theo API limit / 2                  │
│  File I/O              │  CPUs × 2-4                          │
│  CPU tasks             │  CPUs                                │
│  Memory operations      │  10-20                               │
│  Network I/O           │  50-100 (I/O bound)                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2. maxWaitDuration

```
┌─────────────────────────────────────────────────────────────────┐
│                  MAX WAIT DURATION GUIDELINES                    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  Operation Type       │  Recommended maxWaitDuration              │
├─────────────────────────────────────────────────────────────────┤
│  Fast (< 100ms)      │  0-500ms (reject immediately/little wait)│
│  Medium (100ms-1s)   │  1-5s                                    │
│  Slow (> 1s)         │  10-60s                                  │
│  Background jobs     │  Duration.ofLong.MAX_VALUE (wait forever) │
└─────────────────────────────────────────────────────────────────┘
```

### 3. Monitoring Checklist

```java
// Luôn đăng ký these events:
bulkhead.getEventPublisher()
    .onCallRejected(event -> {
        // Alert ngay
        alertService.send(
            "Bulkhead Alert",
            event.getBulkheadName() + " is rejecting calls"
        );
    });

bulkhead.getEventPublisher()
    .onCallFinished(event -> {
        // Metrics
        metrics.record(
            "bulkhead.duration",
            event.getElapsedDuration()
        );
    });
```

### 4. Checklist Trước Khi Deploy

- [ ] Đặt maxConcurrentCalls theo downstream capacity
- [ ] Đặt maxWaitDuration phù hợp với operation type
- [ ] Monitor rejected calls
- [ ] Có fallback khi bulkhead đầy
- [ ] Test với concurrent load
- [ ] Đặt tên có ý nghĩa
- [ ] Document limits cho team

---

## Tóm Tắt

### Các Khái Niệm Quan Trọng

| Khái niệm | Mô tả |
|-----------|--------|
| **Bulkhead** | Pattern giới hạn concurrent executions |
| **SemaphoreBulkhead** | Dùng Semaphore, cho sync operations |
| **ThreadPoolBulkhead** | Dùng Thread Pool + Queue, cho async |
| **maxConcurrentCalls** | Số calls đồng thời tối đa |
| **maxWaitDuration** | Thời gian chờ khi đầy |
| **BulkheadFullException** | Exception khi bulkhead đầy |

### So Sánh

| Aspect | SemaphoreBulkhead | ThreadPoolBulkhead |
|--------|-------------------|-------------------|
| Thread management | Caller's thread | Bulkhead's threads |
| Async | Cần handle thủ công | Native support |
| Backpressure | Reject ngay | Queue-based |
| Latency | Thấp hơn | Cao hơn (queue) |
| Use case | Sync operations | Async/Future |

---

## Liên Kết

- [Phần 1: Giới thiệu](../00-gioi-thieu.md)
- [Phần 2: Circuit Breaker](../01-circuit-breaker.md)
- [Phần 3: Retry](../02-retry.md)
- [Phần 4: Rate Limiter](../03-rate-limiter.md)
- [Phần 6: TimeLimiter](../05-timelimiter.md)
- [Phần 7: Cache](../06-cache.md)
