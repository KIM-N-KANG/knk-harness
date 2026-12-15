# 6. 배포

이 문서는 PAYMENT 도메인이 포함된 서버의 배포 단위와 의존 대상, 배포 경로, 이 도메인이 읽는 환경 변수와 시크릿, 설정 변경, 적용과 복구 절차를 정한다.

서버 전체 배포 절차 중 PAYMENT 도메인과 관련된 항목만 다룬다.

로트 수명과 배치 주기는 오류 처리에, 관측 스택과 조회 도구는 관측에 있다. ([5-3-5 재시도와 시간 한도](5-3-ERROR-HANDLING.md#5-3-5-재시도와-시간-한도), [5-4-1 관측 스택](5-4-OBSERVABILITY.md#5-4-1-관측-스택))

<br>

### 6-1 배포 단위와 의존성

배포 단위는 서버 컨테이너 하나다. PAYMENT만 따로 배포하지 않는다. 이 도메인이 기동과 요청 처리에 쓰는 의존 대상은 다음과 같다.

| 의존 대상 | 내용 | PAYMENT 도메인이 쓰는 것 |
|---|---|---|
| PostgreSQL | 기동 시 마이그레이션 적용 | 지갑, 원장, 로트, 정책 오버라이드, 주문, 환불 표식 테이블 |
| Redis | 운영 호스트의 Redis 컨테이너 | 체험 카운터 |
| 그로블 | 결제창과 웹훅 | 웹 결제 완료와 환불 통지 수신 |
| Google Play | Google Play Developer API<br>Play Console에 등록한 인앱 상품 6종과 권한을 준 서비스 계정<br>Play Console의 실시간 개발자 알림 설정 | 구매 조회, 구매 소비, 무효 구매 목록 조회 |
| Google Cloud Pub/Sub | 실시간 개발자 알림 토픽 하나와 환경마다 푸시 구독 하나<br>푸시 구독은 전용 서비스 계정의 OIDC 토큰을 붙임 | Google Play 실시간 알림 수신 |
| App Store | App Store Connect에 등록한 소모성 인앱 상품 6종과 서버 알림 URL<br>서버 이미지에 내장한 Apple 루트 인증서<br>App Store Connect에서 발급한 인앱 구매 키<br>Apple 공식 App Store Server Library<br>Apple OCSP(인증서 폐기 확인) | 서명된 거래 검증, 구매와 환불 알림 수신, 알림 이력 조회 |
| 호스트 비밀값 파일 | 운영 `/opt/manyak/secrets/`, dev 홈서버 비밀값 파일 | 웹훅 시크릿, Google Play 서비스 계정 키, App Store 인앱 구매 키 |
| 관측 서버의 Prometheus | 지표 수신 | 결제 결과 카운터 |
| Amplitude | 서버 분석 이벤트 수신 | 출석, 주문, 구매, 환불 이벤트 |

| 환경 | App Store 서버 알림 URL |
|---|---|
| 운영(Production) | `https://api.manyak.app/api/v1/webhooks/app-store` |
| 개발(Sandbox) | `https://dev-api.manyak.app/api/v1/webhooks/app-store` |

| 환경 | Google Play 실시간 알림 푸시 주소와 OIDC 대상 |
|---|---|
| 운영 | `https://api.manyak.app/api/v1/webhooks/google-play` |
| 개발 | `https://dev-api.manyak.app/api/v1/webhooks/google-play` |

Play Console은 앱마다 토픽 하나만 받으므로 두 환경의 구독이 같은 알림을 받는다. 개발 환경에는 운영 주문이 없어 운영 구매의 알림은 주문 없음으로 무시된다.

<br>

| 의존 대상 | 연결과 설정 실패 시 동작 |
|---|---|
| 상품 설정 | 6종이 아니거나 ID가 겹치거나 수량, 웹 가격, 앱 가격이 범위 밖이면 기동 실패 |
| 정책 기본값 | 키별 최솟값 미만이면 기동 실패 |
| 웹훅 시크릿 | 비어 있으면 기동은 정상<br>웹 주문 생성과 웹훅은 처리 불가로 응답 |
| 상품의 결제창 주소 | 비어 있으면 그 상품의 웹 주문 생성만 처리 불가로 응답 |
| Google Play 서비스 계정 키와 패키지 이름 | 하나라도 비어 있으면 기동은 정상<br>Google Play 구매 적립은 처리 불가로 응답하고 무효 구매 대사는 실행하지 않음 |
| Google Play Developer API | 필요한 시점에 호출하므로 서버는 기동<br>호출 실패는 구매 적립을 연동 실패로 응답하고 대사는 다음 실행으로 넘김 |
| App Store 번들 ID | 비어 있으면 기동은 정상<br>App Store 구매 적립과 서버 알림은 처리 불가로 응답 |
| App Store 앱 Apple ID | 비어 있으면 기동은 정상<br>운영 환경의 서버 알림은 처리 불가로 응답 |
| Google Play 실시간 알림 대상과 푸시 서비스 계정 | 하나라도 비어 있으면 기동은 정상<br>실시간 알림은 처리 불가로 응답하고 무효 구매 대사가 회수를 맡음 |
| Google 공개 키 | 필요한 시점에 받아 캐시하므로 서버는 기동<br>받지 못하면 실시간 알림은 401이고 Pub/Sub이 다시 보냄 |
| App Store 인앱 구매 키 | 키 ID, 발급자 ID, 개인 키 중 하나라도 비어 있으면 기동은 정상이고 알림 이력 대사는 실행하지 않음<br>운영 환경에서 앱 Apple ID가 비어 있어도 실행하지 않음<br>개인 키 형식이 잘못되면 기동 실패 |
| App Store Server API | 필요한 시점에 호출하므로 서버는 기동<br>호출 실패는 알림 이력 대사를 다음 실행으로 넘김 |
| Apple OCSP | 필요한 시점에 확인하므로 서버는 기동<br>닿지 못하면 App Store 구매는 502, 서버 알림은 500이고 앱과 App Store가 다시 보냄 |
| PostgreSQL | 연결할 수 없으면 기동 실패 |
| Redis | 필요한 시점에 연결하므로 서버는 기동<br>게스트 체험 경로는 서버 오류, 회원 체험은 이프 차감으로 진행 |
| 정책 저장소 | 적재 실패는 직전 스냅샷 유지<br>기동 시 실패는 기본값 |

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

환경 변수가 설정 파일의 값보다 우선한다. 설정은 기동 시 읽으므로 변경 뒤 서비스를 다시 배포해야 적용된다. 운영의 비밀 아닌 값은 manyak-terraform `oci/prod/services/<서비스>.env`, 비밀값은 운영 호스트 `/opt/manyak/secrets/<서비스>.env`에서 주입한다. 레포 값을 바꾸면 호스트에서 `deploy.sh sync` 뒤 그 서비스를 다시 배포한다. 이 도메인이 읽는 설정만 적는다. 기본값이 "빈 값"이면 변수가 없어도 빈 문자열로 기동한다. "없음"이면 변수가 없을 때 기동에 실패한다.

<br>

**1. 결제 제공자**

| 이름 | 기본값 | 주입 출처 | 비고 |
|---|---|---|---|
| `MANYAK_GROBLE_WEBHOOK_SECRET` | 빈 값 | dev 비밀값과 운영 호스트 비밀값 파일 | 비어 있으면 웹 결제 비활성 |
| `MANYAK_GOOGLE_PLAY_SERVICE_ACCOUNT_JSON` | 빈 값 | dev 비밀값과 운영 호스트 비밀값 파일 | 서비스 계정 키 JSON 전체<br>비어 있으면 Google Play 결제 비활성 |
| `MANYAK_GOOGLE_PLAY_PACKAGE_NAME` | 빈 값 | dev 설정과 운영 `services/server.env` | 비어 있으면 Google Play 결제 비활성 |
| `MANYAK_APP_STORE_BUNDLE_ID` | 빈 값 | dev 설정과 운영 `services/server.env` | 비어 있으면 App Store 결제 비활성 |
| `MANYAK_APP_STORE_APP_APPLE_ID` | 빈 값 | 운영 `services/server.env` | App Store Connect의 앱 Apple ID<br>운영 환경의 서버 알림 검증에 사용 |
| `MANYAK_GOOGLE_PLAY_RTDN_AUDIENCE` | 빈 값 | dev 설정과 운영 `services/server.env` | 푸시 구독에 지정한 OIDC 대상. 환경의 푸시 주소<br>비어 있으면 실시간 알림 비활성 |
| `MANYAK_GOOGLE_PLAY_RTDN_SERVICE_ACCOUNT_EMAIL` | 빈 값 | dev 설정과 운영 `services/server.env` | 푸시 구독의 OIDC 토큰을 서명하는 서비스 계정 이메일<br>비어 있으면 실시간 알림 비활성 |
| `MANYAK_APP_STORE_API_KEY_ID` | 빈 값 | dev 설정과 운영 `services/server.env` | 인앱 구매 키의 키 ID<br>비어 있으면 알림 이력 대사 비활성 |
| `MANYAK_APP_STORE_API_ISSUER_ID` | 빈 값 | dev 설정과 운영 `services/server.env` | App Store Connect의 발급자 ID<br>비어 있으면 알림 이력 대사 비활성 |
| `MANYAK_SLACK_PAYMENT_WEBHOOK_URL` | 빈 값 | 운영 호스트 비밀값 파일 | 결제와 환불 Slack 알림. 비어 있으면 생략 |
| `MANYAK_APP_STORE_API_PRIVATE_KEY` | 빈 값 | dev 비밀값과 운영 호스트 비밀값 파일 | 인앱 구매 키의 PEM 원문<br>비어 있으면 알림 이력 대사 비활성, 형식이 잘못되면 기동 실패 |
| `MANYAK_APP_STORE_SANDBOX_ACCOUNTS` | 빈 값 | 운영 호스트 비밀값 파일 | 운영에서 App Store Sandbox 거래를 적립할 회원 공개 식별자. 콤마 구분<br>지금은 심사 계정 하나<br>비었거나 표준 UUID가 아닌 값이 섞이면 운영 Sandbox 거래를 모두 거절(기동은 정상)<br>개발 환경은 이 값과 무관하게 Sandbox 허용 |
| `MANYAK_GOOGLE_PLAY_TEST_ACCOUNTS` | 빈 값 | 운영 호스트 비밀값 파일 | 운영에서 Google Play 라이선스 테스트 구매를 적립할 회원 공개 식별자. 콤마 구분<br>비었거나 표준 UUID가 아닌 값이 섞이면 운영 테스트 구매를 모두 거절(기동은 정상)<br>개발 환경은 이 값과 무관하게 테스트 구매 허용<br>목록 회원은 운영에서 무료로 이프를 적립하므로 처음 반영과 이후의 추가, 변경 모두 대표 승인 뒤 SRE가 반영<br>허용할 회원의 공개 식별자는 목록 추가 승인과 함께 대표가 전달. 봇과 운영 절차는 이메일 같은 개인정보로 운영 DB를 조회하지 않음<br>같은 회원을 `MANYAK_ADMIN_DASHBOARD_EXCLUDED_USER_IDS`에도 넣고, 앱이 직접 보내는 분석 이벤트가 섞이지 않게 팀 코호트(CMO 관리)에도 넣음 |

상품 6종의 수량, 웹 가격, 앱 가격, 결제창 주소는 설정 파일의 고정값이다. 해당 환경 변수는 없다. 개발 환경의 Google Play 테스트 구매와 Sandbox 허용, 무효 구매 대사와 알림 이력 대사의 주기와 조회 구간, App Store Server API의 주소(개발은 Sandbox)도 설정 파일이나 프로파일의 고정값이다. 두 대사의 실행 여부와 첫 실행 지연은 선차감 대사의 `MANYAK_CREDIT_RECONCILIATION_ENABLED`, `MANYAK_CREDIT_RECONCILIATION_INITIAL_DELAY_MS`를 함께 쓴다. Google Play 테스트 구매와 App Store Sandbox 거래는 `dev` 프로파일에서 모두 허용하고, 운영은 각각 `MANYAK_GOOGLE_PLAY_TEST_ACCOUNTS`와 `MANYAK_APP_STORE_SANDBOX_ACCOUNTS`의 회원 본인 거래만 허용한다. 운영 테스트 구매를 막으려면 해당 값을 비우고 서버를 다시 띄운다. 운영 server의 활성 프로파일은 `prod` 하나이며 `dev`를 함께 켜지 않는다.

<br>

**2. 정책 기본값**

| 이름 | 기본값 | 주입 출처 | 비고 |
|---|---|---|---|
| `MANYAK_CREDIT_SIGNUP_REWARD` | `1000` | 주입 없음 | |
| `MANYAK_CREDIT_INVITE_REWARD` | `2000` | 주입 없음 | |
| `MANYAK_CREDIT_INVITE_MONTHLY_CAP` | `10` | 주입 없음 | 횟수 |
| `MANYAK_CREDIT_ATTENDANCE_REWARD` | `250` | 주입 없음 | |
| `MANYAK_CREDIT_STORY_CREATION_COST` | `250` | 주입 없음 | |
| `MANYAK_CREDIT_CHAT_IMAGE_COST` | `0` | 주입 없음 | 0이면 체험 소진 뒤에도 무료 |

운영 중 수치는 환경 변수로 바꾸지 않는다. 관리자 API의 정책 오버라이드로 변경한다. 채팅 턴 가격은 환경 변수와 정책 키가 없고 채팅 도메인의 모델 표 행이 기준이다.

<br>

**3. 배치와 체험**

| 이름 | 기본값 | 주입 출처 | 비고 |
|---|---|---|---|
| `MANYAK_CREDIT_POLICY_REFRESH_ENABLED` | `true` | 주입 없음 | |
| `MANYAK_CREDIT_POLICY_REFRESH_INTERVAL_MS` | `60000` | 주입 없음 | 직전 갱신이 끝난 뒤의 대기 시간 |
| `MANYAK_CREDIT_RECONCILIATION_ENABLED` | `true` | 주입 없음 | |
| `MANYAK_CREDIT_RECONCILIATION_INTERVAL_MS` | `900000` | 주입 없음 | |
| `MANYAK_CREDIT_RECONCILIATION_INITIAL_DELAY_MS` | `60000` | 주입 없음 | |
| `MANYAK_CREDIT_RECONCILIATION_CHARGE_AGE_THRESHOLD` | `PT15M` | 주입 없음 | 진행 중 요청과의 경쟁을 피하는 기준 |
| `MANYAK_CREDIT_EXPIRY_CLEANUP_ENABLED` | `true` | 주입 없음 | 기본 활성 |
| `MANYAK_CREDIT_EXPIRY_CLEANUP_INTERVAL_MS` | `1000` | 주입 없음 | 고정 지연 주기 |
| `MANYAK_CREDIT_EXPIRY_CLEANUP_INITIAL_DELAY_MS` | `1000` | 주입 없음 | 기동 뒤 첫 실행 지연 |
| `MANYAK_CREDIT_EXPIRY_CLEANUP_BATCH_SIZE` | `1000` | 주입 없음 | 후보 조회와 회차 전체 처리의 최대 만료 로트 행 수 |
| `MANYAK_GUEST_TRIAL_STORYLINE_LIMIT` | `5` | 주입 없음 | |
| `MANYAK_GUEST_TRIAL_STORY_CREATION_LIMIT` | `1` | 주입 없음 | |
| `MANYAK_GUEST_TRIAL_CHAT_TURN_LIMIT` | `5` | 주입 없음 | |
| `MANYAK_GUEST_TRIAL_CHAT_IMAGE_LIMIT` | `5` | 주입 없음 | |
| `MANYAK_GUEST_TRIAL_ENABLED` | `true` | 운영 `services/server.env` | `false`면 게스트 체험 예약 4종을 모두 체험 소진으로 거절하고 체험 조회를 소진 상태로 응답<br>운영은 `false` |

<br>

**4. 관측**

| 이름 | 기본값 | 주입 출처 | 비고 |
|---|---|---|---|
| `MANYAK_ANALYTICS_AMPLITUDE_ENABLED` | `false` | 운영 `services/server.env` | |
| `MANYAK_AMPLITUDE_API_KEY` | 빈 값 | 운영 호스트 비밀값 파일 | 비어 있으면 발행 생략 |
| `MANYAK_OTLP_METRICS_ENABLED` | `false` | 운영 `services/server.env`<br>전송 URL은 같은 호스트의 otel-agent(`http://otel-agent:4318/v1/metrics`), 관측 서버 인증은 otel-agent가 붙임 | 관측 서버의 Prometheus로 전송 |
| `SENTRY_DSN` | 빈 값 | dev 비밀값과 운영 호스트 비밀값 파일 | |

<br>

**5. 다른 도메인이 관리하는 값**

| 이름 | PAYMENT가 쓰는 곳 |
|---|---|
| `MANYAK_AUTH_JWT_SECRET` | 이용내역 커서 봉인 키의 파생 원본<br>바꾸면 발급된 커서가 무효 |
| `MANYAK_ANALYTICS_DEVICE_ID_PEPPER` | 게스트 체험 카운터 키의 해시<br>바꾸면 기존 게스트의 사용량이 새 키로 분리 |

<br>

### 6-4 배포 조건

| 확인 항목 | 기준 | 자동 여부와 한계 |
|---|---|---|
| 상품 변경 | 수량과 가격 변경은 클라이언트 표시와 함께 검토<br>결제창 주소는 그로블 콘솔의 상품과 대조 | 수동 검토<br>서버는 주소가 어느 상품의 결제창인지 확인할 수 없음 |
| 정책 기본값 변경 | 설정 파일 변경은 오버라이드로 할 수 없는 상시 변경만 | 수동 검토 |
| 와이어 계약 변경 | 응답 형식이 바뀌면 서버와 클라이언트를 함께 배포 | 수동 검토 |
| 결제 제공자 추가 | 주문의 제공자 CHECK 제약을 넓히고 앱 주문의 제공자 참조 NOT NULL CHECK와 주문의 소비 대기 토큰, 환불 기준 시각 컬럼을 더하는 마이그레이션을 구매 적립 코드와 같은 릴리스에 포함<br>구매 적립 엔드포인트가 운영에 나간 뒤 인앱 결제가 든 앱을 출시 | 수동 검토<br>제약은 실제 PostgreSQL에서 DB 문서 생성 스크립트로 검증 |
| 스토어 상품 | Play Console과 App Store Connect의 상품 ID 6종이 설정의 상품 ID와 같고 소모성이며 가격이 설정의 앱 가격과 같음<br>Play Console은 한 번에 여러 개 구매를 허용하지 않음<br>Play Console의 일회성 제품은 결제 권한이 든 빌드를 테스트 트랙에 올린 뒤 등록 | 수동 검토<br>서버는 스토어의 가격을 확인하지 않음 |
| Google Play 서비스 계정 | Play Console 개발자 계정의 사용자로 초대돼 있고 Google 문서가 결제 API에 요구하는 두 권한(View financial data, orders, and cancellation survey responses와 Manage orders and subscriptions)이 있음 | 수동 검토<br>배포 뒤 dev에서 라이선스 테스트 구매 1건으로 확인 |
| App Store 서버 알림 | App Store Connect에 운영과 Sandbox URL을 각각 버전 2로 등록<br>수신 주소는 TLS 1.2 이상<br>Sandbox 결제는 유료 앱 계약과 은행, 세금 정보가 모두 활성인 뒤에 됨(Apple TN3186) | 수동 검토<br>배포 뒤 서버 알림 지표의 `invalid`가 늘지 않는지 확인<br>Sandbox 구매에서 구매 알림 지표의 `completed`나 `duplicate`가 느는지 확인 |
| 만료 로트 자동 정리 | 기본 활성화, 앱 내 고정 지연 작업과 만료 후보 인덱스 사용<br>주기·초기 지연 1초, 회차 전체 최대 1,000행, 실행 `duration_ms` 목표 4,900 이하<br>이 조건에서 최소 처리량은 약 10,169행/분으로 임의의 60초 구간당 6,000행 부하를 지원 | 배포 뒤 `credit_expiry_cleanup_completed`의 `duration_ms`와 `failed_wallets` 확인<br>스캔 직후 만료된 6,000행도 최악에 40.3초 이내 처리해 19.7초 여유<br>주기·초기 지연·배치 한도 변경, 4.9초 초과 실행, DB 장애나 반복 실패 때는 이 처리량 근거가 적용되지 않음 |
| Google Play 실시간 알림 | Pub/Sub 토픽에 `google-play-developer-notifications@system.gserviceaccount.com`의 게시자 권한<br>환경마다 푸시 구독을 만들고 인증에 전용 서비스 계정과 위 대상 지정<br>Play Console의 수익 창출 설정에서 토픽을 지정하고 정기 결제와 일회성 상품의 모든 알림을 선택한 뒤 시험 알림 전송 | 수동 검토<br>시험 알림의 INFO 로그와 지표 `test` 확인 |
| App Store 인앱 구매 키 | App Store Connect의 사용자 및 액세스, 통합, 인앱 구매에서 발급<br>키 ID, 발급자 ID, 개인 키를 환경 변수로 주입 | 수동 검토<br>배포 뒤 1시간 안에 알림 이력 대사 완료 로그 확인 |
| 약관과 처리방침 | 이용약관 제8조의2의 구매 채널과 앱 구매분의 가격, 환불 절차, 처리방침의 결제 플랫폼 항목을 개정<br>개정은 적용일 30일 전에 공지하고 회원에게 서비스 화면으로 알림<br>인앱 결제가 든 앱은 적용일 이후 출시 | 수동 검토 |
| 채팅 턴 대사의 행 단위 전환 | CHAT의 차감 연결 컬럼 마이그레이션과 행 단위 대사 코드를 같은 릴리스에 포함<br>새 코드의 채팅 턴 차감은 참조 종류 `CHAT_TURN`으로 기록하고 참조 종류 `CHAT`인 차감(배포 전, 혼재 배포 중 구버전, 롤백 이미지)은 그룹 규칙으로 계속 처리하므로 시각 설정이나 전환 장치 없음 | 수동 검토<br>`ref_type`은 제약 없는 문자열 컬럼이라 구버전 이미지가 새 값을 읽어도 오류 없음 |
| 원장 부분 인덱스 생성 | `credit_transactions`의 행 수를 확인하고 마이그레이션 트랜잭션 안의 일반 `CREATE INDEX`로 적용<br>현재 운영 규모에서는 잠금 시간이 짧음 | 수동 검토<br>행 수가 수백만을 넘으면 `lock_timeout`을 두고 배포 시간대 조정 |
| 만료 후보 부분 인덱스 | `idx_credit_lots_expiry_due`는 만료시각, 회원 ID 순서로 `remaining > 0` 행을 찾음<br>V138 마이그레이션으로 생성하고 DB 문서 생성 스크립트로 검증 | 수동 검토<br>EXPLAIN 계획과 배치 로그의 실행 시간으로 처리량 확인 |
| 채팅 턴 가격의 모델 표 이관 | 운영 `credit_policies`에 `chat_turn_cost` 행이 있으면 배포 전 삭제<br>남아 있으면 갱신마다 모르는 키 경고만 남고 가격에는 영향 없음<br>정책값 응답의 `chatTurnCost`는 웹이 모델 목록으로 옮긴 뒤 다음 릴리스에서 제거 | 수동 검토 |
| 원장 사유 추가 | 저장소 CHECK 제약, 이용내역 분류, 대사 대상 여부를 같은 릴리스에서 반영 | 분류 매핑 누락은 컴파일 시 탐지<br>제약은 수동 검토 |
| 컬럼 제거 | 그 컬럼을 읽는 구버전 컨테이너가 사라진 다음 릴리스에서 제거 | 수동 검토 |
| 마이그레이션 | 기동 시 실행하므로 새 마이그레이션은 해당 코드보다 먼저 적용<br>재실행해도 같은 결과 | 기동 시 자동 적용<br>마이그레이션 경로 변경 PR은 `tbls lint`와 `dbdoc/` 비교를 CI에서 자동 실행 |
| 코드 테스트 | 전체 테스트 통과 | CI 자동 |
| 컨테이너 기동 | 컨테이너 헬스체크와 `/actuator/health` `UP` | CI 자동<br>결제 제공자 연결은 검사하지 않음 |

<br>

### 6-5 설정 변경

| 변경 대상 | 변경 위치와 적용 | 확인 조건 |
|---|---|---|
| 보상액, 간편 제작과 이미지 소모액, 월 상한 | 관리자 API로 정책 오버라이드 기록 또는 삭제<br>갱신 주기 안에 반영<br>재배포 없음 | 정책값 조회의 값, 변경 로그, 감사 로그<br>종료 시각이 있으면 자동 복귀 |
| 채팅 턴 가격 | 채팅 도메인의 `chat_models` 행 수정<br>다음 요청부터 반영 | 정책값 조회의 `chatTurnCost`와 모델 목록의 값 |
| 회원별 이프 보정 | 관리자 API로 지급 또는 회수 | 회원 상세의 잔액<br>감사 로그 |
| 정책 기본값 | 환경 변수 또는 설정 파일 변경 후 서비스 재배포 | 기동 로그의 현재 유효값 |
| 웹훅 시크릿 | 그로블 콘솔에서 교체 뒤 호스트 비밀값 파일 변경 후 서비스 재배포 | 교체 기간에는 이전 서명 헤더로 검증<br>웹훅 지표의 `invalid`가 늘지 않음 |
| Google Play 서비스 계정 키 | 새 키를 발급해 호스트 비밀값 파일 변경 후 서비스 재배포<br>확인 뒤 이전 키 삭제 | Google Play 구매 지표의 `error`가 늘지 않음 |
| 상품 수량과 가격 | 설정 파일 변경 후 재빌드<br>그로블 결제창 금액, Play Console과 App Store Connect의 상품 가격도 함께 변경 | 상품 목록의 값<br>이미 생성된 대기 주문은 생성 시점의 값 유지<br>앱 주문의 가격은 적립 시점의 설정값 |
| 체험 한도 | 환경 변수 변경 후 서비스 재배포<br>카운터는 리셋하지 않음 | 새 한도 이상 쓴 기기는 즉시 소진 상태 |
| 게스트 체험 닫기와 다시 열기 | 스위치를 열거나 닫기 전에 웹 공지사항에 제공 여부와 한도를 먼저 게시한다. 이용약관 v1.8 제6조(2027-01-15 시행)는 제공 여부를 공지사항 등 서비스 화면으로 알리도록 정한다.<br>운영 `services/server.env`의 `MANYAK_GUEST_TRIAL_ENABLED`를 바꾼 뒤 `deploy.sh sync`와 서비스 재배포<br>되돌리기는 `true`로 바꾸고 재배포<br>카운터를 건드리지 않아 기존 게스트 사용량이 그대로 이어짐 | 닫으면 게스트 체험 조회가 4종 모두 소진 상태이고 게스트의 AI 요청은 402<br>닫힘 거절 로그와 지표가 일반 체험 소진과 따로 늘어남<br>회원 체험 사용량은 그대로 |
| 배치 주기와 활성화 | 환경 변수 변경 후 서비스 재배포 | 대사 로그 |
| 만료 정리 배치 설정 | `MANYAK_CREDIT_EXPIRY_CLEANUP_ENABLED`, 주기, 초기 지연 또는 배치 크기를 변경한 뒤 서비스 재배포 | 설정을 바꾸지 않아도 기본 켬, 1초 고정 지연·첫 실행 지연과 회차 총 1,000행 한도 적용<br>`credit_expiry_cleanup_completed`의 `duration_ms`가 4,900 이하이고 `failed_wallets`가 0인지 확인<br>값을 조정하면 임의의 60초 구간당 6,000행과 동시 만료 6,000행의 근거를 다시 계산 |
| 지표 전송 | `services/<서비스>.env` 변경 후 `deploy.sh sync`와 재배포 | |

<br>

### 6-6 적용과 복구

**1. 적용 순서**

| 순서 | 작업 | 확인 항목 |
|---|---|---|
| 1 | 설정과 시크릿 확인 | 새 비밀값 키, 상품 설정, 마이그레이션 순서 |
| 2 | 동반 배포 확인 | 클라이언트와 함께 배포해야 하는지와 배포 순서<br>원장 사유 추가는 제약 마이그레이션이 먼저 |
| 3 | 배포 실행 | |
| 4 | 적용 결과 확인 | 배포 후 확인 항목 |

<br>

**2. 진행 중인 요청**

| 상황 | 처리와 한계 |
|---|---|
| 롤링 교체 중 웹훅 | 어느 컨테이너가 받아도 멱등 키와 주문 상태로 같은 결과 |
| 롤링 교체 중 앱 구매 적립과 서버 알림 | 어느 컨테이너가 받아도 제공자 참조 유니크와 주문 상태로 같은 결과<br>끊긴 적립 요청은 앱이 같은 구매 증빙으로 다시 보냄 |
| 구매 적립이 없는 이미지로 롤백 | 앱의 구매 적립 요청은 없는 경로로 응답받고 구매는 소비되거나 종료되지 않은 채 남음<br>다시 배포하면 앱의 재요청으로 적립<br>Google Play 구매는 3일 안에 소비되지 않으면 자동 환불 |
| 롤링 교체 중 선차감 | 구버전 컨테이너의 환불 코드가 끊기면 대사가 보정 |
| 롤링 교체와 롤백 중 채팅 턴 대사 | 구버전 대사는 참조 종류 `CHAT_TURN`을 지원하지 않는 종류로 보고 환불하지 않으며 새 대사는 참조 종류 `CHAT`을 그룹 규칙으로만 처리<br>어느 버전이 먼저 실행돼도 같은 차감이 두 번 환불되지 않음<br>롤백한 구버전의 이용내역은 `CHAT_TURN` 참조 행의 제목을 비우고 관리자 채팅 이프 합계에서 그 행을 빼는 표시 차이만 있음 |
| 롤링 교체 중 배치 | 두 컨테이너가 동시에 실행해도 잠금과 재확인으로 중복 환불 없음 |
| 컨테이너 강제 종료 중 웹훅 처리 | 트랜잭션이 롤백되면 적립과 회수 모두 없음<br>그로블이 재전송하면 다시 처리 |

<br>

**3. 복구**

자동 복구가 실행돼도 서비스가 정상으로 돌아오지 않았을 수 있으므로 실제 서버 상태를 확인한다.

| 상황 | 복구 방식 | 한계와 확인 사항 |
|---|---|---|
| 새 컨테이너 헬스체크 실패 | 새 컨테이너만 지우고 기존 컨테이너가 계속 서비스 | 실패한 다이제스트는 호스트가 기록해 다시 시도하지 않고, 배포 잡의 스모크가 실패하면 `:prod`를 직전 다이제스트로 되돌림 |
| 배포는 정상이나 동작 오류 | revert 커밋 릴리스 또는 `Prod Rollback (GHCR :prod)` 워크플로나 호스트 `deploy.sh <서비스> rollback`으로 직전 이미지 재배포 | health 기반 자동 복구는 결제 실패를 탐지하지 않음 |
| 잘못 지급한 이프 | 원장이 불변이라 자동 회수 없음<br>관리자가 확인 뒤 관리자 API로 회수 | 정책 오버라이드를 삭제해 추가 지급을 멈춤<br>삭제는 갱신 주기 뒤 반영되므로 정책값 조회로 확인<br>이미 소진한 이프는 부족분으로 남음 |
| 마이그레이션 적용 후 되돌리기 | 적용된 마이그레이션은 되돌리지 않음 | 새 컬럼과 제약 확장은 구버전 코드와 호환되도록 추가 |
| 설정 오류 | 잘못된 시크릿을 이전 값으로 복구 후 서비스 재배포 | 이미지 태그 복원만으로 설정은 복원되지 않음 |

<br>

**4. 회원 체험 스냅샷 운영 보정**

로그인 헤더 누락 같은 확인된 제품 결함으로 회원 체험이 소진 상태로 잘못 기록된 계정만 운영자가 보정한다. 정상 제품 경로에는 스냅샷 재실행이나 사용자 복구 기능을 두지 않는다. 스냅샷은 제품 동작상 1회이지만 데이터까지 되돌릴 수 없는 것은 아니다. ([4-1-4 체험 예약, 복원, 스냅샷](4-1-PIPELINES.md#4-1-4-체험-예약-복원-스냅샷), 삭제 전 원문 `8aa505c:docs/spec/4-backend-server-spec.md`의 "회원 체험 시드 운영 보정")

| 순서 | 작업 | 조건과 이유 |
|---|---|---|
| 1 | 대상 확인 | 지원 요청과 로그인 요청 관측으로 결함을 확인하고 공개 `user_id`를 내부 `users.id`로 바꾼다<br>단순한 체험 추가 요청에는 쓰지 않는다<br>재가입 계정(`users.rejoined_at`이 있음)은 의도적으로 소진 상태로 시작하므로 보정하지 않는다. 보정하면 탈퇴와 재가입을 반복해 무료 체험을 다시 받는 우회로가 열린다(KNK-1053) |
| 2 | 현재값 기록 | `users.member_trial_seeded_at`과 Redis `member_trial:{users.id}:{카운터}`의 간편 제작, 채팅 턴, 채팅 이미지 세 카운터 값을 기록한다<br>원본 기기 식별자는 조회하거나 기록하지 않는다 |
| 3 | 마커 판정 | `member_trial_seeded_at`이 없으면 보정하지 않고 올바른 헤더로 들어오는 다음 로그인의 스냅샷에 맡긴다<br>값이 있으면 그대로 둔다. 지우면 다음 로그인과 보정이 겹쳐 다시 잘못 기록될 수 있다 |
| 4 | 사용량 반영 | 키가 없으면 사용량 0(체험 전량 남음)이다. 전량 복구는 키 삭제, 부분 복구는 `0` 이상 한도 이하의 사용량으로 설정<br>스토리라인 생성은 회원에게 무료라 회원 키가 없고 보정 대상이 아니다 |
| 5 | 원자적 변경 | 운영 스크립트는 2에서 읽은 값과 현재값이 모두 같을 때만 세 키를 한 번의 Lua 실행에서 바꾼다<br>값이 달라졌으면 그사이 사용이 있었으므로 중단하고 다시 산정한다 |
| 6 | 기록과 확인 | 지원 요청에 사유, 대상 공개 식별자, 변경 전후 사용량, 실행자와 시각을 남긴다<br>키 원문, 토큰, 기기 식별자는 남기지 않는다<br>다음 회원 요청이 남은 체험을 먼저 쓰는지 확인한다 |

이 절차는 사고 복구 수단이다. `X-Manyak-Device-Id`를 보내야 하는 로그인 계약을 완화하지 않으며 클라이언트는 이 보정을 전제로 헤더 없이 로그인을 요청하지 않는다.

<br>

### 6-7 배포 후 확인

| 확인 항목 | 자료 | 기준 |
|---|---|---|
| 기동 | 배포 출력의 이미지와 컨테이너 상태, 헬스체크 `/actuator/health`, 스모크 테스트 | 의도한 이미지로 기동, `UP` |
| 정책값 | 기동 로그의 현재 유효값, 정책값 조회 | 의도한 값 |
| 상품 | 상품 목록 조회 | 6종의 수량과 가격 |
| 웹 결제 | 웹훅 지표의 `result` 분포 | `invalid`와 `ignored`가 배포 전과 같은 수준 |
| 앱 결제 | Google Play와 App Store 구매 지표의 `result` 분포, 서버 알림 지표 | `rejected`, `error`, `invalid`가 배포 전과 같은 수준 |
| 앱 결제 설정 | 실행 중인 서버 컨테이너의 패키지 이름과 번들 ID, 서비스 계정 키, 실시간 알림 대상과 서비스 계정, 인앱 구매 키 변수의 존재 | 의도한 값<br>키 값은 출력하지 않음 |
| 소모와 환불 | 대사 로그 | 보정이 급증하지 않음 |
| 출석과 결제 | 출석, 구매, 환불 이벤트 | 배포 전과 같은 수준 |
| 체험 | 요청 로그의 `/api/v1/users/me/trials` 서버 오류 비율 | 배포 전과 같은 수준 |
| 게스트 체험 닫힘 | 실행 중인 서버 컨테이너의 `MANYAK_GUEST_TRIAL_ENABLED`, 기기 헤더만 단 체험 조회 | 운영값이 `false`이면 4종 모두 `used`가 `limit`과 같음 |

<br>

### 6-8 배포 실패 진단

| 실패 상황 | 확인할 자료와 위치 | 원인별 조치 |
|---|---|---|
| 기동 중 설정 검증 실패 | 시작 로그의 예외 메시지 | 상품 설정과 정책 기본값 중 오류가 난 값 수정 후 서비스 재배포 |
| 웹 주문 생성이 전부 처리 불가 | 웹훅 시크릿과 결제창 주소 설정 | 주입 참조 확인 후 서비스 재배포 |
| 웹훅이 전부 검증 실패 | 웹훅 지표 `invalid`, 그로블 콘솔의 시크릿 | 시크릿 불일치면 값 교체<br>시각 범위 밖이면 서버 시계 확인 |
| 웹훅은 성공 응답인데 적립이 없음 | 웹훅 무시 WARN의 사유 | 주문을 찾지 못했으면 결제창 `ref` 전달 확인<br>금액 불일치면 그로블 결제창 금액과 상품 설정 대조 |
| Google Play 구매 적립이 전부 처리 불가 | 서비스 계정 키와 패키지 이름 설정 | 주입 참조 확인 후 서비스 재배포 |
| Google Play 구매 적립이 전부 연동 실패 | Google Play 구매 지표의 `error`, Play Console의 서비스 계정 권한 | 권한이 없으면 서비스 계정을 다시 초대<br>키가 폐기됐으면 새 키로 교체 |
| Google Play 구매 적립이 전부 거절 | 앱 구매 거절 WARN의 사유 분류 | 계정 식별값 불일치면 앱이 붙이는 값의 형식 확인<br>상품 불일치면 Play Console의 상품 ID와 설정 대조 |
| App Store 구매 적립이 전부 거절 | 앱 구매 거절 WARN의 사유 분류 | 번들 불일치면 번들 ID 설정 확인<br>환경 불일치면 앱 빌드와 서버 환경의 짝 확인<br>서명 검증 실패면 내장한 루트 인증서 확인 |
| App Store 환불이 회수되지 않음 | 서버 알림 지표, 알림 이력 대사 로그, App Store Connect의 알림 URL과 버전 | URL과 버전 2 등록 확인<br>`ignored`만 늘면 무시 사유 로그 확인<br>이력 대사 실패면 인앱 구매 키와 발급자 ID 확인 |
| Google Play 환불이 회수되지 않음 | 실시간 알림 지표, 무효 구매 대사 실패 로그, 무효 구매 지표 | 실시간 알림의 `invalid`가 늘면 대상과 푸시 서비스 계정 설정 확인<br>조회 실패면 서비스 계정 권한 확인<br>조회 구간보다 오래된 무효 구매는 관리자 회수로 처리 |
| 정책값이 바뀌지 않음 | 오버라이드 제외 WARN, 갱신 주기 | 키 오타와 범위 수정, 갱신 주기 대기 |
| 체험 경로가 전부 서버 오류 | Redis 연결 상태 | Redis 복구 |
