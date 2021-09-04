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

### Response Fail Because Invalid Exception

```json
{
  "status": 400,
  "message": "이름 형식이 맞지 않습니다."
}

{
  "status": 400,
  "message": "이메일 형식이 맞지 않습니다."
}

{
  "status": 400,
  "message": "닉네임 형식이 맞지 않습니다."
}

{
  "status": 400,
  "message": "전화번호 형식이 맞지 않습니다."
}

{
  "status": 400,
  "message": "비밀번호는 최소 8자 ~ 최대 30자, 최소 영문 소문자, 대문자, 특수문자를 각각 하나 이상 포함해야 합니다."
}
```

### Response Fail Because Duplication Exception

```json
{
  "status": 400,
  "message": "중복된 이메일입니다."
}

{
  "status": 400,
  "message": "중복된 닉네임입니다."
}

{
  "status": 400,
  "message": "중복된 전화번호입니다."
}
```