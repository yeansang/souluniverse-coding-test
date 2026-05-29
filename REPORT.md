# 코딩 테스트 제출 리포트

### AI 사용 범위

다음과 같은 범위에서 AI를 사용하였습니다.

- 직접 파악한 원인에 대한 추가 개선
- 서술 내용에 대한 추가 검증 및 다듬기

---

## Part A — Flutter 버그 수정

### 수정한 버그 목록

| # | 파일 경로                   | 수정 내용                                                  | 원인 분석                                                                                                     |
| - | --------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| 1 | home_page.dart              | 닉네임 실시간 반영을 위해 MeState를 watch하도록 변경       | 기존에 read로 최초 빌드시에만 1회 데이터를 가져오도록 되어있었음                                              |
| 2 | me_state.dart               | removeFavoriteCounselor 구현 수정                          | where의 조건이 잘못 지정되어 있었음                                                                           |
| 3 | consultation_room_page.dart | 스크롤 오류 수정, 초기 채팅 로딩 수정, 채팅 발송 오류 수정 | 하단 스크롤시 화면 갱신 전 스크롤로 오류 발생, 초기 채팅 로딩 완료시 화면 갱신 누락, 채팅 발송 관련 로직 누락 |
| 4 | chats_repository.dart       | 실시간 로직 추가                                           | 실시간 로직 이관                                                                                              |
| 5 | chat_state.dart             | notifier형태로 구현                                        | 상태 관리용으로 추가                                                                                          |

### 기타 의견

home page의 경우 단순 오류 수정으로 많은 수정은 없었습니다. consultation room
page의 경우 기존에 데이터를 가져오는 로직이 혼재되어있어 추후 유지 보수에 문제가
생길수 있어 해당 로직을 별도 state로 분리하고 repository와 page가 분리될수
있도록 수정하였습니다.

---

## Part B — SQL 쿼리 개선

### B-2-1. 일별 상담 완료 통계

**문제점:**

where절에서 status조건이 뒤에 위치해서 효율적이지 못했고,DATE_FORMAT함수를
사용해서 불필요한 계산을 추가로 하고 있었습니다.

**개선된 쿼리:**

```sql
SELECT
    DATE(created_at) AS consult_date,
    COUNT(*) AS consult_count,
    AVG(total_billed_cookies) AS avg_cookies
FROM chat_rooms
WHERE status = 'ended'
AND created_at >= DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY DATE(created_at)
ORDER BY consult_date;

-- 인덱스
CREATE INDEX idx_chat_rooms_status_created_at
ON chat_rooms(status, created_at);
```

**개선 이유:**

기존 where절에서는 status를 뒤에 사용해서 효율적이지 못했는데 앞으로 위치를
옮기고 추가로 불필요하게 사용되던 DATE_FORMAT함수를 제거하고 범위 검색이 되도록
수정하였습니다. 추가로 (status, created_at)으로 인덱스를 추가하여 status가 먼저
인덱싱 되어 뒤에 따라오는 created_at에 대한 범위를 좁히는데 도움을 줍니다.

### B-2-2. 상담사 목록 N+1 쿼리

**문제점:**

문제에 주어진대로 현재 온라인인 상담사에 대해 쿼리 한 뒤에 해당 내용을 가지고
다시 step2 쿼리를 n번 반복하여 총 채팅 횟수를 구하는 방식이라 효율적이지 못하고
n+1회의 쿼리 요청이 발생중 입니다.

**개선된 쿼리:**

```sql
SELECT
    u.id AS user_id,
    u.nickname,
    u.gender,
    u.birth_year,
    COUNT(cr.id) AS total_chat_count
FROM counselors c
JOIN users u 
    ON c.user_id = u.id
LEFT JOIN chat_rooms cr 
    ON cr.counselor_id = c.id 
    AND cr.status = 'ended'
WHERE c.is_online = 1
  AND u.status = 'active'
GROUP BY
    u.id,
    u.nickname,
    u.gender,
    u.birth_year
ORDER BY
    total_chat_count DESC;

-- 인덱스
CREATE INDEX idx_chat_rooms_counselor_status ON chat_rooms (counselor_id, status);
```

**개선 이유:**

먼저 상담사 테이블을 먼저 조회하여 현재 온라인인 상담사만을 추려냈습니다. 그다음
LEFT JOIN을 통해 상담 이력을 조인하고 집계쿼리를 통해 상담 횟수를 가져오는
방식으로 n+1 쿼리 문제를 해결했습니다. 해당 개선으로 기존 n+1회의 쿼리가 1회의
쿼리로 줄어들어 효율적입니다. 추가로 chat_rooms에서 (counselor_id, status)를
인덱싱하여 count함수 실행시 속도가 빨라지도록 하였습니다.
