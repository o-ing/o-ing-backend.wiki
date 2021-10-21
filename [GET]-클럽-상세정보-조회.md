### URL

|METHOD|URL|...|
|---|---|---|
|GET|/api/club/{id}|CLUB 상세정보 조회|

### Response Success

```json
{
  "status": 200,
  "message": "CLUB_INQUIRY_SUCCESS",
  "data": {
    "id": 1,
    "name": "컴퓨터공학부부",
    "image": "dsadsadadasdads",
    "description": "### Club 소개 화면입니다.",
    "branch": "PERFORMING_ARTS"
  }
}
```

### Response Fail
```
{
  "status": 400,
  "message": "NOT_EXIST_CLUB"
}
```