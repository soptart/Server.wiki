### 테마 상세보기 조회
| 메소드 | 경로                    | 설명                  |
| ------ | ----------------------- | --------------------- |
| Get    | /themes/details/{t_idx}?a_idx=127 | 특정 테마 상세 조회(48개씩)   |

#### 요청 예시
```json
requestParam
{
	"a_idx":127
}
```


#### 응답 바디

##### 작품 조회

```
{
    "status": 200,
    "message": "모든 컨텐츠 조회 성공",
    "data": [
        {
            "a_idx": 5,
            "pic_url": "img1.png"
        },
        {
            "a_idx": 30,
            "pic_url": "img2.png"
        }
    ]
}
```
##### 컨텐츠가 없을 때

```
{
    "status": 404,
    "message": "컨텐츠가 존재하지 않습니다.",
    "data": null
}
```

##### INTERNAL SERVER ERROR

```
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```