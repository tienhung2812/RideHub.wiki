### Đăng nhập 

POST http://ride-hub.herokuapp.com/api/login

Gửi JSON
trong body của request

{
	"username":"john",
	"password": ~"123456"~ "hashvalue"
}

### Đăng kí
POST https://ride-hub.herokuapp.com/api/signup
Gửi JSON
trong body của request

{
	"username":"john",
	"password": ~"123456"~ "hashvalue"
}

### Logout
POST http://ride-hub.herokuapp.com/api/logout
chỉ cần gửi post request

### Restricted Entry
Phải đăng nhập mới vào đc
GET http://ride-hub.herokuapp.com/api/authrequired