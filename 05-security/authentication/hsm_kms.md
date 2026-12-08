# HSM và KMS

Note chi tiết cho mục [Secure credential storage](README.md#2-api-authentication) trong `README.md`.

## Là gì
Cả hai là nơi **giữ khóa và thực hiện thao tác mật mã thay ứng dụng**, để khóa (đặc biệt là private key) không bị lấy ra ngoài.

- **HSM (Hardware Security Module):** thiết bị phần cứng chuyên dụng, chống giả mạo. Khóa được sinh và lưu bên trong, không có lệnh nào đọc private key ra. Đưa dữ liệu vào, HSM ký rồi trả chữ ký. Hay dùng ở ngân hàng, thanh toán thẻ, CA.
- **Cloud KMS (Key Management Service):** dịch vụ trên cloud quản lý khóa (AWS KMS, Google Cloud KMS, Azure Key Vault), phía sau thường chạy trên HSM. Dùng qua API, không cần mua thiết bị.

## Dùng với JWT
```
App  --"ký giúp tôi header.payload"-->  KMS
KMS  (ký bằng private key bên trong)
App  <--------- signature -------------  KMS
```
- App không bao giờ cầm private key, chỉ gọi API ký.
- Server bị hack thì kẻ tấn công không mang được private key đi. Mỗi lần ký có log và bị kiểm soát bằng phân quyền (IAM), thu hồi quyền được ngay.
- Public key được xuất ra để các nơi khác verify.

## So sánh với lưu khóa trong file
| | File `private.pem` / `.env` | HSM / KMS |
|---|---|---|
| Khóa nằm đâu | Trong file, ai đọc được file là có khóa | Bên trong HSM, không đọc ra được |
| Lộ khi bị hack server | Có | Khó hơn nhiều |
| Log ai ký gì, lúc nào | Không | Có |
| Chi phí | Miễn phí | Tốn tiền (HSM thật khá đắt, KMS tính theo lượt gọi) |

## Liên hệ project english-center-system-clean
Project hiện dùng HS256 với `JWT_SECRET` do người gõ, đọc từ env var, và có giá trị mặc định hard-code ở `backend/src/main/resources/application.yml:51`. Chưa dùng HSM/KMS và chưa sinh khóa trong môi trường an toàn. Mức tối thiểu hợp lý cho project một backend: bỏ giá trị mặc định, dùng secret dài ngẫu nhiên, đọc từ secrets manager. HSM/KMS là mức cao hơn theo hướng README nêu.
