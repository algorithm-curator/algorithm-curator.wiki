## Index


| 대분류         | 기능             | method | URI                                       |
|----------------|------------------|--------|-------------------------------------------|
| 인증 관련      | [로그인](#login)           | POST   | /api/auth/login                           |
|                | [로그아웃](#logout)         | POST   | /api/auth/logout                          |
| 유저 관련      | [회원가입](#회원가입)         | POST   | /api/users/join                           |
|              | [회원정보 수정](#회원정보-수정)         | PUT   | /api/users                           |
|              | [닉네임 중복 체크](#회원정보-수정)         | PUT   | /api/users                           |

---

## Login

- `회원 인증이 필요하지 않은 API`
- 회원가입을 한 사용자는 로그인을 할 수 있다.

### URL

- `POST /api/auth/login`

### Request

| param        | body/param | Type | Description                    | Required                    |
|--------------|------|----------|--------------------------------|--------------------------------|
| access_token | body | String     | 카카오 로그인 API access_token | true |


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
    "api_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJvYXV0aElkIjoyMTcyNjMxOTY1LCJyb2xlcyI6WyJST0xFX1VTRVIiXSwiaXNzIjoiZGFhbmduLXNlcnZlciIsImlkIjo2LCJtYW5uZXIiOjM2LjUsImV4cCI6MTY1NTQ2MjM1MCwiaWF0IjoxNjU1NDU1MTUwfQ.1Vo1JK6vCVvxQDHGtVq7_pRK69MrsiKIF4wUrpK5wiYRE95kPu9zGbzxkr1utNR_-hSER-AV8bJ7v37RIPt2xw"
}
```

- 실패(XXX)
  - 유효하지 않은 토큰으로 로그인 시도 시

```json
{
    "message": "401 Unauthorized: \"{\"msg\":\"this access token does not exist\",\"code\":-401}\"",
    "status": 500,
    "invalid_fields": null
}
```

## Logout
 
- 로그인한 사용자는 로그아웃을 할 수 있다.

### URL

- `POST /api/auth/logout`

### Request

| param        | body/param | Type | Description                    | Required                    |
|--------------|------|----------|--------------------------------|--------------------------------|
| access_token | body | String     | 카카오 로그인 API access_token | true |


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
}
```


---

## User

### 회원가입

- `회원 인증이 필요하지 않은 API`
- 사용자는 회원가입을 할 수 있다.

### URL

- `POST /api/users/join`

### Request

| param        | body/param | Type | Description                    | Required                    |
|--------------|------|----------|--------------------------------|--------------------------------|
| access_token | body | String     | 카카오 로그인 API access_token | true |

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

- 실패(XXX)
  - 유효하지 않은 토큰으로 요청 시

```json
{
    "message": "401 Unauthorized: \"{\"msg\":\"this access token does not exist\",\"code\":-401}\"",
    "status": 500,
    "invalid_fields": null
}
```

### 회원정보 수정

- 사용자는 회원정보를 수정할 수 있다.

### URL

- `PUT /api/users`

### Request

| param        | body/param | Type | Description                    | Required                    |
|--------------|------|----------|--------------------------------|--------------------------------|
| nickname | body | String     | 닉네임 | true |
| profile_image | body | String     | 프로필 이미지 | false |

#### Request 예시

```json
{
    "nickname": "새로운 닉네임"
}

{
    "nickname": "새로운 닉네임",
    "profile_image": "http://testurl"
}
```

### Response

- 성공(200)

```json
{
    "id": 1
}
```

### 닉네임 중복 체크 

- 사용중인 닉네임 여부를 확인할 수 있다.

### URL

- `GET /api/users/nickname`

### Request

| param| body/param | Type | Description             | Required |
|------|------------|------|-------------------------|----------|
| name | query string | String | 중복 여부를 확인할 닉네임 | true     |


| param    | type         | required | description                                         |
|----------|--------------|----------|-----------------------------------------------------|
| name    | query string | true    | 중복 여부를 확인할 닉네임                                   |

### Request 예시

- `GET /api/users/nickname?name=테스트닉네임`
- `GET /api/users/nickname?name=hello`

### Response

- 성공(200) 
  - 존재하지 않는 닉네임인 경우

```json
{
    "result": true
}
```

- 성공(200)
  - 이미 존재하는 닉네임인 경우
 
```json
{
    "result": false
}
```
