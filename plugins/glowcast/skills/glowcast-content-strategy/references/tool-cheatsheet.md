<!-- content-strategy skill이 사용하는 8개 glowcast 도구의 파라미터 치트시트 -->

# Content-Strategy 도구 치트시트

이 skill이 쓰는 8개 도구의 입력/출력 요약. 진실 공급원은 `mcp-server/docs/tools/glowcast.md`. 각 표의 `*`는 필수.

## 1. `list_regions`

- 입력. (없음)
- 출력. 지역 목록 — `slug`, 한글명, 영문명
- 용도. 사용자 지역명을 `slug`로 매핑

## 2. `get_trends_by_category`

- 입력
  - `category*` — 자유형, 정규화 토큰 (kbeauty/jbeauty/global)
  - `platform*` — ig | tiktok
  - `period_type` — monthly(기본) | weekly
  - `n_periods` — 1–24 (기본 6)
  - `top_n` — 1–50 (기본 10)
- 출력. 트렌드 목록 (`concept_id`, 트렌드명, 점수)

## 3. `search_trend`

- 입력
  - `keyword` — 검색어
  - `category` — 선택, 정규화 토큰
- 출력. 후보 트렌드 (`concept_id`, 트렌드명)

## 4. `get_trend_stats`

- 입력
  - `concept_id*`
  - `period_type`
  - `n_periods` — 1–24
  - `platform`
- 출력. 시계열 통계

## 5. `get_trend_regions`

- 입력
  - `concept_id*`
  - `platform*`
  - `target_period` — YYYY-MM 또는 YYYY-Wnn
  - `period_type`
  - `top_n` — 1–50
- 출력. 지역별 분포

## 6. `get_trend_contents`

- 입력
  - `concept_id*`
  - `platform*`
  - `period_type`
  - `target_period`
  - `limit` — 기본 100, 최대 300
  - `sort_by` — engagement(기본) | recent | reels_view | random
- 출력. 콘텐츠 목록 (URL, 인게이지먼트)

## 7. `get_hashtag_stats`

- 입력
  - `hashtags*` — 문자열 배열 (예: `["kbeauty","skincare"]`), `#` 접두 제거
  - `platform*`
  - `match` — any(기본) | all
  - `period_type`
  - `n_periods`
- 출력. 시계열 통계

## 8. `get_hashtag_contents`

- 입력
  - `hashtags*` — 문자열 배열 (예: `["kbeauty","skincare"]`), `#` 접두 제거
  - `platform*`
  - `match` — any | all
  - `region` — 선택
  - `limit` — 기본 100, 최대 300
  - `period_type`
  - `target_period`
  - `sort_by` — engagement(기본) 등
- 출력. 콘텐츠 목록

## 사용 시 주의

- `concept_id` 정규식. `^[a-z0-9_]{2,80}$`. 임의 생성 금지.
- `hashtag`. `#` 접두 제거. 단일 도구는 문자열, 다수 도구(`hashtags`)는 문자열 배열 — CSV 아님.
- `target_period` 형식. `YYYY-MM` (monthly) 또는 `YYYY-Wnn` (weekly).
- 모든 도구에 동일한 `platform`·`period_type`을 일관되게 전달.
