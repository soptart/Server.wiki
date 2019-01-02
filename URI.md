## Login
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
| Get    | /artworks                                                  | 작품 전체 조회 /최신순 |
| Get    | /artworks?size={work_size}&category={category}&form={form} | 작품 필터 검색         |
| Get    | /artworks/{a_idx}                                      | 작품 별 상세보기       |
| Get    | /artworks/{a_idx}/purchase                             | 구매 페이지            |
| Post   | /artworks                                                  | 작품 내용 업로드       |
| Put    | /artworks/{a_idx}                                      | 작품 내용 수정         |
| Delete | /artworks/{a_idx}                                      | 작품 삭제              |
| Get    | /artworks/{a_idx}/likes                       | 작품 좋아요 조회     |
| Post    | /artworks/{a_idx}/likes/{u_idx}                        | 작품 좋아요/취소     |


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

## Notice
| 메소드 | 경로                          | 설명                                |
| ------ | ----------------------------- | ----------------------------------- |
| Get    | /notices/buys/{user_idx}       | 구매 내역 조회                     |
| Get    | /notices/sells/{user_idx}       | 판매 내역 조회           |
| Delete   | /notices/{purchase_idx}/users/{user_idx}  | 구매 환불            |
| Post   | /notices/buys/{purchase_idx}/comments/{user_idx}    | 후기 작성            |
| Get   | /notices/displays/users/{user_idx}    | 전시내역           |

## Comments
| 메소드 | 경로                          | 설명                                |
| ------ | ----------------------------- | ----------------------------------- |
| Get    | /comments/{a_idx}       | 특정 작품 모든 댓글 조회                     |
| Post    | /comments       | 특정 미술작품에 댓글 작성        |
| Put   | /comments/{u_idx}  | 특정 미술작품에 댓글 수정            |
| Delete   | /comments   | 특정 미술작품에 대한 댓글 삭제          |
