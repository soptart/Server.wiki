## 특정 미술작품에 댓글 수정 (/comments/{u_idx})

| 메소드 | 경로                   | 설명                        |
| ------ | ---------------------- | --------------------------- |
| Put    | /comments | 특정 미술작품에 댓글 수정 |


### 요청헤더 
~~~
Authorization : token
~~~

| 변수 | 타입                   | 설명                        |
| ------ | -------------------| --------------------------- |
| c_idx| int               | 댓글 고유 인덱스 (pk)      |
| c_content| String| 댓글 내용           |
| c_date| Date| 댓글 작성 날짜시간           |
| u_idx| int| 댓글 작성 idx         |
| a_idx| int| 작품 idx           |
| auth| boolean| 권한 체크 |


### 응답바디(댓글 작성 성공)

```json
{
    "status": 201,
    "message": "댓글 작성 성공",
    "data": null
}
```

### 응답바디(댓글 수정 성공)

```json
{
    "status": 401,
    "message": "유저가 쓴 댓글이 없음",
    "data": null
}
```

#### 권한이 없을 경우(토큰과 유저인덱스 불일치)

```json
{
    "status": 404,
    "message": "인증 실패",
    "data": null
}
```

#### 권한이 없을 경우(토큰과 유저인덱스 불일치)

```json
{
    "status": 401,
    "message": "인증 실패",
    "data": null
}
```

#### BAD REQUEST (c_content, u_idx, a_idx 중 하나 이상이 입력 안 됨)

```json
{
    "status": 400,
    "message": "댓글 수정 실패",
    "data": null
}
```