# Bài 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng

## Prompt tối ưu

```text
Bạn hãy đóng vai trò là một Senior Business Analyst (BA) và System Analyst có nhiều kinh nghiệm trong việc phân tích nghiệp vụ và xây dựng tài liệu Software Requirement Specification (SRS).

Mục tiêu của bạn là viết tài liệu Functional Requirements (FR) cho chức năng Đăng nhập (Authentication Module) của dự án Shop AI.

Ngữ cảnh:
- Hệ thống sử dụng Spring Boot.
- Cơ chế xác thực bằng JWT (JSON Web Token).
- Phân quyền theo mô hình RBAC (Role-Based Access Control).
- Người dùng sau khi đăng nhập thành công sẽ nhận Access Token để truy cập các API được phân quyền.

Ràng buộc:
- Mô tả đầy đủ luồng đăng nhập thành công.
- Đặc tả rõ các điều kiện tiền đề (Pre-condition) và kết quả sau khi thực hiện (Post-condition).
- Bắt buộc mô tả cách hệ thống xử lý các trường hợp ngoại lệ sau:
  1. Người dùng nhập sai mật khẩu quá 5 lần liên tiếp.
  2. Token JWT hết hạn (Expired Token) trong khi phiên làm việc đang diễn ra.
  3. Người dùng có tài khoản ở trạng thái Inactive nhưng vẫn cố đăng nhập.
- Không bỏ sót các thông báo lỗi và mã lỗi phù hợp.
- Nội dung phải theo chuẩn SRS và có thể sử dụng trực tiếp cho nhóm phát triển phần mềm.

Định dạng đầu ra:
Trình bày bằng Markdown gồm các mục:
1. Functional Requirement ID
2. Feature Name
3. Description
4. Actors
5. Preconditions
6. Main Flow
7. Alternative Flow
8. Exception Flow
9. Postconditions
10. Business Rules
```

---

# Functional Requirements do AI sinh ra

```text
# Functional Requirement

## FR-001 - User Authentication

### Feature Name
Đăng nhập hệ thống Shop AI

### Description
Chức năng cho phép người dùng xác thực danh tính bằng tài khoản và mật khẩu. Sau khi đăng nhập thành công, hệ thống sinh JWT Access Token để người dùng truy cập các chức năng theo quyền RBAC.

---

### Actors

- Customer
- Administrator
- Staff

---

### Preconditions

- Người dùng đã được tạo tài khoản.
- Tài khoản tồn tại trong hệ thống.
- Máy chủ Authentication hoạt động bình thường.

---

### Main Flow

1. Người dùng nhập Email và Password.
2. Hệ thống kiểm tra định dạng dữ liệu.
3. Hệ thống tìm kiếm tài khoản theo Email.
4. Kiểm tra trạng thái tài khoản.
5. Kiểm tra mật khẩu.
6. Nếu hợp lệ:
   - Sinh JWT Access Token.
   - Nạp thông tin Role của người dùng.
   - Trả về Access Token và thông tin tài khoản.
7. Người dùng sử dụng JWT để truy cập các API được phân quyền.

---

### Alternative Flow

- Nếu Email không tồn tại:
  - Trả về HTTP 401 Unauthorized.
  - Thông báo: "Email hoặc mật khẩu không chính xác."

- Nếu mật khẩu sai:
  - Tăng bộ đếm số lần đăng nhập thất bại.
  - Trả về HTTP 401 Unauthorized.

---

### Exception Flow

#### Trường hợp 1: Sai mật khẩu quá 5 lần

- Sau 5 lần đăng nhập thất bại liên tiếp:
  - Khóa tài khoản tạm thời.
  - Trả về HTTP 423 Locked hoặc mã lỗi phù hợp.
  - Thông báo:
    "Tài khoản đã bị khóa do đăng nhập sai quá nhiều lần."

---

#### Trường hợp 2: JWT Token hết hạn

- Khi người dùng gửi Access Token đã hết hạn:
  - Hệ thống từ chối yêu cầu.
  - Trả về HTTP 401 Unauthorized.
  - Thông báo:
    "Token đã hết hạn. Vui lòng đăng nhập lại."

---

#### Trường hợp 3: Tài khoản Inactive

- Nếu trạng thái tài khoản là Inactive:
  - Không cho phép đăng nhập.
  - Không sinh JWT.
  - Trả về HTTP 403 Forbidden.
  - Thông báo:
    "Tài khoản đã bị khóa hoặc chưa được kích hoạt."

---

### Postconditions

- Đăng nhập thành công:
  - JWT được tạo.
  - Người dùng được xác thực.
  - Quyền RBAC được áp dụng.

- Đăng nhập thất bại:
  - Không sinh JWT.
  - Ghi log phục vụ kiểm toán.
  - Tăng bộ đếm đăng nhập thất bại nếu cần.

---

### Business Rules

- JWT phải có thời gian hết hạn.
- Chỉ người dùng Active mới được phép đăng nhập.
- Người dùng bị khóa không thể tạo JWT.
- RBAC quyết định quyền truy cập tài nguyên.
- Sau 5 lần nhập sai mật khẩu liên tiếp phải khóa tài khoản để bảo vệ hệ thống.
```