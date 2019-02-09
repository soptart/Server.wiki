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
```

#### 로그인 실패(아직 이 카카오 계정으로 아투에 가입한 회원이 없음)
```
{
    "status": 404,
    "message": "로그인 실패",
    "len": 0,
    "data": null
}
```

#### 로그인 실패(카카오 액세스 토큰으로 카카오 Id를 받을 수 없음)
```
{
    "status": 400,
    "message": "로그인 실패",
    "len": 0,
    "data": null
}
```