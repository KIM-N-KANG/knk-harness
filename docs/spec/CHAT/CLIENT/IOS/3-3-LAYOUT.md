# 3-3 화면 배치: iOS

<br>

### 3-3-1 채팅방과 목록

| 요소 | iOS 표현 |
|---|---|
| 채팅방 셸 | 탭 바 없음. 대화가 화면 끝까지 그려지고 시스템 내비게이션 바가 위에, 입력 영역(하단 막대)이 아래에 붙어 대화가 둘 뒤로 지나감. 입력 영역은 홈 표시기 위, 키보드가 열리면 키보드 바로 위 |
| 헤더 | 시스템 내비게이션 바. 시스템 뒤로 버튼, 그 바로 오른쪽의 inline 스토리 제목([공통 UI IOS I-226](../../../../ui/IOS/DECISIONS.md#i-226)), 오른쪽에 모델 버튼(지금 모델 이름과 아래 꺾쇠, 시스템 막대 글자), 고정 간격, 더보기 순. 늘 표시하고 숨기지 않음. 위 가장자리는 시스템 스크롤 가장자리 효과이고 그 위 대화에 화면 바탕색(surface, 불투명도 chatEdgeVeilOpacity)을 막대 높이만큼 깔아 section에 걸쳐 사라지게 함. 뒤로 지나가는 이미지의 밝기와 상관없이 앱의 라이트, 다크 모양을 따름 ([공통 UI IOS I-221](../../../../ui/IOS/DECISIONS.md#i-221), [I-242](DECISIONS.md#i-242), [I-360](DECISIONS.md#i-360), [I-361](DECISIONS.md#i-361)) |
| 헤더와 안전 영역 | 막대 바탕과 안전 영역은 시스템이 맡음 |
| 방 불러오기 | 내비게이션 바 아래 가운데 앱 공용 진행 표시(300ms 지연, 그 안에 끝나면 없음). 끝나면 진행 표시가 150ms에 사라진 뒤 끝 위치를 잡은 대화와 입력 영역이 함께 150ms 페이드인. 첫 진입의 모델 버튼은 그 뒤 갈라져 나옴 ([I-244](DECISIONS.md#i-244)) |
| 메시지 | 사용자 입력은 전체 폭 밴드(backgroundNeutral), AI 응답과 프롤로그는 배경 없는 본문. 좌우 gutter, 위아래 passage 간격. 대화 맨 위와 헤더 아래 끝 사이는 section 24pt ([I-257](DECISIONS.md#i-257)) |
| 본문 글자 | 사용자 입력, AI 응답, 프롤로그와 응답 대기 문구는 bodyReading(MaruBuri)과 text 색. AI 생성 안내는 bodySmall, textSubtle, 가운데 정렬. 입력칸과 편집기는 bodyMedium |
| 입력 영역 | 바탕 없이 입력 상자 하나(surfaceRaised, textArea 모서리, 초점이 있으면 borderInput, 없으면 borderInputSubtle 테두리, 좌우 16pt와 위아래 8pt 바깥 여백). 상자 안 위는 블럭 목록(칸 사이와 목록 아래 border 구분선, 한 줄 칸 최소 높이 control로 도구 줄과 같은 높이, [I-246](DECISIONS.md#i-246)) 또는 일반 입력칸, 아래는 도구 줄. 도구 줄은 8pt 안쪽 여백(아래는 테두리 두께를 더함)과 8pt 간격으로 작성 칩(상황 추가, 블럭 입력일 때 대사 추가. labelSmall, 보이는 높이 controlSmall, backgroundNeutralRaised 캡슐)과 같은 바탕의 원형 설정 버튼, 그리고 4pt 간격으로 붙은 비용 버튼과 controlSmall 원형 전송(보낼 수 있으면 brand, 아니면 backgroundDisabled) 순이고 터치 영역은 모두 44pt. 편집기가 화면에 있는 동안은 입력 영역이 아래로 내려가 숨고, 취소하거나 고친 입력을 보내면 올라옴(응답을 만드는 동안은 전송만 잠김) ([I-245](DECISIONS.md#i-245), [I-249](DECISIONS.md#i-249)). 대화는 입력 영역 뒤로 지나가고 아래 가장자리는 헤더와 같은 시스템 soft 가장자리 효과와 화면 바탕색 덧깔기. 덧깔기는 하단 막대 둘레까지라 키보드가 열려도 하단 막대 위 끝에서 사라지고, 편집기가 열려 하단 막대가 비면 키보드 위 끝에서 사라짐. 입력 상자와 그 안의 글자, 버튼, 상자 둘레는 뒤로 지나가는 이미지의 밝기와 상관없이 앱의 라이트, 다크 모양을 따름 ([I-108](DECISIONS.md#i-108), [I-241](DECISIONS.md#i-241), [I-360](DECISIONS.md#i-360), [I-361](DECISIONS.md#i-361)) |
| 맨 아래로 이동 | 입력 상자 위 가운데. 보이는 원 controlSmall 유리와 그 안쪽에 깐 같은 크기 surface 원(누르는 동안 유리와 함께 커짐), 아이콘 iconSmall과 text, 터치 영역 44pt, 보이는 원과 입력 영역 위 끝 사이 component(입력 상자와는 component와 compact). 뒤 내용과 상관없이 같은 모양 ([I-241](DECISIONS.md#i-241), [I-361](DECISIONS.md#i-361)) |
| 큰 글자 | 본문은 Dynamic Type 전 단계로 커지고 줄 높이는 토큰 비율을 유지. 헤더 제목과 모델 이름은 시스템 막대 글자로 한 줄. 엔딩 배지, 블럭 라벨과 비용 숫자는 줄을 바꾸거나 자리를 넓힘. 블럭 목록과 일반 입력칸은 내용만큼 자라고 키보드 위 남은 채팅방 높이의 30%를 넘으면 그 안에서 스크롤 ([I-108](DECISIONS.md#i-108)). 작성 칩, 설정과 전송은 칩 글자(labelSmall) 비율로 같은 높이로 커지고, 작성 칩 줄은 넘치면 가로 스크롤하며 밀 수 있는 쪽 끝을 edgeFadeWidth로 흐림. 접근성 크기에서는 비용과 전송을 칩 아래 오른쪽 줄로 내림 |
| 아이콘 버튼 | 턴 아래 버튼과 입력 수정 버튼은 보이는 크기 32pt의 고스트 아이콘 버튼과 터치 영역 44pt. 작은 조작의 터치 영역끼리 겹치지 않음. 아이콘은 Asset Catalog의 원본 SVG(입력 수정 `pen-outline`, 포크 `split-stroke-rounded`) |
| 투어 | 채팅방 전체 위 덮개. 딤 tourScrim은 대상 버튼을 6pt 넓힌 control 모양으로 뚫고, 스텝이 바뀌면 구멍이 200ms로 다음 대상에 옮겨 감. 헤더와 상태 바 영역도 덮음 |
| 투어 카드 | surfaceRaised, control 모서리, 안쪽 16pt, 폭 288pt(좁으면 좌우 16pt를 남기고 줄어듦), 그림자 없음. 하이라이트 아래 12pt, 아래 공간이 모자라면 위. 가로는 하이라이트 중앙, 가장자리에서는 그쪽 변. 제목 bodyLargeStrong, 설명 bodyMedium과 textSubtle. 아래 줄에 6pt 스텝 점(현재 textSubtle, 나머지 border), 건너뛰기(작은 글자 버튼), 다음과 완료(작은 주 버튼), 사이 4pt. 스텝마다 200ms에 8pt 아래에서 올라옴 |
| 이미지 안내 | 설정 시트가 다 올라온 뒤 시트 내용 전체를 tourScrim으로 덮고 실시간 이미지 행이 차지한 묶음 상자 칸만 뚫음. 가로는 상자 양 끝, 세로는 행 위아래 끝, 네 모서리 모두 상자와 같은 groupedRow 모서리이고 자리는 그려진 자리에서 잼 ([I-248](DECISIONS.md#i-248), [I-258](DECISIONS.md#i-258), [공통 UI IOS I-308](../../../../ui/IOS/DECISIONS.md#i-308)). 카드는 행 아래 12pt, 강조한 칸과 같은 groupedRow 모서리 ([I-259](DECISIONS.md#i-259)), 투어 카드와 같은 바탕과 안쪽 여백에 border 테두리 한 줄과 오른쪽 아래 작은 주 버튼 "확인". 열릴 때 행이 머리글 아래 보이도록 시트를 스크롤하고, 카드가 보이는 영역보다 길면 제목과 설명만 카드 안에서 스크롤해 "확인"을 늘 보임. 딤 550ms, 카드는 200ms 뒤 450ms로 등장, 퇴장 300ms ([I-105](DECISIONS.md#i-105)) |
| 작은 버튼 | 안내 카드의 버튼은 보이는 최소 높이 controlSmall 32pt, 가로 12pt, labelSmall, menuItem 모서리, 터치 영역 44pt. 편집기 버튼은 작은 버튼이 아니라 시스템 regular 버튼([I-108](DECISIONS.md#i-108)). 주 동작은 brand와 textInverse, 글자형은 바탕 없는 text. 선택지 실패의 다시 시도는 시스템 small 크기의 중립 버튼이고 터치 영역 44pt([공통 UI iOS I-201](../../../../ui/IOS/DECISIONS.md#i-201)) |
| 목록 카드 | 시스템 목록 행(행 눌림은 공용 덮개, [UI IOS I-230](../../../../ui/IOS/DECISIONS.md#i-230), [I-282](../../../../ui/IOS/DECISIONS.md#i-282)). 카드 사이 구분선 없음 ([I-241](DECISIONS.md#i-241)). 표지 폭 56pt, thumbnail 모서리. 글 영역은 표지 높이를 최소로 잡고 위아래 2pt, 제목과 미리보기는 위, 메타 줄(턴 수, 날짜)은 아래 끝이며 미리보기와 최소 8pt. 제목 줄 끝에 textSubtle 더보기(제목 글자 크기를 따라 커지고 터치 44pt), 삭제 중에는 그 자리에 진행 표시. 카드 목록 아래 여백 8pt. 큰 글자에서는 글 영역이 표지보다 길어져도 잘리지 않음. 골격도 같은 배치 |
| 목록 재정렬 | 새 활동순으로 카드가 이동. 동작 줄이기에서는 이동 없이 교체 |
| 응답 대기 | 공통 4:3 그림과 순환 문구. 실시간 이미지 대기는 순환 문구(bodyReading 한 줄)를 위에, 4:3 자리를 그 아래 본문의 글자와 이미지 간격(passage 둘)에 둠. 첫 조각에 대기를 같은 자리의 본문으로 교체 ([I-248](DECISIONS.md#i-248)). 문구 앞 점 세 개, 바뀔 때 글자별로 위로 빠지고 아래에서 떠오르는 교차, 4초 반짝임 띠. 4:3 자리는 Android와 같은 마스코트 그림 무대(backgroundNeutral 60%, overlay 모서리). 실시간 이미지를 끈 대기는 "다음 내용 준비 중"에 2초 띠. 동작 줄이기에서는 멈춤 ([I-250](DECISIONS.md#i-250)) |
| 진행 중 응답 | 확정 응답과 같은 조각, 간격과 뷰. 이미지 앞 줄바꿈과 이미지 뒤 빈 줄, 다음 글자가 오기 전 끝 줄바꿈은 그리지 않고 확정 본문도 앞뒤 줄바꿈을 버려 응답이 끝나도 자리가 그대로 ([I-248](DECISIONS.md#i-248)) |
| 턴 아래 버튼 행 | 다시 생성과 포크를 나란히. 왼쪽 12pt, 아래 20pt, 추천 위 12pt. 잠기면 아이콘을 비활성 색으로 |
| 입력 수정 버튼 | 사용자 입력 밴드 안 오른쪽 아래. 본문 아래 20pt, 밴드 아래 20pt, 오른쪽 12pt. 응답을 만드는 동안에도 잠긴 채 같은 자리에 두어 밴드 높이가 같음 ([I-248](DECISIONS.md#i-248)) |
| 편집기 | 사용자 입력과 같은 밴드, 세로 20pt와 가로 16pt. 입력칸은 입력 영역과 같은 입력 상자 모양(surfaceRaised, textArea 모서리, 초점 테두리)이고 내용만큼 자람. 버튼 행 위 12pt, 버튼 사이 8pt. 취소는 회색 띠 위의 중립 버튼(backgroundOnNeutral 바탕과 borderInputSubtle 테두리, [공통 UI IOS I-304](../../../../ui/IOS/DECISIONS.md#i-304)), 보내기는 주 동작 시스템 regular 버튼이며 잠기면 비활성 색 ([I-107](DECISIONS.md#i-107), [I-108](DECISIONS.md#i-108)) |
| 고치는 중 흐림 | 고치는 턴의 응답과 뒤의 턴, 추천 영역을 불투명도 40% |

공통 문구와 이미지 대기 그림을 적용하고 헤더는 겹침 대신 시스템 내비게이션 바이며([공통 UI IOS I-221](../../../../ui/IOS/DECISIONS.md#i-221)), 색, 글자와 간격은 `ManyakTheme` 토큰을 쓴다. ([공통 3-3](../3-3-LAYOUT.md), [공통 UI IOS 글자와 아이콘](../../../../ui/IOS/3-3-LAYOUT.md#3-3-5-글자와-아이콘))

<br>

### 3-3-2 시트, 알림창과 뷰어

| 요소 | iOS 표현 |
|---|---|
| 채팅 응답과 채팅 설정 시트 | 시스템 시트. 높이 단계 하나로 내용에 맞춤. 설정 묶음 상자는 surfaceGroupedRow 바탕과 groupedRow 모서리 ([공통 UI IOS I-308](../../../../ui/IOS/DECISIONS.md#i-308)). 위쪽 시스템 막대에 제목과 왼쪽 시스템 닫기 버튼. 이미지 안내 중에는 끌어내리기, 바깥 탭과 닫기 버튼을 잠금. 한 번에 하나만 열고 이프 부족 시트처럼 다른 시트를 띄우기 전에 닫음 ([I-105](DECISIONS.md#i-105)) |
| 모델 목록 | 목록 안 고르기처럼 행 끝 체크 표시(고른 행만 text 체크, [I-109](DECISIONS.md#i-109)). 행은 위아래 gutter, bodyLargeStrong 이름과 compact 옆 알약 비용 배지(backgroundOnNeutral, 좌우 compact 위아래 hairline, 이프 마크와 "N 이프" bodySmall, textSubtle), 배지 세로 가운데는 이름 첫 줄 대문자 높이의 가운데([I-362](DECISIONS.md#i-362)), inline 아래 bodyMedium과 textSubtle 설명. 공통의 테두리 칸과 연한 배경은 쓰지 않음 ([I-105](DECISIONS.md#i-105), [I-246](DECISIONS.md#i-246)) |
| 설정 행 | text 색 아이콘, 라벨(bodyLarge)과 설명(bodySmall, textSubtle), 오른쪽 시스템 스위치(brand 색). 위아래 compact, 최소 높이 control. 실시간 이미지는 라벨 오른쪽 dense에 모델 목록과 같은 비용 배지, 이미지 체험을 다 썼으면 그 앞에 iconSmall 안내 버튼(팝오버 폭 256pt, 안쪽 좌우 component 위아래 compact). 배지와 안내 버튼의 세로 가운데는 라벨 첫 줄 대문자 높이의 가운데([I-362](DECISIONS.md#i-362)). 접근성 크기에서는 아이콘을 숨기고 라벨, 비용과 안내 버튼을 위아래로 쌓음 ([I-246](DECISIONS.md#i-246)) |
| 비용 버튼 | 바탕 없는 캡슐 버튼. 이프 마크, 체험이면 취소선 정가(textSubtlest), "N 이프"(bodySmall, textSubtle), iconTiny 안내 아이콘 순이고 좌우 dense 위아래 inline, 누르는 높이 controlSmall. 블럭과 일반 입력 모두 도구 줄의 전송 왼쪽이고 간격은 4pt. 생성 중에도 누를 수 있음 ([I-108](DECISIONS.md#i-108), [I-246](DECISIONS.md#i-246)) |
| 비용 팝오버 | 시스템 팝오버(작은 화면에서도 팝오버 유지). 폭 256pt, 안쪽 gutter, 항목 간격 component. 제목 bodyMediumStrong, 항목은 라벨 bodyMedium과 dense 옆 모델 이름(bodyMedium, textSubtle), 체험 문구 bodySmall과 textBrand, 오른쪽에 마크 없는 "N 이프" bodyMedium. 구분선 아래 "합계" bodyMedium과 마크 붙은 금액 bodyLargeStrong. 접근성 크기에서는 고정 폭을 풀고 항목의 라벨, 모델 이름과 금액을 위아래로 쌓음. 설정 시트가 열리면 먼저 닫힘 ([I-246](DECISIONS.md#i-246)) |
| 확인 알림창 | 시스템 알림창. 머무르는 버튼은 왼쪽의 취소 역할 "취소"이며 공통 문구의 "그대로 두기"와 "남겨두기"를 대신함([공통 UI IOS I-211](../../../../ui/IOS/DECISIONS.md#i-211)). 삭제와 사라질 뒤 턴이 있는 입력 수정의 확정은 파괴 역할, 다시 생성, 마지막 턴 입력 수정과 포크는 기본 역할. 포크 확인의 확정 버튼은 "시작하기" ([I-103](DECISIONS.md#i-103)) |
| 삭제 중 | 알림창은 확정과 함께 닫힘. 채팅방은 화면 가운데 시스템 진행 표시(접근성 이름 "삭제 중")와 전체 조작 잠금, 목록은 해당 카드에 진행 표시와 카드 조작 잠금. 300ms 안에 끝나면 진행 표시 없음 |
| 메뉴 | 헤더 더보기가 여는 공용 옵션 시트([공통 UI IOS I-225](../../../../ui/IOS/DECISIONS.md#i-225)). 가운데 제목 "채팅 메뉴", 잔액 카드, "새 채팅 시작하기, 공유하기" 묶음 상자, "신고하기, 삭제하기(textDanger)" 묶음 상자 순이고 아이콘과 글자는 text([공통 UI IOS I-283](../../../../ui/IOS/DECISIONS.md#i-283), [I-247](DECISIONS.md#i-247)). 요청 중인 새 채팅과 공유, 새 채팅이나 포크 중의 "삭제하기"는 비활성. 고른 항목은 시트가 닫힌 뒤 처리 ([I-109](DECISIONS.md#i-109)) |
| 메뉴 잔액 카드 | 옵션 시트 묶음 목록의 제목 없는 첫 섹션 행이라 묶음 행과 같은 surfaceGroupedRow 바탕과 시스템 묶음 행 모서리, 안쪽 gutter([공통 UI IOS I-287](../../../../ui/IOS/DECISIONS.md#i-287), [I-305](../../../../ui/IOS/DECISIONS.md#i-305)). "내 이프"(bodyMedium, textSubtle)와 이프 마크 잔액(titleMediumStrong, 모르면 자리표시), 오른쪽에 compact 간격의 상자 안 캡슐 버튼(`ManyakInsetButton`, 보이는 높이 controlInset 36pt, labelLarge, 좌우 gutter, 터치 44pt) "내역"(backgroundOnNeutral 바탕, borderInputSubtle 테두리, text)과 "충전"(brand, textInverse). 접근성 크기에서는 버튼을 아래 줄로. "내역"은 메뉴가 닫힌 뒤 이프 내역 시트, "충전"은 PAYMENT의 iOS 이프 충전 화면 ([I-109](DECISIONS.md#i-109), [I-247](DECISIONS.md#i-247)) |
| 이프 내역 화면 | 화면 높이의 70% 시스템 시트. 위쪽 막대 고정, 목록만 스크롤. 목록을 끝까지 끌어도 시트는 닫히지 않음 ([I-104](DECISIONS.md#i-104)) |
| 이프 내역 머리글 | 시스템 내비게이션 바. 왼쪽 시스템 닫기, 제목 "이프 내역", 오른쪽 시스템 글자 버튼 "새로고침". 열릴 때 초점을 옮기지 않음. 새로고침 중 버튼 자리에 시스템 진행 표시(접근성 이름 "새로고침 중")와 잠금. 첫 조회 중과 첫 조회 실패에는 비활성 ([I-104](DECISIONS.md#i-104)) |
| 공유 시트 | 메뉴가 닫힌 뒤 시스템 공유 시트에 안내 문장과 발급한 웹 링크를 한 글로 전달. 턴이 없으면 "「{스토리 제목}」에 들어와 봤어요.<br><br>어떤 이야기냐면요… 👀<br><br>링크: {링크}", 턴이 있으면 "「{스토리 제목}」에 제 선택을 좀 섞어봤어요.<br><br>{턴 수}턴 뒤에 어떻게 됐냐면요… 👀<br><br>링크: {링크}". 스토리 제목이 비면 "삭제된 스토리". 공유 시트의 제목은 스토리 제목. 채팅방 메뉴와 채팅 목록 카드가 같은 글을 보냄 ([I-096](DECISIONS.md#i-096)) |
| 이미지 뷰어 | 공통 UI IOS의 전체 화면 뷰어. 상태 바 글자 밝게, 닫기 아이콘 버튼(접근성 이름 "닫기")은 안전 영역 안. 인물과 장면 이미지 같은 UI |
| 토스트 | 채팅의 실패, 저장 실패와 잠긴 입력 안내는 모두 짧은 표시 |

시트 높이, 알림창 역할, 뷰어 조작과 토스트 표시는 공통 UI IOS를 따른다. 이프 부족 시트와 충전 화면의 내용은 PAYMENT가 정한다. ([공통 UI IOS 시트와 덮개](../../../../ui/IOS/3-3-LAYOUT.md#3-3-3-시트-알림창과-덮개), [공통 UI IOS 화면 상태](../../../../ui/IOS/3-3-LAYOUT.md#3-3-4-공통-화면-상태), [PAYMENT iOS 표현](../../../PAYMENT/CLIENT/IOS/3-3-LAYOUT.md#3-3-1-공통-표현과-ios-요소))
