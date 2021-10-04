### URL

|METHOD|URL|...|
|---|---|---|
|POST|/api/club|club 상세 입력|

### Request Header

```json
{
    "Content-Type": "application/json"
    "Authorization": "Bearer "${token}"
}
```

### Request Body

```json
{
	"description" : "<html></html>"
}
```

### Response Success

```json
{
  "status": 200,
  "message": "UPDATE_CLUB_DESCRIPTION_SUCCESS",
  "data": {
    "name": "컴퓨터공학부",
    "image": "dsadsadadasdads",
    "description" : "<html></html>",
    "branch": "PERFORMING_ARTS"
  }
}
```

### Response Fail Because Invalid Exception

```json
{
  "status": 400,
  "message": "INVALID_CLUB_DESCRIPTION"
}
```

### Response Fail Because NonExits Exception

```json
{
  "status": 400,
  "message": "NOT_EXIST_CLUB"
}
```