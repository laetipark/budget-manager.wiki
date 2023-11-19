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

<br>

# 개요

- 로그인 성공 이후의 요청에는 `Cookie Header`로 `JWT`을 포함해서 요청합니다.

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

<br>

# 사용자

## 사용자 회원가입

- `사용자 ID`, `비밀번호`, `비밀번호 확인`을 입력 받은 후 `회원가입`을 진행한다.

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

- `password`를 `숫자`, `문자`, `특수문자` 중 `2가지 미만`을 사용했을 경우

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

- `password`에 `3회 이상 연속되는 문자` 사용하는 경우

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

- 요청한 `password`와 `confirmPassword`이 일치하지 않을 경우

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

```http request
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

- `사용자 정보`를 `조회`합니다.

### URL

```http request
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

- `사용자 정보`를 `변경`합니다.

### URL

```http request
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

- 요청한 `previousPassword`가 사용자 기존 `password`와 일치하지 않을 경우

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

- 요청한 `password`와 `confirmPassword`가 일치하지 않을 경우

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

<br>

# 카테고리

## 카테고리 목록 조회

- `카테고리 목록`을 `조회`합니다.

### URL

```http request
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

- `카테고리 목록`이 존재하지 않을 경우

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

<br>

# 예산

## 예산 정보 추가

- `사용자 예산 정보`를 `추가`합니다.

### URL

```http request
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

- 이미 추가한 예산 정보인 경우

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

- 요청한 카테고리의 `categoryID`가 중복되어 있을 경우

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

- 이미 추가한 예산 정보인 경우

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

- `사용자 예산 정보`를 `변경`합니다.

### URL

```http request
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

- 이미 추가한 예산 정보인 경우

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

## 예산 정보 조회

- `사용자 예산 목록`을 `조회`합니다.

### URL

```http request
GET /budget
```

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

- 요청한 `예산 목록`이 존재하지 않을 경우

```http request
HTTP/1.1 404 Not Found
Content-Type: application/json
```

```json
{
  "message": "등록한 예산 목록이 존재하지 않습니다.",
  "error": "Not Found",
  "statusCode": 404
}
```

## 예산 정보 변경

- `사용자 예산 추천 설계`를 `조회합`니다.
    - 사용자가 입력한 예산 총 액수에 근접한 `다른 사용자 예산 목록 10건`을 가져옴

### URL

```http request
GET /budget/recommendation
```

### Request Body

| Name   |  Type  | Description | Required |
|--------|:------:|-------------|:--------:|
| amount | number | 예산 총 액수     |    O     |

### Success Response

```http request
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json lines
{
  "message": "사용자 예산 추천 설계 성공",
  "data": [
    {
      "userID": "2",
      "budgets": [
        {
          "categoryID": "1",
          "amount": 400000
        },
        {
          "categoryID": "3",
          "amount": 200000
        }
      ]
    },
    {
      "userID": "3",
      "budgets": [
        {
          "categoryID": "1",
          "amount": 660000
        },
        {
          "categoryID": "3",
          "amount": 330000
        },
        {
          "categoryID": "8",
          "amount": 10000
        }
      ]
    },
    {
      "userID": "4",
      "budgets": [
        {
          "categoryID": "1",
          "amount": 660000
        },
        {
          "categoryID": "3",
          "amount": 330000
        },
        {
          "categoryID": "8",
          "amount": 10000
        }
      ]
    },
    {
      "userID": "5",
      "budgets": [
        {
          "categoryID": "1",
          "amount": 400000
        },
        {
          "categoryID": "2",
          "amount": 400000
        }
      ]
    },
    {
      "userID": "6",
      "budgets": [
        {
          "categoryID": "1",
          "amount": 620000
        },
        {
          "categoryID": "2",
          "amount": 110000
        },
        {
          "categoryID": "3",
          "amount": 250000
        },
        {
          "categoryID": "8",
          "amount": 20000
        }
      ]
    },
    {
      "userID": "7",
      "budgets": [
        {
          "categoryID": "1",
          "amount": 620000
        },
        {
          "categoryID": "2",
          "amount": 110000
        },
        {
          "categoryID": "3",
          "amount": 250000
        },
        {
          "categoryID": "8",
          "amount": 20000
        }
      ]
    },
    {
      "userID": "9",
      "budgets": [
        {
          "categoryID": "1",
          "amount": 400000
        },
        {
          "categoryID": "2",
          "amount": 400000
        },
        {
          "categoryID": "4",
          "amount": 400000
        }
      ]
    }
  ]
}
```

<br>

# 지출

## 지출 정보 추가

- `사용자 지출 정보`를 `추가`합니다.

### URL

```http request
POST /expense
```

### Request Body

| Name       |  Type  | Description | Required |
|------------|:------:|-------------|:--------:|
| categoryID | number | 카테고리 ID     |    O     |
| date       |  Date  | 지출 일시       |    O     |
| amount     | number | 지출 액수       |    O     |
| location   | string | 지출 거래처      |    O     |
| content    | string | 지출 내용       |    O     |

