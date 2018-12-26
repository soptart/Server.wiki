# Display 

## 전시회 조회 (/display)

| 메소드 | 경로                   | 설명                        |
| ------ | ---------------------- | --------------------------- |
| Get    | /display               | 전시 메인              |

### 요청헤더 
~~~
Content-Type : application/json
Authorization : eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJkYXlvdW5nIiwidXNlcl9pZHgiOjMzfQ.mMSvTbd8vBaLG_sIVeZdqa2A7l6eBLdDMch2VQro2R4
~~~
### 응답바디




## 전시회 관람 (/display/{display_idx})

| 메소드 | 경로                   | 설명                        |
| ------ | ---------------------- | --------------------------- |
| Get    | /display/{display_idx} | 전시회 관람                 |

## 전시회 등록 (/display )

| 메소드 | 경로                   | 설명                        |
| ------ | ---------------------- | --------------------------- |
| Post   | /display               | 전시회 등록 (우선순위 낮음) |


## 전시회 수정 (/display/{display_idx})

| 메소드 | 경로                   | 설명                        |
| ------ | ---------------------- | --------------------------- |
| Put    | /display/{display_idx} | 전시회 수정 (우선순위 낮음) |


## 전시회 삭제 (/display/{display_idx})

| 메소드 | 경로                   | 설명                        |
| ------ | ---------------------- | --------------------------- |
| Delete | /display/{display_idx} | 전시회 삭제 (우선순위 낮음) |