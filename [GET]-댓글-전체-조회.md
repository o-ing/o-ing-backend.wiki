### URL

|METHOD|URL|...|
|---|---|---|
|PUT|`/club/{clubId}/board/{boardId}/post/{postId}/comment`|댓글 전체 조회|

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
  "message": "READ_ALL_COMMENT_SUCCESS",
  "data": []
}
```