# Bài 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng

## Prompt tối ưu (5 thành phần)

```
[Vai trò]
Hãy đóng vai một Senior Business Analyst chuyên viết tài liệu SRS 
cho các hệ thống thương mại điện tử có yêu cầu bảo mật cao.

[Mục tiêu]
Viết tài liệu Functional Requirements (Đặc tả yêu cầu chức năng) 
cho module Authentication (Đăng nhập) của dự án Shop AI.

[Ngữ cảnh]
- Hệ thống Shop AI là nền tảng thương mại điện tử.
- Module Authentication sử dụng chuẩn bảo mật JWT (JSON Web Token) 
  để xác thực và RBAC (Role-Based Access Control) để phân quyền.
- Các role trong hệ thống: CUSTOMER, SELLER, ADMIN.
- Luồng đăng nhập: Người dùng nhập email + password → Server xác thực 
  → Sinh JWT (Access Token + Refresh Token) → Trả về cho client.

[Ràng buộc]
Tài liệu PHẢI đặc tả chi tiết cách hệ thống xử lý 3 trường hợp 
ngoại lệ bắt buộc sau:

1. Người dùng nhập sai mật khẩu quá 5 lần liên tiếp:
   - Hệ thống phải khóa tạm thời tài khoản trong bao lâu?
   - Cơ chế thông báo cho người dùng như thế nào?
   - Cách mở khóa (tự động sau thời gian hay cần admin can thiệp)?

2. Token JWT hết hạn (expired) trong lúc phiên làm việc đang diễn ra:
   - Hệ thống xử lý như thế nào khi Access Token expired?
   - Cơ chế Refresh Token hoạt động ra sao?
   - Response trả về cho client khi token expired?

3. Tài khoản ở trạng thái INACTIVE nhưng cố tình đăng nhập:
   - Hệ thống phản hồi thông báo gì cho người dùng?
   - Có ghi log hành vi đăng nhập bất thường không?
   - Cách kích hoạt lại tài khoản?

Mỗi trường hợp phải có: Điều kiện kích hoạt (Trigger), 
Hành vi hệ thống (System Behavior), Response trả về (HTTP Status + JSON body).

[Định dạng]
Trình bày theo cấu trúc SRS chuẩn:
- FR-ID (mã yêu cầu): FR-AUTH-001, FR-AUTH-002...
- Tên chức năng
- Mô tả
- Pre-conditions (Tiền điều kiện)
- Main Flow (Luồng chính)
- Alternative/Exception Flows (Luồng ngoại lệ)
- Post-conditions (Hậu điều kiện)
Viết bằng tiếng Việt.
```

## Tài liệu Functional Requirements do AI sinh ra

