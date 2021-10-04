### URL
|METHOD|URL|...|
|---|---|---|
|POST|/api/subscription|자기소개서 등록|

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
	"name": "컴퓨터공학부",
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
  "message": "INVALID_CLUB_NAME"
}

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
```

### Response Fail Because DuplicationArgument Exception
```
{
  "status": 400,
  "message": "ALREADY_SIGN_CLUB"
}
``` 