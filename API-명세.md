## Index


| 대분류         | 기능             | method | URI                                       |
|----------------|------------------|--------|-------------------------------------------|
| 서버 상태 체크    | [서버 상태 체크](#서버-상태-체크)| GET   | /api/health, /chat/health            |
| 인증 관련      | [로그인](#login)           | POST   | /api/auth/login                           |
|                | [로그아웃](#logout)         | POST   | /api/auth/logout                          |
| 유저 관련      | [회원가입](#회원가입)         | POST   | /api/users/join                           |

---

## User

### 회원가입

- `회원 인증이 필요하지 않은 API`
- 사용자는 회원가입을 할 수 있다.

### URL

- `POST /api/users/join`

### Request

| param        | type | required | description                    |
|--------------|------|----------|--------------------------------|
| access_token | body | true     | 카카오 로그인 API access_token |

#### Request 예시

```json
{
    "access_token": "yz6123kepyF2qasdfkar1234dGvQ321HrSasdfx0I2341PDZYigqe_04E40w"
}
```

### Response

- 성공(200)

```json
{
    "id": 1,
    "oauth_id": 2172631965
}
```

- 실패(401)
  - 유효하지 않은 토큰으로 요청 시

```json
{
    "message": "401 Unauthorized: \"{\"msg\":\"this access token does not exist\",\"code\":-401}\"",
    "status": 401,
    "invalid_fields": null
}
```