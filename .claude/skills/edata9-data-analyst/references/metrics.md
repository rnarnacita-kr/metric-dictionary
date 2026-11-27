# 지표

**정본은 `metrics/*.json` 정의서다.** 이 문서는 길잡이 요약일 뿐이고, 숫자를 셀 때는 정의서 파일을 새로 읽어 그 `sql` 을 쓴다(사람이 정의서를 고쳤을 수 있다). 자리표시자 `{month}` = `'2025-12'`, `{month_start}` · `{month_end}` = 그 달 1일 · 말일.

| id | 이름 | 단위 | 한 줄 정의 | 쓰는 컬럼 |
|---|---|---|---|---|
| `new_customers` | 신규 가입 고객 수 | 명 | `signup_date` 가 그 달 안인 고객 | customers.signup_date |
| `month_end_retained_customers` | 월말 유지 고객 수 | 명 | 말일에 가입 상태인 고객 | customers.signup_date, churn_date |
| `active_customer_rate` | 활성 고객 비율 | % | 월말 유지 고객 중 그 달 앱 로그인 8회 이상 | + usage_monthly.app_login_count, year_month |
| `monthly_billing_total` | 월 청구 합계 | 원 | 그 달 `billing_amount` 중 월말 유지 고객의 것 | + usage_monthly.billing_amount, year_month |
| `revenue_per_customer` | 고객당 매출 | 원 | 월 청구 합계 ÷ 월말 유지 고객 수 (파생, 자체 SQL 없음) | 두 입력 정의서 |
| `support_satisfaction_rate` | 상담 만족도 | % | 그 달 접수 문의 중 설문 응답한 것에서 csat ≥ 4 비율. 퇴사 상담원 응대 문의 제외 | support_tickets, csat_survey, agents.is_resigned |

## `customers.churn_date` 에 기대는 지표

`month_end_retained_customers`, `active_customer_rate`, `monthly_billing_total`, `revenue_per_customer`. 해지일의 의미가 바뀌면(예: 재가입 고객의 해지일을 비움) 이 넷의 숫자가 같이 바뀐다. `new_customers` 와 `support_satisfaction_rate` 는 영향이 없다.

## 버린 정의 — 왜 이 숫자가 아닌가

정의서 `rejected` 에 이유가 있다. 자주 다시 나오는 것:

| 지표 | 버린 정의 | 무엇이 틀리나 |
|---|---|---|
| 월말 유지 고객 수 | `is_churned = FALSE` | 지금 상태라 과거 달이 틀린다 (1월 43,297 대신 37,093) |
| 월 청구 합계 | 그 달 `billing_amount` 전체 합 | 분모(월말 유지 고객)와 대상이 달라 고객당 매출이 1.5% 높다 |
| 월 청구 합계 | support_tickets 와 `customer_id` 로만 조인 | 문의 건수만큼 행 복제, 12월 합계 20.5% 부풂 |
| 신규 가입 고객 | usage_monthly 첫 기록 달 | 기록이 2025-01 시작이라 1월에 기존 고객 전원이 잡힌다 |
| 활성 고객 비율 | 청구 있는 고객 / 데이터 5GB 이상 / 로그인 11회 이상 | 그 달 해지 고객 포함 / 해지와 무관 / 비활성이 20%로 커져 흔들림 |
| 상담 만족도 | 분모를 그 달 접수 문의 전체로 | 만족도가 아니라 응답률에 따라 움직인다 (2025-12: 20.76%) |
| 상담 만족도 | 분자를 5점만 | 4점 만족 고객이 빠진다 (2025-12: 47.85%) |

## 확인된 값 (2025-12)

- 상담 만족도 `support_satisfaction_rate`: 532 / 769 = **69.18%**
- 월말 유지 고객 수 2024-12-31 기준: 43,515명 (2024년 청구가 없어 2024-12 고객당 매출은 셀 수 없다)

## 정의서가 없는 지표

세지 말고 분자 · 분모 · 기간 · 거르기 · 제외 · 최소 표본 가운데 정해지지 않은 것을 먼저 묻는다. 새 정의서 형식은 저장소 `README.md` 를 따른다.
