# 5-4 관측

이 문서는 MODERATION 도메인의 관측 스택, 요청과 실행을 추적할 식별자, 구조화 로그 이벤트, 오류 확인 위치, 지표, 트레이스, 알림, 수집 조건을 정한다.

입력 원문과 식별자 취급 규칙은 보안에, 오류 로그 수준은 오류 처리에 있다. ([5-1-7 식별자와 개인정보](5-1-SECURITY.md#5-1-7-식별자와-개인정보), [5-3-8 로그와 Sentry](5-3-ERROR-HANDLING.md#5-3-8-로그와-sentry))

<br>

### 5-4-1 관측 스택

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    S["`**서버**
MODERATION 도메인`"]
    S -->|표준 출력 JSON| F["`**로그 라우터**
Fluent Bit`"]
    F -->|OTLP 로그| C["OpenTelemetry Collector"]
    S -->|OTLP 트레이스| C["OpenTelemetry Collector"]
    C --> DP["`**Data Prepper**`"]
    DP -->|로그와 트레이스 인덱스| OS["`**OpenSearch**`"]
    OS --> OD["`**OpenSearch Dashboards**`"]
    S -->|OTLP 지표| C
    C -->|지표| G["`**Prometheus**`"]
    S -->|5xx| SE["`**Sentry**`"]
    SE -->|일일 요약| SL["`**Slack**`"]
    S -->|보류 알림, 차단 알림| SL
    S -->|헤더 전달| AI["`**AI 서버**`"]
    AI --> LF["`**Langfuse**`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef ext fill:#F4F6F4,stroke:#9BA99E,color:#253C2C
    class S comp
    class F,OS,CW,DP,OD,G,SE,SL,AI,LF ext
```

운영에서는 로그 라우터와 서버가 같은 호스트의 otel-agent로 보내고, otel-agent가 마냑 tailnet으로 관측 서버의 Collector에 넘긴다. 운영 전송 경로는 manyak-terraform `oci/prod`(otel-agent, fluent-bit) 기준이다. 공통 로그의 추가 OTLP 경로와 수신 확인 기준은 [백엔드 운영 관측](../../../platform/BACKEND/2-OBSERVABILITY.md#2-1-메트릭과-운영-연동)을 따른다. 위 그림은 도메인별 신호를 중심으로 표시한다.

<br>

### 5-4-2 상관관계 식별자

상관관계 필터는 모든 요청의 MDC에 다음 값을 기록한다. 로그와 Sentry는 같은 식별자를 사용한다. 실행기는 요청과 분리되어 있으므로 선점마다 새 요청 ID를 만들어 워커 스레드의 MDC에 넣고 AI 호출 헤더와 완료 이벤트까지 전파한다.

| MDC 필드 | 값 | 규칙 |
|---|---|---|
| `request_id` | 요청 헤더 값, 없으면 `req_` + UUID<br>실행은 선점마다 새 UUID | 생성한 값은 응답 헤더로 반환<br>접수 요청의 값은 제출본에 저장하지 않음 |
| `session_id` | `X-Manyak-Session-Id` | 없으면 `unknown`<br>실행에는 없음 |
| `device_id_hash` | `device_hash_` + SHA-256(pepper + 원본) 앞 16자 | 원본은 저장하지 않음<br>실행에는 없음 |
| `platform`, `app_version` | 요청 플랫폼과 앱 버전 | ACCOUNT와 같음 ([ACCOUNT 5-4-2 상관관계 식별자](../../ACCOUNT/BACKEND/5-4-OBSERVABILITY.md#5-4-2-상관관계-식별자))<br>실행에는 없음 |
| `sentry_event_id` | Sentry 이벤트 ID | 5xx를 Sentry로 보낸 요청만 |
| `traceId`, `spanId` | 현재 스팬 | 트레이스 전송을 비활성화해도 생성 |

| 식별자 | 기록 위치 | 연결 대상 |
|---|---|---|
| `request_id` | 로그 MDC, Sentry 태그, AI 서버 Langfuse 메타데이터 | 한 실행의 서버 로그와 AI 판정 기록 |
| 제출본 공개 식별자 | AI 요청 본문, Langfuse 메타데이터, 보류 알림, 완료 이벤트 | 제출본 |
| 제출본 내부 ID와 회차 | 실행 WARN 로그 | 실행 1회 |
| 스토리 공개 식별자 | 수정 검수의 AI 요청 본문, Langfuse 메타데이터 | 스토리 |

<br>

### 5-4-3 구조화 로그 이벤트

구조화 로그는 `event_name`을 맨 앞에 둔 JSON 형식으로 INFO 수준에 기록한다. 이벤트 이름은 snake_case다. `prod`, `dev`, `jsonlog` 프로파일에서만 JSON 형식을 쓴다. 그 외에는 콘솔 패턴을 쓴다. JSON의 `service`는 `manyak-server`다. 인코더는 MDC 값을 최상위 필드에 기록한다.

| 단위 | 기록 시점과 이름 | 기록 내용 |
|---|---|---|
| 모든 API 요청 | 응답 종료<br>`api_request_completed`, 5xx는 `api_request_failed` | `endpoint`, `http_method`, `status_code`, `duration_ms`<br>실패 시 예외 클래스 이름 또는 상태 이름을 `error_code`로 추가 |
| 실행 실패 | AI 호출, 이미지 복사, 응답 검증 실패<br>평문 WARN `moderation_execution_failed` | 제출본 내부 ID, 회차, 예외 클래스, HTTP 상태 |
| 실행 지연 | 회차 확인과 결과 기록의 DB 장애<br>평문 WARN `moderation_execution_deferred` | 제출본 내부 ID, 회차, 예외 클래스 |
| 전달 지연 | 실행기 거부<br>평문 WARN `moderation_dispatch_deferred` | 제출본 내부 ID, 회차, 예외 클래스 |
| 보류 | 웹훅 미설정으로 전송하지 않을 때<br>평문 WARN `moderation_held` | 제출본 공개 식별자, 종류, 사유 코드, 시도 횟수 |
| 보류 알림 실패 | Slack 전송 실패<br>평문 WARN `moderation_hold_notification_failed` | 제출본 공개 식별자, 예외 클래스 |
| 공개 중단 | 공개 중단 커밋 뒤<br>`story_taken_down` | `story_public_id`, `reason_code`<br>`previous_visibility` = 공개 중단 전 공개 범위<br>`failed_submission_public_id` = 실패로 끝낸 대기 중 제출본, 없으면 `null`<br>`notified` = 공개 중단 이벤트를 발행했는지이며 소유 회원이 탈퇴했으면 `false`<br>입력 사유, 메모, 제목은 기록하지 않음 |
| 공개 검수 접수 | 간편 제작 완성이나 공개 전환이 공개 검수 행을 저장한 커밋 뒤<br>`story_publish_review_requested` | `story_public_id`, `submission_public_id`<br>`trigger` = `COMPLETION`, `VISIBILITY_CHANGE` |
| 공개 검수 종료 | 공개 검수 결과를 반영한 커밋 뒤<br>`story_publish_review_completed` | `story_public_id`, `submission_public_id`, `status`<br>`backfill` = 반영 전 표시가 없었는지<br>`visibility` = 반영 뒤 공개 범위 |
| 일괄 검수 채우기 | 행을 넣은 주기마다<br>`story_publish_backfill_enqueued`, 대상이 없으면 `story_publish_backfill_exhausted` | `inserted`, `skipped_conflict`, `pending_before` |
| 일괄 검수 삽입 실패 | 채우기가 한 스토리의 공개 검수 행 삽입에 실패해 그 스토리를 건너뛸 때<br>`cause` = `data`면 경고, `unexpected`면 오류와 메시지를 뺀 스택(원래 예외 타입 이름과 원인 사슬만)<br>`story_publish_backfill_enqueue_failed` | `story_public_id`, `cause` = `data`(폼 저장값 없음, JSON 변환 실패), `unexpected`(그 밖)<br>`error` = 예외 클래스 이름 |
| 일괄 검수 정지 | 연속 실패 정지, 마감, 삽입 실패 상한, 대상 목록 오류를 처음 판정한 주기<br>삽입 실패 상한과 대상 목록 오류는 오류, 나머지는 정보<br>`story_publish_backfill_paused` | `reason` = `CONSECUTIVE_FAILURES`, `DEADLINE`, `ENQUEUE_FAILURE_LIMIT`, `INVALID_TARGET_IDS`(설정 값은 기록하지 않음)<br>`held_streak` = 연속 보류 건수(`ENQUEUE_FAILURE_LIMIT` 외)<br>`failed_stories`, `limit` = 기억한 실패 스토리 수와 상한(`ENQUEUE_FAILURE_LIMIT`) |
| 일괄 검수 dry run | dry run 호출을 실행 슬롯에 넘긴 주기<br>`story_publish_backfill_dry_run_started` | `started`, `in_flight_before` |
| 일괄 검수 dry run 판정 | dry run 한 건의 AI 응답을 받았을 때<br>`story_publish_backfill_dry_run` | `story_public_id`, `decision`<br>`rules` = 반려 카테고리(`rule`)를 중복 없이 정렬해 쉼표로 이음, 없으면 `-`<br>`error_code`, `image_error_codes`, 없으면 `-`<br>반려 사유 문장, 폼 내용은 기록하지 않음 |
| 일괄 검수 dry run 실패 | dry run 한 건의 폼 조립이나 AI 호출이 예외로 끝났을 때<br>평문 WARN `story_publish_backfill_dry_run_failed` | `story_public_id`, 예외 클래스, HTTP 상태(없으면 `null`) |
| 반려 재사용 | 내용이 같아 AI 없이 반려를 돌려준 커밋 뒤<br>`story_publish_review_reused` | `story_public_id`, `submission_public_id` |
| 끝난 행 삭제 | 공개 전환이나 내용 수정이 끝난 미승인 수정본 행이나 공개 검수 반려본, 실패본을 지우기 직전, 트랜잭션 안<br>`moderation_finished_submission_removed` | `story_public_id`, `submission_public_id`, `kind`, `status`, `error_code`<br>`issue_rules` = 위반 항목의 사유 분류(`rule`)를 중복 없이 정렬해 쉼표로 이음, 없으면 `-`<br>반려 사유 문장, 폼 내용, 회원 식별자는 기록하지 않음<br>대기 행을 수정본으로 바꿀 때는 끝난 행이 아니라 기록하지 않음 |
| 작성자 차단 | 새 차단 행 커밋 뒤<br>`author_blocked` | `block_public_id`, `story_public_id`<br>차단한 회원과 작성자 식별자, 닉네임은 기록하지 않음 |
| 작성자 차단 해제 | 행을 지운 커밋 뒤<br>`author_unblocked` | `block_public_id`, `by` = `BLOCK_ID`, `STORY` |
| 차단 알림 실패 | Slack 전송 실패, 웹훅 미설정, 실행기 거부<br>평문 WARN `author_block_notification_failed` | 차단 공개 식별자, 예외 클래스 |
| 공개 중단 해제 | 공개 중단 표시를 지운 승인 커밋 뒤<br>`story_takedown_cleared` | `story_public_id`, `submission_public_id`<br>`visibility` = 승인 적용 뒤 공개 범위 |

- 판정 결과 자체는 로그에 남기지 않는다. 결과는 제출본 행과 AI 서버의 Langfuse 기록에 있다.
- 검수 완료 알림의 발송 로그는 NOTIFICATION 세트에 있다.

<br>

### 5-4-4 오류 확인

| 기능 | 오류 조회 위치 |
|---|---|
| 접수, 조회, 재제출, 취소 | 요청 로그의 `/api/v1/stories/general`, `/api/v1/stories/{storyId}`, `/api/v1/stories/submissions` 상태 분포<br>Sentry `endpoint` 태그 |
| 실행 | 로그 `moderation_execution_failed`의 예외 클래스와 HTTP 상태, 트레이스 `story.moderation.run` |
| 판정 내용 | AI 서버 Langfuse의 제출본 식별자 검색 |
| 일괄 검수 비용 실측 | Langfuse의 검수 모델 호출을 일괄 검수 행의 제출본 공개 식별자로 걸러 토큰 합계를 봄<br>제출 종류를 Langfuse 메타데이터에 싣는 일은 AI 서버 변경이라 AI 세트에서 정하며 그 전까지 식별자 목록으로 거름 |
| 재시도와 보류 | 관리자 보류 목록<br>제출본 행의 재시도 횟수와 다음 시도 시각<br>보류 알림 Slack 메시지<br>해제 이력은 관리자 도메인의 감사 로그 |
| 임대 복구 | 제출본 행의 임대 시작 시각과 회차<br>로그 `moderation_execution_deferred`, `moderation_dispatch_deferred` |
| 승인 적용 실패 | 제출본 `errorCode` `APPLY_FAILED` |
| 공개 검수 | 로그 `story_publish_review_requested`, `story_publish_review_completed`<br>관리자 보류 목록의 종류 `PUBLISH`<br>제출본 테이블의 종류 `PUBLISH` 상태 분포 |
| 일괄 검수 | 로그 `story_publish_backfill_enqueued`, `story_publish_backfill_exhausted`, `story_publish_backfill_enqueue_failed`(`cause`가 `unexpected`면 오류와 스택)와 지표 `story.publish_backfill.enqueue_failures`<br>삽입 실패 상한 정지는 오류 로그 `story_publish_backfill_paused` `ENQUEUE_FAILURE_LIMIT`와 지표 `story.publish_backfill.enqueue_failure_limit_reached`<br>대상 목록 오류는 오류 로그 `story_publish_backfill_paused` `INVALID_TARGET_IDS`<br>dry run은 로그 `story_publish_backfill_dry_run`, `story_publish_backfill_dry_run_failed`와 지표 `story.publish_backfill.dry_run`, `story.publish_backfill.dry_run_rules`<br>남은 대상 수는 4-1-15의 운영 집계 쿼리 |
| 작성자 차단 | 요청 로그의 `/api/v1/stories/{storyId}/author-block`, `/api/v1/users/me/blocks` 상태 분포<br>로그 `author_blocked`, `author_unblocked`, `author_block_notification_failed`<br>운영 Slack 차단 알림 |
| 공개 중단 | 관리자 도메인 감사 로그의 `STORY_TAKEN_DOWN`<br>로그 `story_taken_down`, `story_takedown_cleared`<br>요청 로그의 `/api/v1/admin/moderation/stories/{storyId}/takedown` 상태 분포<br>공개 중단으로 끝낸 제출본은 `errorCode` `STORY_TAKEN_DOWN` |

<br>

### 5-4-5 지표

| 지표 | 종류와 태그 | 의미 |
|---|---|---|
| `story.moderation.run` | 관측 스팬<br>`attempt` = 회차, `kind` = 제출 종류, `backfill` = 일괄 검수 행인지 | 선점 1회의 실행 시간<br>이미지 복사, AI 호출, 결과 기록 포함<br>종류별로 공개 검수의 실행 시간과 건수를 나눠 봄 |
| `story.author_block.requests` | Counter<br>`outcome` = `created`, `existing`, `self`, `not_blockable`, `not_found` | 차단 요청 결과 분포 |
| `story.author_block.notification.rejected` | Counter | 커밋 뒤 차단 알림 작업을 실행기가 거부한 건수<br>거부돼도 차단 응답과 행은 그대로이며 `author_block_notification_failed` 경고를 함께 남김 |
| `story.publish_backfill.enqueue_failures` | Counter<br>`cause` = `data`, `unexpected`<br>`error` = 예외 클래스 이름 | 일괄 검수 채우기의 스토리 단위 삽입 실패 건수<br>`story_publish_backfill_enqueue_failed`와 같은 때 늘어남 |
| `story.publish_backfill.enqueue_failure_limit_reached` | Counter | 삽입 실패 상한에 닿아 일괄 검수가 멈춘 횟수<br>정지 상태로 바뀐 주기에 한 번 늘어남 |
| `story.publish_backfill.dry_run` | Counter<br>`decision` = `APPROVED`, `REJECTED`, `FAILED` | dry run 판정 건수<br>오류 코드가 있는 응답과 예외는 `FAILED` |
| `story.publish_backfill.dry_run_rules` | Counter<br>`rule` = 반려 카테고리 | dry run 반려 카테고리별 스토리 수<br>한 스토리에 같은 카테고리가 여러 칸이면 1로 셈 |
| `http.server.requests` | Timer<br>`uri`, `method`, `status`, `outcome` | 접수와 제출본 API의 요청률과 오류율 |

| 항목 | 기준과 제한 |
|---|---|
| 전송 여부 | 지표 전송을 켠 환경에서만 관측 서버 Prometheus로 전송 |
| 전송 주기 | 60초 간격 |
| 인스턴스 | 리소스 속성 `service.instance.id`가 기동마다 바뀜<br>여러 태스크의 누적 건수는 인스턴스별로 합산 |
| 결과 분포 | 승인, 반려, 실패의 건수 지표는 없음<br>제출본 테이블의 종류와 상태로 집계 |
| 차단 수 | 지표와 관리자 API를 두지 않음<br>필요할 때 운영 DB에서 읽기 전용 집계 쿼리로 봄(아래) |
| 스텁 환경 | AI를 호출하지 않아 실행 시간이 실제와 다름 |

<details>
<summary><b>운영자 확인 쿼리: 차단 수</b></summary>

<br>

운영 DB 읽기 전용 연결에서 건수만 센다. 회원 식별자와 닉네임은 조회하지 않는다.

```sql
-- 전체 차단 수와 최근 7일 새 차단 수
SELECT count(*) AS total,
       count(*) FILTER (WHERE created_at >= now() - interval '7 days') AS last_7_days
FROM user_blocks;

-- 받은 차단 수별 작성자 수 분포
SELECT blocked_count, count(*) AS authors
FROM (SELECT blocked_user_id, count(*) AS blocked_count
      FROM user_blocks GROUP BY blocked_user_id) t
GROUP BY blocked_count
ORDER BY blocked_count DESC;
```

</details>

<br>

### 5-4-6 트레이스

| 항목 | 내용 |
|---|---|
| 활성화와 표본 | 환경 변수로 켜며 기본값은 비활성 |
| 접수 스팬 | HTTP 요청 아래에 JDBC(QUERY만, 바인딩 값 제외) 스팬 |
| 실행 스팬 | 선점마다 `story.moderation.run` 루트 스팬<br>아래에 AI 호출(`traceparent` 전파)과 JDBC 스팬 |
| 제외 | 폴러의 주기 실행 자체, actuator 요청, Spring Security 내부 관측, 요청 밖 루트 DB와 Redis 관측은 노이즈 필터가 제외 |

<br>

### 5-4-7 알림

| 항목 | 기준 |
|---|---|
| 보류 알림 | 보류 전환 커밋 후 Slack Incoming Webhook으로 1회<br>전용 웹훅을 설정하지 않으면 신고 웹훅 사용, 둘 다 없으면 경고 로그 ([2-2 운영 Slack 알림](../../../platform/BACKEND/2-OBSERVABILITY.md#2-2-운영-slack-알림))<br>제목 `*⏸️ 검수 보류 {제출 종류} {보류 사유}*` 뒤에 담당자 멘션<br>제출 종류는 `CREATE` `생성`, `UPDATE` `수정`, `PUBLISH` `공개 검수`<br>메타 `시도 {횟수}회`, 이어서 제출본에 저장한 접수 요청의 플랫폼, 국가, 언어, 버전, 끝에 제출본 상세 링크(`/moderation/submissions/{제출본 공개 식별자}`) |
| 일괄 검수 정지 알림 | 연속 실패 정지를 처음 판정했을 때 보류 알림과 같은 웹훅에 1회<br>제목 `*일괄 검수 정지 연속 보류 {N}건*`, 담당자 멘션 |
| 차단 알림 | 새 차단 커밋 후 비동기로 신고 웹훅에 1회<br>제목 `*작성자 차단 "{기준 스토리 제목 앞 20자}"*`, 관리자 스토리 상세 링크<br>멘션 없음, 차단한 회원의 닉네임과 요청 메타는 싣지 않음 |
| 정기 보고 | 매일 오전 10시(KST), 지난 24시간 동안 발생한 운영 Sentry 오류 요약 |
| MODERATION에서 수집하는 오류 | 500 예상하지 못한 예외, 503 이미지 저장소 미설정<br>4xx 거절, 반려, 실행 실패, 재시도와 보류는 Sentry에 없어 보고에 포함되지 않음 |
| 지표 기반 알림 | MODERATION 전용 알림 규칙 없음 |

<br>

### 5-4-8 수집 조건과 실패 처리

**1. 데이터 범위**

| 데이터 | 현재 기록 방식 |
|---|---|
| 입력 원문, 검수 입력, AI 응답 본문 | 로그와 Sentry에 싣지 않음<br>원문과 판정은 AI 서버의 Langfuse에서 관리 |
| 이미지 URL과 객체 키 | 로그에 싣지 않음 |
| 보류 알림 | 제출본 공개 식별자, 종류, 사유 코드, 시도 횟수만 |
| 차단 알림 | 기준 스토리 제목 앞 20자와 관리자 링크만 |
| 차단 로그 | 차단과 기준 스토리의 공개 식별자만 |
| 공개 중단 메모와 입력 사유 | 로그와 Sentry에 싣지 않음<br>메모는 감사 로그에만, 입력 사유는 스토리 행과 감사 로그와 알림에 있음 |
| 웹훅 주소와 응답 | 로그에 싣지 않음 |
| Sentry 요청 필드 | 기본 수집 |
| Sentry 이벤트 | 5xx를 전부 캡처<br>기본 개인정보 수집 비활성화 |
| 로그 `message` | 실행 로그는 예외 클래스 이름만<br>예외 메시지와 스택트레이스는 기록하지 않음 |

<br>

**2. 수집 실패**

| 상황 | 처리 |
|---|---|
| 지표 전송 실패 | SDK로 배치 전송<br>전송에 실패한 지표는 유실 |
| Sentry 캡처 실패 | SDK 내부에서 처리<br>DSN 없는 환경은 no-op |
| 보류 알림 전송 실패 | 경고 로그만<br>재전송 없음 |
| 차단 알림 전송 실패 | 경고 로그만<br>재전송 없음 |
| 실행 로그 부재 | 성공한 실행은 WARN을 남기지 않음<br>기록이 없다는 이유만으로 실행되지 않았다고 판단하지 않음 |
