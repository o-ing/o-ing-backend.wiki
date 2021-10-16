### URL

|METHOD|URL|...|
|---|---|---|
|GET|/api/club/{clubId}/board/{postId}/post|게시물 생성|

### Request Header

```json
{
    "Content-Type": "application/json"
}
```

### Request Body

```json
{
	"title" : "게시글 생성 처음",
	"content" : "게시글 생성 완료했어요!!"
}
```

### Response Success

```json
{
  "status": 201,
  "message": "CREATE_POST_SUCCESS",
  "data": null
}
```

### Response Fail with InvalidArgument
```json
{
  "status": 400,
  "message": "INVALID_BOARD_NAME",
}
```

### Response Fail with NonExists
```json
{
  "status": 400,
  "message": "NOT_EXIST_MEMBER",
}

{
  "status": 400,
  "message": "NOT_EXIST_CLUB",
}

{
  "status": 400,
  "message": "NOT_EXIST_BOARD",
}
```

### Response Fail with NonInclude
```json
{
  "status": 400,
  "message": "NON_INCLUDE_CLUB",
}

{
  "status": 400,
  "message": "NON_INCLUDE_CLUB",
}
```