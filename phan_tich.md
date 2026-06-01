Phần 1. Phân tích logic
1. Vai trò của UserDetailsService

UserDetailsService là thành phần chịu trách nhiệm lấy thông tin người dùng từ Database khi đăng nhập.

Phương thức bắt buộc:

loadUserByUsername(String username)

Chức năng:

Tìm người dùng theo username.
Lấy mật khẩu đã mã hóa từ Database.
Lấy danh sách role của người dùng.
Trả về đối tượng UserDetails cho Spring Security.
2. Vai trò của PasswordEncoder

PasswordEncoder dùng để:

Mã hóa mật khẩu khi đăng ký tài khoản.
So sánh mật khẩu đăng nhập với mật khẩu đã lưu trong Database.

Ví dụ:

password123
↓
BCryptPasswordEncoder
↓
$2a$10$Xyz...

Khi đăng nhập:

passwordEncoder.matches(rawPassword, encodedPassword);
3. Tại sao không được lưu mật khẩu dạng Plain Text?

Ví dụ:

username: admin
password: 123456

Nếu Database bị lộ:

Hacker đọc được toàn bộ mật khẩu.
Có thể đăng nhập trực tiếp vào hệ thống.
Người dùng thường dùng lại mật khẩu cho nhiều dịch vụ khác.

Vì vậy lưu mật khẩu dạng Plain Text là cực kỳ nguy hiểm.

4. Tại sao không nên dùng NoOpPasswordEncoder?

NoOpPasswordEncoder không thực hiện mã hóa:

password123
↓
password123

Mật khẩu được lưu nguyên bản trong Database nên không đảm bảo an toàn.

5. Tại sao nên dùng BCryptPasswordEncoder?

Ưu điểm:

Tự động sinh Salt.
Chống Brute Force tốt.
Cùng một mật khẩu nhưng mỗi lần mã hóa ra kết quả khác nhau.
Được Spring Security khuyến nghị sử dụng.

Ví dụ:

password123

↓ Lần 1

$2a$10$Abc...

↓ Lần 2

$2a$10$Xyz...

Hai giá trị khác nhau nhưng đều xác thực được.

Phần 2. Kiến trúc giải pháp
Sơ đồ luồng xác thực
Client Login
(username/password)
|
v
Spring Security
|
v
AuthenticationManager
|
v
CustomUserDetailsService
|
v
UserRepository
|
v
Database Users
(username, password, roles)
|
v
UserDetails
|
v
BCryptPasswordEncoder
|
+---- Mật khẩu đúng ----> Authentication Success
|
+---- Mật khẩu sai -----> Authentication Failed
Giải thích luồng

Bước 1:
Người dùng gửi username và password.

Bước 2:
Spring Security chuyển yêu cầu cho AuthenticationManager.

Bước 3:
AuthenticationManager gọi CustomUserDetailsService.

Bước 4:
CustomUserDetailsService truy vấn UserRepository.

Bước 5:
UserRepository lấy thông tin người dùng từ Database.

Bước 6:
Trả về UserDetails gồm:

Username
Password đã mã hóa
Roles

Bước 7:
BCryptPasswordEncoder so sánh mật khẩu nhập vào với mật khẩu trong Database.

Bước 8:
Nếu khớp → Đăng nhập thành công.

Nếu không khớp → Đăng nhập thất bại.