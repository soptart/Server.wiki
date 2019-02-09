## 로그인

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | /users/external| 카카오 회원가입    |

### 요청 헤더

```
Content-Type: application/json
```

#### loginType 설명
Kakao = 1,
Naver = 2

### 요청 바디

```
{
	"accessToken":"dsaufoiasdwtdsa",
	"loginType":1
}

```

### 응답 바디

#### 회원가입 성공

```
{
    "status": 201,
    "message": "회원가입 성공",
    "data": null
}