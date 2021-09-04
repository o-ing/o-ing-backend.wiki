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
  "message": "로그인에 성공하였습니다.",
  "data": {
    "token": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ3cmpzQG5hdmVyLmNvbSIsImF1dGgiOiJVU0VSIiwiZXhwIjoxNjMwODQxMjAzfQ.QkmyDhPnz9VMEEIukDqca9gDzCra_AajBUbrcI3PMqkqVEZVxvMKFUCpjIuNeifGLygXceA_cY8N29DQhqGCSQ"
  }
}
```