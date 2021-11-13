### URL

|METHOD|URL|...|
|---|---|---|
|PUT|/api/member|회원수정|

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
	"password": "!Computer123",
	"nickname": "dds",
	"phoneNumber": "01025829253"
}
```

### Response Success
```
{
  "status": 200,
  "message": "MEMBER_UPDATE_SUCCESS",
  "data": null
}
```