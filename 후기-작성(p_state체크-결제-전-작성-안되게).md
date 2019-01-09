
### 후기 작성

| 메소드 | 경로                    | 설명                  |
| ------ | ----------------------- | --------------------- |
| POST    | /notices/buys/{p_idx}          | 후기 작성   |

### 요청헤더 
~~~
Authorization : token

~~~

### RequestBody

```json
{
      "p_comment" : "hi hi"
}
```

#### 응답 바디

#### 댓글 작성 성공시
```json
{
    "status": 200,
    "message": "댓글 작성 성공",
    "data": null
}
```

#### 해당 후기를 미입력시
```
{
    "status": 404,
    "message": "댓글 작성 실패",
    "data": null
}
```

#### 후기를 쓸 권한이 없는 경우
```json
{
    "status": 401,
    "message": "인증 실패",
    "data": null
}
```

#### 서버 내부 에러
```json
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```