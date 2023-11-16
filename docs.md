# API 목록

| Title       |  Method  | Path                            | Authorization |
|-------------|:--------:|---------------------------------|:-------------:|
| 사용자 회원가입    |  `POST`  | `/auth/register`                |       X       |
| 사용자 로그인     |  `POST`  | `/auth/login`                   |       X       |
| 사용자 정보 변경   | `PATCH`  | `/users`                        |       O       |
| 사용자 정보 조회   |  `GET`   | `/users/me`                     |       O       |
| 카테고리 목록 조회  |  `GET`   | `/category`                     |       O       |
| 예산 정보 추가    |  `POST`  | `/budget`                       |       O       |
| 예산 정보 변경    | `PATCH`  | `/budget`                       |       O       |
| 예산 정보 조회    |  `GET`   | `/budget`                       |       O       |
| 예산 추천 설계 조회 |  `GET`   | `/budget/recommendation`        |       O       |
| 지출 정보 추가    |  `POST`  | `/expense`                      |       O       |
| 지출 정보 변경    | `PATCH`  | `/expense/:id`                  |       O       |
| 지출 합계 제외 변경 | `PATCH`  | `/expense/exclude/:id`          |       O       |
| 지출 정보 삭제    | `DELETE` | `/expense/:id`                  |       O       |
| 지출 정보 조회    |  `GET`   | `/expense/`                     |       O       |
| 지출 상세 조회    |  `GET`   | `/expense/:id`                  |       O       |
| 오늘 지출 추천 조회 |  `GET`   | `/expense/today/recommendation` |       O       |
| 오늘 지출 안내 조회 |  `GET`   | `/expense/today/notification`   |       O       |

# 개요

- 로그인 성공 이후의 요청에는 `Cookie Header`로 `JWT Token`을 포함해서 요청합니다.

## 응답 형식

### 응답 성공

- 데이터가 여러 개인 경우

```json
{
  "message": "성공 메세지",
  "data": [
    {},
    {}
  ]
}
```

- 데이터가 한 개인 경우

```json
{
  "message": "성공 메세지",
  "data": {}
}
```

### 응답 실패(예시)

```json
{
  "message": "실패 메세지",
  "error": "Conflict",
  "statusCode": 400
}
```

# 사용자

## 사용자 회원가입

- 사용자 ID, 비밀번호, 비밀번호 확인을 입력 받은 후 `회원가입`을 진행한다.

### URL

```http request
POST /auth/register
```

### Request Body

| Name            |  Type  | Description | Required |
|-----------------|:------:|-------------|:--------:|
| username        | string | 사용자 ID      |    O     |
| password        | string | 사용자 비밀번호    |    O     |
| confirmPassword | string | 사용자 비밀번호 확인 |    O     |

### Success Response

```http request
HTTP/1.1 201 Created
Content-Type: application/json
```

```json
{
  "message": "회원가입 성공",
  "data": "test01"
}
```

### Fail Response

- 이미 존재하는 `username`일 경우

```http request
HTTP/1.1 409 Conflict
Content-Type: application/json
```

```json
{
  "message": "이미 존재하는 계정입니다.",
  "error": "Conflict",
  "statusCode": 409
}
```

- `password`가 10자 미만일 경우

```http request
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "message": [
    "비밀번호는 10자 이상이여야 합니다."
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```

- `password`를 숫자, 문자, 특수문자 중 2가지 미만을 사용했을 경우

```http request
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "message": "비밀번호는 숫자, 문자, 특수문자 중 2가지 이상을 포함해야 합니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

- `password`에 3회 이상 연속되는 문자 사용하는 경우

```http request
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "message": "비밀번호는 3회 이상 연속되는 문자 사용은 불가능합니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

- `password`와 `confirmPassword`이 일치하지 않을 경우

```http request
HTTP/1.1 409 Conflict
Content-Type: application/json
```

