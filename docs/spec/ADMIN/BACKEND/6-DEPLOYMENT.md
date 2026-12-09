# 6. 배포

이 문서는 ADMIN 도메인이 포함된 서버의 배포 단위와 의존 대상, 배포 경로, 이 도메인이 읽는 환경 변수와 시크릿, 배포 조건, 설정 변경, 적용과 복구 절차를 정한다.

서버 전체 배포 절차 중 ADMIN 도메인과 관련된 항목만 다룬다.

토큰 수명은 오류 처리에 있으며 관측 스택과 조회 도구는 관측에 있다. ([5-3-5 재시도와 시간 한도](5-3-ERROR-HANDLING.md#5-3-5-재시도와-시간-한도)와 [5-4-1 관측 스택](5-4-OBSERVABILITY.md#5-4-1-관측-스택))

<br>

### 6-1 배포 단위와 의존성

배포 단위는 서버 컨테이너 하나다. ADMIN만 따로 배포하지 않는다. 관리자 페이지는 별도 저장소에서 Vercel에 배포하며 이 문서의 범위 밖이다. 이 도메인이 기동과 요청 처리에 쓰는 의존 대상은 다음과 같다.

| 의존 대상 | 내용 | ADMIN 도메인이 쓰는 것 |
|---|---|---|
| PostgreSQL | 기동 시 마이그레이션 적용 | 관리자 역할과 감사 로그 테이블<br>Amplitude 조회 값 테이블 |
| Google | 공개 키 집합 | 계정 도메인의 검증기 경유 |
| 호스트 비밀값 파일 | 운영 `/opt/manyak/secrets/server.env`, dev 홈서버 비밀값 파일 | 대칭키, Google client ID, Amplitude API 키와 시크릿 키 |
| Amplitude | Dashboard REST API | 분석 지표 |
| Langfuse | Metrics API | AI 비용의 금액 |
| Google Cloud Storage | Play Console 일괄 보고서 버킷 | 설치 지표 |
| 관측 서버 Prometheus | 조회 주소(운영 `http://obs-home`, 마냑 tailnet), 읽기 계정<br>관측 서버의 기록 규칙과 수집기 | 인프라 지표 |
| Redis | 다른 도메인과 같은 인스턴스 | Amplitude 배치의 5분 슬롯 선점, 인프라 지표의 Redis 현재 값 |
| 관측 서버 | 트레이스 수신 | 트레이스 전송 |

<br>

| 의존 대상 | 연결과 설정 실패 시 동작 |
|---|---|
| 대칭키 | 비어 있거나 32바이트 미만이면 기동 실패 |
| Google client ID | 비어 있으면 관리자 로그인 전부 거절<br>기동은 정상 |
| PostgreSQL | 연결할 수 없으면 기동 실패 |
| 관리자 역할 행 없음 | 기동은 정상<br>아무도 로그인할 수 없음 |
| 팀 계정 제외 목록 | 정수가 아닌 값이 있으면 기동 실패<br>빈 값이면 제외 없이 집계 |
| Amplitude 키 | 둘 중 하나라도 비면 분석 도구 지표는 저장 값만 응답하고 저장 값도 없으면 사용 불가<br>기동은 정상 |
| Amplitude | 연결할 수 없으면 분석 도구 지표의 새 날짜만 받지 못함<br>저장 값이 있는 날짜는 그대로 응답 |
| Langfuse 키와 환경 이름 | 하나라도 비면 AI 비용만 사용 불가<br>기동은 정상 |
| Langfuse | 연결할 수 없으면 AI 비용의 새 날짜만 받지 못함<br>저장 값이 있는 날짜는 그대로 응답<br>보관 기간(기본 30일)이 지난 날짜는 다시 받을 수 없어 배치가 매일 저장 |
| Play 서비스 계정 키 | 비면 설치 지표만 사용 불가<br>기동은 정상<br>키는 첫 보고서 조회 때 해석하므로 base64나 서비스 계정 JSON이 아니어도 기동은 정상이고 설치 지표만 사용 불가<br>그때 로그 `reason`은 HTTP 상태 없는 `http_error` |
| Google Cloud Storage | 연결할 수 없으면 설치 지표만 사용 불가<br>캐시가 있으면 캐시로 응답 |
| CloudWatch | `host-source=cloudwatch`일 때만 부름. 권한이 없거나 연결할 수 없으면 `host`와 `rds` 묶음만 비움<br>기동은 정상 |
| 관측 서버 Prometheus | 관측 서버나 그 연결이 끊기면 `requests`, `hostSystem`, `opensearch` 묶음만 비움<br>기동은 정상 |
| 인프라 지표 설정 | 비어 있는 리소스 묶음은 응답에서 `null`<br>Prometheus 조회 주소(와 CloudWatch 설정)가 모두 비면 Redis 묶음만 응답<br>기동은 정상 |
| Redis | 연결할 수 없으면 Amplitude 배치와 백필을 건너뛰고 인프라 지표의 `redis` 묶음만 비움<br>그 밖의 화면 요청은 그대로 값을 받음 |
| 관측 서버 | 추적을 켜고 주소가 비면 기동 실패<br>추적이 꺼지면 스팬을 만들되 전송하지 않음 |

<br>

### 6-2 배포 경로

테스트와 빌드를 마친 뒤 이미지를 게시하고 배포한다. `main` push는 같은 소스 트리의 `dev` 성공 실행이 있으면 테스트를 다시 실행하지 않는다. `dev`로 PR을 올리면 테스트와 빌드만 한다.

| 단계 | 개발 | 운영 |
|---|---|---|
| 자동 시작 | `dev` push | `main` push |
| 머지 규칙 | 기능 브랜치에서 `dev`로 squash | `release/vX.Y.Z`에서 `main`으로 merge commit |
| 이미지 태그 | 커밋 SHA 앞 7자리<br>환경 태그 `dev` | GHCR 커밋 SHA 앞 7자리<br>배포 잡이 `:prod`로 옮기면 운영 호스트가 1분 안에 받아 교체 |
| 상태 검사 | 배포 완료, 서버 컨테이너 정상, health `UP` | 동일 |

<br>

### 6-3 환경 변수와 시크릿

환경 변수가 설정 파일의 값보다 우선한다. 설정은 기동 시 읽으므로 변경 뒤 서비스를 다시 배포해야 적용된다. 운영의 비밀 아닌 값은 manyak-terraform `oci/prod/services/<서비스>.env`, 비밀값은 운영 호스트 `/opt/manyak/secrets/<서비스>.env`에서 주입한다. 레포 값을 바꾸면 호스트에서 `deploy.sh sync` 뒤 그 서비스를 다시 배포한다. 이 도메인이 읽는 설정만 적는다. 기본값이 "빈 값"이면 변수가 없어도 빈 문자열로 기동한다. "없음"이면 변수가 없을 때 기동에 실패한다.

<br>

**1. 대시보드**

| 이름 | 기본값 | 주입 출처 | 비고 |
|---|---|---|---|
| `MANYAK_ADMIN_DASHBOARD_EXCLUDED_USER_IDS` | `1,2,3,4,5,10,11,206,207` | 운영 호스트 비밀값 파일만<br>개발은 주입 없음 | 콤마 구분 회원 내부 ID<br>값을 주면 기본값 전체를 대체하므로 운영 값은 기본 목록에 심사 계정 같은 추가 회원을 더한 전체 목록<br>대시보드 요약과 차트, DB 분석 지표 중 신규 가입자, 턴 도달률, 채팅 옵션 비중, 결제 내역 목록에서 제외하고 AI 비용에는 적용하지 않으며 기본값의 출처였던 옛 Grafana 대시보드 `grafana/dashboards/service-stats.json`의 소비 활동 제외 목록과 같음<br>제작 세션 차트는 이 목록에서 `MANYAK_OFFICIAL_USER_PUBLIC_ID`의 회원을 뺀 나머지를 제외 |

관리자 토큰 수명과 대상 클레임 값, 분석 도구 지표의 오늘 값 유효 시간 10분과 확정일 기준(오늘에서 2일 이전), 분석 지표와 DB 지표의 플랫폼 조회 시간 한도 5초, 실패 쿨다운 60초, 캠페인 분석과 사용자, 전환, 기능 지표의 조회 시간 한도 10초와 갱신 시간 한도 60초, 분석 도구 갱신의 요청 대기 10초, 컨테이너당 비용 예산(최근 5분 500)과 그 가운데 배치와 백필 몫(300), 분석 값 배치의 실행 간격 5분과 새벽 배치 시작 시각 KST 03:00, 초기 백필 시작일 2026-07-01, 배치 켜기 여부(기본 켬, 테스트 프로파일은 끔), 유입 소스 목록(`ig`, `th`와 `threads`, `dc`), 캠페인 목록(차수, 캠페인 값, 시작일, 종료일, 대상 스토리), 실시간 이미지 장당 원가(초기 48원), Langfuse 비용의 원화 환율(초기 1,400원), Langfuse 추적 이름과 기능의 매핑 표, Langfuse 값의 오늘 유효 시간 10분과 어제 1시간, Langfuse 호출 시간 한도 10초, 호출 간격 1초, 한 응답의 최대 호출 6번, 호출 구간 기본 3일, 행 제한 1,000, 실패 쿨다운 60초, 설치 지표의 캐시 시간 1시간, 호출 시간 한도 10초, 실패 쿨다운 60초, 보고서 버킷 이름 `pubsite_prod_7346202752431827582`와 패키지 이름 `app.manyak`, 인프라 지표의 기간 상한 31일과 집계 간격 경계(2일, 7일, 63일), 캐시 60초, 전체 호출 시간 한도 5초, Prometheus 연결 1초와 질의 3초, Redis 1초, 실패 쿨다운 60초, DB 테이블 크기의 캐시 5분과 개수 상한 100은 설정 파일의 고정값이다.

<br>

**2. 분석 지표와 설치 지표**

| 이름 | 기본값 | 주입 출처 | 비고 |
|---|---|---|---|
| `MANYAK_AMPLITUDE_API_KEY` | 빈 값 | dev 비밀값과 운영 호스트 비밀값 파일 | 공통 분석 발행기와 같은 키<br>운영 프로젝트 하나뿐이라 개발 서버도 같은 값 |
| `MANYAK_AMPLITUDE_SECRET_KEY` | 빈 값 | dev 비밀값과 운영 호스트 비밀값 파일 | Dashboard REST API 기본 인증 |
| `MANYAK_AMPLITUDE_TEAM_COHORT_ID` | 빈 값 | 개발과 운영 `services/server.env`에 같은 값을 직접 기록 | 팀 계정 코호트 ID<br>분석 지표 세분화 조회의 세그먼트 `userdata_cohort` 제외 조건에 사용<br>비어 있으면 제외 없이 조회 |
| `MANYAK_AMPLITUDE_DASHBOARD_BASE_URL` | `https://amplitude.com` | 주입 없음 | US 데이터 센터 |
| `MANYAK_ADMIN_PUSH_OPENS_MEASURED_FROM` | 빈 값 | 개발과 운영 `services/server.env`에 직접 기록 | 푸시 열람과 알림함 열람의 웹 측정 시작일 KST `YYYY-MM-DD`<br>푸시와 알림함 딥링크에 UTM을 붙인 서버를 운영에 배포한 날<br>비어 있으면 웹 조회를 보내지 않고 웹 열람 값을 측정 시작 전으로 응답 |
| `MANYAK_ADMIN_PUSH_OPENS_APP_MEASURED_FROM` | 빈 값 | 개발과 운영 `services/server.env`에 직접 기록 | 푸시 열람과 알림함 열람의 앱 측정 시작일 KST `YYYY-MM-DD`<br>알림 열기 이벤트 `client_notification_opened`를 보내는 앱 버전(v1.7.7)을 Play에 배포한 날<br>비어 있으면 앱 조회를 보내지 않고 앱 열람 값을 측정 시작 전으로 응답<br>두 측정 시작일이 모두 비면 분석 도구를 조회하지 않고 모든 열람을 측정 시작 전으로 응답 |
| `MANYAK_PLAY_STATS_SA_KEY_BASE64` | 빈 값 | 운영 호스트 비밀값 파일만<br>개발은 주입 없음 | Play 보고서 읽기 전용 서비스 계정 키 JSON의 base64<br>개발 서버는 설치 지표가 사용 불가 |

<br>

**3. AI 비용**

| 이름 | 기본값 | 주입 출처 | 비고 |
|---|---|---|---|
| `MANYAK_ADMIN_LANGFUSE_HOST` | 빈 값 | 운영 호스트 비밀값 파일<br>개발은 주입 없음 | AI 서버와 같은 Langfuse 주소 |
| `MANYAK_ADMIN_LANGFUSE_PUBLIC_KEY` | 빈 값 | 같은 시크릿의 `AI_LANGFUSE_PUBLIC_KEY` | 공개 API 키 |
| `MANYAK_ADMIN_LANGFUSE_SECRET_KEY` | 빈 값 | 같은 시크릿의 `AI_LANGFUSE_SECRET_KEY` | 비밀 키<br>로그와 응답에 넣지 않음 |
| `MANYAK_ADMIN_LANGFUSE_ENVIRONMENT` | 빈 값 | 운영 `services/server.env`에 직접 기록 | Langfuse 관측의 환경 이름<br>운영 AI가 Langfuse에 남기는 환경 이름과 같아야 함 |
| `MANYAK_ADMIN_LANGFUSE_RETENTION_DAYS` | `30` | 주입 없음 | Langfuse 요금제의 데이터 보관 일수<br>보관 시작일 계산에 쓰고 요금제를 바꾸면 함께 바꿈 |

- 개발 서버는 주입하지 않아 AI 비용이 사용 불가다.
- 운영 호스트 설정에 세 시크릿 참조와 환경 이름을 추가해야 주입된다.

**4. 인프라 지표**

| 이름 | 기본값 | 주입 출처 | 비고 |
|---|---|---|---|
| `MANYAK_ADMIN_INFRA_HOST_SOURCE` | `cloudwatch` | 운영 `services/server.env` | `host`, `rds` 묶음의 출처<br>운영 `prometheus` |
| `MANYAK_ADMIN_INFRA_HOST_ASG` | 빈 값 | 주입 없음 | `host-source=cloudwatch`일 때의 오토스케일링 그룹 이름<br>운영 미사용 |
| `MANYAK_ADMIN_INFRA_RDS_INSTANCE` | 빈 값 | 주입 없음 | `host-source=cloudwatch`일 때의 RDS 인스턴스 식별자<br>운영 미사용 |
| `MANYAK_ADMIN_INFRA_PROMETHEUS_URL` | 빈 값 | 운영 `services/server.env` | 관측 서버 Prometheus의 조회 주소<br>운영 `http://obs-home`(운영 호스트의 tailnet 출구) |
| `MANYAK_ADMIN_INFRA_PROMETHEUS_USERNAME`, `MANYAK_ADMIN_INFRA_PROMETHEUS_PASSWORD` | 빈 값 | 운영 앱 시크릿 | Prometheus 읽기 계정 |
| `MANYAK_ADMIN_INFRA_PROMETHEUS_ACCESS_CLIENT_ID`, `MANYAK_ADMIN_INFRA_PROMETHEUS_ACCESS_CLIENT_SECRET` | 빈 값 | 주입 없음 | 조회 주소의 Cloudflare Access 서비스 토큰<br>운영은 마냑 tailnet이라 쓰지 않음 |

- 개발 서버에는 주입하지 않는다. 개발 서버의 인프라 지표는 Redis 묶음만 응답한다.
- CloudWatch 출처를 쓸 때 리전은 AWS SDK 기본 리전(`ap-northeast-2`)이다. 운영은 쓰지 않는다.

**5. 다른 도메인이 관리하는 값**

| 이름 | ADMIN이 쓰는 곳 |
|---|---|
| `MANYAK_AUTH_JWT_SECRET` | 관리자 토큰 서명과 검증<br>바꾸면 발급된 관리자 토큰이 전부 무효 |
| `MANYAK_GOOGLE_CLIENT_IDS` | 관리자 로그인의 신원 증명 대상 검증<br>관리자 페이지의 Google client ID가 목록에 있어야 함 |
| `MANYAK_OFFICIAL_USER_PUBLIC_ID` | 스토리 목록의 `original` 범위 판정<br>제작 세션 차트의 제외 목록 보정<br>비어 있으면 모든 스토리가 `user` |

<br>

**6. 관측**

| 이름 | 기본값 | 주입 출처 | 비고 |
|---|---|---|---|
| `MANYAK_TRACING_ENABLED` | `false` | 운영 `services/server.env` | |
| `MANYAK_OTLP_TRACES_ENDPOINT` | 빈 값 | 추적을 켠 운영 환경에 관측 서버의 `/v1/traces` 주소 주입 | 추적을 켜면 필수 |
| `MANYAK_OTLP_METRICS_ENABLED` | `false` | 운영 `services/server.env`<br>전송 URL은 같은 호스트의 otel-agent(`http://otel-agent:4318/v1/metrics`), 관측 서버 인증은 otel-agent가 붙임 | 관측 서버의 Prometheus로 전송 |
| `SENTRY_DSN` | 빈 값 | dev 비밀값과 운영 호스트 비밀값 파일 | |

<br>

### 6-4 배포 조건

| 확인 항목 | 기준 | 자동 여부와 한계 |
|---|---|---|
| 관리자 페이지 client ID | 관리자 페이지가 쓰는 Google client ID가 서버의 허용 목록에 포함 | 수동 검토 |
| 관리자 역할 | 운영 DB에 관리자 역할 행이 있어야 첫 로그인이 가능 | 수동 확인<br>서버는 역할 행 유무를 검사하지 않음 |
| Amplitude 시크릿 | dev와 운영 비밀값 파일에 키 두 개가 있음 | 수동 검토<br>비밀값이 서버 릴리스보다 먼저 |
| Play 서비스 계정 키 | 운영 비밀값 파일에 키가 있음<br>서비스 계정에 보고서 버킷 읽기 권한 | 수동 검토<br>비밀값이 서버 릴리스보다 먼저 |
| 인프라 지표 권한과 설정 | 운영 `services/server.env`에 `HOST_SOURCE=prometheus`와 조회 주소, 비밀값에 Prometheus 읽기 계정<br>관측 서버에 조회 주소, 기록 규칙, OpenSearch와 운영 호스트 지표 수집 | 수동 검토<br>`oci/prod` 머지와 `deploy.sh sync`, 관측 서버 반영이 필요하고 서버 릴리스와 순서가 바뀌어도 기동은 정상이며 해당 묶음만 빔 |
| Langfuse 시크릿 | 운영 비밀값 파일에 Langfuse 세 키와 환경 이름 | 수동 검토<br>비밀값 반영과 재배포가 필요하고 서버 릴리스와 순서가 바뀌어도 기동은 정상이며 AI 비용만 사용 불가 |
| 팀 계정 코호트 | 분석 도구에 팀 계정 코호트가 있고 ID가 설정값과 같음 | 수동 확인 |
| 와이어 계약 변경 | 관리자 API 응답이 바뀌면 관리자 페이지와 함께 배포<br>분석 도구 지표의 `pendingDates`와 늘어난 기간 상한은 관리자 페이지가 준비 중 표시와 재요청을 함께 배포<br>신규 가입자의 `signups.other` 제거는 관리자 페이지가 그 필드를 읽지 않고 새 플랫폼 필드를 없어도 되는 값으로 읽게 먼저 배포한 뒤 서버를 배포<br>기능 사용과 안정성의 `users.storyCompleteError` 제거도 관리자 페이지가 그 필드를 읽지 않고 `storyCompletion`을 없어도 되는 값으로 읽게 먼저 배포한 뒤 서버를 배포<br>AI 기능 `chat_compact`와 채팅 응답의 `summaryThroughTurn`은 서버를 먼저 배포하고 관리자 페이지 배포 전까지 `chat_compact`가 코드 이름 그대로 보임<br>플랫폼 묶음의 `unknown` 제거, 새 응답 필드, 새 엔드포인트, 새 전환 퍼널은 서버를 먼저 배포하고 관리자 페이지가 뒤에 배포<br>푸시 열람의 `pushOpens`는 웹과 앱의 합계로 바뀌어 관리자 페이지 배포 전까지 웹 기준 안내와 함께 합계가 보임<br>관리자 페이지는 `unknown`을 읽지 않아 순서가 바뀌어도 기존 화면은 깨지지 않고 새 영역만 사용 불가 | 수동 검토 |
| 분석 지표 정의 변경 | 조회 조건을 바꾸면 매개변수 해시가 바뀌어 지난 날짜를 처음부터 다시 받음<br>긴 범위는 여러 5분에 걸쳐 채워짐 | 수동 검토 |
| 관리자 경로 추가 | 회귀 테스트가 새 경로를 자동 수집하는지 테스트 결과에서 확인 | CI 자동 |
| 마이그레이션 | 기동 시 실행하므로 새 마이그레이션은 해당 코드보다 먼저 적용<br>재실행해도 같은 결과<br>Amplitude 조회 값 테이블은 서버 저장소의 다음 마이그레이션 번호 | 기동 시 자동 적용<br>마이그레이션 경로 변경 PR은 `tbls lint`와 `dbdoc/` 비교를 CI에서 자동 실행 |
| 코드 테스트 | 전체 테스트 통과 | CI 자동 |
| 컨테이너 기동 | 컨테이너 헬스체크와 `/actuator/health` `UP` | CI 자동 |

<br>

### 6-5 설정 변경

| 변경 대상 | 변경 위치와 적용 | 확인 조건 |
|---|---|---|
| 관리자 역할 부여와 회수 | 운영 DB에서 역할 행 추가 또는 삭제<br>다음 요청부터 반영<br>재배포 없음 | 회수된 계정의 관리자 요청이 권한 없음으로 거절됨<br>감사 로그 조회 응답의 `admin.isAdmin` |
| 관리자 토큰 수명 | 설정 파일 변경 후 재빌드 | 로그인 응답의 `expiresIn` |
| 팀 계정 제외 목록 | 환경 변수 변경 후 서비스 재배포 | 대시보드 요약의 회원 수 변화 |
| 팀 계정 코호트 구성원 | 분석 도구에서 코호트 편집<br>오늘과 어제 값은 다음 갱신부터 반영<br>확정한 지난 날짜는 반영되지 않아 필요하면 분석 지표 행을 지움 | 분석 지표의 활성 사용자 수 변화 |
| 캠페인 목록 | 설정 파일 변경 후 재빌드와 배포 | 캠페인 목록 응답 |
| AI 모델 단가 | Langfuse 모델 설정에서 바꿈<br>배포 없음<br>새 단가는 바꾼 뒤 수집된 관측부터 적용되고 이미 수집된 관측은 다시 계산되지 않음 | 바꾼 뒤 새 관측의 비용이 새 단가인지 Langfuse 관측과 AI 비용 응답의 오늘 값으로 확인<br>과거 비용 보정은 별도 절차(Langfuse에서 관측 비용을 보정한 뒤 운영 DB의 그 날짜 `langfuse_ai_cost` 행을 지워 다시 받게 함) |
| 실시간 이미지 장당 원가, 환율, 추적 이름 매핑 | 설정 파일 변경 후 재빌드와 배포 | AI 비용 응답의 `chatImageUnitCostKrw`, `usdKrwRate`, `unmapped` |
| 초기 백필 시작일, 배치 몫 | 설정 파일 변경 후 재빌드와 배포 | `admin_analytics_backfill`의 `remaining_days`와 `cost` |
| 푸시 열람 측정 시작일 | `services/<서비스>.env` 변경 후 `deploy.sh sync`와 재배포와 서비스 재배포<br>앱 측정 시작일은 알림 열기 이벤트를 보내는 앱 버전의 Play 배포일에 설정 | 푸시 열람 응답의 `measuredFrom`, `androidMeasuredFrom` |
| 저장된 분석 값 다시 받기 | 운영 DB의 `admin_analytics_daily_values` 또는 `admin_analytics_range_values`에서 해당 `metric`과 날짜의 행 삭제<br>재배포 없음 | 다음 요청의 `admin_analytics_refreshed`에서 그 날짜를 받음 |
| Amplitude 키 교체 | 호스트 비밀값 파일 변경 후 서비스 재배포 | 분석 지표 응답 성공 |
| Play 서비스 계정 키 교체 | 호스트 비밀값 파일 변경 후 서비스 재배포 | 설치 지표 응답 성공 |
| 대칭키 | 호스트 비밀값 파일 변경 후 서비스 재배포 | 앱과 관리자 토큰이 모두 무효가 되어 재로그인 |
| 추적과 지표 전송 | `services/<서비스>.env` 변경 후 `deploy.sh sync`와 재배포 | |

<br>

### 6-6 적용과 복구

**1. 적용 순서**

| 순서 | 작업 | 확인 항목 |
|---|---|---|
| 1 | 설정과 역할 확인 | Google client ID 허용 목록, 관리자 역할 행, 마이그레이션 순서 |
| 2 | 동반 배포 확인 | 관리자 페이지와 함께 배포해야 하는지와 순서 |
| 3 | 배포 실행 | |
| 4 | 적용 결과 확인 | 배포 후 확인 항목 |

<br>

**2. 진행 중인 요청**

| 상황 | 처리와 한계 |
|---|---|
| 롤링 교체 중 관리자 토큰 | 대칭키에만 의존하므로 컨테이너 교체와 무관 |
| 롤링 교체 중 변경 요청 | 변경과 감사 로그가 한 트랜잭션이라 끊기면 둘 다 남지 않음 |

<br>

**3. 복구**

자동 복구가 실행돼도 서비스가 정상으로 돌아오지 않았을 수 있으므로 실제 서버 상태를 확인한다.

| 상황 | 복구 방식 | 한계와 확인 사항 |
|---|---|---|
| 새 컨테이너 헬스체크 실패 | 새 컨테이너만 지우고 기존 컨테이너가 계속 서비스 | 실패한 다이제스트는 호스트가 기록해 다시 시도하지 않고, 배포 잡의 스모크가 실패하면 `:prod`를 직전 다이제스트로 되돌림 |
| 배포는 정상이나 동작 오류 | revert 커밋 릴리스 또는 `Prod Rollback (GHCR :prod)` 워크플로나 호스트 `deploy.sh <서비스> rollback`으로 직전 이미지 재배포 | health 기반 자동 복구는 관리자 로그인 실패를 탐지하지 않음 |
| 관리자 계정 탈취 의심 | 운영 DB에서 역할 행 삭제 | 다음 요청부터 거절<br>이미 한 변경은 감사 로그로 확인하고 각 도메인의 되돌리기 규칙을 따름 |
| 마이그레이션 적용 후 되돌리기 | 적용된 마이그레이션은 되돌리지 않음 | 새 테이블은 구버전 코드와 호환 |
| 설정 오류 | 잘못된 값을 이전 값으로 복구 후 서비스 재배포 | 이미지 태그 복원만으로 설정은 복원되지 않음 |
| 잘못 저장된 분석 값 | 해당 행 삭제 | 확정 행도 지우면 다음 요청에서 다시 받음<br>구버전 코드로 되돌려도 테이블은 남고 쓰이지 않음 |

<br>

### 6-7 배포 후 확인

| 확인 항목 | 자료 | 기준 |
|---|---|---|
| 기동 | 배포 출력의 이미지와 컨테이너 상태, 헬스체크 `/actuator/health`, 스모크 테스트 | 의도한 이미지로 기동<br>`UP` |
| 관리자 로그인 | 로그 `admin_login_succeeded`<br>`admin_login_rejected` | 역할 있는 계정이 로그인됨 |
| 권한 판정 | 로그 `admin_access_denied` | 급증하지 않음 |
| 대시보드 | 대시보드 요약과 차트 응답 | 모든 지표가 채워지고 분포 차트가 9개 |
| 목록 | 스토리, 채팅, 회원, 결제 목록 첫 페이지 | 성공 응답과 `totalElements` |
| 분석 지표 | 기본 범위의 분석 지표 응답 | 성공 응답과 `daily` 30개, `pendingDates` 빈 배열<br>사용 불가면 `admin_analytics_fetch_failed`의 `reason`<br>배포 전에 받은 지난 날짜는 다시 받지 않음(`admin_analytics_refreshed`의 `fetched_days`가 오늘과 어제 이하) |
| 전체 조건 | 배포 뒤 첫 분석 지표 갱신의 `_active` 전체 응답과 같은 날짜의 Amplitude 차트 값(국내 조건, 플랫폼 `Web` 또는 `Android` 세그먼트, 통합 대시보드 DAU의 전체) | 두 값이 같음<br>`total`이 `web`과 `android`의 합 이하<br>대역이 값 배열 필터를 거절하면 공통 실패 규칙(저장 값, 준비 중 날짜, 503)대로 응답하고 필터 표현을 고친 뒤 같은 날짜를 다시 받아 대조 |
| 커스텀 이벤트 | 기본 범위의 캠페인 추이 `signups`, 신규 가입자 `signupsByPlatform`, 앱 신규 활성 사용자, `guest-limit-login` 응답과 같은 날짜의 Amplitude 차트(`ce:신규 가입 (구글·카카오)`, `ce:핵심 활동`, `ce:로그인 성공 (구글·카카오)`, 같은 국가와 플랫폼 조건) | 확정일 값이 차트 값과 같음<br>대역이 커스텀 이벤트 이름을 거절하거나 모든 날짜가 0이면 Amplitude의 커스텀 이벤트 이름과 구성이 제품 제약과 같은지 확인 |
| 새 퍼널 조건 | `first-visit-activation`, `android-activation`, `web-to-android`, 캠페인 첫 방문 활성화 퍼널 기본 범위 응답과 같은 조건의 Amplitude 퍼널 차트(신규 사용자 또는 활성 사용자, 같은 단계와 전환 창) | 단계별 사용자 수가 차트 값과 같음<br>`turn_number` `greater or equal` 필터를 거절하면 공통 실패 규칙대로 응답하고 필터 표현을 고친 뒤 다시 받아 대조 |
| 캠페인 분석 | 캠페인 목록과 기본값의 추이 응답 | 성공 응답과 `campaign`이 목록의 진행 중 항목<br>`budget_exceeded`가 반복되면 호출 묶음 재검토 |
| 앱 열람 | 앱 측정 시작일을 설정한 뒤 확정일이 포함된 푸시 열람 응답과 같은 날짜의 Amplitude 차트(`client_notification_opened`, 이벤트 속성 `utm_source` `push`와 `inbox`, `utm_campaign` 묶음, 고유 사용자) | 캠페인 하나와 출석 리마인드의 날짜별 앱 값이 차트 값과 같음<br>캠페인 열람 응답의 같은 캠페인 값이 집계 범위의 날짜 합과 같음 |
| 사용자, 전환, 기능 지표 | 기본 범위의 사용자 활동, 전환 퍼널 하나, 기능 사용 응답과 DB 지표 응답 | 성공 응답 |
| 분석 값 백그라운드 갱신 | 오늘 값이 만료된 뒤와 값이 없는 날짜가 있을 때의 분석 지표, 캠페인 추이, 사용자 활동 응답과 요청 로그의 `duration_ms` | 오늘 값만 만료된 요청의 응답 시간이 1초 안팎<br>값이 없는 날짜가 있는 요청도 응답 시간이 10초를 크게 넘지 않음<br>갱신 뒤 같은 요청의 `asOf`가 새로 받은 시각 |
| 세션의 게스트와 회원 | 기본 범위의 세션 `segment=guest`, `segment=member` 응답과 같은 날짜의 Amplitude 평균 세션 길이 차트(국내 조건, 사용자 속성 `user_id` 없음과 있음 세그먼트) | 확정일의 `all`, `web`, `android`가 차트 값과 같음<br>대역이 세그먼트 조건을 거절하면 공통 실패 규칙대로 응답하고 조건 표현을 고친 뒤 다시 받아 대조 |
| DB 지표의 플랫폼 값 | 신규 가입자, 턴 도달률, 채팅 옵션 기본 범위 응답과 같은 날짜의 Amplitude 차트(`ce:신규 가입 (구글·카카오)`, AI 응답 성공 이벤트 재생성 아님과 턴 번호 1, 국내 조건, `platform`별) | 확정일의 `signupsByPlatform`과 `platforms`의 턴 1 `chats`가 차트 값과 같음<br>배포 다음 날 `pendingDates`가 빈 배열<br>응답에 `unknown`이 없음 |
| 사용자 리텐션 | 기본 범위의 리텐션 `all` 응답과 같은 조건의 Amplitude 리텐션 차트(New User에서 Any Active, N-Day, 국내 조건, 시작과 복귀 이벤트에 플랫폼 `Web` 또는 `Android`)<br>운영 DB의 `users_retention` 확정 행 | 코호트마다 `users`가 차트의 코호트 인원, `d1`이 차트의 Day 1과 같음<br>배포 다음 날 `admin_analytics_backfill`이 `phase` `backfill`, `result` `done`이 된 뒤 서비스 시작일 이후 확정 행이 모두 인덱스 0~31을 갖고 어느 것도 `incomplete` 아님 |
| 리텐션 시작 집단 | 기본 범위의 `cohort=signup`, `cohort=first-chat` `all` 응답과 같은 조건의 Amplitude 리텐션 차트(`ce:신규 가입 (구글·카카오)` 또는 AI 응답 성공 이벤트 턴 번호 1과 재생성 아님에서 Any Active, N-Day, 국내 조건) | 코호트마다 `users`와 `d1`이 차트 값과 같음 |
| 세션 길이 분포 | 기본 범위의 세션 길이 분포 `segment=all`, `segment=member` 응답과 같은 날짜의 Amplitude 세션 길이 차트(국내 조건, 회원은 `user_id` 있음 세그먼트) | 확정일 하루의 구간별 세션 수가 차트 값과 같음<br>대역이 세그먼트 조건을 거절하면 공통 실패 규칙대로 응답하고 조건 표현을 고친 뒤 다시 받아 대조 |
| 간편 제작 6단계 퍼널 | `web-first-visit`, `creation-entry-chat`, 캠페인 간편 제작 퍼널 기본 범위 응답과 같은 조건의 Amplitude 퍼널 차트(같은 6단계, `web-first-visit`은 New Users, 나머지는 Active Users) | 단계별 사용자 수가 차트 값과 같음<br>캠페인 간편 제작 퍼널 4차의 값이 4차 Web 대시보드 간편 제작 핵심 퍼널과 같은 날짜 범위에서 날짜 단위 시작 차이만큼만 다름 |
| 간편 제작 실패율 | 기본 범위의 기능 사용 응답과 운영 DB의 같은 날짜 `story_creation_requests` 집계 | 날짜마다 `requests`와 `failed`가 같음 |
| 분석 값 배치 | 첫 배포 뒤 몇 시간의 `admin_analytics_backfill`<br>다음 날 KST 03:00 이후 로그 | `backfill`의 `remaining_days`가 줄다가 `done`<br>`nightly`가 그날 `done`<br>한 5분 슬롯에 실행 로그가 하나뿐<br>`backfill`이 `done`이 된 뒤 활동 탭과 유입 탭의 기본 범위 요청이 `admin_analytics_refreshed`에서 오늘 날짜만 받음 |
| 설치 지표 | 설치 지표 응답 | 성공 응답과 `asOf`가 오늘에서 며칠 안<br>사용 불가면 `admin_play_stats_fetch_failed`의 `reason` |
| 인프라 지표 | 기본 범위의 인프라 지표와 DB 테이블 크기 응답 | 성공 응답과 빈 `unavailable`, 여섯 묶음이 모두 `null` 아님, `requests.requests`와 `hostSystem.memoryAvailableBytes`에 점이 있음<br>묶음이 비면 `admin_infra_metrics_fetch_failed`의 `reason`과 `service` |
| AI 비용 | 기본 범위의 AI 비용 응답 | 성공 응답, `unmapped` 빈 배열, 비용이 있는 날짜의 `costKrw`가 `null`이 아님<br>사용 불가면 `admin_ai_cost_fetch_failed`의 `reason` |
| AI 비용 백필 | 배포 뒤 첫 몇 실행의 Langfuse 호출과 저장 행 | 보관 시작일부터 KST 오늘 − 2일까지 모든 날짜에 `langfuse_ai_cost` 확정 행이 있음<br>`admin_ai_cost_fetch_failed`의 `status` 400이 없음 |
| 감사 로그 | 운영 작업 1건 뒤 감사 로그 조회 | 해당 행이 보임 |

<br>

### 6-8 배포 실패 진단

| 실패 상황 | 확인할 자료와 위치 | 원인별 조치 |
|---|---|---|
| 기동 중 설정 검증 실패 | 시작 로그의 예외 메시지 | 대칭키 길이와 추적 주소 누락 중 해당 값 수정 후 서비스 재배포 |
| 관리자 로그인이 전부 인증 실패 | 요청 로그<br>Google client ID 시크릿 | 관리자 페이지의 client ID가 허용 목록에 없으면 추가 후 서비스 재배포 |
| 관리자 로그인이 전부 권한 없음 | 로그 `admin_login_rejected`의 `reason` | `no_role`이면 운영 DB의 역할 행 확인<br>`no_member`면 그 Google 계정으로 앱에 먼저 가입 |
| 모든 관리자 요청이 인증 실패 | 요청 로그<br>관리자 페이지의 쿠키 만료 | 토큰 만료면 재로그인<br>대칭키 변경이면 재로그인 안내 |
| 변경 API가 전부 서버 오류 | Sentry<br>감사 로그 테이블 존재 여부 | 마이그레이션 적용 확인 |
| 백필이 끝나지 않음 | `admin_analytics_backfill`의 `result`, `reason` | `budget_share`만 반복되면 화면 요청이 시작한 갱신이 예산을 먼저 쓰는 중이라 대기<br>`claim_failed`면 Redis 연결<br>`no_credentials`면 Amplitude 시크릿 |
| 분석 지표가 계속 사용 불가 | `admin_analytics_fetch_failed`의 `reason`과 `endpoint` | `no_credentials`면 시크릿 JSON과 운영 호스트 설정 참조<br>`http_error`에 인증 실패 상태면 키 값<br>`rate_limited`면 쿨다운 뒤 자동 재호출이므로 대기<br>`budget_exceeded`면 같은 5분에 갱신한 엔드포인트가 많은 것이므로 대기하고, 한 엔드포인트만 반복되면 그 엔드포인트의 조회 구성과 기간 상한 재검토 |
| 설치 지표가 계속 사용 불가 | `admin_play_stats_fetch_failed`의 `reason`과 `status` | `no_credentials`면 운영 시크릿 JSON과 운영 호스트 설정 참조<br>`http_error`에 권한 거부 상태면 서비스 계정의 버킷 읽기 권한<br>`http_error`에 상태가 없으면 키의 base64와 JSON 형식, 그다음 저장소 연결<br>`no_reports`면 Play Console의 보고서 생성 여부와 패키지 이름<br>`parse_error`면 보고서 형식 변경 |
| 인프라 지표의 묶음이 계속 비어 있음 | 응답의 `unavailable`, `admin_infra_metrics_fetch_failed`의 `reason`, `service`, `error_code` | `service`가 `prometheus`면 운영 호스트의 tailnet 출구(ts-egress)와 관측 서버 입구, 읽기 계정 확인<br>`service`가 `cloudwatch`(설정 출처가 cloudwatch일 때만)이고 `access_denied`면 AWS 권한<br>`throttled`면 60초 뒤 다시 시도<br>`incomplete`면 `error_code`를 보고 60초 뒤 다시 시도하며 `Forbidden`이면 역할 정책<br>`timeout`이나 `aws_error`면 AWS 상태<br>`service`가 `prometheus`이고 `access_denied`면 읽기 계정 비밀값, `timeout`이나 `prometheus_error`면 관측 서버와 그 연결 상태<br>`service`가 `redis`면 Redis 컨테이너 |
| AI 비용이 계속 사용 불가 | `admin_ai_cost_fetch_failed`의 `reason`과 `status` | `not_configured`면 운영 `services/server.env`의 Langfuse 시크릿 참조와 환경 이름<br>`http_error`에 401이면 키 값<br>`rate_limited`면 호출 제한이 풀린 뒤 다시 시도<br>`parse_error`면 Metrics API 응답 형식과 서버 구현 |
| AI 비용 조회가 400 | `admin_ai_cost_fetch_failed`의 `status` 400과 요청 구간 | 보관 일수 설정이 실제 Langfuse 보관 기간보다 길면 보관 시작일이 너무 이름<br>`MANYAK_ADMIN_LANGFUSE_RETENTION_DAYS`를 줄임 |
| AI 비용이 0이거나 `unmapped`만 있음 | 응답의 `unmapped`와 Langfuse 추적 이름 | 환경 이름 설정과 추적 이름 매핑 표 |
| 묶음이 `null`인데 `unavailable`에 없음 | 응답에서 `null`인 묶음 | 그 묶음의 환경 변수 |
| Prometheus 묶음의 점 목록이 비어 있음 | 관측 서버 Prometheus의 기록 규칙 계열 | 기록 규칙이 평가되는지, 수집기가 OpenSearch와 운영 호스트 지표를 보내는지 |
