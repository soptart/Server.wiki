## 특정 미술작품에 댓글 작성 (/comments)

| 메소드 | 경로                   | 설명                        |
| ------ | ---------------------- | --------------------------- |
| Post    | /comments | 특정 미술작품에 댓글 작성        |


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