```
=====================================================
FUNCTIONAL REQUIREMENTS - MODULE AUTHENTICATION
Dự án: Shop AI
Phiên bản: 1.0
=====================================================

------------------------------------------------------
FR-AUTH-001: Đăng nhập bằng Email và Password
------------------------------------------------------

Mô tả: Cho phép người dùng đăng nhập vào hệ thống bằng email và 
mật khẩu đã đăng ký.

Pre-conditions:
- Người dùng đã có tài khoản trong hệ thống.
- Tài khoản ở trạng thái ACTIVE.

Main Flow:
1. Người dùng gửi request POST /api/v1/auth/login với body:
   {"email": "user@example.com", "password": "***"}
2. Server kiểm tra email tồn tại trong database.
3. Server kiểm tra trạng thái tài khoản (phải là ACTIVE).
4. Server so khớp mật khẩu đã mã hóa (BCrypt).
5. Server sinh Access Token (JWT, TTL: 15 phút) và 
   Refresh Token (TTL: 7 ngày).
6. Server reset bộ đếm đăng nhập sai về 0.
7. Server trả về HTTP 200 kèm JSON:
   {
     "accessToken": "eyJhbG...",
     "refreshToken": "dGhpcyBp...",
     "tokenType": "Bearer",
     "expiresIn": 900,
     "role": "CUSTOMER"
   }

Post-conditions:
- Người dùng nhận được cặp token hợp lệ.
- Bộ đếm đăng nhập sai được reset.

------------------------------------------------------
FR-AUTH-002: Xử lý nhập sai mật khẩu quá 5 lần
------------------------------------------------------

Mô tả: Khi người dùng nhập sai mật khẩu quá 5 lần liên tiếp, 
hệ thống tự động khóa tạm thời tài khoản để chống brute-force.

Trigger: Số lần nhập sai mật khẩu liên tiếp >= 5.

Hành vi hệ thống:
1. Mỗi lần nhập sai, server tăng bộ đếm failedLoginAttempts 
   trong database lên 1.
2. Khi failedLoginAttempts đạt 5:
   - Server đặt trạng thái tài khoản thành LOCKED.
   - Server ghi nhận thời điểm khóa: lockedUntil = now() + 30 phút.
   - Server gửi email thông báo cho người dùng: "Tài khoản của bạn 
     đã bị khóa tạm thời do nhập sai mật khẩu quá 5 lần."
3. Trong 30 phút khóa, mọi request đăng nhập với email này 
   đều bị từ chối ngay lập tức (không kiểm tra mật khẩu).
4. Sau 30 phút, hệ thống tự động mở khóa: đặt lại ACTIVE, 
   reset failedLoginAttempts = 0.

Response khi bị khóa:
- HTTP 423 Locked
- Body: {"error": "ACCOUNT_LOCKED", 
         "message": "Tài khoản bị khóa tạm thời. Vui lòng thử lại sau 30 phút.",
         "lockedUntil": "2026-07-01T13:30:00"}

Post-conditions:
- Tài khoản bị khóa 30 phút.
- Email cảnh báo được gửi đến người dùng.

------------------------------------------------------
FR-AUTH-003: Xử lý Token JWT hết hạn (Expired)
------------------------------------------------------

Mô tả: Khi Access Token hết hạn trong lúc phiên làm việc đang 
diễn ra, hệ thống cho phép client sử dụng Refresh Token để 
lấy Access Token mới mà không cần đăng nhập lại.

Trigger: Client gửi request với Access Token đã expired.

Hành vi hệ thống:
1. JWT Filter phát hiện Access Token expired → trả HTTP 401 với body:
   {"error": "TOKEN_EXPIRED", 
    "message": "Access token đã hết hạn. Vui lòng sử dụng refresh token."}
2. Client gửi POST /api/v1/auth/refresh với body:
   {"refreshToken": "dGhpcyBp..."}
3. Server kiểm tra Refresh Token:
   - Hợp lệ và chưa expired → sinh Access Token mới, trả HTTP 200.
   - Không hợp lệ hoặc expired → trả HTTP 401:
     {"error": "REFRESH_TOKEN_INVALID", 
      "message": "Phiên đăng nhập đã hết hạn. Vui lòng đăng nhập lại."}
4. Refresh Token chỉ được sử dụng 1 lần (Token Rotation):
   Sau khi dùng, server hủy Refresh Token cũ và sinh token mới.

Post-conditions:
- Client nhận Access Token mới nếu Refresh Token hợp lệ.
- Client bị buộc đăng nhập lại nếu Refresh Token cũng expired.

------------------------------------------------------
FR-AUTH-004: Xử lý tài khoản INACTIVE cố tình đăng nhập
------------------------------------------------------

Mô tả: Khi tài khoản ở trạng thái INACTIVE (bị vô hiệu hóa bởi 
admin hoặc chưa xác thực email) mà cố tình đăng nhập, hệ thống 
từ chối và ghi log cảnh báo.

Trigger: Người dùng gửi request đăng nhập với tài khoản có 
status = INACTIVE.

Hành vi hệ thống:
1. Server tìm thấy tài khoản theo email trong database.
2. Server kiểm tra trường status = INACTIVE.
3. Server từ chối đăng nhập NGAY LẬP TỨC (không kiểm tra mật khẩu 
   để tránh rò rỉ thông tin tài khoản có tồn tại hay không).
4. Server ghi log cảnh báo cấp WARN:
   "[SECURITY] Inactive account login attempt: email={}, IP={}, timestamp={}"
5. Nếu phát hiện >= 3 lần đăng nhập liên tiếp từ tài khoản INACTIVE 
   trong 10 phút, server gửi cảnh báo đến Admin qua email.

Response:
- HTTP 403 Forbidden
- Body: {"error": "ACCOUNT_INACTIVE", 
         "message": "Tài khoản chưa được kích hoạt. Vui lòng liên hệ hỗ trợ.",
         "supportEmail": "support@shopai.vn"}

Cách kích hoạt lại:
- Nếu chưa xác thực email: Gửi lại email xác thực qua 
  POST /api/v1/auth/resend-verification.
- Nếu bị admin vô hiệu hóa: Liên hệ admin để kích hoạt lại 
  qua trang quản trị.

Post-conditions:
- Đăng nhập bị từ chối.
- Log bảo mật được ghi nhận.
- Admin được cảnh báo nếu có hành vi bất thường lặp lại.

------------------------------------------------------
FR-AUTH-005: Phân quyền RBAC sau đăng nhập
------------------------------------------------------

Mô tả: Sau khi đăng nhập thành công, hệ thống phân quyền truy cập 
dựa trên Role của người dùng.

Bảng phân quyền:
| Endpoint               | CUSTOMER | SELLER | ADMIN |
|-------------------------|----------|--------|-------|
| GET /api/v1/products    | ✅       | ✅     | ✅    |
| POST /api/v1/orders     | ✅       | ❌     | ✅    |
| POST /api/v1/products   | ❌       | ✅     | ✅    |
| GET /api/v1/admin/users | ❌       | ❌     | ✅    |

Khi truy cập endpoint không có quyền:
- HTTP 403 Forbidden
- Body: {"error": "ACCESS_DENIED", 
         "message": "Bạn không có quyền truy cập tài nguyên này."}
```
