### URL
|METHOD|URL|...|
|---|---|---|
|POST|/api/club/{clubId}/subscription|자기소개서 등록|

### URL
`http://http://3.38.13.2:8080/api/club/1/subscription`

### Request Header
```
{
    "Content-Type": "application/json",
    "Authorization": "Bearer "${token}"
}
```

### Request Body
```
{
	"resume" : "자기소개서다"
}
```

### Response Success
```
{
  "status": 201,
  "message": "CREATE_SUBSCRIPTION_SUCCESS",
  "data": null
}
```

### Response Fail Because Invalid Exception
```
{
  "status": 400,
  "message": "INVALID_SUBSCRIPTION_RESUME"
}

{
  "status": 400,
  "message": "INVALID_MEMBER_EMAIL"
}
```

### Response Fail Because NonExits Exception 
```
{
  "status": 400,
  "message": "NOT_EXIST_MEMBER"
}

{
  "status": 400,
  "message": "NOT_EXIST_CLUB"
}
```

### Response Fail Because AlreadyExitsException Exception
```
{
  "status": 400,
  "message": "ALREADY_SIGN_CLUB"
}

{
  "status": 400,
  "message": "ALREADY_SUBSCRIPT_CLUB"
}
``` 