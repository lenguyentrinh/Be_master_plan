# Spring Boot

- **Domain:** REST API
- **Week:** Week 5-6

## Mục lục
- [Spring Boot](#spring-boot)
  - [Mục lục](#mục-lục)
  - [Reference](#reference)
  - [Key concepts](#key-concepts)
    - [1. Implementing Resilient Microservices with Resilience4j](#1-implementing-resilient-microservices-with-resilience4j)
    - [2. Custom Monitoring with Spring Boot Actuator](#2-custom-monitoring-with-spring-boot-actuator)
    - [3. Handling Distributed Transactions in Microservices](#3-handling-distributed-transactions-in-microservices)
    - [4. Optimizing Performance with Caching](#4-optimizing-performance-with-caching)
    - [5. Simplifying Asynchronous Programming](#5-simplifying-asynchronous-programming)
    - [6. Spring Cloud Gateway vs. Zuul](#6-spring-cloud-gateway-vs-zuul)
    - [7. Securing Applications with Spring Security](#7-securing-applications-with-spring-security)
    - [8. Event-Driven Microservices](#8-event-driven-microservices)
    - [9. Reactive Programming](#9-reactive-programming)
    - [10. Advanced Configuration Management](#10-advanced-configuration-management)
    - [11. Distributed Tracing](#11-distributed-tracing)
    - [12. API Gateway Advanced Features](#12-api-gateway-advanced-features)
    - [13. Custom Health Indicators and Metrics](#13-custom-health-indicators-and-metrics)
    - [14. Service Mesh Integration](#14-service-mesh-integration)
    - [15. WebSocket and Real-Time Communication](#15-websocket-and-real-time-communication)
    - [16. Batch Processing](#16-batch-processing)
    - [17. Advanced Security Concepts](#17-advanced-security-concepts)
    - [18. Persistence Optimization](#18-persistence-optimization)
    - [19. Concurrency Management](#19-concurrency-management)
    - [20. Testing Best Practices](#20-testing-best-practices)
    - [21. Deployment Optimizations](#21-deployment-optimizations)
    - [22. Internationalization (i18n)](#22-internationalization-i18n)
    - [23. GraphQL Support](#23-graphql-support)
    - [24. Dynamic Routing and Multi-Tenancy](#24-dynamic-routing-and-multi-tenancy)
    - [25. Data Streaming and Processing](#25-data-streaming-and-processing)
    - [26. Job Scheduling and Automation](#26-job-scheduling-and-automation)
    - [27. Plugging in AI and Machine Learning](#27-plugging-in-ai-and-machine-learning)
    - [Conclusion](#conclusion)
  - [Q\&A](#qa)
  - [Hands-on](#hands-on)
  - [Done](#done)
  - [Slide](#slide)

## Reference
- https://codefarm0.medium.com/comprehensive-list-of-advanced-spring-boot-concepts-every-java-developer-should-master-1e46d9e30459

## Key concepts

Note theo đúng thứ tự và tên mục của bài gốc. Bài liệt kê các chủ đề nâng cao của Spring Boot, mỗi mục chỉ nêu ý chính.

### 1. Implementing Resilient Microservices with Resilience4j
Resilience4j là một thư viện Java cung cấp các cơ chế Fault Tolerance (khả năng chịu lỗi), giúp hệ thống hoạt động ổn định hơn khi giao tiếp giữa các service hoặc với dịch vụ bên ngoài gặp sự cố.Resilience4j co 4 cơ chế chính:
- Retry: thử lại khi xảy ra lỗi tạm thời.(1 request)
- Circuit Breaker: ngăn việc gọi liên tục đến service đang gặp lỗi. (n request)
- Bulkhead: giới hạn tài nguyên để tránh cạn kiệt tài nguyên hệ thống. (n request)
- Rate Limiter: kiểm soát số lượng request trong một khoảng thời gian. (n request)

Cách dùng và tích hợp:
- Gắn `@CircuitBreaker` lên method để xử lý lỗi tạm thời.
- Kết hợp Prometheus để xem metrics.
- Không chỉ dùng cho giao tiếp giữa các microservice, mà còn dùng khi ứng dụng gọi SMTP, Payment Gateway, REST API hoặc bất kỳ thao tác nào cần cơ chế chịu lỗi.

### 2. Custom Monitoring with Spring Boot Actuator
- **Spring Boot Actuator** là module có sẵn của Spring Boot, dùng để giám sát ứng dụng đang chạy (health, metrics, thông tin app) qua các endpoint như `/actuator/health`.
- Có thể tự thêm metric hoặc health check riêng.

Ba thành phần hay đi cùng nhau:
- **Actuator:** nằm trong app, chỉ **expose** số liệu ra endpoint (`/actuator/health`, `/actuator/metrics`, `/actuator/prometheus`). Không lưu lịch sử, không vẽ biểu đồ.
- **Prometheus:** công cụ bên ngoài, định kỳ (ví dụ 15 giây) **gọi vào** `/actuator/prometheus` để lấy số liệu (kiểu pull) rồi lưu theo thời gian. Cho phép hỏi "10 phút qua có bao nhiêu request lỗi".
- **Grafana:** công cụ bên ngoài, đọc dữ liệu từ Prometheus rồi **vẽ dashboard** và đặt cảnh báo.
- Luồng: `App (Actuator)` ← kéo số liệu ← `Prometheus` ← đọc ← `Grafana`.
- Trong project: Prometheus scrape `backend:8081/actuator/prometheus` (`monitoring/prometheus/prometheus.yml`), Grafana chạy ở `localhost:3000`, Prometheus ở `localhost:9090`, bật bằng `docker compose --profile monitoring up -d` (`docker-compose.yml:79-111`).

### 3. Handling Distributed Transactions in Microservices
- **Saga pattern**, **Axon Framework** là cách (pattern/framework) đảm bảo dữ liệu nhất quán khi một nghiệp vụ đi qua nhiều service, mỗi service có database riêng.
- **Kafka** là message broker để các service gửi message cho nhau.

### 4. Optimizing Performance with Caching
- **Spring Cache** (`@Cacheable`, `@CachePut`, `@CacheEvict`) dùng để lưu kết quả đã tính vào cache, giảm số lần query DB.
- **Redis**, **Ehcache** là nơi lưu cache.

### 5. Simplifying Asynchronous Programming
- **`@Async`** dùng để chạy method ở thread khác, không bắt request chờ.
- **`TaskExecutor`** là thread pool chạy các task đó.

### 6. Spring Cloud Gateway vs. Zuul
- **Spring Cloud Gateway** và **Zuul** là API Gateway: một cổng vào chung, nhận request rồi chuyển đến đúng service.
- Gateway mới hơn và nhanh hơn Zuul.

### 7. Securing Applications with Spring Security
- **Spring Security** là framework xác thực (authentication) và phân quyền (authorization) cho ứng dụng Spring.
- **OAuth2**, **JWT** là chuẩn đăng nhập bằng token.

### 8. Event-Driven Microservices
- **Spring Cloud Stream** là framework giúp service gửi/nhận event qua message broker (**Kafka**, **RabbitMQ**).
- **Event Sourcing**, **CQRS** là các pattern thiết kế theo event.

### 9. Reactive Programming
- **Spring WebFlux** là framework viết ứng dụng non-blocking, xử lý được nhiều request đồng thời với ít thread.
- **Project Reactor** (`Mono`, `Flux`) là thư viện lập trình reactive nền bên dưới.

### 10. Advanced Configuration Management
- **Spring Cloud Config** dùng để quản lý config tập trung, tách khỏi code.
- **Profile** dùng để đổi config theo môi trường (dev, prod).

### 11. Distributed Tracing
- **Sleuth**, **Zipkin**, **Jaeger** là công cụ theo dấu một request đi qua nhiều service, dùng để debug và tìm chỗ chậm.

### 12. API Gateway Advanced Features
- Là các tính năng nâng cao của **Spring Cloud Gateway**: rate limiting, authentication, sửa request/response bằng filter.

### 13. Custom Health Indicators and Metrics
- **`HealthIndicator`** (của Actuator) dùng để tự viết health check riêng.
- **Micrometer** là thư viện thu thập metrics, dùng để đẩy số liệu sang hệ thống giám sát.

### 14. Service Mesh Integration
- **Istio**, **Linkerd** là service mesh: lớp hạ tầng quản lý traffic, bảo mật, giám sát giữa các service mà không sửa code app.

### 15. WebSocket and Real-Time Communication
- **WebSocket** là giao thức kết nối hai chiều, dùng cho chat, notification real-time.
- **STOMP** là giao thức message chạy trên WebSocket.

### 16. Batch Processing
- **Spring Batch** là framework xử lý lượng dữ liệu lớn theo lô (đọc, xử lý, ghi), ví dụ import file, báo cáo cuối ngày.

### 17. Advanced Security Concepts
- **2FA** là xác thực hai lớp.
- **RBAC**, **ABAC** là mô hình phân quyền theo role hoặc theo thuộc tính.
- **Keycloak** là hệ thống quản lý danh tính (identity) dựng sẵn.

### 18. Persistence Optimization
- Là các kỹ thuật làm truy cập DB nhanh hơn khi dùng **JPA/Hibernate** (projection, native query, partitioning, indexing).

### 19. Concurrency Management
- Là cách xử lý nhiều thread chạy cùng lúc (`@Scheduled`, `@Async`, thread pool), tránh race condition và deadlock.

### 20. Testing Best Practices
- **MockMvc**, **WebTestClient** dùng để test API.
- **Testcontainers** dùng để chạy DB thật trong Docker khi test.
- **Spring Cloud Contract** dùng để test hợp đồng giữa các service.

### 21. Deployment Optimizations
- **GraalVM native image** biên dịch app thành file chạy trực tiếp, khởi động nhanh.
- **Layered JAR** giúp build Docker image nhanh hơn.

### 22. Internationalization (i18n)
- **`MessageSource`** của Spring dùng để hiển thị app theo nhiều ngôn ngữ, message nằm trong file riêng theo locale.

### 23. GraphQL Support
- **GraphQL** là cách thiết kế API khác REST: client tự chọn field cần lấy.
- Spring Boot hỗ trợ viết GraphQL API.

### 24. Dynamic Routing and Multi-Tenancy
- **Multi-tenancy** là một app phục vụ nhiều khách hàng (tenant), dữ liệu mỗi tenant tách riêng theo schema hoặc theo database.

### 25. Data Streaming and Processing
- **Spring Cloud Data Flow** dùng để dựng data pipeline.
- **Kafka Streams**, **Apache Flink** dùng để xử lý dữ liệu dạng stream theo thời gian thực.

### 26. Job Scheduling and Automation
- **`@Scheduled`** chạy task định kỳ đơn giản.
- **Quartz** là thư viện lên lịch phức tạp hơn.

### 27. Plugging in AI and Machine Learning
- **Spring AI** là framework tích hợp model AI/ML vào ứng dụng Spring.
- **TensorFlow**, **PyTorch** là thư viện ML để train và chạy model.

### Conclusion
- Nắm các chủ đề nâng cao này giúp xây ứng dụng enterprise mạnh, scale được và hiệu năng cao. Nên thực hành bằng project và tình huống thực tế.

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
