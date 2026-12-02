<!-- market-intelligence skill 산출물 예시 — 라네즈/이니스프리/닥터자르트 × 아시아 × Instagram -->

# 예시 — K-뷰티 브랜드 3사 × 아시아 × Instagram × 2026-04

> 톤·구조 참고용. 수치는 가상이며 실제 호출 결과로 대체된다.

## 인터뷰 결과

- Q1 비교 브랜드. 라네즈, 이니스프리, 닥터자르트
- Q2 비교 차원. 지역 점유 + 해시태그 전략
- Q3 플랫폼. Instagram
- Q4 시장 범위. 아시아 (KR, JP, VN, TH, ID)
- Q5 기간. 2026년 4월

## 정규화 결과 (1줄 보고)

```
platform=ig, monthly 2026-04, n_periods=1, brand_id=brand_laneige/brand_innisfree/brand_drjart, country_codes=KR,JP,VN,TH,ID, category=kbeauty
```

## 산출물 (사용자에게 전달되는 부분)

```markdown
# 경쟁 분석 리포트 — 라네즈/이니스프리/닥터자르트 × 아시아

## 메타
- 데이터 기준일. 2026-04
- 플랫폼. ig
- 기간. monthly × 1기
- 비교 브랜드. `brand_laneige`(라네즈), `brand_innisfree`(이니스프리), `brand_drjart`(닥터자르트)
- 시장 범위. KR, JP, VN, TH, ID
- 카테고리 필터. kbeauty

## 요약 표

| 브랜드 | 랭킹 | 핵심 국가 | 대표 해시태그 | 콘텐츠 볼륨 |
|---|---|---|---|---|
| 라네즈 | #2 (kbeauty) | KR(28%), VN(22%) | `#glassskin` | 12.4k posts |
| 이니스프리 | #5 | JP(31%), KR(24%) | `#greentea` | 8.7k posts |
| 닥터자르트 | #11 | KR(35%), US(18%) | `#cicapair` | 5.2k posts |

출처. get_brand_ranking, get_brand_countries, get_brand_hashtags, get_brand_stats

## 지역 점유 비교

| 브랜드 \ 국가 | KR | JP | VN | TH | ID |
|---|---|---|---|---|---|
| 라네즈 | 28% | 14% | 22% | 11% | 9% |
| 이니스프리 | 24% | 31% | 12% | 8% | 6% |
| 닥터자르트 | 35% | 9% | 7% | 5% | 4% |

핵심 차이.
- 이니스프리는 일본 강세. 라네즈는 동남아(VN, TH) 확산.
- 닥터자르트는 한국 집중도 가장 높음 (35%).

출처. get_brand_countries

## 해시태그 전략 차이

- 공통. `#kbeauty`, `#skincare`
- 라네즈 고유. `#glassskin` (mention=8.2k), `#waterbomb` (mention=4.1k)
- 이니스프리 고유. `#greentea` (mention=5.3k), `#ecobeauty`
- 닥터자르트 고유. `#cicapair` (mention=3.9k), `#sensitiveskin`

출처. get_brand_hashtags, get_brand_hashtag_posts

## 인사이트

- 라네즈는 글래스 스킨 트렌드를 동남아로 확장 중. VN/TH 캠페인 적기.
- 이니스프리는 지역 다각화보다 일본 deep dive 전략으로 보임.
- 닥터자르트는 한국 외 진출이 정체. 시카·민감성 키워드로 시장 확대 여지.
```

## 메타 — 이 예시가 강조하는 것

- 정규화 결과 1줄 보고가 산출물 위에 명시된다.
- 모든 brand에 동일한 platform·period 전달 (비교 유효성 보장).
- 각 표·섹션 아래 출처 도구명을 박아 추적 가능.
