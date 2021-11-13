### URL

|METHOD|URL|...|
|---|---|---|
|GET|`/api/club/{clubId}/board/{boardId}/post/{postId}`|게시글 단건 조회|

### Response Success

```json
{
  "status": 200,
  "message": "READ_POST_SUCCESS",
  "data": {
    "clubId": 2,
    "boardId": 3,
    "postId": 15,
    "title": "게시글 생성 처음",
    "content": "게시글 생성 완료했어요!!",
    "memberId": 3
  }
}
```