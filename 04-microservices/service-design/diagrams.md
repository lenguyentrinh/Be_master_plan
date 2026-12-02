# Service design: sơ đồ

Các sơ đồ vẽ lại từ nội dung bài [Microservice Architecture pattern](https://microservices.io/patterns/microservices.html), không phải bản sao hình gốc. Dùng Mermaid, xem được trên GitHub hoặc VS Code (cài extension Markdown Preview Mermaid).

## Mục lục
- [1. Forces: hai nhóm lực kéo ngược nhau](#1-forces-hai-nhóm-lực-kéo-ngược-nhau)
- [2. Solution: cấu trúc microservices](#2-solution-cấu-trúc-microservices)
- [3. Examples: ứng dụng e-commerce](#3-examples-ứng-dụng-e-commerce)
- [4. Issues: operation phân tán và service collaboration pattern](#4-issues-operation-phân-tán-và-service-collaboration-pattern)
- [5. Benefits và Drawbacks](#5-benefits-và-drawbacks)

## 1. Forces: hai nhóm lực kéo ngược nhau

```mermaid
flowchart LR
    DE["Dark energy forces<br/>(đẩy về phía TÁCH NHỎ)<br/>- Thành phần đơn giản<br/>- Team tự chủ<br/>- Pipeline deploy nhanh<br/>- Nhiều tech stack<br/>- Tách theo đặc tính"]
    A["Ứng dụng<br/>các subdomain"]
    DM["Dark matter forces<br/>(kéo về phía GIỮ GỘP)<br/>- Tương tác đơn giản<br/>- Tương tác hiệu quả<br/>- Ưu tiên ACID hơn BASE<br/>- Ít runtime coupling<br/>- Ít design time coupling"]
    DE -->|"tách ra"| A
    DM -->|"giữ gộp"| A
    A --> R{"Assemblage:<br/>cân bằng hai nhóm lực"}
    R --> M["Monolith"]
    R --> MS["Microservices"]
```

Ý chính: không có đáp án đúng sẵn. Cân hai nhóm lực rồi mới quyết định monolith hay microservices.

## 2. Solution: cấu trúc microservices

```mermaid
flowchart TB
    C["Client"] --> GW["API Gateway<br/>(cổng vào)"]
    GW --> S1["Service A<br/>(subdomain 1)"]
    GW --> S2["Service B<br/>(subdomain 2, 3)"]
    GW --> S3["Service C<br/>(subdomain 4)"]
    S1 --> D1[("DB của A")]
    S2 --> D2[("DB của B")]
    S3 --> D3[("DB của C")]
    S1 -. "gọi / event" .-> S2
    S2 -. "gọi / event" .-> S3
    T1(["Team 1"]) -.-> S1
    T2(["Team 2"]) -.-> S2
    T3(["Team 3"]) -.-> S3
```

Ý chính: mỗi service có database riêng, do một team sở hữu, deploy độc lập (thường có repo và pipeline riêng).

## 3. Examples: ứng dụng e-commerce

```mermaid
flowchart TB
    UI["StoreFrontUI"] --> GW["API Gateway"]
    GW --> O["Order Service"]
    O --> CR["Credit Service<br/>(kiểm tra tín dụng)"]
    O --> INV["Inventory Service<br/>(tồn kho)"]
    O --> SH["Shipping Service<br/>(giao hàng)"]
    O --> DO[("Order DB")]
    CR --> DC[("Credit DB")]
    INV --> DI[("Inventory DB")]
    SH --> DS[("Shipping DB")]
```

Bài chỉ nêu `StoreFrontUI` và các service kiểm tra tín dụng, tồn kho, giao hàng. Service `Order` và cách nối các service là phần mình thêm cho dễ hình dung.

## 4. Issues: operation phân tán và service collaboration pattern

Vấn đề: mỗi service một database nên không có một transaction ACID bao trùm nhiều service.

```mermaid
flowchart TB
    P["Operation phân tán<br/>(đi qua nhiều service,<br/>mỗi service một DB)"]
    P --> CMD["Command<br/>(ghi dữ liệu)"]
    P --> QRY["Query<br/>(đọc dữ liệu)"]
    CMD --> SAGA["Saga<br/>chuỗi local transaction"]
    CMD --> REP["Command-side replica<br/>sao chép dữ liệu chỉ đọc<br/>sang service xử lý command"]
    QRY --> API["API composition<br/>chuỗi local query"]
    QRY --> CQRS["CQRS<br/>chuỗi local query"]
    SAGA -.-> MSG["Async messaging"]
    REP -.-> MSG
    CQRS -.-> MSG
    MSG --> OB["Transaction Outbox<br/>(cập nhật entity và gửi message<br/>một cách nguyên tử)"]
```

Ý chính: biến operation phân tán thành chuỗi local transaction. Saga, Command-side replica và CQRS dùng async messaging, nên thường cần Transaction Outbox.

## 5. Benefits và Drawbacks

```mermaid
flowchart LR
    MS(("Microservices"))
    MS --> B["Benefits"]
    MS --> D["Drawbacks (có thể xảy ra)"]
    B --> B1["Service đơn giản"]
    B --> B2["Team tự chủ"]
    B --> B3["Pipeline deploy nhanh"]
    B --> B4["Nhiều tech stack"]
    B --> B5["Tách theo đặc tính<br/>scale, availability, bảo mật"]
    D --> D1["Operation phân tán<br/>phức tạp, khó gỡ lỗi"]
    D --> D2["Operation phân tán<br/>kém hiệu quả"]
    D --> D3["Eventual consistency<br/>thay vì ACID"]
    D --> D4["Runtime coupling chặt<br/>giảm availability"]
    D --> D5["Design time coupling chặt<br/>sửa đồng loạt"]
```
