### URL

|METHOD|URL|...|
|---|---|---|
|DELETE|/api/club/{clubId}/board/{boardId}/post/{postId}/comment/{commentId}|댓글 삭제|

### Request Header

```json
{
    "Content-Type": "application/json"
}
```

### Response Success

```json
{
  "status": 200,
  "message": "DELETE_COMMENT_SUCCESS",
  "data": null
}
```