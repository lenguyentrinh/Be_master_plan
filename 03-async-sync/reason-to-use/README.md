# Reason to use

- **Domain:** Async / Sync
- **Week:** Week 7

## Mục lục
- [Reason to use](#reason-to-use)
  - [Mục lục](#mục-lục)
  - [Reference](#reference)
  - [Key concepts](#key-concepts)
    - [Introduction](#introduction)
    - [1. Synchronous Communication: The Direct Approach](#1-synchronous-communication-the-direct-approach)
    - [2. Asynchronous Communication: The Event-Driven Approach](#2-asynchronous-communication-the-event-driven-approach)
    - [3. When to Use Synchronous vs. Asynchronous Communication?](#3-when-to-use-synchronous-vs-asynchronous-communication)
    - [4. Debugging \& Monitoring Strategies](#4-debugging--monitoring-strategies)
    - [5. Real-World Case Studies](#5-real-world-case-studies)
    - [Conclusion: Finding the Right Balance](#conclusion-finding-the-right-balance)
  - [Q\&A](#qa)
  - [Hands-on](#hands-on)
  - [Done](#done)
  - [Slide](#slide)

## Reference
- [Synchronous vs. Asynchronous Design Patterns in MicroServices: When to Use What? | Swapnil Kalbande | Medium](https://medium.com/@swapnil.s.kalbande/synchronous-vs-asynchronous-design-patterns-in-microservices-when-to-use-what-b5f893c91696)

## Key concepts

Note theo đúng thứ tự và tên mục của bài gốc. Bài so sánh hai cách các microservice giao tiếp với nhau: gọi trực tiếp và chờ kết quả (sync), hoặc gửi event rồi đi tiếp (async).

### Introduction
- Microservices linh hoạt, dễ scale, nhưng cách các service nói chuyện với nhau ảnh hưởng trực tiếp đến hiệu năng, khả năng chịu lỗi và khả năng scale.
- Câu hỏi chính: gọi trực tiếp và chờ phản hồi (sync), hay bắn event rồi xử lý sau (async)? Khi nào dùng REST, khi nào dùng message queue như Kafka?

### 1. Synchronous Communication: The Direct Approach
- Service A gọi service B và **chờ phản hồi** rồi mới chạy tiếp. Thường dùng REST API hoặc gRPC.
- Ưu điểm: dễ làm, dễ debug, dễ trace request, hợp với việc lấy dữ liệu real-time.
- Nhược điểm: các service bị phụ thuộc chặt (một service lỗi kéo theo lỗi dây chuyền), độ trễ cao vì phải chờ, khó scale khi tải lớn.
- Ví dụ trong bài: Order Service gọi Inventory Service (bằng Feign Client) để kiểm tra tồn kho trước khi đặt hàng. Nếu `inventory-service` chậm hoặc chết thì `order-service` cũng bị ảnh hưởng.

### 2. Asynchronous Communication: The Event-Driven Approach
- Service **không chờ phản hồi**. Nó gửi event vào queue hoặc message broker (Kafka, RabbitMQ), bên nhận xử lý độc lập.
- Ưu điểm: các service lỏng lẻo với nhau, chịu lỗi tốt hơn (message được giữ lại và retry), scale tốt hơn.
- Nhược điểm: khó debug và truy vết lỗi hơn, cần thêm hạ tầng (Kafka, RabbitMQ...).
- Ví dụ trong bài: Order Service là producer gửi event vào topic `order-events`, Inventory Service là consumer (`@KafkaListener`) xử lý sau. Nếu Inventory Service đang tắt, Kafka giữ message và xử lý khi service bật lại.

### 3. When to Use Synchronous vs. Asynchronous Communication?
- **Sync** cho nhu cầu real-time: thanh toán (payment), lấy thông tin user, xác thực đăng nhập.
- **Async** cho nhu cầu scale: xử lý đơn hàng (order fulfillment), gửi email thông báo, xử lý log.
- **Hybrid** (kết hợp, cách bài khuyên): API Gateway (sync) → Events (async) → các service xử lý. Ví dụ: user gửi đơn qua REST API, Order Service publish event, Inventory Service xử lý bất đồng bộ.

### 4. Debugging & Monitoring Strategies
- Sync dễ debug vì có chuỗi gọi trực tiếp. Async cần công cụ chuyên dụng hơn.
- Công cụ cho sync: Spring Boot Actuator, Zipkin, Jaeger.
- Công cụ cho async: Kafka UI, RabbitMQ Monitoring, OpenTelemetry.
- Kỹ thuật:
  - **Correlation ID:** gán một ID duy nhất cho request và truyền qua mọi service để truy vết.
  - **Dead Letter Queue (DLQ):** nơi chứa message xử lý lỗi trong hệ thống async.
  - **Centralized logging và monitoring:** ELK, Prometheus, Grafana để phân tích hiệu năng.

### 5. Real-World Case Studies
- **Uber:** tính giá chuyến đi dùng sync (cần API real-time), còn log chuyến đi và GPS tracking dùng async (xử lý sau).
- **Amazon:** kiểm tra tồn kho dùng sync (user cần trả lời ngay), còn xử lý đơn hàng, email và thông báo giao hàng dùng async.

### Conclusion: Finding the Right Balance
- Cần phản hồi real-time thì dùng sync.
- Hệ thống throughput cao, hướng event thì dùng async.
- Mô hình kết hợp (hybrid) phù hợp nhất để hệ thống vừa scale được vừa chịu lỗi tốt.

## Q&A
- 

## Hands-on
- [ ] 

## Done
- [ ] Read reference
- [ ] Notes written
- [ ] Practice done

## Slide
- Link: 
