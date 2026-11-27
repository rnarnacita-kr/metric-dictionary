---
name: edata9-data-analyst
description: "edata9(통신사) 데이터 분석 스킬. data/ 의 parquet 12개를 edata9-data MCP(DuckDB)로 조회할 때 쓰는 맥락 — 고객·방문자 구분, 키, 지표 정의서(metrics/) 위치, 표준 제외, 자주 틀리는 곳. 고객 수·해지·청구·고객당 매출·앱 로그인·상담 문의·상담 만족도(CSAT)·VOC·방문 세션·가입 퍼널·캠페인·A/B 실험을 묻거나 세거나 SQL 을 짤 때는, 지표 이름을 말하지 않아도 이 스킬을 먼저 본다."
---

# edata9 데이터 분석

## SQL 방언: DuckDB (edata9-data MCP)

- **조회 도구**: `mcp__edata9-data__query` — 읽기 전용 SQL **한 문장**만 돈다(SELECT · WITH). 결과는 «전체 행 수 + 앞 20행»이라 집계는 SQL 안에서 끝낸다.
- **표 찾기**: `list_tables`(표 이름 · 한 행 단위 · 행 수) → `describe_table`. 테이블 이름은 스키마 없이 그대로(`customers`, `usage_monthly`).
- **안전한 나눗셈**: `a / NULLIF(b, 0)`
- **조건부 집계**: `COUNT(*) FILTER (WHERE …)`
- **날짜**: `DATE '2025-12-31'`, `DATE_TRUNC('month', d)`, `strftime(d, '%Y-%m')`, `d - INTERVAL 1 DAY`
- **월 키**: `usage_monthly.year_month` 는 `'2025-12'` 같은 **문자열**이다. DATE 와 바로 비교하지 않는다.
- **불리언**: `NOT a.is_resigned`, `is_churned = FALSE`

---

## 지표는 정의서가 먼저

이 회사의 지표 정의는 **`metrics/*.json` 정의서**가 정본이다(목록은 `metrics/index.json`).
지표를 세 달라는 말을 받으면 세기 전에 해당 정의서를 읽고 그 `sql` 대로 센다. 답 첫 줄에 따른 정의서 id 를 적는다.
정의서가 없는 지표는 세지 말고 분자 · 분모 · 기간 · 거르기 · 제외 가운데 정해지지 않은 것을 먼저 묻는다 — 같은 말이 사람마다 다른 숫자가 되는 것을 막기 위해서다.
요약은 `references/metrics.md`.

---

## 대상 구분 (Entity Disambiguation)

**«고객»은 여러 뜻이다. 묻는 사람이 어느 쪽인지 먼저 맞춘다:**
- **가입 고객**: `customers` 한 행 = 고객 1명(50,000명). **해지한 고객도 남아 있다.** 키 `customer_id`(예: `C000001`)
- **월말 유지 고객**: 그 달 말일에 가입 상태인 고객 — `signup_date <= 말일 AND (churn_date IS NULL OR churn_date > 말일)`. 보고서의 «고객 수»는 대개 이것(정의서 `month_end_retained_customers`)
- **신규 가입 고객**: `signup_date` 가 그 달 안 (정의서 `new_customers`)
- **방문자**: 웹 방문자. `sessions` · `funnel_events` · `experiment_assignments` 의 `visitor_id`. 가입 전 사람이라 대부분 고객이 아니다

**관계:**
- 방문자 → 고객: 0..1 (`customers.visitor_id` = `sessions.visitor_id`). 2025년 가입 고객 6,485명만 `visitor_id` 가 있고 2024년 이전 가입 43,515명은 NULL — 방문 데이터로 기존 고객을 볼 수 없다
- 고객 → 문의(`support_tickets`) → 설문(`csat_survey`): 1:다 → 1:0..1
- 상담원(`agents`) → 문의: 1:다

자세한 것은 `references/entities.md`.

---

## 용어

| 용어 | 뜻 | 주의 |
|---|---|---|
| 해지 | `customers.churn_date` 가 있는 고객 | `is_churned` 는 **지금** 상태. 지난 달 기준에는 `churn_date` 로 판단 |
| 활성 고객 | 그 달 앱 로그인 8회 이상인 월말 유지 고객 (정의서 `active_customer_rate`) | `usage_monthly.is_active` 컬럼과 다르다 — 그 컬럼은 모든 행이 TRUE |
| 고객당 매출 | 월 청구 합계 ÷ 월말 유지 고객 수 (`revenue_per_customer`) | 청구액이지 수납액이 아니다 |
| 상담 만족도 | 설문 응답 문의 중 csat 4점 이상 비율 (`support_satisfaction_rate`) | 고객이 아니라 **문의** 단위. 퇴사 상담원 응대 문의 제외 |
| CSAT | `csat_survey.csat` 1~5점 | NPS(`nps`)와 다른 점수 |
| VOC | `voc` 한 행 = 접수 1건 | 상담 문의(`support_tickets`)와 다른 테이블 |

