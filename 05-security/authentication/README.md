# Authentication - Key pair (Q&A)

- **Domain:** Security
- **Week:** Week 8

## Mục lục
- [Reference](#reference)
- [Key concepts](#key-concepts)
  - [1. User access](#1-user-access)
  - [2. API authentication](#2-api-authentication)
  - [3. API authorisation](#3-api-authorisation)
  - [4. OpenID Connect and OAuth2.0](#4-openid-connect-and-oauth20)
- [Q&A](#qa)
- [Hands-on](#hands-on)
- [Done](#done)
- [Slide](#slide)

## Reference
- [Securing HTTP-based APIs | 2. API authentication and authorisation | NCSC](https://www.ncsc.gov.uk/collection/securing-http-based-apis/2-api-authentication-and-authorisation)

## Key concepts
- **Authentication** = xác minh *ai* đang gọi API. **Authorisation** = xác định họ *được làm gì*. Hai thứ hay đi chung (token từ identity provider vừa xác thực user vừa mang claims về quyền).

### 1. User access
- App gọi API thay mặt user thì không dùng thẳng credential của user.
- User đăng nhập qua identity provider → nhận credential tạm thời (token/cookie) để app gọi API.

### 2. API authentication
- **Secure generation and exchange:** tạo credential trong môi trường an toàn, tốt nhất không export, nhất là credential dạng public key cryptography (cặp khóa, đặc biệt là private key; public key thì phát công khai được). Nếu phải export (thường là symmetric key) thì truyền an toàn, tự động hóa, ít người chạm. Không hard-code credential vào source/repo (commit rồi rất khó xóa sạch, attacker quét repo public).
- **Secure credential storage:** dùng secrets manager (HSM, cloud KMS) hoặc phần cứng chống giả mạo (USB token, TPM). Tránh "secrets sprawl" (secret rải khắp nơi, khó audit). Lưu bằng phần mềm chỉ chấp nhận cho credential sống ngắn hoặc app giá trị thấp.
  - HSM = thiết bị phần cứng giữ khóa; cloud KMS = dịch vụ cloud giữ khóa. Private key sinh bên trong và không rời khỏi đó, app chỉ gọi API "ký giúp tôi". Chi tiết: [hsm_kms.md](hsm_kms.md).
- **Credential lifetime:** đặt thời hạn ngắn nhất phù hợp; tự động rotate/renew khi hết hạn. Credential không lưu an toàn được hoặc không chống replay thì phải làm cho sống ngắn. Tránh long-term access key.
- **Replay-resistant credentials:** ưu tiên credential dựa trên public key (certificate, signed JWT); theo dõi việc dùng credential và cảnh báo khi bất thường.
- **Avoid weak authentication methods:** không dùng HTTP Basic auth (Base64 gửi mỗi request) và API key (bearer token dùng chung trong header). Dễ lộ, thường quyền rộng, không hết hạn. Thay bằng signed JWT hoặc certificate.

### 3. API authorisation
- Trừ API public hoàn toàn, bắt buộc có authorisation framework. Ba nguyên tắc:
  1. **Least privilege:** chỉ cấp quyền tối thiểu cần thiết.
  2. **Deny by default:** chỉ cho phép entity được cấp quyền rõ ràng.
  3. **Validate permissions on every request.**
- Rủi ro chính: key/token chung quyền rộng trên nhiều endpoint.

### 4. OpenID Connect and OAuth2.0
- **OAuth 2.0:** framework *authorisation* để bên thứ ba truy cập resource thay mặt user mà không lộ credential; bản thân nó **không** xác thực danh tính.
- **OpenID Connect (OIDC):** lớp identity trên OAuth 2.0; xác thực user, trả identity claims qua JWT (ID token), cho phép SSO.
- Cơ chế chống đánh cắp/replay token (theo OAuth 2.0 BCP): certificate-bound tokens ([RFC 8705](https://datatracker.ietf.org/doc/html/rfc8705)), DPoP ([RFC 9449](https://datatracker.ietf.org/doc/html/rfc9449)), OAuth 2.0 Best Current Practice ([RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700)).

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
