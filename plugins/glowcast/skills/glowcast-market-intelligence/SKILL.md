---
name: glowcast-market-intelligence
description: 브랜드 경쟁 분석, 시장 포지셔닝, 경쟁사 비교, 카테고리 내 브랜드 랭킹 분석이 필요할 때 사용한다. glowcast MCP의 브랜드/지역 도구를 활용해 수치 기반 경쟁 분석 리포트를 만든다.
---

<!-- glowcast 브랜드·지역 도구 기반 경쟁 분석 리포트 생성 skill -->

# glowcast 마켓 인텔리전스 Skill

이 skill은 사용자가 브랜드 경쟁 분석·시장 포지셔닝 리포트를 만들고 싶을 때 발동한다.

## 발동 신호

- "브랜드 비교", "경쟁 분석"
- "시장 포지셔닝", "브랜드 X vs Y"
- "카테고리 1위 브랜드", "랭킹 분석"
- "경쟁사 분석"

콘텐츠 아이디어 도출이 목적이라면 `glowcast-content-strategy` skill을 쓴다.

## 워크플로

4단계 고정. 단계를 건너뛰지 않는다.

### 1단계. 인터뷰

다음 5개를 사용자에게 확인한다. 자발적으로 답한 항목은 건너뛴다.

1. **비교 대상 브랜드** — 1개 단독 추적 또는 2개 이상 비교 (이름 목록)
2. **비교 차원 우선순위** — 랭킹 / 지역 점유 / 해시태그 전략 / 콘텐츠 톤 중 택
3. **타겟 플랫폼** — Instagram 또는 TikTok (반드시 묻는다, 기본값 silently 진행 금지)
4. **시장 범위** — 전역 / 특정 국가 / 특정 지역
5. **기간** — 자연어 OK (예: 최근 1개월, 지난 분기, 2026-04)

### 2단계. 입력 정규화

`references/input-normalization.md`를 따른다.

- 각 브랜드명 → `search_brand` → `brand_id` 후보 조회. 후보 다수면 사용자 확인.
- `platform`, `period_type`, `target_period`(또는 `n_periods`) 확정.
- `country_code` 또는 region `slug` 확정 (시장 범위가 한정된 경우).

정규화 결과를 1줄로 사용자에게 보고한 뒤 호출에 진입한다.

예. "정규화 결과 — platform=ig, monthly 2026-04, brand_id=brand_laneige/brand_innisfree/brand_drjart, country_codes=KR,JP,VN,TH,ID. 진행할까요?"

### 3단계. 도구 호출 플레이북

모든 호출에 정규화된 `platform`, `period_type`, `target_period`(또는 `n_periods`)를 동일하게 전달한다. 브랜드 간 비교는 동일 파라미터일 때만 유효.

1. **절대 지표** — 각 brand_id에 대해 `get_brand_stats(brand_id, period_type, n_periods, platform)` + `get_brand_ranking(target_period, period_type, platform, top_n, category)`.
2. **지역 분포** — `get_brand_countries(brand_id, period_type, n_periods, platform, top_n_countries)` + `get_brand_regions(brand_id, period_type, n_periods, platform, top_n_regions)`.
3. **해시태그 전략** — `get_brand_hashtags(brand_id, platform, period_type, target_period, limit)` 호출 후 핵심 해시태그별 `get_brand_hashtag_posts(brand_id, hashtag, platform, target_period, period_type, sort_by=engagement, limit)`.
4. **경쟁군 확장** — 시장 범위에 따라 `get_country_brands(country_code, period_type, n_periods, platform, top_n_brands, category)` 또는 `get_region_brands(slug, period_type, n_periods, platform, top_n_brands, category)`.

도구별 필수/선택 파라미터는 `references/tool-cheatsheet.md`.

### 4단계. 산출물 작성

`references/output-template.md` 템플릿을 따른다. 메타에 정규화 결과 명시, 요약 표·지역 점유·해시태그 전략·인사이트 순. 예시는 `examples/example-kbeauty-brands-asia.md`.

## 금지·주의

- `search_brand` 후보가 둘 이상이면 자동 선택 금지. 사용자에게 확인.
- 비교 대상의 `platform`·`period_type`·`target_period`가 다르면 비교 무효. 모든 브랜드에 동일 파라미터 사용 또는 리포트 상단에 차이 명시.
- 1개 브랜드 모드(단독 추적)는 비교 표 대신 시계열·지역 요약으로 대체.
- 모든 수치는 도구 응답 원본 인용. 가공 시 단위·식 명시.
- `platform`을 사용자에게 묻지 않고 silently 기본값으로 호출하지 않는다.
- `brand_id`, `country_code`, `slug` 추측 금지.
