## Index


| 대분류         | 기능             | method | URI                                       |
|----------------|------------------|--------|-------------------------------------------|
| 인증 관련      | [로그인](#login)           | POST   | /api/auth/login                           |
|                | [로그아웃](#logout)         | POST   | /api/auth/logout                          |
| 유저 관련      | [회원가입](#회원가입)         | POST   | /api/users/join                           |
|              | [회원정보 조회](#회원정보-조회)         | GET   | /api/users                           |
|              | [회원정보 수정](#회원정보-수정)         | PUT   | /api/users                           |
|              | [닉네임 중복 체크](#닉네임-중복-체크)         | GET   | /api/users/nickname              |

---

## Login

- `회원 인증이 필요하지 않은 API`
- 회원가입을 한 사용자는 로그인을 할 수 있다.

### URL

- `POST /api/auth/login`

### Request

| param        | body/param | Type | Description                    | Required                    |
|--------------|------|----------|--------------------------------|--------------------------------|
| access_token | request body | String     | 카카오 로그인 API access_token | true |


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

- 실패(401)
  - 유효하지 않은 토큰으로 로그인 시도 시

```json
{
    "message": "401 Unauthorized: \"{\"msg\":\"this access token does not exist\",\"code\":-401}\"",
    "status": 401,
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
| access_token | request body | String     | 카카오 로그인 API access_token | true |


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
| access_token | request body | String     | 카카오 로그인 API access_token | true |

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
    "id": 1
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

### 회원정보 조회

- 사용자는 자신의 회원정보를 조회할 수 있다.

### URL

- `GET /api/users`

#### Request

- None

### Response

- 성공(200)

프로필 이미지를 등록하지 않은 경우

```json
{
    "nickname": "두루미",
    "profile_image": null
}
```

프로필 이미지를 등록한 경우

```json
{
    "nickname": "두루미",
    "profile_image": "https://BUCKET_NAME.s3.ap-northeast-2.amazonaws.com/DIR/2b533fd9-5783-474e-8649-26831dd28a9ctest.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20220711T064105Z&X-Amz-SignedHeaders=host&X-Amz-Expires=600&X-Amz-Credential=AKIA4EAIYFA4UNFHSYQQ%2F20220711%2Fap-northeast-2%2Fs3%2Faws4_request&X-Amz-Signature=6748732552b3547fc8933c14deb3b007cf54c67c956a9d573a2692bda28183eb"
}
```

### 회원정보 수정

- 사용자는 회원정보를 수정할 수 있다.

### URL

- `PUT /api/users`

### Request

| param        | body/param | Type | Description                    | Required                    |
|--------------|------|----------|--------------------------------|--------------------------------|
| nickname | request body | String     | 닉네임 | true |
| profile_image | request body | String     | 프로필 이미지(.png, .jpeg, .jpg 확장자만 가능) | false |

#### Request 예시

- `주의사항`
  - 아래와 같이 Request Body에 `profile_image` 없이 포함하여 요청한 경우, 사용자가 이전에 등록해놓은 프로필 이미지가 있다면 `해당 이미지를 조회`(업로드 X)할 수 있는 `profile_image` 키 값의 presigned-url이 응답으로 내려온다. 사용자가 등록해놓은 프로필 이미지가 없다면 `profile_image` 키 값의 value는 `null`

```json
{
    "nickname": "새로운 닉네임"
}
```

- `주의사항`
  - 아래와 같이 Request Body에 `profile_image`를 포함하여 요청한 경우, 클라이언트가 응답으로 내려온 `profile_image` 키 값의 presigned-url을 사용해서 `S3에 업로드`해야 한다.

```json
{
    "nickname": "새로운 닉네임",
    "profile_image": "test.png"
}
```

### Response

- 성공(200)

```json
{
    "nickname": "두루미",
    "profile_image": "https://BUCKET_NAME.s3.ap-northeast-2.amazonaws.com/DIR/2b533fd9-5783-474e-8649-26831dd28a9ctest.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20220711T064105Z&X-Amz-SignedHeaders=host&X-Amz-Expires=600&X-Amz-Credential=AKIA4EAIYFA4UNFHSYQQ%2F20220711%2Fap-northeast-2%2Fs3%2Faws4_request&X-Amz-Signature=6748732552b3547fc8933c14deb3b007cf54c67c956a9d573a2692bda28183eb"
}
```

- 실패(400)
  - 이미지 파일 형식(`.png`, `.jpeg`, `.jpg`)이 아닐 시

```json
{
    "message": "IllegalArgument error: (cause: png, jpeg, jpg에 해당하는 파일만 업로드할 수 있습니다.)",
    "status": 400,
    "invalid_fields": null
}
```

- 실패(400)
  - 닉네임 중복시

```json
{
    "message": "IllegalArgument error: (cause: 중복된 닉네임입니다.)",
    "status": 400,
    "invalid_fields": null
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
