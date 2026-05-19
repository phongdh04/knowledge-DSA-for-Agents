# Tài Liệu Resilience4j - Phần 2: Circuit Breaker

## Mục Lục
1. [Circuit Breaker Là Gì? (Giải Thích Đơn Giản)](#circuit-breaker-là-gì-giải-thích-đơn-giản)
2. [Tại Sao Cần Circuit Breaker?](#tại-sao-cần-circuit-breaker)
3. [Mô Hình Trạng Thái Chi Tiết](#mô-hình-trạng-thái-chi-tiết)
4. [Cơ Chế Sliding Window](#cơ-chế-sliding-window)
5. [Ngưỡng Failure Rate và Slow Call Rate](#ngưỡng-failure-rate-và-slow-call-rate)
6. [Thread Safety](#thread-safety)
7. [Tạo CircuitBreakerRegistry](#tạo-circuitbreakerregistry)
8. [Cấu Hình Chi Tiết](#cấu-hình-chi-tiết)
9. [Decorate Functional Interface](#decorate-functional-interface)
10. [Xử Lý Events](#xử-lý-events)
11. [Ví Dụ Thực Tế Chi Tiết](#ví-dụ-thực-tế-chi-tiết)
    - [Ví Dụ 1: Bảo Vệ External API Call](#ví-dụ-1-bảo-vệ-external-api-call)
    - [Ví Dụ 2: Kết Hợp Nhiều Decorators](#ví-dụ-2-kết-hợp-nhiều-decorators)
    - [Ví Dụ 3: Sử Dụng Trong Controller](#ví-dụ-3-sử-dụng-trong-controller)
    - [Ví Dụ 4: Với HTTP Client (RestTemplate/Feign)](#ví-dụ-4-với-http-client-resttemplatefeign)
    - [Ví Dụ 5: Với Database (JDBC/JPA)](#ví-dụ-5-với-database-jdbcjpa)
    - [Ví Dụ 6: Với CompletableFuture (Async)](#ví-dụ-6-với-completablefuture-async)
    - [Ví Dụ 7: Với Spring Boot Actuator (Monitoring)](#ví-dụ-7-với-spring-boot-actuator-monitoring)
    - [Ví Dụ 8: Dynamic Configuration](#ví-dụ-8-dynamic-configuration-thay-đổi-config-runtime)
    - [Ví Dụ 9: Với Kotlin Coroutines](#ví-dụ-9-với-kotlin-coroutines)
    - [Ví Dụ 10: Với Testing (JUnit)](#ví-dụ-10-với-testing-junit)
    - [Ví Dụ 11: Multiple Circuit Breakers](#ví-dụ-11-multiple-circuit-breakers-quản-lý-nhiều-cb)
    - [Ví Dụ 12: Graceful Degradation](#ví-dụ-12-graceful-degradation-hạ-cấp-graceful)
    - [Ví Dụ 13: Circuit Breaker Cho Từng Loại Exception](#ví-dụ-13-circuit-breaker-cho-từng-loại-exception)
    - [Ví Dụ 14: Health Check Endpoint](#ví-dụ-14-health-check-endpoint-với-circuit-breaker-status)
    - [Ví Dụ 15: Circuit Breaker Cho Kafka/Messaging](#ví-dụ-15-circuit-breaker-cho-kafkamessaging)
12. [Các Lỗi Thường Gặp](#các-lỗi-thường-gặp)
13. [Best Practices](#best-practices)

---

## Circuit Breaker Là Gì? (Giải Thích Đơn Giản)

### 🍜 Tưởng Tượng Như Thế Này

Hãy tưởng tượng bạn đang gọi món ở một nhà hàng:

| Tình Huống Thực Tế | Tương Đương Trong Code |
|---------------------|-------------------------|
| Bạn gọi món | Gọi API/service |
| Nhà bếp đang bận, món ăn chậm | Service đang chậm hoặc lỗi |
| Bạn tiếp tục gọi đi gọi lại | Retry liên tục |
| Nhà bếp càng bận hơn, món càng chậm | Hệ thống bị quá tải (overload) |
| Bạn ngồi đợi, không gọi nữa | **Circuit Breaker MỞ** |
| Đợi một lúc, thử lại lần | **Circuit Breaker HALF-OPEN** |
| Món ngon trở lại | **Circuit Breaker ĐÓNG** |

### Định Nghĩa Kỹ Thuật

> **Circuit Breaker** là một **pattern (mẫu thiết kế)** giúp ngăn chặn **cascading failures** (thất bại dây chuyền) trong hệ thống phân tán.

### Nó Hoạt Động Như Thế Nào?

```
┌─────────────────────────────────────────────────────────────────┐
│                    KHÔNG CÓ CIRCUIT BREAKER                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   User ──► API ──► Service A ──► Service B ──► Database        │
│     │                                    │                       │
│     │   ○ ○ ○ (gọi liên tục)            │                       │
│     │   ○ ○ ○                            │                       │
│     │   ○ ○ ○ ────► FAIL ────► OVERLOAD  │                       │
│     │                                    │                       │
│     │   ○ ○ ○ ────► TIMEOUT              │                       │
│     │                                    │                       │
│     ▼                                    ▼                       │
│   User chờ lâu, có thể crash      Database bị quá tải          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    CÓ CIRCUIT BREAKER                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   User ──► API ──► Service A ──► Service B ──► Database        │
│     │              │           │                │                │
│     │              │           │    [Circuit    │                │
│     │              │           │     Breaker]   │                │
│     │              │           │                │                │
│     │   ○ ○ ○ ────► SUCCESS   │                │                │
│     │   ○ ○ ○ ────► SUCCESS   │                │                │
│     │   ○ ○ ○ ────► SUCCESS   │                │                │
│     │   ○ ○ ○ ────► FAIL ────►│FAIL  │                │
│     │   ○ ○ ○ ────► FAIL ────►│FAIL  │                │
│     │   ○ ○ ○ ────► FAIL ────►│FAIL  │                │
│     │              │           │                │                │
│     │              ▼           ▼                │                │
│     │        [CIRCUIT OPEN] ────► CallNotPermittedException      │
│     │              │                                        │
│     │              │ (đợi 1 lúc...)                          │
│     │              ▼                                        │
│     │        [CIRCUIT HALF-OPEN] ────► Thử 1-2 call           │
│     │              │                                        │
│     │              ▼                                        │
│     │        [CIRCUIT CLOSED] ────► Quay lại bình thường     │
│     │                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tại Sao Cần Circuit Breaker?

### 1. Ngăn Chặn Cascading Failures (Thất Bại Dây Chuyền)

```
❌ KHÔNG CÓ Circuit Breaker:

   Request 1 ──► Service A ──► Service B ──► Service C (CRASH)
        │              │              │
        │              │              └─► XONG - nhưng mất 30s
        │              │
        │              └─► XONG - nhưng mất 20s
        │
        └─► Timeout sau 10s - FAILED

   Hệ quả:
   - Service A tiếp tục nhận request
   - Mỗi request tạo 1 connection đến Service B
   - Service B bị quá tải vì quá nhiều pending requests
   - Service C cũng bị quá tải
   → Toàn bộ hệ thống có thể SẬP
```

```
✅ CÓ Circuit Breaker:

   Request 1 ──► Service A ──► Service B ──► Service C (CRASH)
        │              │              │
        │              │              └─► FAIL ❌
        │              │
        │              └─► FAIL ❌
        │
        └─► FAIL ❌ (ngay lập tức, không gọi Service B/C)

   Sau 3 failures liên tiếp:
   → Circuit OPEN (từ chối tất cả requests)
   → Service A KHÔNG gọi Service B/C nữa
   → Hệ thống vẫn hoạt động với các chức năng khác
```

### 2. Bảo Vệ Hệ Thống Khỏi Overload

```
Không có Circuit Breaker:                Có Circuit Breaker:

│                                    │
│  Requests                          │  Requests
│     │                              │     │
│  1000│    ╭──╮                     │  1000│    ╭──╮
│   800│    │  │  ╭──╮              │   800│    │  │  ╭──╮
│      │    │  │  │  │  ╭──╮        │      │    │  │  │  │  ╭──╮
│      │    │  │  │  │  │  │        │      │    │  │  │  │  │  │
│   ───┴────┴──┴──┴──┴──┴──┴──     │   ───┴────┴──┴──┴──┴──┴──┴──
│         Thời gian                       Thời gian
│                                       
│  Quá tải → Timeout → Failures       Fast fail → Circuit opens
│  → Càng nhiều retries                → Bảo vệ backend
```

### 3.Cho Phép Backend Phục Hồi

```
Timeline với Circuit Breaker:

T=0    │ Service B bắt đầu có vấn đề
       │
T=1-3  │ Circuit ghi nhận 3 failures liên tiếp
       │
T=4    │ Circuit OPEN - ngừng gọi Service B
       │ Service B được nghỉ ngơi, không có thêm requests
       │
T=4-60 │ Chờ 60 giây (waitDurationInOpenState)
       │
T=60   │ Circuit chuyển sang HALF_OPEN
       │ Cho phép 3 requests thử nghiệm
       │
T=60-62│ 3 requests thử nghiệm được gửi
       │ Service B phục hồi → SUCCESS
       │
T=63   │ Circuit CLOSED - hoạt động bình thường
```

---

## Mô Hình Trạng Thái Chi Tiết

### 6 Trạng Thái Của Circuit Breaker

```
┌──────────────────────────────────────────────────────────────────────┐
│                        CIRCUIT BREAKER STATES                        │
└──────────────────────────────────────────────────────────────────────┘

    ┌────────────────────────────────────────────────────────────┐
    │                    3 TRẠNG THÁI CHÍNH                      │
    └────────────────────────────────────────────────────────────┘

    ┌─────────────┐          ┌─────────────┐          ┌─────────────┐
    │             │          │             │          │             │
    │   CLOSED    │────────►│    OPEN     │────────►│  HALF_OPEN  │
    │             │  Mở khi │             │  Chờ    │             │
    │ (Bình thường)│ failure │ (Từ chối)  │ xong     │ (Thử nghiệm)│
    │             │  rate >  │             │          │             │
    │  ✅ Tất cả  │  ngưỡng  │  ❌ Từ chối │          │  ⚠️ Cho     │
    │  requests   │          │  requests   │          │  phép một   │
    │  được thực  │          │  mới        │          │  số requests│
    │  thiện      │          │             │          │             │
    └─────────────┘          └─────────────┘          └─────────────┘
           ▲                       │                       │
           │                       │                       │
           │                       │                       │
           │        ┌─────────────┴─────────────┐          │
           │        │                           │          │
           │        ▼                           ▼          │
           │   ┌─────────┐               ┌─────────┐     │
           │   │ SUCCESS │               │ FAILURE │     │
           │   │ (thành  │               │ (thất   │     │
           │   │  công)  │               │  bại)   │     │
           │   └────┬────┘               └────┬────┘     │
           │        │                          │          │
           └────────┴──────────────────────────┘          │
                                                         │
                                                         ▼
    ┌────────────────────────────────────────────────────────────┐
    │                    3 TRẠNG THÁI ĐẶC BIỆT                    │
    └────────────────────────────────────────────────────────────┘

    ┌─────────────┐          ┌────────────────┐      ┌─────────────┐
    │ METRICS     │          │    DISABLED    │      │  FORCED     │
    │ ONLY        │          │                │      │  _OPEN      │
    │             │          │                │      │             │
    │ Cho phép    │          │ Tắt hoàn toàn │      │ Mở cưỡng    │
    │ tất cả      │          │ Circuit        │      │ ép          │
    │ requests,   │          │ Breaker        │      │             │
    │ nhưng      │          │                │      │ Không       │
    │ không mở    │          │ (Không ghi     │      │ ghi nhận    │
    │ khi breach  │          │  metrics)       │      │ metrics     │
    │ threshold   │          │                │      │             │
    └─────────────┘          └────────────────┘      └─────────────┘
```

### Khi Nào Ở Trạng Thái Nào?

| Trạng thái | Khi nào? | Điều gì xảy ra? |
|------------|----------|------------------|
| **CLOSED** | Khi hệ thống hoạt động bình thường | Tất cả requests được thực thi |
| **OPEN** | Khi failure rate >= ngưỡng (VD: >50%) | Requests bị từ chối ngay lập tức |
| **HALF_OPEN** | Sau khi chờ `waitDurationInOpenState` | Cho phép 1 số requests để "thử nghiệm" |
| **METRICS_ONLY** | Khi bạn muốn theo dõi nhưng không ngắt | Ghi metrics, cho phép tất cả requests |
| **DISABLED** | Khi bạn cần tắt tạm thời | Tất cả requests được thực thi, không ghi metrics |
| **FORCED_OPEN** | Khi bạn cần ngắt hoàn toàn | Tất cả requests bị từ chối |

### Luồng Chuyển Đổi Chi Tiết

```
╔═══════════════════════════════════════════════════════════════════════════╗
║                         VÒNG ĐỜI CIRCUIT BREAKER                        ║
╚═══════════════════════════════════════════════════════════════════════════╝

                                BẮT ĐẦU
                                   │
                                   ▼
                          ┌───────────────┐
                          │               │
                          │    CLOSED     │
                          │ (Đóng/ Hoạt   │
                          │  động bình    │
                          │  thường)      │
                          │               │
                          └───────┬───────┘
                                  │
            ┌─────────────────────┼─────────────────────┐
            │                     │                     │
            │  Có cuộc gọi mới   │  Failure rate >=   │
            │                     │  ngưỡng HOẶC       │
            │                     │  Slow call >=      │
            │                     │  ngưỡng            │
            │                     │                     │
            ▼                     ▼                     ▼
     ┌───────────┐         ┌───────────┐         ┌───────────┐
     │ Thực thi  │         │ Ghi nhận  │         │ Ghi nhận  │
     │ cuộc gọi │         │ SUCCESS    │         │ FAILURE   │
     └─────┬─────┘         └───────────┘         └─────┬─────┘
           │                                           │
           ▼                                           │
     ┌───────────┐                                    │
     │ SUCCESS    │                                    │
     │ Ghi nhận  │                                    │
     └───────────┘                                    │
           │                                           │
           │                      ┌───────────────────┘
           │                      │
           │           ┌──────────┴──────────┐
           │           │                     │
           │           │  Failure rate >=    │
           │           │  ngưỡng?            │
           │           │                     │
           │           ▼                     │
           │    ┌─────────────┐              │
           │    │             │              │
           └───►│    OPEN     │◄─────────────┘
                │ (Mở/ Từ     │
                │  chối)      │
                │             │
                └──────┬──────┘
                       │
                       │ Chờ waitDurationInOpenState
                       │ (VD: 60 giây)
                       │
                       ▼
                ┌─────────────┐
                │             │
                │  HALF_OPEN  │
                │ (Nửa mở/   │
                │  Thử       │
                │  nghiệm)   │
                │             │
                └──────┬──────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        │  Call 1:     │  Call 1:     │  Calls:
        │  SUCCESS     │  FAILURE    │  FAILURE
        │              │              │
        ▼              ▼              ▼
 ┌───────────┐  ┌───────────┐  ┌───────────┐
 │ Cho phép  │  │ Chuyển    │  │ Quay lại  │
 │ thêm      │  │ sang      │  │ OPEN      │
 │ calls     │  │ CLOSED    │  │           │
 └─────┬─────┘  └───────────┘  └───────────┘
       │
       │ Tất cả permitted
       │ calls đều
       │ SUCCESS
       │
       ▼
 ┌───────────┐
 │ QUAY LẠI  │
 │ CLOSED    │
 └───────────┘
```

---

## Cơ Chế Sliding Window

### Giải Thích Bằng Hình Ảnh

Sliding Window (cửa sổ trượt) là cách Circuit Breaker theo dõi "lịch sử" của các cuộc gọi.

### 1. Count-based Sliding Window (Theo Số Lượng)

```
MINH HỌA: Sliding Window với kích thước = 5

Bước 1: Gọi 1 - SUCCESS
┌─────┬─────┬─────┬─────┬─────┐
│  ✅  │     │     │     │     │  ← Index 0: SUCCESS
└─────┴─────┴─────┴─────┴─────┘

Bước 2: Gọi 2 - SUCCESS
┌─────┬─────┬─────┬─────┬─────┐
│  ✅  │  ✅  │     │     │     │
└─────┴─────┴─────┴─────┴─────┘

Bước 3: Gọi 3 - FAILURE
┌─────┬─────┬─────┬─────┬─────┐
│  ✅  │  ✅  │  ❌  │     │     │
└─────┴─────┴─────┴─────┴─────┘

Bước 4: Gọi 4 - SUCCESS
┌─────┬─────┬─────┬─────┬─────┐
│  ✅  │  ✅  │  ❌  │  ✅  │     │
└─────┴─────┴─────┴─────┴─────┘

Bước 5: Gọi 5 - FAILURE
┌─────┬─────┬─────┬─────┬─────┐
│  ✅  │  ✅  │  ❌  │  ✅  │  ❌  │  ← Window ĐẦY
└─────┴─────┴─────┴─────┴─────┘
   2 SUCCESS, 2 FAILURE = 50% failure rate

Bước 6: Gọi 6 - SUCCESS (cửa sổ TRƯỢT)
┌─────┬─────┬─────┬─────┬─────┐
│  ✅  │  ✅  │  ❌  │  ✅  │  ❌  │
└─────┴─────┴─────┴─────┴─────┘
      ↓
┌─────┬─────┬─────┬─────┬─────┐
│  ✅  │  ❌  │  ✅  │  ❌  │  ✅  │  ← Window trượt sang phải
└─────┴─────┴─────┴─────┴─────┘
   3 SUCCESS, 2 FAILURE = 40% failure rate
```

### 2. Time-based Sliding Window (Theo Thời Gian)

```
MINH HỌA: Sliding Window 10 giây

Thời gian hiện tại: giây thứ 8

┌─────────────────────────────────────────────────────────────────┐
│  TIME SLIDING WINDOW (10 giây gần nhất)                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  │ Giây 0 │ Giây 1 │ Giây 2 │ ... │ Giây 7 │ Giây 8 (HIỆN TẠI) │
│  ├────────┼────────┼────────┼─────┼────────┼────────┤
│  │ Calls  │ Calls  │ Calls  │ ... │ Calls  │ Bucket │
│  │        │        │        │     │        │ hiện   │
│  │        │        │        │     │        │ tại    │
│  │  S S F │  S F   │  S     │     │  F     │  S S   │
│  └────────┴────────┴────────┴─────┴────────┴────────┘
│       ▼           ▼         ▼    │    ▼          ▼
│    Evicted   Partial agg  Partial  │ Partial    Current
│      out        │          │       │   agg        │
│                 ▼          ▼       │    ▼         ▼
│    Total: 7 calls - 2 failures    │  Total: 5 calls
│    Failure rate: ~28.5%            │  (đang cập nhật)
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

Mỗi "bucket" = 1 giây
Tổng hợp (aggregations): Số SUCCESS, FAILURE, SLOW, TOTAL
```

### So Sánh Chi Tiết

| Aspect | Count-based | Time-based |
|--------|-------------|------------|
| **Cách hoạt động** | Theo số lượng calls | Theo khoảng thời gian |
| **Kích thước** | VD: 100 calls gần nhất | VD: 100 giây gần nhất |
| **Bộ nhớ** | O(n) - lưu N entries | ~O(n) - lưu N partial aggregations |
| **Precision** | Chính xác số lượng | Chính xác về thời gian |
| **Khi nào dùng** | Khi cần exact N calls | Khi cần window theo time |
| **Ví dụ use case** | API với consistent traffic | API với traffic thay đổi theo thời gian |

---

## Ngưỡng Failure Rate và Slow Call Rate

### Failure Rate Threshold

**Ý nghĩa:** Khi bao nhiêu phần trăm calls thất bại thì circuit sẽ mở?

```
Ví dụ: failureRateThreshold = 50%

Window có 10 calls:
├────────────────────────────────────────┤
│ ✅  ✅  ❌  ✅  ❌  ✅  ❌  ❌  ✅  ❌  │
├────────────────────────────────────────┤
│  SUCCESS: 5                            │
│  FAILURE: 5                            │
│  FAILURE RATE: 5/10 = 50%              │
│                                        │
│  50% >= 50% threshold → CIRCUIT OPENS   │
└────────────────────────────────────────┘

Window có 10 calls:
├────────────────────────────────────────┤
│ ✅  ✅  ✅  ✅  ✅  ✅  ❌  ❌  ❌  ❌  │
├────────────────────────────────────────┤
│  SUCCESS: 6                            │
│  FAILURE: 4                            │
│  FAILURE RATE: 4/10 = 40%              │
│                                        │
│  40% < 50% threshold → STAYS CLOSED    │
└────────────────────────────────────────┘
```

### Slow Call Rate Threshold

**Ý nghĩa:** Khi bao nhiêu phần trăm calls chậm (quá thời gian threshold) thì circuit sẽ mở?

```
Ví dụ:
- slowCallDurationThreshold = 2 giây
- slowCallRateThreshold = 50%

Window có 10 calls:
├────────────────────────────────────────┤
│ 🟢 🟢 🟡 🟢 🟡 🟢 🟡 🟡 🟢 🟡  │
├────────────────────────────────────────┤
│  🟢 FAST (< 2s): 5                     │
│  🟡 SLOW (> 2s): 5                     │
│  SLOW RATE: 5/10 = 50%                 │
│                                        │
│  50% >= 50% threshold                  │
│  → CIRCUIT OPENS (trước khi service    │
│    thực sự crash!)                     │
└────────────────────────────────────────┘

Tại sao điều này QUAN TRỌNG?
┌─────────────────────────────────────────────────────────────┐
│  🟡 Slow calls là DẤU HIỆU service đang có vấn đề         │
│                                                             │
│  Nếu chờ đến khi FAIL hoàn toàn:                           │
│  → Backend có thể đã quá tải nặng                         │
│  → Khó phục hồi hơn                                        │
│                                                             │
│  Nếu phát hiện SLOW calls sớm:                             │
│  → Backend chưa quá tải                                     │
│  → Dễ phục hồi hơn                                         │
│  → "Phòng bệnh hơn chữa bệnh"                              │
└─────────────────────────────────────────────────────────────┘
```

### Minimum Number of Calls

**Ý nghĩa:** Cần ít nhất bao nhiêu calls trong window mới tính failure rate?

```
Ví dụ: minimumNumberOfCalls = 10

Window chỉ có 5 calls:
┌────────────────────────────────────────┤
│ ✅  ✅  ❌  ✅  ❌                    │
├────────────────────────────────────────┤
│  Total: 5 (cần 10)                     │
│  Failures: 2                           │
│                                        │
│  ❌ KHÔNG đủ dữ liệu để tính          │
│  Circuit sẽ KHÔNG mở dù failure rate  │
│  cao (100%!)                           │
└────────────────────────────────────────┘

Window có 10 calls:
┌────────────────────────────────────────┤
│ ✅  ✅  ❌  ✅  ❌  ✅  ❌  ✅  ❌  ❌  │
├────────────────────────────────────────┤
│  Total: 10 ✓                           │
│  Failures: 5 (50%)                    │
│                                        │
│  ✓ Đủ dữ liệu                         │
│  50% >= 50% threshold → CIRCUIT OPENS  │
└────────────────────────────────────────┘
```

---

## Thread Safety

### Circuit Breaker Đảm Bảo Thread-Safe Bằng Cách Nào?

```
┌─────────────────────────────────────────────────────────────────┐
│                    THREAD SAFETY TRONG CIRCUIT BREAKER           │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  1. STATE (Trạng thái)                                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    AtomicReference                       │    │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐                 │    │
│  │  │ CLOSED  │  │  OPEN   │  │HALF_OPEN│  ← Thread-safe   │    │
│  │  └─────────┘  └─────────┘  └─────────┘    container    │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                 │
│  Nhiều threads có thể đọc/ghi state mà không lo race condition │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  2. UPDATES (Cập nhật)                                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  State transitions sử dụng:                                     │
│  - Atomic operations (compareAndSet, getAndSet)                 │
│  - Side-effect-free functions                                   │
│  - Không có shared mutable state bên ngoài                     │
│                                                                 │
│  Ví dụ:                                                        │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  // THREAD 1                  // THREAD 2               │   │
│  │  cb.transitionTo(OPEN); ──►  cb.transitionTo(OPEN);   │   │
│  │         │                           │                   │   │
│  │         ▼                           ▼                   │   │
│  │  ┌─────────────────┐      ┌─────────────────┐          │   │
│  │  │ AtomicReference │      │ AtomicReference │          │   │
│  │  │     CLOSED      │      │     CLOSED      │          │   │
│  │  │   (compare)     │      │   (compare)     │          │   │
│  │  └────────┬────────┘      └────────┬────────┘          │   │
│  │           │                        │                   │   │
│  │           ▼                        ▼                   │   │
│  │  ┌─────────────────┐      ┌─────────────────┐        │   │
│  │  │   OPEN (set)     │      │   OPEN (set)     │        │   │
│  │  │   SUCCESS ✓      │      │   SUCCESS ✓      │        │   │
│  │  └─────────────────┘      └─────────────────┘        │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  3. SLIDING WINDOW (Cửa sổ trượt)                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Recording và reading được SYNCHRONIZED:                         │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  synchronized (window) {                                 │   │
│  │      // Chỉ 1 thread được vào đây tại một thời điểm    │   │
│  │      window.record(SUCCESS);                            │   │
│  │  }                                                      │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Đảm bảo consistency của metrics                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  ⚠️ LƯU Ý QUAN TRỌNG: FUNCTION CALL KHÔNG ĐƯỢC SYNCHRONIZE     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Circuit Breaker CHỈ bảo vệ việc quản lý state:                  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  // ĐƯỢC bảo vệ          // KHÔNG được bảo vệ          │   │
│  │  ┌──────────────────┐      ┌──────────────────┐         │   │
│  │  │ Check state      │      │ Function execution│         │   │
│  │  │ Transition state │      │                   │         │   │
│  │  │ Record result    │      │ slowOperation()  │         │   │
│  │  │ Update metrics   │      │   │               │         │   │
│  │  └──────────────────┘      │   ▼               │         │   │
│  │         ▼                   │ slowOperation()  │         │   │
│  │  ┌──────────────────┐      │   │               │         │   │
│  │  │ Critical Section │      │   ▼               │         │   │
│  │  │   (thread-safe)  │      │ slowOperation()  │         │   │
│  │  └──────────────────┘      └──────────────────┘         │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Hệ quả:                                                        │
│  - Nhiều threads CÓ THỂ thực thi function cùng lúc              │
│  - Sliding window KHÔNG giới hạn số concurrent calls            │
│  - Để giới hạn concurrency → Dùng BULKHEAD                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tạo CircuitBreakerRegistry

### CircuitBreakerRegistry Là Gì?

> **Registry** = "Sổ đăng ký" - nơi lưu trữ và quản lý các Circuit Breaker instances

```
┌─────────────────────────────────────────────────────────────────┐
│                    CIRCUIT BREAKER REGISTRY                      │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  CircuitBreakerRegistry                                        │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  "paymentService" ──► CircuitBreaker #1                  │  │
│  │                         - State: CLOSED                   │  │
│  │                         - Failure Rate: 15%               │  │
│  │                         - Config: custom                  │  │
│  │                                                           │  │
│  │  "userService" ─────► CircuitBreaker #2                  │  │
│  │                         - State: OPEN                    │  │
│  │                         - Failure Rate: 75%              │  │
│  │                         - Config: custom                  │  │
│  │                                                           │  │
│  │  "productService" ──► CircuitBreaker #3                  │  │
│  │                         - State: CLOSED                  │  │
│  │                         - Failure Rate: 5%               │  │
│  │                         - Config: default                 │  │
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
// CÁCH 1: Tạo với cấu hình MẶC ĐỊNH
// ═══════════════════════════════════════════════════════════════

// Tất cả CircuitBreaker từ registry này sẽ có cấu hình giống nhau
CircuitBreakerRegistry registry = CircuitBreakerRegistry.ofDefaults();

// Cấu hình mặc định:
// - failureRateThreshold: 50%
// - slowCallRateThreshold: 100%
// - waitDurationInOpenState: 60 giây
// - slidingWindowSize: 100
// - minimumNumberOfCalls: 100
// - ... (xem lại bảng cấu hình)


// ═══════════════════════════════════════════════════════════════
// CÁCH 2: Tạo với cấu hình TÙY CHỈNH cho tất cả instances
// ═══════════════════════════════════════════════════════════════

// Tạo cấu hình tùy chỉnh
CircuitBreakerConfig customConfig = CircuitBreakerConfig.custom()
    .failureRateThreshold(50)                    // 50% failures → open
    .slowCallRateThreshold(50)                  // 50% slow → open
    .waitDurationInOpenState(Duration.ofSeconds(30))  // Chờ 30s
    .slowCallDurationThreshold(Duration.ofSeconds(2)) // >2s = slow
    .permittedNumberOfCallsInHalfOpenState(3)   // Thử 3 calls
    .minimumNumberOfCalls(10)                   // Tối thiểu 10 calls
    .slidingWindowType(SlidingWindowType.COUNT_BASED)
    .slidingWindowSize(50)                     // Window = 50 calls
    .build();

// Tạo registry với cấu hình này
CircuitBreakerRegistry registry = CircuitBreakerRegistry.of(customConfig);


// ═══════════════════════════════════════════════════════════════
// CÁCH 3: Sử dụng Builder với Event Listeners
// ═══════════════════════════════════════════════════════════════

CircuitBreakerRegistry registry = CircuitBreakerRegistry.custom()
    .withCircuitBreakerConfig(CircuitBreakerConfig.ofDefaults())
    .addRegistryEventConsumer(new RegistryEventConsumer<CircuitBreaker>() {
        @Override
        public void onEntryAddedEvent(EntryAddedEvent<CircuitBreaker> event) {
            // Được gọi khi thêm CircuitBreaker mới
            CircuitBreaker cb = event.getAddedEntry();
            System.out.println("✅ Added: " + cb.getName());
        }

        @Override
        public void onEntryRemovedEvent(EntryRemovedEvent<CircuitBreaker> event) {
            // Được gọi khi xóa CircuitBreaker
            CircuitBreaker cb = event.getRemovedEntry();
            System.out.println("🗑️ Removed: " + cb.getName());
        }

        @Override
        public void onEntryReplacedEvent(EntryReplacedEvent<CircuitBreaker> event) {
            // Được gọi khi thay thế CircuitBreaker
            System.out.println("🔄 Replaced: " + event.getOldEntry().getName());
        }
    })
    .withTags(Map.of("environment", "production"))  // Tags cho metrics
    .build();
```

### Lấy CircuitBreaker Từ Registry

```java
// Tạo registry
CircuitBreakerRegistry registry = CircuitBreakerRegistry.ofDefaults();

// Lấy CircuitBreaker - nếu chưa có, sẽ tạo mới với config mặc định
CircuitBreaker cb1 = registry.circuitBreaker("paymentService");

// Lấy CircuitBreaker với config chia sẻ
CircuitBreaker cb2 = registry.circuitBreaker("userService", "sharedConfig");

// Kiểm tra CircuitBreaker có tồn tại chưa
boolean exists = registry.getAllCircuitBreakers()
    .stream()
    .anyMatch(cb -> cb.getName().equals("paymentService"));

// Xóa CircuitBreaker
registry.remove("paymentService");
```

---

## Cấu Hình Chi Tiết

### Bảng Tham Số Cấu Hình Đầy Đủ

| Tham số | Mặc định | Kiểu | Mô tả chi tiết |
|---------|----------|------|-----------------|
| `failureRateThreshold` | 50 | float | **Ngưỡng failure rate (%)**. Khi failure rate >= ngưỡng này, circuit chuyển sang OPEN. VD: 50 = 50% |
| `slowCallRateThreshold` | 100 | float | **Ngưỡng slow call rate (%)**. Khi slow call rate >= ngưỡng, circuit OPEN. VD: 80 = 80% |
| `slowCallDurationThreshold` | 60000 | Duration | **Thời gian coi là slow call**. Calls dài hơn threshold này được tính là "slow". |
| `permittedNumberOfCallsInHalfOpenState` | 10 | int | **Số calls được phép** khi ở trạng thái HALF_OPEN. Sau khi đủ calls này, sẽ quyết định OPEN hay CLOSED. |
| `maxWaitDurationInHalfOpenState` | 0 | Duration | **Thời gian tối đa** ở HALF_OPEN. 0 = vô hạn (chờ đến khi permitted calls hoàn thành). |
| `slidingWindowType` | COUNT_BASED | Enum | Loại sliding window: `COUNT_BASED` hoặc `TIME_BASED` |
| `slidingWindowSize` | 100 | int | **Kích thước window**. COUNT_BASED: số calls. TIME_BASED: số giây. |
| `minimumNumberOfCalls` | 100 | int | **Số calls tối thiểu** trong window để tính failure rate. Ít hơn số này → không tính. |
| `waitDurationInOpenState` | 60000 | Duration | **Thời gian chờ** ở OPEN trước khi chuyển HALF_OPEN. |
| `automaticTransitionFromOpenToHalfOpenEnabled` | false | boolean | **Tự động chuyển** từ OPEN→HALF_OPEN sau waitDuration? false = cần có call để trigger. |
| `recordExceptions` | [] | List<Class> | **Danh sách exceptions** được ghi nhận là FAILURE. |
| `ignoreExceptions` | [] | List<Class> | **Exceptions bị bỏ qua** - không tính là success hay failure. |
| `recordFailurePredicate` | `throwable -> true` | Predicate | **Custom logic** để quyết định exception nào là failure. |
| `ignoreExceptionPredicate` | `throwable -> false` | Predicate | **Custom logic** để quyết định exception nào bị ignore. |

### Ví Dụ Cấu Hình Chi Tiết Theo Use Case

#### 1. Cho API Bên Ngoài (External API)

```java
// Cấu hình cho external API - khá strict vì không kiểm soát được
CircuitBreakerConfig externalApiConfig = CircuitBreakerConfig.custom()
    .failureRateThreshold(50)              // 50% failures → mở
    .slowCallRateThreshold(30)             // 30% slow → mở (external API cần nhanh)
    .slowCallDurationThreshold(Duration.ofMillis(2000))  // >2s = slow
    .waitDurationInOpenState(Duration.ofSeconds(30))     // Chờ 30s
    .permittedNumberOfCallsInHalfOpenState(5)            // Thử 5 calls
    .minimumNumberOfCalls(10)                // Cần ít nhất 10 calls
    .slidingWindowType(SlidingWindowType.COUNT_BASED)
    .slidingWindowSize(100)                  // Theo dõi 100 calls
    .automaticTransitionFromOpenToHalfOpenEnabled(true)  // Tự động thử
    .recordExceptions(
        IOException.class,
        SocketTimeoutException.class,
        ConnectException.class,
        HttpHostConnectException.class
    )
    .ignoreExceptions(
        UnknownHostException.class,    // DNS lỗi → ignore
        CancellationException.class     // Client cancel → ignore
    )
    .build();
```

#### 2. Cho Database

```java
// Cấu hình cho database - cần nghiêm ngặt hơn
CircuitBreakerConfig databaseConfig = CircuitBreakerConfig.custom()
    .failureRateThreshold(60)              // 60% failures → mở
    .slowCallRateThreshold(50)             // 50% slow → mở
    .slowCallDurationThreshold(Duration.ofMillis(1000))  // >1s = slow cho DB
    .waitDurationInOpenState(Duration.ofSeconds(20))     // Chờ 20s
    .permittedNumberOfCallsInHalfOpenState(3)            // Thử 3 calls
    .minimumNumberOfCalls(20)                // Cần nhiều data hơn
    .slidingWindowType(SlidingWindowType.TIME_BASED)     // Theo thời gian
    .slidingWindowSize(10)                  // 10 giây
    .recordExceptions(
        DataAccessException.class,
        CannotAcquireLockException.class,
        DeadlockLoserDataAccessException.class,
        TransientDataAccessException.class
    )
    .ignoreExceptions(
        DataIntegrityViolationException.class  // Data lỗi → ignore
    )
    .build();
```

#### 3. Cho Internal Microservice

```java
// Cấu hình cho internal service - thoải mái hơn một chút
CircuitBreakerConfig internalConfig = CircuitBreakerConfig.custom()
    .failureRateThreshold(70)              // 70% failures → mở
    .slowCallRateThreshold(80)             // 80% slow → mở
    .slowCallDurationThreshold(Duration.ofSeconds(5))   // >5s = slow
    .waitDurationInOpenState(Duration.ofSeconds(10))    // Chờ 10s
    .permittedNumberOfCallsInHalfOpenState(10)           // Thử 10 calls
    .minimumNumberOfCalls(5)                 // Chỉ cần 5 calls
    .slidingWindowType(SlidingWindowType.COUNT_BASED)
    .slidingWindowSize(20)                  // Theo dõi 20 calls
    .build();
```

#### 4. Cho Critical Payment Service

```java
// Cấu hình cho payment - cần conservative
CircuitBreakerConfig paymentConfig = CircuitBreakerConfig.custom()
    .failureRateThreshold(30)              // 30% failures → mở (nhạy hơn)
    .slowCallRateThreshold(20)              // 20% slow → mở
    .slowCallDurationThreshold(Duration.ofMillis(3000))  // >3s = slow
    .waitDurationInOpenState(Duration.ofMinutes(1))      // Chờ 1 phút
    .permittedNumberOfCallsInHalfOpenState(1)            // Chỉ thử 1 call
    .minimumNumberOfCalls(5)                 // Ít nhất 5 calls
    .slidingWindowType(SlidingWindowType.COUNT_BASED)
    .slidingWindowSize(10)
    .build();
```

---

## Decorate Functional Interface

### Decorator Pattern Là Gì?

```
┌─────────────────────────────────────────────────────────────────┐
│                    DECORATOR PATTERN                            │
└─────────────────────────────────────────────────────────────────┘

KHÔNG DÙNG DECORATOR:                     DÙNG DECORATOR:

┌─────────┐                                ┌─────────┐
│  User   │                                │  User   │
└────┬────┘                                └────┬────┘
     │                                          │
     │ call()                                   │ call()
     ▼                                          ▼
┌─────────┐                                ┌─────────────────┐
│ Service │                                │ CircuitBreaker  │ ◄── Decorator
└────┬────┘                                │ ┌───────────┐   │
     │                                      │ │ Service   │   │
     │                                      │ └───────────┘   │
     │                                      └────────┬────────┘
     ▼                                               │
┌─────────┐                                          ▼
│ Result  │                                    ┌─────────┐
└─────────┘                                    │ Result  │
                                                └─────────┘

ĐIỂM KHÁC BIỆT QUAN TRỌNG:

1. KHÔNG có decorator:
   - Service được gọi trực tiếp
   - Nếu service fail → User nhận exception

2. CÓ decorator:
   - CircuitBreaker "bọc" Service
   - Trước khi gọi Service → kiểm tra state
   - Sau khi gọi → ghi nhận kết quả
   - Nếu cần → trả về fallback thay vì exception
```

### Các Loại Functional Interface Được Hỗ Trợ

```java
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 1. SUPPLIER - Trả về giá trị, không nhận tham số
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

// Định nghĩa: Supplier<T> = () -> T
Supplier<String> supplier = () -> "Hello World";

// Decorate:
Supplier<String> decorated = CircuitBreaker
    .decorateSupplier(circuitBreaker, supplier);

// Thực thi:
String result = decorated.get();  // Không throw checked exception


// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 2. CALLABLE - Giống Supplier nhưng có thể throw exception
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

// Định nghĩa: Callable<T> = () throws Exception -> T
Callable<String> callable = () -> {
    if (Math.random() > 0.5) {
        throw new IOException("Network error");
    }
    return "Success";
};

// Decorate:
Callable<String> decorated = CircuitBreaker
    .decorateCallable(circuitBreaker, callable);


// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 3. RUNNABLE - Không trả về giá trị
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

// Định nghĩa: Runnable = () -> void
Runnable runnable = () -> {
    System.out.println("Running...");
    sendEmail();
};

// Decorate:
Runnable decorated = CircuitBreaker
    .decorateRunnable(circuitBreaker, runnable);


// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 4. CONSUMER - Nhận tham số, không trả về
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

// Định nghĩa: Consumer<T> = (T) -> void
Consumer<String> consumer = (name) -> {
    System.out.println("Hello, " + name);
};

// Decorate:
Consumer<String> decorated = CircuitBreaker
    .decorateConsumer(circuitBreaker, consumer);


// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 5. FUNCTION - Nhận tham số, trả về giá trị
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

// Định nghĩa: Function<T, R> = (T) -> R
Function<String, Integer> function = String::length;

// Decorate:
Function<String, Integer> decorated = CircuitBreaker
    .decorateFunction(circuitBreaker, function);
```

### Sử Dụng Với Vavr's Try Monad

Vavr's Try là một Monad giúp xử lý exceptions một cách functional:

```java
// ═══════════════════════════════════════════════════════════════
// VÍ DỤ CƠ BẢN VỚI TRY MONAD
// ═══════════════════════════════════════════════════════════════

// Tạo CircuitBreaker
CircuitBreaker circuitBreaker = CircuitBreaker.ofDefaults("myService");

// Tạo Supplier (có thể throw exception)
Supplier<String> riskyCall = () -> {
    // Giả lập logic nghiệp vụ
    if (Math.random() < 0.3) {
        throw new IOException("Connection failed");
    }
    return "Operation successful!";
};

// DECORATE: Bọc supplier với CircuitBreaker
CheckedFunction0<String> decoratedSupplier = CircuitBreaker
    .decorateCheckedSupplier(circuitBreaker, riskyCall);

// THỰC THI VỚI TRY:
Try<String> result = Try.of(decoratedSupplier)
    // .map() - chỉ chạy nếu SUCCESS
    .map(success -> success.toUpperCase())
    // .recover() - xử lý nếu FAILURE
    .recover(throwable -> {
        if (throwable instanceof IOException) {
            return "Connection error - using cache";
        }
        return "Unknown error - using default";
    });

// Kiểm tra kết quả
if (result.isSuccess()) {
    System.out.println("Result: " + result.get());
} else {
    System.out.println("Failed: " + result.getCause().getMessage());
}


// ═══════════════════════════════════════════════════════════════
// VÍ DỤ CHAINING NHIỀU OPERATIONS
// ═══════════════════════════════════════════════════════════════

// Decorate nhiều suppliers
CheckedFunction0<String> fetchUser = CircuitBreaker
    .decorateCheckedSupplier(cbUser, () -> userService.getUser(id));

CheckedFunction0<String> fetchOrders = CircuitBreaker
    .decorateCheckedSupplier(cbOrder, () -> orderService.getOrders(id));

// Chain chúng với Try
String dashboard = Try.of(fetchUser)
    .map(user -> {
        // Chuyển user thành HTML
        String html = "<h1>Hello " + user.getName() + "</h1>";
        return html;
    })
    .flatMap(html -> Try.of(() -> html + fetchOrders.get()))
    .recover(ex -> "<h1>Error loading dashboard</h1>")
    .get();
```

### Execute Trực Tiếp (Không Decorate)

Nếu bạn không muốn reuse decorator ở nhiều nơi:

```java
// ═══════════════════════════════════════════════════════════════
// CÁCH 1: executeSupplier - cho Supplier không throw exception
// ═══════════════════════════════════════════════════════════════

CircuitBreaker circuitBreaker = CircuitBreaker.ofDefaults("myService");

String result = circuitBreaker.executeSupplier(() -> {
    // Logic nghiệp vụ
    return "Result: " + System.currentTimeMillis();
});

// Nếu circuit OPEN → throw CallNotPermittedException


// ═══════════════════════════════════════════════════════════════
// CÁCH 2: executeRunnable - cho Runnable
// ═══════════════════════════════════════════════════════════════

circuitBreaker.executeRunnable(() -> {
    // Logic nghiệp vụ không trả về
    sendNotification();
});


// ═══════════════════════════════════════════════════════════════
// CÁCH 3: executeCallable - cho Callable
// ═══════════════════════════════════════════════════════════════

String result = circuitBreaker.executeCallable(() -> {
    if (Math.random() > 0.8) {
        throw new RuntimeException("Random failure");
    }
    return "Success";
});
```

---

## Xử Lý Events

### Event System Hoạt Động Như Thế Nào?

```
┌─────────────────────────────────────────────────────────────────┐
│                    EVENT PUBLICATION SYSTEM                     │
└─────────────────────────────────────────────────────────────────┘

                    ┌─────────────────┐
                    │  CircuitBreaker │
                    └────────┬────────┘
                             │
                             │ Khi có event xảy ra
                             ▼
                    ┌─────────────────┐
                    │ EventPublisher  │
                    │                 │
                    │ ┌─────────────┐ │
                    │ │ Subscribers │ │
                    │ │             │ │
                    │ │ - Logger    │ │
                    │ │ - Metrics   │ │
                    │ │ - Alerting  │ │
                    │ │ - Custom    │ │
                    │ └─────────────┘ │
                    └────────┬────────┘
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
          ▼                  ▼                  ▼
    ┌──────────┐       ┌──────────┐       ┌──────────┐
    │ onSuccess│       │ onError  │       │ onState  │
    │          │       │          │       │ Transition│
    │ Ghi log  │       │ Ghi log  │       │ Alert    │
    │ Success  │       │ Error    │       │ Slack    │
    │ metrics  │       │ metrics  │       │ Notify   │
    └──────────┘       └──────────┘       └──────────┘
```

### Các Loại Events

```java
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 1. SUCCESS EVENT - Khi cuộc gọi thành công
// ┌─────────────────────────────────────────────────────────────────┐
circuitBreaker.getEventPublisher()
    .onSuccess(event -> {
        // Thông tin có sẵn trong event:
        Duration duration = event.getDuration();           // Thời gian thực thi
        Instant createTime = event.getCreationTime();      // Thời điểm tạo event
        CircuitBreakerEventType type = event.getEventType();  // Loại event

        // Log
        logger.info("✅ Call successful in {}ms", duration.toMillis());
    });


// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 2. ERROR EVENT - Khi cuộc gọi thất bại
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
circuitBreaker.getEventPublisher()
    .onError(event -> {
        // Thông tin:
        Throwable throwable = event.getThrowable();        // Exception
        Duration duration = event.getDuration();           // Thời gian thực thi
        Instant createTime = event.getCreationTime();      // Thời điểm

        // Log
        logger.error("❌ Call failed with exception: {}",
            throwable.getMessage());

        // Gửi alert
        alertService.send("Circuit Breaker Error",
            "Service: " + circuitBreaker.getName() +
            ", Error: " + throwable.getClass().getSimpleName());
    });


// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 3. IGNORED ERROR EVENT - Khi exception bị ignore
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
circuitBreaker.getEventPublisher()
    .onIgnoredError(event -> {
        // Exception này được configure là "ignore"
        // Không ảnh hưởng đến failure rate
        logger.debug("⚠️ Ignored error: {}",
            event.getThrowable().getMessage());
    });


// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 4. STATE TRANSITION EVENT - Khi chuyển trạng thái
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
circuitBreaker.getEventPublisher()
    .onStateTransition(event -> {
        // Thông tin:
        CircuitBreakerEvent event1 = event.getEvent();
        State fromState = event.getStateTransition().getFromState();
        State toState = event.getStateTransition().getToState();

        // Log quan trọng
        if (toState == State.OPEN) {
            logger.error("🔴 Circuit OPENED for: {}",
                circuitBreaker.getName());
            // Gửi notification
            notificationService.notify(
                "Circuit Breaker Alert",
                circuitBreaker.getName() + " is now OPEN"
            );
        } else if (toState == State.CLOSED) {
            logger.info("🟢 Circuit CLOSED for: {}",
                circuitBreaker.getName());
        } else if (toState == State.HALF_OPEN) {
            logger.info("🟡 Circuit HALF_OPEN for: {}",
                circuitBreaker.getName());
        }
    });


// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 5. RESET EVENT - Khi circuit reset (chuyển CLOSED)
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
circuitBreaker.getEventPublisher()
    .onReset(event -> {
        logger.info("🔄 Circuit reset: {}",
            circuitBreaker.getName());
    });


// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 6. NOT PERMITTED EVENT - Khi call bị từ chối vì OPEN
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
circuitBreaker.getEventPublisher()
    .onNotPermitted(event -> {
        logger.warn("🚫 Call not permitted: {}",
            circuitBreaker.getName());
    });


// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 7. LISTEN TO ALL EVENTS
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
circuitBreaker.getEventPublisher()
    .onEvent(event -> {
        // Bắt tất cả các loại event
        logger.info("📋 Circuit Breaker Event: {} - {}",
            event.getEventType(),
            event.getCreationTime());
    });
```

### Sử Dụng CircularEventConsumer

Lưu trữ events trong buffer tròn (ring buffer) - hữu ích cho debugging và testing:

```java
// Tạo ring buffer với capacity = 100 events
CircularEventConsumer<CircuitBreakerEvent> ringBuffer =
    new CircularEventConsumer<>(100);

// Đăng ký với event publisher
circuitBreaker.getEventPublisher().onEvent(ringBuffer);

// Sau một thời gian, lấy các events đã buffer
List<CircuitBreakerEvent> recentEvents = ringBuffer.getBufferedEvents();

// In ra để debug
recentEvents.forEach(event -> {
    System.out.println(event.getEventType() + " - " + event.getCreationTime());
});

// Lấy events theo loại
List<CircuitBreakerEvent> errors = recentEvents.stream()
    .filter(e -> e.getEventType() == CircuitBreakerEventType.ERROR)
    .collect(Collectors.toList());

// Lấy events gần đây nhất
CircuitBreakerEvent lastEvent = recentEvents.get(recentEvents.size() - 1);
```

---

## Ví Dụ Thực Tế Chi Tiết

### Ví Dụ 1: Bảo Vệ External API Call

```java
// ═══════════════════════════════════════════════════════════════
// SCENARIO: Gọi API thanh toán bên ngoài
// ═══════════════════════════════════════════════════════════════

public class PaymentService {

    private final CircuitBreaker paymentCircuitBreaker;
    private final PaymentGateway paymentGateway;

    public PaymentService() {
        // 1. Cấu hình Circuit Breaker
        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
            .failureRateThreshold(50)                     // 50% → mở
            .slowCallRateThreshold(30)                   // 30% slow → mở
            .slowCallDurationThreshold(Duration.ofSeconds(3))  // >3s = slow
            .waitDurationInOpenState(Duration.ofSeconds(30))  // Chờ 30s
            .permittedNumberOfCallsInHalfOpenState(3)          // Thử 3 calls
            .minimumNumberOfCalls(10)                          // Cần 10 calls
            .slidingWindowType(SlidingWindowType.COUNT_BASED)
            .slidingWindowSize(50)
            .recordExceptions(
                PaymentException.class,
                GatewayTimeoutException.class,
                ConnectionException.class
            )
            .ignoreExceptions(
                InvalidPaymentException.class  // Data lỗi → ignore
            )
            .build();

        // 2. Tạo Circuit Breaker
        this.paymentCircuitBreaker =
            CircuitBreaker.of("paymentGateway", config);

        // 3. Đăng ký events
        setupEventListeners();

        // 4. Khởi tạo Gateway
        this.paymentGateway = new PaymentGateway();
    }

    private void setupEventListeners() {
        // Lắng nghe state transitions
        paymentCircuitBreaker.getEventPublisher()
            .onStateTransition(event -> {
                StateTransition transition = event.getStateTransition();
                logger.info("Payment Circuit: {} → {}",
                    transition.getFromState(),
                    transition.getToState());

                // Alert nếu circuit mở
                if (transition.getToState() == State.OPEN) {
                    alertService.sendAlert(
                        "Payment Gateway Circuit Breaker OPENED"
                    );
                }
            });

        // Lắng nghe errors
        paymentCircuitBreaker.getEventPublisher()
            .onError(event -> {
                logger.error("Payment failed: {}",
                    event.getThrowable().getMessage());
            });
    }

    public PaymentResult processPayment(Payment payment) {
        // Tạo supplier cho payment
        Supplier<PaymentResult> paymentSupplier = () ->
            paymentGateway.charge(payment.getAmount());

        // Decorate với Circuit Breaker
        Supplier<PaymentResult> decorated =
            Decorators.ofSupplier(paymentSupplier)
                .withCircuitBreaker(paymentCircuitBreaker)
                .decorate();

        try {
            // Thực thi
            return decorated.get();

        } catch (CallNotPermittedException e) {
            // Circuit đang OPEN
            logger.warn("Payment gateway unavailable");
            return PaymentResult.declined("Service temporarily unavailable");

        } catch (PaymentException e) {
            // Payment logic error
            logger.error("Payment error", e);
            return PaymentResult.failed(e.getMessage());
        }
    }
}
```

### Ví Dụ 2: Kết Hợp Nhiều Decorators

```java
// ═══════════════════════════════════════════════════════════════
// SCENARIO: Gọi service với đầy đủ bảo vệ
// ═══════════════════════════════════════════════════════════════

public class ResilientServiceCaller {

    // Các decorators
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

        // 2. RATE LIMITER - Giới hạn số calls/giây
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
            .minimumNumberOfCalls(10)
            .build();
        this.circuitBreaker = CircuitBreaker.of("service", circuitConfig);

        // 4. RETRY - Thử lại khi fail
        RetryConfig retryConfig = RetryConfig.custom()
            .maxAttempts(3)
            .waitDuration(Duration.ofMillis(500))
            .intervalFunction(IntervalFunction.ofExponentialBackoff(
                IntervalFunction.DEFAULT_INITIAL_INTERVAL,
                2.0  // Exponential multiplier
            ))
            .retryExceptions(IOException.class, TimeoutException.class)
            .build();
        this.retry = Retry.of("service", retryConfig);
    }

    public String callService(String request) {
        // Tạo operation
        Supplier<String> operation = () -> externalService.call(request);

        // Stack tất cả decorators - THỨ TỰ QUAN TRỌNG!
        Supplier<String> decorated = Decorators.ofSupplier(operation)
            .withBulkhead(bulkhead)           // 1. Giới hạn concurrency trước
            .withRateLimiter(rateLimiter)     // 2. Giới hạn rate
            .withCircuitBreaker(circuitBreaker) // 3. Bảo vệ against failures
            .withRetry(retry)                  // 4. Retry khi fail
            .decorate();

        // Thực thi với fallback
        return Try.of(decorated)
            .recover(BulkheadFullException.class, e -> {
                // Bulkhead đầy
                logger.warn("Bulkhead full, using fallback");
                return "bulkhead_fallback";
            })
            .recover(RequestNotPermitted.class, e -> {
                // Rate limit exceeded
                logger.warn("Rate limit exceeded");
                return "rate_limit_fallback";
            })
            .recover(CallNotPermittedException.class, e -> {
                // Circuit open
                logger.warn("Circuit open, using fallback");
                return "circuit_open_fallback";
            })
            .recover(MaxRetriesExceededException.class, e -> {
                // Retry exhausted
                logger.error("Max retries exceeded");
                return "retry_fallback";
            })
            .getOrElse("default_fallback");
    }
}
```

### Ví Dụ 3: Sử Dụng Trong Controller

```java
@RestController
@RequestMapping("/api/users")
@Slf4j
public class UserController {

    private final UserService userService;
    private final CircuitBreakerRegistry registry;

    public UserController(UserService userService,
                         CircuitBreakerRegistry registry) {
        this.userService = userService;
        this.registry = registry;
    }

    @GetMapping("/{id}")
    public ResponseEntity<UserResponse> getUser(@PathVariable String id) {
        // Lấy Circuit Breaker cho user service
        CircuitBreaker userCircuit =
            registry.circuitBreaker("userService");

        Supplier<User> userSupplier = () -> userService.getUser(id);

        Supplier<User> decorated =
            Decorators.ofSupplier(userSupplier)
                .withCircuitBreaker(userCircuit)
                .decorate();

        try {
            User user = decorated.get();
            return ResponseEntity.ok(toResponse(user));

        } catch (CallNotPermittedException e) {
            // Circuit open - return 503
            log.warn("User service circuit open for id: {}", id);
            return ResponseEntity.status(503)
                .body(UserResponse.unavailable("Service temporarily unavailable"));

        } catch (Exception e) {
            log.error("Error getting user", e);
            return ResponseEntity.status(500)
                .body(UserResponse.error(e.getMessage()));
        }
    }

    @GetMapping("/circuit-status")
    public ResponseEntity<CircuitStatus> getCircuitStatus() {
        CircuitBreaker cb = registry.circuitBreaker("userService");

        CircuitBreakerMetrics metrics = cb.getMetrics();

        return ResponseEntity.ok(new CircuitStatus(
            cb.getName(),
            cb.getState().toString(),
            metrics.getFailureRate(),
            metrics.getSlowCallRate(),
            metrics.getNumberOfSuccessfulCalls(),
            metrics.getNumberOfFailedCalls()
        ));
    }
}
```

---

### Ví Dụ 4: Với HTTP Client (RestTemplate/Feign)

```java
// ═══════════════════════════════════════════════════════════════
// SỬ DỤNG CIRCUIT BREAKER VỚI REST TEMPLATE
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class RestTemplateCircuitBreakerService {

    private final RestTemplate restTemplate;
    private final CircuitBreaker circuitBreaker;

    public RestTemplateCircuitBreakerService() {
        this.restTemplate = new RestTemplate();

        // Cấu hình Circuit Breaker cho HTTP calls
        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
            .failureRateThreshold(50)
            .slowCallRateThreshold(30)
            .slowCallDurationThreshold(Duration.ofSeconds(2))
            .waitDurationInOpenState(Duration.ofSeconds(30))
            .slidingWindowSize(100)
            .minimumNumberOfCalls(10)
            .recordExceptions(
                ResourceAccessException.class,      // Connection errors
                HttpClientErrorException.class,    // 4xx errors
                HttpServerErrorException.class     // 5xx errors
            )
            .ignoreExceptions(
                HttpClientErrorException.BadRequest.class,  // 400
                HttpClientErrorException.Unauthorized.class // 401
            )
            .build();

        this.circuitBreaker = CircuitBreaker.of("restTemplateService", config);
    }

    public User getUser(String userId) {
        Supplier<User> userSupplier = () -> {
            String url = "https://api.example.com/users/" + userId;
            ResponseEntity<User> response = restTemplate.getForEntity(url, User.class);
            return response.getBody();
        };

        Supplier<User> decorated = Decorators.ofSupplier(userSupplier)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        return Try.of(decorated)
            .recover(CallNotPermittedException.class, e -> {
                log.warn("Circuit open, returning default user");
                return getDefaultUser(userId);
            })
            .recover(e -> {
                log.error("Error calling API", e);
                return getDefaultUser(userId);
            })
            .get();
    }

    private User getDefaultUser(String userId) {
        User defaultUser = new User();
        defaultUser.setId(userId);
        defaultUser.setName("Default User");
        defaultUser.setEmail("default@example.com");
        return defaultUser;
    }
}

// ═══════════════════════════════════════════════════════════════
// SỬ DỤNG CIRCUIT BREAKER VỚI FEIGN CLIENT
// ═══════════════════════════════════════════════════════════════

@FeignClient(name = "userService", url = "https://api.example.com")
interface UserFeignClient {

    @GetMapping("/users/{id}")
    User getUser(@PathVariable("id") String id);
}

@Service
@Slf4j
public class FeignCircuitBreakerService {

    private final UserFeignClient feignClient;
    private final CircuitBreaker circuitBreaker;

    public FeignCircuitBreakerService(UserFeignClient feignClient) {
        this.feignClient = feignClient;

        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
            .failureRateThreshold(50)
            .waitDurationInOpenState(Duration.ofSeconds(30))
            .recordExceptions(FeignException.class)
            .build();

        this.circuitBreaker = CircuitBreaker.of("feignClient", config);
    }

    public Optional<User> getUser(String userId) {
        Supplier<User> supplier = () -> feignClient.getUser(userId);

        Supplier<User> decorated = Decorators.ofSupplier(supplier)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        return Try.of(decorated)
            .toOptional();
    }
}
```

---

### Ví Dụ 5: Với Database (JDBC/JPA)

```java
// ═══════════════════════════════════════════════════════════════
// SỬ DỤNG CIRCUIT BREAKER VỚI DATABASE
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class DatabaseCircuitBreakerService {

    private final JdbcTemplate jdbcTemplate;
    private final CircuitBreaker circuitBreaker;

    public DatabaseCircuitBreakerService(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;

        // Cấu hình strict hơn cho database
        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
            .failureRateThreshold(60)                    // 60% failures → open
            .slowCallRateThreshold(50)                 // 50% slow → open
            .slowCallDurationThreshold(Duration.ofMillis(500))  // >500ms = slow
            .waitDurationInOpenState(Duration.ofSeconds(20))   // Chờ 20s
            .permittedNumberOfCallsInHalfOpenState(3)          // Thử 3 calls
            .minimumNumberOfCalls(20)                          // Cần 20 calls
            .slidingWindowType(SlidingWindowType.TIME_BASED)
            .slidingWindowSize(30)                            // 30 giây
            .recordExceptions(
                DataAccessException.class,
                CannotAcquireLockException.class,
                DeadlockLoserDataAccessException.class,
                TransientDataAccessException.class,
                SQLException.class
            )
            .ignoreExceptions(
                DataIntegrityViolationException.class,  // Data lỗi
                EmptyResultDataAccessException.class   // Not found
            )
            .build();

        this.circuitBreaker = CircuitBreaker.of("databaseService", config);

        // Đăng ký event listeners
        setupEventListeners();
    }

    private void setupEventListeners() {
        circuitBreaker.getEventPublisher()
            .onStateTransition(event -> {
                State toState = event.getStateTransition().getToState();
                if (toState == State.OPEN) {
                    log.error("🔴 Database circuit OPENED - check DB health!");
                }
            });

        circuitBreaker.getEventPublisher()
            .onSlowCallRateThresholdExceeded(event -> {
                log.warn("⚠️ Slow call rate exceeded threshold");
            });
    }

    public Optional<User> findUserById(Long id) {
        Supplier<Optional<User>> supplier = () -> {
            String sql = "SELECT * FROM users WHERE id = ?";
            List<User> users = jdbcTemplate.query(
                sql,
                new Object[]{id},
                (rs, rowNum) -> mapUser(rs)
            );
            return users.isEmpty() ? Optional.empty() : Optional.of(users.get(0));
        };

        Supplier<Optional<User>> decorated = Decorators.ofSupplier(supplier)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        return Try.of(decorated)
            .recover(e -> {
                log.error("Database call failed", e);
                return Optional.empty();
            })
            .get();
    }

    public List<User> findAllUsers() {
        Supplier<List<User>> supplier = () -> {
            String sql = "SELECT * FROM users ORDER BY created_at DESC";
            return jdbcTemplate.query(sql, this::mapUser);
        };

        Supplier<List<User>> decorated = Decorators.ofSupplier(supplier)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        return Try.of(decorated)
            .recover(e -> {
                log.error("Failed to fetch users", e);
                return Collections.emptyList();
            })
            .get();
    }

    private User mapUser(ResultSet rs) throws SQLException {
        return User.builder()
            .id(rs.getLong("id"))
            .name(rs.getString("name"))
            .email(rs.getString("email"))
            .createdAt(rs.getTimestamp("created_at"))
            .build();
    }
}
```

---

### Ví Dụ 6: Với CompletableFuture (Async)

```java
// ═══════════════════════════════════════════════════════════════
// SỬ DỤNG CIRCUIT BREAKER VỚI ASYNC/FUTURE
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class AsyncCircuitBreakerService {

    private final CircuitBreaker circuitBreaker;
    private final ExecutorService executor;

    public AsyncCircuitBreakerService() {
        this.executor = Executors.newFixedThreadPool(10);

        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
            .failureRateThreshold(50)
            .waitDurationInOpenState(Duration.ofSeconds(30))
            .slidingWindowSize(100)
            .minimumNumberOfCalls(10)
            .build();

        this.circuitBreaker = CircuitBreaker.of("asyncService", config);

        // Event listener
        circuitBreaker.getEventPublisher()
            .onStateTransition(event -> {
                log.info("Circuit {} changed: {} -> {}",
                    circuitBreaker.getName(),
                    event.getStateTransition().getFromState(),
                    event.getStateTransition().getToState());
            });
    }

    // ═══════════════════════════════════════════════════════════
    // VÍ DỤ 1: CompletableFuture cơ bản
    // ═══════════════════════════════════════════════════════════

    public CompletableFuture<String> fetchDataAsync(String id) {
        CompletableFuture<String> future = new CompletableFuture<>();

        executor.submit(() -> {
            try {
                Supplier<String> operation = () -> fetchData(id);

                Supplier<String> decorated = Decorators.ofSupplier(operation)
                    .withCircuitBreaker(circuitBreaker)
                    .decorate();

                String result = decorated.get();
                future.complete(result);

            } catch (CallNotPermittedException e) {
                // Circuit open - return fallback
                log.warn("Circuit open for id: {}", id);
                future.complete("fallback-result");

            } catch (Exception e) {
                log.error("Error fetching data for id: {}", id, e);
                future.completeExceptionally(e);
            }
        });

        return future;
    }

    // ═══════════════════════════════════════════════════════════
    // VÍ DỤ 2: CompletableFuture với multiple services
    // ═══════════════════════════════════════════════════════════

    public CompletableFuture<DashboardData> getDashboard(String userId) {
        // Tạo các futures
        CompletableFuture<User> userFuture = fetchUserAsync(userId);
        CompletableFuture<List<Order>> ordersFuture = fetchOrdersAsync(userId);
        CompletableFuture<Stats> statsFuture = fetchStatsAsync(userId);

        // Combine tất cả
        return CompletableFuture.allOf(userFuture, ordersFuture, statsFuture)
            .thenApply(v -> {
                try {
                    return new DashboardData(
                        userFuture.get(),
                        ordersFuture.get(),
                        statsFuture.get()
                    );
                } catch (Exception e) {
                    log.error("Error building dashboard", e);
                    return DashboardData.empty();
                }
            })
            .exceptionally(ex -> {
                log.error("Dashboard fetch failed", ex);
                return DashboardData.empty();
            });
    }

    // ═══════════════════════════════════════════════════════════
    // VÍ DỤ 3: Timeout kết hợp với Circuit Breaker
    // ═══════════════════════════════════════════════════════════

    public CompletableFuture<String> fetchWithTimeout(String id) {
        Supplier<String> operation = () -> fetchData(id);

        Supplier<String> decorated = Decorators.ofSupplier(operation)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        CompletableFuture<String> future = CompletableFuture
            .supplyAsync(decorated, executor);

        // Timeout sau 5 giây
        return future.orTimeout(5, TimeUnit.SECONDS)
            .exceptionally(ex -> {
                if (ex instanceof TimeoutException) {
                    log.warn("Timeout for id: {}", id);
                    return "timeout-fallback";
                }
                if (ex.getCause() instanceof CallNotPermittedException) {
                    return "circuit-open-fallback";
                }
                return "error-fallback";
            });
    }

    // Helper methods
    private String fetchData(String id) {
        // Giả lập gọi service
        return "Data for " + id;
    }

    private User fetchUser(String id) {
        return new User(id, "User " + id);
    }

    private List<Order> fetchOrders(String id) {
        return Collections.emptyList();
    }

    private Stats fetchStats(String id) {
        return new Stats();
    }

    private CompletableFuture<User> fetchUserAsync(String id) {
        return CompletableFuture.supplyAsync(() -> fetchUser(id), executor);
    }

    private CompletableFuture<List<Order>> fetchOrdersAsync(String id) {
        return CompletableFuture.supplyAsync(() -> fetchOrders(id), executor);
    }

    private CompletableFuture<Stats> fetchStatsAsync(String id) {
        return CompletableFuture.supplyAsync(() -> fetchStats(id), executor);
    }
}
```

---

### Ví Dụ 7: Với Spring Boot Actuator (Monitoring)

```java
// ═══════════════════════════════════════════════════════════════
// CẤU HÌNH MONITORING VỚI ACTUATOR VÀ PROMETHEUS
// ═══════════════════════════════════════════════════════════════

// application.yml
/*
resilience4j:
  circuitbreaker:
    configs:
      default:
        registerHealthIndicator: true
        slidingWindowSize: 100
        minimumNumberOfCalls: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 5
        automaticTransitionFromOpenToHalfOpenEnabled: true
    instances:
      paymentService:
        baseConfig: default
        failureRateThreshold: 30
      userService:
        baseConfig: default
        slidingWindowSize: 50

management:
  endpoints:
    web:
      exposure:
        include: health,prometheus,circuitbreakers,circuitbreakerevents
  endpoint:
    health:
      show-details: always
  health:
    circuitbreakers:
      enabled: true
  metrics:
    tags:
      application: ${spring.application.name}
*/

// ═══════════════════════════════════════════════════════════════
// CUSTOM METRICS SERVICE
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class CircuitBreakerMetricsService {

    private final CircuitBreakerRegistry registry;
    private final MeterRegistry meterRegistry;

    public CircuitBreakerMetricsService(
            CircuitBreakerRegistry registry,
            MeterRegistry meterRegistry) {
        this.registry = registry;
        this.meterRegistry = meterRegistry;

        // Đăng ký metrics cho tất cả Circuit Breakers
        registry.getAllCircuitBreakers().forEach(this::registerMetrics);
    }

    private void registerMetrics(CircuitBreaker circuitBreaker) {
        String name = circuitBreaker.getName();

        // Gauge cho failure rate
        Gauge.builder("circuitbreaker_failure_rate", circuitBreaker,
                cb -> cb.getMetrics().getFailureRate())
            .tag("name", name)
            .description("Failure rate percentage")
            .register(meterRegistry);

        // Gauge cho slow call rate
        Gauge.builder("circuitbreaker_slow_call_rate", circuitBreaker,
                cb -> cb.getMetrics().getSlowCallRate())
            .tag("name", name)
            .description("Slow call rate percentage")
            .register(meterRegistry);

        // Counter cho successful calls
        Counter.builder("circuitbreaker_calls_total")
            .tag("name", name)
            .tag("result", "success")
            .register(meterRegistry);

        // Counter cho failed calls
        Counter.builder("circuitbreaker_calls_total")
            .tag("name", name)
            .tag("result", "failure")
            .register(meterRegistry);

        // Event listener cho metrics
        circuitBreaker.getEventPublisher()
            .onSuccess(event -> {
                Counter.builder("circuitbreaker_calls_total")
                    .tag("name", name)
                    .tag("result", "success")
                    .register(meterRegistry)
                    .increment();
            })
            .onError(event -> {
                Counter.builder("circuitbreaker_calls_total")
                    .tag("name", name)
                    .tag("result", "failure")
                    .register(meterRegistry)
                    .increment();
            });
    }

    // Endpoint để lấy metrics
    @GetMapping("/api/metrics/circuit-breakers")
    public List<CircuitBreakerStatus> getAllCircuitBreakerStatus() {
        return registry.getAllCircuitBreakers().stream()
            .map(cb -> {
                CircuitBreakerMetrics metrics = cb.getMetrics();
                return new CircuitBreakerStatus(
                    cb.getName(),
                    cb.getState().toString(),
                    metrics.getFailureRate(),
                    metrics.getSlowCallRate(),
                    metrics.getNumberOfSuccessfulCalls(),
                    metrics.getNumberOfFailedCalls(),
                    metrics.getNumberOfSlowSuccessfulCalls(),
                    metrics.getNumberOfSlowFailedCalls()
                );
            })
            .collect(Collectors.toList());
    }
}

// DTO class
public record CircuitBreakerStatus(
    String name,
    String state,
    float failureRate,
    float slowCallRate,
    long successfulCalls,
    long failedCalls,
    long slowSuccessfulCalls,
    long slowFailedCalls
) {}
```

---

### Ví Dụ 8: Dynamic Configuration (Thay Đổi Config Runtime)

```java
// ═══════════════════════════════════════════════════════════════
// THAY ĐỔI CẤU HÌNH CIRCUIT BREAKER KHI RUNTIME
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class DynamicCircuitBreakerService {

    private final CircuitBreakerRegistry registry;
    private final Map<String, CircuitBreakerConfig> configs = new ConcurrentHashMap<>();

    public DynamicCircuitBreakerService() {
        this.registry = CircuitBreakerRegistry.ofDefaults();
        initializeConfigs();
    }

    private void initializeConfigs() {
        // Config cho normal operation
        configs.put("normal", CircuitBreakerConfig.custom()
            .failureRateThreshold(50)
            .waitDurationInOpenState(Duration.ofSeconds(30))
            .slidingWindowSize(100)
            .build());

        // Config cho maintenance mode (strict hơn)
        configs.put("maintenance", CircuitBreakerConfig.custom()
            .failureRateThreshold(30)
            .waitDurationInOpenState(Duration.ofSeconds(60))
            .slidingWindowSize(50)
            .build());

        // Config cho high traffic (cho phép nhiều failures hơn)
        configs.put("highTraffic", CircuitBreakerConfig.custom()
            .failureRateThreshold(70)
            .waitDurationInOpenState(Duration.ofSeconds(10))
            .slidingWindowSize(200)
            .build());
    }

    // ═══════════════════════════════════════════════════════════
    // THAY ĐỔI CONFIG THEO PROFILE
    // ═══════════════════════════════════════════════════════════

    public void applyConfig(String configName, String circuitBreakerName) {
        CircuitBreakerConfig newConfig = configs.get(configName);
        if (newConfig == null) {
            throw new IllegalArgumentException("Unknown config: " + configName);
        }

        // Lấy Circuit Breaker hiện tại
        CircuitBreaker oldCircuitBreaker = registry.circuitBreaker(circuitBreakerName);

        // Xóa khỏi registry
        registry.remove(circuitBreakerName);

        // Tạo Circuit Breaker mới với config mới
        CircuitBreaker newCircuitBreaker = CircuitBreaker.of(circuitBreakerName, newConfig);

        // Đăng ký lại vào registry (sẽ tự động tạo mới)
        registry.circuitBreaker(circuitBreakerName);

        log.info("Applied config '{}' to circuit breaker '{}'", configName, circuitBreakerName);
    }

    // ═══════════════════════════════════════════════════════════
    // THAY ĐỔI THRESHOLD ĐỘNG
    // ═══════════════════════════════════════════════════════════

    public void updateFailureThreshold(String circuitBreakerName, float newThreshold) {
        CircuitBreakerConfig currentConfig = registry.circuitBreaker(circuitBreakerName)
            .getCircuitBreakerConfig();

        // Tạo config mới với threshold mới
        CircuitBreakerConfig newConfig = CircuitBreakerConfig.from(currentConfig)
            .failureRateThreshold(newThreshold)
            .build();

        // Tương tự, cần xóa và tạo lại
        registry.remove(circuitBreakerName);
        CircuitBreaker.of(circuitBreakerName, newConfig);

        log.info("Updated failure threshold to {}% for '{}'", newThreshold, circuitBreakerName);
    }

    // ═══════════════════════════════════════════════════════════
    // RESET CIRCUIT BREAKER
    // ═══════════════════════════════════════════════════════════

    public void resetCircuitBreaker(String circuitBreakerName) {
        CircuitBreaker circuitBreaker = registry.circuitBreaker(circuitBreakerName);
        circuitBreaker.reset();
        log.info("Reset circuit breaker '{}'", circuitBreakerName);
    }

    public void forceCloseCircuitBreaker(String circuitBreakerName) {
        CircuitBreaker circuitBreaker = registry.circuitBreaker(circuitBreakerName);
        circuitBreaker.transitionToClosedState();
        log.info("Force closed circuit breaker '{}'", circuitBreakerName);
    }

    public void forceOpenCircuitBreaker(String circuitBreakerName) {
        CircuitBreaker circuitBreaker = registry.circuitBreaker(circuitBreakerName);
        circuitBreaker.transitionToOpenState();
        log.info("Force opened circuit breaker '{}'", circuitBreakerName);
    }
}
```

---

### Ví Dụ 9: Với Kotlin Coroutines

```kotlin
// ═══════════════════════════════════════════════════════════════
// SỬ DỤNG CIRCUIT BREAKER VỚI KOTLIN COROUTINES
// ═══════════════════════════════════════════════════════════════

@Service
class CoroutineCircuitBreakerService {

    private val circuitBreaker: CircuitBreaker

    init {
        val config = CircuitBreakerConfig.custom()
            .failureRateThreshold(50.0f)
            .waitDurationInOpenState(Duration.ofSeconds(30))
            .slidingWindowSize(100)
            .minimumNumberOfCalls(10)
            .build()

        circuitBreaker = CircuitBreaker.of("coroutineService", config)
    }

    // ═══════════════════════════════════════════════════════════
    // SUSPEND FUNCTION VỚI CIRCUIT BREAKER
    // ═══════════════════════════════════════════════════════════

    suspend fun fetchUser(userId: String): User = coroutineScope {
        val result = withContext(Dispatchers.IO) {
            Try.of<CircuitBreakerExecutor> {
                CircuitBreakerExecutor(circuitBreaker) {
                    blockingCall(userId)
                }.execute()
            }.recover { e ->
                if (e is CallNotPermittedException) {
                    getDefaultUser(userId)
                } else {
                    throw e
                }
            }.get()
        }
        result
    }

    // ═══════════════════════════════════════════════════════════
    // PARALLEL CALLS VỚI CIRUTINES
    // ═══════════════════════════════════════════════════════════

    suspend fun getDashboard(userId: String): Dashboard = coroutineScope {
        // Gọi song song nhiều services
        val userDeferred = async { fetchUser(userId) }
        val ordersDeferred = async { fetchOrders(userId) }
        val statsDeferred = async { fetchStats(userId) }

        try {
            Dashboard(
                user = userDeferred.await(),
                orders = ordersDeferred.await(),
                stats = statsDeferred.await()
            )
        } catch (e: Exception) {
            // Xử lý khi có service fail
            log.error("Error fetching dashboard", e)
            Dashboard.empty()
        }
    }

    // Helper
    private suspend fun blockingCall(userId: String): User {
        // Simulate blocking call
        delay(100)
        return User(userId, "User $userId")
    }

    private suspend fun fetchOrders(userId: String): List<Order> {
        return emptyList()
    }

    private suspend fun fetchStats(userId: String): Stats {
        return Stats()
    }

    private fun getDefaultUser(userId: String): User {
        return User(userId, "Default User")
    }
}

// Helper class để execute với Circuit Breaker
class CircuitBreakerExecutor<T>(
    private val circuitBreaker: CircuitBreaker,
    private val operation: Supplier<T>
) {
    fun execute(): T {
        return circuitBreaker.executeSupplier(operation)
    }
}
```

---

### Ví Dụ 10: Với Testing (JUnit)

```java
// ═══════════════════════════════════════════════════════════════
// UNIT TEST CHO CIRCUIT BREAKER
// ═══════════════════════════════════════════════════════════════

@ExtendWith(MockitoExtension.class)
class CircuitBreakerServiceTest {

    @Mock
    private ExternalService externalService;

    private CircuitBreaker circuitBreaker;
    private CircuitBreakerService service;

    @BeforeEach
    void setUp() {
        // Tạo Circuit Breaker với config cho testing
        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
            .failureRateThreshold(50)           // 50% → open
            .slidingWindowSize(10)
            .minimumNumberOfCalls(5)
            .waitDurationInOpenState(Duration.ofSeconds(5))
            .build();

        circuitBreaker = CircuitBreaker.of("testService", config);
        service = new CircuitBreakerService(externalService, circuitBreaker);
    }

    // ═══════════════════════════════════════════════════════════
    // TEST 1: CIRCUIT OPENS SAU KHI FAILURES
    // ═══════════════════════════════════════════════════════════

    @Test
    void shouldOpenCircuitAfterFailures() {
        // Given: Service luôn throw exception
        when(externalService.call())
            .thenThrow(new RuntimeException("Error 1"))
            .thenThrow(new RuntimeException("Error 2"))
            .thenThrow(new RuntimeException("Error 3"))
            .thenThrow(new RuntimeException("Error 4"))
            .thenThrow(new RuntimeException("Error 5"));

        // When: Gọi 5 lần (đều fail)
        for (int i = 0; i < 5; i++) {
            try {
                service.call();
            } catch (Exception e) {
                // Ignore
            }
        }

        // Then: Circuit phải OPEN
        assertEquals(State.OPEN, circuitBreaker.getState());
    }

    // ═══════════════════════════════════════════════════════════
    // TEST 2: CALL ĐƯỢC TỪ CHỐI KHI CIRCUIT OPEN
    // ═══════════════════════════════════════════════════════════

    @Test
    void shouldRejectCallsWhenCircuitOpen() {
        // Given: Circuit đã OPEN
        circuitBreaker.transitionToOpenState();

        // When/Then: Gọi service
        assertThrows(CallNotPermittedException.class, () -> {
            service.call();
        });
    }

    // ═══════════════════════════════════════════════════════════
    // TEST 3: CIRCUIT CLOSES SAU RECOVERY
    // ═══════════════════════════════════════════════════════════

    @Test
    void shouldCloseCircuitAfterRecovery() throws InterruptedException {
        // Given: Circuit OPEN
        circuitBreaker.transitionToOpenState();

        // Wait cho half-open
        Thread.sleep(5100); // waitDurationInOpenState + buffer

        // Mock service trả về success
        when(externalService.call()).thenReturn("success");

        // When: Gọi service - thành công
        String result = service.call();

        // Then: Circuit CLOSED
        assertEquals(State.CLOSED, circuitBreaker.getState());
        assertEquals("success", result);
    }

    // ═══════════════════════════════════════════════════════════
    // TEST 4: FALLBACK ĐƯỢC GỌI KHI CIRCUIT OPEN
    // ═══════════════════════════════════════════════════════════

    @Test
    void shouldReturnFallbackWhenCircuitOpen() {
        // Given: Circuit OPEN
        circuitBreaker.transitionToOpenState();

        // When
        String result = service.callWithFallback();

        // Then: Fallback được gọi
        assertEquals("fallback", result);
    }

    // ═══════════════════════════════════════════════════════════
    // TEST 5: SUCCESS CALLS KHÔNG MỞ CIRCUIT
    // ═══════════════════════════════════════════════════════════

    @Test
    void shouldNotOpenCircuitForSuccessfulCalls() {
        // Given: Service luôn thành công
        when(externalService.call()).thenReturn("success");

        // When: Gọi nhiều lần
        for (int i = 0; i < 10; i++) {
            String result = service.call();
            assertEquals("success", result);
        }

        // Then: Circuit vẫn CLOSED
        assertEquals(State.CLOSED, circuitBreaker.getState());
    }

    // ═══════════════════════════════════════════════════════════
    // TEST 6: METRICS ĐƯỢC CẬP NHẬT ĐÚNG
    // ═══════════════════════════════════════════════════════════

    @Test
    void shouldUpdateMetricsCorrectly() {
        // Given
        when(externalService.call())
            .thenReturn("success")
            .thenThrow(new RuntimeException("error"))
            .thenReturn("success")
            .thenThrow(new RuntimeException("error"))
            .thenReturn("success");

        // When
        for (int i = 0; i < 5; i++) {
            try {
                service.call();
            } catch (Exception e) {
                // Ignore
            }
        }

        // Then
        CircuitBreakerMetrics metrics = circuitBreaker.getMetrics();
        assertEquals(3, metrics.getNumberOfSuccessfulCalls());
        assertEquals(2, metrics.getNumberOfFailedCalls());
        assertEquals(40, metrics.getFailureRate(), 0.1);
    }
}
```

---

### Ví Dụ 11: Multiple Circuit Breakers (Quản Lý Nhiều CB)

```java
// ═══════════════════════════════════════════════════════════════
// QUẢN LÝ NHIỀU CIRCUIT BREAKERS CHO MICROSERVICES
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class MultiCircuitBreakerService {

    private final CircuitBreakerRegistry registry;
    private final Map<String, CircuitBreaker> circuitBreakers = new ConcurrentHashMap<>();

    // Service dependencies
    private final UserService userService;
    private final PaymentService paymentService;
    private final NotificationService notificationService;
    private final AnalyticsService analyticsService;

    public MultiCircuitBreakerService(
            UserService userService,
            PaymentService paymentService,
            NotificationService notificationService,
            AnalyticsService analyticsService) {

        this.userService = userService;
        this.paymentService = paymentService;
        this.notificationService = notificationService;
        this.analyticsService = analyticsService;

        // Tạo registry với cấu hình mặc định
        this.registry = CircuitBreakerRegistry.ofDefaults();

        // Khởi tạo các circuit breakers
        initializeCircuitBreakers();
    }

    private void initializeCircuitBreakers() {
        // 1. User Service - Critical, cần nghiêm ngặt
        CircuitBreakerConfig userConfig = CircuitBreakerConfig.custom()
            .failureRateThreshold(30)           // 30% → open (nhạy hơn)
            .slowCallRateThreshold(20)       // 20% slow → open
            .waitDurationInOpenState(Duration.ofMinutes(1))  // Chờ 1 phút
            .slidingWindowSize(100)
            .minimumNumberOfCalls(20)
            .build();
        circuitBreakers.put("userService",
            registry.circuitBreaker("userService", userConfig));

        // 2. Payment Service - Rất Critical
        CircuitBreakerConfig paymentConfig = CircuitBreakerConfig.custom()
            .failureRateThreshold(25)           // 25% → open (rất nhạy)
            .slowCallRateThreshold(15)
            .waitDurationInOpenState(Duration.ofMinutes(2))  // Chờ 2 phút
            .slidingWindowSize(50)
            .minimumNumberOfCalls(10)
            .build();
        circuitBreakers.put("paymentService",
            registry.circuitBreaker("paymentService", paymentConfig));

        // 3. Notification Service - Less Critical
        CircuitBreakerConfig notificationConfig = CircuitBreakerConfig.custom()
            .failureRateThreshold(60)           // 60% → open
            .slowCallRateThreshold(50)
            .waitDurationInOpenState(Duration.ofSeconds(30))
            .slidingWindowSize(100)
            .minimumNumberOfCalls(10)
            .build();
        circuitBreakers.put("notificationService",
            registry.circuitBreaker("notificationService", notificationConfig));

        // 4. Analytics Service - Non-critical, cho phép nhiều failures
        CircuitBreakerConfig analyticsConfig = CircuitBreakerConfig.custom()
            .failureRateThreshold(80)           // 80% → open
            .slowCallRateThreshold(70)
            .waitDurationInOpenState(Duration.ofSeconds(10))
            .slidingWindowSize(200)
            .minimumNumberOfCalls(5)
            .build();
        circuitBreakers.put("analyticsService",
            registry.circuitBreaker("analyticsService", analyticsConfig));

        // Đăng ký global event listeners
        setupGlobalEventListeners();
    }

    private void setupGlobalEventListeners() {
        // Lắng nghe tất cả circuit breakers
        circuitBreakers.values().forEach(cb -> {
            cb.getEventPublisher()
                .onStateTransition(event -> {
                    String name = cb.getName();
                    State toState = event.getStateTransition().getToState();

                    log.info("CircuitBreaker '{}' state changed to {}", name, toState);

                    // Alert nếu circuit mở
                    if (toState == State.OPEN) {
                        alertCircuitOpen(name);
                    } else if (toState == State.CLOSED) {
                        alertCircuitClosed(name);
                    }
                });
        });
    }

    // ═══════════════════════════════════════════════════════════
    // GỌI CÁC SERVICES VỚI CIRCUIT BREAKERS TƯƠNG ỨNG
    // ═══════════════════════════════════════════════════════════

    public Optional<User> getUser(String userId) {
        CircuitBreaker cb = circuitBreakers.get("userService");
        Supplier<Optional<User>> operation = () ->
            Optional.ofNullable(userService.getUser(userId));

        Supplier<Optional<User>> decorated = Decorators.ofSupplier(operation)
            .withCircuitBreaker(cb)
            .decorate();

        return Try.of(decorated)
            .recover(e -> {
                log.warn("User service failed, returning empty", e);
                return Optional.empty();
            })
            .get();
    }

    public PaymentResult processPayment(Payment payment) {
        CircuitBreaker cb = circuitBreakers.get("paymentService");
        Supplier<PaymentResult> operation = () ->
            paymentService.process(payment);

        Supplier<PaymentResult> decorated = Decorators.ofSupplier(operation)
            .withCircuitBreaker(cb)
            .decorate();

        return Try.of(decorated)
            .recover(CallNotPermittedException.class, e -> {
                log.error("Payment circuit open");
                return PaymentResult.declined("Payment service unavailable");
            })
            .get();
    }

    public void sendNotification(String message) {
        CircuitBreaker cb = circuitBreakers.get("notificationService");
        Runnable operation = () -> notificationService.send(message);

        Runnable decorated = Decorators.ofRunnable(operation)
            .withCircuitBreaker(cb)
            .decorate();

        // Notification không critical, bỏ qua exception
        Try.run(decorated)
            .onFailure(e -> log.warn("Notification failed: {}", e.getMessage()));
    }

    public AnalyticsData getAnalytics(DateRange range) {
        CircuitBreaker cb = circuitBreakers.get("analyticsService");
        Supplier<AnalyticsData> operation = () ->
            analyticsService.getAnalytics(range);

        Supplier<AnalyticsData> decorated = Decorators.ofSupplier(operation)
            .withCircuitBreaker(cb)
            .decorate();

        return Try.of(decorated)
            .recover(e -> {
                log.warn("Analytics failed, returning empty data");
                return AnalyticsData.empty();
            })
            .get();
    }

    // ═══════════════════════════════════════════════════════════
    // MONITORING - LẤY TRẠNG THÁI TẤT CẢ CIRCUIT BREAKERS
    // ═══════════════════════════════════════════════════════════

    public Map<String, CircuitBreakerStatus> getAllStatuses() {
        Map<String, CircuitBreakerStatus> statuses = new HashMap<>();

        circuitBreakers.forEach((name, cb) -> {
            CircuitBreakerMetrics metrics = cb.getMetrics();
            statuses.put(name, new CircuitBreakerStatus(
                name,
                cb.getState().toString(),
                metrics.getFailureRate(),
                metrics.getSlowCallRate(),
                metrics.getNumberOfSuccessfulCalls(),
                metrics.getNumberOfFailedCalls()
            ));
        });

        return statuses;
    }

    // Helper methods
    private void alertCircuitOpen(String serviceName) {
        // Gửi alert
    }

    private void alertCircuitClosed(String serviceName) {
        // Gửi notification
    }
}

// DTO
record CircuitBreakerStatus(
    String name,
    String state,
    float failureRate,
    float slowCallRate,
    long successfulCalls,
    long failedCalls
) {}
```

---

### Ví Dụ 12: Graceful Degradation (Hạ Cấp graceful)

```java
// ═══════════════════════════════════════════════════════════════
// GRACEFUL DEGRADATION - GIẢM CHẤT LƯỢNG THAY VÌ FAIL HOÀN TOÀN
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class GracefulDegradationService {

    private final CircuitBreaker circuitBreaker;

    public GracefulDegradationService() {
        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
            .failureRateThreshold(50)
            .waitDurationInOpenState(Duration.ofSeconds(30))
            .slidingWindowSize(100)
            .build();

        this.circuitBreaker = CircuitBreaker.of("gracefulService", config);
    }

    // ═══════════════════════════════════════════════════════════
    // STRATEGY 1: TRẢ VỀ CACHED DATA
    // ═══════════════════════════════════════════════════════════

    public ProductDetail getProductDetail(Long productId) {
        Supplier<ProductDetail> operation = () -> fetchProductFromAPI(productId);

        Supplier<ProductDetail> decorated = Decorators.ofSupplier(operation)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        return Try.of(decorated)
            .recover(CallNotPermittedException.class, e -> {
                log.warn("API unavailable, returning cached product");
                return getCachedProduct(productId);
            })
            .get();
    }

    private ProductDetail getCachedProduct(Long productId) {
        // Lấy từ cache
        return productCache.get(productId)
            .orElse(ProductDetail.createDefault(productId));
    }

    // ═══════════════════════════════════════════════════════════
    // STRATEGY 2: TRẢ VỀ DỮ LIỆU MẶC ĐỊNH
    // ═══════════════════════════════════════════════════════════

    public UserProfile getUserProfile(String userId) {
        Supplier<UserProfile> operation = () -> fetchUserProfile(userId);

        Supplier<UserProfile> decorated = Decorators.ofSupplier(operation)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        return Try.of(decorated)
            .recover(e -> {
                log.warn("User profile fetch failed, returning default");
                return UserProfile.createDefault(userId);
            })
            .get();
    }

    // ═══════════════════════════════════════════════════════════
    // STRATEGY 3: GỌI SERVICE THAY THẾ
    // ═══════════════════════════════════════════════════════════

    public SearchResult search(String query) {
        Supplier<SearchResult> primarySearch = () -> primarySearchService.search(query);

        Supplier<SearchResult> decorated = Decorators.ofSupplier(primarySearch)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        return Try.of(decorated)
            .recover(CallNotPermittedException.class, e -> {
                log.warn("Primary search unavailable, using backup");
                return backupSearchService.search(query);
            })
            .recover(e -> {
                log.error("Both searches failed");
                return SearchResult.empty();
            })
            .get();
    }

    // ═══════════════════════════════════════════════════════════
    // STRATEGY 4: TRẢ VỀ PARTIAL DATA
    // ═══════════════════════════════════════════════════════════

    public Dashboard getDashboard(String userId) {
        Supplier<Dashboard> operation = () -> buildFullDashboard(userId);

        Supplier<Dashboard> decorated = Decorators.ofSupplier(operation)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        return Try.of(decorated)
            .recover(e -> {
                log.warn("Full dashboard unavailable, building partial dashboard");
                return buildPartialDashboard(userId);
            })
            .get();
    }

    private Dashboard buildFullDashboard(String userId) {
        // Gọi nhiều services
        User user = userService.getUser(userId);
        List<Order> orders = orderService.getOrders(userId);
        Stats stats = statsService.getStats(userId);
        Recommendations recs = recommendationService.getRecommendations(userId);

        return new Dashboard(user, orders, stats, recs);
    }

    private Dashboard buildPartialDashboard(String userId) {
        // Chỉ gọi services có thể gọi được
        User user = userService.getUser(userId);
        List<Order> orders = Collections.emptyList();
        Stats stats = Stats.empty();
        Recommendations recs = Recommendations.empty();

        return new Dashboard(user, orders, stats, recs);
    }

    // ═══════════════════════════════════════════════════════════
    // STRATEGY 5: TRẢ VỀ STALE DATA (CŨ)
    // ═══════════════════════════════════════════════════════════

    public PriceInfo getProductPrice(Long productId) {
        Supplier<PriceInfo> operation = () -> fetchCurrentPrice(productId);

        Supplier<PriceInfo> decorated = Decorators.ofSupplier(operation)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        return Try.of(decorated)
            .recover(e -> {
                log.warn("Price service unavailable, returning stale price");
                return getStalePrice(productId);
            })
            .get();
    }

    private PriceInfo getStalePrice(Long productId) {
        // Lấy giá cũ từ database/cache
        PriceInfo stalePrice = priceCache.get(productId);
        if (stalePrice != null) {
            stalePrice.setStale(true);
        }
        return stalePrice;
    }
}
```

---

### Ví Dụ 13: Circuit Breaker Cho Từng Loại Exception

```java
// ═══════════════════════════════════════════════════════════════
// CUSTOM EXCEPTION HANDLING VỚI CIRCUIT BREAKER
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class ExceptionSpecificCircuitBreakerService {

    private final CircuitBreakerRegistry registry;

    public ExceptionSpecificCircuitBreakerService() {
        this.registry = CircuitBreakerRegistry.ofDefaults();
    }

    // ═══════════════════════════════════════════════════════════
    // VÍ DỤ 1: KHÁC NHAU CHO TỪNG LOẠI EXCEPTION
    // ═══════════════════════════════════════════════════════════

    public CircuitBreakerConfig createConfigForApiCalls() {
        return CircuitBreakerConfig.custom()
            // Đăng ký exceptions cần theo dõi
            .recordExceptions(
                IOException.class,                    // Network errors
                SocketTimeoutException.class,         // Timeouts
                ServiceUnavailableException.class,    // 503
                InternalServerErrorException.class,  // 500
                BadGatewayException.class             // 502
            )

            // Bỏ qua exceptions không cần theo dõi
            .ignoreExceptions(
                NotFoundException.class,             // 404 - không cần retry
                UnauthorizedException.class,          // 401 - auth lỗi
                ValidationException.class,            // 400 - data lỗi
                IllegalArgumentException.class        // Client error
            )

            // Custom predicate cho failure
            .recordFailurePredicate(throwable -> {
                // Custom logic: chỉ coi là failure nếu là server error
                if (throwable instanceof HttpClientErrorException ex) {
                    // 4xx errors không phải failure
                    return ex.getStatusCode().is5xxServerError();
                }
                return true;  // IOException, timeout = failure
            })

            .build();
    }

    // ═══════════════════════════════════════════════════════════
    // VÍ DỤ 2: CUSTOM FAILURE PREDICATE PHỨC TẠP
    // ═══════════════════════════════════════════════════════════

    public CircuitBreakerConfig createConfigForHttpClient() {
        return CircuitBreakerConfig.custom()
            // Coi là failure nếu:
            .recordFailurePredicate(throwable -> {
                if (throwable instanceof FeignException ex) {
                    // Feign exceptions
                    int status = ex.status();

                    // 5xx và timeout = failure
                    if (status >= 500 || status == -1) {
                        return true;
                    }

                    // 404 có thể là failure tùy use case
                    // (ví dụ: user service trả 404 = failure)
                    if (status == 404) {
                        return true;  // Đổi thành false nếu 404 OK
                    }

                    return false;
                }

                // IO exceptions luôn là failure
                return throwable instanceof IOException;
            })

            // Bỏ qua
            .ignoreExceptions(
                // Auth errors - không retry
                UnauthorizedException.class,
                ForbiddenException.class,

                // Validation - data lỗi
                ValidationException.class,
                ConstraintViolationException.class,

                // Client errors không cần retry
                BadRequestException.class
            )

            .build();
    }

    // ═══════════════════════════════════════════════════════════
    // VÍ DỤ 3: IGNORE EXCEPTION PREDICATE
    // ═══════════════════════════════════════════════════════════

    public CircuitBreakerConfig createConfigWithIgnorePredicate() {
        return CircuitBreakerConfig.custom()
            .recordExceptions(IOException.class, RuntimeException.class)

            // Ignore nếu là business exception
            .ignoreExceptionPredicate(throwable -> {
                if (throwable instanceof BusinessException be) {
                    // Ignore nếu là non-retryable business exception
                    return !be.isRetryable();
                }
                return false;
            })

            .build();
    }

    // ═══════════════════════════════════════════════════════════
    // SỬ DỤNG VỚI CUSTOM EXCEPTION HANDLING
    // ═══════════════════════════════════════════════════════════

    public String callService(String id) {
        CircuitBreakerConfig config = createConfigForApiCalls();
        CircuitBreaker circuitBreaker = registry.circuitBreaker("api", config);

        Supplier<String> operation = () -> {
            try {
                return apiClient.call(id);
            } catch (FeignException e) {
                // Xử lý riêng theo status code
                return handleFeignException(e);
            }
        };

        Supplier<String> decorated = Decorators.ofSupplier(operation)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        return Try.of(decorated)
            .recover(CallNotPermittedException.class, e -> {
                return "Service unavailable - circuit open";
            })
            .get();
    }

    private String handleFeignException(FeignException e) {
        int status = e.status();

        return switch (status) {
            case 400 -> "Bad request - check input";
            case 401 -> "Unauthorized - check credentials";
            case 403 -> "Forbidden - no permission";
            case 404 -> "Resource not found";
            case 429 -> "Rate limited - try later";
            case 500, 502, 503, 504 -> {
                log.error("Server error: {}", status);
                throw new ServiceUnavailableException(status);
            }
            default -> throw e;
        };
    }
}
```

---

### Ví Dụ 14: Health Check Endpoint Với Circuit Breaker Status

```java
// ═══════════════════════════════════════════════════════════════
// HEALTH CHECK ENDPOINT VỚI CIRCUIT BREAKER STATUS
// ═══════════════════════════════════════════════════════════════

@RestController
@RequestMapping("/api/health")
@Slf4j
public class HealthCheckController {

    private final CircuitBreakerRegistry circuitBreakerRegistry;
    private final ServiceDependencies services;

    public HealthCheckController(
            CircuitBreakerRegistry registry,
            ServiceDependencies services) {
        this.circuitBreakerRegistry = registry;
        this.services = services;
    }

    @GetMapping
    public ResponseEntity<HealthResponse> health() {
        HealthResponse response = new HealthResponse();

        // Kiểm tra các service dependencies
        Map<String, ServiceHealth> serviceHealths = new HashMap<>();

        services.getAllServices().forEach(serviceName -> {
            ServiceHealth health = checkServiceHealth(serviceName);
            serviceHealths.put(serviceName, health);
        });

        response.setServices(serviceHealths);

        // Overall health status
        boolean allHealthy = serviceHealths.values().stream()
            .allMatch(ServiceHealth::isHealthy);

        if (allHealthy) {
            response.setStatus("UP");
            return ResponseEntity.ok(response);
        } else {
            boolean anyCriticalDown = serviceHealths.entrySet().stream()
                .filter(e -> e.getValue().isCritical())
                .anyMatch(e -> !e.getValue().isHealthy());

            if (anyCriticalDown) {
                response.setStatus("DOWN");
                return ResponseEntity.status(503).body(response);
            } else {
                response.setStatus("DEGRADED");
                return ResponseEntity.status(200).body(response);
            }
        }
    }

    private ServiceHealth checkServiceHealth(String serviceName) {
        try {
            CircuitBreaker cb = circuitBreakerRegistry.circuitBreaker(serviceName);
            CircuitBreakerMetrics metrics = cb.getMetrics();

            ServiceHealth health = new ServiceHealth();
            health.setName(serviceName);
            health.setState(cb.getState().toString());
            health.setFailureRate(metrics.getFailureRate());
            health.setSlowCallRate(metrics.getSlowCallRate());
            health.setHealthy(cb.getState() == State.CLOSED);

            return health;

        } catch (Exception e) {
            log.error("Error checking health for {}", serviceName, e);
            ServiceHealth health = new ServiceHealth();
            health.setName(serviceName);
            health.setState("UNKNOWN");
            health.setHealthy(false);
            health.setError(e.getMessage());
            return health;
        }
    }

    @GetMapping("/{serviceName}")
    public ResponseEntity<ServiceHealth> serviceHealth(@PathVariable String serviceName) {
        ServiceHealth health = checkServiceHealth(serviceName);

        if (health.isHealthy()) {
            return ResponseEntity.ok(health);
        } else {
            return ResponseEntity.status(503).body(health));
        }
    }

    @PostMapping("/{serviceName}/reset")
    public ResponseEntity<String> resetCircuit(@PathVariable String serviceName) {
        try {
            CircuitBreaker cb = circuitBreakerRegistry.circuitBreaker(serviceName);
            cb.reset();
            return ResponseEntity.ok("Circuit breaker reset successfully");
        } catch (Exception e) {
            return ResponseEntity.badRequest().body("Error: " + e.getMessage());
        }
    }

    @PostMapping("/{serviceName}/force-open")
    public ResponseEntity<String> forceOpenCircuit(@PathVariable String serviceName) {
        try {
            CircuitBreaker cb = circuitBreakerRegistry.circuitBreaker(serviceName);
            cb.transitionToOpenState();
            return ResponseEntity.ok("Circuit breaker forced to OPEN");
        } catch (Exception e) {
            return ResponseEntity.badRequest().body("Error: " + e.getMessage());
        }
    }

    @PostMapping("/{serviceName}/force-closed")
    public ResponseEntity<String> forceCloseCircuit(@PathVariable String serviceName) {
        try {
            CircuitBreaker cb = circuitBreakerRegistry.circuitBreaker(serviceName);
            cb.transitionToClosedState();
            return ResponseEntity.ok("Circuit breaker forced to CLOSED");
        } catch (Exception e) {
            return ResponseEntity.badRequest().body("Error: " + e.getMessage());
        }
    }
}

// DTOs
public class HealthResponse {
    private String status;
    private Map<String, ServiceHealth> services;

    // Getters, setters
}

public class ServiceHealth {
    private String name;
    private String state;
    private float failureRate;
    private float slowCallRate;
    private boolean healthy;
    private boolean critical;
    private String error;

    // Getters, setters, isHealthy()
}
```

---

### Ví Dụ 15: Circuit Breaker Cho Kafka/Messaging

```java
// ═══════════════════════════════════════════════════════════════
// CIRCUIT BREAKER CHO MESSAGE HANDLERS
// ═══════════════════════════════════════════════════════════════

@Service
@Slf4j
public class MessageHandlerWithCircuitBreaker {

    private final CircuitBreaker circuitBreaker;
    private final MessageConsumer messageConsumer;

    public MessageHandlerWithCircuitBreaker(MessageConsumer messageConsumer) {
        this.messageConsumer = messageConsumer;

        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
            .failureRateThreshold(50)
            .slowCallRateThreshold(30)
            .slowCallDurationThreshold(Duration.ofSeconds(5))
            .waitDurationInOpenState(Duration.ofSeconds(30))
            .slidingWindowSize(100)
            .minimumNumberOfCalls(20)
            .recordExceptions(
                MessageProcessingException.class,
                MessageAckException.class,
                SerializationException.class
            )
            .ignoreExceptions(
                InvalidMessageException.class,  // Message lỗi, bỏ qua
                MessageNotFoundException.class   // Không tìm thấy, bỏ qua
            )
            .build();

        this.circuitBreaker = CircuitBreaker.of("messageHandler", config);
    }

    // ═══════════════════════════════════════════════════════════
    // XỬ LÝ MESSAGE VỚI CIRCUIT BREAKER
    // ═══════════════════════════════════════════════════════════

    public void handleMessage(Message message) {
        Supplier<Boolean> operation = () -> {
            processMessage(message);
            return true;
        };

        Supplier<Boolean> decorated = Decorators.ofSupplier(operation)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        Try.of(decorated)
            .onSuccess(v -> acknowledgeMessage(message))
            .onFailure(e -> {
                log.error("Message processing failed", e);
                handleFailure(message, e);
            })
            .recover(CallNotPermittedException.class, e -> {
                // Circuit open - message sẽ được xử lý sau
                log.warn("Circuit open, requeueing message");
                requeueMessage(message);
                return false;
            });
    }

    private void processMessage(Message message) {
        // Xử lý message
        messageConsumer.process(message);
    }

    private void acknowledgeMessage(Message message) {
        message.ack();
    }

    private void handleFailure(Message message, Throwable e) {
        if (shouldRetry(message)) {
            retryMessage(message);
        } else {
            deadLetterMessage(message, e);
        }
    }

    private boolean shouldRetry(Message message) {
        int retryCount = message.getHeader("retryCount", 0);
        return retryCount < 3;
    }

    private void retryMessage(Message message) {
        int retryCount = message.getHeader("retryCount", 0);
        message.setHeader("retryCount", retryCount + 1);
        message.requeue();
    }

    private void deadLetterMessage(Message message, Throwable e) {
        log.error("Message sent to dead letter: {}", message.getId(), e);
        message.deadLetter(e.getMessage());
    }

    private void requeueMessage(Message message) {
        message.requeue();
    }

    // ═══════════════════════════════════════════════════════════
    // BATCH MESSAGE PROCESSING
    // ═══════════════════════════════════════════════════════════

    public BatchProcessResult processBatch(List<Message> messages) {
        Supplier<BatchProcessResult> operation = () -> {
            BatchProcessResult result = new BatchProcessResult();

            for (Message message : messages) {
                try {
                    processMessage(message);
                    result.incrementSuccess();
                } catch (Exception e) {
                    log.error("Failed to process message: {}", message.getId(), e);
                    result.incrementFailure();
                    handleFailure(message, e);
                }
            }

            return result;
        };

        Supplier<BatchProcessResult> decorated = Decorators.ofSupplier(operation)
            .withCircuitBreaker(circuitBreaker)
            .decorate();

        return Try.of(decorated)
            .recover(CallNotPermittedException.class, e -> {
                log.warn("Circuit open during batch processing");
                return BatchProcessResult.partial(messages.size());
            })
            .get();
    }
}

public class BatchProcessResult {
    private int successCount;
    private int failureCount;

    public void incrementSuccess() { successCount++; }
    public void incrementFailure() { failureCount++; }

    public static BatchProcessResult partial(int total) {
        BatchProcessResult result = new BatchProcessResult();
        result.successCount = 0;
        result.failureCount = total;
        return result;
    }
}
```

---

## Các Lỗi Thường Gặp

### 1. Không Xử Lý CallNotPermittedException

```java
// ❌ SAI: Không handle exception
public String badExample() {
    return circuitBreaker.executeSupplier(() -> service.call());
}

// ✅ ĐÚNG: Handle exception
public String goodExample() {
    try {
        return circuitBreaker.executeSupplier(() -> service.call());
    } catch (CallNotPermittedException e) {
        logger.warn("Circuit is open, returning fallback");
        return "fallback_value";
    }
}
```

### 2. Đặt minimumNumberOfCalls Quá Lớn

```java
// ❌ SAI: Quá lớn - circuit không bao giờ tính được failure rate
CircuitBreakerConfig.badConfig = CircuitBreakerConfig.custom()
    .minimumNumberOfCalls(10000)  // Quá lớn!
    .build();

// ✅ ĐÚNG: Phù hợp với traffic thực tế
CircuitBreakerConfig.goodConfig = CircuitBreakerConfig.custom()
    .minimumNumberOfCalls(100)  // Hoặc ít hơn tùy traffic
    .build();
```

### 3. Quên Ignore Exceptions Không Cần Retry

```java
// ❌ SAI: Tất cả exceptions đều được tính là failure
.retryExceptions(Exception.class)  // Quá rộng!

// ✅ ĐÚNG: Chỉ retry transient errors
.retryExceptions(
    IOException.class,
    SocketTimeoutException.class,
    ServiceUnavailableException.class
)
.ignoreExceptions(
    IllegalArgumentException.class,  // Client error - don't retry
    AuthenticationException.class     // Auth error - don't retry
)
```

### 4. Không Có Fallback

```java
// ❌ SAI: Không có fallback - user nhận exception
String result = circuitBreaker.executeSupplier(() -> service.call());

// ✅ ĐÚNG: Có fallback rõ ràng
String result = Try.of(() ->
        circuitBreaker.executeSupplier(() -> service.call()))
    .recover(CallNotPermittedException.class, e -> "circuit_open_fallback")
    .recover(e -> "generic_fallback")
    .get();
```

### 5. Sliding Window Quá Nhỏ

```java
// ❌ SAI: Window quá nhỏ - dễ false positive
CircuitBreakerConfig.badConfig = CircuitBreakerConfig.custom()
    .slidingWindowSize(5)    // Quá nhỏ!
    .build();

// ✅ ĐÚNG: Window phù hợp với traffic
CircuitBreakerConfig.goodConfig = CircuitBreakerConfig.custom()
    .slidingWindowSize(100)   // Hoặc dùng TIME_BASED
    .slidingWindowType(SlidingWindowType.TIME_BASED)
    .slidingWindowSize(60)    // 60 giây
    .build();
```

---

## Best Practices

### 1. Chọn Ngưỡng Phù Hợp

```
┌─────────────────────────────────────────────────────────────────┐
│                    FAILURE RATE THRESHOLD                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Use Case                │  Recommended Threshold               │
│  ────────────────────────┼───────────────────────              │
│  Critical (Payment)      │  30-40% (nhạy hơn)                   │
│  External API            │  50% (standard)                      │
│  Internal Service        │  50-70% (cho phép một số failures)  │
│  Non-critical            │  70-80% (liberal)                   │
│                                                                 │
│  ⚠️ Quá thấp: False positives - circuit mở không cần thiết    │
│  ⚠️ Quá cao: Không bảo vệ kịp thời                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2. Cấu Hình waitDurationInOpenState

```
┌─────────────────────────────────────────────────────────────────┐
│                    WAIT DURATION IN OPEN STATE                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Backend Type          │  Recommended Wait Duration              │
│  ─────────────────────┼────────────────────────────────         │
│  External API          │  30-60 seconds (cần thời gian phục hồi)│
│  Database              │  10-30 seconds                         │
│  Internal Service      │  10-20 seconds                         │
│  Cached Service        │  5-10 seconds                          │
│                                                                 │
│  ⚠️ Quá ngắn: Backend chưa kịp phục hồi → lại fail ngay      │
│  ⚠️ Quá dài: User phải đợi lâu khi service đã phục hồi      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3. Theo Dõi Metrics

```java
// Luôn đăng ký metrics để monitoring
circuitBreaker.getEventPublisher()
    .onStateTransition(event -> {
        // Gửi metrics
        metricsService.record("circuit.state",
            event.getStateTransition().getToState().toString());
    });

// Kiểm tra metrics định kỳ
CircuitBreakerMetrics metrics = circuitBreaker.getMetrics();
System.out.println("Failure Rate: " + metrics.getFailureRate() + "%");
System.out.println("Slow Call Rate: " + metrics.getSlowCallRate() + "%");
System.out.println("State: " + circuitBreaker.getState());
```

### 4. Đặt Tên Có Ý Nghĩa

```java
// ❌ Tên không rõ ràng
CircuitBreaker cb1 = registry.circuitBreaker("cb1");
CircuitBreaker cb2 = registry.circuitBreaker("external");

// ✅ Tên rõ ràng, có context
CircuitBreaker paymentGateway = registry.circuitBreaker("paymentGateway");
CircuitBreaker userService = registry.circuitBreaker("userService");
CircuitBreaker inventoryApi = registry.circuitBreaker("inventoryApi");
```

### 5. Test Circuit Breaker

```java
@Test
void shouldOpenCircuitAfterFailures() {
    // Given: Service luôn fail
    when(service.call()).thenThrow(new RuntimeException("Error"));

    CircuitBreakerConfig config = CircuitBreakerConfig.custom()
        .failureRateThreshold(50)
        .minimumNumberOfCalls(3)
        .slidingWindowSize(10)
        .build();
    CircuitBreaker circuitBreaker = CircuitBreaker.of("test", config);

    // When: Gọi 3 lần (đều fail)
    for (int i = 0; i < 3; i++) {
        try {
            circuitBreaker.executeSupplier(() -> service.call());
        } catch (Exception e) {
            // Ignore
        }
    }

    // Then: Circuit phải OPEN
    assertEquals(State.OPEN, circuitBreaker.getState());
}

@Test
void shouldCloseCircuitAfterRecovery() {
    // Given: Circuit OPEN
    circuitBreaker.transitionToOpenState();

    // When: Chờ và thử call
    Thread.sleep(waitDuration.toMillis() + 100);

    // Mock service thành công
    when(service.call()).thenReturn("success");
    circuitBreaker.executeSupplier(() -> service.call());

    // Then: Circuit CLOSED
    assertEquals(State.CLOSED, circuitBreaker.getState());
}
```

---

## Tóm Tắt

### Các Khái Niệm Quan Trọng

| Khái niệm | Giải thích ngắn gọn |
|-----------|---------------------|
| **Circuit Breaker** | "Cầu dao điện" tự động ngắt khi có quá nhiều failures |
| **CLOSED** | Trạng thái bình thường - mọi requests đều được thực thi |
| **OPEN** | Trạng thái ngắt - tất cả requests bị từ chối |
| **HALF_OPEN** | Trạng thái thử nghiệm - cho phép một số requests để kiểm tra |
| **Sliding Window** | Cửa sổ trượt theo dõi kết quả của N calls gần nhất |
| **Failure Rate** | Tỷ lệ phần trăm calls thất bại |
| **Slow Call** | Call có thời gian > ngưỡng quy định |
| **Fallback** | Giá trị/trạng thái thay thế khi circuit open |
| **Thread Safety** | AtomicReference + synchronized operations |

### Thứ Tự Decorators Khuyến Nghị

```java
Supplier<String> protected = Decorators.ofSupplier(operation)
    .withBulkhead(bulkhead)        // 1. Giới hạn concurrency
    .withRateLimiter(rateLimiter)  // 2. Giới hạn rate
    .withCircuitBreaker(cb)        // 3. Bảo vệ against failures
    .withRetry(retry)              // 4. Retry transient errors
    .decorate();
```

### Checklist Trước Khi Deploy

- [ ] Đặt `failureRateThreshold` phù hợp với use case
- [ ] Đặt `waitDurationInOpenState` đủ để backend phục hồi
- [ ] Đặt `minimumNumberOfCalls` phù hợp với traffic
- [ ] Cấu hình `recordExceptions` và `ignoreExceptions`
- [ ] Có fallback plan rõ ràng
- [ ] Đăng ký event listeners để monitor
- [ ] Đặt tên có ý nghĩa cho Circuit Breaker
- [ ] Test các trường hợp: success, failure, timeout, circuit states
- [ ] Monitoring metrics: failure rate, slow call rate, state transitions

---

## Liên Kết

- [Phần 1: Giới thiệu](../00-gioi-thieu.md)
- [Phần 3: Retry](../02-retry.md)
- [Phần 4: Rate Limiter](../03-rate-limiter.md)
- [Phần 5: Bulkhead](../04-bulkhead.md)
- [Phần 6: TimeLimiter](../05-timelimiter.md)
- [Phần 7: Cache](../06-cache.md)
