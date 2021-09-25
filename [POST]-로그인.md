### URL

|METHOD|URL|...|
|---|---|---|
|POST|/api/login|로그인|

### Request Header

```json
{
    "Content-Type": "application/json"
}
```

### Request Body

```json
{
    "email": "oing@oing.com",
    "password" : "!Oinging123"
}
```

### Response Success

```json
{
  "status": 200,
  "message": "LOGIN_SUCCESS",
  "data": {
    "nickname": "22",
    "role": "ROLE_USER",
    "token": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ3cmpzQG5hdmVyLmNvbSIsImF1dGgiOiJVU0VSIiwiZXhwIjoxNjMwODQxMjAzfQ.QkmyDhPnz9VMEEIukDqca9gDzCra_AajBUbrcI3PMqkqVEZVxvMKFUCpjIuNeifGLygXceA_cY8N29DQhqGCSQ"
  }
}
```

### Response Fail

```json
{
  "status": 400,
  "message": "LOGIN_FAIL"
}
```
