>📚 explore
- URL :/expore

> 🔒 로그인
- URL: /login
1. 임시비밀번호 발급 /auth/email
2. 비밀번호 초기화 /auth/pwd

> 🔓 로그아웃
- URL: /logout

> 🔐 회원가입
- URL: /signup
1. 유저네임 중복 검사 /auth/username

> access token 재발급
- URL: /auth/token

> 프로필 조회
- URL: /profile

> 프로필 삭제
- URL: /profile

> 프로필 수정
- URL: /profile/username
- URL: /profile/pwd
```js
Content-Type: application/json
{
  pwd:
  newPwd1:
  newPwd2:
}
```
- URL: /profile/gitRepo
- URL: /profile/company

> 🏡 홈 
- 전체 조회
- 콜렉트 페이지 홈화면에서 조회될 전체 데이터를 응답한다.
- URL: /collect
- METHOD: GET
```js
Response
Status: 200 OK
Content-Type: application/json
{
   categories: [{
      id: 13,
      title: "Network",
      bookmarks: [{
         id: 1,
         bookmarkId: 13
         text: "what is the difference between http and https",
         url:"https://www.google.com"
         importance: 0
         color:#f24626
         visitCounts:0
         position: 1, // 카드 위치 순서
      }, {
         id: 2,
         bookmarkId: 13
         text: "response codes",
         url:"https://app.gitbook.com/@recollect/s/recollect-final/#reset-password"
         importance: 1
         color:#f24626
         visitCounts:0
         position: 2, 
      }]
   }, {
      id: 24,
      title: "Nginx",
      bookmarks: [{
         id: 3, 
         bookmarkId: 24
         text: "nginx documents",
         url:"http://nginx.org/en/docs/varindex.html"
         importance: 1
         color:#f24626
         visitCounts:0
         position: 3, 
      }, {
         id: 4,
         bookmarkId: 24
         text: "nginx reverse proxy",
         url:https://blog.webf.zone/ultimate-guide-to-http-cookies-2aa3e083dbae"
         importance: 1
         color:#f24626
         visitCounts:0
         position: 4, 
      }]
   }]
}
```
> 🗂 카테고리

> 카테고리 수정
- URL: /category
- METHOD: PUT

> 카테고리 삭제
- URL: /category/:id
- METHOD: DELETE

🏷 북마크
> 북마크 추가
- URL: /bookmark
- METHOD: POST

#### Request
```js
Content-Type: application/json
{
    category: NGINX,
    text: "nginx reverse proxy",
    url:https://blog.webf.zone/ultimate-guide-to-http-cookies-2aa3e083dbae"
    importance: 1
    color:#f24626
}
```
#### Response
```js
Status: 201 Created
Content-Type: application/json
{
   status: "success",
   id: 1, // 추가된 북마크 아이디 
   position: 3, //북마크 위치 순서
}
```
> 북마크 visitCount 추가
- URL: /bookmarks/:id
- METHOD: PATCH

> 북마크 수정
- URL: /bookmarks/:id
- METHOD: PUT
```js
Request
Content-Type: application/json
{
    categoryId: 1,
    text: "nginx reverse proxy",
    url:https://blog.webf.zone/ultimate-guide-to-http-cookies-2aa3e083dbae",
    importance: 1,
    color:#f24626,
    visitCounts:0
}
```
Response
Status: 204

> 북마크 포지션 한개 수정: 카테고리의 맨 마지막으로 이동되는 경우
- position을 가장 큰 값으로 바꿔주는 API -> 따라서 조회시 최하단에 출력되게 된다.
- URL: /bookmarks/:id/position
- METHOD: PATCH
```js
Request
Content-Type: application/json
{
   categoryId: 1
}
```
Response
Status: 204 

> 북마크 포지션 전체 수정
- dragNo의 position을 dropNo의 position으로 바꿔준 뒤, 하위 카드들의 모든 position을 1씩 더하는 API
- URL: /bookmarks/:dragId/:dropId/position
- METHOD: PATCH

Request
```js
Content-Type: application/json
{
   categoryId: 1
}
```
Response
Status: 204 

> 북마크 삭제
- URL: /bookmakrs/:id
- METHOD: DELETE

Response
Status: 204 

> 🚫 에러 응답 404
1. 존재하지 않는 URL에 접근했을 때
2. 존재하지 않는 데이터에게 CRUD를 시도할 때 등
```js
Status: 404 Not Found
Content-Type: application/json
{
   status: "error"
   message: "failed"
}
```