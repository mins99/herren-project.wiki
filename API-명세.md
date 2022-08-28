# 샵
## 등록
```java
POST /api/v1/shops
```
+ Request
```json
{
    "shopName" : "헤어샵",
    "bizNumber" : "123-4567",
    "phoneNumber" : "010-1122-3344",
    "kakaoId" : "kakao@kakao.com"
}
```
+ Response
```http
SUCCESS
/api/v1/shops/{id}
```
```json
FAIL
// 1. shopName이 없는 경우
{
    "timestamp": "2022-08-29T01:16:12.167699",
    "status": 400,
    "error": "BAD_REQUEST",
    "code": "BAD_REQUEST",
    "message": "상호명은 비워둘 수 없습니다."
}

// 2. bizNumber가 없는 경우
{
    "timestamp": "2022-08-29T01:16:59.28805",
    "status": 400,
    "error": "BAD_REQUEST",
    "code": "BAD_REQUEST",
    "message": "사업자번호는 비워둘 수 없습니다."
}

// 3. 연락처가 없는 경우
{
    "timestamp": "2022-08-29T01:18:11.279367",
    "status": 400,
    "error": "BAD_REQUEST",
    "code": "BAD_REQUEST",
    "message": "연락처는 비워둘 수 없습니다."
}

// 4. 사업자번호가 중복되는 경우
{
    "timestamp": "2022-08-29T01:29:19.510061",
    "status": 409,
    "error": "CONFLICT",
    "code": "DUPLICATE_BIZ_INFO",
    "message": "사업자 번호가 중복됩니다."
}
```

## 조회
```java
GET /api/v1/shops/1
```
+ Response
```http
SUCCESS
{
    "id": 1,
    "shopName": "헤어샵",
    "bizNumber": "123-4567",
    "phoneNumber": "010-1111-1111",
    "kakaoId": null,
    "staff": []
}
```
```http
FAIL
{
    "timestamp": "2022-08-29T01:21:59.324656",
    "status": 404,
    "error": "NOT_FOUND",
    "code": "SHOP_NOT_FOUND",
    "message": "존재하지 않는 샵입니다."
}
```

## 삭제
```java
DELETE /api/v1/shops/{id}
```

## 샵에 직원 등록
```java
PUT /api/v1/shops/{shopId}/employee/{employeeId}
```
+ Response
```http
FAIL
// 1. 샵이 존재하지 않는 경우
{
    "timestamp": "2022-08-29T01:27:08.617678",
    "status": 404,
    "error": "NOT_FOUND",
    "code": "SHOP_NOT_FOUND",
    "message": "존재하지 않는 샵입니다."
}

// 2. 직원이 존재하지 않는 경우
{
    "timestamp": "2022-08-29T01:27:28.996624",
    "status": 404,
    "error": "NOT_FOUND",
    "code": "EMPLOYEE_NOT_FOUND",
    "message": "존재하지 않는 직원입니다."
}

// 3. 직원이 특정 샵에 이미 등록되어 있는 경우
{
    "timestamp": "2022-08-29T01:28:28.132306",
    "status": 409,
    "error": "CONFLICT",
    "code": "DUPLICATE_SHOP_INFO",
    "message": "직원의 샵 정보가 이미 있습니다."
}
```

# 직원
## 등록
```java
POST /api/v1/staff
```
+ Request
```json
{
    "name" : "김직원",
    "phoneNumber" : "010-9876-5432",
    "kakaoId" : "staffKim@kakao.com"
}
```
+ Response
```java
SUCCESS
/api/v1/staff/{id}
```
```http
FAIL
// 1. name이 없는 경우
{
    "timestamp": "2022-08-29T01:24:37.842806",
    "status": 400,
    "error": "BAD_REQUEST",
    "code": "BAD_REQUEST",
    "message": "이름은 비워둘 수 없습니다."
}
// 2. phoneNumber이 없는 경우
{
    "timestamp": "2022-08-29T01:25:14.335611",
    "status": 400,
    "error": "BAD_REQUEST",
    "code": "BAD_REQUEST",
    "message": "연락처는 비워둘 수 없습니다."
}
```