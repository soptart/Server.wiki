## 전시회 관람 (/displays/{display_idx})

| 메소드 | 경로                   | 설명                        |
| ------ | ---------------------- | --------------------------- |
| Get    | /display/{display_idx} | 전시장 입장                 |


### 요청헤더 
~~~
Authorization : token
~~~


### 응답바디
```json
{
    "status": 200,
    "message": "전시 입장 성공",
    "data": {
        "d_idx": 1,
        "d_sdateNow": "2018-12-28",
        "d_edateNow": "2019-02-28",
        "d_sdateApply": "2018-11-01",
        "d_edateApply": "2018-12-01",
        "d_repimg_url": "a",
        "d_titleImg_url": "a",
        "d_mainImg_url": "a",
        "d_title": "네가 그리는 자유展",
        "subTitle": null,
        "d_longDetail": "남의 시선, 행동 때문에 자유로웠지 못했던 나는 자유롭다라고 말하고 싶던 겉으로만 자유로웠던, 모든걸 벗어 던지고 자유롭고 싶었던 모습을 표현한다. 자유로운 붓터치나 자유를 설명한다.",
        "d_shortDetail": "이제 모든걸 벗어 번지고 자유를 표현하고 싶다.",
        "isNow": 0
    }
}
```


| 변수 | 타입                   | 설명                        |
| ------ | -------------------| --------------------------- |
| d_idx  | int               | 전시장 인덱스            |
| d_sdateNow  | Date              | 전시 시작 날짜           |
| d_edateNow  | Date              | 전시 마지막 날짜           |
| d_sdateApply  | Date            | 전시 신청 시작 날짜         |
| d_edateApply  | Date               | 전시 신청 마지막 날짜           |
| d_repimg_url  | String            | 대표이미지 - 디자이너가 만든 이미지 (전시이름, 날짜, d_mainImg_url) |
| d_titleImg_url  | String               | 텍스트이미지            |
| d_mainImg_url  | String               | 이미지           |
| d_title  | String               | 전시 타이틀            |
| subTitle  | String               | 전시 부타이틀            |
| d_longDetail  | String               | 전시장 입장시 나타나는 글     |
| d_shortDetail  | String               | 전시 신청시 나타나는 글   |
| isNow  |  int        |  1- 전시 중인 전시, 0- 신청 중인 전시 |




#### display가 존재하지 않을 경우
```json
{
    "status": 404,
    "message": "컨텐츠가 존재하지 않습니다.",
    "data": null
}
```

```json
{
    "status": 404,
    "message": "컨텐츠가 존재하지 않습니다.",
    "data": null
}
```