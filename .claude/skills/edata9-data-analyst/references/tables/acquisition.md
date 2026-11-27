# 방문 · 가입 퍼널 · 마케팅 · 실험 테이블

웹 방문자의 세션, 가입 퍼널 단계, 캠페인과 광고비, A/B 실험. 전환율 · 유입 경로 · 광고 효율 · 실험 결과 질문은 여기서 시작한다.

## 대상 구분

**«방문자»는 고객이 아니다.** `visitor_id` 는 웹 방문자 키다. 방문자 180,000명 중 고객이 된 사람은 6,485명(모두 2025년 가입)이고, 2024년 이전 가입 고객은 `visitor_id` 가 없어 방문 데이터에 이어지지 않는다.

## 표준 거르기

늘 넣는 거르기는 없다.

---

## sessions
**한 행**: 방문 세션 1회 · 294,064행 · **기본 키** `session_id` · **기간** 2025-01-01 ~ 2025-12-31
주요 컬럼: `visitor_id`, `session_date`, `acquisition_channel`(세션 유입 경로), `campaign_id`(182,116행에만 값, 모두 campaigns 에 있음), `device`(desktop · mobile · tablet), `is_first_visit`, `duration_sec`.

## funnel_events
**한 행**: 퍼널 단계 도달 1건 · 301,053행 · **기본 키** `event_id`
주요 컬럼: `visitor_id`, `session_id`(모두 sessions 에 있음), `event_timestamp`, `event_date`, `funnel_step`, `step_order`.
단계 순서: 1 랜딩방문 → 2 요금제조회 → 3 신청시작 → 4 신청완료 → 5 개통 → 6 첫결제.

## campaigns · ad_spend
- `campaigns`: 캠페인 1개 · 120행. `acquisition_channel`, `objective`(리타게팅 · 인지 · 전환), `start_date` · `end_date`, `target_segment`, `total_budget`
- `ad_spend`: 캠페인 × 일 · 5,984행. `spend_date`, `impressions`, `clicks`, `spend`. 모든 행이 campaigns 에 연결

## experiments · experiment_assignments
- `experiments`: 실험 5개(`EXP-001`~`EXP-005`). `target_funnel_step`, `primary_metric`, `guardrail_metric`. **`start_date` · `end_date` 가 VARCHAR** 라 날짜 비교 때 `CAST(... AS DATE)` 한다
- `experiment_assignments`: 실험 × 방문자 · 257,395행. `variant`(control · treatment), `assigned_at`. 실험×방문자 중복 0건

---

## 예시 쿼리

### 퍼널 단계별 도달 방문자 (2025-12)
```sql
SELECT f.funnel_step, MIN(f.step_order) AS step_order,
       COUNT(DISTINCT f.visitor_id) AS visitors
FROM funnel_events f
WHERE f.event_date BETWEEN DATE '2025-12-01' AND DATE '2025-12-31'
GROUP BY 1 ORDER BY 2
```

### 실험 변형별 배정 방문자
```sql
SELECT experiment_id, variant, COUNT(*) AS visitors
FROM experiment_assignments
GROUP BY 1, 2 ORDER BY 1, 2
```

---

## 자주 틀리는 곳

1. **`acquisition_channel` 을 섞는다** — `customers` 는 가입 고객의 유입 경로, `sessions` 는 세션의 유입 경로. 단위가 다르다.
2. **기존 고객의 웹 행동을 찾는다** — 2024년 이전 가입 고객은 `visitor_id` 가 없다.
3. **실험 기간을 문자열로 비교한다** — `experiments.start_date` · `end_date` 는 VARCHAR.
4. **세션 수와 방문자 수를 혼동한다** — 한 방문자가 여러 세션을 가진다. 전환율 분모가 어느 쪽인지 먼저 정한다.