```json
{
  "message": "비밀번호와 비밀번호 확인이 일치하지 않습니다.",
  "error": "Conflict",
  "statusCode": 409
}
```

## 사용자 로그인

- 사용자 `ID`, `password`를 통해 `JWT` 토큰을 발급받은 후 `로그인`한다.

### URL

```
POST /auth/login
```

### Request Body

| Name     |  Type  | Description | Required |
|----------|:------:|-------------|:--------:|
| username | string | 사용자 ID      |    O     |
| password | string | 사용자 비밀번호    |    O     |

### Success Response

```http request
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json
{
  "message": "로그인 성공",
  "data": {
    "id": 1,
    "username": "test11"
  }
}
```

### Fail Response

- `password`가 일치하지 않은 경우

```http request
HTTP/1.1 401 Unauthorized
Content-Type: application/json
```

```json
{
  "message": "비밀번호가 일치하지 않습니다.",
  "error": "Unauthorized",
  "statusCode": 401
}
```

- 존재하지 않는 `username`일 경우

```http request
HTTP/1.1 401 Unauthorized
Content-Type: application/json
```

```json
{
  "message": "사용자 정보가 존재하지 않습니다.",
  "error": "Unauthorized",
  "statusCode": 401
}
```

## 사용자 정보 조회

- 사용자 정보를 조회합니다.

### URL

```
GET /user/me
```

### Success Response

```http request
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json
{
  "message": "사용자 정보 조회 성공",
  "data": {
    "id": 1,
    "username": "test01",
    "isRecommendNotified": true,
    "isExpenseNotified": true
  }
}
```

### Fail Response

- 존재하지 않는 `username`일 경우

```http request
HTTP/1.1 401 Unauthorized
Content-Type: application/json
```

```json
{
  "message": "사용자 정보가 존재하지 않습니다.",
  "error": "Unauthorized",
  "statusCode": 401
}
```

## 사용자 정보 변경

- 사용자 정보를 변경합니다.

### URL

```
PATCH /user
```

### Request Body

| Name                |  Type  | Description    | Required |
|---------------------|:------:|----------------|:--------:|
| previousPassword    | string | 사용자 이전 비밀번호    |    O     |
| password            | string | 사용자 새 비밀번호     |    O     |
| confirmPassword     | string | 사용자 새 비밀번호 확인  |    O     |
| isRecommendNotified | string | 오늘 지출 추천 알림 여부 |    O     |
| isExpenseNotified   | string | 오늘 지출 안내 알림 여부 |    O     |

### Success Response

```http request
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json
{
  "message": "사용자 정보 갱신 성공",
  "data": {
    "id": 10,
    "isRecommendNotified": true,
    "isExpenseNotified": true
  }
}
```

### Fail Response

- `previousPassword`가 사용자 기존 `password`와 일치하지 않을 경우

