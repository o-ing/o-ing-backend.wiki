### URL

|METHOD|URL|...|
|---|---|---|
|POST|/api/club/{clubId}/board/{boardId}|게시판 수정|

### Request Header

```json
{
    "Content-Type": "application/json"
}
```

### Request Body

```json
{
	"name" : "자유게시판",
	"description" : "이것은 자유게시판 입니다!"
}
```

### Response Success

```json
{
  "status": 200,
  "message": "UPDATE_BOARD_SUCCESS",
  "data": null
}
```