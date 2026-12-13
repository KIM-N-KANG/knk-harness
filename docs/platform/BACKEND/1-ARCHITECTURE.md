# 1 백엔드 실행 기반

기술 환경과 공통 요청 경계는 서버 dev `32ae380`의 빌드 설정과 코드를 기준으로 하며 운영 활성 상태의 증거가 아니다. 현재 기능별 구조와 계약은 도메인 세트에서 확인한다.

<br>

### 1-1 기술 환경

| 분류 | 기술 |
| --- | --- |
| 언어, 런타임 | Kotlin 2.2.21, Java 21 (Temurin) |
| 프레임워크 | Spring Boot 4.0.6, Spring MVC + `SseEmitter`(SSE), WebClient(AI 스트림 수신) |
| 영속성 | Spring Data JPA, PostgreSQL(운영), H2(테스트), Flyway 마이그레이션 |
| Redis | refresh 토큰, 동의 대기 코드와 연동 코드, 체험 카운터, 채팅 생성 중 상태와 이벤트 보관, 배치 회차 선점 |
| 메시지 발행 | 알림 아웃박스의 원격 모드. dev, prod, local 모두 Kafka(`MANYAK_PUSH_BROKER=kafka`). SQS 발행기는 코드에만 남음 |
| 검색, 객체 저장 | OpenSearch(스토리 검색), S3 호환 객체 저장소(이미지, 운영 Cloudflare R2, dev MinIO) |
| 인증 | Spring Security, OAuth2 Resource Server(JWT), 소셜 OIDC ID 토큰 검증(Nimbus: Google, Kakao 공용) |
| 관측 | Logstash Logback Encoder(JSON 구조화 로그), Sentry, Spring Actuator, Micrometer OTLP 메트릭, OpenTelemetry 트레이스 |
| API 문서 | SpringDoc OpenAPI (Swagger UI) |
| 빌드, 배포 | Gradle(Kotlin DSL), Docker multi-stage, GitHub Actions |

<br>

### 1-2 요청 흐름

```mermaid
graph LR
    Browser[브라우저] -->|X-Manyak-Device-Id, X-Manyak-Session-Id, 브라우저 주소, BFF 확인 헤더 주입| BFF["Next.js BFF 프록시<br/>/api/* → API_BASE_URL"]
    Android[Android 앱] --> Server
    BFF --> Server["manyak-server /api/v1/*<br/>request_id 부여, device_id 해시, 구조화 로그"]
    Server -->|X-Manyak-Request-Id, X-Manyak-Session-Id, X-Manyak-Device-Id-Hash 전달| AI["manyak-ai<br/>스토리 생성, 검수, 대화 요약(동기 REST), 채팅 턴(SSE)"]
```

<br>

### 1-3 핵심 구조

