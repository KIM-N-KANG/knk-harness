# 6. 배포

이 문서는 MODERATION 도메인이 포함된 서버의 배포 단위와 의존 대상, 배포 경로, 이 도메인이 읽는 환경 변수와 시크릿, 배포 조건, 설정 변경, 적용과 복구 절차를 정한다.

서버 전체 배포 절차 중 MODERATION 도메인과 관련된 항목만 다룬다.

재시도 간격과 시간 한도는 오류 처리에, 관측 스택과 조회 도구는 관측에 있다. ([5-3-5 재시도와 시간 한도](5-3-ERROR-HANDLING.md#5-3-5-재시도와-시간-한도), [5-4-1 관측 스택](5-4-OBSERVABILITY.md#5-4-1-관측-스택))

<br>

### 6-1 배포 단위와 의존성

배포 단위는 서버 컨테이너 하나다. MODERATION만 따로 배포하지 않는다. 폴러, 실행기와 일괄 검수 채우기 작업은 서버 프로세스 안에서 실행된다. 이 도메인이 기동과 처리에 쓰는 의존 대상은 다음과 같다.

| 의존 대상 | 내용 | MODERATION 도메인이 쓰는 것 |
|---|---|---|
| PostgreSQL | 기동 시 마이그레이션 적용 | 제출본 테이블, 차단 테이블, 스토리의 공개 검수 표시 |
| AI 서버 | 운영 호스트의 별도 컨테이너 | 검수 요청<br>스텁이면 불필요 |
| 이미지 저장소(Cloudflare R2) | Cloudflare에서 관리(terraform 밖) | 업로드 원본 HEAD와 검수용 복사 |
| Slack | Incoming Webhook | 보류 알림, 차단 알림 |
| 관측 서버 | 트레이스 수신 | 트레이스 전송 |

<br>

| 의존 대상 | 연결과 설정 실패 시 동작 |
|---|---|
| AI 서버 주소 | 비어 있으면 기동 실패 |
| AI 시간 제한 | 150초 이하이면 기동 실패 |
| 슬롯 수 | 0 이하이면 기동 실패 |
| 임대 | AI 시간 제한과 같거나 짧으면 기동 실패 |
| 재시도 간격 | 양수 기간 정확히 두 개가 아니면 기동 실패 |
| 용량 예산 | 0 이하이면 기동 실패 |
| 일괄 검수 상한 | 1 미만이거나 슬롯 수 이상이면 기동 실패 |
| 일괄 검수 마감, 연속 실패 기준 | 일괄 검수를 켰는데 마감이 비었거나 지금부터 24시간을 넘거나, 연속 실패 기준이 1 미만이면 기동 실패 |
| PostgreSQL | 연결할 수 없으면 기동 실패 |
| AI 서버 | 호출 실패와 시간 초과는 실행 실패로 분류해 재시도 판정 |
| 이미지 저장소 버킷 | 이미지가 있는 요청은 저장소 미설정 시 사용 불가로 응답하고 제출본을 만들지 않음<br>복사 실패는 실행 실패로 분류 |
| Slack 웹훅 | 비어 있으면 보류 알림과 차단 알림 대신 경고 로그 |
| 관측 서버 | 추적을 켜고 주소가 비면 기동 실패<br>추적이 꺼지면 스팬을 만들되 전송하지 않음 |

<br>

### 6-2 배포 경로

테스트와 빌드를 마친 뒤 이미지를 게시하고 배포한다. `main` push는 같은 소스 트리의 `dev` 성공 실행이 있으면 테스트를 다시 실행하지 않는다. `dev`로 PR을 올리면 테스트와 빌드만 한다.

| 단계 | 개발 | 운영 |
|---|---|---|
| 자동 시작 | `dev` push | `main` push |
| 머지 규칙 | 기능 브랜치에서 `dev`로 squash | `release/vX.Y.Z`에서 `main`으로 merge commit |
| 이미지 태그 | 커밋 SHA 앞 7자리, 환경 태그 `dev` | GHCR 커밋 SHA 앞 7자리. 배포 잡이 `:prod`로 옮기면 운영 호스트가 1분 안에 받아 교체 |
| 상태 검사 | 배포 완료, 서버 컨테이너 정상, health `UP` | 동일 |

<br>

### 6-3 환경 변수와 시크릿

환경 변수가 설정 파일의 값보다 우선한다. 설정은 기동 시 읽으므로 변경 후 서비스를 다시 배포해야 적용된다. 운영의 비밀 아닌 값은 manyak-terraform `oci/prod/services/<서비스>.env`, 비밀값은 운영 호스트 `/opt/manyak/secrets/<서비스>.env`에서 주입한다. 레포 값을 바꾸면 호스트에서 `deploy.sh sync` 뒤 그 서비스를 다시 배포한다. 이미지 저장소(R2)에는 그 버킷만 쓰는 접근 키를 비밀값으로 넣는다. 이 도메인이 읽는 설정만 적는다. 기본값이 "빈 값"이면 변수가 없어도 빈 문자열로 기동한다. "없음"이면 변수가 없을 때 기동에 실패한다.

<br>

**1. 검수 실행**

| 이름 | 기본값 | 주입 출처 | 비고 |
|---|---|---|---|
| `MANYAK_AI_BASE_URL` | 없음 | 운영 `k8s/server.yaml` `http://ai`(Service) | |
| `MANYAK_AI_MODERATION_TIMEOUT` | `180s` | 주입 없음 | 150초보다 길어야 함 |
| `MANYAK_AI_MODERATION_POOL_SIZE` | `4` | 주입 없음 | 인스턴스의 실행 슬롯 수 |
| `MANYAK_AI_MODERATION_RECLAIM_AFTER` | `300s` | 주입 없음 | 임대<br>AI 시간 제한보다 길어야 함 |
| `MANYAK_AI_MODERATION_POLL_INTERVAL` | `1000` | 주입 없음 | 밀리초 |
| `MANYAK_AI_MODERATION_POLL_ENABLED` | `true` | 주입 없음 | |
| `MANYAK_AI_MODERATION_RETRY_DELAYS` | `1m,5m` | 주입 없음 | 양수 기간 두 개 |
| `MANYAK_AI_MODERATION_REQUEST_BUDGET_BYTES` | `41943040` | 주입 없음 | |

AI 클라이언트의 스텁 여부는 환경 변수 없이 설정 파일이 정한다. 개발과 운영은 실제로 호출한다.

<br>

**2. 일괄 검수**

| 이름 | 기본값 | 주입 출처 | 비고 |
|---|---|---|---|
| `MANYAK_MODERATION_PUBLISH_REVIEW_ENABLED` | `true` | 주입 없음, 끌 때만 운영 `services/server.env`에 추가 | 공개 검수 기능 설정<br>끄면 새 공개 검수 접수와 일괄 검수를 멈추고 공개 판정이 공개 검수 표시를 무시함<br>복구의 1순위 수단 |
| `MANYAK_MODERATION_PUBLISH_BACKFILL_ENABLED` | `false` | 실행할 때 운영 `services/server.env`에 추가 | 켜면 채우기 작업이 주기마다 대상을 넣음<br>끝나면 끄고 재배포 |
| `MANYAK_MODERATION_PUBLISH_BACKFILL_MAX_PENDING` | `2` | 주입 없음 | 대기 중 일괄 검수 행의 상한<br>1 이상, 슬롯 수 미만 |
| `MANYAK_MODERATION_PUBLISH_BACKFILL_DEADLINE` | 빈 값 | 켤 때 운영 `services/server.env`에 함께 추가 | 넣기를 멈추는 시각(ISO 8601)<br>켜는 시각부터 24시간 이내 |
| `MANYAK_MODERATION_PUBLISH_BACKFILL_FAILURE_STREAK` | `5` | 주입 없음 | 연속 실패 정지 기준 N<br>5인 근거: 상한 2에서 두 번 연속 채운 행이 모두 보류되고 한 건 더 보류되면 개별 스토리 문제보다 공통 장애일 가능성이 높고, 그때까지 쓴 호출은 재시도 포함 최대 15회 |
| `MANYAK_MODERATION_PUBLISH_BACKFILL_ENQUEUE_FAILURE_LIMIT` | `20` | 주입 없음 | 인스턴스가 삽입 실패로 건너뛰는 스토리 수의 상한, 닿으면 재기동 전까지 정지<br>1 이상, 꺼져 있어도 검증<br>20인 근거: 주기마다 많아야 상한(기본 2)건을 시도해 열 주기 넘게 실패가 이어져야 닿고, 그만큼 실패하면 개별 데이터보다 버그 신호 |
| `MANYAK_MODERATION_PUBLISH_BACKFILL_INTERVAL` | `60000` | 주입 없음 | 밀리초 |
| `MANYAK_MODERATION_PUBLISH_BACKFILL_TARGET_STORY_IDS` | 빈 값 | 켤 때 운영 `services/server.env`에 함께 추가 | 대상 스토리 공개 식별자, 쉼표 구분, 최대 100개<br>켜졌는데 비었거나 하나라도 틀리면 아무것도 넣지 않고 멈춤(기동은 함) |
| `MANYAK_MODERATION_PUBLISH_BACKFILL_DRY_RUN` | `false` | 켤 때 운영 `services/server.env`에 함께 추가 | 켜면 행을 넣지 않고 판정과 카테고리만 로그와 지표로 남김<br>운영 첫 반영은 `true` |

<br>

**3. 보류 알림과 차단 알림**

| 이름 | 기본값 | 주입 출처 | 비고 |
|---|---|---|---|
| `MANYAK_SLACK_MODERATION_WEBHOOK_URL` | 빈 값 | 주입 없음 | 설정하지 않으면 아래 신고 웹훅을 사용<br>빈 값으로 설정하면 경고 로그만 기록 |
| `MANYAK_SLACK_REPORT_WEBHOOK_URL` | 빈 값 | 운영 호스트 비밀값 파일 | 신고 알림과 차단 알림이 쓰는 웹훅<br>개발은 비어 있어 보류 알림과 차단 알림 대신 경고 로그만 남음 |

<br>

**4. 관측**

| 이름 | 기본값 | 주입 출처 | 비고 |
|---|---|---|---|
| `MANYAK_TRACING_ENABLED` | `false` | 운영 `services/server.env` | |
| `MANYAK_OTLP_TRACES_ENDPOINT` | 빈 값 | 추적을 켠 운영 환경에 관측 서버의 `/v1/traces` 주소 주입 | 추적을 켜면 필수 |
| `MANYAK_TRACING_SAMPLING` | `1.0` | 주입 없음 | |
| `MANYAK_OTLP_METRICS_ENABLED` | `false` | 운영 `services/server.env`<br>전송 URL은 같은 호스트의 otel-agent(`http://otel-agent:4318/v1/metrics`), 관측 서버 인증은 otel-agent가 붙임 | 관측 서버의 Prometheus로 전송 |
| `SENTRY_DSN` | 빈 값 | dev 비밀값과 운영 호스트 비밀값 파일 | |

<br>

### 6-4 배포 조건

| 확인 항목 | 기준 | 자동 여부와 한계 |
|---|---|---|
| AI 계약 | 검수 요청과 응답 형식이 AI 서버 배포본과 같음<br>응답 형식이 바뀌면 AI 서버를 먼저 배포 | 수동 검토 |
| 시간 설정 | 임대가 AI 시간 제한보다 길고 AI 시간 제한이 AI 서버의 요청 제한보다 길어야 함 | 기동 시 검증 |
| 와이어 계약 변경 | 제출본 응답이 바뀌면 웹과 앱의 처리를 함께 배포 | 수동 검토 |
| 공개 중단 동반 배포 | 알림 서비스가 `STORY_TAKEN_DOWN` 시나리오를 받도록 서버보다 먼저 배포 ([NOTIFICATION 6-4 배포 조건](../../NOTIFICATION/BACKEND/6-DEPLOYMENT.md#6-4-배포-조건))<br>관리자 웹의 공개 중단 화면은 서버 뒤에 배포 | 수동 검토 |
| 차단과 공개 검수 동반 배포 | 알림 서비스는 바꾸지 않음<br>공개 검수 완료 알림은 기존 검수 완료 시나리오를 씀<br>클라이언트는 바꾸지 않아도 됨 | 수동 검토 |
| 일괄 검수 실행 | 6-5의 일괄 검수 실행 절차를 따름<br>서버 릴리스와 겹치지 않는 별도 단계 | 수동 검토 |
| 롤백 비용 | 이전 이미지로 되돌리면 검수 대기 중인 간편 제작 공개본이 다시 노출되고 차단 제외가 사라짐<br>승인되지 않은 `PUBLISH` 행이 남아 있으면 그 회원의 제출본 목록, 수정 폼, 수정 접수가 500이 됨(6-6의 2)<br>그래서 공개 검수 문제는 설정 끄기가 1순위, 이미지 롤백은 최후 수단 | 수동 검토 |
| 컬럼 제거 | 해당 컬럼을 읽는 구버전 컨테이너가 사라진 다음 릴리스에서 제거 | 수동 검토 |
| 마이그레이션 | 기동 시 실행하므로 새 마이그레이션은 해당 코드보다 먼저 적용<br>재실행해도 같은 결과<br>차단과 공개 검수는 추가만 하는 단계로 나눔 | 기동 시 자동 적용<br>마이그레이션 경로 변경 PR은 `tbls lint`와 `dbdoc/` 비교를 CI에서 자동 실행 |
| 코드 테스트 | 전체 테스트 통과 | CI 자동 |
| 컨테이너 기동 | 컨테이너 헬스체크와 `/actuator/health` `UP` | CI 자동<br>AI 서버 호출과 이미지 저장소 복사는 검사하지 않음 |

<br>

### 6-5 설정 변경

| 변경 대상 | 변경 위치와 적용 | 확인 조건 |
|---|---|---|
| 슬롯 수, 임대, 시간 제한, 재시도 간격, 용량 예산 | 환경 변수 추가 후 서비스 재배포 | 기동 로그에 설정 검증 오류 없음 |
| 폴링 중지 | 환경 변수 변경 후 서비스 재배포 | 대기본이 선점되지 않음 |
| 보류 웹훅 | 호스트 비밀값 파일 변경 후 서비스 재배포 | 다음 보류 알림 수신 |
| 일괄 검수 시작과 중지 | 아래 실행 절차 | 시작이면 `story_publish_backfill_enqueued` 로그, 중지면 새 일괄 검수 행이 생기지 않음 |
| 공개 검수 끄기 | 운영 설정 변경 승인 뒤 `services/server.env`에 끄기 값을 넣고 `deploy.sh sync`와 재배포 | 새 간편 제작 공개 완성이 바로 목록에 나옴, `story_publish_review_requested`가 생기지 않음 |
| 보류 해제 | 관리자 API<br>재배포 없음 | 다음 폴링에서 선점, 보류 목록에서 사라짐, 감사 로그 |
| 공개 중단 | 관리자 API<br>재배포 없음 | 스토리가 비공개이고 감사 로그와 소유자 알림 내역이 생김 |
| 추적과 지표 전송 | `services/<서비스>.env` 변경 후 `deploy.sh sync`와 재배포 | |

<br>

**일괄 검수 실행 절차**

| 순서 | 작업 | 기준과 승인 |
|---|---|---|
| 1 | 운영 집계 | SRE가 4-1-15의 쿼리 1~3을 읽기 전용으로 실행하고 결과를 PR과 Jira에 기록<br>대상 목록(공개 식별자)을 정하고 그 수와 목록을 함께 기록 |
| 2 | 비용 계산 | 예상 비용 = 대상 수 × 건당 비용 × 2(재시도 여유)<br>건당 비용 = Langfuse 검수 모델 호출의 평균 입력 토큰 × 입력 단가 + 평균 출력 토큰 × 출력 단가<br>운영 검수 모델은 manyak-ai 운영 env에 `MODERATION_MODEL`, `MODERATION_FALLBACK_MODEL` 키가 있는지로 확인하고 없으면 코드 기본값의 단가를 씀(값은 보지 않음) |
| 3 | 켜기 승인 | 예상 비용 10달러 이하면 CTO가, 넘으면 대표님이 승인<br>2026-12-15 CTO 승인, 대상 457건, 예상 6.6달러(재시도 여유 2배 포함) |
| 4 | 처리 시간 확인 | 예상 시간 = 대상 수 ÷ 상한 × (평균 실행 시간 + 채우기 주기의 평균 대기 30초)<br>24시간을 넘을 것 같으면 실행 전에 CPO에 알리고 마감까지 처리하지 못한 대상은 다음 실행으로 나눔 |
| 5 | 시점 | 서버 운영 배포가 끝나 이전 컨테이너가 모두 내려간 뒤 평일 오전에 켬<br>밤을 넘겨도 됨. 결과 전까지 공개가 유지되므로 마감(켠 시각부터 24시간) 안에 끝나면 충분하며 CPO의 하루 상한 조건과 같음<br>켜기 직전 SRE가 운영 집계 쿼리 1, 2를 다시 실행해 대상 수를 확인하고 시작 |
| 6 | 설정 변경 | 켜고 끄는 운영 env 변경과 재배포는 SRE가 하고, 운영 배포 자체는 대표님 승인 범위<br>운영 설정 변경 승인 대상<br>다른 서버 릴리스와 겹치지 않는 별도 단계로 함<br>`deploy.sh sync`는 그 시점 dev의 `services/server.env`를 그대로 올리므로 운영 값과 dev 값을 비교해 일괄 검수 키(켜기, 마감, 대상 목록, dry run) 외의 차이가 없을 때만 진행 |
| 6-1 | dry run | 첫 반영은 dry run 켬으로 함<br>`story_publish_backfill_dry_run` 로그 수가 대상 목록 수와 같고 제출본 일괄 검수 행이 0인지 확인<br>판정별, 카테고리별 수를 CTO에게 보고하고 실행 승인을 받음, 승인 뒤 dry run을 끄고 새 마감으로 다시 반영<br>AI 판정은 호출마다 다를 수 있어 반영되는 것은 실제 실행 결과 |
| 7 | 진행 확인 | 6-7의 일괄 검수 행으로 판단<br>정지 조건이면 끄고 재배포 |
| 8 | 비용 재계산 | 처음 50건이 끝나면 Langfuse 실측 건당 비용으로 전체 대상의 총액을 다시 계산하고 대체 모델 호출 비율도 함께 봄<br>10달러를 넘을 것 같으면 설정을 끄고 CTO에게 올림 |
| 9 | 끄기 | 대상 소진이나 마감 뒤 SRE가 켜기 값을 지우고 같은 방식으로 재배포 |

<br>

### 6-6 적용과 복구

**1. 적용 순서**

| 순서 | 작업 | 확인 항목 |
|---|---|---|
| 1 | 설정 확인 | AI 주소, 시간 설정 관계, 마이그레이션 순서 |
| 2 | 동반 배포 확인 | AI 응답 형식 변경 시 AI 서버 먼저<br>제출본 응답 변경 시 클라이언트와 함께 |
| 3 | 배포 실행 | 서버 배포 절차 |
| 4 | 적용 결과 확인 | 배포 후 확인 항목 |

<br>

**2. 차단과 공개 검수의 마이그레이션**

모두 추가만 하므로 이전 이미지가 새 스키마에서 그대로 동작한다. 작성 시점의 최신 버전은 V134이며 번호는 구현 때 이어서 붙인다.

| 순서 | 내용 | 이전 이미지에 대한 영향 |
|---|---|---|
| 1 | `user_blocks` 테이블과 인덱스 생성 | 읽지 않음 |
| 2 | `stories.publish_review_status` 컬럼과 값, 공개 범위 체크 제약 추가 | 읽지 않음<br>체크 제약은 값이 없는 행에 영향 없음 |
| 3 | `story_submissions.kind` 체크 제약에 `PUBLISH` 추가, `user_id` NOT NULL을 종류 조건 체크 제약으로 바꿈<br>`content_hash`, `backfill` 컬럼과 체크 추가, 선점 인덱스를 `backfill` 포함으로 교체 | 이전 이미지는 `PUBLISH` 행과 회원이 없는 행을 만들지 않음<br>새 컬럼은 기본값과 NULL로 이전 이미지의 삽입에 영향 없음 |
| 4 | 검수받지 않은 간편 제작 비공개본의 표시를 `REQUIRED`로 채움<br>`publish_review_status IS NULL` 조건이라 다시 실행해도 이미 채운 행과 승인으로 지운 행(승인 제출본이 있어 제외)을 건드리지 않음 | 롤링 교체 중 이전 컨테이너가 이 스토리를 공개로 바꾸면 체크 제약 위반으로 500<br>교체가 끝나면 새 컨테이너가 처리하며 다시 요청하면 됨 |
| 5 | 보관 테이블 `story_submissions_publish_archive` 생성(평소 비어 있음, [3-2-7 공개 검수 보관 테이블](3-2-DB-SCHEMA.md#3-2-7-공개-검수-보관-테이블)) | 읽지 않음 |

롤링 교체 중 새 컨테이너가 만든 공개 검수 행을 이전 컨테이너의 폴러가 선점하면 제출본을 읽을 때 종류 `PUBLISH`나 빈 회원을 엔티티로 바꾸지 못해 예외가 난다. 이 예외는 실행기의 바깥 처리에서 `moderation_execution_deferred` 경고만 남기고 제출본 상태를 바꾸지 않는다(manyak-server `story/submission/SubmissionExecution.kt:51`의 시작 조회, `:68`의 바깥 catch, `StorySubmission.kt:15` 종류 enum). 그래서 행은 대기로 남고 임대 만료(300초) 뒤 새 컨테이너가 다시 선점하며 실패나 비공개 전환으로 가지 않는다. 같은 이유로 이전 컨테이너의 보류 목록과 관리자 제출본 조회는 이 행이 있는 동안 500일 수 있다. 이전 컨테이너가 없어질 때까지 일괄 검수를 켜지 않는다.

회원 경로도 같다. 이전 이미지의 종류 enum은 `CREATE`, `UPDATE`뿐이고 회원 제출본 조회가 종류로 거르지 않으므로, 승인되지 않은 `PUBLISH` 행을 엔티티로 읽으면 `SubmissionKind.valueOf`가 실패해 500이 된다(공개 검수 도입 직전 manyak-server `ed1810e4`의 `story/submission/StorySubmission.kt:15`, `StorySubmissionService.kt:88`의 미승인 목록, `:101`의 수정 폼, `:54`의 수정 접수). 미승인 목록은 그 행의 소유 회원에게, 수정 폼과 수정 접수는 그 스토리에 영향이 있다. 수정 접수는 대기 행이면 `:48`의 대기 확인이 먼저 409로 거절하고, 반려본이나 실패본이면 500이다. 롤링 교체 중 이전 컨테이너로 간 요청과, 이미지 롤백 뒤 아래 4의 `PUBLISH` 행 삭제 전까지가 이 창이다. 그래서 공개 검수 문제는 이 데이터를 건드리지 않는 설정 끄기를 먼저 쓴다.

<br>

**3. 진행 중인 요청**

| 상황 | 처리와 한계 |
|---|---|
| 롤링 교체 중 실행 | 종료되는 컨테이너의 실행은 임대가 끝나면 새 컨테이너가 새 회차로 재선점<br>이미 받은 판정은 회차가 달라 무시되고 AI 서버를 다시 호출 |
| 롤링 교체 중 접수 | 대기 행만 커밋되므로 어느 컨테이너든 선점 가능 |

<br>

**4. 복구**

자동 복구가 실행돼도 서비스가 정상으로 돌아오지 않았을 수 있으므로 실제 서버 상태를 확인한다.

| 상황 | 복구 방식 | 한계와 확인 사항 |
|---|---|---|
| 새 컨테이너 헬스체크 실패 | 새 컨테이너만 지우고 기존 컨테이너가 계속 서비스 | 실패한 다이제스트는 호스트가 기록해 다시 시도하지 않고, 배포 잡의 스모크가 실패하면 `:prod`를 직전 다이제스트로 되돌림 |
| 배포는 정상이나 동작 오류 | revert 커밋 릴리스 또는 `Prod Rollback (GHCR :prod)` 워크플로나 호스트 `deploy.sh <서비스> rollback`으로 직전 이미지 재배포 | health 기반 자동 복구는 실행 실패를 탐지하지 않음 |
| 마이그레이션 적용 후 되돌리기 | 적용된 마이그레이션은 되돌리지 않음 | 새 컬럼은 구버전 코드와 호환되도록 추가 |
| AI 서버 장애로 보류 누적 | 원인 해결 뒤 관리자 API로 건별 해제 | 해제 전까지 사용자에게는 대기 상태 |
| 잘못 승인된 제출본 | 되돌리기 없음 | 관리자가 관리자 API로 공개 중단 |
| 잘못된 공개 중단 | 관리자 해제 경로 없음 | 소유자가 수정 요청으로 다시 검수를 받음 |
| 공개 검수 동작 오류(1순위) | 공개 검수 설정을 끄고 재배포 | 새 간편 제작본이 검수 없이 공개됨<br>차단 제외와 이미 저장된 데이터는 그대로 |
| 차단과 공개 검수 도입 후 이전 이미지로 되돌리기(최후 수단) | 대표님 승인 뒤 SRE가 아래 절차로 승인된 `PUBLISH` 행은 보관 테이블로 옮기고 승인되지 않은 `PUBLISH` 행은 백업하고 지운 뒤 이전 이미지 재배포<br>새 이미지 재배포 뒤 보관 행을 되돌림<br>`user_blocks`는 남겨 둠 | 롤백 비용: 검수 대기 중인 간편 제작 공개본이 다시 노출되고 차단 제외가 사라짐<br>이전 이미지는 `PUBLISH` 행과 회원이 없는 행을 읽지 못해 폴러, 보류 목록, 관리자 제출본 조회와 회원의 제출본 목록, 수정 폼, 수정 접수가 실패하므로 `story_submissions`에서 빼야 함(위 2)<br>`REQUIRED`, `REJECTED` 스토리는 이전 이미지가 공개로 바꾸려 하면 체크 제약 위반이라 표시를 지움<br>그래서 반려된 간편 제작본의 재공개가 막히지 않음 |
| 이전 컨테이너가 처리한 탈퇴 | 롤링 교체 중이나 이전 이미지로 되돌린 동안 이전 컨테이너가 처리한 탈퇴는 `user_blocks`를 지우지 않음<br>새 이미지만 남은 뒤 아래 "탈퇴 회원의 차단 행 정리"로 지움 | 차단한 회원의 목록에 탈퇴한 작성자가 탈퇴 처리된 닉네임으로 남음<br>운영 쓰기라 대표님 승인 뒤 SRE가 실행 |
| 일괄 검수 비용 초과 | 설정을 끄고 재배포 | 이미 넣은 행은 실행됨<br>남은 대기 행을 지우면 그 스토리는 다음 일괄 검수 때 다시 대상 |
| 설정 오류 | 잘못된 값을 이전 값으로 복구 후 서비스 재배포 | 이미지 복원만으로 설정은 복원되지 않음 |

<details>
<summary><b>이전 이미지 롤백의 운영 DB 절차</b></summary>

<br>

운영 쓰기이므로 대표님 승인 뒤 SRE가 실행한다. 일괄 검수와 공개 검수를 먼저 끄고 재배포해 새 행이 생기지 않게 한다. 운영 DB는 `manyak-postgres` 컨테이너 안에서만 접속한다. 건수 조회와 백업(1, 2, 5)은 읽기 전용 역할로 실행하고, 옮기기와 삭제와 정리(3, 6, 7)는 읽기 전용 역할로 할 수 없으므로 쓰기 역할(앱 계정)로 실행한다. 읽기 전용 역할에 보관 테이블의 조회 권한이 없으면 5도 쓰기 역할로 조회만 한다. 기대 건수를 넣는 쓰기는 `DO` 블록 하나로 실행한다. 블록은 한 트랜잭션이라 `RAISE EXCEPTION`이 나면 그 안의 변경이 모두 롤백되고, 기대 건수 자리를 채우지 않으면 구문 오류로 아무것도 바뀌지 않는다.

승인된 `PUBLISH` 행은 감사용으로 보존하는 승인본이라([2-5 데이터 보존](2-REQUIREMENTS.md#2-5-데이터-보존)) 지우지 않고 DB 안의 보관 테이블 `story_submissions_publish_archive`로 옮긴다([3-2-7 공개 검수 보관 테이블](3-2-DB-SCHEMA.md#3-2-7-공개-검수-보관-테이블)). 스토리 내용과 회원 식별자를 DB 밖 파일로 내보내지 않기 위해서다. 이전 이미지는 승인된 `PUBLISH` 행도 관리자 제출본 목록과 상세에서 읽다가 종류 변환에 실패하므로(공개 검수 도입 직전 manyak-server `ed1810e4`의 `story/submission/AdminSubmissionRead.kt:55`, `AdminModerationService.kt:36`) `story_submissions`에 남겨 둘 수 없다.

```sql
-- 1) 옮기기 전 건수(읽기 전용 역할)
SELECT status = 'APPROVED' AS approved, backfill, count(*) FROM story_submissions WHERE kind = 'PUBLISH' GROUP BY 1, 2;
SELECT count(*) AS archived_before FROM story_submissions_publish_archive;  -- 0이어야 함
SELECT publish_review_status, count(*) FROM stories WHERE publish_review_status IS NOT NULL GROUP BY 1;
```

```bash
# 2) 승인되지 않은 행과 표시 백업(읽기 전용 역할, 컨테이너의 표준 출력을 호스트 파일로 받음)
sudo docker exec -i manyak-postgres psql -X -U manyak_readonly -d manyak \
  -c "\copy (SELECT * FROM story_submissions WHERE kind = 'PUBLISH' AND status <> 'APPROVED') TO STDOUT CSV HEADER" \
  > <호스트 백업 경로>/publish_unapproved_rows.csv
sudo docker exec -i manyak-postgres psql -X -U manyak_readonly -d manyak \
  -c "\copy (SELECT id, publish_review_status FROM stories WHERE publish_review_status IS NOT NULL) TO STDOUT CSV HEADER" \
  > <호스트 백업 경로>/publish_flags.csv
```

```sql
-- 3) 승인 행 보관, 미승인 행 삭제, 표시 정리(쓰기 역할). 기대 건수 세 개를 1)의 결과로 채운다.
--    영향 행 수가 하나라도 다르면 예외로 블록 전체가 롤백된다.
DO $$
DECLARE
  expected_archived   bigint := <1)의 approved = true 합계>;
  expected_unapproved bigint := <1)의 approved = false 합계>;
  expected_flags      bigint := <1)의 REQUIRED와 REJECTED 건수 합>;
  affected            bigint;
BEGIN
  IF EXISTS (SELECT 1 FROM story_submissions_publish_archive) THEN
    RAISE EXCEPTION '보관 테이블이 비어 있지 않음';
  END IF;
  -- 대상 행을 먼저 잠가 블록이 끝날 때까지 판정 반영, 탈퇴 정리, 스토리 삭제가 이 행을 바꾸지 못하게 한다.
  PERFORM 1 FROM story_submissions WHERE kind = 'PUBLISH' ORDER BY id FOR UPDATE;
  INSERT INTO story_submissions_publish_archive
    SELECT * FROM story_submissions WHERE kind = 'PUBLISH' AND status = 'APPROVED';
  GET DIAGNOSTICS affected = ROW_COUNT;
  IF affected <> expected_archived THEN
    RAISE EXCEPTION '승인 행 보관 % 건, 기대 % 건', affected, expected_archived;
  END IF;
  DELETE FROM story_submissions WHERE kind = 'PUBLISH' AND status = 'APPROVED';
  GET DIAGNOSTICS affected = ROW_COUNT;
  IF affected <> expected_archived THEN
    RAISE EXCEPTION '승인 행 삭제 % 건, 기대 % 건', affected, expected_archived;
  END IF;
  DELETE FROM story_submissions WHERE kind = 'PUBLISH' AND status <> 'APPROVED';
  GET DIAGNOSTICS affected = ROW_COUNT;
  IF affected <> expected_unapproved THEN
    RAISE EXCEPTION '미승인 행 삭제 % 건, 기대 % 건', affected, expected_unapproved;
  END IF;
  UPDATE stories SET publish_review_status = NULL
  WHERE publish_review_status IN ('REQUIRED', 'REJECTED');
  GET DIAGNOSTICS affected = ROW_COUNT;
  IF affected <> expected_flags THEN
    RAISE EXCEPTION '표시 정리 % 건, 기대 % 건', affected, expected_flags;
  END IF;
END $$;
```

이전 이미지는 `PENDING` 표시를 읽지 않으므로 남겨 둔다. 다시 새 이미지로 올리면 먼저 보관 행을 되돌리고(5, 6) 그다음 7로 표시를 고친다. 7은 행이 없는 `PENDING` 표시를 지워 일괄 검수 대상으로 돌리고 `REQUIRED`를 마이그레이션 4의 조건으로 다시 채운다. 그 조건이 승인 제출본이 있는지를 보므로 되돌린 뒤에 실행한다. 롤백 동안 이전 이미지가 처리한 탈퇴와 스토리 삭제는 보관 테이블에 반영되지 않는다. 되돌릴 때 탈퇴한 회원(`users.status = 'DELETED'`)이나 없어진 회원의 `user_id`는 새 이미지의 탈퇴 규칙대로 NULL로 바꾸고([3-2-6 데이터 수명](3-2-DB-SCHEMA.md#3-2-6-데이터-수명) 공개 검수 행), 삭제됐거나 없어진 스토리의 행은 되돌리지 않고 지운다.

두 블록은 새 이미지가 서비스하는 동안 실행하므로 앱의 탈퇴, 스토리 삭제, 판정 반영과 겹칠 수 있다. 기본 격리 수준(READ COMMITTED)은 문장마다 새 스냅숏을 쓰므로 건수 비교만으로는 문장 사이에 커밋된 변경을 다 잡지 못한다. 그래서 블록 첫 문장에서 대상 행을 잠근다.

| 블록 | 잠금 | 막는 경합 |
|---|---|---|
| 3 옮기기 | 종류 `PUBLISH` 행 `FOR UPDATE` | 보관 `INSERT`와 승인 행 `DELETE` 사이에 대기 행이 승인되고 다른 승인 행이 스토리 삭제로 사라지면 승인 건수가 맞아 보관되지 않은 승인 행이 지워질 수 있음<br>판정 반영은 제출본 행을 잠근 뒤 갱신하고(manyak-server `story/submission/SubmissionExecution.kt:168`의 `lockById`, `StorySubmission.kt:81`의 `PESSIMISTIC_WRITE`), 스토리 삭제와 탈퇴 정리도 이 행을 지우거나 갱신하므로 블록이 끝날 때까지 기다림 |
| 6 되돌리기 | 보관 행이 가리키는 `users`와 `stories` 행 `FOR SHARE` | 회원 정리와 `INSERT` 사이에 탈퇴가 커밋되면 복원 행이 탈퇴 회원의 `user_id`를 가짐. 탈퇴의 `PUBLISH` 회원 비우기는 아직 커밋되지 않은 복원 행을 보지 못함<br>탈퇴는 회원 행을 `FOR UPDATE`로 먼저 잠그고(`auth/service/UserWithdrawalService.kt:68`, `auth/repository/UserRepository.kt:46`) 스토리 삭제는 스토리 행을 `FOR UPDATE`로 먼저 잠그므로(`story/service/StoryService.kt:386`, `story/repository/StoryRepository.kt:79`) `FOR SHARE`와 충돌해 블록이 끝날 때까지 기다림. 그 뒤 탈퇴 정리(`story/event/StoryWithdrawalCleanupListener.kt:32`의 `PUBLISH` 회원 비우기)와 스토리 삭제의 제출본 삭제(`StoryService.kt:392`)는 복원된 행을 보고 처리함<br>`INSERT`의 외래 키 검사가 잡는 `FOR KEY SHARE`는 상태 갱신을 막지 않으므로 대신하지 못함 |

블록을 `SERIALIZABLE`로 실행하고 직렬화 실패 때 다시 실행하는 방법은 고르지 않았다. 앱 트랜잭션은 READ COMMITTED라 직렬화 검사에 참여하지 않으므로, 회원 행을 읽기만 하는 이 블록과 회원 행을 갱신하는 탈퇴 사이의 읽기와 쓰기 충돌을 잡지 못한다. 잠금 때문에 교착이 나면 PostgreSQL이 한쪽을 끝내고, 이 블록이 끝나면 블록 전체가 롤백되므로 건수 조회부터 다시 한다.

```sql
-- 5) 되돌리기 전 건수(읽기 전용 역할)
SELECT count(*) AS total,
       count(*) FILTER (WHERE s.id IS NOT NULL AND s.deleted_at IS NULL) AS restorable,
       count(*) FILTER (WHERE a.user_id IS NOT NULL AND (u.id IS NULL OR u.status = 'DELETED')) AS detach
FROM story_submissions_publish_archive a
LEFT JOIN stories s ON s.id = a.story_id
LEFT JOIN users u ON u.id = a.user_id;
```

```sql
-- 6) 보관 행 되돌리기(쓰기 역할, 새 이미지 재배포 뒤). 기대 건수 세 개를 5)의 결과로 채운다.
DO $$
DECLARE
  expected_total      bigint := <5)의 total>;
  expected_restorable bigint := <5)의 restorable>;
  expected_detach     bigint := <5)의 detach>;
  affected            bigint;
BEGIN
  -- 보관 행이 가리키는 회원과 스토리 행을 먼저 잠가 블록이 끝날 때까지 탈퇴와 스토리 삭제가 끼어들지 못하게 한다.
  PERFORM 1 FROM users u
  WHERE u.id IN (SELECT a.user_id FROM story_submissions_publish_archive a) ORDER BY u.id FOR SHARE;
  PERFORM 1 FROM stories s
  WHERE s.id IN (SELECT a.story_id FROM story_submissions_publish_archive a) ORDER BY s.id FOR SHARE;
  UPDATE story_submissions_publish_archive a SET user_id = NULL
  WHERE a.user_id IS NOT NULL
    AND NOT EXISTS (SELECT 1 FROM users u WHERE u.id = a.user_id AND u.status <> 'DELETED');
  GET DIAGNOSTICS affected = ROW_COUNT;
  IF affected <> expected_detach THEN
    RAISE EXCEPTION '탈퇴 회원 분리 % 건, 기대 % 건', affected, expected_detach;
  END IF;
  INSERT INTO story_submissions
    SELECT a.* FROM story_submissions_publish_archive a
    JOIN stories s ON s.id = a.story_id AND s.deleted_at IS NULL;
  GET DIAGNOSTICS affected = ROW_COUNT;
  IF affected <> expected_restorable THEN
    RAISE EXCEPTION '승인 행 복원 % 건, 기대 % 건', affected, expected_restorable;
  END IF;
  DELETE FROM story_submissions_publish_archive;
  GET DIAGNOSTICS affected = ROW_COUNT;
  IF affected <> expected_total THEN
    RAISE EXCEPTION '보관 행 삭제 % 건, 기대 % 건', affected, expected_total;
  END IF;
END $$;
```

```sql
-- 7) 표시 정리(쓰기 역할, 6 뒤)
BEGIN;
UPDATE stories s SET publish_review_status = NULL
WHERE s.publish_review_status = 'PENDING'
  AND NOT EXISTS (SELECT 1 FROM story_submissions m
                  WHERE m.story_id = s.id AND m.kind IN ('PUBLISH', 'UPDATE') AND m.status = 'PENDING');
UPDATE stories s SET publish_review_status = 'REQUIRED'
WHERE s.visibility = 'PRIVATE' AND s.deleted_at IS NULL AND s.publish_review_status IS NULL
  AND EXISTS (SELECT 1 FROM story_creation_sessions c
              WHERE c.story_id = s.id AND c.status = 'STORY_CREATED')
  AND NOT EXISTS (SELECT 1 FROM story_submissions m
                  WHERE m.story_id = s.id AND m.status = 'APPROVED');
COMMIT;
```

</details>

<details>
<summary><b>탈퇴 회원의 차단 행 정리</b></summary>

<br>

운영 쓰기이므로 대표님 승인 뒤 SRE가 실행한다. 이전 이미지 컨테이너가 모두 없어진 뒤 한 번 실행하고, 다시 이전 이미지로 되돌렸다면 새 이미지로 올린 뒤 다시 실행한다. 탈퇴 판정은 manyak-server 코드와 같이 `users.status = 'DELETED'`로 한다(`auth/service/UserWithdrawalService.kt`가 탈퇴 때 `status`를 `DELETED`로 바꾸고 `users` 행은 남김). 운영 DB는 `manyak-postgres` 컨테이너 안에서만 접속한다. 1)은 읽기 전용 역할로 실행하고, 2)의 삭제는 읽기 전용 역할로 할 수 없으므로 쓰기 역할(앱 계정)로 실행한다. 기대 건수를 넣는 삭제는 `DO` 블록 하나로 실행한다. 블록은 한 트랜잭션이라 `RAISE EXCEPTION`이 나면 그 안의 변경이 모두 롤백되고, 기대 건수 자리를 채우지 않으면 구문 오류로 아무것도 바뀌지 않는다.

```sql
-- 1) 삭제 전 건수(차단한 쪽이나 차단된 쪽이 탈퇴 회원인 행)
SELECT count(*) FROM user_blocks b
WHERE EXISTS (SELECT 1 FROM users u
              WHERE u.id IN (b.blocker_user_id, b.blocked_user_id) AND u.status = 'DELETED');
```

```sql
-- 2) 삭제. 기대 건수를 1)의 결과로 채운다. 영향 행 수가 다르면 예외로 롤백된다.
DO $$
DECLARE
  expected bigint := <1)의 건수>;
  affected bigint;
BEGIN
  DELETE FROM user_blocks b
  WHERE EXISTS (SELECT 1 FROM users u
                WHERE u.id IN (b.blocker_user_id, b.blocked_user_id) AND u.status = 'DELETED');
  GET DIAGNOSTICS affected = ROW_COUNT;
  IF affected <> expected THEN
    RAISE EXCEPTION '차단 행 삭제 % 건, 기대 % 건', affected, expected;
  END IF;
END $$;
```

새 이미지의 탈퇴는 같은 트랜잭션에서 그 회원의 차단 행을 지우고, 탈퇴한 회원은 새로 차단하거나 차단될 수 없으므로 다시 실행해도 지울 행이 없으면 0건이다.

</details>

<br>

### 6-7 배포 후 확인

| 확인 항목 | 자료 | 기준 |
|---|---|---|
| 기동 | 배포 출력의 이미지와 컨테이너 상태, 헬스체크 `/actuator/health`, 스모크 테스트 | 의도한 이미지로 기동, `UP` |
| 선점 | 제출본 테이블의 대기본 임대 시작 시각 | 대기본이 폴링 주기 안에 선점됨 |
| 실행 | 로그 `moderation_execution_failed` | 배포 전과 같은 수준 |
| 접수 | 요청 로그의 `/api/v1/stories/general`, `/api/v1/stories/submissions` 상태 분포 | 5xx 없음 |
| 보류 | 제출본 테이블의 보류 행 | 늘지 않음 |
| 공개 검수 | 간편 제작 완성 뒤 `story_publish_review_requested`, 종류 `PUBLISH` 행의 상태 분포 | 공개 완성마다 행이 생기고 폴링 주기 안에 선점됨 |
| 일괄 검수 남은 대상 | 4-1-15 운영 집계 쿼리 1에서 2를 뺀 수 | 실행 중 줄어듦 |
| 일괄 검수 결과 | 4-1-15 운영 집계 쿼리 4의 승인, 반려, 보류, 대기 건수, `story_publish_backfill_paused` 로그 | 실패 0(일괄 검수 행은 실패로 끝나지 않음)<br>보류 0, 하나라도 있으면 원인 확인<br>반려율이 최근 30일 일반 제작 반려율의 범위 안<br>정지 로그가 나오면 끄고 원인 확인 |
| 일괄 검수 삽입 실패 | 로그 `story_publish_backfill_enqueue_failed`, 지표 `story.publish_backfill.enqueue_failures`(`cause`), `story.publish_backfill.enqueue_failure_limit_reached` | `cause` `unexpected` 0, 하나라도 있으면 스택으로 원인 확인<br>상한 정지 0, 나오면 끄고 원인을 고친 뒤 재배포 |
| 일괄 검수 비용 | Langfuse 검수 모델 호출을 일괄 검수 행 식별자로 거른 토큰 합계 | 예상 비용 이하 |
| 작성자 차단 | 요청 로그의 `/api/v1/stories/{storyId}/author-block`, `/api/v1/users/me/blocks` 상태 분포, 운영 Slack 차단 알림 | 5xx 없음 |
| 조회 경로 | 요청 로그의 `/api/v1/stories`, `/api/v1/stories/explore`, `/api/v1/stories/home`, `/api/v1/stories/search` 지연 | 배포 전과 같은 수준 |

<br>

### 6-8 배포 실패 진단

| 실패 상황 | 확인할 자료와 위치 | 원인별 조치 |
|---|---|---|
| 기동 중 설정 검증 실패 | 시작 로그의 예외 메시지 | AI 주소, 시간 제한과 임대 관계, 재시도 간격, 슬롯 수, 용량 예산 중 해당 값 수정 후 서비스 재배포 |
| 대기본이 선점되지 않음 | 제출본 테이블, 폴링 설정 | 폴링이 꺼졌거나 보류 또는 예약 상태인지 확인 |
| 실행이 전부 실패 | 로그 `moderation_execution_failed`의 예외 클래스와 HTTP 상태 | 연결 실패면 AI 주소와 보안 그룹<br>시간 초과면 AI 서버 상태<br>4xx면 AI 계약 불일치 |
| 보류가 늘어남 | 보류 알림<br>관리자 보류 목록의 사유 코드 | 사유 코드별로 AI 서버와 이미지 저장소 확인 후 관리자 API로 해제 |
| 일괄 검수 행이 늘지 않음 | 설정 값, 로그 `story_publish_backfill_enqueued`, `story_publish_backfill_paused`, 대기 중 일괄 검수 행 수 | 꺼져 있거나 상한에 찼는지, 마감이 지났는지, 연속 실패나 삽입 실패 상한으로 정지했는지, 대상이 남았는지 운영 집계 쿼리로 확인<br>연속 실패면 보류 원인을 조치하고 관리자 API로 해제하면 다시 넣음<br>삽입 실패 상한이면 `story_publish_backfill_enqueue_failed`의 스택으로 원인을 고친 뒤 재배포(재기동하면 풀림) |
| 간편 제작 공개본이 목록에 나오지 않음 | 스토리의 공개 검수 표시, 종류 `PUBLISH` 행의 상태 | 대기나 보류면 정상 동작<br>보류면 원인 조치 뒤 해제 |
| 승인이 반영되지 않음 | 제출본 `errorCode` `APPLY_FAILED`, 요청 로그 | 적용 단계의 검증 규칙과 접수 검증의 차이 확인 |
