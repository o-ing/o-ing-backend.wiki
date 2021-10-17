### URL

|METHOD|URL|...|
|---|---|---|
|GET|/api/club/{clubId}/subscription|모든 자기소개서 조회|

### Response Success

```json
{
  "status": 200,
  "message": "SUBSCRIPTIONS_INQUIRY_SUCCESS",
  "data": [
    {
      "name": "컴퓨터공학부",
      "email": "wrjs123@naver.com",
      "resume": "자기소개서다ddddddddddddddddd"
    }
  ]
}
```