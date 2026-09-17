## Kiểm tra chức năng **Đăng ký/ Đăng nhập**

### **1. Kiểm thử API bằng *Invoke-RestMethod***

Mục đích: gửi thẳng request tới backend, bỏ qua giao diện web, để xác định lỗi (*nếu có*) nằm ở frontend hay backend.

- KIỂM TRA ĐĂNG KÝ:

  - Tạo 1 tài khoản trước:
    ```
     $body = @{ username = "cli_user"; email = "cli_user@example.com"; password = "123456" } | ConvertTo-Json
     Invoke-RestMethod -Uri "http://localhost/api/auth/register" -Method POST -ContentType "application/json" -Body $body
    ```

  - Kết quả mong đợi:
    ```
       token                                          user
       -----                                          ----
       eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...        @{id=1; username=cli_user; email=cli_user@example.com; rating=1200}
    ```

- KIỂM TRA ĐĂNG NHẬP:
   ```
    $body = @{ email = "cli_user@example.com"; password = "123456" } | ConvertTo-Json
    Invoke-RestMethod -Uri "http://localhost/api/auth/login" -Method POST -ContentType "application/json" -Body $body
   ```
 -> Kết quả mong đợi hiện ra table 

- CÁC LỖI THƯỜNG GẶP:
---
| Kết quả | Ý nghĩa | Cách xử lý |
|---|---|---|
| `The remote server returned an error: (400)` | Dữ liệu gửi lên sai định dạng, hoặc thiếu trường bắt buộc | Kiểm tra lại `$body` có đủ username/email/password |
| `The remote server returned an error: (401)` | Sai email hoặc password khi đăng nhập | Kiểm tra lại thông tin đăng nhập |
| `Email already exists` (trong nội dung lỗi) | Bình thường — email đã được đăng ký trước đó | Đổi email khác trong `$body` rồi thử lại |
| `Unable to connect to the remote server` | Docker chưa chạy hoặc api-gateway chưa lên | Kiểm tra `docker compose ps`, xem Mục 3 |
| Treo mãi không phản hồi | Backend có thể bị crash | Xem log: `docker compose logs -f auth-service` |
---

### **2. Kiểm tra dữ liệu đã được lưu vào MySQL hay chưa**

Mục đích: xác nhận user vừa đăng ký đã được lưu vào database.

**B1**: Vào MySQL bên trong container
```powershell
docker exec -it chess-viet-mysql-1 mysql -u chess_user -pchess_password chess_auth
```
+ Nếu đúng, dấu nhắc lệnh sẽ đổi thành:
```powershell
mysql>
```

***B2**:: Truy vấn bảng user
```mysql
SELECT id, username, email, rating FROM users;
```

+ Sẽ hiện ra thông tin user:
```
+----+----------+---------------------------+--------+
| id | username | email                     | rating |
+----+----------+---------------------------+--------+
|  1 | cli_user | cli_user@example.com      |   1200 |
+----+----------+---------------------------+--------+
```

**B3**: Kiểm tra password đã được mã hoá chưa
```mysql
SELECT username, password_hash FROM users;
```

Thoát khỏi mysql: `exit` 

### **3. Debug nếu có lỗi**

+ Xem log riêng của 1 service

```powershell
docker compose logs -f auth-service
```

Thay `auth-service` bằng tên service khác (`frontend`, `api-gateway`, `mysql`...) tuỳ vào chỗ nghi ngờ lỗi. Nhấn `Ctrl+C` để thoát xem log.

+ Debug phía frontend (trình duyệt)

- Mở DevTools: phím `F12`
- Tab **Console**: xem lỗi JavaScript
- Tab **Network**: bấm vào request `register`/`login` → xem tab **Response** để đọc lỗi backend trả về

+ Làm sạch và chạy lại từ đầu

Dùng khi nghi ngờ dữ liệu/cache bị hỏng. **Cảnh báo: lệnh `down -v` sẽ xoá toàn bộ dữ liệu MySQL cũ.**

```powershell
docker compose down -v
docker compose up --build
```
