# 5-4 관측

이 문서는 ACCOUNT 도메인의 관측 스택, 요청을 추적할 식별자, 구조화 로그 이벤트, 오류 확인 위치, 지표, 트레이스, 알림, 수집 조건, 분석 이벤트를 정한다.

비밀값과 개인정보 취급 규칙은 보안에, 오류 로그 수준은 오류 처리에 있다. ([5-1-6 비밀값과 코드 취급](5-1-SECURITY.md#5-1-6-비밀값과-코드-취급), [5-3-8 로그와 Sentry](5-3-ERROR-HANDLING.md#5-3-8-로그와-sentry))

<br>

### 5-4-1 관측 스택

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    S["`**서버**
ACCOUNT 도메인`"]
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
    S -->|로그인, 연동, 이관 이벤트| AM["`**Amplitude**`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef ext fill:#F4F6F4,stroke:#9BA99E,color:#253C2C
    class S comp
    class F,OS,CW,DP,OD,G,SE,SL,AM ext
```

운영에서는 로그 라우터와 서버가 같은 호스트의 otel-agent로 보내고, otel-agent가 마냑 tailnet으로 관측 서버의 Collector에 넘긴다. 운영 전송 경로는 manyak-terraform `oci/prod`(otel-agent, fluent-bit) 기준이다. 공통 로그의 추가 OTLP 경로와 수신 확인 기준은 [백엔드 운영 관측](../../../platform/BACKEND/2-OBSERVABILITY.md#2-1-메트릭과-운영-연동)을 따른다. 위 그림은 도메인별 신호를 중심으로 표시한다.

<br>

### 5-4-2 상관관계 식별자

상관관계 필터는 모든 요청의 MDC에 다음 값을 기록한다. 로그와 Sentry는 같은 식별자 값을 사용한다.

| MDC 필드 | 값 | 규칙 |
|---|---|---|
| `request_id` | `req_` + UUID | 요청 헤더 값이 1~64자이고 영문, 숫자, 하이픈, 밑줄만이면 그대로 쓰고 없거나 조건에 어긋나면 새로 생성<br>응답 헤더로 반환 |
| `session_id` | `X-Manyak-Session-Id` | 없으면 `unknown` |
| `device_id_hash` | `device_hash_` + SHA-256(pepper + 원본) 앞 16자 | 원본은 저장하지 않음 |
| `platform` | `ios`, `android`, `web` | `X-Manyak-Platform`이 세 값 중 하나면 그 값<br>아니고 `X-Manyak-App-Version`이 있으면 `android`<br>둘 다 아니면 `unknown` |
| `app_version` | `X-Manyak-App-Version` | 1~50자가 아니거나 없으면 `unknown` |
| `sentry_event_id` | Sentry 이벤트 ID | 5xx를 Sentry로 보낸 요청만 |
| `traceId`, `spanId` | 현재 스팬 | 트레이스 전송을 비활성화해도 생성해 로그에 포함 |

| 식별자 | 기록 위치 | 연결 대상 |
|---|---|---|
| `request_id` | 로그 MDC, Sentry 태그, 분석 이벤트 | 한 요청의 로그와 이벤트 |
| `user_public_id` | 유예 적용 로그, 분석 이벤트 `user_id` | 회원 |
| 회원 내부 ID | 재사용 탐지 WARN, 재색인 요청 로그 | 회원 |

<br>

### 5-4-3 구조화 로그 이벤트

구조화 로그는 `event_name`을 맨 앞에 둔 JSON 형식으로 INFO 수준에 기록한다. 이벤트 이름은 snake_case다. `prod`, `dev`, `jsonlog` 프로파일에서만 JSON 형식을 쓴다. 그 외에는 콘솔 패턴을 쓴다. JSON에는 `service=manyak-server`가 붙는다. 인코더는 MDC 값을 최상위 필드에 기록한다.

| 단위 | 기록 시점과 이름 | 기록 내용 |
|---|---|---|
| 모든 API 요청 | 응답 종료<br>`api_request_completed`, 5xx는 `api_request_failed` | `endpoint`, `http_method`, `status_code`, `duration_ms`<br>실패 시 예외 클래스 이름 또는 상태 이름을 `error_code`로 추가 |
| 회전 유예 적용 | 유예 재응답<br>`refresh_reuse_grace_applied` | `user_public_id` |
| 재사용 탐지 | 유예 밖 재사용<br>평문 WARN | 회원 내부 ID, 세션 폐기 사실 |
| 체험 스냅샷 실패 | Redis 장애<br>평문 WARN | 회원 내부 ID, 예외 |
| 닉네임 변경 재색인 | 프로필 저장 뒤 STORY의 구독자가 남김<br>평문 INFO `nickname_reindex_requested` | 회원 내부 ID, 스토리 수 |
| 닉네임 접미 발급 | 5회 충돌 뒤<br>평문 INFO | 시도 횟수 |
| 프리셋 이미지 누락 | 기동 시<br>평문 WARN | 명사 |
| 프리셋 적재 | 기동 시<br>평문 INFO | 적재 수와 명사 수 |

<details>
<summary><b>예시: 유예 적용 로그 1줄</b></summary>

<br>

예시에는 가상 값을 썼다. 로그 프레임워크가 붙이는 필드는 생략했다.

```json
{"@timestamp":"2026-10-16T01:23:45.678Z","message":"event_name=refresh_reuse_grace_applied, user_public_id=3f2504e0-4f89-41d3-9a0c-0305e82c3301","level":"INFO","request_id":"req_0f1e2d3c4b5a69788796a5b4c3d2e1f0","session_id":"unknown","traceId":"4bf92f3577b34da6a3ce929d0e0e4736","spanId":"00f067aa0ba902b7","event_name":"refresh_reuse_grace_applied","user_public_id":"3f2504e0-4f89-41d3-9a0c-0305e82c3301","service":"manyak-server"}
```

</details>

<br>

### 5-4-4 오류 확인

| 기능 | 오류 조회 위치 |
|---|---|
| 로그인 | 분석 이벤트의 로그인 실패 `error_type`<br>Sentry `endpoint=/api/v1/auth/social/{provider}`, `/api/v1/auth/login/{provider}` |
| 토큰 회전 | 로그 `refresh_reuse_grace_applied`와 재사용 탐지 WARN<br>요청 로그의 `/api/v1/auth/token/refresh` 401 비율 |
| 이관 | 분석 이벤트의 이관 실패 `error_type`과 성공 이벤트의 `conflict_count`, `not_found_count` |
| 계정 연동 | 분석 이벤트의 연동 실패 `error_type` |
| 체험 스냅샷 | 스냅샷 실패 WARN |
| 프로필 | 요청 로그의 `/api/v1/users/me` 409 비율, 재색인 요청 로그 |
| 계정 정지와 해제 | 관리자 도메인의 감사 로그<br>요청 로그의 `/api/v1/admin/members/{memberId}/suspension` 상태 분포 |

<br>

### 5-4-5 지표

요청률, 오류율, 응답 시간은 공통 HTTP 지표로 본다.

| 지표 | 종류와 태그 | 의미 |
|---|---|---|
| `http.server.requests` | Timer<br>`uri`, `method`, `status`, `outcome` | 인증 경로의 요청률, 401과 403 비율, 응답 시간 |
| `manyak.app.update.required` | Counter<br>`platform` | 최소 버전보다 낮아 426으로 거절한 앱 요청 수 |

| 항목 | 기준과 제한 |
|---|---|
| 전송 여부 | 지표 전송을 켠 환경에서만 관측 서버 Prometheus로 전송 |
| 전송 주기 | 60초 간격 |
| 인스턴스 | 리소스 속성 `service.instance.id`가 기동마다 바뀜 |

<br>

### 5-4-6 트레이스

| 항목 | 내용 |
|---|---|
| 활성화와 표본 | 환경 변수로 켜며 기본값은 비활성 |
| 스팬 | HTTP 요청 아래에 JDBC(QUERY만, 바인딩 값 제외), Redis 스팬<br>소셜 제공자 공개 키 조회는 별도 스팬 없음 |
| 제외 | actuator 요청, Spring Security 내부 관측, 요청 밖 루트 DB와 Redis 관측은 노이즈 필터가 제외 |

<br>

### 5-4-7 알림

| 항목 | 기준 |
|---|---|
| 정기 보고 | 매일 오전 10시(KST), 지난 24시간 동안 발생한 운영 Sentry 오류 요약 |
| ACCOUNT에서 수집하는 오류 | 500 예상하지 못한 예외, Redis 장애로 인한 500<br>4xx 거절, 재사용 탐지는 Sentry에 없어 보고에 포함되지 않음 |
| 지표 기반 알림 | ACCOUNT 전용 규칙 없음 |
| 가입 Slack 알림 | 새 계정 생성(재가입 포함)이 커밋된 뒤 1회. 기존 계정 로그인과 동의 재제출에는 보내지 않음 ([2-2 운영 Slack 알림](../../../platform/BACKEND/2-OBSERVABILITY.md#2-2-운영-slack-알림))<br>제목 `*🎉 가입 {Google, Kakao, Apple}*`, 재가입이면 `*🎉 재가입 {제공자}*`<br>메타 닉네임, 플랫폼, 국가, 언어, 버전(가입을 완료한 요청 기준). 링크와 멘션 없음 |
| 탈퇴 Slack 알림 | 탈퇴가 커밋된 뒤 1회. 롤백되면 보내지 않고 전송 실패는 탈퇴에 영향 없음. 채널은 가입 알림과 같음<br>제목 `*👋 탈퇴 {Google, Kakao, Apple}*`. 제공자는 탈퇴 직전 활성 연동 중 가장 먼저 연결된 것이고 연동이 없으면 `*👋 탈퇴*`<br>메타 플랫폼, 국가, 언어, 버전(탈퇴 요청 기준). 닉네임, 링크, 멘션 없음 |

<br>

### 5-4-8 수집 조건과 실패 처리

**1. 데이터 범위**

| 데이터 | 현재 기록 방식 |
|---|---|
| 신원 증명, 코드 원문, 갱신 토큰 | 로그, Sentry, 분석 이벤트에 기록하지 않음<br>Apple 인가 코드, Apple 갱신 토큰, 클라이언트 비밀 JWT 포함 |
| 제공자 쪽 식별자, 이메일 | 로그, Sentry, 분석 이벤트에 기록하지 않음 |
| 디바이스 ID | 로그, Sentry, 이벤트 프로퍼티는 해시만<br>원문은 분석 이벤트의 `device_id`로만 Amplitude에 전달<br>분석 이벤트 경로에서는 원문을 저장하지 않음 |
| 닉네임, 페르소나 본문 | 로그에 기록하지 않음 |
| 요청 경로 | 요청 로그 `endpoint`와 Sentry breadcrumb에 기록<br>경로에 비밀값 없음 |
| Sentry 요청 필드 | 소셜 인증, 동의 완료, 호환 로그인, 토큰 회전, 로그아웃, 연동 재인증, 연동, 회원 탈퇴 경로의 본문, 헤더, 쿠키, 쿼리 제거<br>그 외 경로는 기본 수집 |
| Sentry 이벤트 | 5xx만 캡처<br>기본 개인정보 수집 끔<br>`request_id`, `platform`, `app_version`은 태그, `session_id`와 `device_id_hash`는 `identity` 컨텍스트, `unknown`은 제외 |

<br>

**2. 수집 실패**

| 상황 | 처리 |
|---|---|
| 분석 이벤트 전송 실패 | 비동기 호출 후 WARN으로만 기록하고 재시도 없음 |
| 로그인 실패 이벤트 | 회원 식별자를 포함하지 않고 게스트 식별 방식으로 발행<br>로그인 경로가 없는 제공자는 발행하지 않음 |
| Apple 토큰 저장 | 결과를 `event_name` `apple_token_exchange` 로그 한 줄로 남김<br>`result`는 저장 `stored`(INFO), 설정 없음 `config_missing`, 교환 실패 `exchange_failed`, 신원 불일치 `subject_mismatch`, 연동이 끊겨 바로 철회 `unlinked`, 대기열 초과 `queue_full`(WARN)<br>코드가 없거나 이미 저장된 토큰이 있으면 로그 없음<br>회원 공개 식별자와 결과, Apple 오류 응답의 `error` 값만 기록 |
| Apple 토큰 철회 | 결과를 `event_name` `apple_token_revocation` 로그 한 줄로 남김<br>`source`는 저장된 토큰 `stored`, 탈퇴 요청 코드 `code`<br>`result`는 철회 성공 `revoked`(INFO), 코드 없음 `code_missing`, 설정 없음 `config_missing`, 교환 실패 `exchange_failed`, 신원 불일치 `subject_mismatch`, 철회 실패 `revoke_failed`, 대기열 초과 `queue_full`(WARN)<br>저장된 토큰과 코드가 모두 없으면 코드 없음, 빈 코드는 코드 없음으로 기록<br>회원 공개 식별자와 결과, Apple 오류 응답의 `error` 값만 기록<br>Sentry와 분석 이벤트로 보내지 않음 |
| 이관 성공 이벤트 | 커밋 후 발행<br>롤백되면 발행하지 않음 |
| 회원 식별 실패 | 회원 이벤트의 공개 식별자를 찾지 못하면 WARN으로 기록하고 발행 생략<br>게스트 이벤트로 바꿔 발행하지 않음 |
| Sentry 캡처 실패 | SDK 내부에서 처리<br>DSN 없는 환경은 no-op |
| OTLP 전송 실패 | SDK로 배치 전송<br>실패분은 유실 |
| 미수집과 누락 | 수집 비활성화, 기록 실패, 전송 유실을 구분<br>기록이 없다는 이유만으로 요청이 없었다고 판단하지 않음 |

<br>

### 5-4-9 분석 이벤트

**서버 이벤트**

Amplitude HTTP API로 비동기 발행한다. 분석 전송을 켜고 API 키가 있는 환경에서만 전송한다. 로그인 이벤트 이름은 제공자별로 다르며 프로퍼티는 같다.

| 이벤트 | 시점 | 프로퍼티 |
|---|---|---|
| `server_login_googleLogin_processed_succeeded` | Google 로그인 완료 | `is_new_user`, `is_rejoined` |
| `server_login_googleLogin_processed_failed` | Google 로그인 실패 | `error_type` |
| `server_login_kakaoLogin_processed_succeeded` | Kakao 로그인 완료 | `is_new_user`, `is_rejoined` |
| `server_login_kakaoLogin_processed_failed` | Kakao 로그인 실패 | `error_type` |
| `server_login_appleLogin_processed_succeeded` | Apple 로그인 완료 | `is_new_user`, `is_rejoined` |
| `server_login_appleLogin_processed_failed` | Apple 로그인 실패 | `error_type` |
| `server_link_socialLink_processed_succeeded` | 계정 연동 성공 | `provider` |
| `server_link_socialLink_processed_failed` | 계정 연동 실패 | `provider`, `error_type` |
| `server_login_migration_processed_succeeded` | 이관 커밋, 부분 성공 포함 | `migrated_story_count`, `migrated_chat_count`, `already_owned_count`, `conflict_count`, `not_found_count` |
| `server_login_migration_processed_failed` | 이관 요청 실패 | `error_type` |
| `server_account_withdrawal_processed_succeeded` | 탈퇴 커밋 | `account_age_days`, `was_suspended` |
| `server_invite_redeem_processed_succeeded` | 초대 코드 제출 커밋 | `inviter_capped` |
| `server_invite_redeem_processed_failed` | 초대 코드 제출 거절 | `error_type`, `reason` |

| 공통 프로퍼티 | 값 |
|---|---|
| `user_id` | 회원이면 공개 식별자<br>로그인 실패와 동의 대기는 없음 |
| `device_id` | 요청 헤더 `X-Manyak-Device-Id` 원본<br>헤더가 없으면 게스트 이벤트는 `unknown`, 회원 이벤트는 생략<br>헤더가 없는 회원을 같은 기기로 묶는 것을 방지 |
| `device_id_hash` | 이벤트 프로퍼티는 디바이스 해시<br>헤더가 없으면 생략 |
| `session_id` | 정수 문자열일 때만 포함 |
| `request_id`, `is_logged_in` | 요청 문맥 |
| `platform` | 상관관계 식별자의 `platform`이 `ios`면 `iOS`, `android`면 `Android`, `web`이면 `Web`<br>`unknown`이면 생략 |
| `app_version` | `X-Manyak-App-Version` 헤더 값<br>1~50자가 아니거나 헤더가 없으면 생략 |
| `insert_id` | `{request_id}:{eventType}`<br>재시도 중복 제거 |
| `error_type` | `network`, `validation`, `server`<br>검증 실패는 `validation`, 공개 키 조회와 연결 실패는 `network`, 검증 통과 뒤 저장 실패는 `server` |
| `is_rejoined` | 이번 로그인에서 끊긴 연동을 재사용해 재가입 계정을 만들었으면 `true` |
| `account_age_days` | 가입부터 탈퇴까지 지난 일수 |
| `was_suspended` | 탈퇴 직전 정지 상태였으면 `true` |
| `inviter_capped` | 초대자가 월 상한에 도달해 초대자 적립만 건너뛰었으면 `true` |
| `reason` | 초대 코드 제출 거절 사유<br>`invalid_format`, `not_found`, `self_code`, `already_redeemed`, `inviter_withdrawn`, `inviter_unavailable`, `inviter_newer` |

- `device_id` 원본은 클라이언트가 같은 Amplitude 프로젝트에 직접 보내는 기기 식별자와 같은 값이다. 서버 이벤트는 이 값으로 클라이언트 이벤트와 같은 기기 프로필에 병합된다. 분석 이벤트 경로에서는 원본을 요청 처리 중 Amplitude 발송까지만 전달하고 저장하지 않는다. 동의 대기의 원문 보관은 보존 요구사항의 기존 규칙을 따른다([2-5 데이터 보존](2-REQUIREMENTS.md#2-5-데이터-보존)). 알림 서비스가 호출하는 내부 API에는 원본 헤더가 없어 헤더 없음 규칙을 따른다.
- `platform`과 `app_version`은 이벤트 프로퍼티가 아니라 Amplitude 이벤트의 기기 필드다. 클라이언트 SDK가 이벤트를 늦게 올려도 서버 이벤트가 요청의 플랫폼으로 잡힌다. 플랫폼을 판정하지 못한 요청은 생략하고 Amplitude가 그 사용자에게 아는 플랫폼을 따른다. 알림 서비스가 호출하는 내부 API가 여기에 든다. 이 규칙은 CHAT, STORY, PAYMENT의 서버 이벤트에도 같다.
- 로그인 성공 이벤트는 소셜 인증 완료, 동의 완료, 호환 로그인에서 요청당 1회다. 동의 대기 단계에서는 발행하지 않는다.
- 실패 이벤트는 서비스 판정 단계에 도달한 요청만 집계한다. 요청 형식 검증과 인증 단계에서 거절된 요청은 집계하지 않는다.
- 이관 카운트의 합은 제출 총수와 같다. 제출 배열이 둘 다 비면 발행하지 않는다.
- 연동 실패의 `error_type`은 3가지 값만 쓴다. 같은 회원과 타 회원의 충돌을 구분하면 특정 소셜 계정의 가입 여부를 알려주는 신호가 된다.
- 탈퇴와 초대 제출 이벤트는 트랜잭션 커밋 후에 발행한다. 거절 이벤트는 자격 판정에서 거절할 때 발행한다.
- 로그아웃, 프로필, 페르소나, 동의에는 서버 이벤트가 없다. 로그아웃은 클라이언트 이벤트로, 프로필과 페르소나는 클라이언트의 완료 이벤트로, 동의는 로그인 성공 이벤트로 확인한다.
