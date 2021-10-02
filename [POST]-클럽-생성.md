### URL
|METHOD|URL|...|
|---|---|---|
|POST|/api/club|회원가입|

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
	"name": "안녕",
	"image": "dsadsadadasdads",
	"branch": "PERFORMING_ARTS"
}
```

### Response Success
```
{
  "status": 201,
  "message": "CREATE_CLUB_SUCCESS",
  "data": null
}
```

### Response Fail Because Invalid Exception
```
{
  "status": 400,
  "message": "INVALID_CLUB_NAME"
}
```

### Response Fail Because Duplication Exception
```
{
  "status": 400,
  "message": "DUPLICATION_CLUB_NAME"
}
```