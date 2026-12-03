# Authorization - Key pair (Q&A)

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
- **Authorisation** = xác định entity đã xác thực *được làm gì* với resource nào. **Authentication** = xác minh *ai* đang gọi (xem [authentication/README.md](../authentication/README.md)). Hai thứ hay đi chung: token từ identity provider vừa xác thực user vừa mang claims về quyền.

### 1. User access
- App gọi API thay mặt user thì dùng token/cookie tạm thời từ identity provider, không dùng thẳng credential của user.
- Token này có thể mang claims (role, scope) để API quyết định quyền của user.

### 2. API authentication
- Là điều kiện đi trước: phải biết *ai* rồi mới quyết định *được làm gì*. Chi tiết (lưu trữ, lifetime, chống replay, tránh Basic auth/API key) xem [authentication/README.md](../authentication/README.md).
- Liên quan tới authorisation: API key/token dùng chung với quyền rộng trên nhiều endpoint là nguồn rò rỉ và lạm dụng quyền phổ biến.

### 3. API authorisation
- Governs truy cập resource dựa trên danh tính và quyền của người gọi. Trừ API public hoàn toàn, bắt buộc có authorisation framework.
- Ba nguyên tắc:
  1. **Enforce least privilege:** chỉ cấp quyền tối thiểu cần cho tác vụ.
  2. **Deny by default:** mặc định từ chối, chỉ cho phép entity được cấp quyền rõ ràng.
  3. **Validate permissions on every request:** kiểm tra quyền ở mỗi request, không tin kết quả lần trước.
- Rủi ro chính: quyền quá rộng làm tăng nguy cơ lộ/lạm dụng, thường do key/token chung có scope rộng trên nhiều endpoint.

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
