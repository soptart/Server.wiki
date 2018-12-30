# URI

* [로그인](https://github.com/soptart/Server/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8)
* [알림]
* 홈
  * [오늘의 작품 조회](https://github.com/soptart/Server/wiki/%EC%98%A4%EB%8A%98%EC%9D%98-%EC%9E%91%EA%B0%80-%EC%A1%B0%ED%9A%8C)
  * [테마의 따른 작품 조회](https://github.com/soptart/Server/wiki/%ED%85%8C%EB%A7%88-%EC%A1%B0%ED%9A%8C)
  * [특정 테마 상세 조회](https://github.com/soptart/Server/wiki/%ED%85%8C%EB%A7%88-%EC%83%81%EC%84%B8%ED%8E%98%EC%9D%B4%EC%A7%80-t_idx%EB%A1%9C-%EC%A1%B0%ED%9A%8C)
* 작품 
  * [작품 전체 조회 /최신순]
  * [작품 필터 검색]
  * [작품 별 상세보기]
  * [구매 페이지]
  * [작품 내용 업로드]
  * [작품 내용 수정]
  * [작품 삭제]
  * [작품 좋아요/취소]

* 전시 
  * [전시 메인 - 모든 전시 조회](https://github.com/soptart/Server/wiki/%EC%A0%84%EC%8B%9C%ED%9A%8C-%EC%A1%B0%ED%9A%8C)
  * [전시장 입장](https://github.com/soptart/Server/wiki/%EC%A0%84%EC%8B%9C%ED%9A%8C-idx%EB%A1%9C-%EC%A1%B0%ED%9A%8C)
  * [전시관람](https://github.com/soptart/Server/wiki/%EC%A0%84%EC%8B%9C%EA%B4%80%EB%9E%8C)
  * [전시신청서](https://github.com/soptart/Server/wiki/%EC%A0%84%EC%8B%9C-%EC%8B%A0%EC%B2%AD%EC%84%9C-%EC%A1%B0%ED%9A%8C)
  * [전시신청](https://github.com/soptart/Server/wiki/%EC%A0%84%EC%8B%9C%EC%8B%A0%EC%B2%AD)
  * [전시신청 취소](https://github.com/soptart/Server/wiki/%EC%A0%84%EC%8B%9C%EC%8B%A0%EC%B2%AD-%EC%B7%A8%EC%86%8C)
* 마이페이지
  * [개인 작품 조회](https://github.com/soptart/Server/wiki/%ED%9A%8C%EC%9B%90-%EA%B0%9C%EC%9D%B8-%EC%9E%91%ED%92%88-%EC%A1%B0%ED%9A%8C)
  * [좋아요 한 작품 목록 조회](https://github.com/soptart/Server/wiki/%ED%9A%8C%EC%9B%90-%EC%A0%80%EC%9E%A5-%EA%B7%B8%EB%A6%BC-%EC%A1%B0%ED%9A%8C)
  * [내 작품 구매 현황 조회](https://github.com/soptart/Server/wiki/%ED%9A%8C%EC%9B%90-%EA%B5%AC%EB%A7%A4-%ED%8C%90%EB%A7%A4-%EC%9E%91%ED%92%88-%EC%A1%B0%ED%9A%8C)
  * [내 거래 작품 리뷰 조회](https://github.com/soptart/Server/wiki/%ED%9A%8C%EC%9B%90-%ED%9B%84%EA%B8%B0-%EC%A1%B0%ED%9A%8C)
  * [회원 가입](https://github.com/soptart/Server/wiki/%ED%9A%8C%EC%9B%90-%EA%B0%80%EC%9E%85)
  * [유저 소개란 조회](https://github.com/soptart/Server/wiki/%ED%9A%8C%EC%9B%90-%EC%86%8C%EA%B0%9C-%EC%A1%B0%ED%9A%8C)
  * [유저 소개란 삽입/수정](https://github.com/soptart/Server/wiki/%ED%9A%8C%EC%9B%90-%EC%86%8C%EA%B0%9C-%EC%88%98%EC%A0%95)







## [Login](https://github.com/soptart/Server/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8)

| 메소드 | 경로   | 설명   |
| ------ | ------ | ------ |
| Post   | /login  | 로그인 |

## Alarm

| 메소드 | 경로   | 설명         |
| ------ | ------ | ------------ |
| Get    | /alarm | 날짜 별 알람 |

## Home

| 메소드 | 경로                            | 설명                  |
| ------ | ------------------------------- | --------------------- |
| Get    | /today                          | 오늘의 작품           |
| Get    | /themes                         | 테마에 따른 작품 조회 |
| Get    | /themes/details?tag={short_tag} | 특정 테마 상세 조회   |



## Artworks

| 메소드 | 경로                                                    | 설명                   |
| ------ | ------------------------------------------------------- | ---------------------- |
| Get    | /works                                                  | 작품 전체 조회 /최신순 |
| Get    | /works?size={work_size}&category={category}&form={form} | 작품 필터 검색         |
| Get    | /works/{works_idx}                                      | 작품 별 상세보기       |
| Get    | /works/{works_idx}/purchase                             | 구매 페이지            |
| Post   | /works                                                  | 작품 내용 업로드       |
| Put    | /works/{works_idx}                                      | 작품 내용 수정         |
| Delete | /works/{works_idx}                                      | 작품 삭제              |
| Get    | /works/{works_idx}/likes/{u_idx}                        | 작품 좋아요/취소       |


## Display

| 메소드 | 경로                              | 설명                       |
| ------ | --------------------------------- | -------------------------- |
| Get    | /displays                         | 전시 메인 - 모든 전시 조회 |
| Get    | /displays/{display_idx}           | 전시장 입장                |
| Get    | /discontents/{display_idx}        | 전시관람                   |
| Get    | /discontents/apply                | 전시신청서                 |
| Post   | /discontents                      | 전시신청                   |
| Delete | /discontents/{displayContent_idx} | 전시신청 취소              |



## User

| 메소드 | 경로                          | 설명                                |
| ------ | ----------------------------- | ----------------------------------- |
| Get    | /users/{user_idx}             | 개인 작품 조회                      |
| Get    | /users/{user_idx}/likes       | 좋아요 한 작품 목록 조회            |
| Get    | /users/{user_idx}/purchase    | 내 작품 구매 현황 조회              |
| Get    | /users/{user_idx}/review      | 내 거래 작품 리뷰 조회              |
| Post   | /users                        | 회원 가입                           |
| Get    | /users/{user_idx}/description | 유저 소개란 조회                    |
| Post   | /users/{user_idx}/description | 유저 소개란 삽입/수정               |
| Get    | /users/faq                    | 자주 묻는 질문 답변 / 이용약관 소개 |