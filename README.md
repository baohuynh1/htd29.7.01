# HRM Security Demo — Bảo vệ API bằng Spring Security (Basic Auth mặc định)

## Cấu trúc

```
hrm-security-demo/
├── pom.xml                    # co spring-boot-starter-security
└── src/main/java/com/hrm/api/
    ├── HrmSecurityDemoApplication.java
    ├── model/Employee.java
    └── controller/EmployeeController.java   # GET /api/v1/employees
```

## Chạy thử

```bash
mvn spring-boot:run
```

Ngay khi khởi động, tìm dòng như sau trong Console (thường xuất hiện gần cuối, sau dòng `Tomcat started`):

```
Using generated security password: 3f9c1a2b-xxxx-xxxx-xxxx-xxxxxxxxxxxx

This generated password is for development use only. Your security configuration must be updated before running your application in production.
```

**Copy chuỗi UUID đó lại** — đây chính là mật khẩu (khác nhau mỗi lần restart app).

## Bước 1 — Gọi thử KHÔNG xác thực (kỳ vọng lỗi 401)

```bash
curl -i http://localhost:8080/api/v1/employees
```

Kết quả mong đợi: `HTTP/1.1 401` — vì `spring-boot-starter-security` mặc định **khóa TẤT CẢ endpoint**, bắt buộc xác thực trước khi truy cập bất kỳ API nào.

## Bước 2 — Gọi lại KÈM Basic Auth

### Cách 1: Postman
1. Method `GET`, URL `http://localhost:8080/api/v1/employees`
2. Tab **Authorization** → Type: **Basic Auth**
3. Username: `user`
4. Password: dán chuỗi UUID vừa copy ở Console
5. Send → kỳ vọng `200 OK` + danh sách 3 nhân viên

### Cách 2: curl
```bash
curl -u user:3f9c1a2b-xxxx-xxxx-xxxx-xxxxxxxxxxxx http://localhost:8080/api/v1/employees
```
(thay chuỗi UUID bằng password thật bạn vừa copy)

### Cách 3: PowerShell
```powershell
$cred = Get-Credential   # nhap username=user, password=UUID khi duoc hoi
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/employees" -Credential $cred
```

## Vì sao chỉ cần thêm 1 dependency mà API đã tự khóa?

Đây là cơ chế **auto-configuration** đặc trưng của Spring Boot: hễ `spring-boot-starter-security` có mặt trong classpath (dù bạn **chưa viết 1 dòng cấu hình Security nào**), Spring Boot tự động:

1. Đăng ký 1 filter chain mặc định, yêu cầu xác thực cho **mọi request**
2. Tạo sẵn 1 user tên `user` trong bộ nhớ (in-memory)
3. Sinh ngẫu nhiên 1 password (UUID) cho user đó, in ra Console **mỗi lần khởi động lại** (không lưu, không cố định)

Đây là hành vi mặc định dành cho **giai đoạn phát triển/demo** — ở dự án thực tế, bạn sẽ viết một class `SecurityConfig` để cấu hình cụ thể: user nào, quyền gì, endpoint nào public/cần đăng nhập, dùng JWT hay Basic Auth, v.v. Bài tập tiếp theo trong khóa học rất có thể sẽ yêu cầu đúng việc này.
