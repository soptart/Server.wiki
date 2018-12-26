artoo server API 입니다.

# URI

## Home

| 메소드 | 경로            | 설명                  |
| ------ | --------------- | --------------------- |
| Get    | /today          | 오늘의 작품           |
| Get    | /themes         | 테마에 따른 작품 조회 |
| Get    | /themes/details | 특정 테마 상세 조회   |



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



## Display

| 메소드 | 경로                   | 설명                        |
| ------ | ---------------------- | --------------------------- |
| Get    | /display               | 전시회 조회                 |
| Get    | /display/{display_idx} | 전시회 관람                 |
| Post   | /display               | 전시회 등록 (우선순위 낮음) |
| Put    | /display/{display_idx} | 전시회 수정 (우선순위 낮음) |
| Delete | /display/{display_idx} | 전시회 삭제 (우선순위 낮음) |



## User

| 메소드 | 경로                       | 설명                     |
| ------ | -------------------------- | ------------------------ |
| Get    | /users/{user_idx}          | 개인 작품 조회           |
| Get    | /users/{user_idx}/likes    | 좋아요 한 작품 목록 조회 |
| Get    | /users/{user_idx}/purchase | 내 작품 구매 현황 조회   |
| Get    | /users/{user_idx}/review   | 내 작품 리뷰 조회        |