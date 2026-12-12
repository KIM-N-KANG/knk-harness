# 2 백엔드 운영 관측

메트릭 측정값은 기존 문서의 Spring Boot 4.0.6과 Micrometer 1.16.5 실측 기록을 보존한다. 운영 전송 경로는 [배포 문서](../../operations/DEPLOYMENT.md#4-5-관측-수집-경로)의 manyak-terraform `oci/prod`(otel-agent, fluent-bit) 기준을 따른다. 선언 검토와 실제 수신 검증은 구분한다.

### 2-1 메트릭과 운영 연동

구조화 로그, Sentry, `ai_call_logs`는 개별 사건을 기록하고, 메트릭은 RED(Rate, Error, Duration)와 AI 호출 지연을 시계열로 집계한다. 운영 선언은 Micrometer의 OTLP 메트릭을 관측 서버의 OpenTelemetry Collector로 보내고 Prometheus에 저장한다. Grafana Cloud 직접 전송은 이전 구성이다.

**수집 경로**: `OtlpMeterRegistry`가 step 주기마다 같은 호스트의 otel-agent `/v1/metrics`로 보내고, otel-agent가 인증을 붙여 마냑 tailnet으로 관측 서버 Collector에 넘기며, Collector가 Prometheus에 넘긴다. 트레이스는 Collector에서 Data Prepper로 전달한 뒤 OpenSearch에 저장한다. 앱의 `/actuator/prometheus`를 운영 외부에 노출하지 않으며 actuator는 `health,info`만 공개한다. 로컬은 `prometheus`를 추가해 수신 형식 확인과 Compose의 Prometheus 수집에 사용한다. ([배포 구성](../../operations/DEPLOYMENT.md#4-5-관측-수집-경로))

```mermaid
flowchart LR
    S["서버와 AI 및 알림"] -->|OTLP 메트릭과 트레이스| A["호스트 수집기 otel-agent"]
    A -->|마냑 tailnet| C["관측 서버 Collector"]
    C -->|메트릭| M["Prometheus"]
    C -->|트레이스| D["Data Prepper"]
    D --> O["OpenSearch"]
    S -->|표준 출력| F["호스트 로그 라우터"]
    F -->|OTLP 로그| A
    C -->|로그| D
```

위 그림은 prod의 활성 토글 선언 기준이다. 각 앱의 실제 계측 항목은 해당 명세를 따른다.

**지표 카탈로그**

| 메트릭 | 태그 | 출처 | 용도 |
| --- | --- | --- | --- |
| `http.server.requests` | `uri`(경로 템플릿), `method`, `status`, `outcome` | Spring Boot 자동 | RED: 요청률, 5xx 오류율, p95 응답시간 |
| `manyak.ai.call.duration` | `feature`(enum 6종), `outcome`(`success`/`failure`) | `AiCallRecorder` | AI API 호출 지연, 실패율. `ai_call_logs.latency_ms`와 같은 구간을 재는 집계 뷰 |
| `manyak.story.creation.duration` | `outcome`(`success`/`failure`/`rejected`) | `SimpleStoryCreationService` | 간편 스토리 완성 처리시간(AI 호출 + 저장 포함) |
| JVM, 프로세스, DB 커넥션 풀 | 바인더별 기본 태그 | Micrometer 기본 바인더(자동 등록) | CPU, 힙, GC, 스레드, 커넥션 풀: 이름은 아래 표 |

기본 바인더 지표는 대시보드 패널 단위로 묶어 쓴다.

| 패널 | 메트릭 |
| --- | --- |
| CPU | `process.cpu.usage`, `system.cpu.usage`, `system.load.average.1m` |
| 힙 | `jvm.memory.used`, `jvm.memory.max`, `jvm.memory.committed`, `jvm.memory.usage.after.gc` |
| GC | `jvm.gc.pause`, `jvm.gc.overhead`, `jvm.gc.memory.allocated` |
| 스레드 | `jvm.threads.live`, `jvm.threads.states` |
| DB 커넥션 풀 | `hikaricp.connections.{active,idle,pending,max}` **또는** `jdbc.connections.{active,idle,max}` |

DB 커넥션 풀은 **둘 중 하나만 고른다.** `hikaricp.*`(Hikari 자체 tracker)와 `jdbc.*`(Boot pool metadata)가 함께 등록되어 같은 값을 두 이름으로 내보내므로, 두 계열로 패널을 만들면 중복이다. `jvm.gc.pause`는 GC가 실제로 발생한 뒤에야 나타나므로 기동 직후 패널이 비어 보이는 것이 정상이다.

위 이름은 바인더 실측 기준이며, 전체 앱 컨텍스트에서 최종 등록까지 확인한 것은 아니다. 로컬 기동 후 `/actuator/prometheus`로 확인한다(서버 레포 `http/common/metrics-prometheus.http`).

**카디널리티 규칙**: 메트릭 태그에는 **고유값을 넣지 않는다**. `user_id`, `story_id`, `chat_id`, `request_id`, `device_id_hash`는 금지이며, 개별 추적은 구조화 로그와 `ai_call_logs`의 몫이다. 태그는 유한 enum으로만 둔다(`feature` 6종 × `outcome` 2종 = 최대 12개 태그 조합, 실제 기록하는 조합만 생성). `uri`는 Spring이 경로 변수를 템플릿(`/api/v1/stories/{storyId}`)으로 치환해 적재하므로 안전하다.

**히스토그램 비용**: 서버 측에서 p95를 계산하려면 percentile histogram이 필요하며, 태그 조합마다 `le` 버킷 수만큼 시계열이 늘어난다. Micrometer 1.16.5의 기본 1ms~30s 구간에서 69개 버킷을 측정했다. 아래 구간은 당시 엔드포인트 39개와 상태 코드 3~5종으로 약 8천~1만 3천 시계열을 예상해 범위를 줄인 기록이다. 당시 Grafana Cloud 무료 티어의 1만 active series를 비용 기준으로 삼았으며, 이 값은 현재 관측 서버 Prometheus의 한도 기준이 아니다.

| 메트릭 | 구간 | 버킷 수(실측) | 근거 |
| --- | --- | ---: | --- |
| (기본값 참고) | 1ms\~30s | 69 | Micrometer `AbstractTimerBuilder` 기본 |
| `http.server.requests` | 10ms\~10s | 47 | 일반 HTTP 응답 구간 |
| `manyak.ai.call.duration` | 100ms\~240s | 54 | AI 타임아웃 최대 180초(compile)보다 **위**여야 타임아웃 직전 분포가 보인다 |
| `manyak.story.creation.duration` | 100ms\~240s | 54 | 위와 같음(스토리 완성 = compile 호출 포함) |

버킷 수는 **scrape 프레임 기준**이다: `registry.scrape`가 실제로 뱉는 `_bucket` 라인 수(min/max clamp 경계와 `+Inf` 포함)이다. Prometheus에 최종 적재된 시계열 수는 별도 확인한다. `PercentileHistogramBuckets.buckets`의 순수 버킷 집합을 직접 세면 프레임 차이로 일관되게 3 적게 나온다(66, 44, 51). 100ms\~240s의 54는 100ms\~120s(49)에 상한 확대분 +5를 더한 값이고, 증가분 +5는 두 프레임에서 동일하다.

상한은 **타임아웃보다 높게** 둔다. 같거나 낮으면 느린 정상 호출이 `+Inf` 구간에 합쳐져 타임아웃 직전의 p95, p99를 구분할 수 없다.

`http.server.requests`의 10초 상한은 **의도적으로 AI 대기 엔드포인트를 덮지 않는다.** 그 경로의 지연은 전용 `manyak.*` 타이머가 담당하고, HTTP 히스토그램 상한을 올리면 버킷이 엔드포인트 수만큼 곱해져 비용이 크다. 대신 AI 엔드포인트의 HTTP p95는 10초에서 상한값으로 집계된다는 점을 알고 받아들인다.

**환경 구분**: `service.name`과 환경별 수집 경로로 구분한다. 서버 기본 서비스명은 `manyak-server`, 로컬 예시는 `OTEL_SERVICE_NAME=manyak-server-local`이다. 현재 Collector는 `service.name`을 `job`, `service.instance.id`를 `instance`로 변환하는 exporter 기본 동작을 사용하며 모든 리소스 속성을 라벨로 승격하지 않는다. 이전 Grafana Cloud의 `service_name` 필터를 Prometheus 쿼리에 그대로 복사하지 않는다. 실제 수신 라벨과 데이터 소스를 확인해 조회한다.

**조회 시 이름과 단위**: 같은 Timer도 전송 경로에 따라 이름과 단위가 달라질 수 있다. 기존 실측에서는 로컬 Prometheus에 `manyak_story_creation_duration_seconds_*`, Grafana Cloud에는 `manyak_story_creation_duration_milliseconds_*`로 나타났다. 이 결과를 현재 Prometheus 수신 형식으로 간주하지 않는다. 대시보드와 알림 쿼리는 실제 Prometheus에 수신된 이름과 단위를 확인한 뒤 작성한다.

**전송 주기**: 서버 기본값은 60초, 로컬 프로파일은 10초다. 주기가 짧을수록 데이터 포인트 수와 수집 비용이 늘어나므로 필요한 관측 해상도와 함께 판단한다.

**OTLP는 기본으로 끈다.** `MANYAK_OTLP_METRICS_ENABLED`의 앱 기본값은 `false`다. 운영 `oci/prod/services/<서비스>.env`가 `http://otel-agent:4318/v1/metrics`와 `cumulative` 집계 방식, 활성 토글을 주입하고, 관측 서버 인증은 otel-agent가 붙인다. 앱은 인증 헤더를 갖지 않는다. 메트릭 전송 실패는 사용자 요청과 분리한다. ([6 관측 구현](../../reference/ANALYTICS.md#6-관측-구현))

**미주입과 빈 값은 다르다.** Spring Boot 4.0.6의 `PropertiesConfigAdapter.obtain`은 null만 검사한다. URL이 빈 문자열이면 기본값을 찾지 않고 빈 값 그대로 micrometer에 전달한다.

| URL 속성 상태 | 결과 |
| --- | --- |
| 미주입(null) | `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` → `OTEL_EXPORTER_OTLP_ENDPOINT` → `http://localhost:4318/v1/metrics` 순으로 찾아 전송 |
| 빈 문자열(`""`) | 빈 URL로 push 시도. localhost로 보내는 요청이 아니라 매 step 전송 오류 |

URL 설정을 빈 문자열로 두면 이 경로를 타므로 endpoint는 유효한 값으로 주입한다. 수집을 끄려면 활성 토글을 `false`로 둔다. URL 미주입만으로 전송이 비활성화되지는 않는다.

`OtlpConfig`는 `System.getenv`에서 표준 `OTEL_*` 변수를 직접 읽는다. Spring `Environment`와 프로파일을 거치지 않으므로 운영에서는 충돌을 피하려고 Spring 전용 변수명을 쓴다([3-5 관측과 분석](3-CONFIGURATION.md#3-5-관측과-분석)).

**측정 범위 주의**: `manyak.story.creation.duration`은 실제 생성 콜백만 감싼다. AI 호출 없이 저장된 결과를 돌려주는 **조회 경로 두 가지는 의도적으로 제외**한다: ① 멱등 재요청(`recordOrRun`의 COMPLETED replay: [간편 제작 계약](../../spec/STORY/BACKEND/4-2-CONTRACT.md#4-2-11-간편-제작-스토리라인-생성))은 콜백 자체가 실행되지 않아 자연히 빠지고, ② 회수 재실행 재구성은 콜백은 타지만 AI, 저장이 없어 `aiCallLogId`가 `null`인 것으로 판별해 제외한다. 포함하면 아주 짧은 시간이 섞여 p95가 실제 생성 비용보다 낙관적으로 왜곡된다.

**실패는 다시 둘로 나눈다**. `outcome`이 3값인 이유이다.

| 값 | 의미 | 걸리는 시간 |
| --- | --- | --- |
| `success` | 생성, 저장까지 끝난 호출 | 수 초\~180초 |
| `failure` | 생성을 시도하다 깨진 호출: AI compile 실패(502, 타임아웃), 응답 검증 실패, 저장 경합 | 수 초\~180초 |
| `rejected` | 생성 시도 **이전에** 거부된 4xx: 세션 없음(404), 소유권(403), 이미 생성됨(409), 태그 오류(400), 이프 부족과 게스트 한도(402) | 밀리초(DB 조회 몇 번) |

**판별 기준은 HTTP 상태가 아니라 compile 시작 여부이다.** compile을 마친 뒤에도 4xx가 날 수 있기 때문이다: 같은 세션에 `requestId`가 다른 완성 요청 둘이 겹치면 둘 다 잠금 없는 초기 검사를 통과해 compile을 호출하고, 진 쪽이 잠금을 잡은 뒤 409(세션 소실 시 404)를 던진다. 이건 AI 호출을 이미 마친 **실제 생성 실패**이므로 `failure`이다. 따라서 compile 진입 여부를 먼저 보고, 진입했으면 상태 코드와 무관하게 `failure`, 진입 전 4xx만 `rejected`, 그 외(5xx, 비 HTTP 예외)는 `failure`이다.

4xx를 `failure`에서 떼는 이유는 두 갈래를 한 히스토그램에 섞으면 **거부 비중에 따라 실패 p95가 요동치기** 때문이다. 거부가 늘수록 밀리초 표본이 늘어 p95가 오히려 **낮아지므로**, AI가 실제로 느려지는데 지표는 개선된 것처럼 보이는 역전이 생긴다. 실패 건수 알림도 404 급증만으로 오발화한다. **알림과 p95는 `outcome="failure"`만 봐야 한다.** 태그 값이 2에서 3으로 늘어도 유한 enum이라 카디널리티는 안전하다(위 카디널리티 규칙).

**알림**: [CHAT 알림](../../spec/CHAT/BACKEND/5-4-OBSERVABILITY.md#5-4-9-알림)의 환불 실패와 AI 실패 급증 임계값을 보존한다. 이전 Grafana 규칙은 2026-10-24부터 일시 정지 상태이고 Grafana는 쓰지 않는다. 관측 서버 Prometheus 규칙(AI 실패 급증, 턴 환불 실패, 서버 지표 누락, 대화 요약 꺼짐)이 Alertmanager를 거쳐 Slack으로 알린다. 새 지연과 실패율 임계값은 운영 기준선으로 정하고, 서버 중단 시 No Data 처리도 함께 정의한다.

**현재 구현하지 않은 범위.** AI는 전달받은 식별자를 Langfuse 관측에 연결한다. 선택지 상호작용 API의 저장은 구현돼 있지만, 사용자 반응을 생성 버전에 연결해 score로 발행하는 전체 경로(outbox와 score 전송 포함)는 구현되지 않았다. 계약은 [6 관측 구현](../../reference/ANALYTICS.md#6-관측-구현)에 있다.

운영 readiness는 Redis를 검사하지 않는다(`management.health.redis.enabled=false`). 재활성 시점은 정하지 않았다.

<br>

### 2-2 운영 Slack 알림

가입, 탈퇴, 결제, 환불, 피드백, 신고, 검수 보류와 운영 호스트의 배포, 백업 알림은 #manyak-bot 한 채널로 보낸다. 도메인별 보내는 시점과 값은 각 도메인의 관측 문서가 정한다. ([ACCOUNT 5-4-7](../../spec/ACCOUNT/BACKEND/5-4-OBSERVABILITY.md#5-4-7-알림), [PAYMENT 5-4-7](../../spec/PAYMENT/BACKEND/5-4-OBSERVABILITY.md#5-4-7-알림), [CHAT 5-4-9](../../spec/CHAT/BACKEND/5-4-OBSERVABILITY.md#5-4-9-알림), [STORY 5-4-9](../../spec/STORY/BACKEND/5-4-OBSERVABILITY.md#5-4-9-알림), [MODERATION 5-4-7](../../spec/MODERATION/BACKEND/5-4-OBSERVABILITY.md#5-4-7-알림))

**1. 형식**

| 항목 | 규칙 |
|---|---|
| 모양 | 굵은 제목 한 줄과 그 아래 메타 한 줄. 메타가 없는 알림(배포 완료 등)은 제목 한 줄<br>본문이 있는 알림(피드백)은 메타 줄 아래에 본문 인용 블록 |
| 제목 줄 | `*{이모지} {사건} {핵심 값}*`. 핵심 값은 도메인이 정함(상품과 금액, 신고 사유와 대상 등)<br>멘션 대상이면 굵은 제목 뒤에 멘션 |
| 메타 줄 | 값 사이는 `, `. 순서는 닉네임, 플랫폼, 국가, 언어, 버전. 도메인이 정한 값(시도 횟수 등)은 앞에 둠<br>관리자 링크를 두는 알림은 끝에 링크<br>요청이 없는 사건은 원인 요청 때 저장한 값을 씀(아래 4) |
| 본문 | 피드백 본문만. 줄마다 `> `를 붙여 줄바꿈을 유지하고 자르지 않음 |
| 값이 없음 | 그 값을 뺌(`-`로 채우지 않음). 메타 값이 하나도 없으면 메타 줄을 뺌 |
| 넣지 않는 것 | 구분자 `\|`, 확인 명령, 신고 상세, 오류 로그, 이메일, 이름, 공개 식별자 전체, IP 주소 |
| 회원 | 닉네임 앞 12자(UTF-16 코드 유닛 기준). 탈퇴로 익명화된 닉네임도 그대로 |
| 관리자 링크 | 관리자 화면에서 처리해야 하는 알림(신고, 검수 보류)만 Slack 링크 문법 `<주소\|관리자에서 보기>`<br>주소는 관리자 웹 기준 주소와 도메인이 정한 화면 경로<br>가입, 탈퇴, 결제, 환불, 환불 번복, 피드백에는 두지 않음 |
| 멘션 | 손이 가야 하는 알림(신고, 검수 보류, 운영 호스트의 배포 실패, 수동 복구, 백업 실패, 호스트 점검)만 담당자 개인을 `<@{Slack 사용자 ID}>`로 멘션<br>담당자 ID는 설정값(쉼표 구분, 여러 명이면 모두). 비어 있으면 멘션 없이 보냄<br>`@channel`, `@here`와 Slack 사용자 그룹은 쓰지 않음 |
| 이스케이프 | 사용자 입력에서 온 값은 Slack 특수 문자 `&`, `<`, `>`를 바꿔 넣음 |

**2. 전송**

| 항목 | 규칙 |
|---|---|
| 시점 | 원인 트랜잭션 커밋 뒤 비동기 |
| 실패 | WARN 로그와 Sentry 경고만. 재시도하지 않고 원래 처리(가입, 탈퇴, 적립, 회수, 접수)에 영향 없음 |
| 시간 한도 | 연결 2초, 읽기 3초 |
| 중복 | 사건 하나에 한 번. 멱등 재요청과 같은 사건의 재전송에는 보내지 않음 |
| 웹훅 | 알림마다 설정 키. 비어 있으면 보내지 않음 ([3-4 알림](3-CONFIGURATION.md#3-4-알림)) |

**3. 플랫폼, 국가, 언어**

| 값 | 출처와 표시 |
|---|---|
| 플랫폼 | 요청 플랫폼 판정([ACCOUNT 결정 22](../../spec/ACCOUNT/BACKEND/DECISIONS.md#8-관측))을 `iOS`, `Android`, `Web`으로 표시. 판정하지 못하면 뺌 |
| 버전 | `X-Manyak-App-Version`. 앱은 마케팅 버전, 웹은 웹 BFF가 싣는 웹 릴리스 버전. 1~50자가 아니거나 없으면 뺌 |
| 요청 국가(웹) | 플랫폼이 `web`이면 `x-vercel-ip-country` 헤더. Vercel이 붙이고 웹 BFF가 서버로 넘김 |
| 요청 국가(앱) | 플랫폼이 `ios`, `android`이면 클라이언트 주소(`remoteAddr`)를 서버 안의 국가 DB로 조회<br>클라이언트 주소는 Tomcat `RemoteIpValve`(`server.forward-headers-strategy: native`)가 공개 입구(traefik)의 `X-Forwarded-For`로 정함. 바로 앞 연결이 내부 대역일 때만 그 헤더를 믿고, 오른쪽부터 내부 대역을 건너뛴 첫 주소를 씀 |
| 결제 국가 | App Store는 거래의 `storefront`(3글자)를 2글자로, Google Play는 구매 조회의 `regionCode`. 스토어 값이 없으면(그로블 포함) 주문에 저장한 요청 국가 |
| 국가 형식 | 두 글자 대문자 코드만. 아니거나 찾지 못하면 뺌 |
| 언어 | `Accept-Language` 첫 항목의 언어 부분을 소문자로(`ko-KR`은 `ko`). 없거나 형식이 아니면 뺌 |
| IP 주소 | 국가 조회에만 쓰고 저장, 로그, 알림에 남기지 않음 |

**4. 요청 값 저장**

요청 없이 생기는 사건(웹훅과 스토어 알림의 적립과 회수, 비동기 검수 보류)은 원인 요청 때 저장한 값으로 메타 줄을 채운다.

| 저장 위치 | 저장 시점 | 쓰는 알림 |
|---|---|---|
| 주문(`credit_orders`) | 그로블 주문 생성, Google Play와 App Store 구매 적립 요청 | 결제(웹훅과 알림 경로), 환불, 환불 번복 |
| 제출본(`story_submissions`) | 제출 접수 요청 | 검수 보류 |

- 저장하는 값은 플랫폼, 국가 코드, 언어 코드, 버전 네 가지다. IP 주소는 저장하지 않는다.
- 요청 없이 만들어진 주문(구매 알림이 먼저 만든 주문, 주문 전 환불)은 네 값이 비어 있어 메타 줄에서 빠진다.

**5. 국가 DB**

| 항목 | 기준 |
|---|---|
| DB | DB-IP의 IP to Country Lite(mmdb 형식), CC BY 4.0 |
| 읽기 | 서버 안에서 파일로 조회. 외부 호출 없음 |
| 갱신 | 서버 이미지 빌드 때 그 달 파일을 받아 넣음. 받지 못해도 빌드는 계속하고 요청 국가만 뺌 |
| 출처 표기 | manyak-server 저장소의 제3자 고지 문서와 이미지 안 DB 옆 라이선스 파일에 `IP Geolocation by DB-IP`와 라이선스 링크 |

배포 알림(`update.sh`)과 백업, 호스트 점검 알림(`backup.sh`)은 manyak-terraform `oci/prod/scripts`가 같은 형식으로 보낸다. 요청이 없어 메타 줄이 없고, 담당자 ID는 manyak-terraform `oci/prod/host.conf`의 설정값이다.

| 알림 | 문구 |
|---|---|
| 배포 완료 | `*🚀 배포 완료 {서비스} {버전} ({커밋 7자})*` |
| 배포 실패 | `*⚠️ 배포 실패 {서비스} {버전} ({커밋 7자})* 이전 버전 유지 {멘션}` |
| 백업 실패 | `*⚠️ 백업 실패 {실패한 대상}* {멘션}`. 대상은 `Postgres`, `k3s 저장소`, `준비 단계` 등을 쉼표로 |
| 호스트 점검 | `*⚠️ {점검 항목}* {멘션}`, 필요하면 아래 한 줄에 값(남은 일수, 사이트 등) |

같은 채널에 서버와 웹 배포가 함께 오므로 배포 알림에는 서비스 이름을 둔다.
