### 1. 주소 뒤, 도메인을 우선 붙이도록 한다.

- 도메인 = DB 테이블

주소/도메인/…

### 2. 도메인에 대해 복수를 사용한다.

- GET /user/123 (x)
- GET /users/123 (o)

```jsx
GET /users <-> users 리스트 조회
POST /users <-> users.push(data)
GET /users/12 <-> select * from users where id = 12;
```

### 3. 명사를 사용한다. (동사x)

- 동사보다는 명사를 사용해 api 를 더 깔끔하게 관리한다.

```jsx
GET /getUsers (x) --> GET /users (o)
POST /createNewUser (x) --> POST /users (o)
GET /getAccountsOfUserByUserId/123 (x) --> GET /users/123/accounts (o)
```

### 4. 하이픈(-) 을 사용한다.

- 주소에서 표현하는 리소스가 길어지는 경우, 하이픈(-) 을 이용해 구분해 가독성을 높이도록 한다.

```jsx
GET /device-management/managed-devices 
```

### 5. pathvariable에는 camel case를 사용한다.

```jsx
GET /users/{userId}
```

### 6. 소문자를 사용한다.

- URI 경로에서는 대문자보다는 소문자를 사용한다.

### 7. 컬렉션 필터링은 URL 쿼리를 통해 구현한다.

- where name = ? 처럼 필터링이 필요한 경우, 새로운 API 생성 보다는 URL 쿼리를 통해 필터링할 수 있도록 한다.

```jsx
GET /users?region=ko
GET /users?gender=female
GET /users?region=ko&gender=female
```