---

## 표준 거르기

**모든 쿼리에 늘 넣는 거르기는 없다.** 테스트 · 내부 계정 플래그가 없고, 이름에 test/테스트가 들어간 고객도 0명이다.
제외는 **지표마다** 정의서에 있다(예: 상담 만족도는 `NOT a.is_resigned`). 정의서 없이 임의로 제외를 더하지 않는다.

---

## 데이터 기간

| 테이블 | 기간 | 비고 |
|---|---|---|
| customers | 가입 2018-12-25 ~ 2025-12-31 | 해지일 최대 2025-12-31 |
| usage_monthly | 2025-01 ~ 2025-12 | **2024년 이전 없음** — 2024년 청구 · 로그인은 셀 수 없다 |
| sessions · funnel_events · support_tickets · voc | 2025-01-01 ~ 2025-12-31 | |
| csat_survey | 2025-01-02 ~ 2026-01-03 | 12월 말 문의의 설문은 1월에 들어온다 |

```sql
SELECT MIN(year_month), MAX(year_month) FROM usage_monthly
```

---

## 참고 파일

| 영역 | 파일 | 쓸 때 |
|---|---|---|
| 대상 · 키 | `references/entities.md` | 고객 · 방문자 · 문의 관계, 조인 키 |
| 지표 | `references/metrics.md` | 정의서 요약, 버린 정의와 그 숫자 |
| 고객 · 이용 | `references/tables/customers.md` | customers, usage_monthly |
| 상담 | `references/tables/support.md` | support_tickets, csat_survey, agents, voc |
| 방문 · 가입 퍼널 | `references/tables/acquisition.md` | sessions, funnel_events, campaigns, ad_spend, experiments |

---

## 자주 쓰는 쿼리

### 월말 유지 고객 수 (2025-12)
```sql
SELECT COUNT(*) AS retained
FROM customers
WHERE signup_date <= DATE '2025-12-31'
  AND (churn_date IS NULL OR churn_date > DATE '2025-12-31')
```

### 상담 만족도 (2025-12, 정의서 sql 그대로)
```sql
SELECT COUNT(DISTINCT t.ticket_id) FILTER (WHERE s.csat >= 4) AS numerator,
       COUNT(DISTINCT t.ticket_id) AS denominator
FROM support_tickets t
JOIN csat_survey s ON s.ticket_id = t.ticket_id
JOIN agents a ON a.agent_id = t.agent_id
WHERE t.created_date BETWEEN DATE '2025-12-01' AND DATE '2025-12-31'
  AND NOT a.is_resigned
```

---

## 자주 틀리는 곳

- **`is_churned` 로 지난 달을 센다** → 지금 상태라 과거 달이 틀린다(1월 유지 고객이 43,297 대신 37,093). `churn_date` 와 말일을 비교한다.
- **`is_active` 로 활성 고객을 센다** → 모든 행이 TRUE 라 아무것도 거르지 않는다. 정의서 `active_customer_rate` 의 로그인 8회 기준을 쓴다.
- **`support_tickets` 를 `customer_id` 로만 다른 고객 단위 테이블에 조인해 합계를 낸다** → 문의 건수만큼 행이 복제된다(12월 청구 합계가 20.5% 부풂). 먼저 집계한 뒤 조인한다.
- **`usage_monthly` 의 첫 기록 달을 신규 가입으로 본다** → 기록이 2025-01 부터라 1월에 기존 고객 전원이 신규로 잡힌다. `customers.signup_date` 를 쓴다.
- **상담 만족도를 «고객 N명 중 M명»으로 읽는다** → 문의 단위이고, 한 고객이 여러 번 문의한다(문의 32,789건 / 고객 23,398명).
- **`agents.is_resigned` 도 지금 상태다** → 누가 퇴사하면 지난 달 상담 만족도도 바뀐다. 퇴사일은 데이터에 없다.
- **`acquisition_channel` 이 두 군데 있다** → `customers`(가입 고객의 유입 경로)와 `sessions`(방문 세션의 유입 경로)는 단위가 다르다.
