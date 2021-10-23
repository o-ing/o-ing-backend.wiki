### URL

|METHOD|URL|...|
|---|---|---|
|PUT|/api/club/{clubId}/board/{boardId}|게시판 삭제|

### Request Header

```
{
    "Content-Type": "application/json",
    "Authorization": "Bearer "${token}"
}
```

### Response Success
```
{
  "status": 200,
  "message": "DELETE_BOARD_SUCCESS",
  "data": null
}
```