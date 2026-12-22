# 3-2 화면 흐름

기준: [화면 구성](3-1-INFORMATION-ARCHITECTURE.md).

<br>

### 3-2-1 신고

```mermaid
flowchart TD
    Menu["옵션 또는 채팅 메뉴"] --> Close["앞 시트 닫기"]
    Close --> Form["신고 사유와 상세 입력"]
    Form -->|신고하기| Lock["입력, 닫기와 반복 전송 잠금"]
    Lock --> Result{"접수 결과"}
    Result -->|성공| Done["시트 닫기와 성공 안내"]
    Result -->|실패| Retry["입력을 유지하고 재제출 허용"]
    Retry --> Form
    Form -->|전송 전 닫기| Previous["원래 화면 유지"]
    Previous -->|다시 열기| Empty["사유 미선택과 빈 상세"]
```

1. 사용자가 옵션이나 채팅 메뉴에서 신고하기를 누르면 앞 시트를 닫고 신고 시트를 연다.
2. 사유를 선택하고 필요하면 상세를 작성한다. 신고하기를 누르면 입력과 닫기, 반복 전송을 잠근다.
3. 접수에 성공하면 시트를 닫고 성공을 알린다. 실패하면 같은 입력을 남겨 다시 제출할 수 있게 한다.
4. 전송하지 않고 닫으면 원래 화면을 유지한다. 다시 열면 사유 미선택과 빈 상세로 시작한다.

전송 중 바깥 탭이나 닫기 조작으로 시트를 닫지 않는다. 뒤로가기의 공용 오버레이 처리는 플랫폼 셸 규칙을 따른다.

<br>

### 3-2-2 작성자 차단

```mermaid
flowchart TD
    Menu["상세 옵션의 작성자 차단하기"] --> Member{"회원인가"}
    Member -->|아니오| Login["로그인 화면"]
    Login -->|로그인 완료| Detail["같은 상세"]
    Member -->|예| Confirm["옵션을 닫고 차단 확인"]
    Confirm -->|취소| Detail
    Confirm -->|차단하기| Lock["상세 조작 잠금"]
    Lock --> Result{"결과"}
    Result -->|성공| Back["성공 안내와 이전 화면 복귀"]
    Back --> Lists["그 작성자의 스토리가 빠진 목록"]
    Result -->|차단할 수 없는 작성자| Refused["차단 불가 안내"]
    Result -->|그 밖의 실패| Failed["실패 안내"]
    Refused --> Detail
    Failed --> Detail
```

<br>

### 3-2-3 차단 해제

```mermaid
flowchart TD
    List["차단 목록"] -->|차단 해제| Row["해당 항목 잠금"]
    Row --> RowResult{"결과"}
    RowResult -->|성공| Removed["항목 제거와 성공 안내"]
    RowResult -->|실패| Kept["항목 유지와 실패 안내"]
    Blocked["차단한 작성자의 스토리 안내"] -->|차단 해제하기| Button["버튼 잠금"]
    Button --> StoryResult{"결과"}
    StoryResult -->|성공| Reload["성공 안내와 같은 상세 조회"]
    StoryResult -->|실패| Stay["안내 화면 유지와 실패 안내"]
```
