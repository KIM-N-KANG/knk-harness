# 분석과 관측 기준

이 문서는 **마냑 서비스에서 사용자가 스토리를 만들고 채팅을 이어가는 흐름**을 측정하기 위한 분석 스펙이다. 이벤트, 지표, 관측 구현, 검수 기준을 한 파일에서 관리한다.

<br>

### 1 목적과 범위

마냑 MVP 분석의 목적은 사용자가 다음 흐름을 자연스럽게 완료하는지 확인하는 것이다.

1. 제작 탭의 내 스토리 목록에서 스토리 제작을 시작한다.
2. 키워드 선택, 스토리라인 선택, 추가 정보 입력을 거쳐 스토리를 완성한다.
3. 완성한 스토리의 상세 화면에서 채팅을 시작한다.
4. 채팅에서 첫 메시지를 보내고 여러 턴 동안 이야기를 이어간다.
5. 불편하거나 아쉬운 점을 피드백으로 남긴다.

| 핵심 질문                          | 확인 지표                         |
| ---------------------------------- | --------------------------------- |
| 사용자가 스토리 제작을 시작하는가? | 제작 시작률                       |
| 제작 중 어디서 막히는가?           | 제작 단계별 이탈율, 생성 실패율   |
| 스토리 생성이 채팅으로 이어지는가? | 스토리 상세에서 채팅 시작 전환율  |
| 채팅이 실제 몰입으로 이어지는가?   | 첫 메시지 전송률, N턴 이상 도달률 |
| 개선 포인트를 수집하고 있는가?     | 피드백 제출률                     |

MVP 분석은 스토리 제작과 채팅 활성화에 필요한 최소 신호를 우선 수집한다. 모든 화면 조작을 계측하지 않고, 퍼널과 운영 장애 분석에 필요한 행동과 처리 결과만 수집한다.

| 포함 범위             | 설명                                            | 원본 섹션              |
| --------------------- | ----------------------------------------------- | ---------------------- |
| 사용자 행동 이벤트    | 화면 진입, CTA 클릭, 선택, 제출, 완료           | `4. 이벤트 카탈로그` |
| 서버 처리 결과 이벤트 | 스토리 생성, AI 응답, 피드백 제출의 성공과 실패 | `4. 이벤트 카탈로그` |
| 핵심 퍼널과 지표      | 제작 퍼널, 채팅 활성화 퍼널, 전체 활성화 퍼널   | `5. 퍼널과 지표`     |
| 운영 관측             | 웹, 서버, AI Sentry, Android와 iOS Crashlytics, 관측 서버 로그와 지표, `ai_call_logs`, 실패 코드 | `6. 관측 구현` |
| 릴리스 검수           | P0 이벤트, 식별자, 원문 미수집, 로그 연결 확인  | `8. 검수 체크리스트` |

| 제외 범위              | 처리 기준                                                                                                                                           |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 사용자 입력 원문 분석  | MVP 분석 이벤트와 로그에 원문을 넣지 않는다.                                                                                                      |
| 대시보드 화면 요구사항 | 실제 Amplitude 또는 관측 서버 대시보드가 정해질 때 별도 문서로 추가한다.                                                                         |
| 미구현 계측 | 인증 기능의 구현 여부와 분석 이벤트의 구현 여부를 구분한다. 로그인 처리와 이관 서버 이벤트 중 계획 항목은 이벤트 카탈로그에서 따로 표시한다. |
| 실험 분석              | A/B 테스트 도입 후 `experiment_key`, `variant`를 추가한다.                                                                                        |

<br>

### 2 식별자 정책

웹은 게스트의 공개 열람과 채팅방 생성, 회원 이용을, iOS는 게스트의 공개 열람과 회원 이용을 지원하고 Android는 로그인 후 이용한다. 익명 기기 단위는 `device_id`, 로그인한 회원은 `user_id`로 구분한다. 로그인과 로그아웃 때의 식별자 연결은 아래 플랫폼별 규칙을 따른다.

