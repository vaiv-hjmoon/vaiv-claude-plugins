<!-- market-intelligence skill의 산출물 마크다운 템플릿 -->

# 경쟁 분석 리포트 템플릿

Claude는 도구 호출 결과를 다음 구조로 채워 산출물을 만든다.

```markdown
# 경쟁 분석 리포트 — {브랜드 목록} × {시장 범위}

## 메타

- 데이터 기준일. {target_period}
- 플랫폼. {platform}
- 기간. {period_type} × {n_periods}기
- 비교 브랜드. `{brand_id1}`(한글명), `{brand_id2}`(한글명), …
- 시장 범위. {전역 | country_codes | slug}
- 카테고리 필터. {category 또는 "필터 미적용"}

## 요약 표

| 브랜드 | 랭킹 | 핵심 국가/지역 | 대표 해시태그 | 콘텐츠 볼륨 |
|---|---|---|---|---|
| {brand1} | {rank} | {country/region} | `#tag` | {N posts} |
| … | … | … | … | … |

출처. `get_brand_ranking`, `get_brand_countries`, `get_brand_hashtags`, `get_brand_stats`

## 지역 점유 비교

| 브랜드 \ 국가 | KR | JP | VN | … |
|---|---|---|---|---|
| {brand1} | {%} | {%} | {%} | |

핵심 차이. {2~3줄, 수치 근거}

## 해시태그 전략 차이

- 공통 해시태그. `#shared1`, `#shared2`
- {brand1} 고유. `#unique1` ({mention_count}), `#unique2`
- {brand2} 고유. …

출처. `get_brand_hashtags`, `get_brand_hashtag_posts`

## 인사이트

- {3~5개, 수치 근거 인용 필수}
```

## 작성 규칙

- 비교 brand 간 `platform`·`period_type`·`target_period` 동일 필수. 다르면 상단에 "비교 무효" 경고 후 사용자에게 진행 여부 확인.
- 1개 브랜드 모드. 비교 표 대신 시계열·지역 요약으로 대체.
- 모든 수치 원본 인용. 가공 시 단위·식 명시.
- 출처 도구명을 표·섹션 옆에 명시해 추적 가능하게.
