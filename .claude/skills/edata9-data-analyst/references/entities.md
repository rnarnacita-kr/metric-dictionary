# 대상과 키

이 문서의 관계는 모두 데이터를 조회해 값이 실제로 이어지는지 확인한 것이다(컬럼 이름이 같아서 그은 선이 아님).

## 대상

| 대상 | 뜻 | 테이블 · 키 | 행 수 |
|---|---|---|---|
| 고객 | 가입한 고객 1명. 해지한 고객도 남아 있다 | `customers.customer_id` (`C000001` 형식, 중복 없음) | 50,000 |
| 방문자 | 웹 방문자. 가입 전 사람 | `sessions.visitor_id` | 180,000명 |
| 방문 세션 | 방문 1회 | `sessions.session_id` (중복 없음) | 294,064 |
| 문의 | 상담 문의 1건 | `support_tickets.ticket_id` (`T000001` 형식, 중복 없음) | 32,789 |
| 설문 | 문의에 대한 만족도 설문 1건 | `csat_survey.survey_id` | 9,687 |
| 상담원 | 상담원 1명 | `agents.agent_id` (`AG001` 형식) | 120 |
| VOC | 고객의 소리 접수 1건 | `voc.voc_id` | 7,718 |
| 캠페인 | 마케팅 캠페인 1개 | `campaigns.campaign_id` | 120 |
| 실험 | A/B 실험 1개 | `experiments.experiment_id` (`EXP-001`~`EXP-005`) | 5 |

## 관계

| 부모 → 자식 | 키 | 카디널리티 | 확인한 것 |
|---|---|---|---|
| customers → usage_monthly | `customer_id` | 1 : 0..12 (월마다 한 행) | 고객×월 중복 0건, 고아 행 0건 |
| customers → support_tickets | `customer_id` | 1 : 다 | 문의 32,789건 모두 연결. 문의한 고객 23,398명 |
| agents → support_tickets | `agent_id` | 1 : 다 | 문의 전부 연결, 상담원 120명 모두 문의 있음 |
| support_tickets → csat_survey | `ticket_id` | 1 : 0..1 | 문의당 설문 최대 1건. 설문의 `customer_id` 는 문의의 고객과 9,687건 모두 같다 |
| customers → voc | `customer_id` | 1 : 다 | 고아 행 0건 |
| 방문자 → customers | `visitor_id` | 0..1 : 1 | **2025년 가입 고객 6,485명만** `visitor_id` 가 있다. 2024년 이전 가입 43,515명은 NULL. 방문자 173,515명은 고객이 아니다 |
| sessions → funnel_events | `session_id` | 1 : 다 | 301,053건 모두 연결 |
| 방문자 → experiment_assignments | `visitor_id` | 1 : 실험마다 0..1 | 실험×방문자 중복 0건 |
| campaigns → sessions · customers · ad_spend | `campaign_id` | 1 : 다 | 모두 연결. `customers.campaign_id` 도 2025년 가입 고객에게만 있다 |

## 고를 때

- «고객 수»를 물으면 **어느 날짜 기준 가입 상태인지** 먼저 맞춘다. 기본은 월말 유지 고객(정의서 `month_end_retained_customers`).
- 방문 → 가입 전환은 2025년 가입자만 볼 수 있다. 기존 고객의 웹 행동은 이 데이터에 없다.
- 문의 · 설문 단위 지표를 «고객 N명»으로 바꿔 말하지 않는다. 한 고객이 여러 번 문의한다.