### Success Response

```http request
HTTP/1.1 201 Created
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json lines
{
  "message": "사용자 지출 추가 성공",
  "data": {
    "categoryID": 2,
    "date": "2023-11-14T11:11:12",
    "amount": 10000,
    "location": "원티드",
    "content": "상품 결제"
  }
}
```

### Fail Response

- 요청한 `카테고리`가 존재하지 않을 경우

```http request
HTTP/1.1 404 Not Found
Content-Type: application/json
```

```json
{
  "message": "카테고리 정보가 존재하지 않습니다.",
  "error": "Not Found",
  "statusCode": 404
}
```

## 지출 정보 변경

- `사용자 지출 정보`를 `변경`합니다.

### URL

```http request
PATCH /expense/:id
```

### Request Body

| Name       |  Type  | Description | Required |
|------------|:------:|-------------|:--------:|
| id         | number | 지출 ID       |    O     |
| categoryID | number | 카테고리 ID     |    O     |
| date       |  Date  | 지출 일시       |    O     |
| amount     | number | 지출 액수       |    O     |
| location   | string | 지출 거래처      |    O     |
| content    | string | 지출 내용       |    O     |

### Success Response

```http request
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json lines
{
  "message": "사용자 지출 변경 성공",
  "data": {
    "categoryID": 2,
    "date": "2023-11-14T11:11:10",
    "amount": 20000,
    "location": "원티드",
    "content": "상품 결제"
  }
}
```

### Fail Response

- 생성한 사용자가 달라 `접근 권한이 없는 사용자`일 경우

```http request
HTTP/1.1 401 Unauthorized
Content-Type: application/json
```

```json
{
  "message": "인증된 사용자가 아닙니다.",
  "error": "Unauthorized",
  "statusCode": 401
}
```

- `지출 정보 변경`에 실패할 경우

```http request
HTTP/1.1 500 Internal Server Error
Content-Type: application/json
```

```json
{
  "message": "지출 변경에 실패하였습니다.",
  "error": "Internal Server Error",
  "statusCode": 500
}
```

## 지출 합계 제외 정보 변경

- 사용자 지출의 `합계 제외 정보`를 `변경`합니다.

### URL

```http request
PATCH /expense/exclude/:id
```

### Request Body

| Name      |  Type   | Description | Required |
|-----------|:-------:|-------------|:--------:|
| id        | number  | 지출 ID       |    O     |
| isExclude | boolean | 합계 제외 여부    |    O     |

### Success Response

```http request
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json lines
{
  "message": "지출 헙계 제외 정보 변경 성공",
  "data": {
    "isExclude": true
  }
}
```

### Fail Response

- 생성한 사용자가 달라 `접근 권한이 없는 사용자`일 경우

```http request
HTTP/1.1 401 Unauthorized
Content-Type: application/json
```

```json
{
  "message": "인증된 사용자가 아닙니다.",
  "error": "Unauthorized",
  "statusCode": 401
}
```

- `지출 정보 변경`에 `실패`할 경우

```http request
HTTP/1.1 500 Internal Server Error
Content-Type: application/json
```

```json
{
  "message": "지출 변경에 실패하였습니다.",
  "error": "Internal Server Error",
  "statusCode": 500
}
```

## 지출 정보 변경

- 사용자 `지출 정보`를 `변경`합니다.

### URL

```http request
PATCH /expense/:id
```

### Request Body

| Name       |  Type  | Description | Required |
|------------|:------:|-------------|:--------:|
| id         | number | 지출 ID       |    O     |
| categoryID | number | 카테고리 ID     |    O     |
| date       |  Date  | 지출 일시       |    O     |
| amount     | number | 지출 액수       |    O     |
| location   | string | 지출 거래처      |    O     |
| content    | string | 지출 내용       |    O     |

### Success Response

```http request
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json lines
{
  "message": "사용자 지출 변경 성공",
  "data": {
    "categoryID": 2,
    "date": "2023-11-14T11:11:10",
    "amount": 20000,
    "location": "원티드",
    "content": "상품 결제"
  }
}
```

### Fail Response

- 생성한 사용자가 달라 `접근 권한이 없는 사용자`일 경우

```http request
HTTP/1.1 401 Unauthorized
Content-Type: application/json
```

```json
{
  "message": "인증된 사용자가 아닙니다.",
  "error": "Unauthorized",
  "statusCode": 401
}
```

- `지출 정보 변경`에 실패할 경우

```http request
HTTP/1.1 500 Internal Server Error
Content-Type: application/json
```

```json
{
  "message": "지출 변경에 실패하였습니다.",
  "error": "Internal Server Error",
  "statusCode": 500
}
```

## 지출 정보 삭제

- 사용자 `지출 정보`를 `삭제`합니다.

### URL

```http request
DELETE /expense/:id
```

### Request Body

| Name |  Type  | Description | Required |
|------|:------:|-------------|:--------:|
| id   | number | 지출 ID       |    O     |

### Success Response

