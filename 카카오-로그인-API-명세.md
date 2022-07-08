## 사용자 정보 가져오기

```
GET/POST /v2/user/me HTTP/1.1
Host: kapi.kakao.com
Authorization: Bearer ${ACCESS_TOKEN}
Content-type: application/x-www-form-urlencoded;charset=utf-8
```

- 결과

```json
{
    "id": 1447910803,
    "connected_at": "2020-08-11T16:01:56Z"
}
```