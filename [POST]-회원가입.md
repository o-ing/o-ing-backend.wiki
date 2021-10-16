### URL

|METHOD|URL|...|
|---|---|---|
|POST|/api/member/sign|회원가입|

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
  "status": 201,
  "message": "SIGN_SUCCESS",
  "data": null
}
```

### Response Fail Because Invalid Exception

```json
{
  "status": 400,
  "message": "INVALID_MEMBER_NAME"
}

{
  "status": 400,
  "message": "INVALID_MEMBER_EMAIL"
}

{
  "status": 400,
  "message": "INVALID_MEMBER_NICKNAME"
}

{
  "status": 400,
  "message": "INVALID_MEMBER_PHONE_NUMBER"
}

{
  "status": 400,
  "message": "INVALID_MEMBER_PASSWORD"
}
```

### Response Fail Because Duplication Exception

```json
{
  "status": 400,
  "message": "DUPLICATION_MEMBER_EMAIL"
}

{
  "status": 400,
  "message": "DUPLICATION_MEMBER_NICKNAME"
}

{
  "status": 400,
  "message": "DUPLICATION_MEMBER_PHONE_NUMBER"
}
```