### URL

|METHOD|URL|...|
|---|---|---|
|POST|/api/sign|회원가입|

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
	"password": "!oinging1234",
	"name": "김오잉",
	"nickname": "외쳐김오잉",
	"phoneNumber": "01012345678"
}
```

### Response Success

```json
{
  "status": 200,
  "message": "회원가입에 성공하였습니다.",
  "data": null
}
```