| 특징 | 요지 | 기준 |
| --- | --- | --- |
| 게스트 허용과 선택적 인증 | 익명을 허용하는 경로는 토큰이 없거나 무효이면 익명으로 처리<br>유효한 앱 토큰이면 요청자를 회원으로 귀속<br>인증 수준은 경로마다 다르며 간편 제작, 채팅, 피드백은 익명 허용 | [ACCOUNT 4-2-1 공통 규칙과 헤더](../../spec/ACCOUNT/BACKEND/4-2-CONTRACT.md#4-2-1-공통-규칙과-헤더) |
| 내부 PK와 공개 식별자 분리 | 순차 PK를 API에 노출하지 않고 외부에 노출하는 리소스는 `public_id` UUID를 사용<br>임시 리소스와 카탈로그의 예외는 도메인 스키마가 정함 | [STORY 3-2-1](../../spec/STORY/BACKEND/3-2-DB-SCHEMA.md#3-2-1-공통-규칙), [CHAT 3-2-1](../../spec/CHAT/BACKEND/3-2-DB-SCHEMA.md#3-2-1-공통-규칙) |
| AI 서버 중계 | 스토리라인 생성과 컴파일, 검수, 대화 요약은 동기 REST로 호출<br>채팅 턴은 SSE로 받아 중계<br>결과를 검증한 뒤 저장 | [도메인 목록의 AI 계약](../../spec/AGENTS.md#1-도메인과-세트) |
| 상관관계 관측 | 모든 요청에 `request_id`를 부여하고 `device_id_hash`로 익명 요청을 이어 로그, Sentry, `ai_call_logs`를 연결 | [분석 기준 6-3](../../reference/ANALYTICS.md#6-3-요청-식별자와-상관관계) |
| 소프트 삭제 | 스토리와 채팅은 `deleted_at`을 기록하고 조회에서 제외 | [STORY 3-2-1](../../spec/STORY/BACKEND/3-2-DB-SCHEMA.md#3-2-1-공통-규칙), [CHAT 3-2-1](../../spec/CHAT/BACKEND/3-2-DB-SCHEMA.md#3-2-1-공통-규칙) |
| 남용 방지 계층 | 게스트 허용으로 넓어진 악용 여지를 여러 장치로 줄임 | [1-5 남용 방지 설계](#1-5-남용-방지-설계) |

<br>

### 1-4 코드 모듈과 도메인

서버 코드는 `src/main/kotlin/com/knk/manyak/` 아래 패키지로 나뉜다. 패키지와 도메인 세트는 일대일이 아니다. 패키지 사이의 참조는 계층을 따라 위에서 아래로만 향하며 계층과 이유는 [BE-061](../../reference/decisions/BACKEND.md#be-061)에 있다. 패키지 안에서 `entity`에는 JPA 엔티티(임베더블, 매핑 상위 클래스, 복합 키 포함)만 두고 enum과 값 타입은 그 패키지의 `dto`에 둔다. 서버의 `EntityPackageContentsTests`가 이를 강제한다. `repository`의 조회 결과 타입은 쿼리 옆에 두되 다른 패키지가 쓰는 것은 `dto`로 옮긴다. 다른 패키지의 엔티티와 저장 계층을 참조하지 않는다. 값은 그 패키지의 조회 서비스가 돌려주는 결과 타입으로 읽고, 행 잠금은 잠금 진입점으로, 쓰기는 명령으로 한다. 서버의 `ModuleBoundaryTests`가 직접 참조, 순환, `global`의 도메인 참조를 하나라도 발견하면 실패한다. 목록과 집계를 위한 SQL 읽기는 각 도메인 3-2의 "참조하는 다른 도메인의 컬럼" 표에 적힌 컬럼에 한한다.

| 패키지 | 도메인 세트 |
| --- | --- |
| `auth`, `invite`, `migration` | ACCOUNT |
| `credit` | PAYMENT |
| `chat`, `feedback` | CHAT<br>`chat/controller/MyChatController`는 ACCOUNT의 내 채팅 목록 |
| `story`, `image`, `search` | STORY<br>`story/submission`은 MODERATION<br>`story/controller/MyStoryController`는 ACCOUNT의 내 스토리 목록 |
| `push` | NOTIFICATION<br>발송 요청의 소비와 FCM 발송은 별도 저장소 `manyak-notification` |
| `notice` | NOTICE |
| `admin` | ADMIN |
| `adminkit` | ADMIN<br>다른 도메인의 관리자 API가 함께 쓰는 감사 기록, 요청자, 관리자 역할 조회, 목록 조회 공통 도구<br>`global`만 참조 |
| `global` | 이 플랫폼 기반: 앱 보안 필터 체인, 공통 오류 응답, 상관관계 필터, 구조화 로그, 인증과 감사 처리의 DB 원문 로그 차단 필터, `ai_call_logs`, 분석 이벤트 발행<br>도메인 패키지를 참조하지 않음<br>계정 판정과 회원 식별자처럼 도메인 값이 필요하면 `global`이 인터페이스를 정의하고 `auth`가 구현 |

<br>

### 1-5 남용 방지 설계

게스트 허용과 선택적 인증은 가입 전 진입 장벽을 없애는 대신 악용 여지를 넓힌다. 아래 장치를 계층으로 쌓아 줄인다.

| 계층 | 막는 것 | 장치 |
| --- | --- | --- |
| 진입 상한 | 가입 전 무제한 무료 사용 | 기기별 체험 한도 ([PAYMENT 4-1-4](../../spec/PAYMENT/BACKEND/4-1-PIPELINES.md#4-1-4-체험-예약-복원-스냅샷)) |
| 전환 차단 | 게스트 콘텐츠의 반복 이관 | 이관 계정당 1회 잠금과 시도 상한 ([ACCOUNT 4-1-10](../../spec/ACCOUNT/BACKEND/4-1-PIPELINES.md#4-1-10-게스트-이관))<br>게스트와 회원 사이의 교차 접근 차단 ([STORY 5-1-2](../../spec/STORY/BACKEND/5-1-SECURITY.md#5-1-2-소유권과-읽기-판정), [CHAT 5-1-2](../../spec/CHAT/BACKEND/5-1-SECURITY.md#5-1-2-소유권-판정)) |
| 재가입 차단 | 탈퇴와 재가입 반복으로 계정 단위 1회성 혜택을 다시 받음 | 끊긴 소셜 연동 재사용, 보상 신원과 정지 상태 승계 ([ACCOUNT 4-1-6](../../spec/ACCOUNT/BACKEND/4-1-PIPELINES.md#4-1-6-계정-생성과-재가입))<br>재가입 계정의 회원 체험은 소진 상태로 시작 ([PAYMENT 4-1-4](../../spec/PAYMENT/BACKEND/4-1-PIPELINES.md#4-1-4-체험-예약-복원-스냅샷)) |
| 회원 재화 보호 | 선차감 뒤 실패의 과금과 이중 환불 | 차감과 환불의 1회 처리, 선차감 대사, 보상 멱등 키 ([PAYMENT 5-1-6](../../spec/PAYMENT/BACKEND/5-1-SECURITY.md#5-1-6-재화-보호), [PAYMENT 4-1-15](../../spec/PAYMENT/BACKEND/4-1-PIPELINES.md#4-1-15-선차감-대사)) |
| 요청량 상한 | 게스트 요청의 대량 AI 호출과 기기 교체의 규모 | 입구와 서버의 주소별 상한 ([1-8 요청 제한](#1-8-요청-제한)) |
| 관측 보완 | 우회 시도의 사후 탐지 | 상관관계 식별자, 호출량과 카운터 키 증가 추이 |

디바이스 헤더 변조, 기기 교체와 게스트 간 리소스 접근은 막지 않고 수용한다. 디바이스 헤더 변조와 기기 교체로 받는 체험의 규모는 주소별 상한으로 묶는다. ([BE-045](../../reference/decisions/BACKEND.md#be-045), [BE-062](../../reference/decisions/BACKEND.md#be-062))

<br>

### 1-6 보안 설정

| 항목 | 설정 |
| --- | --- |
| 필터 체인 | `/api/v1/admin/**`은 관리자 토큰 필터를 쓰는 별도 체인 ([ADMIN 5-1-1](../../spec/ADMIN/BACKEND/5-1-SECURITY.md#5-1-1-인증-수준과-토큰))<br>나머지 경로는 앱 토큰 체인<br>앱 체인도 `/api/v1/admin/**`를 모두 거부해 관리자 체인이 빠져도 관리자 경로가 열리지 않음 |
| 세션 | 두 체인 모두 서버 세션을 만들지 않는 stateless 구성<br>인증은 요청마다 `Authorization` 헤더의 토큰으로 판정 |
| CSRF | 두 체인 모두 비활성 |
| CORS | 허용 origin은 `MANYAK_CORS_ALLOWED_ORIGINS`(콤마 구분)<br>메서드 `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, 요청 헤더 전체 허용<br>`X-Manyak-Request-Id`를 노출 헤더로 지정 |
| Bearer 토큰 해석 생략 | 공개 인증 경로, 선택적 인증 경로, `/internal/**`, 공개 정적 자산은 리소스 서버가 토큰을 해석하지 않음<br>자동 첨부된 만료나 위조 토큰으로 401이 나지 않음<br>선택적 인증 경로의 회원 귀속은 별도 필터가 수행 |
| 내부 경로 | `/internal/**`은 사용자 인증 대신 공유 시크릿으로 보호 ([NOTIFICATION 5-1-6](../../spec/NOTIFICATION/BACKEND/5-1-SECURITY.md#5-1-6-내부-경로-보호)) |
| 무인증 허용 | `/actuator/health`와 하위 경로, `/error`, `/profile-presets/**`, API 문서 경로<br>`/actuator/prometheus`는 local 프로파일에서만 |

<br>

### 1-7 공통 오류 응답

모든 오류 본문은 `ApiErrorResponse` 형식이다. 필드와 도메인별 앱 코드는 각 도메인 계약과 오류 처리에서 정한다. ([ACCOUNT 4-2-1 공통 규칙과 헤더](../../spec/ACCOUNT/BACKEND/4-2-CONTRACT.md#4-2-1-공통-규칙과-헤더))

아래는 컨트롤러 메서드에 도달하기 전에 프레임워크가 판정하는 요청 오류와 예상하지 못한 오류이며 전역 핸들러가 처리한다. 보안 필터가 인증을 요구하는 요청은 인증 판정이 먼저라 토큰이 없으면 아래 상태 대신 401로 끝난다.

| 상태 | `code` | 조건 | 응답 |
| --- | --- | --- | --- |
| 404 | `NOT_FOUND` | 매핑된 핸들러가 없는 경로<br>운영에서 끈 API 문서 경로 포함 | "요청한 리소스를 찾을 수 없습니다."<br>500으로 처리하지 않음 |
| 405 | `METHOD_NOT_ALLOWED` | 경로가 지원하지 않는 HTTP 메서드 | "지원하지 않는 HTTP 메서드입니다."<br>`Allow` 헤더에 허용 메서드 |
| 406 | `NOT_ACCEPTABLE` | `Accept` 협상 실패<br>예: SSE 경로에 `Accept: application/json` | "요청한 응답 형식(Accept)을 제공할 수 없습니다." |
| 413 | `PAYLOAD_TOO_LARGE` | 게스트 본문 상한 초과 ([1-8 요청 제한](#1-8-요청-제한)) | "요청 본문이 너무 큽니다." |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | 지원하지 않는 `Content-Type` | "지원하지 않는 Content-Type입니다." |
| 429 | `TOO_MANY_REQUESTS` | 서버의 요청량 상한 초과 ([1-8 요청 제한](#1-8-요청-제한)) | "요청이 너무 많습니다. 잠시 후 다시 시도해 주세요."<br>`Retry-After` 헤더 |
| 500 | `INTERNAL_SERVER_ERROR` | 예상하지 못한 예외 | "서버 오류가 발생했습니다."<br>스택트레이스와 내부 정보를 싣지 않음 |

일곱 상태 모두 `details`는 빈 배열이다. Sentry에는 500만 보낸다.

<br>

### 1-8 요청 제한

게스트 요청의 AI 호출량과 본문 크기에 상한을 둔다. 상한은 공개 입구(traefik)와 서버의 두 겹이다. 유효한 앱 접근 토큰을 가진 회원 요청은 게스트와 같은 주소에서 와도 어느 겹에서도 막지 않는다.

**1. 대상과 게스트 판정**

| 대상 | 경로 | 게스트 판정 |
| --- | --- | --- |
| 게스트 AI 경로 | 인증 수준이 `게스트 허용`인 경로 ([CHAT 5-1-1](../../spec/CHAT/BACKEND/5-1-SECURITY.md#5-1-1-인증-수준), [STORY 5-1-1](../../spec/STORY/BACKEND/5-1-SECURITY.md#5-1-1-인증-수준)) | 입구: `Authorization` 헤더가 없는 요청<br>서버: 토큰이 없는 요청<br>토큰이 있지만 유효한 앱 접근 토큰이 아니면 게스트로 처리하지 않고 거절해 가짜 헤더로 입구 상한을 피하지 못하게 함 |
| 익명 피드백 | `POST /feedbacks` | 서버: 유효한 앱 접근 토큰이 없는 요청 |
| 게스트 본문 | 인증 수준이 `선택` 또는 `게스트 허용`인 경로 | 서버: 유효한 앱 접근 토큰이 없는 요청 |

<br>

**2. 상한**

주소 기준은 IPv4 주소 하나, IPv6는 `/64` 대역 하나다. 숫자는 관측 1주로 보정할 후보값이다.

| ID | 겹 | 대상 | 기준 | 상한 | 초과 처리 | 근거 |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | 입구 | 게스트 AI 경로 | 연결 주소 | 분당 평균 120회, 순간 30회 | 429 | 웹 게스트는 BFF를 거쳐 Vercel 함수의 출구 주소 몇 개로 묶여 들어오므로 A1의 6배로 둠<br>한 주소의 대량 요청을 서버에 닿기 전에 끊는 용도 |
| A1 | 서버 | 게스트 AI 경로의 합 | 요청자 주소 | 1분 고정 창에 20회 | 429 | 기기 하나의 체험 전체가 스토리라인 생성 5회, 간편 제작 1회, 채팅 턴 5회라 한 사람이 분당 20회에 닿기 어려움<br>스트림 한 턴이 5~20초라 연속 진행도 분당 6회 안팎이고 재생성을 더해도 10회 안쪽<br>통신사 공용 주소(CGNAT) 뒤의 여러 게스트를 감안해 두 배 여유 |
| A2 | 서버 | 새 기기의 게스트 체험 첫 예약 ([PAYMENT 5-1-6](../../spec/PAYMENT/BACKEND/5-1-SECURITY.md#5-1-6-재화-보호)) | 요청자 주소 | 주소의 첫 새 기기부터 24시간에 10대 | 402 체험 소진 | 새 기기 하나의 체험 AI 원가를 약 500원으로 추정(원가 회수 가격인 간편 제작 250이프, 장당 48원인 실시간 이미지 5장, 채팅 턴과 스토리라인 생성)<br>주소 하나가 하루에 만드는 체험 원가를 약 5,000원으로 묶음<br>한 가정이나 사무실에서 하루에 새 기기 10대가 처음 체험하는 경우는 드묾 |
| A3 | 서버 | 익명 피드백 | 요청자 주소 | 1시간 고정 창에 5회 | 429 | 한 사람이 한 시간에 피드백을 여러 번 보내는 경우가 드묾<br>피드백 1건이 운영 Slack 알림 1건으로 이어짐 |
| A4 | 서버 | 게스트 본문 | 요청 | JSON 본문 64 KiB | 413 | 게스트가 보내는 가장 긴 입력인 채팅 입력 3,000자와 피드백 본문 2,000자는 UTF-8로 각각 9 KB, 6 KB 안쪽<br>이미지는 presigned URL로 올려 본문에 없음 |

- A4는 본문 전체를 메모리에 읽기 전에 끊는다. 길이 헤더가 없는 청크 전송도 64 KiB를 넘는 순간 끊는다.
- 서버 판정 순서는 무효 토큰 거절, A4, A1과 A3, 본 처리다. A2는 본 처리의 체험 예약에서 판정한다.
- 429, 413과 무효 토큰 거절은 체험과 이프를 소모하지 않고 AI를 호출하지 않는다. SSE 경로도 스트림을 열기 전에 응답한다.

<br>

**3. 요청자 주소**

| 겹 | 요청 | 요청자 주소 |
| --- | --- | --- |
| 입구 | 모든 요청 | 연결 주소<br>공개 입구라 바깥에서 온 `X-Forwarded-For`를 믿지 않음 |
| 서버 | `X-Manyak-Bff-Secret`이 BFF 공유 비밀과 같고 `X-Manyak-Client-Ip`가 IP 형식 | `X-Manyak-Client-Ip` 값 |
| 서버 | `X-Manyak-Bff-Secret`이 BFF 공유 비밀과 같고 `X-Manyak-Client-Ip`가 없거나 IP 형식이 아님 | 없음<br>A1, A2, A3을 적용하지 않음 |
| 서버 | `X-Manyak-Bff-Secret`이 없거나 다름<br>BFF 공유 비밀 설정이 비어 있음 | 연결 주소<br>입구가 넘긴 `X-Forwarded-For`는 바로 앞 연결이 내부 대역일 때만 믿음 |

- 두 헤더의 계약은 공통 요청 헤더에 있다. ([ACCOUNT 4-2-1 공통 규칙과 헤더](../../spec/ACCOUNT/BACKEND/4-2-CONTRACT.md#4-2-1-공통-규칙과-헤더))
- BFF 공유 비밀은 상수 시간으로 비교한다. 공유 비밀 값은 로그, 오류 보고와 응답에 넣지 않는다.

<br>

**4. 초과 응답**

| 겹 | 상황 | 상태 | 본문 | 헤더 |
| --- | --- | --- | --- | --- |
| 입구 | E1 초과 | 429 | 입구 기본 텍스트 | `Retry-After` |
| 서버 | A1, A3 초과 | 429 | 공통 오류 형식, `code` `TOO_MANY_REQUESTS` | `Retry-After`. 창이 끝날 때까지 남은 초를 올림 |
| 서버 | A2 초과 | 402 | 체험 소진과 같은 `GUEST_TRIAL_LIMIT_EXCEEDED` | 없음 |
| 서버 | A4 초과 | 413 | 공통 오류 형식, `code` `PAYLOAD_TOO_LARGE` | 없음 |
| 서버 | 게스트 허용 경로의 무효 토큰 | 401 | 공통 오류 형식, `code` `UNAUTHORIZED` | 없음 |

- 클라이언트는 상태로 판정하고 본문 형식에 기대지 않는다. 입구의 429는 JSON이 아니다.
- 클라이언트는 `Retry-After`가 지나기 전에 같은 요청을 자동으로 다시 보내지 않는다.

<br>

**5. 단계, 기록과 알림**

| 항목 | 규칙 |
| --- | --- |
| 단계 | 서버 상한마다 끔, 관측, 막기 중 하나<br>관측은 초과를 판정하고 기록만 하며 요청은 그대로 처리<br>A2의 관측은 초과 기기에도 체험을 줌 |
| 도입 | 서버 상한은 관측으로 1주 운영하고 기록으로 숫자를 보정한 뒤 막기로 바꿈<br>입구 상한은 접근 기록으로 연결 주소별 게스트 AI 경로 요청량을 1주 확인하고 그 최댓값보다 크게 붙임 |
| 상한 저장소 장애 | 판정을 건너뛰고 요청을 처리<br>경고 로그 |
| 로그 | 초과 판정마다 경고 로그 한 줄<br>상한 ID, 단계, 경로, 요청자 주소의 해시<br>A2는 일반 체험 소진과 구분되는 상한 ID<br>주소 원문은 기록하지 않음. 해시는 기기 식별자 해시와 같은 방식 |
| 지표 | 상한 ID와 단계별 초과 판정 횟수 |
| 알림 | 막기 단계의 초과 판정이 5분 동안 100건 이상이면 운영 Slack 알림<br>기존 관측 서버 규칙 경로(Prometheus, Alertmanager, Slack)를 씀 ([2-1 메트릭과 운영 연동](2-OBSERVABILITY.md#2-1-메트릭과-운영-연동)) |
| 입구 기록 | 입구의 429는 입구 접근 기록에만 남음 |
| 응답 스트림 | 입구 상한은 응답을 버퍼링하지 않아 SSE 스트림을 그대로 넘김 |

<br>

**6. 롤백**

| 겹 | 방법 |
| --- | --- |
| 서버 | 상한별 단계를 끔으로 바꾸면 그 상한을 판정하지 않음<br>무효 토큰 거절을 끄면 게스트 허용 경로의 무효 토큰을 익명으로 처리<br>무효 토큰 거절을 끈 동안에는 입구 상한이 토큰이 붙은 요청을 거르지 않으므로 입구 상한과 함께 다시 켬 |
| 입구 | 상한은 게스트 AI 경로의 라우트에 붙는 별도 미들웨어로 둠<br>라우트에서 미들웨어 참조를 빼면 바로 원래대로 돌아가고 입구 파드를 다시 띄우지 않음 |

<br>

**7. 적용 순서**

| 순서 | 변경 | 조건 |
| --- | --- | --- |
| 1 | 서버: 게스트 허용 인증 수준, BFF 헤더 판정, A1~A4를 관측으로 | |
| 2 | 웹 BFF: 두 헤더 전송 | 클라이언트 담당 저장소의 변경이라 별도 승인 |
| 3 | 관측 1주와 숫자 보정 | |
| 4 | 서버 상한을 막기로 | 2가 운영에 반영된 뒤<br>반영 전에는 웹 게스트가 Vercel 출구 주소 단위로 묶여 A1, A2, A3에 함께 걸림 |
| 5 | 입구 E1 | 운영 설정 변경 |

<br>

**8. 수용한 한계**

| 한계 | 수용 이유 |
| --- | --- |
| 공유 비밀은 맞지만 브라우저 주소가 없는 BFF 요청은 A1, A2, A3을 받지 않음 | 웹 BFF가 주소를 보내기 전에 웹 게스트를 Vercel 출구 주소 단위로 묶지 않기 위함<br>이 요청도 기기별 체험 한도와 E1은 받음 |
| 웹 게스트는 입구에서 Vercel 출구 주소 단위로 E1을 함께 씀 | 입구는 BFF 요청을 구별하지 않음<br>E1을 A1의 6배로 두고 접근 기록의 최댓값보다 크게 붙임 |
| 같은 공용 주소 뒤의 게스트는 A1, A2를 함께 씀 | 막힌 게스트도 가입하면 회원으로 처리되어 상한을 받지 않음 |
| 주소를 계속 바꾸는 요청은 주소별 상한을 다시 받음 | 주소 하나의 하루 체험 원가를 묶어 우회 비용을 높임 |
| BFF 공유 비밀이 새면 요청자 주소를 꾸밀 수 있음 | 비밀은 서버와 웹 BFF의 배포 설정에만 두고 새면 교체 |
