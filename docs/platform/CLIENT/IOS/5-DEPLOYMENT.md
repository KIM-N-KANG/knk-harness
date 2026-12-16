# 5 배포: iOS

기준: [검증](4-VERIFICATION.md).

<br>

### 5-1 빌드와 환경

현재 기준은 최소 배포 대상 iOS 26, Xcode 27 이상과 Swift 6 언어 모드다. 출시 빌드를 만드는 Xcode Cloud 워크플로는 Xcode 27.2로 고정하고 다르면 빌드가 멈춘다([I-193](DECISIONS.md#i-193)). 대상 기기와 화면 방향은 [공통 UI IOS 요구사항](../../../ui/IOS/2-2-REQUIREMENTS.md)을 따른다. 번들 ID는 `app.manyak`이며 바꾸지 않는다. 로컬 패키지가 최소 플랫폼으로 iOS 26을 선언하려면 패키지 도구 버전(`swift-tools-version`)이 6.2 이상이어야 한다(Xcode 27.2에서 확인, 2026-11-28). 라이브러리의 정확한 버전은 구현 저장소의 `Package.resolved`를 따른다.

| 설정 | Debug | Release |
|---|---|---|
| 서버 주소 | `https://dev-api.manyak.app/api/v1/`. 커밋하지 않는 xcconfig로 로컬 서버 덮어쓰기 가능 | `https://api.manyak.app/api/v1/` 고정 |
| 웹 주소 | `https://manyak.app`. 커밋하지 않는 xcconfig로 덮어쓰기 가능 | `https://manyak.app` |
| 평문 통신 | App Transport Security 예외 없음 ([I-191](DECISIONS.md#i-191)) | 예외 없음 |
| 제공자와 분석 키 | Debug용 Google iOS 클라이언트 ID와 서버 클라이언트 ID, Kakao 네이티브 앱 키, Amplitude 키 | Release용 같은 네 값 |
| Crashlytics | 수집 끔 | 수집 켬. 기기 빌드(Archive 포함)마다 빌드 단계가 dSYM 업로드. Firebase 설정 파일이 없으면 기기 빌드 실패 ([I-188](DECISIONS.md#i-188)) |
| 포맷과 린트 | 빌드에서 swift-format 검사와 SwiftLint 실행. 위반 시 빌드 실패. SwiftLint는 0.65.1 고정 바이너리를 SHA-256으로 확인해 씀 ([I-193](DECISIONS.md#i-193)) | 같음. Xcode Cloud도 같은 버전 |

| 값 | 저장과 주입 |
|---|---|
| 공용 빌드 설정과 버전 | 커밋하는 공용 xcconfig |
| 제공자와 분석 키 | 커밋하지 않는 비밀값 xcconfig. 예시 파일만 커밋. 로컬은 값이 없어도 빌드는 성공하고 해당 기능만 실행 시 실패. Xcode Cloud는 워크플로 환경 변수로 `App/ci_scripts/ci_post_clone.sh`가 비밀값 xcconfig를 만들고 Release 값이 하나라도 비면 빌드 실패 ([I-193](DECISIONS.md#i-193)) |
| 서명 팀 | 커밋하지 않는 개발자별 xcconfig. Xcode Cloud는 같은 스크립트가 워크플로 환경 변수로 만듦 |
| Google과 Kakao URL 스킴 | 비밀값 xcconfig의 값을 빌드 설정으로 `Info.plist`에 주입 |
| Firebase 설정 | `GoogleService-Info.plist`를 커밋. 환경 구분 없는 Firebase 프로젝트 하나. Debug와 시뮬레이터 빌드는 없어도 되고 Release 기기 빌드에는 필수 ([I-021](DECISIONS.md#i-021), [I-188](DECISIONS.md#i-188)) |
| APNs 인증 키 | Firebase 콘솔에 등록. 저장소와 문서에 두지 않음 |
| 수출 규정 | 앱 `Info.plist`의 `ITSAppUsesNonExemptEncryption = false`로 면제 신고. 첫 업로드에서 질문이 생략되는지 출시 담당자가 확인 ([I-189](DECISIONS.md#i-189)) |

키 값과 실제 경로는 문서와 저장소에 적지 않는다. 오픈소스 고지 목록은 빌드 단계에서 Swift Package Manager 의존성의 라이선스를 모아 만들고 번들 글꼴 두 종의 OFL은 저장소에 둔 원문을 더한다. 앱 타깃의 빌드 단계 스크립트가 앱의 `Package.resolved`에 있는 의존성마다 받은 소스의 라이선스 파일을 읽어 앱 번들의 JSON 하나로 쓰고, 찾지 못한 의존성이 있으면 Release 빌드를 실패시킨다. ([I-027](DECISIONS.md#i-027), [I-187](DECISIONS.md#i-187)) 앱 개인정보 라벨과 개인정보 매니페스트(`PrivacyInfo.xcprivacy`)는 첫 제출 전에 점검하는 항목이며 내용을 이 문서에 미리 적지 않는다. 앱 매니페스트는 앱 타깃 폴더에 두고 SDK는 각자 번들의 매니페스트를 쓴다. 라벨은 둘을 합친 Xcode 개인정보 보고서를 기준으로 답한다. 대상은 Amplitude와 Crashlytics가 보내는 데이터, UserDefaults처럼 사용 이유 신고가 필요한 API이고 연결한 SDK 버전의 공식 문서를 기준으로 쓴 뒤 개인정보 처리방침과 대조한다. ([I-028](DECISIONS.md#i-028))

<br>

### 5-2 CI

PR 검증 CI를 두지 않는다. ([I-184](DECISIONS.md#i-184)) 자동 검증은 PR을 올리기 전에 개발 Mac에서 돌리는 `scripts/verify.sh` 하나다. Xcode Cloud는 `main`의 출시 빌드만 만들고 PR을 검증하지 않는다([5-4](#5-4-출시)).

| 항목 | 내용 |
|---|---|
| 실행 계기 | 새 PR을 올리기 전과 열린 PR에 코드를 push하기 전. 문서와 에이전트 스킬만 바꾼 경우는 제외 |
| 단계 | swift-format 검사, SwiftLint, iOS 시뮬레이터 단위 테스트 전체, 시뮬레이터용 Debug 빌드 |
| 판정 | 한 단계라도 실패하면 실패. PR을 올리거나 push하지 않음 |
| 기록 | 단계별 결과, 걸린 시간과 검증한 커밋 해시를 PR 본문 검증 절에 남김. 머지 전에 기록이 PR의 끝 커밋에 대한 것인지 확인 |
| 강제 | 저장소의 `pre-push` 훅이 검증 통과 기록이 없는 코드 push를 막고 그 자리에서 `scripts/verify.sh`를 돌림. 클론마다 한 번 `git config core.hooksPath .githooks`로 켬 |
| 제외 | XCUITest, Release Archive, 서명과 업로드(Xcode Cloud가 함, [5-4](#5-4-출시)) |
| 비밀값 | 두지 않음. 비밀값 xcconfig 없이 빌드 |

GitHub Actions macOS 러너를 쓰던 구성([I-013](DECISIONS.md#i-013), [I-182](DECISIONS.md#i-182))은 [I-184](DECISIONS.md#i-184)로 대체했다.

<br>

### 5-3 버전과 서명

| 항목 | 규칙 |
|---|---|
| 마케팅 버전 | `CFBundleShortVersionString`. 1.0.0부터 시작하고 Android 버전과 별개. 버그 수정은 patch, 기능 추가는 minor |
| 빌드 번호 | `CFBundleVersion`. Xcode Cloud 빌드 번호(`CI_BUILD_NUMBER`). Xcode Cloud가 업로드할 때 이 번호를 쓰고 `ci_post_clone.sh`가 Archive의 빌드 번호도 같게 맞춤. 빌드마다 자동 증가하고 재사용하지 않음. 첫 Xcode Cloud 빌드 전에 App Store Connect의 Xcode Cloud 설정에서 다음 빌드 번호를 이미 올린 빌드보다 크게 정함 ([I-193](DECISIONS.md#i-193)) |
| 정의 위치 | 마케팅 버전은 공용 xcconfig 한 곳. 공용 xcconfig의 빌드 번호는 로컬 빌드용이며 올리지 않음 |
| 서명 | Xcode Cloud의 Apple 관리 클라우드 서명. 인증서, 프로비저닝 프로파일과 App Store Connect 키를 저장소, 문서, 다른 실행 환경에 두지 않음 ([I-193](DECISIONS.md#i-193)) |
| 서명 방식 | 자동 서명. 로컬 실기기 실행은 개발자별 xcconfig의 서명 팀으로 Xcode가 개발 인증서를 만듦 |

<br>

### 5-4 출시

```mermaid
flowchart TD
    A["origin/dev에서 release 브랜치 생성"] --> B["버전 커밋"]
    B --> C["main 릴리스 PR과 dev 버전 동기화 PR"]
    C --> D["main 병합 커밋에서 Xcode Cloud가 Release Archive"]
    D --> E["TestFlight 내부 테스트 자동 배포와 dSYM 확인"]
    E --> F["TestFlight 내부 테스터 실기기 검수"]
    F --> G{"검수 통과"}
    G -->|아니오| X["같은 release 브랜치에서 수정"]
    X --> C
    G -->|예| H["같은 빌드를 외부 테스터에 배포, 심사 제출과 병행"]
    G -->|예| I["같은 빌드로 App Store 심사 제출, 업데이트는 단계적 출시 선택"]
    I --> J{"심사 결과"}
    J -->|반려| X
    J -->|승인| K["출시와 중단 기준 관찰"]
```

1. `release/v{버전}` 브랜치를 `origin/dev`에서 만들고 공용 xcconfig의 마케팅 버전만 커밋한다. 빌드 번호는 Xcode Cloud가 정한다.
2. 같은 브랜치로 `main` 릴리스 PR과 `dev` 버전 동기화 PR을 낸다.
3. `main` 병합이 Xcode Cloud 워크플로를 시작해 그 커밋을 Release로 Archive한다. `ci_post_clone.sh`가 워크플로 환경 변수로 비밀값과 서명 팀 xcconfig를 만들고, Release 값 네 개나 서명 팀이 비면 빌드를 멈춘다. 워크플로의 Xcode가 27.2가 아니거나 `python3`가 없어도 멈춘다. Firebase 설정 파일과 앱 아이콘 원본(1024px 불투명)은 커밋돼 있어야 한다. 설정 파일이 없거나 받은 패키지에서 Crashlytics 업로드 스크립트를 찾지 못하면 dSYM 업로드 단계가 Archive를 멈춘다. 받은 패키지(`SourcePackages`)에서 라이선스 파일을 찾지 못한 의존성이 있으면 오픈소스 고지 생성 단계가 Release 빌드를 멈춘다.
4. Xcode Cloud가 TestFlight 내부 테스트 그룹에 배포한다. 빌드가 실패하면 Xcode Cloud 로그로 원인을 고쳐 `main`에 다시 넣는다. 첫 빌드에서는 로그의 Xcode와 `python3` 버전, 오픈소스 고지 생성 단계와 dSYM 업로드 단계가 받은 패키지를 찾았는지 확인한다. 같은 빌드의 dSYM이 Crashlytics에 올라갔는지 확인하고, 빌드 로그의 dSYM 업로드 단계가 성공했는데 콘솔에 없으면 Xcode Cloud 빌드 산출물의 dSYM을 콘솔에 직접 올린다.
5. TestFlight 내부 테스터로 실기기에서 로그인과 핵심 흐름을 완주한다.
6. 통과하면 같은 빌드를 외부 테스터에 배포하면서 같은 빌드로 App Store 심사에 제출한다. 관문은 내부 테스터 검수뿐이며 외부 테스터 배포는 제출을 기다리게 하지 않는다. 외부 테스트에서 문제가 나오면 출시 전에 제출을 철회하고 수정한다. 단계마다 다시 빌드하지 않는다. 버전 업데이트는 제출 전에 버전 페이지에서 단계적 출시를 선택한다. 첫 제출 전에는 앱 개인정보 라벨, 개인정보 매니페스트와 심사 전용 계정의 로그인 확인을 마친다.
7. 승인 뒤 출시하고 [중단 기준](../../../operations/DEPLOYMENT.md#9-4-ios-단계적-출시와-중단-기준)을 iOS 앱 버전별로 관찰한다. 기준을 충족하면 단계적 출시를 멈추고 수정판을 준비한다.

검수 실패나 심사 반려 뒤에는 같은 release 브랜치에 수정을 커밋하고 2단계부터 다시 한다. `main`에 들어간 수정은 새 Xcode Cloud 빌드 번호로 올라간다.

외부 테스터 배포와 App Store 제출은 Apple 심사를 거친다. 단계적 출시는 버전 업데이트에만 쓸 수 있어 첫 버전 1.0.0은 전체 출시이고 두 번째 버전부터 쓴다. 자동 업데이트 대상에게 7일 동안 1%에서 100%까지 정해진 비율로 나가며 합계 30일까지 멈출 수 있다. 수동 업데이트는 단계와 무관하게 받는다. ([I-029](DECISIONS.md#i-029)) 채팅, 제작과 결제는 로그인이 필요하므로 심사 전용 Google 계정을 만들어 운영 환경에서 가입과 로그인을 확인한 뒤 자격 증명을 App Store Connect의 심사 정보에만 적는다. 자격 증명은 문서와 저장소에 두지 않는다. ([I-026](DECISIONS.md#i-026)) 외부 로그인의 앱 전환, 앱 열기 링크와 푸시는 실기기와 설치 빌드를 명시해 검증한다. ([I-015](DECISIONS.md#i-015), [I-023](DECISIONS.md#i-023), [I-193](DECISIONS.md#i-193))
