# 회원
## 가입
`POST /users`  
`return User`

## 정보 수정
`PUT /users/{id}`  
`return Long`

## 탈퇴
`DELETE /users/{id}`  
`return Long`

## 로그인
`POST /users/login`  
`return string`


***

# 게시물
## 작성
`POST /posts`  
`return Post`

## 수정
`PUT /posts/{id}`  
`return Long`

## 삭제
`DELETE /posts/{id}`  
`return Long`

## 목록
`GET /posts`  
`return List<Post>`

## 상세
`GET /posts/{id}`  
`return Post`

## 댓글 작성
`POST /answers`  
`return Answer`

## 댓글 수정
`PUT /answers/{id}`  
`return Long`

## 댓글 삭제
`DELETE /answers/{id}`  
`return Long`

## 댓글 목록
`GET /answers`  
`return List<Answer>`