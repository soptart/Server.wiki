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
	"u_type": 1
        "u_email" : "winnery93@gmail.com" // 미입력시 공백으로 프로필에 삽입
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

#### 토큰 값 오류

```
{
    "status": 404,
    "message": "회원을 찾을 수 없습니다.",
    "len": 0,
    "data": null
}