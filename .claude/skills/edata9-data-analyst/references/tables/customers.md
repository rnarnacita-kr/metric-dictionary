# 고객 · 이용 테이블

가입 고객의 속성과 월별 이용 · 청구. 고객 수, 해지, 청구, 고객당 매출, 활성 고객 질문은 여기서 시작한다.

## 대상 구분

**«고객»은:**
- **가입 고객**: `customers` 한 행. 해지 고객 포함
- **월말 유지 고객**: 말일에 가입 상태 — `signup_date <= 말일 AND (churn_date IS NULL OR churn_date > 말일)`

## 표준 거르기

늘 넣는 거르기는 없다(테스트 · 내부 계정 플래그 없음). 지표별 조건은 정의서를 따른다.

---

## customers
**위치**: `customers` (data/customers.parquet)
**한 행**: 고객 1명 · 50,000행
**기본 키**: `customer_id` (중복 없음)
**기간**: 가입 2018-12-25 ~ 2025-12-31

| 컬럼 | 형식 | 뜻 | 주의 |
|---|---|---|---|
| **customer_id** | VARCHAR | 고객 키 | `C000001` 형식 |
| **signup_date** | DATE | 가입일 | 신규 가입 판단은 이것으로 |
| **churn_date** | DATE | 해지일 | 해지 안 했으면 NULL. 해지 판단의 기준 |
| **is_churned** | BOOLEAN | **지금** 해지 상태인지 | 과거 달 기준으로 쓰지 않는다 |
| plan_type | VARCHAR | 요금제 | 5G스탠다드 · 5G프리미엄 · LTE기본 · LTE무제한 · 알뜰 |
| monthly_fee | INTEGER | 요금제 월정액 | 실제 청구는 usage_monthly.billing_amount |
| acquisition_channel | VARCHAR | 가입 유입 경로 | sessions 의 같은 이름 컬럼과 단위가 다르다 |
| visitor_id · campaign_id | VARCHAR | 방문자 · 캠페인 키 | **2025년 가입 고객 6,485명만** 값이 있다 |
| age_group · region · device_os | VARCHAR | 속성 | |
| customer_name | VARCHAR | 이름 | 개인정보. 결과에 꺼내지 않는다 |

**관계**: usage_monthly · support_tickets · voc · csat_survey 의 부모(`customer_id`). sessions 와 `visitor_id`, campaigns 와 `campaign_id`.

---

## usage_monthly
**위치**: `usage_monthly`
**한 행**: 고객 × 월 · 523,825행
**기본 키**: (`customer_id`, `year_month`) — 중복 없음
**기간**: 2025-01 ~ 2025-12 (2024년 이전 없음)

| 컬럼 | 형식 | 뜻 | 주의 |
|---|---|---|---|
| **year_month** | VARCHAR | 월 | `'2025-12'` 문자열 |
| **billing_amount** | INTEGER | 그 달 청구액 | 수납 여부는 알 수 없다 |
| **app_login_count** | INTEGER | 그 달 앱 로그인 수 | 활성 고객 = 8회 이상 |
| data_gb · voice_min · sms_count · service_count | 숫자 | 이용량 | |
| is_active | BOOLEAN | — | **모든 행이 TRUE**. 쓰지 않는다 |

**관계**: `customer_id` 로 customers 에 붙는다(고아 행 0건). 해지한 달 다음 달부터는 행이 없다.

---

## 예시 쿼리

### 요금제별 월말 유지 고객 · 평균 로그인 · 청구 (2025-12)
```sql
WITH r AS (
  SELECT customer_id FROM customers
  WHERE signup_date <= DATE '2025-12-31'
    AND (churn_date IS NULL OR churn_date > DATE '2025-12-31')
)
SELECT c.plan_type, COUNT(*) AS retained,
       ROUND(AVG(u.app_login_count), 1) AS avg_login,
       SUM(u.billing_amount) AS billing
FROM r
JOIN customers c USING (customer_id)
LEFT JOIN usage_monthly u ON u.customer_id = r.customer_id AND u.year_month = '2025-12'
GROUP BY 1 ORDER BY 1
```

### 월별 해지 고객 수 (2025년)
```sql
SELECT strftime(churn_date, '%Y-%m') AS month, COUNT(*) AS churned
FROM customers
WHERE churn_date BETWEEN DATE '2025-01-01' AND DATE '2025-12-31'
GROUP BY 1 ORDER BY 1
```

---

## 자주 틀리는 곳

1. **지난 달 고객 수에 `is_churned`**
   - 틀림: `WHERE is_churned = FALSE AND signup_date <= DATE '2025-01-31'`
   - 맞음: `WHERE signup_date <= DATE '2025-01-31' AND (churn_date IS NULL OR churn_date > DATE '2025-01-31')`
2. **신규 가입을 usage_monthly 첫 달로** — 기록이 2025-01 부터라 1월이 기존 고객 전원으로 부푼다. `signup_date` 를 쓴다.
3. **청구 합계를 문의 · VOC 와 조인한 뒤 SUM** — 행이 복제된다. 고객 단위로 먼저 집계하고 조인한다.
