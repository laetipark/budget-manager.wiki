# API 목록

| Title       | Method  | Path                       | Authorization |
|-------------|:-------:|----------------------------|:-------------:|
| 사용자 회원가입    | `POST`  | `/auth/register`           |       X       |
| 사용자 로그인     | `POST`  | `/auth/login`              |       X       |
| 사용자 정보 수정   | `PATCH` | `/users`                   |       O       |
| 사용자 정보 조회   |  `GET`  | `/users/me`                |       O       |
| 카테고리 목록 조회  |  `GET`  | `/category`                |       O       |
| 예산 추천 추가    | `POST`  | `/budget`                  |       O       |
| 예산 정보 조회    |  `GET`  | `/budget`                  |       O       |
| 예산 추천 설계 조회 |  `GET`  | `/budget/{id}`             |       O       |
| 맛집 평가 생성    | `POST`  | `/restaurants/{id}/review` |       O       |

<br>

# 개요

- 로그인 성공 이후의 요청에는 Cookie 헤더로 JWT를 포함해서 요청합니다.

## 응답 형식

### 성공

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

- 데이터가 없을 경우

```json
{
  "message": "성공 메세지"
}
```

### 실패(예시)

```json
{
  "message": "실패 메세지",
  "error": "Conflict",
  "statusCode": 409
}
```

<br>

# 사용자

## 사용자 회원가입

- 사용자 ID, 비밀번호, 비밀번호 확인을 입력 받은 후 `회원가입`을 진행한다.

### URL

```
POST /auth/sign-up
```

### Request Body

| Name            |  Type  | Description | Required |
|-----------------|:------:|-------------|:--------:|
| username        | string | 사용자 ID      |    O     |
| password        | string | 사용자 비밀번호    |    O     |
| confirmPassword | string | 사용자 비밀번호 확인 |    O     |

### Success Response

```
HTTP/1.1 201 Created
Content-Type: application/json
{
  "message": "회원가입 성공",
  "data": "test11"
}
```

### Fail Response

- 이미 존재하는 `username`일 경우

```
HTTP/1.1 409 Conflict
Content-Type: application/json
{
  "message": "이미 존재하는 계정입니다.",
  "error": "Conflict",
  "statusCode": 409
}
```