**식별자의 논리적 의미, 타입, 금지 데이터, 서버 상관관계는 플랫폼 공통 계약**이고, 그 값을 어떤 SDK로 생성, 보관, 복원하는지는 플랫폼 매핑이다. 웹은 Amplitude Browser SDK가 채우는 값에 매핑하고, **Android는 앱이 첫 실행 시 생성한 UUID를 `device_id`로 쓰며 API 헤더와 분석 SDK가 같은 값을 공유한다**(로그아웃 시 재발급, [4-1-2 식별 정보](../spec/ACCOUNT/CLIENT/ANDROID/4-1-CONTRACT.md#4-1-2-식별-정보)). Android도 **동일한 논리적 `device_id`(익명 사용자 단위, string), `session_id`(방문 흐름, number), `user_id`(로그인 사용자, string) 의미와 API 헤더 계약(§6-2)을 충족해야 한다.** 게스트 체험 한도, 자동 이관은 앱에 게스트가 없어 비적용이다([2-2-1 진입과 동의](../spec/ACCOUNT/CLIENT/ANDROID/2-2-REQUIREMENTS.md#2-2-1-진입과-동의)). **iOS도 앱이 생성하고 영속화한 UUID를 `device_id`로 쓰며 API 헤더와 분석 SDK가 같은 값을 공유하고 로그아웃 때 교체한다.** 같은 논리적 식별자 의미와 API 헤더 계약을 충족하며 게스트 체험 한도와 자동 이관은 비적용이다([3-5 관측](../platform/CLIENT/IOS/3-EXECUTION.md#3-5-관측)).

| 식별자           | 분석 이벤트 타입 | 생성, 관리                                      | 사용처                            |
| ---------------- | ---------------- | ---------------------------------------------- | --------------------------------- |
| `device_id`      | string           | 논리 식별자, 웹: Amplitude Browser SDK 자동 수집 / Android: 앱이 생성한 UUID / iOS: 앱이 생성한 UUID | 익명 사용자 단위 분석             |
| `session_id`     | number           | 논리 식별자, 웹, Android, iOS 모두 Amplitude SDK 자동 수집 | 한 번의 방문 흐름                 |
| `request_id`     | string           | **백엔드 생성**(수신 헤더가 없으면 생성, 응답 헤더로 항상 echo, 클라이언트 앱은 생성, 주입하지 않음, §6-2) | 서버 로그, Sentry, AI 호출, Android와 iOS API non-fatal 연결 |
| `device_id_hash` | string           | 백엔드가 `device_id`를 해시                    | 서버 로그, Sentry, `ai_call_logs` |
| `creation_id`(= `analytics_creation_id`) | string | 간편 제작 진행(세션) 식별자 `simpleCreationId`(원본 `story_creation_sessions.id`, Long)를 문자열로 변환 | 스토리 제작 시도 연결. **AI 트레이스의 `trace_creation_id`와 다른 값**(아래 주의) |
| `story_id`       | string           | 스토리 완성 후 서버 발급                       | 스토리 관련 이벤트                |
| `chat_id`        | string           | 채팅 생성 후 서버 발급                         | 채팅 관련 이벤트                  |
| `ai_call_log_id` | string           | AI 호출 기록 생성 시 발급                      | 서버 로그와 `ai_call_logs` 연결   |

분석 이벤트의 `story_id`는 공개 UUID의 문자열이다. 저장 계층의 식별자 타입까지 같다고 가정하지 않는다. `ai_call_logs.story_id`는 스토리 내부 ID이므로 공개 ID와 직접 조인하지 않는다. ([CHAT AI 호출 기록](../spec/CHAT/BACKEND/5-4-OBSERVABILITY.md#5-4-4-ai-호출-기록))

| 키            | 분석 단위        | 사용                                |
| ------------- | ---------------- | ----------------------------------- |
| `device_id`   | 익명 사용자      | 전체 활성화 퍼널과 장기 행동        |
| `session_id`  | 방문 세션        | 같은 방문 안의 순차 행동            |
| `creation_id`(= `analytics_creation_id`) | 스토리 생성 시도 | 제작 퍼널의 생성 성공 이후 구간(잔여 간극은 §8-7 A1~A3) |
| `chat_id`     | 채팅 세션        | 채팅 활성화와 대화 깊이             |
| `request_id`  | API 요청         | 서버 로그, Sentry, AI 호출과 Android와 iOS API non-fatal 상관관계 |

`request_id`는 제품 분석 프로퍼티가 아니라 요청 진단 상관 키이다. 서버 로그, Sentry, AI 호출을 잇고, Android와 iOS는 응답 헤더 값을 예상하지 못한 API non-fatal의 event-local Crashlytics key로만 사용할 수 있다. 프론트엔드 `client_*`와 백엔드 `server_*` 이벤트를 분석에서 직접 연결하는 용도로는 아직 쓰지 않으며, 현재 제품 퍼널 연결은 `analytics_creation_id`와 `chat_id`를 사용한다(`analytics_creation_id` 경로의 잔여 간극은 §8-7 A1~A3).

> **두 종류의 `creation_id`를 구분한다.** 제품 분석 이벤트의 `creation_id`는 **`analytics_creation_id`**(진행 세션 식별자 `simpleCreationId`의 문자열 표기)이고, AI 트레이스, `ai_call_logs`, `X-Manyak-Creation-Id`의 `creation_id`는 **`trace_creation_id`**(스토리라인 생성 요청의 클라이언트 생성 UUID `story_creation_requests.request_id`)이다. 값도 타입도 다르며(정의: [`0-glossary.md §0-3-2`](GLOSSARY.md)) **두 값을 직접 조인하면 안 된다.** 제품 퍼널, 지표는 `analytics_creation_id`만, AI 호출, Langfuse 트레이스 연결은 `trace_creation_id`만 쓴다. **Android와 iOS도 같은 규칙을 따른다.** `client_*`, `server_*` 분석 이벤트에는 `analytics_creation_id`를, AI 호출 상관 헤더에는 `trace_creation_id`를 싣는다(§6-3, §6-8).

스토리 생성 요청은 `analytics_creation_id`가 발급되기 전에도 발생할 수 있다. `client_storyCreate_storyGeneration_requested`는 `device_id`와 `session_id` 순차 기준으로 집계한다. 백엔드는 스토리라인 생성 처리를 시작할 때 가능한 한 먼저 `analytics_creation_id`를 발급한다. 이후 `server_*` 이벤트의 `analytics_creation_id` 적재는 **목표 계약과 현재 구현이 다르다.** 목표 계약은 성공, 실패 모두 `string` 필수이지만, **현재 구현은 성공 이벤트만 값을 싣고(타입은 `string`이 아닌 `simpleCreationId` Long) 실패 이벤트는 AI 호출 실패, 세션 저장 실패처럼 발급 전 단계에서 끝나면 값 없이 발행될 수 있다**(§8-7 A1, A3). `creation_id` 발급 전의 malformed request는 분석 이벤트가 아니라 운영 로그로만 추적한다.

`구현`, 로그인 도입에 따른 식별자 정책은 다음과 같다.

- 로그인 성공 시 Amplitude `setUserId`에 사용자 `public_id`를 설정하고 `device_id`는 유지한다. 같은 기기의 과거 익명 행동은 `device_id`로 연결되므로 별도 `alias`는 사용하지 않는다. Android와 iOS Crashlytics에도 `public_id`를 user ID로 설정하되 `device_id`는 넣지 않는다.
- **웹 로그아웃**은 `setUserId(null)` 뒤 Amplitude `reset()`으로 SDK가 `device_id`를 새로 발급한다.
- **Android 로그아웃**은 Amplitude를 식별자 정본으로 쓰지 않는다. 새 이벤트 발행을 막은 상태에서 `setUserId(null)` → 앱 UUID 재발급, 영속화 → `setDeviceId(새 UUID)` → Crashlytics `setUserId("")` 순서로 분리한다([4-4-3 중앙 로그아웃과 복구](../spec/ACCOUNT/CLIENT/ANDROID/4-4-EXECUTION.md#4-4-3-중앙-로그아웃과-복구)). SDK `reset()`이 어떤 값을 만들었는지에 의존하지 않는다.
- **iOS 로그아웃**도 Amplitude를 식별자 기준으로 쓰지 않는다. 새 이벤트 발행을 막은 상태에서 Amplitude와 Crashlytics 사용자 ID 해제 → 앱 UUID 교체, 영속화 → 새 UUID를 Amplitude 기기 ID로 주입 순서로 분리하며 SDK 초기화가 만든 값에 의존하지 않는다. 순서와 세션 종료 절차 안의 위치는 ACCOUNT iOS가 정한다([4-4-3 중앙 로그아웃과 복구](../spec/ACCOUNT/CLIENT/IOS/4-4-EXECUTION.md#4-4-3-중앙-로그아웃과-복구)).
- Amplitude는 한 번 연결된 `user_id`↔`device_id`를 이후 익명 이벤트까지 병합할 수 있으므로, 공용 기기에서 다음 사용자의 행동이 이전 회원에게 귀속되지 않게 로그아웃 때 둘을 함께 끊는다(ACCOUNT-US-012 계정 보호). 개인 기기의 과거 익명 연속성보다 계정 보호를 우선한다.
- 공통 프로퍼티에 `is_logged_in`(boolean), `user_id`(public_id 문자열)를 로그인 시점부터 추가한다(§3-2). 서버 분석 이벤트의 사용자 식별도 `user_id`를 사용한다. 서버 구조화 로그의 `user_id` 필드 추가는 [채팅 관측](../spec/CHAT/BACKEND/5-4-OBSERVABILITY.md)이 소유한다.

**유입 귀속 사용자 속성.** 웹과 Android는 첫 유입 경로를 같은 Amplitude 사용자 속성 이름으로 남겨 웹 가입과 앱 가입을 같은 기준으로 비교한다. 값은 처음 한 번만 쓰고(`setOnce`) 이후 유입으로 덮어쓰지 않는다.

| 속성 | 웹 | Android | iOS |
| --- | --- | --- | --- |
| `initial_utm_source`<br>`initial_utm_medium`<br>`initial_utm_campaign`<br>`initial_utm_content` | 첫 방문 URL의 UTM<br>Amplitude Browser SDK가 자동 수집 | Play Install Referrer의 같은 이름 UTM<br>앱이 설치당 한 번 보냄 | 보내지 않음. 설치 귀속 없음 |

- Android는 값이 있는 키만 보낸다. Play 밖에서 설치해 referrer를 조회할 수 없으면 보내지 않는다.
- 자연 설치는 `utm_source=google-play`, `utm_medium=organic`이다. 웹 배너를 거친 설치는 `utm_source=manyak_web`이며 `utm_medium`으로 배너(`app_banner`)와 공유 링크(`share_link`)를 나눈다(§4-2-18).
- Meta 앱 광고 설치는 `utm_source`(`apps.facebook.com`, `apps.instagram.com`)로 구분한다. `utm_content`는 Meta가 암호화한 광고 정보라 복호화 없이는 광고 단위로 나누지 않는다.
- Play는 광고를 누르고 설치한 경우에만 광고 경로를 넘긴다. 광고를 보기만 하고 나중에 설치하면 자연 설치로 남는다.
- referrer는 설치 후 90일 동안 조회된다. 이 기능 이전 버전으로 설치한 사용자도 그 안에 업데이트하고 실행하면 속성이 붙지만, 그 전에 기록된 이벤트에는 붙지 않으므로 사용자 단위로 집계한다.
- iOS 가입은 이 속성이 없어 웹, Android 가입과 같은 기준으로 유입 경로를 비교하지 않는다. ([I-010](../platform/CLIENT/IOS/DECISIONS.md#i-010))

<br>

### 3 이벤트 네이밍과 공통 프로퍼티

<br>

### 3-1 이벤트 원칙

이벤트명은 아래 네이밍 기준을 따른다.

```text
{platform}_{screenName}(_{objectName})?_{actionType}(_{eventType})?
```

| 원칙                                    | 설명                                                                 | 예시                                     |
| --------------------------------------- | -------------------------------------------------------------------- | ---------------------------------------- |
| 이벤트명에 데이터 값을 넣지 않는다.   | ID, 선택값, 단계 번호, 리스트 위치, 에러 코드는 프로퍼티로 보낸다. | `story_id`, `step_number`, `position`    |
| 단계 번호는 screenName에 넣지 않는다. | 단계는 `step_number`, `step_name` 프로퍼티로 보낸다.               | `client_storyCreate_step_viewed`         |
| 버튼은 문구보다 역할로 쓴다.          | 버튼 문구가 바뀌어도 이벤트명이 바뀌지 않게 한다.                  | `nextButton`, `chatStartButton`          |
| 서버 처리 대상은 기능 단위로 쓴다.    | 서버 결과는 `processed`와 `eventType`으로 구분한다.                | `server_chat_aiMessage_processed_failed` |
| `canceled`는 실제 취소 행동에만 쓴다. | 단순 닫기나 나가기 클릭에는 `clicked`를 쓴다.                      | `client_storyCreate_exitButton_clicked`  |

`actionType`은 아래 값만 사용한다.

| 그룹        | 값          | 설명                                              |
| ----------- | ----------- | ------------------------------------------------- |
| 사용자 행동 | `viewed`    | 화면 또는 단계에 진입했을 때                      |
| 사용자 행동 | `clicked`   | 클릭 가능한 요소를 눌렀을 때                      |
| 사용자 행동 | `selected`  | 선택지를 선택했을 때                              |
| 사용자 행동 | `focused`   | 입력 영역에 포커스가 들어왔을 때                  |
| 사용자 행동 | `submitted` | 폼이나 입력값을 제출했을 때                       |
| 사용자 행동 | `requested` | 클라이언트가 서버에 생성 또는 처리를 요청했을 때  |
| 사용자 행동 | `completed` | 주요 flow를 끝까지 완료했을 때                    |
| 상태 노출   | `shown`     | 모달, 토스트, 에러, 로딩, 빈 상태가 표시되었을 때 |
| 상태 노출   | `impressed` | item 또는 section이 유효하게 노출되었을 때        |
| 서버 처리   | `processed` | 서버가 생성, 저장, 처리를 수행했을 때             |

`eventType`은 `succeeded`, `failed`, `blocked`, `canceled`만 사용한다. 단순 클릭, 노출, 포커스, 화면 진입에는 결과 상태를 붙이지 않는다. `completed`는 결과 상태가 아니라 사용자가 flow를 끝마친 행동이므로 `actionType`으로 쓴다.

<br>

### 3-2 공통 프로퍼티

각 이벤트 표에는 고유 프로퍼티만 적는다. 공통 프로퍼티는 적용 범위에 따라 모든 이벤트에 함께 보낸다.

| property      | 타입   | 적용 범위         | 설명                                                                           |
| ------------- | ------ | ----------------- | ------------------------------------------------------------------------------ |
| `screen_name` | string | 모든 이벤트       | 이벤트가 발생한 화면이다. 필터와 세그먼트 편의를 위해 프로퍼티로도 보낸다. |
| `step_name`   | string | 스토리 제작 퍼널  | `keyword`, `storylineSelect`, `additionalInfo`, `complete` 중 하나이다.      |
| `step_number` | number | 스토리 제작 퍼널  | 제작 단계 번호이다.                                                          |
| `creation_id` | string | 스토리 제작 퍼널  | 진행(세션) 식별자 `simpleCreationId`의 문자열 표기이다(= `analytics_creation_id`, §2).                          |
| `story_id`    | string | story 관련 이벤트 | 스토리 식별자이다.                                                           |
| `chat_id`     | string | chat 관련 이벤트  | 채팅 식별자이다.                                                             |

다음 값은 Amplitude SDK가 자동으로 채우므로 커스텀 프로퍼티로 다시 만들지 않는다(웹은 Browser SDK 기준으로 검증됨, Android와 iOS도 SDK 자동 수집 항목을 검수하되 앱 소유 `device_id`와 혼동하지 않는다).

```text
session_id
platform, os_name, os_version, device_family
app_version
country, region, city, language
event_time, event_id
```

iOS는 Amplitude에 IP와 위치 문맥을 보내지 않으므로 iOS 이벤트의 `country`, `region`, `city`는 비어 있다([iOS I-190](../platform/CLIENT/IOS/DECISIONS.md#i-190)).

`device_id`도 커스텀 이벤트 프로퍼티로 보내지 않지만 생성 주체는 플랫폼별로 다르다. 웹은 Browser SDK 자동 값을 사용하고, Android는 앱 소유 UUID를 SDK `setDeviceId`로 **첫 이벤트 전에 주입**한다. iOS도 앱 소유 UUID를 첫 이벤트와 `setOnce` 사용자 속성 전에 SDK에 주입한다. 따라서 Android와 iOS 검수에서 “SDK 자동 생성”을 요구하면 안 된다.

웹, Android 이벤트는 **SDK 자동 수집 값으로 구분한다.** `platform`, `os_name`이 플랫폼 구분 축이고(웹 Browser SDK는 `platform: Web`, Android SDK 1.30은 `platform: Android`로 각각 운영 프로젝트 적재를 확인, 2026-09-04, KNK-1178), `app_version`은 웹에서는 웹 앱 버전, Android에서는 앱 패키지 버전을 담는 것을 원칙으로 한다. iOS 이벤트도 SDK 자동 수집 값으로 구분하지만 Amplitude Swift SDK가 싣는 `platform`, `os_name`, `app_version` 값은 미확인이다([3-5 관측](../platform/CLIENT/IOS/3-EXECUTION.md#3-5-관측)). 이벤트 이름, 커스텀 프로퍼티는 플랫폼별로 새로 만들지 않고 공통 카탈로그(§4)를 재사용한다.

다음 프로퍼티는 관련 기능 도입 시점에 추가한다.

| property                                  | 도입 시점                            | 설명                                                                                      |
| ----------------------------------------- | ------------------------------------ | ----------------------------------------------------------------------------------------- |
| `user_id`                                 | 인증 도입 후 `구현`        | 로그인 사용자 식별자(public_id 문자열)이다. `setUserId`로 설정한다(§2).             |
| `is_logged_in`                            | 인증 도입 후 `구현`        | 로그인 여부이다.                                                                        |
| `membership`                              | 구독, 요금제 도입 후                  | 요금제 또는 등급이다.                                                                   |
| `signup_at`                               | 인증 도입 후 `계획`        | 가입 시점이다.                                                                          |
| `experiment_key` / `variant`              | A/B 테스트 도입 후                   | 실험 키와 분기 값이다.                                                                  |
| `request_id`                              | 서버 사이드 분석 이벤트 연결 도입 후 | client `requested`와 server `processed`를 분석 이벤트 프로퍼티로 직접 잇는 상관 ID이다. |
| `item_id` / `section_id` / `section_name` | impression 정밀 계측 시              | 추천 카드 등 노출 분석용 값이다.                                                        |

현재 `request_id`는 서버 내부 상관 키로 사용한다. 분석 이벤트 프로퍼티로는 아직 보내지 않는다. 자세한 기준은 `6-3. 요청 식별자와 상관관계`를 따른다.

<br>

### 4 이벤트 카탈로그

<br>

### 4-1 MVP 우선순위

P0 이벤트는 출시 전에 반드시 수집한다. P1 이벤트는 P0가 안정적으로 수집된 뒤 추가한다. P2 이벤트는 세부 인터랙션 계측으로, P1 이후 필요에 따라 추가한다.

> **P0, P1, P2는 수집 우선순위다.** 기능의 구현 상태와 계측의 구현 상태는 별개다. `구현`과 `계획` 표시는 해당 계측의 범위를 구분하며, 현재 기능 계약은 각 도메인의 CLIENT와 플랫폼별 명세를 따른다. 작업 일정과 진행 상태는 Jira에서 관리한다.

| 우선순위            | 소유   | 이벤트                                                   |
| ------------------- | ------ | -------------------------------------------------------- |
| P0                  | client | `client_storyList_viewed`                                |
| P0                  | client | `client_storyList_createButton_clicked`                  |
| P0                  | client | `client_storyCreate_viewed`                              |
| P0                  | client | `client_storyCreate_step_viewed`                         |
| P0                  | client | `client_storyCreate_storyGeneration_requested`           |
| P0                  | server | `server_storyCreate_storyGeneration_processed_succeeded` |
| P0                  | server | `server_storyCreate_storyGeneration_processed_failed`    |
| P0                  | client | `client_storyCreate_storylineOption_selected`            |
| P0                  | client | `client_storyCreate_selectedTagsButton_clicked`          |
| P0                  | client | `client_storyCreate_completed`                           |
| P0                  | client | `client_storyDetail_viewed`                              |
| P0                  | client | `client_storyDetail_chatStartButton_clicked`             |
| P0                  | client | `client_chat_viewed`                                     |
| P0                  | client | `client_chat_messageInput_submitted`                     |
| P0                  | server | `server_chat_aiMessage_processed_succeeded`              |
| P0                  | server | `server_chat_aiMessage_processed_failed`                 |
| P0 `구현` | client | `client_creditShortageDialog_shown`                      |
| P0 `구현` | client | `client_login_oauthError_shown`                          |
| P0 `구현` | server | `server_login_googleLogin_processed_succeeded`           |
| P0 `구현` | server | `server_login_googleLogin_processed_failed`              |
| P0 `구현` | server | `server_login_kakaoLogin_processed_succeeded`            |
| P0 `구현` | server | `server_login_kakaoLogin_processed_failed`               |
| P1 `구현` | server | `server_link_socialLink_processed_succeeded`             |
| P1 `구현` | server | `server_link_socialLink_processed_failed`                |
| P0 `구현` | server | `server_login_migration_processed_succeeded`             |
| P0 `구현` | server | `server_login_migration_processed_failed`                |
| P0                  | client | `client_feedback_viewed`                                 |
| P0                  | client | `client_feedback_form_submitted`                         |
| P2                  | client | `client_storyCreate_tutorialStep_viewed`                 |
| P2                  | client | `client_storyCreate_tutorialSkipButton_clicked`          |
| P2                  | client | `client_storyCreate_tutorial_completed`                  |
| P1                  | client | `client_storyList_storyCard_clicked`                     |
| P1                  | client | `client_storyList_storyCard_impressed`                   |
| P1 `구현` | client | `client_storyList_loginButton_clicked`                   |
| P1                  | client | `client_storyCreate_tagCategory_selected`                |
| P1                  | client | `client_storyCreate_regenerateButton_clicked`            |
| P1                  | client | `client_storyCreate_storylineRating_clicked`             |
| P1 `계획` | client | `client_storyCreate_methodOption_selected`               |
| P1                  | client | `client_generalCreate_viewed`                            |
| P1                  | client | `client_generalCreate_completed`                         |
| P1                  | client | `client_generalCreate_registerError_shown`               |
| P1                  | client | `client_generalCreate_reviewResult_shown`                |
| P1                  | client | `client_storyList_submissionCard_clicked`                |
| P1                  | client | `client_storyEdit_viewed`                                |
| P1                  | client | `client_storyEdit_completed`                             |
| P1                  | client | `client_storyCreate_storyCompletion_requested`           |
| P1                  | client | `client_storyCreate_completeError_shown`                 |
| P1                  | client | `client_storyCreate_exitButton_clicked`                  |
| P1                  | client | `client_storyCreate_draftSaved`                          |
| P2                  | client | `client_storyCreate_continueBanner_shown`                |
| P1                  | client | `client_storyCreate_continueBanner_clicked`              |
| P1                  | client | `client_chatList_viewed`                                 |
| P1                  | client | `client_chatList_chatCard_clicked`                       |
| P1                  | client | `client_chatList_chatCard_impressed`                     |
| P1                  | client | `client_chat_inputMode_selected`                         |
| P1                  | client | `client_chat_choiceOption_selected`                      |
| P1                  | client | `client_chat_choiceFillButton_clicked`                   |
| P1                  | client | `client_chat_loadError_shown`                            |
| P0                  | client | `client_report_submitted`                                |
| P1                  | client | `client_report_sheet_opened`                             |
| P1                  | client | `client_report_failed`                                   |
| P1                  | client | `client_chat_retryButton_clicked`                        |
| P1                  | client | `client_chat_streamError_shown`                          |
| P1 `계획` | client | `client_chat_regenerateButton_clicked`                   |
| P1 `구현` | client | `client_chat_editButton_clicked`                         |
| P1 `구현` | client | `client_chat_forkButton_clicked`                         |
| P1 `계획` | client | `client_chat_chatImage_impressed`                        |
| P1 `계획` | client | `client_chat_endingBadge_impressed`                      |
| P1 `폐기`           | client | `client_chatShareDialog_shown`                           |
| P1 `구현` | client | `client_chat_shareButton_clicked`                        |
| P1 `폐기`           | client | `client_chatShareDialog_dismissed`                       |
| P1 `구현` | client | `client_chatShare_viewed`                                |
| P1 `구현` | client | `client_chatShare_ctaButton_clicked`                     |
| P1 `구현` | client | `client_login_viewed`                                    |
| P1 `구현` | client | `client_login_googleButton_clicked`                      |
| P1 `구현` | client | `client_login_kakaoButton_clicked`                       |
| P1 `구현` | client | `client_login_appleButton_clicked`                       |
| P1 `구현` | client | `client_account_viewed`                                  |
| P1 `구현` | client | `client_account_loginButton_clicked`                     |
| P1 `구현` | client | `client_account_attendanceButton_clicked`                |
| P1 `구현` | client | `client_account_logoutButton_clicked`                    |
| P1 `구현` | client | `client_account_linkAccountButton_clicked`               |
| P1 `구현` | client | `client_storyDetail_persona_selected`                    |
| P1 `구현` | client | `client_storyDetail_personaCreateButton_clicked`         |
| P1 `구현` | client | `client_personaCreate_viewed`                            |
| P1 `구현` | client | `client_personaCreate_form_submitted`                    |
| P1 `구현` | client | `client_personaCreate_completed`                         |
| P1 `구현` | client | `client_personaList_viewed`                              |
| P1 `구현` | client | `client_personaList_createButton_clicked`                |
| P1 `구현` | client | `client_personaList_persona_deleted`                     |
| P1 `구현` | client | `client_personaEdit_viewed`                              |
| P1 `구현` | client | `client_personaEdit_form_submitted`                      |
| P1 `구현` | client | `client_personaEdit_completed`                           |
| P1 `구현` | client | `client_profileEdit_viewed`                              |
| P1 `구현` | client | `client_profileEdit_completed`                           |
| P0 `구현` | client | `client_storyOnboarding_viewed`                          |
| P0 `구현` | client | `client_storyOnboarding_chatStartButton_clicked`         |
| P0 `구현` | client | `client_storyOnboarding_createButton_clicked`            |
| P0 `구현` | client | `client_storyOnboarding_completed`                       |
| P1 `구현` | client | `client_storyOnboarding_storyCard_impressed`             |
| P1 `구현` | client | `client_storyOnboarding_detailButton_clicked`            |
| P1 `구현` | client | `client_storyOnboarding_chatStartError_shown`            |
| P1 `구현` | client | `client_storyOnboarding_loadError_shown`                 |
| P1 `구현` | client | `client_appBanner_shown`                                 |
| P1 `구현` | client | `client_appBanner_actionButton_clicked`                  |
| P1 `계획` | client | `client_notification_opened`                             |
| P1 `구현` | client | `client_invite_viewed`                                   |
| P1 `구현` | client | `client_invite_copyButton_clicked`                       |
| P1 `구현` | client | `client_invite_kakaoShareButton_clicked`                 |
| P0 `구현` | client | `client_invite_codeInput_succeeded`                      |
| P0 `구현` | client | `client_creditCharge_attendanceButton_clicked`           |
| P1 `구현` | client | `client_creditCharge_purchase_requested`                 |
| P1 `구현` | client | `client_creditCharge_purchase_requested_succeeded`       |
| P1 `구현` | client | `client_creditCharge_purchase_requested_failed`          |
| P0 `구현` | client | `client_withdrawal_completed`                            |
| P1                  | server | `server_feedback_submission_processed_succeeded`         |
| P1                  | server | `server_feedback_submission_processed_failed`            |
| P2                  | client | `client_storyCreate_addTag_submitted`                    |
| P2                  | client | `client_storyCreate_storylineTab_selected`               |
| P2                  | client | `client_storyCreate_backToStorylineButton_clicked`       |
| P2                  | client | `client_storyCreate_recommendedInfo_clicked`             |
| P2                  | client | `client_storyCreate_additionalInfoAddButton_clicked`     |
| P2                  | client | `client_storyCreate_additionalInfoRemoveButton_clicked`  |
| P2 `폐기`           | client | `client_chat_settingsButton_clicked`                     |
| P2                  | client | `client_chat_choicesToggle_clicked`                      |
| P2                  | client | `client_chat_addBlockButton_clicked`                     |
| P2                  | client | `client_chat_removeBlockButton_clicked`                  |
| P2                  | client | `client_chat_situationInsertButton_clicked`              |
| P2                  | client | `client_chat_tour_shown`                                 |
| P2                  | client | `client_chat_tourStep_viewed`                            |
| P2                  | client | `client_chat_tour_completed`                             |
| P2                  | client | `client_chat_tourSkipButton_clicked`                     |
| P2                  | client | `client_storyCreate_creditInfoButton_clicked`            |
| P2                  | client | `client_storyDetail_thumbnail_clicked`                   |
| P2                  | client | `client_storyDetail_characterImage_clicked`              |
| P2                  | client | `client_chat_characterImage_clicked`                     |
| P2                  | client | `client_chatShare_characterImage_clicked`                |
| P2                  | client | `client_terms_viewed`                                    |
| P2                  | client | `client_privacy_viewed`                                  |
| P2 `구현` | client | `client_appBanner_closeButton_clicked`                   |
| P2 `구현` | client | `client_appBanner_escapeGuide_shown`                     |

스토리 상세의 추천 스토리 카드(`client_storyDetail_recommendStoryCard_clicked`, `client_storyDetail_recommendStoryCard_impressed`)는 추천 카드 기능 도입 시 P1으로 추가한다. 기준은 `4-2-4. 스토리 상세`를 따른다.

<br>

### 4-2 페이지별 이벤트 카탈로그

각 이벤트 표에는 공통 프로퍼티를 제외한 고유 프로퍼티만 적는다. 필수는 `필수`, 선택은 `선택`으로 표기한다.

<br>

### 4-2-1 간편 제작 첫 진입 안내

간편 제작과 제작 탭에서 단계마다 여는 대화창이다. 웹, Android와 iOS가 같은 이름과 프로퍼티로 보낸다. ([간편 제작 첫 진입 안내](../spec/STORY/CLIENT/3-2-INTERACTION-FLOWS.md#3-2-6-제작-안내)) 안내를 연 사람 수는 `stage=intro`인 단계 노출로 센다. 기기마다 한 번만 끝까지 진행하므로 단계 노출은 사용자당 단계별로 사실상 1회이고, 로컬 저장소가 막힌 환경에서는 반복될 수 있다.

| 이벤트 | 우선순위 | 발생 시점 | 고유 프로퍼티 |
| --- | --- | --- | --- |
| `client_storyCreate_tutorialStep_viewed` | P2 | 안내 단계 노출 | `stage` (string, 필수: `intro` / `keyword` / `storyline` / `additional-info` / `completing`) |
| `client_storyCreate_tutorialSkipButton_clicked` | P2 | 첫 단계의 "건너뛰기" 클릭 또는 뒤로가기 | `stage` (string, 필수: 건너뛴 시점의 단계) |
| `client_storyCreate_tutorial_completed` | P2 | 마지막 단계를 버튼이나 뒤로가기로 닫음 | `action` (string, 필수: `originals`(오리지널 스토리 보기) / `close`(닫기, 뒤로가기)) |

<br>

### 4-2-2 홈, 제작 스토리 목록

| 이벤트                                  | 우선순위 | 발생 시점             | 고유 프로퍼티                                        |
| --------------------------------------- | -------- | --------------------- | ---------------------------------------------------- |
| `client_storyList_viewed`               | P0       | 홈 진입 | 없음                                                 |
| `client_storyList_createButton_clicked` | P0       | 제작 탭의 제작 CTA 클릭(만들고 있는 스토리 5개 상한으로 이동하지 않아도 발생) | `source` (string, 필수: `fab` / `emptyState`. KNK-1355부터 웹도 앱처럼 빈 목록에 FAB만 두어 `fab`만 발화) |
| `client_storyList_storyCard_clicked`    | P1       | 홈, 제작, 탐색, 검색 결과 스토리 카드 클릭 | `story_id` (string, 필수), `position` (number, 선택), `section` (`original` / `created` / `explore` / `search`) |
| `client_storyList_storyCard_impressed`  | P1       | 홈, 제작, 탐색, 검색 결과 스토리 카드 유효 노출 | `story_id` (string, 필수), `position` (number, 선택), `section` (`original` / `created` / `explore` / `search`) |
| `client_storyList_loginButton_clicked` `구현` | P1 | 홈, 채팅, 제작, 탐색 헤더 로그인 버튼 클릭(게스트) | 없음 |
| `client_storyList_submissionCard_clicked` | P1 | 제작 탭 검수 제출본 카드의 수정하기, 등록 취소, 삭제 선택 | `submission_id` (string, 필수), `status` (string, 필수: `pending` / `rejected` / `failed`), `action` (string, 필수: `edit` / `cancel` / `delete`) |

`client_storyList_loginButton_clicked`는 게스트가 홈, 채팅, 제작, 탐색의 공통 헤더에서 로그인 화면으로 이동한 유입을 구분한다. 기존 이벤트명과 대시보드 호환성을 유지하기 위해 이름은 바꾸지 않으며, 마이 본문발 유입(`client_account_loginButton_clicked`)과 분리해 진입점별 전환을 비교한다.

제작하기 CTA는 `/studio`의 FAB이다(KNK-988, URL은 KNK-994). 과거 빈 목록 상태 버튼과 구분하던 `source`(`fab`: FAB, `emptyState`: 빈 목록 버튼)는 프로퍼티 계약을 유지하되, 빈 목록 버튼을 없앤 KNK-1355 이후에는 `fab`만 발화한다. `client_storyList_viewed`는 전체 방문 퍼널의 시작점인 홈 진입을 계속 측정하고, 카드 이벤트는 `section`으로 홈(`original`), 제작 탭의 내 스토리(`created`), 탐색 탭(`explore`)과 스토리 검색 결과(`search`, 웹 KNK-2030과 Android KNK-2032)를 구분한다. 검색어는 사용자가 입력한 원문이라 어떤 이벤트에도 싣지 않는다([§7](#7-개인정보와-원문-수집-원칙)). 웹 홈 카드의 `position`은 섹션 안에서 0부터 센 순번이라 섹션끼리 겹친다. 탐색 카드의 `position`은 이어 붙인 전체 목록의 순번이며 순서는 진입마다 바뀐다. 검색 결과 카드의 `position`도 이어 붙인 결과 목록의 순번이다.

<br>

### 4-2-3 스토리 제작

| 이벤트                                                   | 우선순위 | 발생 시점                                                                      | 고유 프로퍼티                                                                                                    |
| -------------------------------------------------------- | -------- | ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| `client_storyCreate_viewed`                              | P0       | 제작 화면 진입                                                                 | 없음                                                                                                             |
| `client_storyCreate_step_viewed`                         | P0       | 각 제작 단계 진입                                                              | `step_name` (string, 필수), `step_number` (number, 필수)                                                         |
| `client_storyCreate_tagCategory_selected`                | P1       | 태그 카테고리 이동(장르 → 주인공 → 주변 인물). 다음/이전 버튼, 탭, 스와이프 공통 | `from_category` (string, 필수), `to_category` (string, 필수), `direction` (string, 필수: `forward` / `backward`) |
| `client_storyCreate_addTag_submitted`                    | P2       | 태그 직접 추가 제출                                                            | `category` (string, 필수: `PROTAGONIST` / `SUPPORTING_CHARACTER`. `GENRE`는 제공 장르 검색 전환 전 수집분에만 있음) |
| `client_storyCreate_storyGeneration_requested`           | P0       | 스토리라인 생성 요청 전송                                                      | 없음                                                                                                             |
| `server_storyCreate_storyGeneration_processed_succeeded` | P0       | 스토리라인 생성 성공                                                           | `creation_id` (string, 필수)                                                                                     |
| `server_storyCreate_storyGeneration_processed_failed`    | P0       | 스토리라인 생성 실패                                                           | `creation_id` (string, 필수, 현재 구현은 발급 전 실패에서 누락 가능, §8-7 A1), `error_type` (string, 필수)    |
| `client_storyCreate_regenerateButton_clicked`            | P1       | 스토리라인 다시 만들기 클릭                                                    | `creation_id` (string, 필수)                                                                                     |
| `client_storyCreate_storylineTab_selected`               | P2       | 스토리라인 후보 탭 이동                                                        | `creation_id` (string, 필수), `position` (number, 필수)                                                          |
| `client_storyCreate_storylineRating_clicked`             | P1       | 스토리라인 좋아요/싫어요 클릭                                                  | `storyline_id` (string, 필수), `rating` (string, 필수: `GOOD` / `BAD`), `active` (boolean, 필수)                 |
| `client_storyCreate_storylineOption_selected`            | P0       | 스토리라인 선택                                                                | `creation_id` (string, 필수), `position` (number, 선택)                                                          |
| `client_storyCreate_selectedTagsButton_clicked`          | P0       | 선택한 태그 보기 버튼 클릭                                                     | `creation_id` (string, 필수)                                                                                     |
| `client_storyCreate_backToStorylineButton_clicked`       | P2       | 다시 선택하기(스토리라인 선택으로 되돌아감) 클릭                               | 없음                                                                                                             |
| `client_storyCreate_recommendedInfo_clicked`             | P2       | AI 추천 추가 정보 칩 클릭                                                      | `selected` (boolean, 필수)                                                                                       |
| `client_storyCreate_additionalInfoAddButton_clicked`     | P2       | 추가 정보 입력란 추가 클릭                                                     | 없음                                                                                                             |
| `client_storyCreate_additionalInfoRemoveButton_clicked`  | P2       | 추가 정보 입력란 삭제 클릭                                                     | 없음                                                                                                             |
| `client_storyCreate_storyCompletion_requested`           | P1       | 스토리 완성 요청 전송                                                          | `creation_id` (string, 필수)                                                                                     |
| `client_storyCreate_completeError_shown`                 | P1       | 스토리 완성 실패 에러 표시                                                     | `stage` (string, 필수: `story` / `chat`)                                                                         |
| `client_storyCreate_creditInfoButton_clicked`            | P2       | 제작 헤더 이프 안내 팝오버 열기(닫힘은 계측하지 않음)                        | 없음                                                                                                             |
| `client_storyCreate_exitButton_clicked`                  | P1       | 제작 이탈 확정(이탈 확인 다이얼로그의 나가기 클릭. 잃을 것이 없으면 헤더 X, 브라우저 뒤로가기 즉시) | `step_name` (string, 필수), `step_number` (number, 필수)                                                         |
| `client_storyCreate_draftSaved`                          | P1       | 임시 저장 쓰기 성공(임시 저장 버튼, 화면 숨김)                          | `step` (string, 필수: `keyword` / `storyline-select` / `additional-info`)                                        |
| `client_storyCreate_continueBanner_shown`                | P2       | 제작 탭 진행 카드(이어서 만들기) 노출(임프레션)                                | `stage` (string, 필수: `KEYWORD_DRAFT` / `STORYLINE_GENERATION` / `STORY_COMPLETION` / `STORY_DRAFT` / `GENERAL_DRAFT`)            |
| `client_storyCreate_continueBanner_clicked`              | P1       | 제작 탭 진행 카드의 "이어서 만들기" 클릭                                      | `stage` (string, 필수: `KEYWORD_DRAFT` / `STORYLINE_GENERATION` / `STORY_COMPLETION` / `STORY_DRAFT` / `GENERAL_DRAFT`)            |
| `client_storyCreate_completed`                           | P0       | 스토리화 완료. 서버가 스토리 ID를 확정한 시점(원 응답 또는 제작 탭 폴링)에 발화하며 채팅 생성과 무관하다 | `story_id` (string, 필수), `genres` (string[], 선택). **`chat_id`, `creation_id`는 포함하지 않는다**, 완성 시점에는 채팅이 없고, §5 퍼널, 지표가 이 이벤트를 `creation_id`로 조인한다고 정의해 간극이 있다(§8-7 A2) |

`client_storyCreate_storyGeneration_requested`는 `analytics_creation_id` 발급 전 이벤트이다. `server_storyCreate_storyGeneration_processed_*`는 백엔드가 스토리라인 생성 처리를 시작하며 발급한 `analytics_creation_id`를 싣는 것이 목표 계약이지만, **현재 구현은 성공 이벤트만 항상 포함하고(타입은 문자열이 아닌 Long) 실패 이벤트는 발급 전 실패에서 값이 없을 수 있다**(§8-7 A1, A3). 이벤트명의 `storyGeneration`은 키워드로 스토리라인 후보를 생성하는 동작(AI feature `storyline_generation`)을 뜻하고, 최종 스토리 완성은 `storyCompletion`(AI feature `story_completion`)으로 구분한다.

`client_storyCreate_storyCompletion_requested`는 스토리 완성하기 버튼 클릭으로 완성 요청(스토리 생성 또는 실패 후 채팅 생성 재시도)이 실제 전송될 때 발생한다. 필수 입력이 없어 요청이 전송되지 않는 클릭에는 발생하지 않으며, 완성 실패율(`client_storyCreate_completeError_shown` 대비)의 분모로 사용한다.

임시 저장 관련 이벤트([웹 제작 흐름](../spec/STORY/CLIENT/WEB/2-2-REQUIREMENTS.md))는 저장 → 재개까지의 회수 퍼널을 관찰한다. `client_storyCreate_draftSaved`는 간편 제작의 임시 저장 버튼과 화면 숨김 저장 쓰기가 실제 성공했을 때만 발생하고(바뀐 것이 없어 다시 쓰지 않은 버튼 저장에는 발생하지 않음) 입력 원문, 선택값은 싣지 않는다. 저장 계기(버튼, 화면 숨김)는 프로퍼티로 구분하지 않는다. 이후 `client_storyCreate_continueBanner_shown`/`_clicked`(제작 탭 진행 카드 회수)로 이어진다. 재개는 진행 카드에서만 하므로 퍼널 재진입 다이얼로그 이벤트(`client_storyCreate_resumeDialog_*`)는 KNK-1394에서 제거했다. 제작 카드는 닫기 제어를 제공하지 않아 별도 이탈 이벤트를 발생시키지 않으며, 초안 삭제는 카드 더보기의 확인 뒤 수행한다. 배너 이벤트의 `stage`로 진행 중 요청 복구(`STORYLINE_GENERATION`, `STORY_COMPLETION`)와 키워드, 생성 결과 임시 저장본(`KEYWORD_DRAFT`, `STORY_DRAFT`) 회수를 구분한다(KNK-994). 일반 제작 임시 저장본 카드는 `GENERAL_DRAFT`로 보내며, 일반 제작은 수동 저장이라 `client_storyCreate_draftSaved`를 보내지 않는다.

플랫폼마다 보내는 배너 `stage`가 다르다(2026-12-05 각 저장소 `origin/dev` 확인). `STORY_COMPLETION`은 웹만 보낸다. Android와 iOS는 완성 중 요청에 이 이벤트를 보내지 않는다. `GENERAL_DRAFT`는 웹과 iOS가 보내고 Android는 일반 제작 초안 카드에 이 이벤트를 보내지 않는다.

`client_storyCreate_exitButton_clicked`는 이탈이 확정된 동작에서만 보낸다. iOS는 헤더 닫기를 거친 이탈(확인의 나가기 또는 잃을 것이 없는 즉시 닫기)에서만 보내고, 잃을 것이 없어 켜 둔 가장자리 밀기로 한 화면 돌아가는 이탈에서는 보내지 않는다. 웹의 브라우저 뒤로가기 즉시 이탈은 세고, Android의 시스템 뒤로가기는 헤더 닫기와 같은 이탈 절차를 거쳐 센다. 그래서 iOS의 제작 이탈 수는 실제 이탈보다 적다. ([STORY iOS I-116](../spec/STORY/CLIENT/IOS/DECISIONS.md#i-116))

`client_storyCreate_tagCategory_selected`는 키워드 단계의 세 카테고리(장르, 주인공, 주변 인물) 사이 이동을 다음/이전 버튼, 탭, 스와이프 공통으로 한 곳에서 계측한다. `direction`으로 진행(`forward`)과 되돌아감(`backward`)을 구분하고, 카테고리별 이탈 퍼널은 `from_category` + `direction=forward`로 관찰한다. `계획`(KNK-621), 세계관 탭 개편([3-2-2 간편 제작](../spec/STORY/CLIENT/3-2-INTERACTION-FLOWS.md#3-2-2-간편-제작))이 구현되면 카테고리 축이 세계관(장르, 배경), 주인공, 주변 인물로 바뀌므로 `from_category`/`to_category` 값 집합을 함께 갱신한다.

`client_storyCreate_addTag_submitted`의 `category`는 주인공, 주변 인물에서만 발생한다. 장르는 제공 장르 검색으로만 고르게 되어(KNK-1542, KNK-1543, [공통 Spec 장르 검색과 선택](../spec/STORY/CLIENT/2-2-REQUIREMENTS.md#2-2-5-장르-검색)) 직접 추가가 없으므로 `GENRE`는 그 전에 수집한 데이터에만 남는다. **인물의 이름, 성별은 어떤 이벤트에도 싣지 않는다.** 사용자가 자유 입력하는 값이라 원문 수집 원칙([§7](#7-개인정보와-원문-수집-원칙))에 걸린다. 인물 수, 성별 선택 여부 같은 파생 지표가 필요해지면 값이 아니라 집계 형태로 따로 설계한다.

`client_storyCreate_completeError_shown`은 클라이언트가 완성 요청 실패로 에러 상태를 표시할 때 발생하며, `stage`로 스토리 생성(`story`)과 채팅 생성(`chat`) 실패를 구분한다.

`selectedTagsButton_clicked`는 스토리라인 선택(`storylineSelect`) 단계 탭 우측의 키워드 보기 버튼으로 선택 키워드 드로워를 열 때 발생한다. 드로워에 노출되는 태그 이름은 이벤트에 넣지 않고 `creation_id`만 보낸다.

제작 단계 `step_name`은 다음 값만 사용한다.

| step_number | step_name         |
| ----------- | ----------------- |
| `1`         | `keyword`         |
| `2`         | `storylineSelect` |
| `3`         | `additionalInfo`  |
| `4`         | `complete`        |

<br>

### 4-2-4 스토리 상세

| 이벤트                                       | 우선순위 | 발생 시점                            | 고유 프로퍼티             |
| -------------------------------------------- | -------- | ------------------------------------ | ------------------------- |
| `client_storyDetail_viewed`                  | P0       | 스토리 상세 화면 진입                | `story_id` (string, 필수) |
| `client_storyDetail_chatStartButton_clicked` | P0       | 채팅 시작 버튼 클릭. KNK-1976부터 상세 CTA가 연 시작 시트의 "채팅 시작하기" 클릭(그 전에는 상세 CTA 클릭) | `story_id` (string, 필수), `persona_type` (string, 웹 필수) |
| `client_storyDetail_persona_selected` | P1 | 페르소나 Select 또는 시작 시트에서 지금과 다른 주인공 선택 | `story_id` (string, 필수), `persona_type` (string, 필수) |
| `client_storyDetail_personaCreateButton_clicked` | P1 | 페르소나 Select의 "페르소나 생성하기" 클릭(게스트, 10개 상한으로 이동하지 않아도 발생) | `story_id` (string, 필수) |
| `client_storyDetail_thumbnail_clicked`       | P2       | 스토리 썸네일 클릭(썸네일 뷰어 열기) | `story_id` (string, 필수) |
| `client_storyDetail_characterImage_clicked`  | P2       | 주변 인물 이미지 클릭(이미지 뷰어 열기) | `story_id` (string, 필수) |

`persona_type`은 채팅을 시작하거나 고른 주인공의 종류로 `default`(기본 주인공), `persona`(내 페르소나) 중 하나이다(KNK-1469). 페르소나의 이름, 소개는 사용자가 자유 입력한 값이라 어떤 이벤트에도 싣지 않는다([§7](#7-개인정보와-원문-수집-원칙)). Android는 `persona_type`을 KNK-1473에서 같은 값으로 보낸다.

스토리 신고 이벤트(`client_report_*`)는 상세, 제작 목록, 채팅 목록, 채팅방이 시트 하나를 공유하므로 화면별 이벤트를 두지 않고 [4-2-15 안드로이드 앱 보강 이벤트, `구현`(KNK-1178)](#4-2-15-안드로이드-앱-보강-이벤트-구현knk-1178)의 이름, 프로퍼티를 웹도 그대로 쓴다(KNK-1186). 웹의 `target_type`은 항상 `story`이고 `error_type`은 `http_{status}` 또는 `network`이다.

추천 스토리 카드는 아직 도입되지 않은 기능이다. 기능 도입 시 `client_storyDetail_recommendStoryCard_clicked`와 `client_storyDetail_recommendStoryCard_impressed`(P1, `story_id` string 필수, `position` number 선택)를 추가한다. 이때 `story_id`는 현재 보는 스토리가 아니라 추천 카드의 스토리 ID이다.

<br>

### 4-2-5 채팅 목록

| 이벤트                               | 우선순위 | 발생 시점           | 고유 프로퍼티                                       |
| ------------------------------------ | -------- | ------------------- | --------------------------------------------------- |
| `client_chatList_viewed`             | P1       | 채팅 목록 화면 진입 | 없음                                                |
| `client_chatList_chatCard_clicked`   | P1       | 채팅 카드 클릭      | `chat_id` (string, 필수), `position` (number, 선택) |
| `client_chatList_chatCard_impressed` | P1       | 채팅 카드 유효 노출 | `chat_id` (string, 필수), `position` (number, 선택) |

<br>

### 4-2-6 채팅

| 이벤트                                                  | 우선순위 | 발생 시점                                         | 고유 프로퍼티                                                                                                                                                                               |
| ------------------------------------------------------- | -------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `client_chat_viewed`                                    | P0       | 채팅 화면 진입                                    | `chat_id` (string, 필수)                                                                                                                                                                    |
| `client_chat_settingsButton_clicked` `폐기`             | P2       | (폐기) 채팅 설정 드로어 열기                      | `chat_id` (string, 필수)                                                                                                                                                                    |
| `client_chat_inputMode_selected`                        | P1       | 입력 모드 전환(입력 툴바 메뉴에서 블럭/일반 선택) | `chat_id` (string, 필수), `mode` (string, 필수: `block` / `plain`)                                                                                                                          |
| `client_chat_choicesToggle_clicked`                     | P2       | 추천 입력 켬/끔 전환(입력 툴바 메뉴)              | `chat_id` (string, 필수), `enabled` (boolean, 필수: 전환 후 상태)                                                                                                                           |
| `client_chat_messageInput_submitted`                    | P0       | 사용자 메시지 전송                                | `chat_id` (string, 필수), `turn_number` (number, 필수), `input_mode` (string, 필수: `block` / `plain` / `choice`)                                                                           |
| `client_chat_addBlockButton_clicked`                    | P2       | 블럭 입력 모드에서 상황, 대사 블럭 추가 클릭       | `chat_id` (string, 필수), `block_type` (string, 필수: `situation` / `dialogue`)                                                                                                             |
| `client_chat_removeBlockButton_clicked`                 | P2       | 블럭 입력 모드에서 입력 블럭 삭제 클릭            | `chat_id` (string, 필수), `block_type` (string, 필수: `situation` / `dialogue`)                                                                                                             |
| `client_chat_situationInsertButton_clicked`             | P2       | 일반 입력 모드에서 상황 추가(강조 표기 삽입) 클릭 | `chat_id` (string, 필수)                                                                                                                                                                    |
| `server_chat_aiMessage_processed_succeeded`             | P0       | AI 응답 생성 성공                                 | `chat_id` (string, 필수), `turn_number` (number, 필수), `is_regenerated` (boolean, 필수 `계획`), `ending_id` (string, 과거 계획: KNK-1626 이후 현행 판정에 사용하지 않음) |
| `server_chat_aiMessage_processed_failed`                | P0       | AI 응답 생성 실패                                 | `chat_id` (string, 필수), `turn_number` (number, 필수), `error_type` (string, 필수), `is_regenerated` (boolean, 필수 `계획`)                                                      |
| `client_chat_regenerateButton_clicked` `계획` | P1       | 마지막 AI 응답 다시 생성 버튼 클릭                | `chat_id` (string, 필수), `turn_number` (number, 필수)                                                                                                                                      |
| `client_chat_editButton_clicked` `구현` | P1       | 사용자 입력의 입력 수정 버튼 클릭(편집기 열기)    | `chat_id` (string, 필수), `turn_number` (number, 필수: 고칠 턴의 번호) |
| `client_chat_forkButton_clicked` `구현` | P1       | AI 응답의 포크 버튼 클릭                          | `chat_id` (string, 필수), `turn_number` (number, 필수: 복사할 마지막 턴의 번호) |
| `client_chat_chatImage_impressed` `계획`      | P1       | 채팅 이미지 유효 노출(§4-3 기준)                | `chat_id` (string, 필수), `turn_number` (number, 필수), `image_key` (string, 필수)                                                                                                          |
| `client_chat_endingBadge_impressed` `과거 계획, 현행 비적용`    | P1       | 엔딩 도달 배지 유효 노출(§4-3 기준)             | `chat_id` (string, 필수), `turn_number` (number, 필수), `ending_id` (string, 필수: 도달한 엔딩 식별자)                                                                                      |
| `client_chat_choiceOption_selected`                     | P1       | 선택지 선택                                       | `chat_id` (string, 필수), `turn_number` (number, 필수), `position` (number, 선택)                                                                                                           |
| `client_chat_choiceFillButton_clicked`                  | P1       | 선택지를 입력창에 넣어 수정 버튼 클릭             | `chat_id` (string, 필수), `turn_number` (number, 필수), `position` (number, 선택)                                                                                                           |
| `client_chat_streamError_shown`                         | P1       | AI 응답 스트리밍 실패 에러 표시                   | `chat_id` (string, 필수), `turn_number` (number, 필수)                                                                                                                                      |
| `client_chat_loadError_shown`                           | P1       | 채팅 화면 로드 실패 에러 표시                     | `chat_id` (string, 필수)                                                                                                                                                                    |
| `client_chat_characterImage_clicked`                    | P2       | AI 메시지의 인물 이미지 클릭(이미지 뷰어 열기)    | `chat_id` (string, 필수)                                                                                                                                                                    |
| `client_chat_retryButton_clicked`                       | P1       | 로드 실패 후 다시 시도 버튼 클릭                  | `chat_id` (string, 필수)                                                                                                                                                                    |
| `client_chat_tour_shown`                                | P2       | 첫 진입 안내 투어 노출                            | `chat_id` (string, 필수)                                                                                                                                                                    |
| `client_chat_tourStep_viewed`                           | P2       | 안내 투어의 각 스텝 도달                          | `chat_id` (string, 필수), `step_number` (number, 필수: 0부터), `step_id` (string, 필수: `add-blocks`, `add-emphasis`, `settings`, `random-send`)                                                |
| `client_chat_tour_completed`                            | P2       | 안내 투어 완주(마지막 스텝에서 완료)              | `chat_id` (string, 필수)                                                                                                                                                                    |
| `client_chat_tourSkipButton_clicked`                    | P2       | 안내 투어 건너뛰기 버튼 클릭                      | `chat_id` (string, 필수), `step_number` (number, 필수: 건너뛴 시점의 스텝)                                                                                                                   |
| `client_chatShareDialog_shown` `폐기`                   | P1       | (폐기) 헤더 공유 버튼 클릭으로 공유 확인 다이얼로그 노출(KNK-715)                | `chat_id` (string, 필수), `turn_number` (number, 필수)                                                                                                                                      |
| `client_chat_shareButton_clicked` `구현`      | P1       | 헤더 메뉴 드로어 "채팅 공유" 클릭(발급 시도, KNK-1306 이전에는 공유 다이얼로그 확정 클릭) | `chat_id` (string, 필수), `turn_number` (number, 필수: 발급 시점 턴 수)                                                                                                                     |
| `client_chatShareDialog_dismissed` `폐기`               | P1       | (폐기) 공유 다이얼로그를 발급 없이 닫음("나중에 하기", 배경 탭, ESC, KNK-715)      | `chat_id` (string, 필수), `turn_number` (number, 필수)                                                                                                                                      |

채팅 화면은 블럭 입력(상황, 대사를 나눠 입력)과 일반 입력(한 입력창에 자유 입력) 두 모드를 제공하며 기본값은 블럭 입력이다. `client_chat_messageInput_submitted`의 `input_mode`는 메시지가 어떻게 작성, 전송됐는지를 뜻하며, `block`(블럭 입력 직접 입력), `plain`(일반 입력 직접 입력), `choice`(AI 선택지 탭 전송) 중 하나이다. 선택지 탭으로 전송된 메시지는 활성 모드와 무관하게 `choice`로 보내므로, 직접 입력 참여는 `input_mode in (block, plain)`으로, 선택지 기반 전송은 `input_mode = choice`로 바로 구분한다. 선택지 탭은 이 이벤트와 함께 같은 `chat_id`, `turn_number`로 `client_chat_choiceOption_selected`도 발생시킨다. `client_chat_inputMode_selected`는 입력 툴바의 모드 메뉴에서 실제로 다른 모드로 전환할 때만 발생하며(같은 모드 재선택 제외), `mode`는 전환 후 모드이다. 기본값이 블럭 입력이므로 블럭 입력 UX 검증은 일반 입력으로 전환하는 비율로 관찰한다. 같은 툴바의 추천 입력 켬/끔은 `client_chat_choicesToggle_clicked`로 수집하며(같은 상태 재선택 제외, `enabled`는 전환 후 상태), 기본값이 켬이므로 끄는 비율로 추천 입력의 방해 여부를 관찰한다.

`client_chatShareDialog_shown`, `client_chatShareDialog_dismissed`는 공유 확인 다이얼로그 전용 이벤트였으나, 다이얼로그를 걷어내고 헤더 메뉴 드로어에서 바로 발급하도록 바꾸면서(2026-09-16, KNK-1306, [3-2-2 설정, 안내와 메뉴](../spec/CHAT/CLIENT/3-2-INTERACTION-FLOWS.md#3-2-2-설정-안내와-메뉴)) 발화 지점이 사라졌다. 과거 수집분 해석을 위해 표에는 `폐기`로 남기고 신규 수집은 하지 않는다.

`client_chat_settingsButton_clicked`는 채팅 설정 드로어 전용 이벤트였으나, 드로어를 걷어내고 입력 툴바 메뉴 + 헤더 옵션 메뉴로 바꾸면서(2026-07-16, KNK-611, [3-2-2 설정, 안내와 메뉴](../spec/CHAT/CLIENT/3-2-INTERACTION-FLOWS.md#3-2-2-설정-안내와-메뉴)) 발화 지점이 사라졌다. 과거 수집분 해석을 위해 표에는 `폐기`로 남기고 신규 수집은 하지 않는다.

`client_chat_choiceFillButton_clicked`는 선택지를 바로 전송하지 않고 입력창에 채워 수정할 때 발생한다. 선택지 사용률(§5-4)은 그대로 전송한 `client_chat_choiceOption_selected`만으로 계산하고, 수정 후 사용 행동은 이 이벤트로 별도 관찰한다.

안내 투어 4종(KNK-694)은 첫 채팅 진입 안내가 실제로 읽히는지 보는 보조 계측이다. 완주율은 `client_chat_tour_completed` ÷ `client_chat_tour_shown`으로, 이탈 지점은 `client_chat_tourSkipButton_clicked`의 `step_number` 분포로 본다. 투어는 기기별 1회만 노출하고 재열람 진입점이 없으므로 `tour_shown`은 사용자당 사실상 1회이다(`localStorage` 차단 환경에서는 진입마다 반복될 수 있음, [3-2-2 설정, 안내와 메뉴](../spec/CHAT/CLIENT/3-2-INTERACTION-FLOWS.md#3-2-2-설정-안내와-메뉴)). `step_id`는 단계 번호가 아닌 안내 대상 식별자이며 입력 모드에 따라 첫 스텝이 `add-blocks`(블럭), `add-emphasis`(일반)로 갈린다. 같은 화면의 추천 입력 인라인 힌트는 별도 이벤트를 두지 않는다, 사용자가 조작하는 UI가 아니라 문구 노출이라 추천 사용률(`client_chat_choiceOption_selected`, §5-4)의 변화로 관찰한다.

`client_chat_loadError_shown`은 채팅 화면 진입 후 대화 내용을 불러오지 못해 에러 상태가 표시될 때 발생한다. 채팅 진입(`client_chat_viewed`) 대비 로드 실패로 인한 이탈을 구분하는 데 사용한다. `client_chat_streamError_shown`은 사용자가 메시지를 보낸 뒤 AI 응답 스트리밍이 클라이언트에서 실패해 에러 토스트가 표시될 때 발생하며, 사용자 취소(abort)로 인한 중단은 제외한다. 연결이 끊겨도 [생성 이어받기](../spec/CHAT/CLIENT/2-2-REQUIREMENTS.md#2-2-3-생성-실패와-복구)로 응답을 받았거나 저장된 턴을 확인했으면 발생하지 않는다. 두 이벤트 모두 클라이언트가 체감한 실패이며, 서버가 판단하는 AI 응답 생성 실패는 `server_chat_aiMessage_processed_failed`로 본다.

AI 응답 성공, 실패는 백엔드가 `server_chat_aiMessage_processed_succeeded` 또는 `server_chat_aiMessage_processed_failed`로 발행한다. 프론트엔드는 `chat_id`와 `turn_number`로 메시지와 응답을 연결한다.

`계획`, AI 응답 재생성([채팅 재생성 계약](../spec/CHAT/BACKEND/4-2-CONTRACT.md#4-2-7-재생성))은 별도 서버 이벤트를 만들지 않고 `server_chat_aiMessage_processed_*`에 `is_regenerated` 프로퍼티를 추가해 구분한다(일반 턴 `false`, 재생성 `true`, 같은 AI 처리라 이벤트를 나누면 AI 응답 성공률 집계가 이원화되기 때문). 재생성은 메시지 전송이 아니므로 `client_chat_messageInput_submitted`를 발생시키지 않고, 요청 트리거는 `client_chat_regenerateButton_clicked`가 담당한다. 따라서 `messageInput_submitted`를 분모로 쓰는 지표(§5-4)의 분자에는 `is_regenerated = false` 필터가 필요하고, 재생성 사용률은 별도 지표로 본다.

입력 수정([채팅 입력 수정 계약](../spec/CHAT/BACKEND/4-2-CONTRACT.md#4-2-19-입력-수정))도 메시지 전송이 아니므로 `client_chat_messageInput_submitted`를 발생시키지 않고 편집기를 여는 버튼 클릭을 `client_chat_editButton_clicked`로 기록한다. 포크([채팅 포크 계약](../spec/CHAT/BACKEND/4-2-CONTRACT.md#4-2-20-포크))는 버튼 클릭을 `client_chat_forkButton_clicked`로 기록하며 확인, 성공과 취소는 별도 이벤트로 나누지 않는다. 두 이벤트의 `turn_number`는 대상 턴의 번호다. 2026-11-04부터 재생성도 확인 창을 거치므로 `client_chat_regenerateButton_clicked`는 재생성 요청 수가 아니라 확인 전 버튼 클릭 수다. `client_chat_chatImage_impressed`의 `image_key`는 턴 응답, SSE `completed`의 `imageKey` 필드([채팅 재생성 계약](../spec/CHAT/BACKEND/4-2-CONTRACT.md#4-2-7-재생성))에서 채우며, 이미지 자산 키(팀 프리셋, 업로드 키)라 원문 수집 원칙(§7)에 저촉되지 않는다.

엔딩 도달 계측은 사건과 엔딩 판정을 전제로 작성한 과거 계획이다. KNK-1626 이후 현행 채팅은 엔딩을 판정하지 않으므로 `ending_id`, `client_chat_endingBadge_impressed`와 `ending_reached`를 현재 수집 항목이나 도달률 계산 기준으로 사용하지 않는다. 식별자 이름은 과거 자료 해석을 위해 남긴다. ([CHAT 요구사항](../spec/CHAT/AI/3-TASK-DEFINITION.md))

<br>

### 4-2-7 피드백

| 이벤트                                           | 우선순위 | 발생 시점             | 고유 프로퍼티               |
| ------------------------------------------------ | -------- | --------------------- | --------------------------- |
| `client_feedback_viewed`                         | P0       | 피드백 화면 진입      | 없음                        |
| `client_feedback_form_submitted`                 | P0       | 피드백 제출 버튼 클릭 | 없음                        |
| `server_feedback_submission_processed_succeeded` | P1       | 피드백 제출 처리 성공 | 없음                        |
| `server_feedback_submission_processed_failed`    | P1       | 피드백 제출 처리 실패 | `error_type` (string, 필수) |

server 이벤트의 `error_type`은 `network`, `validation`, `server` 중 하나만 사용한다. 상세 매핑은 `6-7. 서버 분석 이벤트와 실패 타입`을 따른다.

<br>

### 4-2-8 로그인과 계정

로그인 화면과 게스트 데이터 마이그레이션의 이벤트이다. 마이그레이션은 로그인 직후 자동 실행되므로 클라이언트 계측 없이 서버 이벤트로 수집한다.

| 이벤트                                                          | 우선순위 | 발생 시점                                        | 고유 프로퍼티                                                                                                                |
| --------------------------------------------------------------- | -------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `client_login_viewed` `구현`                          | P1       | 로그인 화면 진입                                 | 없음                                                                                                                         |
| `client_login_googleButton_clicked` `구현`            | P1       | Google 로그인 버튼 클릭                          | 없음                                                                                                                         |
| `client_login_kakaoButton_clicked` `구현`             | P1       | 카카오 로그인 버튼 클릭(KNK-721)                 | 없음                                                                                                                         |
| `client_login_appleButton_clicked` `구현`             | P1       | Apple 로그인 버튼 클릭. iOS만(KNK-2379)          | 없음                                                                                                                         |
| `client_login_oauthError_shown` `구현`                | P0       | OAuth 콜백 실패로 `/login` 복귀 시 NextAuth `error` 쿼리 감지(KNK-721) | `error_code` (string, 필수, 웹은 NextAuth error 값, 앱은 `DomainError` 종류 이름), `provider` (string, 시작 provider를 알 수 없으면 null)                     |
| `client_account_viewed` `구현`                        | P1       | 마이 페이지 진입                                 | 없음                                                                                                                         |
| `client_account_loginButton_clicked` `구현`           | P1       | 마이 페이지 프로필 헤더 로그인 버튼 클릭(게스트) | 없음                                                                                                                         |
| `client_account_logoutButton_clicked` `구현`          | P1       | 마이 페이지 로그아웃 클릭                        | 없음                                                                                                                         |
| `client_account_linkAccountButton_clicked` `구현`     | P1       | 마이 페이지 계정 연동 버튼 클릭(KNK-740)         | `provider` (string, 필수, 연동 **대상** provider, `google`, `kakao`, iOS만 `apple`)                                                     |
| `server_login_googleLogin_processed_succeeded` `구현` | P0       | Google 로그인 처리 성공                          | `is_new_user` (boolean, 필수)                                                                                                |
| `server_login_googleLogin_processed_failed` `구현`    | P0       | Google 로그인 처리 실패                          | `error_type` (string, 필수)                                                                                                  |
| `server_login_kakaoLogin_processed_succeeded` `구현`  | P0       | Kakao 로그인 처리 성공(KNK-721)                  | `is_new_user` (boolean, 필수)                                                                                                |
| `server_login_kakaoLogin_processed_failed` `구현`     | P0       | Kakao 로그인 처리 실패(KNK-721)                  | `error_type` (string, 필수)                                                                                                  |
| `server_link_socialLink_processed_succeeded` `구현`   | P1       | 계정 연동 처리 성공(KNK-739)                     | `provider` (string, 필수, `google`, `kakao`)                                                                               |
| `server_link_socialLink_processed_failed` `구현`      | P1       | 계정 연동 처리 실패(KNK-739)                     | `provider` (string, 필수), `error_type` (string, 필수)                                                                      |
| `server_login_migration_processed_succeeded` `구현`   | P0       | 마이그레이션 처리 완료(부분 성공 포함)           | `migrated_story_count`, `migrated_chat_count`, `already_owned_count`, `conflict_count`, `not_found_count` (number, 필수) |
| `server_login_migration_processed_failed` `구현`      | P0       | 마이그레이션 요청 자체 실패(400 등)              | `error_type` (string, 필수)                                                                                                  |

**결정 기록, 서버 로그인 이벤트는 provider별 이름을 유지한다(2026-07-31, KNK-721).** `server_login_googleLogin_processed_*`는 이미 운영에서 발행 중이다(서버 `ServerAnalytics` 구현, 통합 테스트가 이름을 검증하고, 당시 운영 user-data의 `MANYAK_ANALYTICS_AMPLITUDE_ENABLED=true` 설정과 Amplitude 적재를 확인한 기록, 2026-07-31). 따라서 `server_login_socialLogin_*` + `provider` 프로퍼티로의 개명은 지표 이력 단절 또는 전환기 이중 발행(dual-write), 대시보드 이전을 요구해 기각한다. 카카오는 `server_login_kakaoLogin_processed_*`를 새로 추가하고 고유 프로퍼티는 Google과 동일하게 둔다. 전체 로그인 성공률, 전환은 두 이벤트 합산 차트로, provider 비교는 이벤트별 시리즈로 본다. 클라이언트 버튼 클릭도 같은 구조이다(`client_login_googleButton_clicked`, `client_login_kakaoButton_clicked`, 명명 규칙 `client_{화면}_{요소}_{동작}` 유지).

**서버 `processed_failed`는 백엔드에 로그인 요청이 도달한 이후의 실패만 센다.** 토큰 교환 실패(`invalid_client`), 카카오 OIDC 비활성, redirect URI 불일치 같은 OAuth 콜백 단계 실패는 백엔드 호출 전에 끝나므로 서버 이벤트에 잡히지 않는다, 콜백 단계에서 로그인이 전면 실패해도 서버 실패율은 정상으로 보인다. 이 사각지대는 `client_login_oauthError_shown`(NextAuth가 `error` 쿼리와 함께 `/login`으로 복귀시키는 시점에 발행, [4-4-1 소셜 인증과 가입](../spec/ACCOUNT/CLIENT/WEB/4-4-EXECUTION.md#4-4-1-소셜-인증과-가입))이 커버한다. 웹은 소셜 인증(`POST /auth/social/{provider}`)을 Auth.js `signIn` 콜백에서 호출하므로 이 호출의 실패는 `error_code` `AccessDenied`로 기록된다. 카카오 로그인 릴리스 검수는 서버 실패율과 함께 이 이벤트가 0건에 가깝게 유지되는지 확인하고, 지속 발생 시 콘솔 설정(OIDC 토글, 리다이렉트 URI, 클라이언트 시크릿)을 점검한다.

- `is_new_user`는 find-or-create에서 신규 생성이면 `true`이다.
- 마이그레이션 카운트는 스토리+채팅 합산이 제출 총수와 일치해야 한다(정합 검증용). 제출 배열이 스토리, 채팅 모두 비면 이벤트를 발행하지 않는다(0건 노이즈 방지).
- 로그아웃은 서버가 refresh를 폐기하지만 분석은 `client_account_logoutButton_clicked` 하나로 충분해 별도 `server_*`를 두지 않는다. 프론트엔드는 이 이벤트를 옛 식별자로 enqueue한 뒤 식별자를 분리한다, 웹은 `setUserId(null)` → `reset()`, Android는 이벤트 발행 차단 → `setUserId(null)` → 앱 UUID 재발급, 영속화 → `setDeviceId(새 UUID)`이고 iOS도 같은 순서이다(§2). 순서가 바뀌면 로그아웃 행동이 다음 익명 사용자에게 귀속되거나 새 기기가 이전 사용자와 연결될 수 있다.
- `client_account_loginButton_clicked`는 게스트가 마이 페이지에서 로그인 화면으로 이동한 유입을 구분한다. 로그인 화면 진입 자체는 `client_login_viewed`로 측정한다.
- 계정 연동(KNK-740)의 클라이언트 이벤트는 시도 시점(`client_account_linkAccountButton_clicked`) 하나뿐이다. 성공, 실패는 서버가 `server_link_socialLink_processed_*`로 이미 잡고 있어 중복이며, 클라이언트에서 결과를 다시 보내면 재인증, 연동 2단계를 한 시도로 세기 어려워진다. 이 이벤트는 인앱 브라우저 차단으로 플로우가 시작되지 않은 경우에도 발화해 차단 빈도를 함께 측정한다. 링크 코드는 비밀값이라 어떤 이벤트에도 싣지 않는다(§6 관측 금지 규칙).

<br>

### 4-2-9 이프, `구현`

이프 적립 인터랙션과 이프 부족 거절(402) 신호이다. 소모, 환불 자체는 이벤트가 아니라 이프 원장(`credit_transactions`)이 정본이고([이프 처리 흐름](../spec/PAYMENT/BACKEND/4-1-PIPELINES.md)), 분석 이벤트는 사용자 행동과 전환 신호만 수집한다.

| 이벤트                                           | 우선순위 | 발생 시점                                                                        | 고유 프로퍼티                                                                                                  |
| ------------------------------------------------ | -------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `client_account_attendanceButton_clicked`        | P1       | 출석체크 클릭. 버튼은 KNK-1092에서 마이 페이지 → 이프 충전(`/my/credits`)의 무료 충전 탭으로 옮겼고, 같은 행동이라 이벤트 이름은 그대로 둔다(대시보드 연속성) | 없음                                                                                                           |
| `client_invite_viewed`                           | P1       | 친구 초대 페이지(`/my/invite`) 진입                                              | 없음                                                                                                           |
| `client_invite_copyButton_clicked`               | P1       | 친구 초대 페이지 초대 코드 복사 클릭(KNK-567, 복사 대상이 링크에서 코드로 변경) | 없음                                                                                                           |
| `client_invite_kakaoShareButton_clicked`         | P1       | 친구 초대 페이지 카카오톡 공유 클릭                                              | 없음                                                                                                           |
| `client_invite_codeInput_submitted`              | P1       | 초대 코드 제출(`POST /users/me/invite/redeem` 호출, KNK-567)                     | `source` (string, 필수: `invite_page` / `onboarding`)                                                          |
| `client_invite_codeInput_succeeded`              | P0       | 초대 코드 제출 성공, 양측 적립(KNK-567, 초대 전환의 종점)                       | `source` (동일)                                                                                                |
| `client_invite_codeInput_failed`                 | P1       | 초대 코드 제출 실패(KNK-567)                                                     | `source` (동일), `error_type` (string, 필수: `not_found` / `self_code` / `already_redeemed` / `network` / `server`)       |
| `client_inviteOnboarding_shown`                  | P1       | 신규 가입 온보딩의 초대 코드 모달 바텀 시트 노출(KNK-567, 1045)                   | 없음                                                                                                           |
| `client_inviteOnboarding_skipped`                | P1       | 초대 코드 스텝 건너뛰기, "닫기" 버튼, 배경 탭, ESC 공통(KNK-567, 1045)           | 없음                                                                                                           |
| `server_credit_earn_processed_succeeded`         | P1       | 적립 처리 성공. `amount`와 한도는 서버 정책을 기준으로 하며 이벤트 명세에 수치를 고정하지 않음                   | `reason` (string, 필수: `signup` / `invite` / `attendance`), `amount` (number, 필수), `balance` (number, 필수) |
| `client_creditShortageDialog_shown`              | P0       | 회원 이프 부족 안내 노출. 화면에 머문 경우(선검사, 채팅 402) 바텀 시트(KNK-1844), 제작 탭으로 떠난 뒤 확정된 완성 402는 토스트. 이벤트 이름은 하위 호환을 위해 유지(KNK-1045) | `trigger` (string, 필수: `story_create` / `chat_turn`)                                                          |
| `client_creditShortageDialog_chargeButton_clicked` | P1     | 이프 부족 시트의 "이프 충전하기" 클릭(KNK-1844) | `trigger` (동일) |
| `client_creditShortageDialog_attendanceButton_clicked` | P1 | 이프 부족 시트의 "출석 체크하기" 클릭(KNK-1844). 이프 충전 무료 충전 탭의 출석 버튼(`client_account_attendanceButton_clicked`)과 구분 | `trigger` (동일) |

- `creditShortageDialog` 노출은 회원 잔액 부족으로 유료 동작이 중단된 시점을 기록한다. 이프 충전과 재시도 전환을 분석할 때 사용한다.
- `trigger=story_create`는 웹만 제작 탭으로 떠난 뒤 확정된 완성 402의 토스트에서도 보낸다. Android와 iOS는 추가 정보 단계의 선검사가 시트를 열 때만 보낸다. iOS는 제출 뒤 확정된 완성 402를 "스토리를 완성하지 못했어요" 일반 실패로 보이고 이 이벤트를 보내지 않는다(2026-12-05 각 저장소 `origin/dev` 확인, [PAYMENT iOS 2-2-2](../spec/PAYMENT/CLIENT/IOS/2-2-REQUIREMENTS.md#2-2-2-부족-안내와-수명)). 앱의 제작 이프 부족 수는 선검사를 통과한 뒤 서버가 거절한 경우를 세지 않는다.
- **폐기(2026-09-19).** `client_guestLimitDialog_shown`, `client_guestLimitDialog_loginButton_clicked`, `client_guestLimitDialog_dismissed`는 웹 게스트 제작, 채팅 체험이 신규 경로에서 사라지면서 더 이상 발화하지 않는다(코드 정의도 제거). 이전 시계열은 대시보드에 남지만 새 값은 들어오지 않는다. 게스트가 보호 기능(제작, 채팅)에서 보는 로그인 필요 바텀 시트와 로그인 직후 필수 동의 시트는 별도 이벤트를 두지 않는다, 가입 전환은 `client_login_*`, `client_loginContinue_*`와 서버 로그인 이벤트로, 동의 완료는 서버 기록으로 본다. 로그인 필요 시트 노출 이벤트 추가 여부는 후속 결정 사항이다.
- 웹 게스트가 생성 요청과 제작 진입 전에 로그인 필요 시트를 받는 현재 경로([W-053](../spec/ACCOUNT/CLIENT/WEB/DECISIONS.md#w-053))에서도 위 한도 이벤트 3개는 재도입하지 않는다. 게스트 이용 동의는 2026-12-14(KNK-2473)에 웹에서 없앴다.
- 회원 이프 부족은 KNK-1045부터 토스트만 표시하다가 KNK-1844부터 화면에 머문 경우 바텀 시트로 안내한다. `client_creditShortageDialog_*` 이름은 시계열을 끊지 않기 위해 유지하고 `trigger`는 실제 유료 동작인 `story_create`, `chat_turn`만 허용한다. KNK-1045 전 다이얼로그의 출석 버튼 이벤트 이름(`attendanceButton_clicked`)은 다시 쓰고, 친구 초대 버튼(`earnButton_clicked`)과 닫기(`dismissed`)는 재도입하지 않는다.
- 초대 이벤트는 원래 마이 페이지 복사 버튼 기준으로 `client_account_inviteLinkButton_clicked` 하나였으나, 친구 초대가 전용 페이지(`/my/invite`)로 분리되며 화면 관례에 맞춰 `client_invite_*` 3개로 대체했다. 초대 방식 개편(KNK-567, 링크 어트리뷰션 → 코드 입력, [이프 처리 흐름](../spec/PAYMENT/BACKEND/4-1-PIPELINES.md) 결정 기록)으로 코드 입력 3종(`codeInput_*`)과 온보딩 2종(`inviteOnboarding_*`)을 추가하고, 복사 버튼의 복사 대상을 링크에서 코드로 재정의했다.
- `client_invite_codeInput_failed`의 `error_type`은 redeem 오류 계약의 사유(404 `not_found`, 409 `INVITE_SELF_CODE` → `self_code`, 409 `INVITE_ALREADY_REDEEMED` → `already_redeemed`)와 네트워크 실패를 구분하고, 앱은 그 밖의 서버 실패를 `server`로 보낸다, 링크 방식과 달리 코드 입력은 타이핑 실패가 전환 손실의 주 요인이라 실패 사유 분포가 개편 효과 판정의 핵심 지표이다.
- 적립 이벤트는 계정 화면이 아니라 서버 기능 도메인 기준이라 `server_credit_earn_*`으로 두고(가입은 로그인, 출석은 마이 페이지, 초대는 코드 입력(redeem)에서 발생, KNK-567 전에는 로그인에서 발생) 사유를 `reason`으로 구분한다.
- 적립 실패는 별도 이벤트 없이 서버 오류 관측(운영 로그, Sentry)으로 추적한다(멱등 재요청은 실패가 아니라 `rewarded: false` 성공).

<br>

### 4-2-10 일반 제작, 스토리 수정, `계획`

[일반 제작 폼](../spec/STORY/CLIENT/3-3-LAYOUT.md#3-3-4-일반-제작과-수정-폼)과 스토리 수정의 이벤트이다. AI 생성이 없고 검수 판정은 서버가 비동기로 처리하므로, 클라이언트 계측은 등록 요청 접수까지 본다.

| 이벤트                                     | 우선순위 | 발생 시점                 | 고유 프로퍼티                                                                                 |
| ------------------------------------------ | -------- | ------------------------- | --------------------------------------------------------------------------------------------- |
| `client_storyCreate_methodOption_selected` | P1       | 제작 방식 선택(간편/일반) | `method` (string, 필수: `simple` / `general`)                                                 |
| `client_generalCreate_viewed`              | P1       | 일반 제작 폼 진입(회원 게이트 통과 후) | 없음                                                                                          |
| `client_generalCreate_completed`           | P1       | 일반 제작 등록 요청 접수(202) | `submission_id` (string, 필수), `start_setting_count`, `ending_count`, `main_event_count`, `image_count` (number, 필수). `image_count`는 커버와 주변 인물 이미지 수의 합 |
| `client_generalCreate_registerError_shown` | P1       | 등록 실패 토스트 표시     | `status` (number, 필수: HTTP 상태, 응답이 없거나 요청 전 실패는 0)                              |
| `client_generalCreate_reviewResult_shown`  | P1       | 접수 뒤 검수 결과 안내(승인은 채팅방 이동 직전) | `submission_id` (string, 필수), `result` (string, 필수: `approved` / `rejected` / `failed` / `timeout`. `timeout`은 화면의 기다림 상한 60초 초과) |
| `client_storyEdit_viewed`                  | P1       | 수정 화면 진입            | `story_id` (string, 필수)                                                                     |
| `client_storyEdit_completed`               | P1       | 수정 저장 접수(검수 제출 202 또는 공개 범위만 바꿔 즉시 반영 200) | `story_id` (string, 필수)                                                                     |

- 웹은 제작 FAB로 들어오는 제작 방식 선택 화면에서 선택지를 누를 때 `client_storyCreate_methodOption_selected`를 발화한다. `client_storyList_createButton_clicked`는 FAB를 눌러 선택 화면으로 이동하는 시점에 그대로 발화하므로 제작 시작률의 분자는 바뀌지 않는다.
- iOS는 보낼 수정 필드가 없는 저장(표지만 지웠거나 서버가 그대로 두는 값만 바꿈)도 수정을 닫으며 `client_storyEdit_completed`로 센다. 이때 스토리 수정 요청은 보내지 않고 표지 삭제 요청만 보낼 수 있다.
- 간편 제작 퍼널 이벤트(`client_storyCreate_*`)는 방식 선택 이후의 간편 경로에서만 발생한다. 일반 제작 완료율은 `generalCreate_viewed → completed`로 계산한다.
- 일반 제작 등록은 검수 제출본만 만들어 접수 시점에 스토리 ID가 없으므로 `completed`는 `submission_id`를 싣고, 반려 뒤 재제출도 접수마다 발화한다. 검수 통과 여부는 `reviewResult_shown`의 `result`로 본다. 장르 이름은 직접 입력한 키워드가 섞여 사용자 입력 원문이 되므로 보내지 않는다([§7](#7-개인정보와-원문-수집-원칙)).

<br>

### 4-2-11 법적 고지

이용약관, 개인정보 처리방침 화면의 진입 이벤트이다. 유입 경로 분석용 저우선 계측이다.

| 이벤트                  | 우선순위 | 발생 시점                   | 고유 프로퍼티 |
| ----------------------- | -------- | --------------------------- | ------------- |
| `client_terms_viewed`   | P2       | 이용약관 화면 진입          | 없음          |
| `client_privacy_viewed` | P2       | 개인정보 처리방침 화면 진입 | 없음          |

<br>

### 4-2-12 인앱 브라우저 대응

[웹 인앱 로그인 계약](../spec/ACCOUNT/CLIENT/WEB/3-2-INTERACTION-FLOWS.md#3-2-3-팝업과-계정-연동)의 관측 이벤트이다. 인앱 로그인은 일반 로그인 화면과 Google 팝업 또는 같은 탭의 Kakao 로그인을 사용하며, 전환은 기존 provider 버튼 클릭과 서버 로그인 성공 이벤트로 확인한다. 화면 횡단 전역 동작이므로 screenName 자리에 `inappBrowser`를 쓴다.

| 이벤트 | 우선순위 | 발생 시점 | 고유 프로퍼티 |
| --- | --- | --- | --- |
| `client_inappBrowser_detected` | P1 | 인앱 브라우저 UA 감지 | `app` (string, 필수: `kakaotalk` / `instagram` / `threads`) |

- 인앱 유입량은 `detected`의 `app` 분포로 확인한다. 토큰과 공유 식별자는 분석 이벤트나 Sentry에 넣지 않는다.
- **폐기(2026-10-19).** `client_inappBrowser_escapeAttempted`, `client_inappBrowser_bannerShown`, `client_loginContinue_viewed`, `client_loginContinue_loginButton_clicked`는 로그인 핸드오프의 외부 전환 안내와 랜딩이 없어지면서 더 이상 발화하지 않는다(코드 정의도 제거). 이전 시계열은 과거 핸드오프 경로 분석용이다.

**종료된 핸드오프 생성 이벤트와 과거 퍼널 해석**

`client_inappBrowser_loginHandoffCreated`는 발행이 종료되어 활성 이벤트 타입과 위 계약에서 제외한다. 과거 속성은 `app`과 비밀 코드와 별개인 분석용 `handoff_id`였다. 기존 Amplitude 차트의 이 이벤트는 과거 경로 분석용이며, 신규 경로 배포 뒤 0건은 로그인 장애를 뜻하지 않는다. 생성 이벤트가 시작점인 차트로 현재 로그인 전환율을 판단하지 않는다.

과거 핸드오프는 인앱과 외부 브라우저의 `device_id`가 달랐다. 전환 URL에 UTM 6종을 실어 유입 귀속을 유지했지만 같은 사용자가 두 명으로 집계될 수 있다. 새 로그인에는 핸드오프 URL이나 캠페인 파라미터를 조립하지 않는다.

과거 랜딩 이벤트 2종에는 `handoff_id`가 없어 생성부터 외부 랜딩까지 사용자 또는 ID로 이어지지 않는 갭이 있다. 따라서 과거 핸드오프 퍼널의 0%를 실제 로그인 실패율로 읽지 않는다. Kakao 같은 탭 로그인과 신규 Google 팝업은 핸드오프 생성 퍼널을 거치지 않는다.

- 게스트 체험 이중 사용 규모 판단을 위한 공통 프로퍼티 `in_app_browser` 추가 검토는 별도 후속 사항이다. 이번 핸드오프 생성 이벤트 폐기는 이 프로퍼티를 추가하지 않는다.

<br>

### 4-2-13 서비스 안내, `폐기`

서비스 안내 화면의 진입 이벤트였다. 서비스 안내를 없애며 두 플랫폼 모두 보내지 않는다([C-024](../spec/ACCOUNT/CLIENT/DECISIONS.md#c-024)). 과거 데이터 해석을 위해 정의를 남긴다.

| 이벤트                      | 우선순위 | 발생 시점             | 고유 프로퍼티 |
| --------------------------- | -------- | --------------------- | ------------- |
| `client_serviceInfo_viewed` | P2       | 서비스 안내 화면 진입 | 없음          |

<br>

### 4-2-14 채팅 공유, `구현`

채팅 공유 열람 화면([3-2-3 공유본 열람](../spec/CHAT/CLIENT/3-2-INTERACTION-FLOWS.md#3-2-3-공유본-열람))의 이벤트이다. 발급 클릭은 채팅 화면 이벤트(§4-2-6의 `client_chat_shareButton_clicked`)가 담당하고, 여기서는 링크를 받은 사람의 열람과 전환만 수집한다.

| 이벤트                               | 우선순위 | 발생 시점                        | 고유 프로퍼티             |
| ------------------------------------ | -------- | -------------------------------- | ------------------------- |
| `client_chatShare_viewed`            | P1       | 채팅 공유 열람 화면 진입         | `story_id` (string, 필수) |
| `client_chatShare_ctaButton_clicked` | P1       | 열람 화면 하단 CTA 버튼 클릭     | `story_id` (string, 필수) |
| `client_chatShare_characterImage_clicked` | P2 | 열람 화면 인물 이미지 클릭(이미지 뷰어 열기) | `story_id` (string, 필수) |

- **공유 식별자(`shareId`)는 이벤트, Sentry에 넣지 않는다.** `shareId`는 곧 열람 토큰이라([채팅 공유 계약](../spec/CHAT/BACKEND/4-2-CONTRACT.md#4-2-9-공유-발급)) 관측 저장소에 실으면 접근 권한이 새는 경로가 된다. 페이지뷰 자동수집, Sentry가 남기는 URL도 `/share/{shareId}` 경로는 식별자 구간을 마스킹한다.
- 열람 화면은 원본 `chat_id`도 알 수 없으므로(응답에 비노출) `chat_id` 공통 프로퍼티 대신 `story_id`만 보낸다.
- CTA 클릭은 공유 링크가 신규 유입으로 이어졌는지를 보는 지표이다. 열람 대비 클릭(`client_chatShare_viewed` 수 대비 `client_chatShare_ctaButton_clicked` 수)이 공유 열람 화면의 전환율이다.
- 발급 대비 열람 비율은 건수 집계(`client_chat_shareButton_clicked` 수 대비 `client_chatShare_viewed` 수, 필요 시 `story_id` 단위)로 관찰한다. 공유 건별 정밀 조인이 필요해지면 과거 로그인 핸드오프의 `handoff_id`(§4-2-12)처럼 비밀 토큰과 분리된 분석용 ID를 서버가 발급해 추가한다.

<br>

### 4-2-15 안드로이드 앱 보강 이벤트, `구현`(KNK-1178)

앱은 공통 카탈로그를 그대로 재사용한다(§3-3-6 원칙). 아래는 **앱에만 있는 화면, 동작**이라 카탈로그에 없던 이벤트이고, 이름, 프로퍼티 규칙은 §3-1을 따른다. 웹에 같은 화면이 생기면 같은 이름을 쓴다. iOS 앱도 이 절의 이벤트를 같은 이름과 프로퍼티로 보내는 것을 원칙으로 하며 비적용 범위는 §4-2-16을 따른다.

**기존 화면 보강**, 목록 카드 옵션, 삭제, 조회 실패는 앱이 먼저 계측한 동작이다(웹은 KNK-1186으로 카드 옵션 다이얼로그가 생겼지만 옵션, 삭제 이벤트는 아직 후속, §4-2-16). 시작 설정 선택은 앱 스토리 상세에만 있는 UX이다.

| 이벤트                                      | 우선순위 | 발생 시점                                          | 고유 프로퍼티                                            |
| ------------------------------------------- | -------- | -------------------------------------------------- | -------------------------------------------------------- |
| `client_storyList_storyOptions_opened`      | P2       | 스튜디오 카드 길게 누르기, 더보기로 옵션 시트 열기. iOS는 내 스토리 카드만 | `story_id` (string, 필수)                                |
| `client_storyList_story_deleted`            | P1       | 삭제 확인 뒤 삭제 요청 성공                         | `story_id` (string, 필수)                                |
| `client_storyList_loadError_shown`          | P1       | 홈, 스튜디오 목록 조회 실패 화면 노출                | `section` (string, 필수: `original` / `created`)         |
| `client_storyDetail_startSetting_selected`  | P1       | 시작 설정(프롤로그 분기) 선택                       | `story_id` (string, 필수), `start_setting_id` (string, 필수) |
| `client_storyDetail_story_deleted`          | P1       | 헤더 메뉴 → 삭제 확인 뒤 삭제 요청 성공             | `story_id` (string, 필수)                                |
| `client_chatList_chatOptions_opened`        | P2       | 채팅 카드 옵션 시트 열기. Android는 길게 누르기, iOS는 더보기와 길게 누르기 | `chat_id` (string, 필수)                                 |
| `client_chatList_chat_deleted`              | P1       | 삭제 확인 뒤 삭제 요청 성공                         | `chat_id` (string, 필수)                                 |
| `client_chatList_loadError_shown`           | P1       | 채팅 목록 조회 실패 화면 노출                       | 없음                                                     |
| `client_account_creditChargeButton_clicked` | P1       | 마이 이프 카드에서 충전 화면 진입                   | 없음                                                     |
| `client_invite_shareButton_clicked`         | P1       | 시스템 공유 시트 열기(웹 `kakaoShareButton`의 앱 대응) | 없음                                                  |

`client_storyList_viewed`는 앱에서 `section`(선택, `original` / `created`)을 함께 보낸다. 앱은 홈 탭과 스튜디오 탭이 별도 화면이라 진입을 구분해야 하고, 웹은 `/`만 발화하므로 보내지 않는다. 이 프로퍼티는 웹 계약을 바꾸지 않는 선택 확장이다.

**신고 시트**, 스토리 상세, 스튜디오, 채팅 목록, 채팅방 네 화면이 시트 하나(앱 `StoryReportController`, 웹 `story-report-sheet`)를 공유하므로 화면별 이벤트를 만들지 않고 `source`로 구분한다. `screen_name`은 네 화면 모두 `report`이다. **웹도 같은 이름, 프로퍼티로 발화한다**(KNK-1186).

| 이벤트                        | 우선순위 | 발생 시점               | 고유 프로퍼티                                                                                                        |
| ----------------------------- | -------- | ----------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `client_report_sheet_opened`  | P1       | 신고 시트 열기          | `target_type` (string, 필수: `story` / `chat`), `target_id` (string, 필수), `source` (string, 필수: `storyDetail` / `studio` / `chatList` / `chat`) |
| `client_report_submitted`     | P0       | 신고 제출 요청 전송     | `target_type`, `target_id`, `reason` (string, 필수: `StoryReportReason`), `has_detail` (boolean, 필수)               |
| `client_report_failed`        | P1       | 신고 제출 실패 안내 노출 | `target_type`, `error_type` (string, 필수: `DomainError` 종류)                                                       |

상세 본문은 자유 입력이라 싣지 않고 `has_detail`만 보낸다(§7).

**이프 충전**, 웹은 `/my/credits` 라우트가 있으나 이벤트가 없다. 출석 버튼이 웹은 마이(`client_account_attendanceButton_clicked`), 앱은 충전 화면에 있어 `screen_name`이 달라지므로 앱은 아래 이름을 쓴다.

| 이벤트                                       | 우선순위 | 발생 시점                | 고유 프로퍼티                                    |
| -------------------------------------------- | -------- | ------------------------ | ------------------------------------------------ |
| `client_creditCharge_viewed`                 | P1       | 충전 화면 진입           | 없음                                             |
| `client_creditCharge_attendanceButton_clicked` | P0     | 출석(이프 받기) 클릭     | 없음                                             |
| `client_creditCharge_tab_selected`           | P2       | 구매 / 무료 충전 / 내역 탭 전환 | `tab` (string, 필수: `purchase` / `free` / `history`) |

구매 탭의 결제와 적립 이벤트는 §4-2-22가 정한다.

**회원 탈퇴**, 웹은 `/my/account-deletion` 라우트가 있으나 이벤트가 없다.

| 이벤트                         | 우선순위 | 발생 시점                       | 고유 프로퍼티 |
| ------------------------------ | -------- | ------------------------------- | ------------- |
| `client_withdrawal_viewed`     | P1       | 탈퇴 화면 진입                  | 없음          |
| `client_withdrawal_completed`  | P0       | 탈퇴 요청 성공(세션 종료 직전)  | 없음          |

`client_withdrawal_completed`는 **사용자 식별자 해제보다 먼저** 전송해야 탈퇴가 그 사용자에게 귀속된다(§2).

<br>

### 4-2-16 플랫폼 적용 범위와 웹 후속 작업, 앱 `구현`, 웹 후속 `계획`(KNK-1178)

앱의 출석 이벤트는 `client_account_attendanceButton_clicked` 대신 `client_creditCharge_attendanceButton_clicked`를 사용한다. 현재 웹 전용 그룹은 아래 표를 따른다. 종료된 `client_guestLimitDialog_*` 3개, `client_inappBrowser_loginHandoffCreated`와 §4-2-12의 폐기 이벤트 4개는 제외한다. 화면별 대응은 [3-3 관측](../platform/CLIENT/ANDROID/3-EXECUTION.md#3-3-관측)이, 이벤트별 적용 표시는 노션 `페이지별 로깅 데이터 정리`가 소유한다.

**앱 비적용(웹 전용) 5개**, 앱에 해당 화면, 상태가 없다.

| 그룹                | 이벤트                                                                                                                                                            | 사유                          |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| 인앱 브라우저 (1)   | `client_inappBrowser_detected`                                                                                                                                     | 네이티브 앱에 개념 없음       |
| 로그인 유도 (2)     | `client_storyList_loginButton_clicked`, `client_account_loginButton_clicked`                                                                                       | 비로그인 상태 없음            |
| 공유 열람 (2) | `client_chatShare_*` 2개 | 공유 링크 열람은 웹 화면에서 수행 |

웹 전용 5개 중 `client_account_loginButton_clicked`는 iOS 앱도 마이의 로그인 버튼에서 보내고 나머지 4개는 iOS 앱에도 비적용이다. iOS에만 비적용인 것은 이벤트가 아니라 Android 전용 수단에 묶인 유입 귀속 사용자 속성(§2)과 Meta SDK 자동 이벤트(§6-1)이다.

Android도 `client_chat_shareButton_clicked`를 채팅방 메뉴와 목록 카드 옵션의 공유 링크 발급 시점에 기록한다. 일반 입력의 "상황 추가"는 `client_chat_situationInsertButton_clicked`와 `chat_id`를 기록하고, 블럭 모드의 추가는 `client_chat_addBlockButton_clicked`를 사용한다. 두 동작은 별개이며 입력 원문을 보내지 않는다.

**웹 후속 작업**, 앱 보강 이벤트(§4-2-15) 중 웹에 같은 화면, 동작이 있는데 계측이 빠진 항목이다. 웹이 같은 이름으로 따라와야 플랫폼 비교가 된다.

| 항목                                   | 웹 현황                                 | 필요한 작업                                                                                             |
| -------------------------------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 이프 충전 화면                         | `/my/credits` 라우트 있음, 이벤트 없음  | `client_creditCharge_viewed` 추가. 출석 버튼이 충전 화면으로 옮겨지면 `client_creditCharge_attendanceButton_clicked`로 통일 |
| 회원 탈퇴                              | `/my/account-deletion` 있음, 이벤트 없음 | `client_withdrawal_viewed`, `client_withdrawal_completed` 추가                                          |
| 스토리, 채팅 삭제                       | 삭제 기능 있음, 이벤트 없음             | `client_storyList_story_deleted`, `client_storyDetail_story_deleted`, `client_chatList_chat_deleted` 추가 |
| 목록 조회 실패                         | 실패 화면 있음, 이벤트 없음             | `client_storyList_loadError_shown`, `client_chatList_loadError_shown` 추가                              |
| 신고                                   | ~~웹 미구현~~ → 구현(KNK-1186)          | `client_report_*` 3개를 같은 이름으로 발화 중                                                          |
| 시작 설정 선택                         | 웹 미구현(앱 전용 UX)                    | 도입 시 `client_storyDetail_startSetting_selected`                                                       |
| `client_storyList_viewed`의 `section`  | 미전송                                  | 선택 프로퍼티이므로 웹은 유지. `/studio` 진입을 따로 보려면 `created`로 발화                            |

<br>

### 4-2-17 페르소나 생성과 관리, `구현`(KNK-1469)

페르소나 생성과 관리 화면([3-1-1 화면과 진입](../spec/ACCOUNT/CLIENT/3-1-INFORMATION-ARCHITECTURE.md#3-1-1-화면과-진입))의 이벤트이다. 스토리 상세에서의 생성 진입은 `client_storyDetail_personaCreateButton_clicked`(§4-2-4)가, 관리 목록에서의 생성 진입은 `client_personaList_createButton_clicked`가 담당한다.

| 이벤트 | 우선순위 | 발생 시점 | 고유 프로퍼티 |
| --- | --- | --- | --- |
| `client_personaCreate_viewed` | P1 | 페르소나 생성 화면 진입 | 없음 |
| `client_personaCreate_form_submitted` | P1 | "생성하기"를 눌러 입력 검증을 통과하고 생성 요청을 보낼 때 | 없음 |
| `client_personaCreate_completed` | P1 | 생성 응답 201을 받았을 때 | 없음 |
| `client_personaList_viewed` | P1 | 페르소나 관리 목록 진입 | 없음 |
| `client_personaList_createButton_clicked` | P1 | 목록의 "페르소나 추가" 클릭(10개 상한으로 이동하지 않아도 발생) | 없음 |
| `client_personaList_persona_deleted` | P1 | 삭제 확인 뒤 삭제 응답 204를 받았을 때 | 없음 |
| `client_personaEdit_viewed` | P1 | 페르소나 수정 화면 진입 | 없음 |
| `client_personaEdit_form_submitted` | P1 | "저장하기"를 눌러 입력 검증을 통과하고 수정 요청을 보낼 때 | 없음 |
| `client_personaEdit_completed` | P1 | 수정 응답 200을 받았을 때 | 없음 |

- 이름, 성별, 특징은 사용자 입력이라 싣지 않는다([§7](#7-개인정보와-원문-수집-원칙)). 성별 분포 같은 파생 지표가 필요해지면 값이 아니라 집계 형태로 따로 설계한다.
- 페르소나 생성과 수정에는 서버 분석 이벤트가 없어 `completed`로 성공을 본다. `form_submitted` 대비 `completed`가 생성 성공률이고, 실패(10개 상한 409 포함)는 그 차이로 본다.
- 페르소나 사용률은 `client_storyDetail_chatStartButton_clicked`의 `persona_type = persona` 비율로 본다.

<br>

### 4-2-18 앱 안내 배너, `구현`(KNK-1631)

[앱 안내 배너](../ui/WEB/3-3-LAYOUT.md#3-3-1-셸과-공용-요소)의 이벤트이다. 여러 화면에 걸친 전역 동작이므로 screenName 자리에 `appBanner`를 쓴다.

| 이벤트 | 우선순위 | 발생 시점 | 고유 프로퍼티 |
| --- | --- | --- | --- |
| `client_appBanner_shown` | P1 | 배너 표시. 페이지 로드당 1회이며 클라이언트 이동으로는 다시 보내지 않음 | `variant` (string, 필수: `android_inapp` / `android_browser` / `ios_inapp` / `ios_browser`), `destination` (string, Android 변형만: `story` / `home`), `story_id` (string, 스토리 상세일 때만) |
| `client_appBanner_actionButton_clicked` | P1 | 배너 버튼 클릭 | `client_appBanner_shown`과 같음 |
| `client_appBanner_closeButton_clicked` | P2 | 닫기(X) 클릭 | `variant` |
| `client_appBanner_escapeGuide_shown` | P2 | iOS 인앱에서 외부 전환 1.5초 뒤에도 화면이 그대로라 안내 시트를 열 때 | 없음 |

- `escapeGuide_shown`을 `variant = ios_inapp`인 `actionButton_clicked`로 나누면 외부 브라우저 전환 실패율의 대리 지표이다.
- Android에서 앱이 열렸는지 플레이스토어로 갔는지는 웹에서 구분할 수 없다. 배너를 거친 설치는 앱이 플레이스토어 referrer(`utm_source=manyak_web`, `utm_medium=app_banner`)를 `initial_utm_*` 사용자 속성으로 남겨 구분한다(§2).
- iOS 앱은 설치 귀속을 보내지 않으므로 `ios_inapp`, `ios_browser` 배너를 거친 iOS 설치는 앱 쪽 속성으로 구분하지 않는다(§2).

<br>

### 4-2-19 프로필 수정, `구현`(KNK-1148)

[프로필 수정](../spec/ACCOUNT/CLIENT/3-1-INFORMATION-ARCHITECTURE.md#3-1-1-화면과-진입) 화면의 이벤트이다.

| 이벤트 | 우선순위 | 발생 시점 | 고유 프로퍼티 |
| --- | --- | --- | --- |
| `client_profileEdit_viewed` | P1 | 프로필 수정 화면 진입 | 없음 |
| `client_profileEdit_completed` | P1 | 수정 응답 200을 받았을 때 | `nickname_changed` (boolean, 필수), `image_changed` (boolean, 필수) |

- 닉네임과 프리셋 키는 싣지 않는다. 닉네임은 사용자 입력이고([§7](#7-개인정보와-원문-수집-원칙)), 프리셋 분포가 필요해지면 서버 데이터로 본다.
- 프로필 수정에는 서버 분석 이벤트가 없어 `viewed` 대비 `completed`를 수정 완료율로 본다. 409 같은 실패율은 이 두 이벤트로 구분하지 않는다.

<br>

### 4-2-20 신규 가입 온보딩, `구현`(KNK-1892)

Android [신규 가입 온보딩](../spec/STORY/CLIENT/ANDROID/2-2-REQUIREMENTS.md) 화면의 이벤트이다. `screen_name`은 `storyOnboarding`이다. iOS 앱도 같은 이름과 프로퍼티로 보낸다. 웹에 같은 화면이 생기면 같은 이름을 쓴다. `position`은 오리지널 목록 안에서 0부터 센 순번(홈 카드와 같음)이고, `browsed_count`는 이번 진입에서 1초 이상 가운데 둔 서로 다른 스토리 수이다.

| 이벤트 | 우선순위 | 발생 시점 | 고유 프로퍼티 |
| --- | --- | --- | --- |
| `client_storyOnboarding_viewed` | P0 | 온보딩 화면 진입. 상세에서 돌아오거나 구성 변경으로 다시 그려도 다시 보내지 않음 | 없음 |
| `client_storyOnboarding_storyCard_impressed` | P1 | 가운데 카드로 1초 이상 머문 스토리. 진입당 스토리별 1회(처음 보이는 카드 포함) | `story_id` (string, 필수), `position` (number, 필수) |
| `client_storyOnboarding_detailButton_clicked` | P1 | "상세 보기" 또는 가운데 카드 탭 | `story_id` (string, 필수), `position` (number, 필수), `source` (string, 필수: `button` / `card`) |
| `client_storyOnboarding_chatStartButton_clicked` | P0 | "채팅 시작하기" 클릭(채팅 생성 요청 전) | `story_id` (string, 필수), `position` (number, 필수), `browsed_count` (number, 필수) |
| `client_storyOnboarding_chatStartError_shown` | P1 | 채팅 생성 실패 토스트 | `story_id` (string, 필수) |
| `client_storyOnboarding_createButton_clicked` | P0 | "직접 만들기" 클릭 | `browsed_count` (number, 필수) |
| `client_storyOnboarding_loadError_shown` | P1 | 오리지널 목록 조회 실패 화면 노출 | 없음 |
| `client_storyOnboarding_completed` | P0 | 온보딩을 벗어남: 채팅 생성 성공 또는 간편 제작 진입. iOS는 둘러보기를 누르거나 로그인 버튼으로 로그인과 동의를 마쳤을 때도 보냄 | `action` (string, 필수: `chat` / `create`, iOS는 `browse` / `login` 추가), `source` (string, chat 필수: `carousel` / `storyDetail`), `story_id` (string, chat 필수), `chat_id` (string, chat 필수) |

- 버튼 클릭(`chatStartButton_clicked`)과 실제 시작(`completed`의 `action=chat`)을 나눠 채팅 생성 실패와 이탈을 본다. 온보딩 위에서 연 상세의 채팅은 상세의 `client_storyDetail_chatStartButton_clicked`가 클릭을, `completed`(`source=storyDetail`)가 실제 시작을 맡는다.
- `completed`의 `chat_id`로 채팅 활성화 퍼널([5-3-2 채팅 활성화 퍼널](#5-3-2-채팅-활성화-퍼널))의 첫 메시지와 첫 AI 응답을 잇는다. `action=create`는 간편 제작 진입 시점에 보내며, 이후는 스토리 제작 퍼널([5-3-1 스토리 제작 퍼널](#5-3-1-스토리-제작-퍼널))이 이어 본다.
- iOS 온보딩은 가입 직후가 아니라 로그인 전 첫 실행에 한 번 나온다([ACCOUNT iOS I-326](../spec/ACCOUNT/CLIENT/IOS/DECISIONS.md#i-326)). `viewed`부터 로그인까지는 `user_id` 없이 `device_id`로만 센다. 채팅 시작하기와 직접 만들기의 클릭 이벤트는 로그인 전에 누를 때 한 번 보내고 로그인 뒤 이어서 실행할 때 다시 보내지 않는다. 로그인 화면 진입은 `client_login_viewed`로 본다.
- 스와이프마다 보내는 이벤트는 두지 않는다. 스쳐 간 카드까지 세면 둘러본 정도가 부풀려지므로 1초 머문 카드의 노출과 `browsed_count`로 탐색을 본다.

<br>

### 4-2-21 알림 열기, `계획`(KNK-1927)

앱이 푸시나 알림함의 알림을 눌렀을 때 보내는 이벤트이다. `screen_name`은 `notification`이다. iOS 앱은 첫 버전부터 보낸다. Android 앱은 아직 보내지 않는다(2026-12-05 확인: v1.10.0과 `origin/dev`를 포함한 Android 저장소 이력 어디에도 이 이벤트가 없고 v1.7.7 태그도 없다). 웹은 이 이벤트를 보내지 않는다. 웹에서 알림 링크(`deepLink`)를 열면 Amplitude Browser SDK가 `[Amplitude] Page Viewed`에 그 주소의 UTM을 이벤트 속성으로 붙이므로 웹은 그 이벤트로 센다.

| 이벤트 | 우선순위 | 발생 시점 | 고유 프로퍼티 |
| --- | --- | --- | --- |
| `client_notification_opened` | P1 | 푸시를 누른 순간, 또는 알림함에서 항목을 누른 순간. 로그인하지 않았거나 다른 계정의 알림이라 홈으로 이동해도 보냄. `deepLink`가 없거나 UTM이 없으면 보내지 않음 | `utm_source` (string, 필수: `push` / `inbox`), `utm_medium` (string, 필수), `utm_campaign` (string, 필수), `utm_content` (string, 필수), `notification_type` (string, 필수) |

- UTM 네 값은 `deepLink` 쿼리의 값을 디코딩해 그대로 보낸다. 값 규칙은 [NOTIFICATION 4-2-10 푸시 데이터](../spec/NOTIFICATION/BACKEND/4-2-CONTRACT.md#4-2-10-푸시-데이터)의 딥링크 UTM 쿼리이다.
- `notification_type`은 서버가 보낸 `type` 원문(대문자)이며 `utm_content`와 같은 정보이다.
- iOS 앱도 같은 이름과 프로퍼티로 보낸다. 푸시 탭에서는 알림 응답 데이터 최상위의 `deepLink`와 `type` 문자열을 읽는다([NOTIFICATION iOS 4-1-1](../spec/NOTIFICATION/CLIENT/IOS/4-1-CONTRACT.md#4-1-1-서버-계약)).
- 관리자 푸시 열람과 알림함 열람은 웹은 `[Amplitude] Page Viewed`, 앱은 `client_notification_opened`로 센다. Android 앱 열람은 이 이벤트를 처음 보내는 Android 버전의 Play 배포일을 측정 시작일로 두고 그날부터 센다. 그 버전은 아직 없다. iOS 앱은 버전 체계가 Android와 별개이고 첫 버전부터 이 이벤트를 보내므로 첫 출시일부터 센다([ADMIN 2-4 제품 제약](../spec/ADMIN/BACKEND/2-REQUIREMENTS.md#2-4-제품-제약)).

<br>

### 4-2-22 이프 구매, `구현`(KNK-2388)

이프 충전 구매 탭의 스토어 인앱 결제(iOS App Store, Android Google Play)와 서버 구매 적립의 이벤트이다. 웹 결제는 이 정의에 들지 않고 웹은 이 이벤트를 보내지 않는다. `screen_name`은 적립이 화면 밖(앱 시작, 포그라운드 복귀의 재전송)에서 끝나도 `creditCharge`이다.

| 이벤트 | 우선순위 | 발생 시점 | 고유 프로퍼티 |
| --- | --- | --- | --- |
| `client_creditCharge_purchase_requested` | P1 | 구매 탭의 가격 버튼으로 스토어 결제를 시작할 때(결제 시트를 띄우기 직전). 결제가 진행 중이라 무시한 누름과 회원 식별자를 몰라 결제를 시작하지 않은 누름은 보내지 않음 | `product_id` (string, 필수) |
| `client_creditCharge_purchase_requested_succeeded` | P1 | 서버 구매 적립이 200으로 끝나 스토어 거래를 마칠 때. 재시도와 여러 경로가 같은 거래를 함께 기다려도 거래당 한 번 | `product_id` (string, 필수), `source` (string, 필수: `purchase` / `resend`) |
| `client_creditCharge_purchase_requested_failed` | P1 | 결제가 적립 요청 없이 끝났을 때, 또는 결제 뒤 첫 적립 요청이 재시도까지 실패로 끝났을 때. 결제 한 번에 한 번 | `product_id` (string, 필수), `reason` (string, 필수: `canceled` / `pending` / `store_error` / `rejected` / `unconfirmed`) |

- 이름은 §3-1을 따른다. 결제 시작은 스토어와 서버에 처리를 요청하는 행동이라 `requested`이고, 결과는 그 행동의 eventType `succeeded`, `failed`로 붙인다. `completed`는 결과 상태를 붙이지 않는 actionType이라 성공과 실패를 짝으로 둘 수 없다.
- `product_id`는 서버 상품 ID이고 스토어 상품 ID와 같다(예: `if_2000`). 수량과 가격은 이 값으로 서버 상품 목록에서 찾는다.
- 스토어 표시 가격과 통화는 보내지 않는다. 같은 상품도 스토어 국가마다 가격과 통화가 달라 합치면 해석이 어렵고, 통화는 스토어 국가를 드러내 iOS가 위치 문맥을 보내지 않는 규칙(§3-2)과 어긋난다. 매출은 서버 이프 원장과 스토어 판매 보고서가 정본이다.
- 거래 ID, 구매 토큰, 서명된 거래, 결제에 넣는 계정 식별값(App Store `appAccountToken`, Google Play 계정 식별값)은 싣지 않는다. 서명 값과 토큰은 서버에 적립을 요청할 수 있는 값이다.
- `source=purchase`는 이 실행에서 구매 탭이 연 결제의 첫 적립 요청에서 적립된 경우다. 그 요청이 구매 탭을 떠난 뒤 끝나도 같다. `resend`는 그 밖이다: 앱 시작, 포그라운드 복귀, 로그인 회원 변경 때의 미적립 구매 재전송, 승인 대기 뒤 승인된 구매, 앱 밖에서 생긴 구매.
- `reason`: `canceled`는 사용자가 결제 시트를 닫음, `pending`은 보호자 승인 같은 결제 대기(승인되면 `source=resend`의 완료로 이어짐), `store_error`는 스토어가 결제를 실패로 끝냄, `rejected`는 서버가 400으로 거절, `unconfirmed`는 5xx와 응답 유실이 재시도 한도까지 이어졌거나 그 밖의 오류로 적립을 확인하지 못함이다.
- 취소와 승인 대기는 오류가 아니지만 결제를 시작하고 그 시도에서 적립까지 가지 못한 사유라 실패 이벤트의 `reason` 값으로 둔다. §4-2-9의 `client_invite_codeInput_failed`가 사용자 원인과 시스템 원인을 한 실패 이벤트의 값으로 나누는 것과 같다. eventType `canceled`를 따로 두면 결제 한 번의 끝 이벤트가 둘로 갈린다. 오류율은 `reason`이 `store_error`, `rejected`, `unconfirmed`인 것만 센다.
- 실패는 결제를 시작한 흐름에서만 보낸다. 재전송이 실패하면 보내지 않으므로 같은 구매가 복귀마다 다시 실패해도 늘지 않는다. 첫 적립이 실패한 뒤 재전송으로 적립되면 같은 결제에 `failed` 하나와 `source=resend`의 `succeeded` 하나가 남는다.
- 결제 하나의 끝 이벤트는 `succeeded`(`source=purchase`)와 `failed` 중 하나다. 예외는 적립을 요청하는 사이 로그인 회원이 바뀌었거나 로그아웃한 경우로, 끝 이벤트를 보내지 않는다.
- 결제에 넣은 계정 식별값이 지금 로그인 회원과 다르거나 없는 구매는 적립을 요청하지 않고 이벤트도 보내지 않는다. 다른 회원의 구매가 지금 회원의 `user_id`에 붙지 않게 한다. 원래 회원이 돌아와 적립되면 `source=resend`의 완료다.
- Android 대응: 결제 결과 `USER_CANCELED`는 `canceled`, 구매 상태 `PENDING`은 `pending`, 그 밖의 결제 결과 오류는 `store_error`다. 플랫폼별 발화 위치와 재전송 계기는 각 플랫폼 문서가 정한다. iOS는 [PAYMENT iOS 4-4-3](../spec/PAYMENT/CLIENT/IOS/4-4-EXECUTION.md#4-4-3-구매와-적립), Android는 [PAYMENT Android 4-4-3](../spec/PAYMENT/CLIENT/ANDROID/4-4-EXECUTION.md#4-4-3-구매와-재전송)(KNK-2389)이다.

<br>

### 4-3 impression 수집 기준

`impressed`는 특정 item 또는 section이 사용자 화면에 유효하게 노출된 상태를 뜻한다.

| 항목           | 권장 기준                |
| -------------- | ------------------------ |
| 최소 노출 면적 | 컴포넌트 면적의 50% 이상 |
| 최소 노출 시간 | 1초 이상                 |

중복 노출은 동일 item 기준으로 한 번만 수집한다. `동일 session_id + 동일 screenName + 동일 objectName + 동일 item_id` 기준으로 30초 이내 재노출은 중복으로 판단한다. `section_id`, `section_name`, `item_id`는 정밀 계측 도입 시 추가한다.

<br>

### 4-4 전송 예시

```ts
track("client_storyCreate_step_viewed", {
  screen_name: "storyCreate",
  step_name: "keyword",
  step_number: 1,
});
```

```ts
track("client_storyCreate_storylineOption_selected", {
  screen_name: "storyCreate",
  creation_id: simpleCreationId,
  position: selectedIndex,
});
```

생성 성공, 실패처럼 서버 결과를 뜻하는 이벤트는 프론트엔드 `client_*` 이벤트로 쓰지 않는다. 프론트엔드는 `requested` 또는 `submitted` 이벤트를 남기고, 서버 처리 결과는 백엔드가 `server_*` 이벤트로 발행한다.

<br>

### 5 퍼널과 지표

<br>

### 5-1 지표 원칙

MVP 지표는 사용자가 스토리를 만들고 채팅을 이어가는지 확인하는 데 집중한다. 지표 계산의 기준 데이터는 Amplitude 이벤트이다. 장애 원인, latency, token count, AI 실패 코드는 운영 로그와 `ai_call_logs`로 보조 분석한다.

같은 지표를 여러 방식으로 계산하지 않는다. 지표 이름, 계산식, 집계 단위, 제외 조건은 이 문서를 원본으로 삼는다.

<br>

### 5-2 분석 단위

| 분석 단위        | 기준 키       | 사용 지표                            |
| ---------------- | ------------- | ------------------------------------ |
| 익명 사용자      | `device_id`   | 방문, 제작 시작, 전체 활성화         |
| 방문 세션        | `session_id`  | 같은 방문 안의 화면 흐름             |
| 스토리 생성 시도 | `analytics_creation_id` | 생성 성공 후 제작 완료까지의 흐름(현재 조인 가능 구간은 §5-3-1) |
| 채팅 세션        | `chat_id`     | 첫 메시지, 첫 AI 응답, N턴 이상 도달 |
| API 요청         | `request_id`  | 서버 로그, Sentry, AI 호출 상관관계  |

`analytics_creation_id`가 발급되기 전의 `client_storyCreate_viewed`, `client_storyCreate_storyGeneration_requested`는 `device_id`와 `session_id` 순차 기준으로 본다. `creation_id`가 포함된 이벤트부터는 `creation_id`를 고정값으로 둔다.

<br>

### 5-3 핵심 퍼널

<br>

### 5-3-1 스토리 제작 퍼널

```mermaid
flowchart LR
    A["제작 화면 진입"] -->|device_id| B["생성 요청"]
    B -->|device_id| C["생성 성공"]
    C -.->|creation_id 타입 불일치| D["스토리라인 선택"]
    D -.->|완료 이벤트에 creation_id 없음| E["스토리 완성"]
```

점선 구간은 현재 식별자로 일관되게 연결할 수 없는 구간이다. 목표 퍼널과 현재 계산 가능한 지표를 구분한다.

키워드 입력부터 스토리 완성까지의 이탈과 생성 성공률을 측정한다.

| 순서 | 단계            | 이벤트                                                   | 고정값        |
| ---- | --------------- | -------------------------------------------------------- | ------------- |
| 1    | 제작 진입       | `client_storyCreate_viewed`                              | device        |
| 2    | 생성 요청       | `client_storyCreate_storyGeneration_requested`           | device        |
| 3    | 생성 성공       | `server_storyCreate_storyGeneration_processed_succeeded` | `analytics_creation_id` |
| 4    | 스토리라인 선택 | `client_storyCreate_storylineOption_selected`            | `analytics_creation_id` |
| 5    | 제작 완료       | `client_storyCreate_completed`                           | `analytics_creation_id` `계획`, 이벤트에 값이 없어 현재는 조인 불가(§8-7 A2) |

**구간별 현재 조인 가능 여부**, 1~2단계는 `device_id`, `session_id` 순차 기준이라 영향이 없다. **3→4단계(생성 성공 → 스토리라인 선택)는 서버가 Long, 클라이언트가 문자열로 보내 타입이 정렬되지 않아 현재 그대로는 조인되지 않는다**(§8-7 A3). **4→5단계(스토리라인 선택 → 제작 완료)는 완료 이벤트에 값 자체가 없어 조인할 수 없다**(A2). 두 간극이 해소되기 전까지 이 퍼널의 3단계 이후 구간은 `analytics_creation_id` 기준으로 계산할 수 없다.

화면 단계 이탈은 `client_storyCreate_step_viewed`의 `step_name` 순서(`keyword` -> `storylineSelect` -> `additionalInfo` -> `complete`)로 별도 관찰한다. 키워드 단계 안의 카테고리별 이탈(장르 -> 주인공 -> 주변 인물)은 `client_storyCreate_tagCategory_selected`의 `from_category` + `direction=forward`로 관찰한다. 완성 실패율은 `client_storyCreate_completeError_shown`(`client_storyCreate_storyCompletion_requested` 대비), 완성 성공률은 `client_storyCreate_completed`로 본다.

<br>

### 5-3-2 채팅 활성화 퍼널

```mermaid
flowchart LR
    A["채팅 화면 진입"] --> B["첫 메시지 제출"]
    B -->|같은 chat_id| C["첫 AI 응답 성공"]
    C --> D["이후 턴 깊이 분포"]
```

채팅 진입 후 첫 메시지와 첫 AI 응답까지 도달하는지 측정한다.

| 순서 | 단계       | 이벤트                                                       | 고정값    |
| ---- | ---------- | ------------------------------------------------------------ | --------- |
| 1    | 채팅 진입  | `client_chat_viewed`                                         | `chat_id` |
| 2    | 첫 메시지  | `client_chat_messageInput_submitted` where `turn_number = 1` | `chat_id` |
| 3    | 첫 AI 응답 | `server_chat_aiMessage_processed_succeeded`                  | `chat_id` |

대화 깊이는 퍼널이 아니라 `turn_number` 분포로 본다.

<br>

### 5-3-3 전체 활성화 퍼널

```mermaid
flowchart LR
    A["홈 진입"] --> B["제작 시작 클릭"]
    B --> C["스토리 완성"]
    C -.->|device_id 기준 근사| D["첫 메시지 제출"]
    D -->|같은 chat_id| E["AI 응답 성공"]
```

방문자가 스토리를 만들고 실제 대화까지 갔는지 측정한다.

| 순서 | 단계       | 이벤트                                                       | 고정값    |
| ---- | ---------- | ------------------------------------------------------------ | --------- |
| 1    | 메인 방문  | `client_storyList_viewed`                                    | device    |
| 2    | 제작 시작  | `client_storyList_createButton_clicked`                      | device    |
| 3    | 제작 완료  | `client_storyCreate_completed`                               | device    |
| 4    | 첫 메시지  | `client_chat_messageInput_submitted` where `turn_number = 1` | device    |
| 5    | 첫 AI 응답 | `server_chat_aiMessage_processed_succeeded`                  | `chat_id` |

완성과 채팅 생성이 분리돼 3단계에는 `chat_id`가 없다. 3~4단계는 `device_id` 순차 기준으로 근사하고, 4단계 `chat_id`로 5단계를 연결한다.

<br>

### 5-3-4 신규 가입 온보딩 퍼널

```mermaid
flowchart TD
    A["온보딩 진입"] --> B["추천 카드 노출"]
    B --> C{"행동"}
    C -->|바로 시작| D["온보딩 채팅 시작"]
    C -->|상세 보기| E["스토리 상세의 채팅 시작"]
    D --> F["온보딩 완료: chat"]
    E --> F
    F --> G["첫 메시지와 AI 응답"]
    C -->|직접 만들기| H["온보딩 완료: create"]
```

Android는 신규 가입 회원이, iOS는 앱을 처음 연 사용자가 온보딩에서 실제 대화까지 가는지 측정한다. 두 앱은 온보딩 진입의 모집단이 달라 전환율을 직접 비교하지 않는다.

| 순서 | 단계 | 이벤트 | 고정값 |
| ---- | ---- | ---- | ---- |
| 1 | 온보딩 진입 | `client_storyOnboarding_viewed` | device |
| 2 | 스토리 탐색 | `client_storyOnboarding_storyCard_impressed` | device |
| 3 | 채팅 시작 클릭 | `client_storyOnboarding_chatStartButton_clicked` | device |
| 4 | 채팅 생성 | `client_storyOnboarding_completed` where `action = chat` | `chat_id` |
| 5 | 첫 메시지 | `client_chat_messageInput_submitted` where `turn_number = 1` | `chat_id` |
| 6 | 첫 AI 응답 | `server_chat_aiMessage_processed_succeeded` | `chat_id` |

상세를 거친 시작은 3단계 대신 `client_storyOnboarding_detailButton_clicked` → `client_storyDetail_chatStartButton_clicked`를 거친다. 경로 비교는 4단계의 `source`로, 직접 만들기로 빠진 비율은 `completed`의 `action=create`로 본다.

<br>

### 5-4 핵심 지표

| 영역        | 지표                           | 계산식                                                                                                                                                                     |
| ----------- | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 간편 제작 첫 진입 안내 | 안내 시작률 | `client_storyCreate_tutorialStep_viewed`(`stage=keyword`) 수 / `client_storyCreate_tutorialStep_viewed`(`stage=intro`) 수 |
| 스토리 목록 | 스토리 카드 클릭률             | `client_storyList_storyCard_clicked` 수 / `client_storyList_storyCard_impressed` 수                                                                                        |
| 스토리 목록 | 제작 시작률                    | `client_storyList_createButton_clicked` 수 / `client_storyList_viewed` 수                                                                                                  |
| 스토리 제작 | 생성 요청률                    | `client_storyCreate_storyGeneration_requested` 수 / `client_storyCreate_viewed` 수                                                                                         |
| 스토리 제작 | 생성 성공률                    | `server_storyCreate_storyGeneration_processed_succeeded` 수 / `client_storyCreate_storyGeneration_requested` 수                                                            |
| 스토리 제작 | 생성 실패율                    | `server_storyCreate_storyGeneration_processed_failed` 수 / `client_storyCreate_storyGeneration_requested` 수. 이벤트 **수** 기준이라 계산 가능하지만, `analytics_creation_id`로 실패를 개별 시도에 붙이려면 A1, A3가 선행된다                                                               |
| 스토리 제작 | 생성 후 완료율 `계획`          | `client_storyCreate_completed` 수 / `server_storyCreate_storyGeneration_processed_succeeded` 수 (`analytics_creation_id` 기준), **현재 계산 불가**: 완료 이벤트에 값이 없고(§8-7 A2) 서버, 클라이언트 타입도 정렬되지 않았다(A3)                     |
| 스토리 제작 | 완성 실패율                    | `client_storyCreate_completeError_shown` 수 / `client_storyCreate_storyCompletion_requested` 수                                                                            |
| 스토리 제작 | 전체 제작 전환율               | `client_storyCreate_completed` 수 / `client_storyCreate_viewed` 수                                                                                                         |
| 스토리 제작 | 단계별 이탈율                  | `1 - 다음 단계 step_viewed 사용자 수 / 현재 단계 step_viewed 사용자 수`                                                                                                    |
| 스토리 상세 | 상세에서 채팅 시작 전환율      | `client_storyDetail_chatStartButton_clicked` 수 / `client_storyDetail_viewed` 수                                                                                           |
| 채팅 목록   | 채팅 카드 클릭률               | `client_chatList_chatCard_clicked` 수 / `client_chatList_chatCard_impressed` 수                                                                                            |
| 채팅        | 말 거는 비율                   | `client_chat_messageInput_submitted` 사용자 수 where `turn_number = 1` / `client_chat_viewed` 사용자 수                                                                    |
| 채팅        | AI 응답 성공률                 | `server_chat_aiMessage_processed_succeeded` 수 / `client_chat_messageInput_submitted` 수 (`계획`, 재생성 도입 후에는 분자에 `is_regenerated = false` 필터 필수) |
| 채팅        | AI 응답 실패율                 | `server_chat_aiMessage_processed_failed` 수 / `client_chat_messageInput_submitted` 수 (`계획`, 분자에 `is_regenerated = false` 필터 필수)                       |
| 채팅        | 재생성 사용률 `계획` | `client_chat_regenerateButton_clicked` 수 / `is_regenerated = false` `server_chat_aiMessage_processed_succeeded` 수                                                        |
| 채팅        | N턴 이상 도달률                | `turn_number >= N` 채팅 수 / `client_chat_viewed` 채팅 수                                                                                                                  |
| 채팅        | 채팅 로드 실패율               | `client_chat_loadError_shown` 수 / `client_chat_viewed` 수                                                                                                                 |
| 채팅        | 응답 스트리밍 실패율           | `client_chat_streamError_shown` 수 / `client_chat_messageInput_submitted` 수                                                                                               |
| 채팅        | 선택지 사용률                  | `client_chat_choiceOption_selected` 수 / `client_chat_messageInput_submitted` 수                                                                                           |
| 채팅        | 선택지 수정 사용률             | `client_chat_choiceFillButton_clicked` 수 / `client_chat_messageInput_submitted` 수                                                                                        |
| 채팅        | 일반 입력 전환율               | `mode = plain` `client_chat_inputMode_selected` 사용자 수 / `client_chat_viewed` 사용자 수                                                                                 |
| 이프 구매   | 결제 직후 적립 전환율          | `client_creditCharge_purchase_requested_succeeded`(`source = purchase`) 수 / `client_creditCharge_purchase_requested` 수 |
| 이프 구매   | 구매 오류율                    | `client_creditCharge_purchase_requested_failed`(`reason` = `store_error`, `rejected`, `unconfirmed`) 수 / `client_creditCharge_purchase_requested` 수. 뒤늦게 적립된 수는 `source = resend`로 따로 센다 |
| 피드백      | 피드백 제출률                  | `client_feedback_form_submitted` 사용자 수 / `client_feedback_viewed` 사용자 수                                                                                            |
| 피드백      | 제출 성공률                    | `server_feedback_submission_processed_succeeded` 수 / `client_feedback_form_submitted` 수                                                                                  |
| 피드백      | 제출 실패율                    | `server_feedback_submission_processed_failed` 수 / `client_feedback_form_submitted` 수                                                                                     |
| 전체        | 방문에서 활성화 전환율         | `server_chat_aiMessage_processed_succeeded` 도달 사용자 수 / `client_storyList_viewed` 사용자 수                                                                           |

생성, 응답, 제출 실패 사유는 server 이벤트의 `error_type`(`network`, `validation`, `server`) 분포로 본다.

<br>

### 5-5 운영 지표

운영 지표는 제품 퍼널 지표가 아니라 장애 분석과 성능 관리에 사용한다.

| 영역        | 지표                    | 계산 기준                                                      |
| ----------- | ----------------------- | -------------------------------------------------------------- |
| API         | API 실패율              | `api_request_failed` 수 / 전체 API 요청 수                     |
| 스토리 생성 | 스토리 생성 서버 실패율 | `story_generation_failed` 수 / `story_generation_requested` 수 |
| AI          | AI 호출 성공률          | `ai_call_logs.status = succeeded` 수 / 전체 AI 호출 수         |
| AI          | AI 호출 실패율          | `ai_call_logs.status = failed` 수 / 전체 AI 호출 수            |
| AI          | 기능별 실패율           | `feature`별 실패 수 / `feature`별 전체 호출 수                 |
| AI          | p50, p95 latency        | `ai_call_logs.latency_ms`의 p50, p95                           |
| AI          | 평균 입력 토큰 수       | `input_token_count` 평균                                       |
| AI          | 평균 출력 토큰 수       | `output_token_count` 평균                                      |
| AI          | 재시도율                | `retry_count > 0` 호출 수 / 전체 호출 수                       |
| 채팅        | 채팅 응답 저장 성공률   | `ai_response_saved` 수 / `user_message_saved` 수               |
| 피드백      | 피드백 제출 성공률      | `feedback_delivery_completed` 수 / 피드백 제출 API 요청 수     |

운영 로그 이벤트와 `ai_call_logs` 기록 기준은 `6. 관측 구현`을 따른다.

<br>

### 5-6 계산 주의사항

`server_storyCreate_storyGeneration_processed_failed`는 `analytics_creation_id`가 발급된 스토리 생성 처리 실패만 포함하는 것이 **목표 계약**이다, **현재 구현은 AI 호출, 세션 저장 실패 등 발급 전 실패도 값 없이 발행할 수 있어, `analytics_creation_id` 기준 집계는 그만큼 누락된다**(§8-7 A1). 요청 형식 자체가 깨져 `creation_id`를 만들 수 없는 malformed request는 운영 로그의 `api_request_failed`로만 추적한다.

`client_chat_messageInput_submitted`는 사용자 메시지 전송 시점이다. AI 응답 성공 여부는 `server_chat_aiMessage_processed_succeeded`로 판단한다. 사용자가 메시지를 보냈지만 AI 응답이 실패한 경우 말 거는 비율에는 포함되고 AI 응답 성공률에는 포함되지 않는다.

`client_chat_choiceOption_selected`는 선택지 사용 행동이다. 선택지가 표시된 횟수 대비 선택률은 MVP 범위에 포함하지 않는다. MVP에서는 메시지 전송 수 대비 선택지 선택 수로 선택지 사용률을 본다.

<br>

### 6 관측 구현

<br>

### 6-1 도구별 역할

| 도구             | 역할                 | MVP 적용 범위                                              |
| ---------------- | -------------------- | ---------------------------------------------------------- |
| Amplitude        | 사용자 행동 분석     | 퍼널, 전환율, 이탈율, 선택지 사용률                        |
| Meta 픽셀        | 광고 전환 신호       | `PageView`, `StorylinesGenerated`, `StoryCompiled`, `StartTrial`, Meta 캠페인 학습, 성과 측정(KNK-616) |
| Android Meta SDK | 앱 설치 광고 전환 신호 | 자동 로깅되는 앱 설치와 앱 실행(`fb_mobile_activate_app`) 이벤트와 광고 식별자(AAID), 앱 설치 캠페인 성과 측정(KNK-1718). 앱이 직접 정의한 이벤트는 보내지 않음 |
| 브라우저 Sentry  | 웹 프론트엔드 오류 분석 | 렌더링 오류, 라우트 오류, API 실패, 사용자 행동 breadcrumb |
| Android Crashlytics | Android 앱 오류 분석 | Kotlin/JVM fatal, non-fatal, API 30+ ANR, 수동 화면, P0 행동 로그. API 24~29 ANR, NDK는 초기 범위 밖([3-3 관측](../platform/CLIENT/ANDROID/3-EXECUTION.md#3-3-관측)) |
| iOS Crashlytics | iOS 앱 오류 분석 | 처리되지 않은 크래시, 예상하지 못한 네트워크, 파싱, 5xx non-fatal, 수동 화면, P0 행동 로그. 앱 멈춤(hang)의 수집 범위는 미확인([3-5 관측](../platform/CLIENT/IOS/3-EXECUTION.md#3-5-관측)) |
| 서버 분석 이벤트 | 퍼널 결과 계측       | 생성 성공, 실패, AI 응답 성공, 실패, 피드백 제출 성공, 실패   |
| 서버 Sentry      | 백엔드 예외 분석     | API 예외, AI 호출 실패, DB 오류, 외부 연동 실패            |
| 관측 서버(OpenSearch, Prometheus) | 운영 로그와 지표 | API 요청 로그, 주요 비즈니스 이벤트, latency, status       |
| AI Sentry        | AI 서비스 오류 분석  | provider 오류, timeout, 파싱 실패, schema 검증 실패        |
| `ai_call_logs`   | AI 호출 이력         | 스토리라인 생성, 스토리 생성, 채팅 응답, 선택지 생성       |
| Langfuse         | AI LLM 트레이싱      | 정상, 실패 LLM 호출의 프롬프트, 응답 원문, 토큰, 지연, AI 프로덕션 활성. 선호 신호 결합은 `계획` |

Amplitude 이벤트 수를 제품 지표 계산의 기준으로 사용한다. Sentry, Crashlytics 이벤트 수는 제품 지표 계산에 사용하지 않는다.

Meta 픽셀도 제품 지표 계산에 사용하지 않는다, Meta 광고 최적화, 성과 측정 전용이며, 브라우저당 1회 발화 정책과 광고 차단 손실 때문에 Amplitude 퍼널 수치와 정의상 불일치가 정상이다(정본: 마케팅 전략 문서 "26/07"). 픽셀 이벤트는 프로퍼티 없이 전송하므로 원문 수집 원칙(§7)에 저촉되지 않고, `NEXT_PUBLIC_META_PIXEL_ID`가 있는 production에서만 전송한다(래퍼: `src/observability/marketing/`). 이후 Conversions API 도입을 대비해 발화마다 `eventID`를 부여한다.

Android 앱의 Meta SDK(facebook-core)도 같은 이유로 제품 지표 계산에 사용하지 않는다. 자동 이벤트 로깅과 광고 식별자 수집만 켜고, 앱 코드에서 이벤트나 프로퍼티를 추가로 보내지 않으므로 원문 수집 원칙(§7)에 저촉되지 않는다. SDK가 광고 식별자, 기기와 OS 정보, IP를 Meta로 직접 전송하므로 이 경로는 개인정보 처리방침 v1.8의 행태정보 절에 고지하고, 이벤트를 추가하거나 수집 항목을 바꾸면 처리방침과 Play Console 데이터 보안 양식을 함께 갱신한다.

iOS 앱은 Meta SDK, 광고 식별자와 App Tracking Transparency(앱 추적 허용 요청) 창을 쓰지 않는다. iOS의 앱 설치 광고 전환 신호는 없다. ([I-010](../platform/CLIENT/IOS/DECISIONS.md#i-010))

<br>

### 6-2 프론트엔드 API 헤더

모든 클라이언트(웹, Android, iOS)는 백엔드 API를 호출할 때 익명 사용자와 세션 식별자를 HTTP 헤더로 **best-effort** 전송한다(플랫폼 공통 계약, 현재 웹에서 검증됨, Android 배선은 [4-1-2 식별 정보](../spec/ACCOUNT/CLIENT/ANDROID/4-1-CONTRACT.md#4-1-2-식별-정보)에서 확정, iOS 배선은 [3-2 네트워크 요청](../platform/CLIENT/IOS/3-EXECUTION.md#3-2-네트워크-요청)). 필수 여부의 정본은 백엔드 수용 계약([공통 요청 헤더](../spec/STORY/BACKEND/4-2-CONTRACT.md#4-2-1-공통-규칙과-헤더), [이프 처리 흐름](../spec/PAYMENT/BACKEND/4-1-PIPELINES.md))이다.

| 헤더                  | 전송 계약 | 값           | 설명                                                                                     |
| --------------------- | --------- | ------------ | ----------------------------------------------------------------------------------------- |
| `X-Manyak-Device-Id`  | best-effort(일부 경로 필수) | 논리 `device_id`  | 일반 요청은 누락해도 거부되지 않고 백엔드가 `unknown`으로 채운다. 아래 필수 경로 참조. |
| `X-Manyak-Session-Id` | best-effort | 논리 `session_id` | 누락해도 요청이 거부되지 않는다. 백엔드가 `unknown`으로 채운다.                      |
| `X-Manyak-Request-Id` | 클라이언트 미생성 | `request_id` | 클라이언트 앱은 생성, 주입하지 않는다. 백엔드가 생성해 응답 헤더로 echo한다(§6-3). |
| `X-Manyak-Platform` | best-effort | `ios`, `android`, `web` | 누락해도 요청이 거부되지 않는다. 백엔드가 서버 분석 이벤트의 `platform`, 로그와 Sentry에 쓴다. 이 헤더 없이 `X-Manyak-App-Version`만 있으면 Android로 판정한다([요청 헤더](../spec/ACCOUNT/BACKEND/4-2-CONTRACT.md#4-2-1-공통-규칙과-헤더)). |
| `X-Manyak-App-Version` | best-effort | 앱 버전 | Android와 iOS 앱은 앱 버전을 싣는다. 웹은 BFF가 웹 릴리스 버전(`package.json`의 `version`)을 `X-Manyak-Platform: web`과 함께 싣는다([웹 연동 계약](../spec/ACCOUNT/CLIENT/WEB/4-1-CONTRACT.md#4-1-1-인증과-게스트-api)). 누락해도 요청이 거부되지 않는다. 백엔드가 서버 분석 이벤트의 `app_version`, 로그와 Sentry에 쓴다. |

**`X-Manyak-Device-Id`가 정책상 필수인 경로**, ① 게스트 체험 한도 대상 요청(스토리라인 생성, 스토리 완성, 채팅 턴의 게스트 호출): 누락 시 400([이프 처리 흐름](../spec/PAYMENT/BACKEND/4-1-PIPELINES.md)). ② 첫 로그인: 회원 체험 시드가 이 헤더를 사용하며 누락 시 소진 시드가 1회성으로 확정된다([소셜 인증 계약](../spec/ACCOUNT/BACKEND/4-2-CONTRACT.md#4-2-2-소셜-인증)). 웹은 SDK가 남긴 쿠키 폴백을 사용하고, Android와 iOS는 앱 UUID가 없으면 먼저 생성해 영속화한 뒤 요청한다. **필수 경로에서는 값이 없다고 생략하지 않고 요청 자체를 막는다**([연동 계약](../platform/CLIENT/CONTRACT.md), [4-1-2 식별 정보](../spec/ACCOUNT/CLIENT/ANDROID/4-1-CONTRACT.md#4-1-2-식별-정보)).

프론트엔드는 `device_id` 원본 값을 헤더에 싣는다. 백엔드는 저장 전 `device_id_hash`로 변환한다. 프론트엔드는 별도 해시를 만들지 않는다.

<br>

### 6-3 요청 식별자와 상관관계

**관측 계층마다 싣는 상관 키가 다르다.** 아래 공통 상관 필드는 요청 단위로 어디서나 이어지지만, `creation_id`는 계층마다 **서로 다른 값**이므로 하나의 전역 필드 표로 묶지 않는다(§2 두 개념 구분).

**공통 상관 필드**, 백엔드가 서버 분석 이벤트, 운영 로그, Sentry scope, AI 호출 요청에 가능한 범위에서 함께 싣는다. `request_id`는 응답 헤더로도 돌려주며 Android와 iOS는 실패한 그 요청의 Crashlytics non-fatal에만 복사할 수 있다.

| 필드             | 설명                                                   |
| ---------------- | ------------------------------------------------------ |
| `request_id`     | API 요청과 AI 호출을 연결하는 서버 내부 상관 ID이다. |
| `device_id_hash` | 익명 `device_id`를 해시한 값이다.                    |
| `session_id`     | 프론트엔드 세션 ID이다.                              |
| `story_id`       | 스토리 ID이다.                                       |
| `chat_id`        | 채팅 ID이다.                                         |
| `turn_number`    | 사용자 메시지 기준 턴 번호이다.                      |
| `ai_call_log_id` | AI 호출 로그 행 ID이다.                              |

**계층별 `creation_id`**, 와이어 키 이름은 같지만 값이 다르다. 계층을 넘어 직접 조인하지 않는다.

| 관측 계층                                          | 싣는 개념               | 값                                                          | 현재 구현 상태                                                                                             |
| --------------------------------------------------- | ----------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| 제품 분석 이벤트(`client_*`, `server_*`)            | `analytics_creation_id` | `simpleCreationId`(원본 `story_creation_sessions.id`)        | 구현. 단 타입, 누락 간극이 있다(§8-7 A1~A3)                                                           |
| AI 호출 요청 헤더(`X-Manyak-Creation-Id`), Langfuse | `trace_creation_id`     | 스토리라인 단계 `story_creation_requests.request_id`(UUID)   | 구현([제작 추적 헤더](../spec/STORY/BACKEND/5-4-OBSERVABILITY.md#5-4-3-ai-서버로-전달하는-헤더))                                                                |
| 구조화 로그(관측 서버 OpenSearch)                  | `analytics_creation_id` | 제작 로그 이벤트(`story_create_requested` 등)의 `creation_id` 필드에 `simpleCreationId`를 싣는다 | 구현. 요청 전역 MDC 필드가 아니라 **해당 로그 이벤트의 개별 필드**이다(MDC 전역 키는 위 공통 상관 필드 중 `request_id`, `session_id`, `device_id_hash` 3종과 요청 플랫폼의 `platform`, `app_version`) |
| 서버 Sentry scope                                  | 없음 | 없음 | **현재 `creation_id`를 부착하지 않는다**(MDC 전역 키만 tag, context로 올림, §6-6)                      |
| `ai_call_logs`                                     | `trace_creation_id`     | 위 AI 호출 상관값                                            | **목표 계약**, 현재 테이블에 `creation_id` 컬럼이 없다(§6-9)                                        |

`request_id`는 서버 로그, Sentry, `ai_call_logs`와 Android, iOS API non-fatal을 잇는 진단 상관 키이다. 프론트엔드 `client_*` 이벤트와 백엔드 `server_*` 이벤트를 제품 분석에서 연결할 때는 현재 `analytics_creation_id`와 `chat_id`를 사용한다(`analytics_creation_id` 경로의 잔여 간극은 §8-7 A1~A3).

<br>

### 6-4 클라이언트 오류 수집 기준(Sentry, Crashlytics)

오류 분석에 필요한 최소 context만 넣고, 사용자가 입력을 고치거나 정상 분기로 복구할 수 있는 4xx와 취소는 exception으로 수집하지 않는 것이 공통 원칙이다. 사용자 행동 분석은 Amplitude가 담당하며 오류 도구의 이벤트 수를 제품 지표로 쓰지 않는다.

#### 웹, 브라우저 Sentry

| 구분       | 수집 내용                                                           |
| ---------- | ------------------------------------------------------------------- |
| Tags       | `screen_name`, `story_id`, `chat_id`, `creation_id`(= `analytics_creation_id`, 분석 이벤트 프로퍼티에서 올림) |
| User       | `id: device_id`, `ip_address: "{{auto}}"`                           |
| Breadcrumb | P0 행동 이벤트 이름, 주요 API 요청 시작과 종료                      |
| Exceptions | 렌더링 오류, 라우트 오류, API 네트워크 오류, 예상하지 못한 5xx 응답 |

서버 사이드 상관 키 `request_id`를 브라우저 Sentry Tags에 추가하는 것은 추후 도입 항목이다.

앱 코드와 무관한 외부 노이즈는 `ignoreErrors`로 수집 자체를 차단한다. 사용자 취소(`AbortError`), `ResizeObserver` 경고 외에, SNS 인앱 브라우저(인스타그램, 쓰레드, 카카오톡 등)가 웹뷰에 주입하는 네이티브 브릿지 스크립트(`sendDataToNative`)가 페이지 이탈 시점에 던지는 오류(`window.webkit.messageHandlers` undefined, 호출 메서드와 무관한 Android 브릿지의 `Error invoking {메서드}: Java object is gone`, `Java exception was raised`)도 여기에 해당한다, 웹 레포에서 고칠 수 없는 주입 스크립트 오류인데 사용자 영향 1위 이슈로 잡혀 실제 오류를 가렸기 때문이다. 정본 목록은 `src/observability/monitoring/sentry.ts`의 `SENTRY_IGNORE_ERRORS`이다.

웹 서버의 요청 오류 이벤트에는 `sendDefaultPii`로 요청 쿠키가 실린다. 가입 동의 대기 코드는 남의 가입을 완료할 수 있는 단일 사용 코드라 `beforeSend`(`dropRecoverableApiError`)가 쿠키 객체와 cookie 헤더에서 대기 쿠키를 지운다. 대기 코드는 분석 이벤트에도 넣지 않는다.

#### Android, Firebase Crashlytics

| 구분 | 수집 내용 |
| --- | --- |
| Custom keys | 지속 key는 `screen_name`, `feature`, 필요할 때 공개 `story_id`, `chat_id`만 사용한다. `request_id`는 API non-fatal을 기록하는 그 이벤트에만 추가한다 |
| User | 로그인 뒤 `public_id`, 미로그인, 로그아웃 뒤 빈 문자열. `device_id`는 설정하지 않는다 |
| Logs | 화면 이름과 P0 행동 **이벤트 이름**만 `FirebaseCrashlytics.log()`로 기록한다. 프로퍼티 값, 사용자 입력, URL 원문은 넣지 않는다 |
| Exceptions | 처리되지 않은 Kotlin/JVM crash, 예상하지 못한 네트워크, 파싱, 5xx non-fatal, API 30+ ANR |

- 제품 분석은 Amplitude만 쓴다. Firebase Analytics를 설치하지 않으므로 Crashlytics 자동 breadcrumb는 없고, 위 수동 Logs가 정본이다. 자동 breadcrumb가 Firebase Analytics에 의존하는 근거는 [Firebase 공식 문서](https://firebase.google.com/docs/crashlytics/android/customize-crash-reports)이다.
- API non-fatal은 `recordException`의 이벤트별 추가 custom key에 응답 `X-Manyak-Request-Id`를 붙인다([Firebase Android API](https://firebase.google.com/docs/reference/android/com/google/firebase/crashlytics/FirebaseCrashlytics)). 전역 `request_id`는 동시 요청과 오래된 값 때문에 금지하고, 응답에 값이 없으면 생략한다. fatal, ANR을 특정 API 요청과 연결할 수 있다고 주장하지 않는다.
- `CancellationException`, 사용자가 복구할 수 있는 4xx, 제공자 로그인 취소는 기록하지 않는다. 카탈로그에 정의된 제품 행동, 처리 결과 이벤트는 그대로 Amplitude에 보내되, Crashlytics에 남겼다는 이유만으로 같은 오류의 새 `client_*` 분석 이벤트를 추가하지 않는다.
- 표준 Crashlytics Android SDK의 ANR 범위는 API 30+이다([Firebase 공식 FAQ](https://firebase.google.com/docs/crashlytics/troubleshooting)). API 24~29는 스토어의 Android vitals를 별도 신호로 확인하지만 완전한 대체로 보지 않는다.
- 앱 소유 native 코드가 없으므로 Crashlytics NDK SDK, native symbol 업로드는 쓰지 않고 R8/ProGuard mapping만 릴리스마다 업로드한다. 앱이 C/C++ 산출물을 소유하게 되면 NDK 관측을 별도 결정한다.

#### iOS, Firebase Crashlytics

| 구분 | 수집 내용 |
| --- | --- |
| Custom keys | 지속 key는 `screen_name`, `feature`, 필요할 때 공개 `story_id`, `chat_id`만 사용한다. `request_id`는 실패한 그 요청의 non-fatal에만 추가한다 |
| User | 로그인 뒤 `public_id`, 로그아웃 뒤 해제. `device_id`는 설정하지 않는다 |
| Logs | 화면 이름과 P0 행동 **이벤트 이름**만 기록한다. 프로퍼티 값, 사용자 입력, URL 원문은 넣지 않는다 |
| Exceptions | 처리되지 않은 크래시, 예상하지 못한 네트워크, 파싱, 5xx non-fatal. 앱 멈춤(hang)의 수집 범위는 미확인 |

- Firebase Analytics를 설치하지 않으므로 자동 breadcrumb는 없고 위 수동 Logs가 기준이다.
- 취소(`CancellationError`와 `URLSession` 취소), 예상한 4xx, 제공자 로그인 취소는 기록하지 않는다.
- Release만 수집하고 Debug는 끈다. 난독화가 없으므로 매핑 파일 대신 Archive마다 dSYM을 올린다. ([3-5 관측](../platform/CLIENT/IOS/3-EXECUTION.md#3-5-관측), [5-1 빌드와 환경](../platform/CLIENT/IOS/5-DEPLOYMENT.md#5-1-빌드와-환경))

<br>

### 6-5 백엔드 구조화 로그

모든 백엔드 로그는 JSON 형태로 남긴다. 구조화 로그의 `event_name`은 운영 로그 이름이며, `4. 이벤트 카탈로그`의 분석 이벤트 네이밍 컨벤션을 강제하지 않는다.

```json
{
  "timestamp": "2026-06-23T12:00:00.000Z",
  "level": "INFO",
  "service": "manyak-server",
  "event_name": "story_created",
  "request_id": "req_...",
  "device_id_hash": "device_hash_...",
  "session_id": "session_...",
  "creation_id": "creation_...",
  "story_id": "story_...",
  "chat_id": null,
  "endpoint": "/api/v1/stories",
  "http_method": "POST",
  "status_code": 201,
  "duration_ms": 842
}
```

| 이벤트                        | 발생 시점                     | 핵심 필드                                                             |
| ----------------------------- | ----------------------------- | --------------------------------------------------------------------- |
| `api_request_completed`       | API 요청 정상 종료            | `endpoint`, `http_method`, `status_code`, `duration_ms`               |
| `api_request_failed`          | API 요청 실패                 | `endpoint`, `http_method`, `status_code`, `duration_ms`, `error_code` |
| `story_generation_requested`  | 스토리라인 생성 API 요청 수신 | `request_id`, `session_id`                                            |
| `story_generated`             | 스토리라인 생성 완료          | `creation_id`(= `analytics_creation_id`, §6-3), `duration_ms`                                          |
| `story_generation_failed`     | 스토리라인 생성 실패          | `creation_id`(= `analytics_creation_id`, §6-3), `error_code`, `duration_ms`                            |
| `story_created`               | 스토리 저장 완료              | `story_id`, `chat_id`, `duration_ms`                                  |
| `user_message_saved`          | 사용자 메시지 저장 완료       | `chat_id`, `story_id`, `turn_number`                                  |
| `ai_response_saved`           | AI 응답 저장 완료             | `chat_id`, `story_id`, `turn_number`, `ai_call_log_id`                |
| `feedback_delivery_completed` | 피드백 저장 또는 전달 완료    | `has_email`                                                           |

<br>

### 6-6 백엔드 Sentry 기준

백엔드는 예상하지 못한 장애와 운영자가 확인해야 하는 실패만 Sentry에 보낸다.

| 구분       | 수집 내용                                                                                                  |
| ---------- | ---------------------------------------------------------------------------------------------------------- |
| Tags       | `endpoint`, `http_method`, `status_code`, `error_code`, `story_id`, `chat_id`, `request_id`, `platform`, `app_version`. `creation_id`는 **목표 계약**, 현재 서버 Sentry는 MDC 전역 키(`request_id`, `session_id`, `device_id_hash`, `platform`, `app_version`)만 올리고 `creation_id`를 부착하지 않는다(§6-3). 도입 시 어느 개념(`analytics_creation_id` / `trace_creation_id`)을 올릴지 함께 결정한다 |
| Context    | `session_id`, `device_id_hash`, `feature`, `duration_ms`, `ai_call_log_id`                                 |
| Breadcrumb | API 요청 시작, DB 저장 완료, AI 호출 시작과 종료                                                           |
| Exceptions | 5xx 예외, DB 예외, AI 호출 timeout, AI 응답 검증 실패, Slack 피드백 webhook 실패                           |

사용자 입력 검증 실패처럼 예상 가능한 4xx 오류는 기본적으로 Sentry exception으로 보내지 않는다. 같은 4xx 오류가 짧은 시간에 반복되어 운영 문제가 의심될 때만 warning 수준의 운영 로그로 확인한다.

<br>

### 6-7 서버 분석 이벤트와 실패 타입

서버 분석 이벤트의 전체 목록은 `4-2. 페이지별 이벤트 카탈로그`에 있다. 백엔드는 퍼널의 결과 단계를 채우는 `server_*` 분석 이벤트를 발행한다.

`error_type`은 사용자, 퍼널 분석용 거친 분류이며 `network`, `validation`, `server`만 사용한다. 내부 상세 실패 코드(`ai_call_logs.error_code`)는 다음 기준으로 `error_type`에 매핑한다.

| error_type   | 의미                              | 매핑되는 내부 error_code                                                                            |
| ------------ | --------------------------------- | --------------------------------------------------------------------------------------------------- |
| `network`    | 네트워크, 연결, timeout 실패      | `provider_timeout`, `provider_unavailable`                                                          |
| `validation` | 입력값, 응답 검증, 안전 정책 실패 | `provider_bad_request`, `schema_validation_failed`, `invalid_ai_response`, `content_filter_blocked` |
| `server`     | 서버 내부 처리 실패               | `provider_rate_limited`, `unexpected_error`                                                         |

`계획`, 로그인, 마이그레이션 실패의 `error_type` 매핑이다.

| error_type   | 로그인, 마이그레이션 실패 사례                                                                      |
| ------------ | -------------------------------------------------------------------------------------------------- |
| `network`    | 소셜 인증 서버(Google, Kakao) 연결, timeout 실패                                                     |
| `validation` | 소셜 ID 토큰 서명, 만료, issuer, audience 검증 실패(provider 미허용, client ID 목록 비어 있음 포함), 마이그레이션 요청 UUID 형식 오류, 배열 100개 초과(400) |
| `server`     | 사용자 저장, 소유권 이관 중 내부 처리 실패                                                          |

<br>

### 6-8 AI 기능과 요청 context

제작과 채팅의 주요 AI 기능은 다음과 같다. 호출 기록에는 대화 요약도 포함하며 이미지의 하위 호출 기록은 각 AI 도메인의 관측 명세를 따른다.

| feature                 | 설명                                                                                      | 사용자 퍼널 연결                                                                                                  |
| ----------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `storyline_generation`  | 선택 키워드로 스토리라인 후보 생성                                                        | `client_storyCreate_storyGeneration_requested`, `server_storyCreate_storyGeneration_processed_*`                  |
| `story_completion`      | 선택 스토리라인과 추가 정보로 스토리 상세 생성                                            | `client_storyCreate_storyCompletion_requested`, `client_storyCreate_completed`                                    |
| `chat_response`         | 사용자 메시지에 대한 AI 응답과 재생성(`is_regenerated`로 구분) | `client_chat_messageInput_submitted`, `client_chat_regenerateButton_clicked`, `server_chat_aiMessage_processed_*` |
| `choice_generation`     | 본문과 분리된 선택지 요청. 실제 AI 호출이 발생하면 별도 행에 기록한다. 저장된 선택지를 반환하면 새 AI 호출 행을 만들지 않는다. ([CHAT AI 호출 기록](../spec/CHAT/BACKEND/5-4-OBSERVABILITY.md#5-4-4-ai-호출-기록)) | `client_chat_choiceOption_selected`                                                                               |
| `chat_compact` | 대화 요약 호출. 본문과 선택지 호출과 별도로 기록한다. | 제품 퍼널 이벤트 대신 [CHAT 관측](../spec/CHAT/BACKEND/5-4-OBSERVABILITY.md#5-4-4-ai-호출-기록)에서 저장과 폐기 결과를 확인한다. |

AI feature는 프론트엔드 이벤트명에 넣지 않는다. 상세 원인은 `feature`와 `error_code`로 구분한다.

백엔드는 관측 식별자를 `X-Manyak-*` 헤더로 전달하고 AI는 유효한 값을 Langfuse, Sentry와 로그에 연결한다. 이 헤더는 AI 계약상 선택이며 누락을 요청 실패로 처리하지 않는다. API별 헤더 목록과 값 형식은 [STORY 요청 헤더](../spec/STORY/AI/5-CONTRACT.md#5-5-요청-헤더와-메타데이터)와 [CHAT 요청 헤더](../spec/CHAT/AI/5-CONTRACT.md#5-6-요청-헤더와-메타데이터)를 따른다. `feature`는 호출 기능으로, 프롬프트 버전은 AI가 사용하는 템플릿으로 결정하며 필수 요청 헤더로 요구하지 않는다.

| 정보 | 생성과 기록 책임 |
| --- | --- |
| 요청, 세션, 기기 해시 | 백엔드가 전달하고 AI가 관측 문맥에 연결한다. 원본 기기 ID는 전달하지 않는다. |
| 제작 연결 | `creation_id` 헤더는 `trace_creation_id`이며 분석 이벤트의 `analytics_creation_id`와 구분한다. |
| 스토리, 시작 설정, 채팅, 턴, 재생성 | 해당 API가 지원하는 헤더로 전달한다. 누락되거나 유효하지 않은 값은 관측 계약에 따라 제외한다. |
| 실제 공급자, 모델, 프롬프트 버전, 토큰, 보완 횟수 | AI 응답 `meta`로 전달한다. 채팅 SSE와 JSON 응답의 키 표기가 다르므로 API 계약을 따른다. 대화 요약은 `meta`가 없다. |
| `ai_call_log_id` | 백엔드가 `ai_call_logs` 행을 만들 때 발급한다. AI 응답 필드가 아니다. |
| `latency_ms` | 백엔드가 호출 시작부터 응답 완료까지 측정한다. |
| `error_code` | 백엔드가 AI 오류 응답 또는 호출 예외를 분류해 저장한다. 성공 응답의 `meta` 필드가 아니다. |

<br>

### 6-9 `ai_call_logs` 기록 기준

백엔드에서 AI 서비스를 호출할 때 `ai_call_logs`에 한 행을 만들고 시작, 성공, 실패 상태를 기록한다. AI 내부의 최초 호출과 보완 호출을 각각 DB 행으로 세지 않는다. `retry_count`는 응답 메타데이터의 값을 기록한다. 채팅 본문과 선택지는 별도 호출이며 저장이 확정된 행의 `chat_id`와 `turn_number`로 연결한다. 재생성 호출은 같은 턴 번호를 가질 수 있으므로 요청 식별자도 함께 확인한다. 구체적인 적재 필드와 성공 판정은 [CHAT AI 호출 기록](../spec/CHAT/BACKEND/5-4-OBSERVABILITY.md#5-4-4-ai-호출-기록)과 [STORY 관측](../spec/STORY/BACKEND/5-4-OBSERVABILITY.md)을 따른다.

| 컬럼                      | 타입 예시      | 설명                                               |
| ------------------------- | -------------- | -------------------------------------------------- |
| `id` | BIGINT | 백엔드가 발급하는 AI 호출 로그 ID다. |
| `request_id`              | VARCHAR        | API 요청과 연결되는 ID이다.                      |
| `caller_service`          | VARCHAR        | 호출 서비스이다. MVP 값은 `manyak-server`이다. |
| `feature`                 | VARCHAR        | AI 기능명이다.                                   |
| `device_id_hash`          | VARCHAR        | 익명 `device_id` 해시이다.                       |
| `session_id`              | VARCHAR        | 세션 ID이다.                                     |
| `creation_id`             | VARCHAR NULL   | **`trace_creation_id`**이다(스토리라인 생성 요청 UUID, §2). 분석 이벤트의 `analytics_creation_id`와 다른 값이다. **목표 계약이며 현재 `ai_call_logs` 스키마에는 이 컬럼이 없다**(§6-3 계층별 표). |
| `story_id` | BIGINT NULL | 스토리 내부 ID다. 분석 이벤트의 공개 UUID와 구분한다. |
| `chat_id` | UUID NULL | 채팅 공개 ID다. |
| `turn_number`             | INTEGER NULL   | 사용자 메시지 기준 턴 번호이다.                  |
| `provider`                | VARCHAR        | AI provider이다.                                 |
| `model`                   | VARCHAR        | 모델명이다.                                      |
| `prompt_template_version` | VARCHAR NULL | 이전 단일 템플릿 버전 컬럼이다. 현재 응답 메타는 `prompt_versions`에 기록한다. |
| `prompt_versions` | JSONB NULL | AI 응답의 템플릿별 버전 맵이다. |
| `status` | VARCHAR | `STARTED`, `SUCCEEDED`, `FAILED` 중 하나다. |
| `latency_ms` | BIGINT NULL | 백엔드가 측정한 AI 호출 소요 시간이다. |
| `input_token_count`       | INTEGER NULL   | 입력 토큰 수이다.                                |
| `output_token_count`      | INTEGER NULL   | 출력 토큰 수이다.                                |
| `retry_count`             | INTEGER        | 재시도 횟수이다.                                 |
| `error_code`              | VARCHAR NULL   | 내부 실패 코드이다.                              |
| `sentry_event_id`         | VARCHAR NULL   | Sentry 이벤트 ID이다.                            |
| `created_at`              | TIMESTAMP      | 생성 시각이다.                                   |
| `completed_at`            | TIMESTAMP NULL | 완료 시각이다.                                   |

실패 코드는 적게 유지한다.

| error_code                 | 의미                                | error_type   |
| -------------------------- | ----------------------------------- | ------------ |
| `provider_timeout`         | provider 응답 시간 초과             | `network`    |
| `provider_rate_limited`    | provider rate limit                 | `server`     |
| `provider_bad_request`     | provider 요청 거부                  | `validation` |
| `provider_unavailable`     | provider 장애 또는 일시적 연결 실패 | `network`    |
| `invalid_ai_response`      | 응답이 서비스 기대 형식과 다름      | `validation` |
| `schema_validation_failed` | Pydantic 또는 응답 schema 검증 실패 | `validation` |
| `content_filter_blocked`   | 안전 정책 또는 필터에 의해 차단     | `validation` |
| `unexpected_error`         | 분류되지 않은 예외                  | `server`     |

<br>

### 6-10 AI 로그와 Sentry 기준

AI의 현재 로그와 Sentry 기록은 [CHAT 관측](../spec/CHAT/AI/7-3-OBSERVABILITY.md)과 [STORY 관측](../spec/STORY/AI/7-3-OBSERVABILITY.md)을 따른다. 아래 JSON과 이벤트 표는 초기 통합 관측안으로 보존하며 현재 구현 형식이 아니다. 특히 `ai_call_log_id`와 DB 기록은 백엔드 책임이므로 AI가 이 필드를 발급하거나 `ai_call_logs`에 직접 쓰는 것으로 해석하지 않는다.

```json
{
  "timestamp": "2026-06-23T12:00:00.000Z",
  "level": "INFO",
  "service": "manyak-ai",
  "event_name": "ai_call_completed",
  "request_id": "req_...",
  "ai_call_log_id": "ai_log_...",
  "feature": "chat_response",
  "creation_id": null,
  "story_id": "story_...",
  "chat_id": "chat_...",
  "turn_number": 2,
  "provider": "openai",
  "model": "model-name",
  "status": "succeeded",
  "latency_ms": 1280,
  "input_token_count": 1024,
  "output_token_count": 320,
  "retry_count": 0
}
```

| 이벤트                          | 발생 시점                         | 핵심 필드                                                                            |
| ------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------ |
| `ai_call_started`               | provider 호출 직전                | `feature`, `request_id`, `prompt_template_version`, `model`                          |
| `ai_call_completed`             | provider 호출과 응답 검증 성공    | `feature`, `ai_call_log_id`, `latency_ms`, `input_token_count`, `output_token_count` |
| `ai_call_failed`                | provider 호출 또는 응답 검증 실패 | `feature`, `ai_call_log_id`, `latency_ms`, `error_code`, `retry_count`               |
| `ai_response_validation_failed` | 응답 schema 검증 실패             | `feature`, `error_code`, `prompt_template_version`                                   |

| 구분       | 수집 내용                                                                                                                          |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Tags       | `feature`, `provider`, `model`, `prompt_template_version`, `error_code`, `request_id`                                              |
| Context    | `ai_call_log_id`, `session_id`, `device_id_hash`, `creation_id`(= `trace_creation_id`, §6-3), `story_id`, `chat_id`, `turn_number`, `latency_ms`, `retry_count` |
| Breadcrumb | AI 호출 시작, provider 응답 수신, schema 검증, DB 기록                                                                             |
| Exceptions | timeout, provider 오류, 파싱 실패, schema 검증 실패, 예상하지 못한 예외                                                            |

<br>

### 6-11 AI 품질 평가 로깅과 자가개선 루프 수집 기준, `계획`

평가 대상, 연구 시스템은 [6-4 AI 평가 방법](../spec/CHAT/AI/6-4-AI-EVALUATION-METHOD.md)이 설명하며, 실행, 채택 규칙은 연결된 연구 레포 문서가 소유한다. 이 절은 평가 결과의 로깅 계약과, 자가개선 루프가 사용할 수 있는 데이터의 수집 기준을 고정한다.

**평가 로그 이벤트**, 평가 에이전트가 벤치 실행 결과를 JSON 로그로 남긴다. Amplitude 이벤트가 아니다(사용자 행동이 아니라 내부 품질 실측이므로 운영 로그 축).

| 이벤트                         | 발생 시점                 | 핵심 필드                                                                                                                                          |
| ------------------------------ | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ai_evaluation_completed`      | 벤치 케이스 1건 채점 완료 | `benchmark_id`(벤치 세트 식별자), `case_id`, `feature`, `metric`(지표 키), `score`(1~5 정수), `prompt_versions`, `model`, `judge_model`(채점 모델) |
| `ai_evaluation_run_summarized` | 벤치 세트 1회 실행 완료   | `benchmark_id`, `run_id`, `feature`, 지표별 평균 점수, `case_count`, `prompt_versions`, `model`                                                    |

- 점수는 항상 `prompt_versions`, `model`과 함께 남긴다, 버전별 품질 추적과 회귀 게이트 판정의 근거이다.
- 벤치 입력, 산출 원문은 로그에 싣지 않는다. 원문은 manyak-ai 레포의 벤치 자산(합성 시나리오)으로만 관리한다.

**자가개선 루프가 쓸 수 있는 데이터**, 원문 수집 원칙(§7)을 유지한 채 다음만 사용한다.

| 데이터                       | 출처                                                                                                       | 용도                                        |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| 벤치 지표 점수               | `ai_evaluation_*` 로그                                                                                     | 프롬프트 버전 간 품질 비교, 회귀 게이트     |
| `output_char_count`          | `ai_call_completed` 로그에 필드 추가(채팅 본문 문자 수, 원문이 아니라 길이, `message_length_bucket` 선례) | 분량 고정(약 600자) 준수 분포 실측          |
| 폴백, 빈 블록 발동 로그       | AI 형식 보정 로그([AI 오류 처리](../spec/CHAT/AI/7-1-ERROR-HANDLING.md))                                               | 프롬프트 점검 신호                          |
| `retry_count`, `error_code` | `ai_call_logs`                                                                                             | 형식 위반, 실패 추세                         |
| 스토리라인 GOOD/BAD 평가     | `story_creation_storyline_ratings`([스토리라인 평가 계약](../spec/STORY/BACKEND/4-2-CONTRACT.md#4-2-14-간편-제작-스토리라인-평가))                                | 운영 품질의 사용자 신호(원문 없이 평가값만) |

**수집하지 않는 것**, 운영 채팅, 생성 원문, 프롬프트 전문, 사용자 입력 원문은 위 표의 수집 경로(로그, 이벤트)에 싣지 않는다. 운영 원문이 필요한 작업은 §7의 Langfuse 예외 경로로만 수행한다. 개인정보 처리방침 v1.3(2026-09-01 시행)은 트레이스 원문을 품질 점검, 평가 데이터 구성, 평가 지표 생성에 활용하되 **운영자 자체 AI 모델의 훈련에는 사용하지 않는 것**으로 범위를 정정했다. 벤치 평가 자산은 합성 데이터를 원칙으로 관리하고, 운영 원문에서 만든 평가 자산은 아래 보존, 접근, 삭제 조건을 그대로 적용한다.

<br>

### 6-12 AI LLM 트레이싱과 선호 신호 (Langfuse), 트레이싱 `구현`, 선호 신호 `계획`

```mermaid
flowchart LR
    U["사용자 행동"] --> V["백엔드의 소유권과 생성 버전 검증"]
    V --> T["행동과 score outbox를 같은 트랜잭션에 저장"]
    T -->|커밋 이후| W["별도 작업자의 제한 재시도"]
    W --> L["정확한 생성 trace에 score 연결"]
    W -->|재시도 소진| E["원문 없는 실패 로그"]
```

이 다이어그램은 아래 선호 신호의 계획 계약이다. 현재 배포된 score 전송 경로를 나타내지 않는다.

- **범위.** AI 프로덕션 호출의 원문 추적은 구현되어 있다. 아래 score와 outbox는 선호 신호의 계획 계약이며 현재 수집 중인 것으로 해석하지 않는다. 사용자의 평가, 재생성과 선택지 행동을 해당 생성 결과의 Langfuse score로 연결하는 것을 목표로 한다. 이번 범위는 행동 신호 기록까지이며 대시보드, 목표치, 평가 계산식, 알림은 만들지 않는다.
- **왜.** Sentry와 `ai_call_logs`에는 오류, 토큰, 지연만 있고 원문이 없으며, Amplitude에는 행동만 있고 어떤 AI 결과에 대한 반응인지 확정할 생성 버전 연결이 없다. 행동 라벨은 나중에 소급 복원하기 어렵지만, 지표와 계산식은 라벨이 쌓인 뒤 다시 설계할 수 있다. 따라서 지표를 정하기 전에 생성 결과와 반응의 정확한 연결부터 저장한다.
- **어떻게.** AI는 요청마다 별도 trace를 유지하고 구조화된 요청 입력과 제품 연결 metadata를 기록한다([AI 관측](../spec/CHAT/AI/7-3-OBSERVABILITY.md)). 백엔드는 `request_id`와 버전별 생성 연결로 정확한 trace를 지목해 아래 score를 발행한다([채팅 관측](../spec/CHAT/BACKEND/5-4-OBSERVABILITY.md)).

  | score 이름 | 타입, 값 | 붙이는 생성 결과 | 필수 metadata |
  | --- | --- | --- | --- |
  | `storyline_rating` | `CATEGORICAL`: `GOOD`, `BAD` | 후보 3개를 만든 스토리라인 trace | `creation_id`, `storyline_id`, `storyline_order` |
  | `storylines_regenerated` | `BOOLEAN`: `true` | 새 생성이 아니라 버린 이전 스토리라인 trace | `creation_id`, `regenerated_by_creation_id` |
  | `chat_response_regenerated` | `BOOLEAN`: `true` | 새 답변이 아니라 버린 이전 채팅 응답 trace | `story_id`, `chat_id`, `turn_id`, `turn_number` |
  | `ending_reached` | 과거 계획, 현행 비적용 | 엔딩 판정 폐기로 사용하지 않음 | `story_id`, `chat_id`, `turn_id`, `turn_number`, `ending_id` |
  | `choice_presented` | `BOOLEAN`: `true` | 시작 추천 입력은 컴파일 trace, 턴 선택지는 선택지 생성 trace | `choice_source`, `story_id`, `chat_id`, `choice_id`, `choice_order` |
  | `choice_selected` | `CATEGORICAL`: `FILL`, `SEND`, `RANDOM` | 위와 같음 | `choice_source`, `story_id`, `chat_id`, `choice_id`, `choice_order`, `selection_attempt_id` |
  | `choice_applied` | `BOOLEAN`: `true` | 위와 같음 | `choice_source`, `story_id`, `chat_id`, `choice_id`, `choice_order`, `next_turn_id`, `choice_edited`, `selection_attempt_id` |
  | `choice_submission_failed` | `BOOLEAN`: `true` | 위와 같음 | `choice_source`, `story_id`, `chat_id`, `choice_id`, `choice_order`, `choice_edited`, `selection_attempt_id` |
  | `choice_set_skipped` | `BOOLEAN`: `true` | 노출됐지만 쓰지 않은 시작 추천 입력 또는 턴 선택지 묶음의 생성 trace | `choice_source`, `story_id`, `chat_id`, `input_attempt_id` |

  `choice_source`는 `START_SUGGESTION|TURN_CHOICE`이다. `TURN_CHOICE`에는 `source_turn_id`, `START_SUGGESTION`에는 `start_setting_id`를 추가한다. `RANDOM`은 사용자가 특정 문장을 직접 고른 행동이 아니므로 `FILL`, `SEND`와 분리한다. score metadata에는 사용자 입력, 선택지 문장, 프롬프트, AI 출력 원문을 추가하지 않는다.

  `storyline_rating`은 후보별 고정 `score_id`를 사용한다. GOOD↔BAD 변경은 같은 score를 덮어쓰고 취소는 삭제하며, 최초 평가 시각을 유지한다. 재생성 score는 새 결과가 저장된 뒤 버린 이전 결과에만 붙이고 실패하거나 롤백된 재생성에는 붙이지 않는다. `choice_selected`는 클릭 사실이므로 다음 턴 실패와 무관하게 유지하고, `choice_applied`는 다음 턴 저장 성공 뒤에만 만든다. 백엔드가 실패를 확정한 경우에만 `choice_submission_failed`를 만들며, 클라이언트 단절로 결과를 모르면 성공, 실패를 추정하지 않는다. `choice_set_skipped`는 실제 노출 기록 뒤 직접 입력이 왔을 때만 만든다.

  score는 행동 저장 트랜잭션과 같은 트랜잭션의 outbox에 넣고 커밋 뒤 별도 작업자가 보낸다. 신호 종류, 대상 제품 ID, `selection_attempt_id`, `next_turn_id`, `input_attempt_id` 등 신호별 고유 재료로 결정적 `score_id`를 만들어 재시도 중복을 막는다. 전송 실패는 제한 재시도하며 재시도 소진과 대기 건수는 원문 없는 운영 로그로 관측한다. PR1 검수에서는 요청별 trace 분리, 호출별 metadata 구분, 임의 ID 미생성, 같은 문장의 다른 `choice_id` 구분, 행동 시점 분리, 버려진 이전 결과의 재생성 score, 중복 재전송 멱등성, 장애 격리, score, metadata의 원문 미포함을 자동 검증하고, 운영 trace와 score가 제품 ID로 연결되는지는 실제 Langfuse에서 확인한다.

  아직 정하지 않은 구현 세부사항은 담당 레포가 결정한다. manyak-ai는 KNK-752에서 합의한 `request_id`를 Langfuse trace metadata에 기록하며 추가 연결 정책을 결정하지 않는다. manyak-server는 `request_id`로 정확한 trace ID를 조회, 보관하는 방식, API 세부 계약, 공개 ID와 저장 스키마, score 갱신, 삭제 호출, outbox와 재시도, 백엔드 Langfuse 설정을 결정한다. manyak-web은 `selectionAttemptId`의 생성, 수명과 노출, 선택 상태 보존 방식을 결정한다. `inputAttemptId`의 생성 주체, 형식, 수명은 manyak-server와 manyak-web이 함께 확정한다. manyak-terraform과 manyak-infra는 백엔드 키 주입, 재기동, 롤백 배선을 결정한다. 이미 정한 score 의미와 행동 시점은 이 구현 결정으로 바꾸지 않는다.
- **왜 이 방법.** 서로 다른 API 요청을 하나의 trace로 합치면 실패, 재시도 경계가 사라지므로 trace는 요청 단위로 유지하고 검증된 제품 ID로 조인한다. 반응이 며칠 뒤 발생할 수 있어 AI 서버를 다시 거치지 않고 도메인 상태를 가진 백엔드가 직접 score를 발행한다. 노출, 선택, 반영, 실패를 나누면 사용자가 볼 수 있었는지, 눌렀는지, 실제 채팅에 반영됐는지를 섞지 않는다. outbox는 사용자 기능과 Langfuse 장애를 분리하면서 커밋된 행동의 유실을 막는다. 원문은 기존 Langfuse 예외 저장소에만 두고 score에는 비원문 식별자만 추가해 §7의 수집 경계를 유지한다.

**트레이스 분석 차원.** 현재 기록 항목은 [STORY 관측](../spec/STORY/AI/7-3-OBSERVABILITY.md)과 [CHAT 관측](../spec/CHAT/AI/7-3-OBSERVABILITY.md)을 따른다. 제작의 장르는 제공 장르 검색과 선택을 사용한다. 직접 입력 장르를 `genre:*`로 색인하던 KNK-669 예외는 현재 입력 경로에 적용하지 않으며, 주인공과 주변 인물의 자유입력을 태그나 metadata에 추가하지 않는다. 채팅 장르는 요청 input에 포함될 수 있지만 장르 태그는 기록하지 않는다.

**백엔드 선호 행동 연동 조건, 미구현**

- **무엇.** 백엔드는 스토리라인 평가, 재생성과 선택지 노출, 선택, 건너뜀, 반영, 전송 실패를 도메인 데이터로 검증해 저장하고, 정확한 Langfuse trace에 score로 비동기 발행한다. 선택지 원본과 생성 trace의 버전별 연결도 함께 보존한다.
- **왜.** 사용자 반응은 AI 호출이 끝난 뒤 발생하므로 무상태 AI 서버가 알 수 없다. 프론트가 보낸 클릭만 신뢰하면 다른 채팅의 ID나 폐기된 선택지를 선호로 기록할 수 있고, Langfuse 전송을 사용자 트랜잭션 안에서 동기 실행하면 관측 장애가 제작, 채팅 기능을 실패시킨다. 재생성 뒤 활성 답변만 남기면 어느 이전 생성물이 버려졌는지도 잃는다.
- **어떻게.** 다음 계약을 함께 구현한다.

  1. 시작 추천 입력과 턴 선택지 응답에 `{choiceId, choiceOrder, text}` 객체 배열을 추가한다. `GET /chats/{chatId}`는 `suggestedInputItems`와 `turns[].choiceItems`, `POST /chats/{chatId}/turns/{turnId}/choices`는 `choiceItems`를 반환한다. 기존 문자열 배열은 프론트 전환이 끝날 때까지 유지한다. 컴파일이 만든 시작 추천 입력에는 컴파일 trace 연결을 보존하고, 일반 제작이나 편집으로 교체한 수동 추천 입력에는 AI 연결을 물려주지 않는다.
  2. 시작 추천 입력과 턴 선택지를 공통으로 받는 선택지 상호작용 기록 API를 제공한다. API 경로는 구현 티켓에서 확정하되 요청 계약은 고정한다. 공통 필드는 `interactionType=PRESENTED|SELECTED`, `choiceSource=START_SUGGESTION|TURN_CHOICE`, `choiceId`이다. `SELECTED`에는 `selectionAction=FILL|SEND|RANDOM`과 `selectionAttemptId`가 필수이고 `PRESENTED`에는 두 필드를 받지 않는다.
  3. `choiceId`가 요청 채팅에 속한 현재 활성 선택지인지 확인하고 `choiceOrder`는 DB에서 읽는다. 턴 선택지는 `sourceTurnId`, 시작 추천 입력은 `startSettingId`와 생성 trace 연결을 서버 데이터로 확인한다. 폐기됐거나 다른 채팅에 속한 ID는 409로 거절한다. 노출과 선택은 결정적 ID로 멱등 저장한다.
  4. 다음 턴 요청의 기존 `userSource=choice|edited_choice|typed`는 유지한다. 특정 선택지를 가리키는 `choiceId`, `choiceSource`, `sourceTurnId`, `selectionAttemptId`는 선택지 계약에 추가하며 동일 의미의 `inputSource`를 만들지 않는다. 저장된 선택지 원문과 최종 `userInput`을 같은 정규화 규칙으로 비교해 `choice_edited`를 확정한다. 선택지 출처가 있는 턴 요청이 들어오면 별도 상호작용 API 호출이 유실됐더라도 같은 `selectionAttemptId`의 `choice_selected`를 멱등하게 보충한다. 턴 요청의 `sourceTurnId`, `choiceOrder`로 선택 행을 특정해 `story_choices`의 `is_selected`, `selected_at`, `is_edited`를 기록하는 계약과 정규화 규칙(NFC → 앞뒤 공백 제거 → 내부 공백 런 축약)은 [채팅 이어쓰기 계약](../spec/CHAT/BACKEND/4-2-CONTRACT.md#4-2-6-이어쓰기)이 소유한다. 이 절은 여기에 `choiceId`, `choiceSource`, `selectionAttemptId`와 노출(`PRESENTED`) 기록, score 발행을 더한다.
  5. `choice_selected`는 다음 턴 성공 여부와 무관하게 선택 시점에 저장한다. 다음 턴 저장 트랜잭션이 성공할 때만 `choice_applied`를 만들고, 서버가 저장 실패를 확인한 경우에만 `choice_submission_failed`를 만든다. 현재 선택지의 노출 기록 뒤 `typed` 입력이 오면 `choice_set_skipped`를 만든다. 클라이언트 연결만 끊겨 결과를 확인할 수 없으면 성공, 실패 score를 추정하지 않는다.
  6. 스토리라인 GOOD/BAD는 후보별 고정 `score_id`로 등록, 변경, 취소를 직렬화한다. 값 변경은 같은 score를 덮어쓰고 취소는 삭제한다. 스토리라인 재생성과 채팅 답변 재생성은 새 결과가 저장된 뒤 **버려진 이전 생성 결과**에 붙인다. 엔딩 도달 score는 현행 적용 범위에서 제외한다.
  7. `request_id`와 저장된 생성 연결로 score 대상 Langfuse trace ID를 확정한다. KNK-752 합의대로 AI는 같은 `request_id`를 Langfuse trace metadata에 기록하고 백엔드는 `ai_call_logs`와 생성 버전에 보존한다. 백엔드는 이 값을 Langfuse에서 조회해 정확한 trace ID를 얻는다. 조회 API, 캐시, 저장 방식은 manyak-server 구현 티켓이 결정하며, 비슷한 시각이나 원문 비교로 대상을 추정하지 않는다. 사용자 행동과 score outbox 행은 같은 DB 트랜잭션에 저장하고, 커밋 뒤 별도 작업자가 전송한다. 결정적 `score_id`로 재시도 중복을 막고, 제한 재시도 소진, 대기 건수, 실패 사유는 원문 없는 운영 로그로 관측한다. Langfuse 클라이언트는 prod, JP 가드를 적용하며 AI 서버와 같은 프로젝트의 별도 키를 우선한다.
  8. 자동 테스트는 다른 채팅, 폐기 선택지 거절, 중복 노출, 선택, 평가 변경, 취소 순서, 재생성 이전 결과 연결, 선택, 반영, 확정 실패의 시점 분리, outbox 롤백, 재시도, 중복 방지, Langfuse 장애 격리를 검증한다.

  아직 정하지 않은 세부 계약(상호작용 API 경로, 와이어 형식, `selectionAttemptId` 규약 등)은 구현 티켓이 정한다. 확정한 내용은 이 절에 기록하며, 위에서 정한 도메인 검증, 멱등성, 장애 격리 원칙은 바꾸지 않는다.

- **왜 이 방법.** 프론트는 화면 노출과 클릭처럼 자신만 아는 사실을 보내고, 백엔드는 소유 관계, 현재 버전, 저장 결과처럼 DB만 아는 사실을 확정하는 책임 분리가 가장 정확하다. 생성 결과와 사용자 반응을 같은 버전으로 보존해야 재생성된 이전 결과에 score를 붙일 수 있다. 트랜잭션 outbox는 사용자 기능과 외부 관측 전송을 분리하면서도 DB 커밋된 행동을 누락하지 않으며, 결정적 ID는 재시도와 순서 역전이 최종 score를 오염시키는 것을 막는다. score payload에는 사용자 입력, 선택지 문장, 프롬프트, AI 출력 원문을 추가로 싣지 않는다.

<br>

### 6-13 Sentry 오류 일일 요약 (슬랙), `구현`

**배경.** Sentry는 오류를 모아 두지만 사람이 대시보드를 열어야 안다. 슬랙 제보([`slack-report.md`](../templates/slack-report.md))도 사람이 요청해야 움직인다. 오류를 알아채는 일이 사람의 습관에 달려 있어, 아무도 열어 보지 않은 날은 장애가 있었는지조차 모른다.

**문제와 결정.**

- **알림을 자동으로 받되, 건마다 보내지는 않는다.** 7일 기준 미해결 오류가 20건 수준이고 그중 절반 이상이 웹의 같은 네트워크 끊김이다. 발생할 때마다 보내면 소음이 되어 아무도 읽지 않는다. 그래서 **하루 한 번, 한 통으로 묶어** 보낸다. 매일 오전 10시(KST) claude.ai 클라우드 루틴이 지난 24시간 오류를 세 서비스(`python-fastapi`, `java-spring-boot`, `typescript-nextjs`) 통틀어 요약해 슬랙 전용 채널 `#센트리-데일리-리포트`에 올린다(KNK-711).
- **오류가 없는 날에도 보낸다.** 안 보내면 조용한 날과 파이프라인이 끊긴 날이 구분되지 않는다. 매일 무언가 오게 두면 끊겼을 때 사람이 알아채므로, 파이프라인이 살아 있는지 감시하는 장치를 따로 만들지 않는다.
- **조회가 실패한 것과 오류가 없는 것을 구분한다.** 이 파이프라인의 가장 나쁜 실패는 장애가 난 날을 조용한 날로 보고하는 것이다. 판정 근거는 조회 호출의 성패이다. 호출이 실패하면(HTTP 400, 타임아웃) 요약 대신 조회가 실패했다는 사실을 보내고, 호출이 성공했는데 결과가 비면 "오류 없음"으로 본다.
- **심각도가 아니라 서비스별로 나눈다.** AI, 서버는 사용자 컨텍스트를 붙이지 않아 영향 인원이 항상 0으로 나온다(§6-8, §6-10 대비). 사용자 수로 정렬하거나 임계값을 걸면 백엔드 오류가 매일 바닥에 깔려 보이지 않는다.
- **급한지 아닌지는 판정하지 않는다.** 정말 급한 것은 오류 때문에 사용자가 떠나는 상황인데, Sentry는 몇 번 났고 몇 명이 겪었는지까지만 안다. 그 사람들이 떠났는지는 Amplitude에 있고 이 요약은 거기까지 보지 않는다. 기준 없이 심각도를 매기면 같은 데이터에도 매일 다른 값이 나오므로, 판단 재료(오류가 난 화면과 건수)만 싣고 판정은 읽는 사람이 한다.

**구현.** 조회식, 분류 기준, 메시지 형식, 결정 이력의 정본은 manyak-ai 레포의 `.agents/skills/daily-sentry-report/`이다. 이 절은 관측 계약으로 고정할 것만 적는다.

| 고정하는 것 | 값 |
| --- | --- |
| 대상 | 세 Sentry 프로젝트 전부 |
| 창 | 지난 24시간 |
| 환경 | `prod`와 `production` 둘 다. 서비스마다 이름이 달라 하나만 걸면 백엔드가 통째로 빠진다 |
| 신규 판정 | 절대 시각 조회식으로 따로 조회한다. 응답의 `First seen` 표시값은 조회 창에 따라 달라져 쓰지 않는다 |
| 발생 횟수, 영향 인원, 마지막 시각 | 집계 조회로 받는다. 영향 인원은 조회 창 기준 값(`count_unique(user)`)만 쓴다. 이슈 목록이 주는 사용자 수는 누적이라 매일 부풀려진다 |
| 0건인 날 | 침묵하지 않고 "오류 없음"을 보낸다 |

**제품 지표로 쓰지 않는다.** Sentry 이벤트 수를 지표 계산에 사용하지 않는 원칙(§6-1)은 그대로이다.

**원문 비수집 유지(§7).** Sentry 이슈 상세 응답에는 프롬프트 원문, 지역변수, `device_id_hash`가 들어 있다. **요약은 이슈 상세를 열지 않는다.** 필요한 값은 위 집계 조회로 모두 나온다. 상세를 열고 "슬랙에 옮기지 않는다"고만 정하면, 옮기지 않아도 그 내용이 요약을 만드는 에이전트의 실행 기록에 남는다. 슬랙 메시지에도 사용자 입력 원문, 채팅 원문, 식별자를 싣지 않는다.

<br>

### 7 개인정보와 원문 수집 원칙

MVP 분석 이벤트, 운영 로그, Sentry, Crashlytics context/log, `ai_call_logs`에는 사용자가 입력한 원문을 직접 넣지 않는다.

| 데이터                | 분석 이벤트   | 운영 로그, Sentry, Crashlytics | 대체 값                             |
| --------------------- | ------------- | --------------------------- | ----------------------------------- |
| 채팅 메시지 원문      | 수집하지 않음 | 저장 금지          | `turn_number`, token count          |
| 피드백 본문           | 수집하지 않음 | 로그 저장 금지     | 저장 또는 전달 성공 여부, 본문 길이 |
| 이메일                | 수집하지 않음 | 로그 저장 금지     | `has_email`                         |
| 키워드, 추가 정보 원문 | 수집하지 않음 | 저장 금지          | 관리되는 ID 또는 선택값             |
| 프롬프트 전문         | 수집하지 않음 | 저장 금지          | `prompt_template_version`           |
| AI 생성 결과 원문     | 수집하지 않음 | 저장 금지          | 응답 성공 여부, token count         |

원문 디버깅이 필요하면 별도 보안 정책과 제한된 저장소를 먼저 정의한 뒤 사용한다. 이 문서의 MVP 분석 범위에는 원문 저장소를 포함하지 않는다.

**AI LLM 트레이싱(Langfuse) 예외, `구현`.** 위 표의 "저장 금지"는 운영 로그, Sentry, Crashlytics, `ai_call_logs`, 분석 이벤트에 대한 규칙이다. AI 서버의 LLM 트레이싱(Langfuse)은 이 원칙의 **명시적 예외**로, 정상, 실패 LLM 호출의 프롬프트, 응답 원문을 별도 관측 저장소(Langfuse Cloud)에 남긴다. 위 문단이 요구하는 "별도 보안 정책과 제한된 저장소"에 해당하며, 확정된 조건은 다음과 같다:

- **저장 리전**: 일본(JP), HOST `https://jp.cloud.langfuse.com`. 운영에서 반드시 이 값을 주입한다. 활성화 가드가 실린 릴리스에서는 HOST가 JP가 아니면(누락 포함) 켜지지 않아 원문이 다른 리전으로 갈 경로가 막히지만, 가드 이전 릴리스에서는 코드 기본값(JP 아님)으로 전송될 수 있다([AI 관측](../spec/CHAT/AI/7-3-OBSERVABILITY.md)).
- **접근, 삭제, 권한 책임**: AI 담당자로 한정.
- **보존 기간**: 수집일로부터 1년(개인정보 처리방침 v1.3과 동일 값, Langfuse 프로젝트 retention 설정에 반영하고, 설정이 불가한 플랜이면 주기 삭제 운영으로 보장).
- **범위**: 프로덕션 전용(실험, 로컬 제외).
- **평가 활용**: 저장된 원문은 결과 점검, 실패, 재생성 원인 분석, 평가 데이터 구성, 평가 지표 생성과 서비스 품질 개선에 사용한다. 운영자는 이 원문으로 자체 AI 모델을 훈련하지 않는다(개인정보 처리방침 v1.3, 이용약관 v1.2, 2026-09-01 시행). 이용자가 평가 활용 제외, 삭제를 요청하면 관련 평가 자산에서 제외하고 해당 트레이스를 보존 의무가 없는 범위에서 삭제한다(방침 13항). 외부 AI 제공자의 별도 처리는 방침에 구분해 고지하며, OpenAI API 입력, 출력은 기본적으로 모델 훈련에 사용되지 않지만 DeepSeek는 제공자 정책상 모델 최적화, 훈련에 사용할 수 있어 거부 요청 경로를 제공한다.
- **조건의 코드 강제**: 위 "prod 전용·JP 리전" 조건은 코드가 검사한다. 키가 있어도 HOST가 JP가 아니거나 환경이 `prod`가 아니면 켜지지 않는다(활성화 가드, [AI 관측](../spec/CHAT/AI/7-3-OBSERVABILITY.md)). 가드는 KNK-652로 구현돼 AI `v0.2.1`(2026-07-22)에 실렸다. 키 주입은 가드가 실린 릴리스가 배포된 뒤에 한다([`4-deployment.md §9`](../operations/DEPLOYMENT.md#9-검수-관측-롤백)).

사용자 식별은 원본이 아니라 기기 해시(`device_id_hash`)로만 싣는다. 사용자 자유입력(`user_input`, `additional_info`, 커스텀 태그)은 LLM 프롬프트의 일부라 Langfuse 요청 원문에 저장된다. 원칙적으로 tags, metadata 같은 색인 차원에는 올리지 않는다. 현재 장르 입력은 제공 장르 선택이며, 과거 직접 입력 장르에 대한 KNK-669 색인 예외를 새 자유입력 수집의 근거로 사용하지 않는다. 평가 벤치는 원칙적으로 합성 데이터를 사용하며, 운영 트레이스 원문으로 평가 데이터, 지표를 만들 때는 위 "평가 활용" 조건을 따른다(§6-11). 구현은 [AI 관측](../spec/CHAT/AI/7-3-OBSERVABILITY.md), 선호 신호 결합은 §6-12이다.

<br>

### 8 검수 체크리스트

<br>

### 8-1 검수 원칙

검수는 "이벤트가 발생한다"에서 끝나지 않는다. 이벤트명, 프로퍼티 타입, 식별자 연결, 지표 계산 가능성, 원문 미수집까지 함께 확인한다.

| 원칙             | 확인 방법                                                                                                            |
| ---------------- | -------------------------------------------------------------------------------------------------------------------- |
| P0 이벤트 우선   | 출시 전에는 `4-1. MVP 우선순위`의 P0 이벤트를 모두 확인한다.                                                     |
| 원본 섹션 기준   | 이벤트는 `4. 이벤트 카탈로그`, 지표는 `5. 퍼널과 지표`, 관측 구현은 `6. 관측 구현`을 기준으로 확인한다.      |
| 식별자 연결 확인 | `device_id`, `session_id`, `chat_id`, `request_id`, `ai_call_log_id`가 각 계층에서 이어지는지 본다. `analytics_creation_id`(분석 이벤트의 `creation_id`) 경로는 §8-7 A1~A3 해소 전까지 구간별로만 확인한다(§8-3). `trace_creation_id`(AI 트레이스, 헤더의 `creation_id`)는 다른 값이므로 두 값을 직접 조인하지 않는다(§2, §6-3). |
| 원문 수집 금지   | 채팅, 피드백, 이메일, 키워드, 프롬프트, AI 생성 결과 원문이 **Amplitude, 운영 로그, Sentry, Crashlytics, `ai_call_logs`** payload에 없는지 확인한다(Langfuse는 §7 예외, 아래 별도 항목).                             |
| Langfuse 원문 예외 | Langfuse가 §7 확정 조건(JP 리전, AI 담당자 한정 접근, prod 전용)대로 동작하는지 확인한다. 제공 장르 외의 사용자 자유입력을 tags, metadata에 색인하지 않는지 확인한다. |

<br>

### 8-2 문서 변경 체크리스트

분석 스펙을 변경할 때는 다음 항목을 확인한다.

- 새 이벤트를 추가하면 `4. 이벤트 카탈로그`에 이벤트명, 발생 시점, 고유 프로퍼티, 우선순위를 추가한다.
- 새 이벤트가 지표에 쓰이면 `5. 퍼널과 지표`에 계산식과 집계 단위를 추가한다.
- 새 이벤트가 웹 Sentry breadcrumb, Android와 iOS Crashlytics 수동 log 또는 운영 로그와 연결되면 `6. 관측 구현`에 연결 기준을 추가한다.
- P0 이벤트가 바뀌면 이 문서의 출시 전 P0 체크리스트를 업데이트한다.
- 원문 수집 가능성이 있는 프로퍼티를 추가하면 `7. 개인정보와 원문 수집 원칙`과 `8-5. 개인정보 검수 기준`을 함께 확인한다.
- 같은 표를 여러 섹션에 복사하지 않고 원본 섹션을 참조한다.

<br>

### 8-3 출시 전 P0 체크리스트

| 영역                  | 체크 항목                                                                                                                                                                          |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 이벤트 수집           | `client_storyList_viewed`, `client_storyList_createButton_clicked`가 Amplitude에서 수집된다.                                                                                     |
| 이벤트 수집           | `client_storyCreate_viewed`, `client_storyCreate_step_viewed`, `client_storyCreate_storyGeneration_requested`가 수집된다.                                                        |
| 이벤트 수집           | `server_storyCreate_storyGeneration_processed_succeeded`, `server_storyCreate_storyGeneration_processed_failed`가 수집된다.                                                      |
| 이벤트 수집           | `client_storyCreate_storylineOption_selected`, `client_storyCreate_selectedTagsButton_clicked`, `client_storyCreate_completed`가 수집된다.                                       |
| 이벤트 수집           | `client_storyDetail_viewed`, `client_storyDetail_chatStartButton_clicked`가 수집된다.                                                                                            |
| 이벤트 수집           | `client_chat_viewed`, `client_chat_messageInput_submitted`가 수집된다.                                                                                                           |
| 이벤트 수집           | `server_chat_aiMessage_processed_succeeded`, `server_chat_aiMessage_processed_failed`가 수집된다.                                                                                |
| 이벤트 수집           | `client_feedback_viewed`, `client_feedback_form_submitted`가 수집된다.                                                                                                           |
| 식별자                | 웹은 `device_id`, `session_id`를 SDK가 생성하고, Android는 앱 UUID를 첫 이벤트 전에 `setDeviceId`로 주입하며 `session_id`만 SDK가 관리한다. iOS도 앱 UUID를 첫 이벤트 전에 주입하고 `session_id`만 SDK가 관리한다. 어느 플랫폼도 둘을 커스텀 이벤트 프로퍼티로 중복 전송하지 않는다. |
| 식별자                | 스토리 제작 퍼널 1~2단계(제작 진입 → 생성 요청)를 `device_id`, `session_id` 순차 기준으로 계산할 수 있다.                                                                       |
| 식별자 `계획`         | **실패 조인**, `server_*` 실패 이벤트를 `analytics_creation_id`로 개별 시도에 연결한다. **§8-7 A1, A3 해소 전까지 통과 항목으로 요구하지 않는다**(발급 전 실패는 값 없음, 타입 불일치). |
| 식별자 `계획`         | **생성 성공 → 스토리라인 선택**, `analytics_creation_id`로 조인한다. **A3 해소 전까지 통과 항목으로 요구하지 않는다**(서버 Long ↔ 클라이언트 문자열).                        |
| 식별자 `계획`         | **생성 성공 → 제작 완료**, `analytics_creation_id`로 조인한다. **A2, A3 해소 전까지 통과 항목으로 요구하지 않는다**(완료 이벤트에 값 없음, 타입 불일치).                       |
| 식별자                | 채팅 첫 메시지와 AI 응답을 `chat_id`, `turn_number`로 연결할 수 있다.                                                                                                          |
| 로그 연결             | 서버 로그, 서버, AI Sentry, `ai_call_logs`를 `request_id`로 연결할 수 있고, Android와 iOS의 예상하지 못한 API non-fatal도 응답의 같은 값을 event-local Crashlytics key로 가진다. |
| 개인정보              | 채팅 메시지, 피드백 본문, 이메일, 키워드 원문, 프롬프트 전문이 payload에 없다.                                                                                                 |
| 이벤트 수집 `Phase 1` | `server_login_googleLogin_processed_succeeded`, `_failed`, `server_login_kakaoLogin_processed_succeeded`, `_failed`, `server_login_migration_processed_succeeded`, `_failed`가 수집되고, `client_login_oauthError_shown`이 `error_code`와 함께 수집된다(§4-2-8, 콜백 단계 실패는 서버 이벤트가 못 잡음). |
| 식별자 `Phase 1`      | 로그인 시 `setUserId`로 `user_id`가 설정된다. 웹 로그아웃은 `setUserId(null)` → `reset()`, Android 로그아웃은 이벤트 차단 → Amplitude `setUserId(null)` → 앱 UUID 재발급, 영속화 → `setDeviceId` → Crashlytics user ID 빈 문자열 순서로 다음 사용자를 분리한다. iOS 로그아웃은 §2의 iOS 순서로 분리한다. |
| Android 안정성        | 내부 release의 test crash, non-fatal이 Crashlytics에 앱 버전, 빌드, 수동 화면 로그와 함께 보이고, debug 빌드는 수집하지 않는다. API 30+ ANR을 확인하며 API 24~29, NDK 공백은 §6-4 범위대로 처리한다. |
| iOS 안정성            | TestFlight 빌드의 test crash, non-fatal이 Crashlytics에 앱 버전, 빌드 번호, 수동 화면 로그, 기호화된 스택과 함께 보이고, Debug 빌드는 수집하지 않는다. |
| 이벤트 수집 `Phase 1` | `client_creditShortageDialog_shown`이 `trigger`와 함께 수집된다(`client_guestLimitDialog_*`는 2026-09-19 폐기).                                                                 |
| 이벤트 수집 `Phase 1` | `client_storyCreate_methodOption_selected`, `client_generalCreate_viewed`, `client_generalCreate_completed`, `client_generalCreate_registerError_shown`, `client_generalCreate_reviewResult_shown`, `client_storyList_submissionCard_clicked`, `client_storyEdit_viewed`, `client_storyEdit_completed`가 수집된다. |
| 이벤트 수집 `Phase 1` | `client_chat_regenerateButton_clicked`, `client_chat_chatImage_impressed`가 수집되고, `server_chat_aiMessage_processed_*`에 `is_regenerated`가 실린다.                           |

<br>

### 8-4 계층별 검수 기준

<br>

### 8-4-1 프론트엔드

- Amplitude 디버그 모드에서 P0 `client_*` 이벤트가 한 번씩 발생한다.
- 이벤트명이 `{platform}_{screenName}(_{objectName})?_{actionType}(_{eventType})?` 형식을 따른다.
- 프로퍼티는 `snake_case`로 전송한다.
- 같은 사용자 행동에서 Amplitude event와 플랫폼 오류 도구의 안전한 breadcrumb(웹 Sentry / Android와 iOS Crashlytics 수동 log), 상관 키(`chat_id`)가 연결된다. Android와 iOS는 Firebase Analytics 자동 breadcrumb를 요구하지 않는다. **`analytics_creation_id` 경로는 §8-7 A1~A3 해소 전까지 통과 항목이 아니다**(§8-3 구간별 기준과 동일).
- API 요청 헤더에 `X-Manyak-Device-Id`, `X-Manyak-Session-Id`가 포함된다.
- `X-Manyak-Request-Id`가 없을 때 백엔드가 `request_id`를 생성한다.
- Android와 iOS의 예상하지 못한 API non-fatal에는 응답 `request_id`가 event-local key로 있고, 전역 key와 사용자 입력, 토큰, `device_id`는 없어야 한다.

<br>

### 8-4-2 백엔드

- 모든 API 로그에 `request_id`, `session_id`, `device_id_hash`가 있다.
- 생성, AI 응답, 피드백 결과가 `server_*` 분석 이벤트로 발행된다.
- `server_*` 이벤트가 `chat_id`로 client 이벤트와 연결된다. **`analytics_creation_id` 경로는 §8-7 A1~A3 해소 전까지 통과 항목으로 요구하지 않는다**(실패 이벤트 누락 가능, 완료 이벤트에 값 없음, 타입 불일치, §8-3 구간별 기준과 동일).
- 5xx 오류가 Sentry에 생성되고 운영 로그의 `request_id`로 연결된다.
- 서버 분석 이벤트의 `error_type`이 `6-7. 서버 분석 이벤트와 실패 타입` 기준을 따른다.
- 스토리 생성 실패율, API 실패율, 피드백 제출 성공률을 계산할 수 있다.

<br>

### 8-4-3 AI 서비스

- 성공 호출과 실패 호출이 모두 `ai_call_logs`에 기록된다.
- 운영 로그에서 `request_id`로 백엔드 로그와 AI 로그를 연결할 수 있다.
- AI 호출 결과가 `server_storyCreate_storyGeneration_processed_*` 또는 `server_chat_aiMessage_processed_*` 이벤트로 연결된다.
- `error_code`가 `6-9. ai_call_logs 기록 기준` 기준으로 `error_type`에 매핑된다.
- Sentry 이벤트에 `feature`, `model`, `prompt_template_version`, `error_code`가 있다.
- `storyline_generation`, `story_completion`, `chat_response`의 성공률과 p95 latency를 계산할 수 있다.

<br>

### 8-5 개인정보 검수 기준

| 데이터                | 확인 기준                                                          |
| --------------------- | ------------------------------------------------------------------ |
| 채팅 메시지 원문      | Amplitude, 운영 로그, Sentry, `ai_call_logs` payload에 없다.  |
| 피드백 본문           | 분석 이벤트와 로그 payload에 없다.                             |
| 이메일                | 분석 이벤트와 로그 payload에 없다. `has_email`만 허용한다.   |
| 키워드, 추가 정보 원문 | 관리되는 ID 또는 선택값만 허용한다.                              |
| 프롬프트 전문         | 운영 로그, Sentry, `ai_call_logs`에 없다.                      |
| AI 생성 결과 원문     | 운영 로그, Sentry, `ai_call_logs`에 없다.                      |
| 익명 ID               | 서버 계층에는 원본 `device_id`가 없고 `device_id_hash`만 있다. |

<br>

### 8-6 검증 쿼리 예시

아래 쿼리는 운영 검수용 예시이다. 실제 인덱스, 테이블명, 시간 범위는 배포 환경에 맞춘다. 운영 로그는 관측 서버 OpenSearch의 `logs-otel-v1-*` 인덱스에 있고 앱 필드는 `log.attributes.*` 아래, 시각은 `time`이다. OpenSearch Dashboards(`logs.manyak.app`)의 Query Workbench에서 PPL로 조회한다.

최근 API 실패를 확인한다.

```text
source = logs-otel-v1-*
| where `log.attributes.event_name` = 'api_request_failed'
| sort - time
| fields time, `log.attributes.request_id`, `log.attributes.endpoint`, `log.attributes.status_code`, `log.attributes.error_code`, `log.attributes.duration_ms`
| head 50
```

한 요청의 백엔드 흐름을 확인한다.

```text
source = logs-otel-v1-*
| where `log.attributes.request_id` = 'req_...'
| sort time
| fields time, `log.attributes.event_name`, `log.attributes.creation_id`, `log.attributes.story_id`, `log.attributes.chat_id`, `log.attributes.duration_ms`
| head 100
```

AI 호출 실패 분포를 확인한다.

```sql
select
  feature,
  error_code,
  count(*) as failed_count
from ai_call_logs
where status = 'failed'
  and created_at >= current_date - interval '7 days'
group by feature, error_code
order by failed_count desc;
```

AI latency p95를 확인한다.

```sql
select
  feature,
  percentile_cont(0.95) within group (order by latency_ms) as p95_latency_ms
from ai_call_logs
where status = 'succeeded'
  and created_at >= current_date - interval '7 days'
group by feature;
```

<br>

### 8-7 `creation_id` 계약과 현재 구현의 간극, `확인 필요`

Android와 iOS도 같은 이벤트 카탈로그를 구현해야 하므로(§2), 아래 간극을 먼저 정리해야 웹, Android, iOS가 같은 계약을 구현할 수 있다. **현재 구현과 목표 계약이 다른 구간이며, 팀 결정 전까지 어느 쪽도 정본으로 확정하지 않는다.** 인접 서비스 레포의 코드는 이 문서에서 바꾸지 않는다.

| #   | 항목                                                          | 목표 계약(이 문서)                                                            | 현재 구현                                                                                                        | 영향                                                                                                                     | 처리 방향                                                                                                     |
| --- | ------------------------------------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| A1  | `server_storyCreate_storyGeneration_processed_failed`의 `creation_id` | `creation_id` (string, 필수), §4-2-3                                        | 서버는 `creation_id` 없이도 발행할 수 있다(발급 전 실패 경로에서 프로퍼티 생략)                              | `creation_id` 기준 실패 조인이 일부 누락된다. `device_id`, `session_id` 기준 집계는 영향 없음                            | 필수를 유지하고 발급 전 실패를 별도 이벤트, 로그로 분리할지, `creation_id`를 선택으로 완화할지 **결정 필요**    |
| A2  | `client_storyCreate_completed`의 `creation_id`                | §5-3-1 퍼널 5단계와 "생성 후 완료율"이 `creation_id`로 조인한다고 정의       | 이벤트 프로퍼티에 `creation_id`가 없다(§4-2-3 정의, 웹 타입, 웹 발행 모두 없음)                              | **"생성 후 완료율(`creation_id` 기준)"은 현재 계산할 수 없다**, 현 상태에서는 `device_id`, `session_id` 순차 근사치만 가능 | 이벤트에 `creation_id`를 추가할지, 지표 정의를 device 기준으로 바꿀지 **결정 필요**. 결정 전까지 이 지표는 `계획` |
| A3  | `creation_id` 타입                                            | `string`(§2, 분석 이벤트는 문자열)                                          | 웹 클라이언트 이벤트는 문자열로 변환해 보내고, 서버 성공 이벤트(`..._succeeded`)는 `Long` 값을 그대로 전달한다 | 같은 프로퍼티가 이벤트 출처에 따라 문자열, 숫자로 섞여 조인, 필터가 어긋날 수 있다                                      | 서버 전송 시 문자열 변환과 계약 변경 중 하나로 정렬 **결정 필요**. 임의 변경 금지                              |
| A4  | `creation_id` 이름의 의미 충돌                                | 개념 이름을 분리해 `analytics_creation_id`(분석)와 `trace_creation_id`(AI 트레이스)로 구분(§2, [`0-glossary.md`](GLOSSARY.md)) | **와이어 키는 양쪽 다 `creation_id`이다**, 분석 이벤트는 진행 세션 ID(`simpleCreationId`, Long 원본), AI 트레이스, `ai_call_logs`, `X-Manyak-Creation-Id`는 스토리라인 요청 UUID | 두 값을 같은 연결 키로 오인하면 조인 결과가 전부 비거나 잘못 붙는다. Android가 어느 값을 실을지 혼동할 위험도 같다 | 문서 개념 분리는 전파 완료(용어집 §0-3-2, §2, §6-3 계층별 표, `3-1-client-spec.md`, `4-backend-server-spec.md §4-3·§4-7`, `5-ai-server-spec.md §5-6`). **와이어 키, 헤더, DB 컬럼 이름 변경은 배포된 계약이라 팀 결정 필요**(임의 개명 금지), 이름이 같은 한 오인 위험은 남으므로 항목을 닫지 않는다 |

Android와 iOS 구현 시에도 이 간극이 해소되기 전까지는 `creation_id` 관련 프로퍼티를 임의로 추가하지 않고 웹과 동일한 현재 계약을 따른다(이벤트 이름, 기존 프로퍼티 재사용 원칙은 §3-2). **Android와 iOS가 실을 값은 문맥으로 갈린다**, `client_*`, `server_*` 분석 이벤트의 `creation_id`에는 `analytics_creation_id`를, AI 호출 상관 헤더(`X-Manyak-Creation-Id`)에는 `trace_creation_id`를 싣는다(A4).
