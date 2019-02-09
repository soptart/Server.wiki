## 로그인

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | /externalLogin| 카카오 로그인    |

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

#### 로그인 성공

```
{
    "status": 200,
    "message": "로그인 성공",
    "data": {
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJEb0lUU09QVCIsInVzZXJfaWR4IjoxLCJleHAiOjE1NDkxNzUyMTh9.pw9l6DZ3ihePbkR-BPlfQTZzrOGWpfzoSMTfu7SB4QQ"
    }
}