- 비밀번호가 10자 미만일 경우

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
  "message": [
    "비밀번호는 10자 이상이여야 합니다."
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```

- 비밀번호를 숫자, 문자, 특수문자 중 2가지 미만을 사용했을 경우

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
  "message": "비밀번호는 숫자, 문자, 특수문자 중 2가지 이상을 포함해야 합니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

- 비밀번호에 3회 이상 연속되는 문자 사용하는 경우

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
  "message": "비밀번호는 3회 이상 연속되는 문자 사용은 불가능합니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

- 비밀번호와 비밀번호 확인이 일치하지 않을 경우

```
HTTP/1.1 409 Conflict
Content-Type: application/json
{
  "message": "비밀번호와 비밀번호 확인이 일치하지 않습니다.",
  "error": "Conflict",
  "statusCode": 409
}
```

## 사용자 로그인

- 사용자 ID, 비밀번호를 통해 `JWT` 토큰을 발급받은 후 `로그인`한다.

### URL

```
POST /auth/sign-in
```

### Request Body

| Name     |  Type  | Description | Required |
|----------|:------:|-------------|:--------:|
| username | string | 사용자 ID      |    O     |
| password | string | 사용자 비밀번호    |    O     |

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "로그인 성공",
  "data": {
    "id": 1,
    "username": "test11"
  }
}
```

### Fail Response

- 비밀번호가 일치하지 않은 경우

```
HTTP/1.1 401 Unauthorized
Content-Type: application/json
{
  "message": "비밀번호가 일치하지 않습니다.",
  "error": "Unauthorized",
  "statusCode": 401
}
```

- 존재하지 않는 `username`일 경우

```
HTTP/1.1 401 Unauthorized
Content-Type: application/json
{
  "message": "존재하지 않는 계정입니다.",
  "error": "Unauthorized",
  "statusCode": 401
}
```

## 사용자 점심 추천 여부 업데이트

- 사용자 `점심 추천 여부`를 업데이트한다.

### URL

```
PATCH /users/recommendation
Cookie: accessToken={JWT_TOKEN}
```

### Request Body

| Name          |  Type  | Description | Required |
|---------------|:------:|-------------|:--------:|
| isRecommended | string | 점심 추천 여부    |    O     |

### Success Response

```
HTTP/1.1 200 OK
Content-Type: application/json
{
  "message": "회원정보 갱신 성공",
  "data": {
    "id": 4,
    "isRecommended": true
  }
}
```

### Fail Response

- 점심 추천 여부가 비어있을 경우

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
  "message": [
    "점심 추천 여부를 확인할 수 없습니다."
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```

- 업데이트에 실패할 경우

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
  "message": "사용자 업데이트에 실패하였습니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

## 사용자 위치 업데이트

- 사용자의 `위치`를 업데이트한다.

### URL

```
PATCH /users/location
Cookie: accessToken={JWT_TOKEN}
```

### Request Body

| Name      |  Type  | Description | Required |
|-----------|:------:|-------------|:--------:|
| latitude  | number | 위도          |    O     |
| longitude | number | 경도          |    O     |

### Success Response

```
HTTP/1.1 200 OK
Content-Type: application/json
{
  "message": "사용자 정보 갱신 성공",
  "data": {
    "id": 1,
    "latitude": 127.4,
    "longitude": 37.1
  }
}
```

### Fail Response

- 현재 위치를 찾을 수 없는 경우

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
  "message": [
    "현재 좌표를 찾을 수 없습니다."
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```

- 업데이트에 실패할 경우

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
  "message": "사용자 업데이트에 실패하였습니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

## 사용자 정보

- 사용자의 정보를 확인할 수 있다.

### URL

```
PATCH /users/me
Cookie: accessToken={JWT_TOKEN}
```

### Request Body

| Name | Type | Description | Required |
|------|:----:|-------------|:--------:|
| req  | any  | JWT 요청 토큰   |    O     |

### Success Response

```
HTTP/1.1 200 OK
Content-Type: application/json
{
  "message": "사용자 정보 조회 성공",
  "data": {
    "id": 1,
    "username": "test11",
    "isRecommended": true,
    "latitude": 127.4,
    "longitude": 37.1
  }
}
```

### Fail Response

- 존재하지 않는 `{id}`일 경우

```
HTTP/1.1 401 Unauthorized
Content-Type: application/json
{
  "message": "존재하지 않는 계정입니다.",
  "error": "Unauthorized",
  "statusCode": 401
}
```

# 시군구

## 시군구 목록 조회

- 시군구 목록을 조회할 수 있다.

### URL

```
GET /cities
Cookie: accessToken={JWT_TOKEN}
```

### Success Response

```
HTTP/1.1 200 OK
Content-Type: application/json
{
  "message": "시군구 목록 조회",
  "data": [
    {
      "city": "강원",
      "district": "강릉시",
      "latitude": "37.74913611",
      "longitude": "128.8784972"
    },
    {
      "city": "강원",
      "district": "고성군",
      "latitude": "38.37796111",
      "longitude": "128.4701639"
    },
    ...
  ]
}
```

### Fail Response

- 시군구 캐시 데이터가 존재하지 않을 경우

```
HTTP/1.1 401 Not Found
Content-Type: application/json
{
  "message": "시군구 정보를 가져올 수 없습니다.",
  "error": "Not Found",
  "statusCode": 404
}
```

# 맛집

## 맛집 목록 조회

- 사용자 위도/경도를 기반으로 주변 맛집 리스트를 조회한다.
    - 검색어, 거리 설정을 통한 맛집 리스트 조회
    - 거리순, 평점순으로 정렬 가능

### URL

```
GET /restaurants
Cookie: accessToken={JWT_TOKEN}
```

### Request Query

| Name      |  Type  | Description                    | Required |
|-----------|:------:|--------------------------------|:--------:|
| lat       | number | 위도                             |    O     |
| lon       | number | 경도                             |    O     |
| range     | number | 거리                             |    O     |
| sortBy    | string | 정렬 종류    (default: 'distance') |    X     |
| orderBy   | string | 정렬 방식    (default: 'ASC')      |    X     |
| search    | string | 검색어                            |    X     |
| pageCount | number | 페이지 당 개수 (default: 10)         |    X     |
| page      | number | 페이지 (default: 1)               |    X     |

### Success Response

```
HTTP/1.1 200 OK
Content-Type: application/json
{
  "message": "맛집 목록 조회 성공",
  "data": [
    {
      "id": "1",
      "placeName": "마니또김밥",
      "latitude": 127.0619018628,
      "longitude": 37.2351254448,
      "business_type": "김밥(도시락)",
      "business_state": 1,
      "road_name_address": "경기도 화성시 반월동 869 현대프라자 112호",
      "city_name": "화성시 ",
      "view_count": "0",
      "total_rating": 4.5,
      "distance": 0
    }
  ]
}
```

### Fail Response

- 현재 위치를 찾을 수 없는 경우

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
  "message": "현재 좌표를 찾을 수 없습니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

## 맛집 상세 조회

* 하나의 맛집에 대한 상세 정보를 전부 가져오고 맛집에 연결된 리뷰까지 불러온다.

### URL

```
GET /restaurants/{id}
Cookie: accessToken={JWT_TOKEN}
```

### Success Response

```
HTTP/1.1 200 OK
Content-Type: application/json
{
  message: "맛집 상세 정보 불러오기 성공",  
  data: {
    "id": 2,
    "placeName": "이름2",
    "businessType": "타입2",
    "businessState": true,
    "roadNameAddress": "ㅇㅇㅇ",
    "cityName": "ㅇㅇㅇ",
    "latitude": 0,
    "longitude": 0,
    "totalRating": 0,
    "reviews": [
      {
        "id": 3,
        "rating": 5,
        "content": "ㅇㅇ",
        "createdAt": "2023-11-05T16:20:51.000Z",
        "user": {
          "id": 1,
          "username": "username1"
        }
      }
    ],
    "viewCount": 104
  }
}
```

### Fail Response

- 해당 `{id}`의 맛집이 존재하지 않음

```
HTTP/1.1 404 Not Found
Content-Type: application/json
{
  "message": "음식점이 존재하지 않습니다.",
  "error": "Not Found",
  "statusCode": 404
}
```

## 평가 생성

- `{id}`에 해당하는 맛집에 대한 평가가 생성된다.
- 해당 맛집의 총평점이 함께 업데이트 된다.

### URL

```
POST /restaurants/{id}/review
Cookie: accessToken={JWT_TOKEN}
```

### Request  Body

| Name    | Type   | Description | Required |
|---------|--------|-------------|:--------:|
| rating  | number | 평가 점수       |    O     |
| content | string | 평가 내용       |    O     |

### Success Response

```
HTTP/1.1 201 OK
Content-Type: application/json
{
  "message": "리뷰 생성 성공."
}
```

### Fail Response

- rating 값이 1 ~ 5 사이 값이 아님

```
HTTP/1.1 400 Bad Request
{
  "message": [
    "rating must not be greater than 5"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```

- rating 값이 정수가 아님

```
HTTP/1.1 400 Bad Request
{
  "message": [
    "rating must be an integer number"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```
