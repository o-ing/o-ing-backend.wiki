### URL

|METHOD|URL|...|
|---|---|---|
|GET|`/api/club/{clubId}/board`|게시판 전체 조회|

### Response Success

```json
{
  "status": 200,
  "message": "READ_ALL_BOARD_SUCCESS",
  "data": [
    {
      "clubId": 2,
      "boardId": 3,
      "name": "자유게시판",
      "description": "이것은 자유게시판 입니다!"
    }
  ]
}
```