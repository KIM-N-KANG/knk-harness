# 4-2 컴포넌트 구조: iOS

<br>

### 4-2-1 책임과 의존 방향

| 구성 | 책임 |
|---|---|
| `ManyakCredit` | 출석과 내역 API, 정책과 체험 저장소 구현, 이프 충전 화면과 Store. 출석, 내역, 정책, 체험 포트를 구현<br>구매 상태 entity, App Store 결제와 상품 목록, 구매 적립 포트. 상품 목록과 App Store 구매 적립 API, 구매 앱 수명 객체 `CreditPurchases`와 그 구매 분석 이벤트([I-346](DECISIONS.md#i-346)), StoreKit 2 구현 `StoreKitBilling` |
| `ManyakCommon` | 정책, 체험, 출석, 내역 조회와 회원 잔액 및 출석 여부 포트, 내역 줄 entity. 부족 시트와 내역의 공용 절차, 내역 줄 문구, 출석 결과와 새로고침 실패 문구 |
| `ManyakDesignSystem` | 이프 마크와 수치, 잔액 카드와 내역 버튼, 부족 시트와 그 문구, 내역 행과 목록 상태 표현 |
| `ManyakMy` | 회원 잔액과 출석 여부 포트를 회원 정보 기준 저장소로 구현 ([I-086](DECISIONS.md#i-086)) |
| `ManyakChat`, `ManyakCreate` | 동작별 적용가와 잔액 선검사, 입력 보존, 부족 상태와 분석 이벤트 |
| 앱 타깃 `Manyak` | 시작 때 정책 조회, 회원 체험 조회, 공용 값 전달과 충전 목적지 조립. 무료 충전 탭의 친구 초대 줄은 `ManyakMy`의 줄을 넘김. 체험 저장소를 정리 등록 배열에 등록<br>`CreditPurchases`를 한 번 만들어 회원 공개 식별자와 앱 전체 토스트를 넘기고, 앱 수명 동안 거래 갱신을 받으며 시작, 포그라운드 복귀와 회원 변경 때 재전송을 부름 |
| `ManyakNavigation` | 처음 탭(구매, 무료 충전, 내역) 라우트 값과 푸시 경로의 `tab` 해석 |
| 앱 호스트 테스트 `ManyakAppTests` | 앱을 호스트로 두고 StoreKitTest와 로컬 StoreKit 구성 파일로 `StoreKitBilling`과 적립 경로를 확인 ([I-345](DECISIONS.md#i-345)) |

충전 화면과 부족 시트는 같은 출석 구현을, 충전 내역 탭과 채팅 메뉴는 같은 내역 구현을 쓴다. `ManyakChat`과 `ManyakCreate`는 `ManyakCredit`과 `ManyakMy`를 참조하지 않는다. 공용 절차는 상태 변경을 호출 Store에 전달하고 별도 Store를 만들지 않는다. StoreKit은 `ManyakCredit`의 `StoreKitBilling` 한 파일만 가져오고 StoreKit 타입은 그 밖으로 공개하지 않는다. 화면과 앱 타깃은 구매 상태 entity와 포트만 본다. 어느 타깃도 웹 충전 주문 API를 부르지 않는다. ([I-340](DECISIONS.md#i-340)) ([공통 4-1](../4-1-CONTRACT.md), [IOS 기반 1-2](../../../../platform/CLIENT/IOS/1-COMPONENT-ARCHITECTURE.md#1-2-모듈과-허용-의존))
