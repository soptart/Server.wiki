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