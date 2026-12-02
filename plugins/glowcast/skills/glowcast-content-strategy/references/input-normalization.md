<!-- glowcast 도구 호출 전 사용자 입력 정규화 계약 -->

# 입력 정규화 계약

인터뷰 뒤·도구 호출 전 다음 규칙으로 사용자 입력을 정규화한다. 매핑이 안 되면 사용자에게 재질문하고 임의로 토큰을 만들지 않는다.

## platform

- 허용값. `ig` (Instagram) | `tiktok`
- 기본값. `ig` (단, 사용자에게 묻지 않고 silently 진행 금지)
- 매핑
  - "인스타" / "인스타그램" / "Instagram" / "IG" → `ig`
  - "틱톡" / "TikTok" / "TT" → `tiktok`

## period_type · target_period · n_periods

- `period_type`. `monthly`(기본) | `weekly`
- `target_period`. `YYYY-MM` 또는 `YYYY-Wnn` (예: `2026-05`, `2026-W20`)
- `n_periods`. 1–24 (기본 6)
- 자연어 매핑 (오늘 기준 상대 표현)
  - "지난달" / "최근 1개월" → `monthly`, `target_period`=직전 월
  - "최근 3개월" → `monthly`, `n_periods=3`, `target_period`=최신
  - "지난 분기" → `monthly`, `n_periods=3`
  - "지난주" / "최근 1주" → `weekly`, `target_period`=직전 주
  - "이번 달" → `monthly`, `target_period`=현재 월
- 매핑 불가 시 사용자에게 구체적 `YYYY-MM`/`YYYY-Wnn` 재질문.

## category 힌트

- glowcast `category`는 자유형이지만 알려진 토큰. `kbeauty`, `jbeauty`, `global`.
- 매핑
  - "K-뷰티" / "한국 뷰티" / "K-beauty" → `kbeauty`
  - "J-뷰티" / "일본 뷰티" → `jbeauty`
  - "글로벌" / "전세계" → `global`
- 매핑 안 되면 빈 값으로 호출하고 리포트에 "카테고리 필터 미적용" 명시. 신규 토큰 생성 금지.

## country_code

- ISO 3166-1 alpha-2 대문자. `KR`, `US`, `JP`, `VN`, `TH`, `ID` 등.
- 매핑이 불확실하면 사용자에게 ISO-2 코드 확인.

## region slug

- 정규식. `^[A-Za-z0-9-]{2,40}$`
- 절차. 지역명이 주어졌으면 **반드시** `list_regions` 먼저 호출 → 응답에서 slug 선택.
- 후보가 둘 이상이면 사용자에게 보여주고 선택받음. 추측 금지.

## brand_id · concept_id

- `brand_id` 정규식. `^brand_[a-z0-9_]{1,64}$`
- `concept_id` 정규식. `^[a-z0-9_]{2,80}$`
- 절차. 이름 → `search_brand` / `search_trend` → 후보 1개면 채택, 다수면 사용자 확인.
- 정규식에 안 맞는 ID는 호출하지 않는다.

## hashtag

- `#` 접두 제거. 단일 도구는 문자열, 다수 도구는 문자열 배열(예: `["kbeauty","skincare"]`) — CSV 아님.
- 공백 포함 시 사용자 확인.