```http request
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "message": "비밀번호가 일치하지 않습니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

- `password`와 `confirmPassword`가 일치하지 않을 경우

```http request
HTTP/1.1 409 Conflict
Content-Type: application/json
```

```json
{
  "message": "비밀번호와 비밀번호 확인이 일치하지 않습니다.",
  "error": "Conflict",
  "statusCode": 409
}
```

- `Database`에서 사용자 변경이 실패할 경우

```http request
HTTP/1.1 500 Internal Server Error
Content-Type: application/json
```

```json
{
  "message": "사용자 변경에 실패하였습니다.",
  "error": "Internal Server Error",
  "statusCode": 500
}
```

# 카테고리

## 카테고리 조회

- 카테고리 목록을 조회합니다.

### URL

```
GET /category
```

### Success Response

```http request
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json lines
{
  "message": "카테고리 목록 조회 성공",
  "data": [
    {
      "id": 1,
      "type": "식비",
      "createdAt": "2023-11-12T14:20:04.000Z",
      "updatedAt": "2023-11-12T14:20:04.000Z"
    },
    {
      "id": 2,
      "type": "주거비",
      "createdAt": "2023-11-12T14:20:04.000Z",
      "updatedAt": "2023-11-12T14:20:04.000Z"
    },
    {
      "id": 8,
      "type": "기타",
      "createdAt": "2023-11-12T14:20:04.000Z",
      "updatedAt": "2023-11-12T14:20:04.000Z"
    }
  ]
}
```

### Fail Response

- 카테고리 목록이 존재하지 않을 경우

```http request
HTTP/1.1 404 Not Found
Content-Type: application/json
```

```json
{
  "message": "카테고리 목록이 존재하지 않습니다.",
  "error": "Not Found",
  "statusCode": 404
}
```

# 카테고리

## 카테고리 목록 조회

- 카테고리 목록을 조회합니다.

### URL

```
GET /category
```

### Success Response

```http request
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json lines
{
  "message": "카테고리 목록 조회 성공",
  "data": [
    {
      "id": 1,
      "type": "식비",
      "createdAt": "2023-11-12T14:20:04.000Z",
      "updatedAt": "2023-11-12T14:20:04.000Z"
    },
    {
      "id": 2,
      "type": "주거비",
      "createdAt": "2023-11-12T14:20:04.000Z",
      "updatedAt": "2023-11-12T14:20:04.000Z"
    },
    {
      "id": 8,
      "type": "기타",
      "createdAt": "2023-11-12T14:20:04.000Z",
      "updatedAt": "2023-11-12T14:20:04.000Z"
    }
  ]
}
```

### Fail Response

- 카테고리 목록이 존재하지 않을 경우

```http request
HTTP/1.1 404 Not Found
Content-Type: application/json
```

```json
{
  "message": "카테고리 목록이 존재하지 않습니다.",
  "error": "Not Found",
  "statusCode": 404
}
```

# 예산

## 예산 정보 추가

- 사용자 예산 정보를 추가합니다.

### URL

```
POST /budget
```

### Request Body

| Name       |  Type  | Description  | Required |
|------------|:------:|--------------|:--------:|
| categoryID | number | 카테고리 ID      |    O     |
| amount     | number | 카테고리 별 예산 액수 |    O     |

### Success Response

```http request
HTTP/1.1 201 Created
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json lines
{
  "message": "사용자 예산 추가 성공",
  "data": [
    {
      "categoryID": 1,
      "amount": 400000
    },
    {
      "categoryID": 2,
      "amount": 400000
    },
    {
      "categoryID": 4,
      "amount": 400000
    }
  ]
}
```

### Fail Response

- 이미 추가한 예상 정보인 경우

```http request
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "message": "예산 정보가 이미 추가 되어있습니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

- 요청된 카테고리의 `categoryID`가 중복되어 있을 경우

```http request
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "message": "예산 목록의 카테고리가 중복되어 있습니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

- 이미 추가한 예상 정보인 경우

```http request
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "message": "예산 정보가 이미 추가 되어있습니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

## 예산 정보 변경

- 사용자 예산 정보를 변경합니다.

### URL

```
PATCH /budget
```

### Request Body

| Name       |  Type  | Description  | Required |
|------------|:------:|--------------|:--------:|
| categoryID | number | 카테고리 ID      |    O     |
| amount     | number | 카테고리 별 예산 액수 |    O     |

### Success Response

```http request
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json lines
{
  "message": "예산 갱신 성공",
  "data": [
    {
      "categoryID": 1,
      "amount": 400000
    },
    {
      "categoryID": 2,
      "amount": 200000
    },
    {
      "categoryID": 4,
      "amount": 400000
    }
  ]
}
```

### Fail Response

- 이미 추가한 예상 정보인 경우

```http request
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "message": "예산 정보가 이미 추가 되어있습니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

- 요청된 카테고리의 `categoryID`가 중복되어 있을 경우

```http request
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "message": "예산 목록의 카테고리가 중복되어 있습니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```