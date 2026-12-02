# Service design (Q&A)

- **Domain:** Microservices
- **Week:** Week 7

## Mục lục
- [Service design (Q\&A)](#service-design-qa)
  - [Mục lục](#mục-lục)
  - [Reference](#reference)
  - [Key concepts](#key-concepts)
    - [Context](#context)
    - [Problem](#problem)
    - [Forces](#forces)
    - [Solution](#solution)
    - [Examples](#examples)
    - [Resulting context](#resulting-context)
    - [Related patterns](#related-patterns)
    - [Known uses](#known-uses)
    - [See also](#see-also)
  - [Q\&A](#qa)
  - [Hands-on](#hands-on)
  - [Done](#done)
  - [Slide](#slide)

## Reference
- [Microservice Architecture pattern](https://microservices.io/patterns/microservices.html)

## Key concepts

Note theo đúng thứ tự và tên mục của bài gốc (Chris Richardson, "Pattern: Microservice Architecture"). Bài là một pattern trả lời câu hỏi: nên tổ chức ứng dụng thành các thành phần deploy được như thế nào.

### Context
- Tổ chức xây một ứng dụng doanh nghiệp quan trọng, cần ra thay đổi nhanh, thường xuyên và đáng tin cậy (đo bằng DORA metrics).
- Đội ngũ chia thành các team nhỏ, ít phụ thuộc nhau, đủ kỹ năng; dùng DevOps và continuous deployment qua pipeline tự động.
- Mỗi team sở hữu một hoặc vài **subdomain** (một năng lực nghiệp vụ): gồm business logic (entity, aggregate) và các adapter ra bên ngoài.
- Một operation có thể được gọi bởi request sync hoặc async, bởi event từ service khác, hoặc theo thời gian, và có thể đổi hoặc truy vấn dữ liệu của nhiều subdomain.

### Problem
- Làm sao gom các subdomain thành một hoặc nhiều thành phần có thể deploy và chạy được?

### Forces
Sơ đồ: [diagrams.md, mục 1](diagrams.md#1-forces-hai-nhóm-lực-kéo-ngược-nhau)

Hai cái tên lấy từ vật lý. Dark energy làm vũ trụ giãn ra (đẩy ra xa), dark matter có lực hấp dẫn nên gom mọi thứ lại gần nhau. Tác giả mượn hình ảnh đó:
- **Dark energy** là các lực đẩy bạn tách ứng dụng thành nhiều service nhỏ.
- **Dark matter** là các lực kéo bạn giữ mọi thứ chung một chỗ (monolith).

Chỉ là cách đặt tên. Ý chính: chia nhỏ thì được lợi này nhưng chịu cái giá kia, cần cân bằng hai bên.

| Dark energy (nên tách) | Nghĩa là gì |
|---|---|
| Thành phần đơn giản | Service nhỏ thì đọc code và bảo trì dễ |
| Team tự chủ | Team nào lo service đó, tự deploy, không chờ team khác |
| Pipeline nhanh | Code ít thì build và test nhanh |
| Nhiều tech stack | Service này Java, service kia Python cũng được |
| Tách theo đặc tính | Phần cần bảo mật hoặc tài nguyên riêng thì tách riêng |

| Dark matter (nên gộp) | Nghĩa là gì |
|---|---|
| Tương tác đơn giản | Gọi hàm trong cùng app dễ debug hơn gọi qua mạng |
| Tương tác hiệu quả | Gọi mạng nhiều lần hoặc truyền dữ liệu lớn thì chậm |
| ACID hơn BASE | Một DB một transaction là xong, tách DB phải dùng saga (eventual consistency) |
| Giảm runtime coupling | A gọi B, B chết thì A lỗi. Gộp chung ít điểm chết hơn |
| Giảm design time coupling | Một thay đổi mà phải sửa nhiều service cùng lúc thì rất mệt |

Ví dụ "đặt hàng" cần trừ kho và tạo đơn:
- **Gộp chung:** một hàm, một transaction, lỗi thì rollback hết. Đơn giản, nhanh, nhưng cả app là một khối, sửa gì cũng phải deploy lại cả khối.
- **Tách nhỏ:** Order service và Inventory service có DB riêng, mỗi team deploy độc lập (dark energy). Nhưng phải gọi qua mạng, dùng saga để giữ dữ liệu nhất quán, và Inventory chết thì đặt hàng cũng bị ảnh hưởng (dark matter).

Kết luận: hai nhóm lực kéo ngược nhau nên không có đáp án đúng cho mọi trường hợp. Microservices hợp khi lực đẩy (team tự chủ, deploy nhanh) lớn hơn lực kéo (độ phức tạp của giao tiếp phân tán). Dark energy trả lời "vì sao nên tách", dark matter trả lời "vì sao đừng tách quá tay".

### Solution
- Chia ứng dụng thành **hai hoặc nhiều service** deploy độc lập và ít phụ thuộc nhau. Mỗi service chứa một hoặc nhiều subdomain.
- Mỗi subdomain thuộc đúng một service (trừ các subdomain dạng thư viện dùng chung). Service thuộc về team sở hữu subdomain đó.
- Thường có **API Gateway** làm cổng vào. Một số operation chạy trong một service, số khác phân tán qua nhiều service và dùng các service collaboration pattern.
- Để deploy độc lập, mỗi service thường có repo và pipeline riêng.

Sơ đồ: [diagrams.md, mục 2](diagrams.md#2-solution-cấu-trúc-microservices)

### Examples
- Ví dụ trong bài: ứng dụng e-commerce giả định gồm `StoreFrontUI` và các service backend: kiểm tra tín dụng, quản lý tồn kho, giao hàng.
- Bài trỏ tới các ứng dụng mẫu của tác giả trên GitHub (eventuate.io/exampleapps.html).

Sơ đồ: [diagrams.md, mục 3](diagrams.md#3-examples-ứng-dụng-e-commerce)

### Resulting context
**Benefits:**
- Service đơn giản (ít subdomain, có thể chỉ một).
- Team tự chủ: tự phát triển, test, deploy service của mình.
- Pipeline deploy nhanh vì service nhỏ.
- Mỗi service dùng được tech stack riêng, nâng cấp độc lập.
- Tách subdomain theo đặc tính: scale, availability, bảo mật.

**Drawbacks (đều là "có thể xảy ra"):**
- Một số operation phân tán phức tạp, khó hiểu, khó gỡ lỗi.
- Một số operation phân tán kém hiệu quả.
- Có thể cần transaction phức tạp, eventual consistency (không ACID), vì mỗi service có database riêng.
- Một số operation phân tán gây runtime coupling chặt, làm giảm availability.
- Nguy cơ design time coupling chặt, buộc phải sửa đồng loạt.

**Issues:**
- *Thiết kế kiến trúc tốt với Assemblage:* trước hết quyết định dùng monolith hay microservices, rồi thiết kế kiến trúc service tốt, tránh các tương tác phức tạp hoặc kém hiệu quả, transaction eventual consistency phức tạp và runtime coupling chặt. Assemblage là quy trình dùng hai nhóm lực ở trên để gom subdomain; kết quả có thể là monolith hoặc microservices.
- *Thiết kế operation phân tán:* khó vì mỗi service một database. Cách giải: dùng **service collaboration pattern**, biến operation phân tán thành chuỗi local transaction:
  - **Saga:** command phân tán là chuỗi local transaction.
  - **Command-side replica:** sao chép dữ liệu chỉ đọc sang service xử lý command.
  - **API composition:** query phân tán là chuỗi local query.
  - **CQRS:** query phân tán là chuỗi local query.
  - Saga, Command-side replica và CQRS dùng async messaging; thường cần **Transaction Outbox** để vừa cập nhật entity vừa gửi message một cách nguyên tử.

Sơ đồ: [diagrams.md, mục 4](diagrams.md#4-issues-operation-phân-tán-và-service-collaboration-pattern), [mục 5](diagrams.md#5-benefits-và-drawbacks)

### Related patterns
- **Monolithic architecture:** phương án thay thế.
- **Service collaboration patterns:** Saga, Command-side replica, API composition, CQRS.
- **Messaging** và **Remote Procedure Invocation:** hai kiểu giao tiếp giữa service.
- **Database per Service:** mỗi service một database để ít phụ thuộc nhau.
- **API Gateway:** cách client truy cập các service.
- **Client-side Discovery** và **Server-side Discovery:** định tuyến request đến instance còn sống.
- **Testing:** Service Component Test, Service Integration Contract Test.
- **Circuit Breaker**, **Access Token**.
- **Observability:** log aggregation, application metrics, audit logging, distributed tracing, exception tracking, health check API, log deployments and changes.
- **UI:** server-side page fragment composition, client-side UI composition.
- **Deployment:** Single Service per Host, Multiple Services per Host.
- **Cross-cutting:** Microservice chassis, Externalized configuration.

### Known uses
- Netflix, Amazon, eBay đều đã chuyển từ monolith sang kiến trúc microservices hoặc service-oriented. Bài nêu số liệu quy mô, ví dụ Netflix xử lý hơn một tỷ API call mỗi ngày.

### See also
- Bài nói Jfokus 2020 "Cubes, Hexagons, Triangles, and More - Understanding Microservices".
- Sách "Microservices Patterns" của tác giả.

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
