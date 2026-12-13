# 4-1 연동 계약: 웹

<br>

### 4-1-1 인증과 게스트 API

서버 요청 형식과 응답 해석은 공통 계약을 사용한다. ([공통 4-1](../4-1-CONTRACT.md))

| 웹 경로 | 계약 |
|---|---|
| `/api/auth/[...nextauth]` | Auth.js 로그인, 콜백, 세션과 연동 전용 `link-*` |
| `/api/auth/signup-consent` GET | 가입 대기의 동의 상태와 만료 시각. 없으면 404. `no-store`, 대기 코드 노출 금지 |
| 같은 경로 DELETE | 대기 쿠키 삭제. 서버 코드는 TTL로 만료 |
| `/api/auth/session-refresh` POST | 브라우저의 단일 재발급. 204, 확정 만료 401과 `x-manyak-session-expired: 1`, 일시 실패 503 |
| `/api/auth/popup-complete?attempt=<UUID>` | `authenticated`, `consentRequired`만 알림. 토큰과 회원 정보 전송 금지 |
| `/api/v1/guests/consents` GET과 POST | `guestPrivacy.requiredVersion`, `needsConsent` 조회 및 해당 버전 저장. 같은 버전과 `false` 응답으로 완료 확인 |

공용 BFF 프록시의 헤더와 요청 타임아웃은 공통 웹 구조를 사용한다. ([BFF 프록시](4-4-EXECUTION.md#4-4-2-토큰-재발급과-종료), [요청 타임아웃](../../../../platform/CLIENT/WEB/AGENTS.md))

| BFF가 백엔드로 보내는 헤더 | 계약 |
|---|---|
| `X-Manyak-Platform`, `X-Manyak-App-Version` | 프록시와 서버 직접 호출의 모든 요청에 `web`과 웹 릴리스 버전(`package.json`의 `version`)을 함께 실음. 버전만 실으면 Android로 판정되므로 따로 싣지 않음. 브라우저가 보낸 같은 이름의 값은 덮어씀 |
| `x-vercel-ip-country`, `Accept-Language` | 프록시는 들어온 헤더를 그대로 넘김. 프록시를 거치지 않는 소셜 인증과 가입 완료는 요청의 두 값만 직접 실음. 값이 없으면 생략. 쿠키, 주소 같은 다른 헤더는 옮기지 않음 |

백엔드는 플랫폼이 `web`일 때만 국가 헤더로 가입, 결제 운영 알림의 요청 국가를 정하고, 언어 헤더로 요청 언어를 정한다. 국가 헤더는 Vercel이 들어오는 요청마다 덮어쓰는 값이라 Vercel 배포를 전제로 믿는다. 다른 곳으로 배포를 옮기면 그곳의 국가 값으로 바꾸고, 브라우저가 보낸 같은 이름의 헤더는 지운다. ([요청 헤더](../../BACKEND/4-2-CONTRACT.md#4-2-1-공통-규칙과-헤더), [운영 Slack 알림](../../../../platform/BACKEND/2-OBSERVABILITY.md#2-2-운영-slack-알림))

<br>

### 4-1-2 법적 콘텐츠

| 항목 | 연동 |
|---|---|
| 본문 | 웹 법적 콘텐츠 모듈의 시행일, 표시 버전과 본문 |
| Android 공급 | `WEB_BASE_URL/terms`, `/privacy`의 같은 본문을 WebView로 표시 |
| 동의 요구 버전 | 백엔드 `MANYAK_LEGAL_TERMS_VERSION`, `MANYAK_LEGAL_PRIVACY_VERSION` |
| 개정 | 재동의가 필요한 개정만 요구 버전 변경. 그 밖의 문구 개정은 공지 후 시행일부터 적용 |
| 시행일 | 공지 기간과 실제 공개일 확인. 미래 시행일을 현재 시행본으로 표시하지 않음 |
| 조항별 시행 | 부칙 단서로 일부 조항만 먼저 시행하면 표시 시행일은 문서 전체의 시행일, 먼저 시행하는 조항과 날짜는 부칙과 개정 이력에 표시 |
| 사업자 정보 | 법적 본문과 분리한 사이트 상수. 통신판매업 신고번호, 호스팅서비스 제공자처럼 표시 값만 바뀌면 문서 버전 변경 없음. 공정거래위원회 사업자정보 주소는 사업자등록번호의 숫자로 만듦 |
| 문의 이메일 | 사이트 상수의 공식 문의 이메일과 약관 제16조, 처리방침 17항, 게스트 동의 문구의 주소가 같음 |

본문 변경 자체가 서버의 요구 버전을 바꾸지 않는다. ([공통 2-2-2 문서 동일성과 버전 구분](../2-2-REQUIREMENTS.md#2-2-2-로그인과-동의))
