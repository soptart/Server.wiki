# URI

## Home

| 메소드 | 경로                      | 설명                  |
| ------ | ------------------------- | --------------------- |
| Get    | /today                    | 오늘의 작품           |
| Get    | /themes                   | 테마에 따른 작품 조회 |
| Get    | /themes/details/{t_idx} | 특정 테마 상세 조회   |



## Artworks

| 메소드 | 경로                                                         | 설명                   |
| ------ | ------------------------------------------------------------ | ---------------------- |
| Get    | /artworks                                                    | 작품 전체 조회 /최신순 |
| Get    | /artworks?size={artworks_size}&category={a_category}&form={a_form} | 작품 필터 검색         |
| Get    | /artworks/{a_idx}                                            | 작품 별 상세보기       |
| Get    | /artwork/{a_idx}/purchase                                    | 구매 페이지            |
| Post   | /artwork                                                     | 작품 내용 업로드       |
| Put    | /artworks/{a_idx}                                            | 작품 내용 수정         |
| Delete | /artworks/{a_idx}                                            | 작품 삭제              |



## Displays

| 메소드 | 경로                              | 설명                       |
| ------ | --------------------------------- | -------------------------- |
| Get    | /displays                         | 전시 메인 - 모든 전시 조회 |
| Get    | /displays/{display_idx}           | 전시장 입장                |
| Get    | /discontents/{display_idx}        | 전시관람                   |
| Get    | /discontents/application          | 전시신청서                 |
| Post   | /discontents                      | 전시신청                   |
| Delete | /discontents/{displaycontent_idx} | 전시신청 취소              |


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