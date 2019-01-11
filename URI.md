## Login
| 메소드 | 경로   | 설명   |
| ------ | ------ | ------ |
| Post   | /login  | 로그인 |


## Home

| 메소드 | 경로                            | 설명                  |
| ------ | ------------------------------- | --------------------- |
| Get    | /today                          | 오늘의 작품           |
| Get    | /themes                         | 테마에 따른 작품 조회 |
| Get    | /themes/details/{t_idx}  | 특정 테마 상세 조회   |



## Artworks

| 메소드 | 경로                                                    | 설명                   |
| ------ | ------------------------------------------------------- | ---------------------- |
| Get    | /artworks/load/{a_idx}                                | 미술작품 전체 불러오기(15개씩) |
| Get    | /artworksmini/load/{a_idx} | 미술작품 전체 인덱스랑 url만 불러오기(15개씩)         |
| Get    | /artworks                                      | 작품 전체 불러오기       |
| Get    | /artworksmini                             |미술작품 전체 인덱스랑 url만 불러오기         |
| Get   | /artworks/{a_idx}                           | 미술작품 조회     |
| Get |  /artworks/{a_idx}/purchases    |  미술작품 구매(GET)|
| Post |    /artworks/{a_idx}/purchases/{u_idx}         |미술작품 구매(POST)  |
| Post  | artworks  | 미술 작품 작성 | 
| Put    | /artworks/{a_idx}                                      | 미술 작품 내용 수정         |
| Delete | /artworks/delete/{a_idx}                                     | 작품 삭제              |
| Get |  /artworks/filter/{a_idx} | 미술 작품 필터 | 
| Get |  /artworks/filter   | 미술 작품 필터 (15개 페이징) | 
| Get    | /artworks/{a_idx}/likes                      | 작품 좋아요 조회     |
| Post    | /artworks/{a_idx}/likes/{u_idx}                       | 작품 좋아요/취소     |


## Display

| 메소드 | 경로                              | 설명                       |
| ------ | --------------------------------- | -------------------------- |
| Get    | /displays                         | 전시 메인 - 모든 전시 조회 |
| Get    | /displays/{display_idx}           | 전시장 입장                |
| Post | /displays | 전시장 추가 (관리자 페이지) | 
| Put  | /displays | 전시 수정 (관리자 페이지) |
| Delete | /displays/{d_idx} | 전시 삭제 (관리자 페이지) | 
| Get    |/discontents/displays/{display_idx}      | 전시관람                   |
| Get    | /discontents/application/{user_idx}             | 전시신청서                 |
| Post   | /discontents/{user_idx}                      | 전시신청                   |
| Delete | /discontents/{displaycontent_idx}/users/{user_idx} | 전시신청 취소              |



## User

| 메소드 | 경로                          | 설명                                |
| ------ | ----------------------------- | ----------------------------------- |
| Get    | /users/{u_idx}             | 개인 작품 조회                      |
| Get    | /users/{u_idx}/likes       | 좋아요 한 작품 목록 조회            |
| Get    | /users/{u_idx}/purchases   | 내 작품 구매 현황 조회              |
| Get    | /users/{u_idx}/reviews      | 내 거래 작품 리뷰 조회              |
| Post   | /users                        | 회원 가입                           |
| put    | /users/{u_idx}/descriptions | 유저 소개란 삽입/수정                   |
| Get   | /{u_idx}/myInfo |              |
| Put | /{u_idx}/myInfo | 비밀 번호를 제외한 회원 정보 수정 | 
|Put | /{u_idx}/myInfo/pw | 회원 비밀번호 수정
| Get    | /users/faq                    | 자주 묻는 질문 답변 / 이용약관 소개 |

## Notice
| 메소드 | 경로                          | 설명                                |
| ------ | ----------------------------- | ----------------------------------- |
| Get    | /notices/buys/{user_idx}      | 구매 내역 조회                     |
| Get    | /notices/sells/{user_idx}      | 판매 내역 조회           |
| Delete   | /notices/{purchase_idx}/users/{user_idx}  | 구매 환불            |
| Post   | /notices/buys/{purchase_idx}/comments/{user_idx}    | 후기 작성            |
| Get   | /notices/displays/users/{user_idx}    | 전시내역           |

## Comments
| 메소드 | 경로                          | 설명                                |
| ------ | ----------------------------- | ----------------------------------- |
| Get    | /comments/{a_idx}       | 특정 작품 모든 댓글 조회                     |
| Post    | /comments       | 특정 미술작품에 댓글 작성        |
| Put   | /comments/{u_idx}  | 특정 미술작품에 댓글 수정            |
| Delete   | /comments/{c_idx}   | 특정 미술작품에 대한 댓글 삭제          |

## Admin
| 메소드 | 경로                          | 설명                                |
| ------ | ----------------------------- | ----------------------------------- |
| Post | /admin/login      | 관리자 로그인                    |
| Get    | /admin/users      | 유저 ID로 거래 내역 요청       |
| Get   | /admin/users/{p_idx} | 특정 인덱스에 해당하는 구매 내역 호출          |
| Post   | /admin/users/{p_idx}  | 특정 인덱스에 해당하는 구매 내역 등록   |
| Get   | /admin/displays  | 모든 전시회 반환        |
| Get   | /admin/displays/{display_idx}  | 전시 신청 작품 목룍 조회       |
| Delete   | /admin/discontents/{displayContent_idx}  |  전시 신청 작품 삭제      |