# 상담 테이블

상담 문의, 만족도 설문, 상담원, VOC. 상담 만족도 · 재문의 · 해결 시간 · VOC 질문은 여기서 시작한다.

## 대상 구분

**«상담 만족도의 대상»은 고객이 아니라 문의다.** 한 고객이 여러 번 문의한다(문의 32,789건 / 문의한 고객 23,398명).
**«문의»와 «VOC»는 다른 테이블이다** — 상담 문의는 `support_tickets`, 고객의 소리 접수는 `voc`.

## 표준 거르기

늘 넣는 거르기는 없다. 상담 만족도 정의서(`support_satisfaction_rate`)는 퇴사한 상담원이 응대한 문의를 뺀다: `JOIN agents a ON a.agent_id = t.agent_id … AND NOT a.is_resigned`.

---

## support_tickets
**한 행**: 문의 1건 · 32,789행 · **기본 키** `ticket_id` · **기간** 2025-01-01 ~ 2025-12-31

| 컬럼 | 형식 | 뜻 | 주의 |
|---|---|---|---|
| **ticket_id** | VARCHAR | 문의 키 | `T000001` 형식 |
| **customer_id** · **agent_id** | VARCHAR | 고객 · 상담원 | 모두 연결됨 |
| **created_date** | DATE | 접수일 | 상담 만족도의 기간 기준 |
| contact_channel | VARCHAR | 채널 | 앱 · 이메일 · 전화 · 챗봇 |
| ticket_category · status | VARCHAR | 유형 · 상태 | |
| duration_min · resolution_hours | 숫자 | 상담 시간 · 해결 시간 | |
| is_recontact | BOOLEAN | 재문의인지 | |

## csat_survey
**한 행**: 설문 1건 · 9,687행 · **기본 키** `survey_id` · **기간** 2025-01-02 ~ 2026-01-03

| 컬럼 | 형식 | 뜻 | 주의 |
|---|---|---|---|
| **ticket_id** | VARCHAR | 어느 문의의 설문인지 | 문의당 최대 1건 |
| **csat** | INTEGER | 만족도 1~5점 | 빈 값 없음. 만족 = 4점 이상 |
| survey_date | DATE | 응답일 | 문의일보다 늦다. 월 말 문의는 다음 달에 응답이 온다 |
| nps | INTEGER | 추천 의향 | CSAT 과 다른 점수 |
| customer_id | VARCHAR | 응답 고객 | 문의의 `customer_id` 와 항상 같다 — 문의를 거쳐 조인하면 된다 |

## agents
**한 행**: 상담원 1명 · 120행 · **기본 키** `agent_id`

| 컬럼 | 형식 | 뜻 | 주의 |
|---|---|---|---|
| **is_resigned** | BOOLEAN | **지금** 퇴사 상태 | 재직 107명 · 퇴사 13명, 빈 값 없음. 퇴사일은 없다 |
| team | VARCHAR | 팀 | 가입팀 · 요금팀 · 일반 · 품질팀 · 해지방어팀 |
| hire_date · job_satisfaction · burnout_score · training_hours | | 상담원 속성 | |

## voc
**한 행**: VOC 접수 1건 · 7,718행 · **기본 키** `voc_id` · **기간** 2025-01-01 ~ 2025-12-31
주요 컬럼: `customer_id`, `received_date`, `contact_channel`, `voc_type`(문의 · 불만 · 제안 · 칭찬), `voc_category`, `sentiment`(긍정 · 부정 · 중립), `content`(자유 텍스트).

---

## 예시 쿼리

### 채널별 상담 만족도 (2025-12)
```sql
SELECT t.contact_channel,
       COUNT(DISTINCT t.ticket_id) AS responded,
       ROUND(100.0 * COUNT(DISTINCT t.ticket_id) FILTER (WHERE s.csat >= 4)
             / NULLIF(COUNT(DISTINCT t.ticket_id), 0), 2) AS satisfaction_pct
FROM support_tickets t
JOIN csat_survey s ON s.ticket_id = t.ticket_id
JOIN agents a ON a.agent_id = t.agent_id
WHERE t.created_date BETWEEN DATE '2025-12-01' AND DATE '2025-12-31'
  AND NOT a.is_resigned
GROUP BY 1 ORDER BY 1
```
정의서의 최소 표본은 분모 300건이다. 2025-12 를 채널별로 나누면 전화(320)만 넘고 앱 159 · 챗봇 197 · 이메일 93 은 못 미치므로, 그 채널의 비율은 보고하지 않거나 여러 달을 묶는다.

---

## 자주 틀리는 곳

1. **설문 응답일(`survey_date`)로 달을 나눈다** — 정의서의 기간 기준은 문의 접수일(`created_date`)이다.
2. **분모를 접수 문의 전체로** — 응답률에 따라 숫자가 움직인다(2025-12: 20.76%). 버린 정의다.
3. **`is_resigned` 를 그 시점 재직 여부로 읽는다** — 지금 상태다. 누가 퇴사하면 지난 달 값도 바뀐다.
4. **최근 달 값을 확정치로 본다** — 그 달 말 문의의 설문이 다음 달에 들어오면 값이 바뀐다.
