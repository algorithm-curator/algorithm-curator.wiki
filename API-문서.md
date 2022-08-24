## 목차

1. [공통사항](#공통사항)
    - [API 사용시 유의점](#api-사용시-유의점)
    - [Request header 형식](#request-header-형식)
    - [Response body 형식](#response-body-형식)
    - [공통 예외 처리](#공통-예외-처리)
        - [요청 parameter가 올바르지 않은 경우(400)](#요청-parameter가-올바르지-않은-경우400)
        - [요청한 데이터가 존재하지 않는 경우(404)](#요청한-데이터가-존재하지-않는-경우404) 
    - [페이징 처리](#페이징-처리)
    - [중요사항](#중요사항)



| 대분류         | 기능             | method | URI                                       |
|----------------|------------------|--------|-------------------------------------------|
| 서버 상태 체크    | [서버 상태 체크](#서버-상태-체크)| GET   | /api/heartbeat            |
| 인증 관련      | [로그인](#login)           | POST   | /api/auth/login                           |
|                | [로그아웃](#logout)         | POST   | /api/auth/logout                          |
| 유저 관련      | [회원가입](#회원가입)         | POST   | /api/users/join                           |
|              | [회원정보 조회](#회원정보-조회)         | GET   | /api/users                           |
|              | [회원정보 수정](#회원정보-수정)         | PUT   | /api/users                           |
|              | [닉네임 중복 체크](#닉네임-중복-체크)         | GET   | /api/users/nickname              |
| 문제 관련      | [문제 뽑기](#문제뽑기)         | POST   | /api/problems                                |
|              | [문제 목록 조회](#문제-목록-조회)         | GET   | /api/problems                           |
|              | [문제 상태 변경](#문제-상태-변경)         | PUT   | /api/problems                           |
|              | [문제 삭제](#문제-삭제)         | DELETE | /api/problems/{id}                   |
| 통계 관련      | [문제 유형별 사용자가 해결한 문제 갯수 조회](#문제-유형별-사용자가-해결한-문제-갯수-조회) | GET   | /api/statistics/solved-count |
|              | [문제 해결 비율 조회](#문제-해결-비율-조회)         | GET | /api/statistics/solved-rate                   |
|              | [한 달간 문제 해결 상태 조회](#한-달간-문제-해결-상태-조회)         | GET | /api/statistics/solved-trace                   |
| 랭킹 관련      | [사용자 랭킹 조회](#사용자-랭킹-조회) | GET   | /api/rankings |

---

## 공통사항

### API 사용시 유의점
- request 시 application/json 사용 
- response 시 마찬가지로 content-type 을 application/json 으로 응답함

### Request header 형식
- 회원 인증이 필요한 API의 경우 추가해야함(비회원 제외)
    key|type|value
    ---|---|---
    api_key|string|Bearer {jwt}
    
- api_key value의 예시
    ```
    Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJuaWNrTmFtZSI6ImtldmluX3N1Z28iLCJyb2xlcyI6WyJST0xFX1VTRVIiXSwiaXNzIjoiYWxnb3JpdGhtX3F1aXpfY3VyYXRvciIsImV4cCI6MTYyNzE5ODQwNSwiaWF0IjoxNjI3MTk0ODA1LCJ1c2VySWQiOiJ6b3JvXzI4MjUiLCJ1c2VyS2V5IjoyOH0.Ahl9IuevGfDTxxVlowf9RWAPPFcXKAsJuGLpXNTGYFxTlmWCBGl0Otgjn3LKslEynv8wo6yxuOZ1vvrJCWo-kw
    ```

### Response body 형식
- 데이터 형식
    key|type|value
    ---|---|---
    success|boolean|응답성공시 true, 실패시 false
    response|Object|요청에 대응하는 결과 / 응답실패시 null
    error|Object|응답실패시 실패원인 및 HTTP에러코드와 잘못된 요청 필드 리스트 / 응답성공시 null
- 데이터 예시 (성공 응답)
    ```json
    {
        "success": true,
        "response": {
            "응답 내용(스트링이 아니라 객체)"
        },
        "error": null
    }
    ```
    - 실제 요청했던 내용이 response 의 내용안에 들어있게 됨
- 데이터 예시 (실패 응답)
    ```json
    {
        "success": false,
        "response": null,
        "error": {
            "message": "에러 내용",
            "status": 500,
            "invalid_fields": null
        }
    }
    ```
    - error.status 는 HTTP status code 이고 항상 500으로 고정되어 있는것이 아니라 에러 종류에 따라 바뀔 수 있음

### 공통 예외 처리

- API 명세와 관련없는 공통된 사항들을 정의합니다.

#### 요청 parameter가 올바르지 않은 경우(400)

- Request 명세에서 `required가 true`인 필드(request body나 request param)를 넣지 않은 경우입니다.
- 아래와 같은 형태로 `400` 응답으로 내려줍니다.
  - 유효하지 않은 조건인 request body 필드는 `invalid_fields`에 있습니다.
- API 명세에서 `'요청 parameter가 올바르지 않은 경우'는 별도의 실패 케이스로 정의하지 않습니다.`

```json
"error": {
    "message": "Bad request exception occurred",
    "status": 400,
    "invalid_fields": {
        "nickname": "nickname 값은 필수입니다.",
        "etc": "etc 값은 필수입니다."
    }
}

"error": {
    "message": "Required request parameter 'state' for method parameter type int is not present",
    "status": 400,
    "invalid_fields": null
}
```

#### 요청한 데이터가 존재하지 않는 경우(404)

- 아래와 같은 형태로 `404` 응답으로 내려줍니다.
- API 명세에서 `'요청한 데이터가 존재하지 않는 경우'는 별도의 실패 케이스로 정의하지 않습니다.`

```json
"error": {
    "message": "Could not found 'User' with query values (userId = 10)",
    "status": 404,
    "invalid_fields": null
}
```

### 페이징 처리

- 페이징 옵션이 필요한 경우 `page`, `size`를 추가 Query paramter로 전달한다.
  - page 시작은 `0`부터
- API 명세에 별도의 옵션이 없다면 `기본 페이징 사이즈` 및 `최대 페이징 사이즈`는 10, `데이터 정렬 기준`은 `updated_at` 기준 내림차순 정렬

### 중요사항

- 아래 API 문서에서 표현할 `Response의 '성공' 항목`은 실제 응답의 `response` 부분만을 표기 (success, error는 표기하지 않음)
- 아래 API 문서에서 표현할 `Response의 '실패' 항목`은 실제 응답의 `error` 부분만을 표기 (success, response는 표기하지 않음)
- 회원 인증이 필요하지 않은 API는 별도로 `회원 인증이 필요하지 않은 API`라고 기입합니다.
  - API 명세에 '회원 인증이 필요하지 않은 API'라는 내용이 없다면 회원 인증이 필요한 API로 Request Header에 Jwt 추가가 필요

---

## 서버 상태 체크

- `회원 인증이 필요하지 않은 API`
- 서버 상태 체크 API

### URL

- API 서버: `GET /api/heartbeat`

### Request

#### Request 예시

### Response

- 성공(200)
  - 현재 timestamp를 리턴한다.

```json
{
    "response": 1650430789815
}
```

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
    "profile_image": "https://BUCKET_NAME.s3.ap-northeast-2.amazonaws.com/aqc-user-image/1/profile_image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20220803T013318Z&X-Amz-SignedHeaders=host&X-Amz-Expires=600&X-Amz-Credential=AKIA4EAIYFA4UNFHSYQQ%2F20220803%2Fap-northeast-2%2Fs3%2Faws4_request&X-Amz-Signature=31514cab6d635e7e858843bdf16eb3a8ecb95cb73263f7034041f719efa6af84"
}
```

### 회원정보 수정

- 사용자는 회원정보를 수정할 수 있다.

### URL

- `PUT /api/users`

### Request

| param        | body/param | Type | Description                    | Required                    |
|--------------|------|----------|--------------------------------|--------------------------------|
| nickname | request body | String     | 닉네임 (20자 이하만 가능) | true |
| profile_image | request body | String     | 프로필 이미지(.png, .jpeg, .jpg 확장자만 가능) | false |

#### Request 예시

- `주의사항`
  - 아래와 같이 Request Body에 `profile_image` 없이 포함하여 요청한 경우, 서버 응답으로 돌아오는 `profile_image` 키 값의 value는 `null`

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
  - request body로 `nickname`만 입력한 경우

```json
{
    "nickname": "두루미",
    "profile_image": null
}
```

- 성공(200)
  - request body로 `nickname`과 `profile_image`을 입력한 경우
  - 응답으로 내려온 `profile_image`은 PUT URL이므로, 해당 PresignedUrl을 이용해서 직접 이미지를 등록해야 한다. (조회용 URL X)

```json
{
    "nickname": "두루미",
    "profile_image": "https://BUCKET_NAME.s3.ap-northeast-2.amazonaws.com/aqc-user-image/1/profile_image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20220803T013318Z&X-Amz-SignedHeaders=host&X-Amz-Expires=600&X-Amz-Credential=AKIA4EAIYFA4UNFHSYQQ%2F20220803%2Fap-northeast-2%2Fs3%2Faws4_request&X-Amz-Signature=31514cab6d635e7e858843bdf16eb3a8ecb95cb73263f7034041f719efa6af84"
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

---

## Quiz

### 문제뽑기

- 사용자는 알고리즘 문제를 뽑을 수 있다.

### URL

- `POST /api/problems`

### Request

- None

### Response

- 성공(200) 

```json
{
    [
        {
            "id": 1,
            "title": "자연수 뒤집어 배열로 만들기",
            "quiz_url": "https://school.programmers.co.kr/learn/courses/30/lessons/12932",
            "quiz_level": "레벨1",
            "quiz_platform": "프로그래머스"
        },
        {
            "id": 2,
            "title": "땅따먹기",
            "quiz_url": "https://school.programmers.co.kr/learn/courses/30/lessons/12913",
            "quiz_level": "레벨2",
            "quiz_platform": "프로그래머스"
        },
        {
            "id": 3,
            "title": "디스크 컨트롤러",
            "quiz_url": "https://school.programmers.co.kr/learn/courses/30/lessons/42627",
            "quiz_level": "레벨3",
            "quiz_platform": "프로그래머스"
        }
    ],
}
```

- 실패(400)
  - `UNSOLVED` 상태의 문제가 20문제를 초과하는데, 해당 API를 호출한 경우

```json
{
    "message": "해결 못한 문제가 20문제를 초과하는 경우 더 이상 문제를 뽑을 수 없습니다.",
    "status": 400,
    "invalid_fields": null
}
``` 

### 문제 목록 조회

- 사용자는 자신이 해결한/해결하지 못한 문제 목록을 확인할 수 있다.
- `페이징` 옵션 O

### URL

- `GET /api/problems`
- `GET /api/problems?state=1`
- `GET /api/problems?state=2`

### Request

| param| body/param | Type | Description             | Required |
|------|------------|------|-------------------------|----------|
| state | query string | Integer | 문제 풀이 상태 코드(없을 시 - 전체목록, 1 - 풀이 미완료, 2 - 풀이 완료) | false     |

### Response

#### Response 필드 설명

| field_name   | description |
|--------------|-------------|
| solved_state | 문제 풀이 상태(1 - 풀이 미완료, 2 - 풀이 완료) | 

- 성공(200) 

```json
{
    [
        {
            "id": 9,
            "title": "달팽이",
            "quiz_url": "https://www.acmicpc.net/problem/1913",
            "quiz_level": "실버",
            "quiz_platform": "백준",
            "solved_state": 1
        },
        {
            "id": 8,
            "title": "다리를 지나는 트럭",
            "quiz_url": "https://school.programmers.co.kr/learn/courses/30/lessons/42583",
            "quiz_level": "레벨2",
            "quiz_platform": "프로그래머스",
            "solved_state": 1
        },
        {
            "id": 7,
            "title": "구명보트",
            "quiz_url": "https://school.programmers.co.kr/learn/courses/30/lessons/42885",
            "quiz_level": "레벨2",
            "quiz_platform": "프로그래머스",
            "solved_state": 2
        },
        {
            "id": 6,
            "title": "문자열 내 마음대로 정렬하기",
            "quiz_url": "https://school.programmers.co.kr/learn/courses/30/lessons/12915",
            "quiz_level": "레벨1",
            "quiz_platform": "프로그래머스",
            "solved_state": 1
        },
        {
            "id": 5,
            "title": "N개의 최소공배수",
            "quiz_url": "https://school.programmers.co.kr/learn/courses/30/lessons/12953",
            "quiz_level": "레벨2",
            "quiz_platform": "프로그래머스",
            "solved_state": 1
        },
        {
            "id": 4,
            "title": "124 나라의 숫자",
            "quiz_url": "https://school.programmers.co.kr/learn/courses/30/lessons/12899",
            "quiz_level": "레벨2",
            "quiz_platform": "프로그래머스",
            "solved_state": 1
        },
        {
            "id": 3,
            "title": "IPv6",
            "quiz_url": "https://www.acmicpc.net/problem/3107",
            "quiz_level": "실버",
            "quiz_platform": "백준",
            "solved_state": 1
        },
        {
            "id": 2,
            "title": "프린터",
            "quiz_url": "https://school.programmers.co.kr/learn/courses/30/lessons/42587",
            "quiz_level": "레벨2",
            "quiz_platform": "프로그래머스",
            "solved_state": 2
        },
        {
            "id": 1,
            "title": "여행경로",
            "quiz_url": "https://school.programmers.co.kr/learn/courses/30/lessons/43164",
            "quiz_level": "레벨3",
            "quiz_platform": "프로그래머스",
            "solved_state": 2
        }
    ]
}
```

### 문제 상태 변경

- 사용자는 자신의 문제 상태를 변경할 수 있다.

### URL

- `PUT /api/problems`

### Request

| param        | body/param | Type | Description                    | Required                    |
|--------------|------|----------|--------------------------------|--------------------------------|
| problems | request body | Json List(max size = 10) | `id`: 문제 id, `state`: 문제상태 코드(1 - 풀이 미완료, 2 - 풀이 완료) | true |

#### Request 예시

- 1건 요청인 경우

```json
{
    "problems": [
        {
            "id": 12,
            "state": 2
        }
    ]
}
```

- 여러 건 요청인 경우

```json
{
    "problems": [
        {
            "id": 11,
            "state": 2
        },
        {
            "id": 10,
            "state": 2
        },
        {
            "id": 9,
            "state": 2
        }
    ]
}
```

### Response

- 성공(200)

```json
```

- 실패(401)
  - 본인이 뽑은 문제가 아닌 경우

```json
{
    "message": "Authority error: (cause: 본인이 뽑은 문제만 상태를 변경할 수 있습니다.)",
    "status": 401,
    "invalid_fields": null
}
```

### 문제 삭제

- 사용자는 자신이 뽑은 문제를 삭제할 수 있다.

### URL

- `DELETE /api/problems/{id}`

#### Request

- None


### Response

- 성공(200)

```json
```

- 실패(401)
  - 본인이 뽑은 문제가 아닌 경우

```json
{
    "message": "Authority error: (cause: 본인이 뽑은 문제만 삭제할 수 있습니다.)",
    "status": 401,
    "invalid_fields": null
}
```

## Statistics

### 문제 유형별 사용자가 해결한 문제 갯수 조회

- 사용자는 문제 유형별로 자신이 해결한 문제 갯수를 조회할 수 있다.

### URL

- `GET /api/statistics/solved-count`

#### Request

- None

### Response

- 성공(200)

```json
[
    {
        "type": "Dynamic Programming",
        "count": 2
    },
    {
        "type": "깊이우선탐색",
        "count": 0
    },
    {
        "type": "너비우선탐색",
        "count": 0
    },
    {
        "type": "이분탐색",
        "count": 0
    },
    {
        "type": "그래프",
        "count": 0
    },
    {
        "type": "완전탐색",
        "count": 5
    },
    {
        "type": "그리디",
        "count": 0
    },
    {
        "type": "자료구조",
        "count": 0
    },
    {
        "type": "시뮬레이션",
        "count": 0
    },
    {
        "type": "백트래킹",
        "count": 8
    },
    {
        "type": "비트마스킹",
        "count": 0
    },
    {
        "type": "수학",
        "count": 0
    },
    {
        "type": "누적합",
        "count": 0
    },
    {
        "type": "다익스트라",
        "count": 0
    },
    {
        "type": "플로이드 와샬",
        "count": 0
    },
    {
        "type": "위상 정렬",
        "count": 0
    },
    {
        "type": "정렬",
        "count": 0
    },
    {
        "type": "문자열",
        "count": 0
    }
]
```

### 문제 해결 비율 조회

- 사용자는 전체 문제 갯수와 자신이 해결한 문제 갯수를 조회할 수 있다.

### URL

- `GET /api/statistics/solved-rate`

#### Request

- None

### Response

- 성공(200)

```json
{
    "solved_count": 10,
    "total_count": 203
}
```

### 한 달간 문제 해결 상태 조회

- 사용자는 한 달동안 자신이 문제를 해결한 상태를 조회할 수 있다.
  - request parameter `date`를 주지 않은 경우 현재 달의 1일부터 말일까지에 해당하는 결과를 준다.
  - request parameter `date`를 준 경우 해당 달의 1일부터 말일까지에 해당하는 결과를 준다.

### URL

- `GET /api/statistics/solved-trace`
- `GET /api/statistics/solved-trace?date=2022-06-01`
- `GET /api/statistics/solved-trace?date=2022-05-01`

### Request

| param        | body/param | Type | Description                    | Required                    |
|--------------|------|----------|--------------------------------|--------------------------------|
| date | request param | String | `yyyy-MM-dd`의 날짜형태 | false |

### Response

#### Response 필드 설명

| field_name   | description |
|--------------|-------------|
| first_time | 사용자가 애플리케이션을 최초로 사용한 날짜. "yyyy-MM-dd" 형식 | 
| solved_states | 사용자의 문제 해결 상태(`date`와 `state`로 이루어져 있다) | 
| date | 날짜정보. "yyyy-MM-dd" 형식 | 
| state | 1: 문제를 풀었음, 0: 문제를 풀지 않았음(문제를 뽑기만 하거나, 문제를 삭제하기만 함)| 

- 성공(200)
  - `주의사항`: 한 달 동안의 결과를 내림차순으로 주지만, 앱을 사용하지 않은 날(date)은 해당 날짜에 대한 데이터가 없음
    - 예시: 최대 30일간의 데이터를 주는데, `5일`동안 `앱을 사용하지 않은 경우`, 앱을 사용한 `25일`간의 데이터만 결과로 내려옴

예시1

```json
{
    "first_time": "2022-05-15",
    "solved_states": [
        {
            "date": "2022-07-15",
            "state": 0
        },
        {
            "date": "2022-07-14",
            "state": 1
        },
        {
            "date": "2022-07-13",
            "state": 1
        },
        {
            "date": "2022-07-12",
            "state": 0
        },
        {
            "date": "2022-07-11",
            "state": 1
        },
        {
            "date": "2022-07-01",
            "state": 1
        }
    ]
}
```

예시2

```json
{
    "first_time": "2022-05-15",
    "solved_states": [
        {
            "date": "2022-06-30",
            "state": 0
        },
        {
            "date": "2022-06-29",
            "state": 0
        },
        {
            "date": "2022-06-28",
            "state": 0
        },
        {
            "date": "2022-06-27",
            "state": 0
        },
        {
            "date": "2022-06-26",
            "state": 0
        },
        {
            "date": "2022-06-20",
            "state": 0
        },
        {
            "date": "2022-06-19",
            "state": 0
        },
        {
            "date": "2022-06-18",
            "state": 0
        },
        {
            "date": "2022-06-17",
            "state": 0
        },
        {
            "date": "2022-06-16",
            "state": 0
        },
        {
            "date": "2022-06-15",
            "state": 0
        },
        {
            "date": "2022-06-14",
            "state": 0
        },
        {
            "date": "2022-06-13",
            "state": 0
        },
        {
            "date": "2022-06-12",
            "state": 0
        },
        {
            "date": "2022-06-11",
            "state": 0
        },
        {
            "date": "2022-06-10",
            "state": 0
        },
        {
            "date": "2022-06-09",
            "state": 0
        },
        {
            "date": "2022-06-08",
            "state": 0
        },
        {
            "date": "2022-06-07",
            "state": 0
        },
        {
            "date": "2022-06-06",
            "state": 0
        },
        {
            "date": "2022-06-05",
            "state": 0
        },
        {
            "date": "2022-06-04",
            "state": 0
        },
        {
            "date": "2022-06-03",
            "state": 0
        },
        {
            "date": "2022-06-02",
            "state": 0
        },
        {
            "date": "2022-06-01",
            "state": 0
        }
    ]
}
```

- 성공(204)
  - 문제를 한 번도 뽑지 않은 사용자가 해당 API를 호출하는 경우(데이터가 없어서 204)

```json
{
}
```

- 실패(400)
  - request parameter인 `date`의 형태가 `yyyy-MM-dd`가 아닌 경우

```json
{
    "message": "Text '2022-06123' could not be parsed at index 7",
    "status": 400,
    "invalid_fields": null
}
```

## Ranking

### 사용자 랭킹 조회

- 전체 사용자들의 문제 해결 갯수를 조회할 수 있다.
- `페이징` 옵션 O
- 정렬기준
  - 1st. 문제 푼 갯수(내림차순)
  - 2nd. 사용자 ID(오름차순)

### URL

- `GET /api/rankings`
- `GET /api/rankings?page=1`
- `GET /api/rankings?page=0&size=2`

#### Request

- None

### Response

- 성공(200)

```json
[
    {
        "id": 1,
        "nickname": "테스트",
        "solved_count": 10
    },
    {
        "id": 3,
        "nickname": "테스트",
        "solved_count": 4
    },
    {
        "id": 2,
        "nickname": "테스트",
        "solved_count": 2
    }
],
```
