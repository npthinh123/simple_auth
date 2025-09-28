## 1. Test Basic Auth (basic_auth.js)
Server chạy ở: http://localhost:3000

### Các trường hợp test:

#### a. Truy cập public
- GET http://localhost:3000/
![=> Luôn trả về 200 OK](img/img1.png)
=> Luôn trả về 200 OK
- GET http://localhost:3000/public
![=> Luôn trả về 200 OK](img/img2.png)

#### b. Truy cập route bảo vệ (secure)
- GET http://localhost:3000/secure
##### i. Không gửi Authorization header
![=> Trả về 401 Authentication required.](img/img3.png)

##### ii. Gửi Authorization header sai định dạng
Ví dụ: "Authorization: Bearer ..."
![=> Trả về 401 Authentication required.](img/img4.png)

##### iii. Gửi Authorization header đúng định dạng nhưng sai username hoặc password
Ví dụ: "Authorization: Basic YWRtaW46d3JvbmdwYXNz" (admin:wrongpass)
![=> Trả về 403 Access denied.](img/img5.png)

##### iv. Gửi Authorization header đúng định dạng, đúng username/password
Ví dụ: "Authorization: Basic YWRtaW46MTIzNDU=" (admin:12345)
![=> Trả về 200 và thông báo truy cập thành công.](img/img6.png)

## 2. Test Cookie Auth (cookie_auth.js)
Server chạy ở: http://localhost:3001

### Các trường hợp test:

#### a. Đăng nhập
- POST http://localhost:3001/login
- Body (JSON): { "username": "admin", "password": "12345" }
![=> Nếu đúng trả về "Logged in!" và nhận cookie "auth_cookie_token"](img/img7.png)(img/img7.1.png)

![=> Nếu sai trả về 401 Invalid credentials](img/img8.png)

#### b. Truy cập profile
- GET http://localhost:3001/profile
- Gửi kèm cookie "auth_cookie_token" vừa nhận khi đăng nhập
![=> Nếu cookie hợp lệ: trả về thông tin user](img/img9.png)(img/img9.1.png)

![=> Nếu không có cookie hoặc cookie sai/hết hạn: trả về 401](img/img10.png)

#### c. Logout
- POST http://localhost:3001/logout
- Gửi kèm cookie "auth_cookie_token"
![=> Cookie bị xoá, trả về "Logged out."](img/img11.png)(img/img11.2.png)

---