```http request
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json lines
{
  "message": "사용자 지출 정보 삭제 성공",
  "data": "3"
}
```

### Fail Response

- 생성한 사용자가 달라 `접근 권한이 없는 사용자`일 경우

```http request
HTTP/1.1 401 Unauthorized
Content-Type: application/json
```

```json
{
  "message": "인증된 사용자가 아닙니다.",
  "error": "Unauthorized",
  "statusCode": 401
}
```

## 지출 목록 조회

- 사용자 `지출 목록`을 `조회`합니다.

### URL

```http request
GET /expenses
```

### Request Body

| Name       |  Type  | Description | Required |
|------------|:------:|-------------|:--------:|
| minAmount  | number | 최소 지출 액수    |    X     |
| maxAmount  | number | 최대 지출 액수    |    X     |
| categoryID | number | 검색 카테고리 ID  |    X     |
| beginDate  | number | 검색 시작 일자    |    O     |
| endDate    | number | 검색 끝 일자     |    O     |

### Success Response

```http request
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json lines
{
  "message": "사용자 지출 목록 조회 성공",
  "data": {
    "totalAmount": 60000,
    "categoryAmounts": [
      {
        "categoryID": 2,
        "categoryName": "주거비",
        "amount": 50000
      },
      {
        "categoryID": 4,
        "categoryName": "의류",
        "amount": 10000
      }
    ],
    "list": [
      {
        "category": 2,
        "date": "2023-11-17T02:11:10.000Z",
        "amount": 336000,
        "location": "원티드",
        "content": "상품 결제",
        "isExclude": true
      },
      {
        "category": 2,
        "date": "2023-11-16T15:11:12.000Z",
        "amount": 30000,
        "location": "원티드",
        "content": "상품 결제",
        "isExclude": false
      },
      {
        "category": 2,
        "date": "2023-11-16T15:11:12.000Z",
        "amount": 20000,
        "location": "원티드",
        "content": "상품 결제",
        "isExclude": false
      },
      {
        "category": 4,
        "date": "2023-11-16T15:11:12.000Z",
        "amount": 10000,
        "location": "원티드",
        "content": "상품 결제",
        "isExclude": false
      }
    ]
  }
}
```

## 오늘 지출 추천 조회

- 설정한 `월별` 예산을 만족하기 위해 오늘 지출 가능한 금액을 `총액` 과 `카테고리 별 금액`을 `조회`합니다.
    - 기간 전체 예산을 초과 하더라도 `0원` 또는 `음수` 의 예산을 추천 받지 않도록 함.
- 지출 상황에 맞는 `멘트` 노출합니다.

### URL

```http request
GET /expenses/today/recommendation
```

### Success Response

```http request
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json lines
{
  "message": "사용자 오늘 지출 추천 조회 성공",
  "data": {
    "totalBudget": {
      "monthlyBudget": 1200000,
      "remainingBudget": 804000,
      "recommendExpenseAmount": 40000,
      "availableExpenseAmount": 73000,
      "message": "😊 절약을 잘 실천하고 계세요! 오늘도 절약 도전!"
    },
    "categoryBudget": [
      {
        "categoryID": 1,
        "categoryName": "식비",
        "monthlyBudget": 400000,
        "remainingBudget": 400000,
        "recommendExpenseAmount": 13300,
        "availableExpenseAmount": 36300,
        "message": "😊 절약을 잘 실천하고 계세요! 오늘도 절약 도전!"
      },
      {
        "categoryID": 2,
        "categoryName": "주거비",
        "monthlyBudget": 400000,
        "remainingBudget": 14000,
        "recommendExpenseAmount": 13300,
        "availableExpenseAmount": 1200,
        "message": "🥺 추천 지출 금액을 초과하였어요. 절약해주세요!"
      },
      {
        "categoryID": 4,
        "categoryName": "의류",
        "monthlyBudget": 400000,
        "remainingBudget": 390000,
        "recommendExpenseAmount": 13300,
        "availableExpenseAmount": 35400,
        "message": "😊 절약을 잘 실천하고 계세요! 오늘도 절약 도전!"
      }
    ]
  }
}
```

## 오늘 지출 안내 조회

- 오늘 지출한 내용을 `총액` 과 `카테고리 별 금액` 을 `조회`합니다.
- 카테고리 별 적정 금액, 지출금액의 차이를 `위험도(ratio)`로 나타냅니다. (단위: %)
    - 추천 금액 10,000원, 사용 금액 20,000원이면 200%

### URL

```http request
GET /expenses/today/notification
```

### Success Response

```http request
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
```

```json lines
{
  "message": "사용자 오늘 지출 안내 조회 성공",
  "data": {
    "totalTodayExpenseAmount": 60000,
    "recommendExpenseRatios": [
      {
        "categoryID": 2,
        "recommendExpenseAmount": 13300,
        "todayExpenseAmount": 50000,
        "ratio": 376
      },
      {
        "categoryID": 4,
        "recommendExpenseAmount": 13300,
        "todayExpenseAmount": 10000,
        "ratio": 75
      }
    ]
  }
}
```