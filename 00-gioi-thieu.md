# Tài Liệu Resilience4j - So Sánh Với Netflix Hystrix

## Tổng Quan

Resilience4j là thư viện fault tolerance nhẹ, được thiết kế cho lập trình hàm (functional programming). Đây là phiên bản thay thế hiện đại cho Netflix Hystrix (đã ngừng phát triển).

## Điểm Khác Biệt Chính Với Hystrix

### 1. Cách Tiếp Cận

| Hystrix | Resilience4j |
|---------|--------------|
| Yêu cầu bọc (wrap) calls trong `HystrixCommand` | Cung cấp higher-order functions (decorators) để增强 bất kỳ functional interface nào |
| Tích hợp chặt chẽ vào codebase | Nhẹ, modular - chỉ import những gì cần |

Resilience4j cung cấp decorators để增强:
- **Circuit Breaker**
- **Rate Limiter**
- **Bulkhead**
- **Retry** (thử lại khi thất bại)
- **Cache** (cache kết quả)

### 2. Tính Linh Hoạt Trong Trang Thái Half-Open

**Hystrix:**
- Chỉ thực hiện **1 lần gọi** khi ở trạng thái half-open để quyết định đóng hay mở circuit

**Resilience4j:**
- Cho phép thực hiện **nhiều lần gọi có thể cấu hình** khi ở trạng thái half-open
- So sánh kết quả với ngưỡng có thể cấu hình
- Đưa ra quyết định chính xác hơn về việc đóng/mở circuit

### 3. Phát Hiện Cuộc Gọi Chậm (Slow Call Detection)

**Resilience4j có ưu thế:**
- Circuit Breaker có thể **mở trước khi** hệ thống từ xa thực sự không phản hồi
- Xảy ra khi **quá nhiều cuộc gọi vượt quá ngưỡng thời gian phản hồi**
- Giúp giảm tải hệ thống bên ngoài **trước khi** nó thực sự không phản hồi

### 4. Reactive Programming

Resilience4j cung cấp:
- Custom **Reactor** operators
- Custom **RxJava** operators
- Để decorate bất kỳ reactive type nào với Circuit Breaker, Bulkhead, RateLimiter

### 5. Event Streaming

Cả hai thư viện đều phát ra stream các events hữu ích cho:
- System operators
- Monitoring metrics về execution outcomes và latency

## Ví Dụ So Sánh Code

### Với Hystrix (Cũ)
```java
@HystrixCommand(fallbackMethod = "fallback")
public String callService() {
    return remoteService.doSomething();
}
```

### Với Resilience4j (Mới)
```java
Supplier<String> decoratedSupplier = Decorators.ofSupplier(supplier)
    .withCircuitBreaker(circuitBreaker)
    .withBulkhead(bulkhead)
    .withRetry(retry)
    .decorate();
```

## Kết Luận

**Resilience4j** là lựa chọn tốt hơn vì:
1. Nhẹ và modular - chỉ import what you need
2. Hỗ trợ functional programming với lambda expressions
3. Có thể stack nhiều decorators cùng lúc
4. Cấu hình linh hoạt hơn cho half-open state
5. Phát hiện slow calls trước khi hệ thống thất bại hoàn toàn
6. Tiếp tục được phát triển tích cực

**Lưu ý:** Resilience4j 2 yêu cầu **Java 17** trở lên.

---

## Liên Kết Tham Khảo

- [Trang chính thức Resilience4j](https://resilience4j.readme.io)
- [GitHub Repository](https://github.com/resilience4j/resilience4j)
- [So sánh với Hystrix](https://resilience4j.readme.io/docs/comparison-to-netflix-hystrix)
