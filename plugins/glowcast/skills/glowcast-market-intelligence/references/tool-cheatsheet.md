<!-- market-intelligence skill이 사용하는 10개 glowcast 도구의 파라미터 치트시트 -->

# Market-Intelligence 도구 치트시트

이 skill이 쓰는 10개 도구의 입력/출력 요약. 진실 공급원은 `mcp-server/docs/tools/glowcast.md`. `*`는 필수.

## 1. `list_regions`

- 입력. (없음)
- 출력. 지역 목록 (`slug`, 한글명, 영문명)

## 2. `search_brand`

- 입력. `keyword`, `category`(선택)
- 출력. 후보 브랜드 (`brand_id`, 브랜드명)

## 3. `get_brand_stats`

- 입력. `brand_id*`, `period_type`, `n_periods`(1–24), `platform`
- 출력. 브랜드 시계열 통계

## 4. `get_brand_ranking`

- 입력. `target_period`, `period_type`, `platform`, `top_n`(1–100, 기본 20), `category`
- 출력. 순위 목록

## 5. `get_brand_countries`

- 입력. `brand_id*`, `period_type`, `n_periods`, `platform`, `country_codes`(ISO-2 문자열 배열, CSV 아님), `top_n`(1 이상, 기본 10)
- 출력. 국가별 시계열

## 6. `get_brand_regions`

- 입력. `brand_id*`, `period_type`, `n_periods`, `platform`, `top_n`(1–15, 기본 15)
- 출력. 지역별 시계열

## 7. `get_brand_hashtags`

- 입력. `brand_id*`, `platform`, `period_type`, `target_period`, `country_code`(ISO-2 선택), `sort_by` (mention_count(기본)|engagement_ratio|brand_share), `limit` (기본 100, 최대 300)
- 출력. 해시태그 목록

## 8. `get_brand_hashtag_posts`

- 입력. `brand_id*`, `hashtag*`, `platform*`, `target_period`, `period_type`, `sort_by` (engagement(기본) 등), `limit` (기본 100, 최대 200), `country_code`(선택)
- 출력. 게시물 목록

## 9. `get_country_brands`

- 입력. `country_code*`, `period_type`, `n_periods`, `platform`, `top_n`(1 이상, 기본 10), `category`
- 출력. 국가별 상위 브랜드

## 10. `get_region_brands`

- 입력. `slug*`, `period_type`, `n_periods`, `platform`, `top_n`(1 이상, 기본 20), `category`
- 출력. 지역별 상위 브랜드

## 사용 시 주의

- `brand_id` 정규식. `^brand_[a-z0-9_]{1,64}$`. 임의 생성 금지.
- `country_code` 대문자 ISO-2.
- 비교 시 모든 브랜드에 동일한 `platform`·`period_type`·`target_period` 전달.
- `hashtag`는 `#` 제거.
