---
name: glowcast-content-strategy
description: SNS 콘텐츠 기획, 마케팅 캠페인 아이디어, 트렌드·해시태그 기반 콘텐츠 전략이 필요할 때 사용한다. glowcast MCP의 트렌드/해시태그 도구를 활용해 수치 근거가 있는 콘텐츠 기획서를 만든다.
---

<!-- glowcast 트렌드·해시태그 기반 콘텐츠 기획서 생성 skill -->

# glowcast 콘텐츠 전략 Skill

이 skill은 사용자가 트렌드·해시태그 기반 SNS 콘텐츠 기획서를 만들고 싶을 때 발동한다.

## 발동 신호

사용자 입력에 다음 표현이 보이면 이 skill을 우선 적용한다.

- "콘텐츠 기획", "콘텐츠 아이디어"
- "마케팅 캠페인 아이디어", "캠페인 기획"
- "트렌드 콘텐츠", "트렌딩 주제로 콘텐츠"
- "해시태그 전략", "해시태그 캠페인"
- "SNS 콘텐츠"

브랜드 비교·경쟁 분석 의도라면 `glowcast-market-intelligence` skill을 쓴다.

## 워크플로

4단계 고정. 단계를 건너뛰지 않는다.

### 1단계. 인터뷰

도구 호출 전에 다음 5개를 사용자에게 확인한다. 자발적으로 답한 항목은 건너뛴다. 누락 항목이 여럿이면 한 번에 하나씩 묻는다.

1. **브랜드·제품 카테고리** — 예: K-뷰티 스킨케어, 디저트 카페
2. **타겟 플랫폼** — Instagram 또는 TikTok (반드시 묻는다, 기본값 silently 진행 금지)
3. **타겟 시장** — 전역 / 특정 국가 / 특정 지역 (이름만 받기)
4. **기간** — 자연어 OK (예: 최근 1개월, 지난 분기, 2026-W20)
5. **산출 아이디어 개수** — 기본 5개

### 2단계. 입력 정규화

`references/input-normalization.md`의 규칙을 적용해 다음 값을 확정한다.

- `platform`: `ig` | `tiktok`
- `period_type`: `monthly` | `weekly`
- `target_period`: `YYYY-MM` 또는 `YYYY-Wnn`
- `n_periods`: 1–24
- `category` 힌트: `kbeauty` | `jbeauty` | `global` | (빈 값)
- `country_code` 또는 region `slug`

정규화 결과를 1줄로 사용자에게 보고한 뒤 도구 호출에 진입한다.

예. "정규화 결과 — platform=ig, monthly 2026-04, n_periods=3, category=kbeauty, country=VN. 진행할까요?"

### 3단계. 도구 호출 플레이북

순서 고정. 각 호출에 정규화된 `platform`, `period_type`, `target_period`(또는 `n_periods`)를 명시적으로 전달한다.

1. **지역 slug 해결** — 타겟 시장이 지역이면 `list_regions` 먼저 호출 → slug 매핑.
2. **트렌드 후보 수집** — `get_trends_by_category(category, platform, period_type, n_periods, top_n=10)` 또는 `search_trend(keyword, category)`.
3. **트렌드 깊이 분석** — 상위 N개 각각에 `get_trend_stats(concept_id, period_type, n_periods, platform)` + `get_trend_regions(concept_id, platform, target_period, period_type, top_n=5)`.
4. **콘텐츠 사례 수집** — `get_trend_contents(concept_id, platform, period_type, target_period, limit=10, sort_by=engagement)`로 사례 3~5건.
5. **해시태그 보강** — 트렌드 콘텐츠에서 추출한 핵심 해시태그로 `get_hashtag_stats(hashtags, platform, period_type, n_periods)` + `get_hashtag_contents(hashtags, platform, period_type, target_period, limit=10)`.

도구별 필수/선택 파라미터와 기본값은 `references/tool-cheatsheet.md`.

### 4단계. 산출물 작성

`references/output-template.md` 템플릿을 따른다. 메타 헤더에 정규화 결과를 그대로 넣고 콘텐츠 아이디어 카드 N개를 채운다. 완성된 예시는 `examples/example-kbeauty-vietnam.md`.

## 금지·주의

- `concept_id`, `brand_id`, `country_code`, `slug`, `category` 토큰을 추측해 호출하지 않는다.
- `platform`을 사용자에게 묻지 않고 silently 기본값으로 호출하지 않는다.
- 도구 응답 수치는 원본 그대로 인용. 가공 시 단위·식 명시.
- 콘텐츠 사례 링크가 없으면 "참고 콘텐츠 없음"으로 표기. 허위 링크 금지.
- `search_brand` / `search_trend` 후보가 둘 이상이면 자동 선택 금지, 사용자에게 확인.
