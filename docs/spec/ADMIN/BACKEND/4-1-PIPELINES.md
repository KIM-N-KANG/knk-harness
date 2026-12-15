# 4-1 처리 흐름

이 문서는 ADMIN 도메인의 요청 수신부터 응답까지의 처리 단계와 다른 도메인의 관리자 API가 쓰는 판정과 감사 기록의 단계를 정한다.

요청 필드, 응답 필드와 실패 응답은 계약에, 토큰 수명과 복구 규칙은 오류 처리에, 트랜잭션 규칙은 동시성에 있다. ([4-2 계약](4-2-CONTRACT.md), [5-3 오류 처리](5-3-ERROR-HANDLING.md), [5-2 동시성](5-2-CONCURRENCY.md))

<br>

### 4-1-1 공통 처리

모든 요청은 상관관계 필터에서 요청 ID를 받는다. 관리자 로그인은 토큰을 읽지 않는다. 그 밖의 관리자 경로는 관리자 판정 필터가 요청자를 정한다. 앱 경로의 토큰 검증은 관리자 표식이 있는 토큰을 거절한다.

관리자 경로는 `/api/v1/admin/` 아래 전체다. 다른 도메인의 관리자 API도 같은 접두 아래에 두어 같은 필터를 거친다. 필터를 거치지 않는 관리자 경로는 없다.

관리자 판정은 토큰의 값으로 끝내지 않는다. 요청마다 토큰 주체의 회원 행을 읽어 관리자 역할과 계정 상태를 다시 확인한다.

흐름도에서 Google과 다른 도메인을 호출하는 단계는 주황색이다.

<br>

### 4-1-2 관리자 로그인

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**신원 증명 검증**
ACCOUNT 검증기, Google`"] --> B["`**활성 연동으로 회원 조회**
ACCOUNT`"]
    B --> C{"`**회원이 있고 활성이며
관리자 역할이 있는가**`"}
    C -->|아니오| X["`**거절**
사유 구분 없음`"]
    C -->|예| D["`**관리자 토큰 발급**
표식 포함`"]
    D --> E["`**응답**
토큰과 만료까지 남은 초`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class C,D,E,X comp
    class A,B task
```

- 검증 실패와 자격 없음은 다른 상태로 응답하되 자격 없음 안에서 회원 없음, 역할 없음, 정지, 탈퇴는 구분하지 않는다.
- 계정을 만들지 않고 가입 보상, 체험 스냅샷, 세션 생성, 로그인 분석 이벤트도 수행하지 않는다.
- 로그인 결과는 구조화 로그로 남긴다. 성공은 회원 공개 식별자를 기록하고 실패는 사유 분류만 기록한다.

<br>

### 4-1-3 관리자 판정

관리자 판정 필터는 `/api/v1/admin/` 아래에서 로그인을 제외한 모든 요청에 실행된다.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A{"`**토큰이 있고 서명과 만료가
유효하며 관리자 표식이 있는가**`"} -->|아니오| X["`**인증 실패로 거절**`"]
    A -->|예| B["`**회원 조회**
ACCOUNT`"]
    B --> C{"`**활성 상태이고
역할 행이 있는가**`"}
    C -->|아니오| Y["`**권한 없음으로 거절**`"]
    C -->|예| D["`**요청자 확정**
핸들러로 전달`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,C,D,X,Y comp
    class B task
```

- 앱 접근 토큰은 표식이 없어 첫 단계에서 거절된다. 유효한 관리자 토큰이라도 그 사이 역할이 회수되거나 계정이 정지되면 두 번째 단계에서 거절된다.
- 요청자는 회원 내부 ID로 확정해 핸들러와 감사 기록에 전달한다.

<br>

### 4-1-4 감사 기록

다른 도메인의 관리자 API가 변경을 적용한 뒤 같은 트랜잭션에서 호출한다. ADMIN의 회원 검색과 상세는 조회 뒤 접속 기록으로 호출한다.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**변경 적용**
호출 도메인의 트랜잭션`"] --> B["`**변경 전후 값 조립**
호출 도메인`"]
    B --> P{"`**처리자 재확인**
회원 행과 역할 행을 잠그고
활성 상태와 역할을 확인`"}
    P -->|통과| C["`**감사 로그 행 추가**
같은 트랜잭션`"]
    P -->|실패| R["`**권한 없음으로 거절**
변경 롤백`"]
    C --> D{"`**커밋**`"}
    D -->|성공| E["`**변경과 로그 확정**`"]
    D -->|실패| F["`**변경과 로그 모두 롤백**`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    class A,B,C,D,E,F,P,R comp
```

- 변경 전후 값은 호출 도메인이 작업별 기록 허용 목록의 필드로 조립한다. ([3-2-4 감사 로그](3-2-DB-SCHEMA.md#3-2-4-감사-로그)) 생성은 변경 전 값이 없고 삭제는 변경 후 값이 없다.
- 대상은 외부 식별자로 기록한다. 순차 PK를 넣지 않는다.
- 접속 기록은 조회 응답을 만든 뒤 독립 트랜잭션으로 기록한다. 기록에 실패하면 조회 응답도 실패로 바꾼다.

<br>

### 4-1-5 목록 공통 처리

스토리, 채팅, 회원, 결제, 이프 내역, 감사 로그 목록은 같은 순서로 처리한다.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**쿼리 해석**
검색어 정규화, 날짜 범위, enum, 페이지와 정렬`"] --> B["`**조건 조립**
검색어, 필터, 정렬을 AND`"]
    B --> C["`**전체 건수 조회**`"]
    C --> D["`**현재 페이지 조회**
다른 도메인 테이블`"]
    D --> E["`**표시 조립**
회원 요약, 스토리 요약`"]
    E --> F["`**응답**
페이지 구조`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,B,C,E,F comp
    class D task
```

| 항목 | 규칙 |
|---|---|
| 검색어 | 앞뒤 공백 제거, 연속 공백 하나로, 소문자화<br>부분 일치는 대상 문자열을 같은 규칙으로 정규화한 뒤 포함 여부<br>정확 일치는 정규화한 값이 같은지<br>UUID 형식이면 정확 일치 대상에만 비교 |
| 날짜 범위 | KST 달력 날짜를 UTC 구간으로 바꿔 시각 컬럼과 비교<br>`from`이 있으면 그날 자정 이상, `to`가 있으면 다음 날 자정 미만<br>한쪽만 있으면 그 경계만 적용 |
| 정렬 | 요청 열과 방향 뒤에 공개 식별자 오름차순을 항상 덧붙임<br>`null`은 마지막 |
| 페이지 | 건너뛸 행 수는 `(page - 1) × size`<br>전체 건수와 현재 페이지는 별도 쿼리 |
| 팀 계정 | 목록과 상세에는 제외 목록을 적용하지 않음 |
| 삭제 행 | 스토리와 채팅 목록은 `deleted`가 없으면 삭제된 행 제외<br>`include`면 삭제된 행도 포함하고 `only`면 삭제된 행만<br>`memberId`나 `storyId`로 좁힌 목록에도 같음<br>스토리 상세, 채팅 상세, 스토리 설정은 삭제 여부와 무관하게 공개 식별자로 찾음<br>집계 열과 상세의 집계는 삭제 필터와 무관하게 각 정의대로 셈<br>탈퇴 회원은 `excludeDeleted`가 없으면 포함 |

<br>

### 4-1-6 대시보드 요약

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**현재 시각과 KST 오늘 범위 고정**`"] --> B["`**도메인별 집계 조회**
ACCOUNT, STORY, CHAT, PAYMENT`"]
    B --> C["`**응답 조립**
오늘과 누적`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,C comp
    class B task
```

- 지표 정의는 제품 제약을 따른다. ([2-4 제품 제약](2-REQUIREMENTS.md#2-4-제품-제약))
- 오늘 범위는 요청 시작 때 한 번 계산해 모든 집계에 같은 값을 쓴다. 자정을 걸치는 요청에서 지표끼리 기준이 어긋나지 않게 한다.
- 집계는 읽기 전용이며 캐시하지 않는다.
- 팀 계정 제외 목록은 설정에서 읽어 모든 집계의 소유 회원 조건에 적용한다.
- 회원 누적은 탈퇴 회원을 포함해 세고 현재 회원과 누적 탈퇴는 `status`로 나눈다.

<br>

### 4-1-7 대시보드 차트

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**현재 시각 고정**
기간 쿼리로 KST 날짜 범위 확정`"] --> B["`**일별 추이 집계**
지표마다 날짜별 GROUP BY`"]
    B --> C["`**분포 집계**
차트 9개`"]
    C --> D["`**응답 조립**
빈 날짜 0 채움, 목록 링크`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,D comp
    class B,C task
```

| 항목 | 규칙 |
|---|---|
| 날짜 범위 | `from`과 `to`가 있으면 그대로, `days`면 오늘을 포함한 최근 N일, 둘 다 없으면 최근 30일<br>`to`는 오늘 이하이고 길이는 1~366일<br>날짜 경계는 KST 자정 |
| 일별 추이 | 지표마다 날짜별로 집계한 뒤 범위의 모든 날짜를 채움<br>기준 시각 컬럼은 제품 제약의 표 |
| 기간 합계와 직전 기간 | 범위 합계는 일별 추이 값을 더함<br>직전 기간은 범위 첫날의 전날에 끝나는 같은 길이의 KST 날짜 범위이고 합계는 같은 지표 쿼리를 그 범위로 한 번 더 실행해 더함<br>출석 회원 수는 날짜별 고유 회원 수라 둘 다 만들지 않음 |
| 분포 | 차트마다 한 번의 집계 쿼리<br>구간 차트는 값이 0인 구간도 항목으로 둠 |
| 장르별 평균 턴 수 | 장르마다 채팅 수와 현재 턴 합을 세고 합을 채팅 수로 나눔<br>점마다 채팅 수와 턴 합을 함께 응답<br>평균 내림차순, 같으면 장르 이름 순<br>채팅 수가 적은 장르를 거르는 일은 관리자 페이지가 함 |
| 채팅 소유자 | 게스트와 회원마다 채팅 수와 사용자 수를 세고 백분율은 채팅 수를 두 유형 채팅 수 합으로 나눔<br>회원 사용자 수는 채팅 `user_id`의 중복 없는 수<br>게스트 사용자 수는 `chat_id`가 그 게스트 채팅의 공개 식별자인 AI 호출 기록의 `device_id_hash` 중복 없는 수이며 호출 기록의 생성 시각은 보지 않음<br>`device_id_hash`가 없는 기록은 세지 않음 |
| 제작 방식 | 스토리 목록의 제작 방식과 같은 판정<br>제작 세션 차트와 달리 요약과 같은 제외 목록 적용 |
| 제작 세션 차트 | 팀 계정 제외 목록에서 공식 계정을 뺀 나머지만 제외<br>오리지널 제작 세션을 포함하기 위함<br>인물 수는 스토리 목록의 주변 인물 수와 같은 판정 |
| 그 외 차트와 추이 | 요약과 같은 제외 목록 적용 |
| 목록 링크 | 막대마다 그 막대의 조건을 목록 쿼리 이름으로 바꿔 넣음<br>날짜 범위는 응답의 `from`과 `to` 그대로이며 차트가 정한 접두가 붙은 이름<br>삭제 필터 `deleted`는 넣지 않아 삭제된 스토리와 채팅을 제외한 목록을 엶 |
| 캐시 | 없음<br>기간 상한 366일이 집계 범위를 제한 |

<br>

### 4-1-8 스토리 목록과 상세

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**목록 공통 처리**`"] --> B["`**스토리 조회**
STORY, 삭제 필터`"]
    B --> C["`**집계 결합**
채팅 수와 턴 합, 제작 세션 태그, 보류 제출본`"]
    C --> D["`**소유자 요약**
ACCOUNT`"]
    D --> E["`**응답**`"]
    A -->|상세| F["`**기준 턴 도달률과 최근 채팅**
CHAT`"]
    F --> E
    B -->|설정| G["`**수정 폼 조립**
STORY, 소유자 검사 없음, 삭제 포함`"]
    G --> E
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,C,E comp
    class B,D,F,G task
```

| 항목 | 규칙 |
|---|---|
| 범위 | 공식 계정 설정값의 회원이 소유하면 `original`, 그 외는 `user`<br>공식 계정 설정이 비어 있으면 모든 스토리가 `user` |
| 장르 필터 | 스토리의 장르 문자열을 `, `로 나눈 값에 정식 이름이 있는지 |
| 제작 방식 | 스토리를 완성한 제작 세션이 있으면 `SIMPLE`, 없으면 `GENERAL`<br>스토리를 완성한 제작 세션은 `story_id`가 그 스토리이고 상태가 `STORY_CREATED`인 세션 |
| 태그 | 스토리를 완성한 제작 세션의 선택 태그 이름<br>세션이 없으면 빈 배열 |
| 주변 인물 수 | 그 제작 세션에서 사용자가 직접 입력한 주변 인물 수<br>이름이 공백이 아니거나 성별이 있거나 인물에 연결된 특징 태그가 하나라도 있는 주변 인물 역할 행<br>셋 다 비면 AI가 채우는 빈 자리라 세지 않음 |
| 보류 상태 | 그 스토리를 대상으로 하는 대기 상태이면서 보류 시각이 있는 제출본이 있으면 `HELD`<br>스토리를 삭제하면 그 제출본도 지워져 삭제된 스토리는 `APPROVED` |
| 채팅 수와 턴 합 | 삭제되지 않은 채팅<br>스토리가 삭제돼도 같음<br>`chatFrom` 또는 `chatTo`가 있으면 지정된 경계 안에 생성된 채팅만 |
| AI 호출 필터 | AI 호출 기록의 스토리 ID로 연결<br>조건에 맞는 기록이 하나 이상인 스토리 |
| 기준 턴 도달률 | 기준 턴 1, 2, 3, 4, 5, 6, 7, 10, 15, 20, 30, 50마다 현재 턴이 기준 이상인 채팅 수를 채팅 수로 나눔<br>기준 턴은 전환의 채팅 턴 도달률과 같음 |
| 최근 채팅 | 삭제되지 않은 채팅의 생성 시각 내림차순 5개<br>채팅 목록 항목과 같은 조립<br>스토리 삭제는 채팅을 지우지 않아 삭제된 스토리도 같은 정의 |
| 설정 | 삭제 여부와 무관하게 스토리를 공개 식별자로 찾아 STORY 세트 수정 폼의 현재 저장값 조립을 소유자 검사 없이 씀<br>승인 전 제출본은 반영하지 않음<br>`submission`과 인물 이미지의 `objectKey`를 빼고 `deletedAt`을 더해 응답<br>접속 기록 없음 |

<br>

### 4-1-9 채팅 목록과 상세

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**목록 공통 처리**`"] --> B["`**채팅 조회**
CHAT, 삭제 필터`"]
    B --> C["`**집계 결합**
첫 사용자 메시지 시각, 원장 소모 합, AI 호출`"]
    C --> D["`**스토리와 회원 요약**
STORY, ACCOUNT`"]
    D --> E["`**응답**
메시지 원문 없음`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,C,E comp
    class B,D task
```

| 항목 | 규칙 |
|---|---|
| 삭제 판정 | 채팅의 삭제 시각으로 판정<br>스토리의 삭제 여부와 무관해 삭제된 스토리의 채팅도 기본 목록에 있음 |
| 턴 구간 | 현재 턴을 턴 수 분포 차트의 13구간에 대응 |
| 첫 사용자 메시지 | 역할이 사용자인 메시지 중 가장 이른 생성 시각과 채팅 생성 시각의 차<br>`hasFirstMessage=true`는 차가 900초 이하인 채팅 |
| 턴 날짜 | 그 KST 날짜에 생성된 AI 응답 메시지가 하나 이상인 채팅 |
| 이프 소모 | 참조 종류가 채팅 또는 채팅 이미지이고 참조 ID가 이 채팅인 원장 소모 행 합계의 절댓값 |
| AI 호출 필터 | AI 호출 기록의 채팅 ID와 채팅 공개 식별자로 연결 |
| 요약 끝 턴 | 채팅의 유효한 요약 이력 가운데 가장 큰 `through_turn`, 없으면 0<br>요약 본문 `summary`는 조회하지 않음 |
| 메시지 원문 | 조회하지 않음<br>시각과 역할만 읽음 |

<br>

### 4-1-10 회원 목록과 상세

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**목록 공통 처리**`"] --> B{"`**검색어가
있는가**`"}
    B -->|UUID| C["`**공개 식별자 일치**
ACCOUNT`"]
    B -->|그 외| D["`**닉네임 부분 일치 또는
활성 연동 이메일 일치**
ACCOUNT`"]
    B -->|없음| E["`**필터만 적용**`"]
    C --> F["`**집계 결합**
최근 활동, 소모, 결제액, 채팅 수, 턴 수`"]
    D --> F
    E --> F
    F --> G["`**응답 조립**`"]
    G --> H{"`**검색어나 상세인가**`"}
    H -->|예| I["`**접속 기록**
독립 트랜잭션`"]
    H -->|아니오| J["`**응답**`"]
    I --> J
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,B,E,F,G,H,I,J comp
    class C,D task
```

| 항목 | 규칙 |
|---|---|
| 닉네임 검색 | 앞뒤 공백을 제거하고 연속 공백을 하나로 줄인 뒤 대소문자를 무시한 부분 일치<br>탈퇴 계정은 닉네임이 익명화되어 공개 식별자나 이메일로만 찾음 |
| 이메일 검색 | 탈퇴 처리되지 않은 소셜 연동의 이메일과 소문자 정확 일치<br>응답에 이메일을 넣지 않음 |
| 최근 활동 | 삭제되지 않은 채팅의 마지막 갱신 시각, 원장 기록 시각, 스토리 생성 시각 중 최댓값 |
| 채팅 구간 | 채팅 수를 회원별 채팅 생성 횟수 차트의 5구간에 대응<br>`chatFrom` 또는 `chatTo`가 있으면 지정된 경계 안의 채팅 수로 판정 |
| 원장 필터 | `creditDirection`은 적립 사유의 양수 행 또는 소모 사유의 음수 행<br>`creditDate`는 그 행의 기록일 |
| 출석 필터 | 출석 보상 사유의 행이 그 KST 날짜에 있는 회원 |
| 누적 턴 수 | `user_id`가 그 회원인 `story_chats`(삭제 포함)의 `role = ASSISTANT`인 `story_messages` 수<br>재생성 판본은 `story_message_versions`에 따로 있어 세지 않음<br>목록과 상세가 같은 계산<br>기간 턴 수는 같은 계산을 `created_at`이 기간 안인 채팅으로 한정 |
| 집계 비용 | 정렬 열이 아닌 회원 집계(최근 활동, 소모, 결제액, 채팅 수, 턴 수)는 정렬과 페이지를 적용한 뒤 현재 페이지 회원에만 계산<br>정렬 열의 집계와 `chatBucket`, `chatFrom`, `chatTo` 조건은 걸러진 회원 전체에 계산<br>회원별 채팅은 삭제된 채팅도 포함하는 `story_chats (user_id, created_at)` 인덱스로 찾음<br>채팅별 AI 응답은 `story_messages (chat_id, role, created_at)` 인덱스로 셈 |
| 상세 | 목록 항목에 잔액, 소유 스토리 수, 탈퇴 시각을 더함<br>잔액은 PAYMENT의 잔액 연산 |
| 이프 내역 | 회원의 원장 행을 기록 시각과 내부 ID에 같은 `order` 방향을 적용해 조회<br>누계는 방향과 무관하게 기록 시각과 내부 ID 오름차순의 수량 합 |
| 출석 기록 | 출석 보상 행을 KST 날짜로 묶음 |
| 접속 기록 | 검색어가 있는 목록은 정규화한 검색어를 대상으로 `MEMBER_SEARCHED`<br>상세, 이프 내역, 출석 기록은 회원 공개 식별자를 대상으로 `MEMBER_VIEWED`<br>검색어 없는 목록은 기록하지 않음 |

<br>

### 4-1-11 결제 내역과 상세

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**목록 공통 처리**`"] --> B["`**완료와 환불 주문 조회**
PAYMENT`"]
    B --> C["`**주문 소유자 조회**
ACCOUNT`"]
    C --> D["`**응답 조립**`"]
    A -->|상세| E["`**첫 결제 전후 집계**
PAYMENT 원장`"]
    E --> D
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,D comp
    class B,C,E task
```

| 항목 | 규칙 |
|---|---|
| 대상 | 완료 시각이 있는 주문<br>대기 주문은 목록과 상세 모두 제외 |
| 기간 | 완료 시각의 KST 날짜 |
| 전후 비교 | 기준은 그 회원의 완료 시각이 가장 이른 완료 또는 환불 주문의 완료 시각<br>턴은 채팅 턴 사유 행 수, 제작은 간편 제작 사유 행 수, 소모는 소모 사유 합계의 절댓값에서 환불 사유 합계를 뺀 값 |

<br>

### 4-1-12 이프 내역

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**목록 공통 처리**`"] --> D["`**원장 조회**
PAYMENT`"]
    D --> E["`**회원 요약 결합**
ACCOUNT`"]
    E --> F["`**응답**`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,F comp
    class D,E task
```

| 항목 | 규칙 |
|---|---|
| 대상 | 모든 회원의 원장 행<br>팀 계정 제외 없음 |
| 방향 | `granted`는 적립 사유이면서 양수인 행, `spent`는 소모 사유이면서 음수인 행<br>사유 집합은 대시보드 요약의 이프 적립과 소모와 같음 |
| 날짜 | 기록 시각의 KST 달력 날짜 |
| 정렬 | 기록 시각 내림차순<br>같으면 내부 ID 내림차순<br>원장 행에 공개 식별자가 없어 동률 규칙의 예외 |
| 회원 | 필터 없음<br>탈퇴 회원의 행도 포함 |
| 누계 | 계산하지 않음 |

<br>

### 4-1-13 감사 로그 조회

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**필터와 페이지 해석**`"] --> B["`**감사 로그 조회**
전체 건수와 현재 페이지`"]
    B --> C["`**처리자 표시 조립**
ACCOUNT, 닉네임과 공개 식별자`"]
    C --> D["`**응답**
페이지 구조`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,B,D comp
    class C task
```

- 검색어는 처리자 닉네임, 작업 이름, 사유의 부분 일치와 공개 식별자, 대상 식별자의 정확 일치다. 사유에 대한 부분 일치는 전체 스캔이라 다른 필터와 함께 쓰는 것을 전제로 한다.
- 정렬은 요청 열이며 같으면 감사 로그 공개 식별자 오름차순이다. 처리자 닉네임 정렬은 회원 테이블과 결합한다.
- 감사 로그 조회 자체는 접속 기록을 남기지 않는다.

<br>

### 4-1-14 분석 지표

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**기간 쿼리 검증**
KST 날짜 범위 확정`"] --> B["`**저장 값 읽기와 갱신**
범위와 오늘 날짜`"]
    B -.-> C["`**백그라운드 갱신**
값이 없거나 만료된 날짜만 세분화 조회
국가와 플랫폼 필터, 값 저장`"]
    B --> G{"`**준비된 날짜가
하나라도 있는가**`"}
    G -->|예| E["`**응답**`"]
    G -->|아니오| X["`**사용 불가로 응답**`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,B,E,G,X comp
    class C task
```

주소, 인증, 비용 예산, 값 저장과 갱신, 부분 응답, 실패 처리는 Amplitude 조회 공통 규칙을 따르며 비용과 기간 상한도 그 절의 표에 있다. ([4-1-20 Amplitude 조회 공통](#4-1-20-amplitude-조회-공통))

| 항목 | 규칙 |
|---|---|
| 호출 대상 | 이벤트 세분화 조회 `GET /api/2/events/segmentation`, `m=uniques`, `i=1` |
| 조건 | 합계는 전체 조건, Web은 웹 조건, Android는 앱 조건([4-1-20 Amplitude 조회 공통](#4-1-20-amplitude-조회-공통))<br>플랫폼 속성이 없는 사용자(게스트의 서버 전용 식별자)는 같은 사람을 따로 세므로 넣지 않음 |
| 조회 | 값이 없거나 만료된 날짜의 연속 구간마다 `_active`와 `_new` 고유 사용자를 전체, 웹, 앱으로 3회씩 6회<br>합계는 전체 조회 값이며 Web과 Android 값을 더하지 않음<br>일별 지표라 날짜마다 저장 |
| 오늘 활성 사용자 | `_active` 세 조회의 오늘 날짜 저장 값으로 만든 합계, Web, Android<br>범위가 오늘을 포함하지 않아도 오늘 날짜를 조회 대상에 더함 |
| 팀 계정 제외 | 코호트 ID 설정이 있을 때만 세그먼트 정의 `s`에 `{"prop":"userdata_cohort","op":"is not","values":["<코호트 ID>"]}`를 넣어 조건 수가 2<br>비어 있으면 `s` 없이 조회<br>코호트 조건을 이벤트 필터로 옮길 수 있는지는 구현 때 운영 키로 확인하고 옮길 수 있으면 조건 수 1로 비용을 다시 계산 |
| 저장 키 | 조회 정의와 날짜<br>코호트 ID는 조회 정의에 들어가 바뀌면 새 키 |
| 집계와의 분리 | 대시보드 요약과 차트와 다른 엔드포인트라 분석 도구 장애가 DB 지표에 영향을 주지 않음 |

<br>

### 4-1-15 설치 지표

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A{"`**1시간 캐시가
있는가**`"} -->|예| E["`**응답**`"]
    A -->|아니오| F{"`**쿨다운 중이거나
다른 요청이 갱신 중인가**`"}
    F -->|예| G{"`**만료된 캐시가
있는가**`"}
    G -->|예| E
    G -->|아니오| X["`**사용 불가로 응답**`"]
    F -->|아니오| C["`**보고서 객체 목록과 내려받기**
Google Cloud Storage, 월별 파일 전부`"]
    C -->|성공| D["`**해석과 집계**
gzip 해제, UTF-16LE CSV, 캐시 갱신`"]
    D --> E
    C -->|실패| H["`**쿨다운 60초 시작**`"]
    H --> G
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,D,E,F,G,H,X comp
    class C task
```

| 항목 | 규칙 |
|---|---|
| 원천 | Play Console 일괄 보고서 버킷의 `stats/installs/installs_{패키지 이름}_{YYYYMM}_overview.csv`<br>월별 파일 전부를 접두어 목록으로 찾아 내려받음 |
| 인증 | 서비스 계정 키 JSON을 base64로 받은 설정값<br>저장소 읽기 권한만 |
| 해석 | gzip 해제 뒤 UTF-16LE CSV<br>열은 날짜, 패키지 이름, 일별 기기 설치, 일별 앱 삭제, 일별 기기 업그레이드, 총 사용자 설치, 일별 사용자 설치, 일별 사용자 삭제, 활성 기기 설치, 설치 이벤트, 업데이트 이벤트, 삭제 이벤트<br>총 사용자 설치 열은 읽지 않음 |
| 집계 | 누적 기기 설치 수는 모든 행의 일별 기기 설치 합<br>활성 기기 수는 날짜가 가장 늦은 행의 활성 기기 설치<br>기준 날짜는 그 행의 날짜<br>일별 추이는 첫 날짜부터 마지막 날짜까지 모든 날이며 날짜별 항목에 첫날부터의 설치 누계와 그날의 활성 기기 수를 함께 담음<br>보고서에 없는 날은 설치와 삭제 0, 누계는 전날 값, 활성 기기는 `null` |
| 날짜 | Play 기준 날짜 문자열을 그대로 씀<br>KST 변환 없음 |
| 캐시 | 집계 결과를 프로세스 안에 1시간 보관<br>태스크마다 따로 |
| 갱신과 실패 | 만료 뒤 첫 요청 하나만 호출, 나머지는 만료된 캐시 또는 사용 불가<br>호출 실패, 시간 초과 10초, 파일 없음, 해석 실패는 60초 쿨다운<br>키가 비어 있으면 호출 없이 사용 불가 |
| 집계와의 분리 | 다른 대시보드 응답과 별도 엔드포인트라 저장소 장애가 DB 지표에 영향을 주지 않음 |

<br>

### 4-1-16 캠페인 분석

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**쿼리 검증**
캠페인, 스토리, 날짜 범위`"] --> B["`**저장 값 읽기와 갱신**`"]
    B -.-> C["`**백그라운드 갱신**
값이 없거나 만료된 조회만
세분화와 퍼널을 순서대로, 값 저장`"]
    B --> G{"`**준비된 값이
있는가**`"}
    G -->|예| D["`**계산**
광고 구분 차와 누계`"]
    D --> E["`**응답**`"]
    G -->|아니오| X["`**사용 불가로 응답**`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,B,D,E,G,X comp
    class C task
```

주소, 인증, 조건을 넣는 방식, 비용 예산, 값 저장과 갱신, 부분 응답, 실패 처리는 Amplitude 조회 공통 규칙을 따르며 비용과 기간 상한도 그 절의 표에 있다. ([4-1-20 Amplitude 조회 공통](#4-1-20-amplitude-조회-공통))

| 항목 | 규칙 |
|---|---|
| 호출 대상 | 이벤트 세분화 조회 `GET /api/2/events/segmentation`과 퍼널 조회 `GET /api/2/funnels` |
| 공통 조건 | 모든 조회의 이벤트 필터에 사용자 속성 `country`가 `South Korea` 또는 `(none)`인 조건<br>앱 유입 조회와 Android 신규 가입자를 뺀 조회에는 `platform`이 `Web`인 조건을 더함<br>퍼널은 단계마다 같은 조건 |
| 광고 구분 | 전체는 공통 조건만<br>광고 유입은 공통 조건에 사용자 속성 `gp:initial_utm_campaign`이 캠페인 값인 이벤트 필터를 더함<br>광고 외 유입은 조회하지 않고 전체에서 광고 유입을 뺌<br>광고 소재는 광고 유입만 |
| 캠페인 목록 | 설정 파일 고정값<br>`campaign` 쿼리가 없으면 종료일이 없는 마지막 항목, 상세 진입 퍼널의 `storyId`가 없으면 적용한 캠페인과 값이 같은 항목의 대상 스토리 |
| 추이 조회 | 웹 DAU는 `_active` 고유 사용자, 전체 1회<br>신규 방문자는 `_new` 고유 사용자, 전체와 광고 2회<br>소스별은 `_new`에 캠페인이 아니면서 `gp:initial_utm_source`가 `ig`, `th`와 `threads`, `dc`, 그 밖인 이벤트 필터 4회<br>기기 유형별은 `_new`에 사용자 속성 `device_type`이 `Apple iPhone` 또는 `Apple iPad`, `Android`, `is not` 앞의 세 값인 이벤트 필터 3회이고 광고 조건은 넣지 않음<br>신규 가입자는 가입 커스텀 이벤트에 공통 조건으로 전체와 광고 2회<br>Android 신규 가입자는 같은 커스텀 이벤트에 `country` 조건과 `platform`이 `Android`인 조건으로 1회이고 광고 조건은 넣지 않음<br>횟수는 스토리라인 생성 요청, 간편 제작 요청, 채팅 메시지 전송 이벤트의 합계(totals) 3회 |
| 퍼널 조회 | 순서 모드, 전환 창 86,400초<br>첫 방문 활성화 퍼널은 신규 사용자 기준(`n=new`), 간편 제작 퍼널과 상세 진입 퍼널은 활성 사용자 기준(`n=active`)<br>세 퍼널은 별도 엔드포인트라 따로 갱신<br>간편 제작 퍼널은 `client_storyCreate_viewed` → 이벤트 속성 `from_category`가 `GENRE`이고 `direction`이 `forward`인 `client_storyCreate_tagCategory_selected`(장르 선택 완료) → `client_storyCreate_storyGeneration_requested` → `client_storyCreate_storylineOption_selected` → `client_storyCreate_storyCompletion_requested` → `client_chat_messageInput_submitted`의 6단계를 전체와 광고 2회<br>첫 방문 활성화 퍼널은 `_active` → `client_chat_messageInput_submitted` → 이벤트 속성 `turn_number`가 5 이상인 `client_chat_messageInput_submitted` → 가입 커스텀 이벤트의 4단계를 전체와 광고 2회<br>신규 사용자 기준은 범위 안에 Amplitude에 처음 기록된 사용자만 셈<br>상세 진입 퍼널은 전체 1회이며 1단계는 이벤트 속성 `story_id`가 대상 스토리이고 사용자 속성 `gp:utm_campaign`이 캠페인 값, 2단계는 `story_id`가 대상 스토리, 3~7단계는 채팅 메시지 전송의 이벤트 속성 `turn_number`가 문자열 `1`~`5` |
| 누적 도달 조회 | `client_chat_messageInput_submitted` 고유 사용자와 `turn_number`가 5 이상인 같은 이벤트의 고유 사용자를 전체와 광고로 4회<br>범위 전체를 한 번 조회하고 기간 전체 고유 사용자인 `seriesCollapsed`를 씀 |
| 광고 소재 조회 | 가입 커스텀 이벤트 고유 사용자와 `turn_number`가 5 이상인 채팅 메시지 전송 고유 사용자를 광고 조건으로 2회<br>조회마다 묶음 속성 `g`에 `gp:initial_utm_content` 하나, 묶음 값 상한 `limit=1000` |
| 앱 유입 조회 | 앱 배너 노출 `client_appBanner_shown`과 버튼 클릭 `client_appBanner_actionButton_clicked` 고유 사용자를 `country` 조건, `platform` `Web`, 사용자 속성 `device_type` `Android`로 2회<br>배너 경유 앱 신규 사용자는 `_new` 고유 사용자를 `country` 조건, `platform` `Android`, 사용자 속성 `gp:initial_utm_medium` `app_banner`로 1회<br>설치 경로별 앱 신규 사용자는 `_new` 고유 사용자를 `country` 조건과 `platform` `Android`로 묶음 속성 `g`에 `gp:initial_utm_source` 하나를 두고 1회, `limit=1000`<br>캠페인 값을 받지 않음 |
| 유입 소스 조회 | `_new` 고유 사용자를 묶음 속성 `g`에 `gp:initial_utm_source` 하나만 넣어 1회<br>페이지 조회 이벤트 `[Amplitude] Page Viewed`에 이벤트 속성 `utm_medium`이 `community` 또는 `social`인 필터(`subprop_op` `is`, 값 `["community","social"]`)를 걸고 이벤트 묶음 `utm_content` 하나로 고유 사용자 1회<br>값이 열린 묶음이라 묶음 속성을 쓰되 조회마다 하나만 써서 비용을 줄임<br>매체(`gp:initial_utm_medium`)와 게시글의 소스(`utm_source`)로는 묶지 않음 |
| 계산 | 광고 외 유입은 날짜마다 전체에서 광고를 뺌<br>누적 가입자는 범위 첫날부터 누계<br>퍼널과 누적 도달의 광고 외는 단계마다 전체에서 광고를 뺌<br>배너 클릭률은 날짜마다 클릭 사용자를 노출 사용자로 나누고 노출이 0이면 `null`<br>묶음 조회의 `(none)` 묶음 값은 값 없음(`null`)으로 바꿈 |
| 저장 단위 | 추이, 광고 소재, 앱 유입은 일별 지표라 조회 정의와 날짜로 저장하고 캠페인 값은 조회 정의에 들어감<br>광고 소재와 설치 경로의 날짜 값은 묶음 값과 고유 사용자 수의 배열<br>세 퍼널, 누적 도달, 유입 소스는 범위 지표라 조회 정의와 `from`, `to`로 저장하고 대상 스토리도 조회 정의에 들어감 |
| 기본값 | 캠페인 목록과 소스 목록은 설정 파일 고정값 |

<br>

### 4-1-17 사용자 지표

사용자 활동, 사용자 리텐션, 사용자 세션, 세션 길이 분포, 앱 신규 활성 사용자는 Amplitude를, 신규 가입자는 서버 DB와 Amplitude를 읽는다. Amplitude 조회는 공통 규칙을 따르며 비용과 기간 상한도 그 절의 표에 있다. ([4-1-20 Amplitude 조회 공통](#4-1-20-amplitude-조회-공통))

| 항목 | 규칙 |
|---|---|
| 공통 조건 | 국가 조건과 플랫폼 값은 Amplitude 조회 공통 규칙<br>플랫폼은 사용자 속성 `platform`이 `Web`, `Android`, 값 없음 `(none)` |
| 활동 조회 | `_active`와 `_new`를 전체, 웹, 앱, 플랫폼 없음으로 4회씩 8회<br>전체는 전체 조건 조회 값이고 웹, 앱, 플랫폼 없음 값을 더하지 않음<br>플랫폼 없음은 활성 사용자 플랫폼 구성에만 쓰고 전체에 넣지 않음<br>채팅 메시지 전송 이벤트의 사용자당 평균(`m=average`)은 웹과 앱 2회<br>MAU는 이벤트 세분화 `_active` 고유 사용자를 전체 조건으로 `start`가 `to`의 29일 전, `end`가 `to`인 범위에 1회 조회하고 응답의 `seriesCollapsed`(기간 전체의 고유 사용자 수)를 씀<br>일별 `series`를 더하지 않음<br>사용자 수 조회 `GET /api/2/users`의 `m=active`, `i=30`은 30일 창이 아니라 달력 월 구간마다 값을 주므로 쓰지 않음<br>MAU는 조회 정의와 `to`의 29일 전, `to`를 키로 범위 지표에 저장하고 나머지는 일별 지표로 저장<br>예산이 모자라면 MAU를 먼저 받고 남은 예산으로 날짜를 받음 |
| 리텐션 조회 | 리텐션 조회 `GET /api/2/retention`에 복귀 이벤트 `_active`, 시작 이벤트는 `cohort` 쿼리로 정함<br>`visitor`(방문자)는 `_new`로 전체, Web, Android 3회<br>`signup`(가입자)은 가입 커스텀 이벤트로 3회<br>`first-chat`(채팅 시작자)은 `server_chat_aiMessage_processed_succeeded`에 이벤트 속성 `turn_number`가 `"1"`이고 `is_regenerated`가 `false`인 필터로 3회<br>구간 모드 `rm`은 보내지 않아 기본값 `n-day`이며 원본 Amplitude 차트와 같음<br>전체는 전체 조건, Web은 웹 조건, Android는 앱 조건으로 시작과 복귀 이벤트의 이벤트 필터에 넣음<br>전체는 시작과 복귀의 플랫폼이 웹이나 앱이면 되어 다른 플랫폼으로 복귀한 사용자도 복귀로 셈<br>응답은 코호트 날짜마다 `count`, `outof`, `incomplete` 객체 배열<br>인덱스 0은 코호트 전체 인원이라 `count`와 `outof`가 같고 그 값을 시작 인원으로 씀<br>인덱스 1이 시작일 당일(Amplitude의 Day 0)이고 인덱스 n + 1이 Day n<br>인덱스 2부터 8까지와 31의 `count`를 `outof`로 나눈 값이 D1부터 D7까지와 D30<br>Dn은 시작일로부터 n일 뒤 날짜가 끝나지 않았거나 인덱스 n + 1이 없거나 `incomplete`거나 `outof`가 0이면 `null`<br>코호트 키는 `Oct 23, 2026` 같은 영문 월 약자 날짜라 KST 날짜로 바꿔 씀<br>조회마다 코호트 날짜별로 배열을 저장하며 시작 이벤트가 매개변수 해시에 들어가 시작 집단마다 저장 키가 따로 |
| 세션 조회 | 평균 세션 길이 `GET /api/2/sessions/average`와 사용자당 세션 수 `GET /api/2/sessions/peruser`를 각각 전체, Web, Android로 3회씩 6회<br>조건은 세그먼트 `s`에 넣으며 전체는 `{"prop":"country","op":"is","values":["South Korea","(none)"]}`와 `{"prop":"platform","op":"is","values":["Web","Android"]}`, Web은 같은 국가 조건과 `platform` `Web`, Android는 같은 국가 조건과 `platform` `Android`<br>`segment`가 `guest`면 `s`에 `{"prop":"user_id","op":"is","values":["(none)"]}`, `member`면 `op`가 `is not`인 같은 조건을 더하고 `all`이면 넣지 않음<br>세션 조회는 이벤트 필터를 받지 않아 세그먼트 조건으로 거르며 조건 수가 하나 늚<br>응답은 `data.series`의 일별 값(평균 길이는 초, 사용자당 세션 수는 그날 세션이 있는 사용자 1명당 세션 수)이며 `seriesCollapsed`의 기간 평균은 쓰지 않음<br>`data.xValues`는 `2026-10-22T00:00:00` 같은 날짜시각 문자열이라 앞의 날짜 부분을 그 값의 날짜로 씀 |
| 세션 길이 분포 조회 | 세션 길이 분포 `GET /api/2/sessions/length`를 날짜마다 `start`와 `end`를 그 날짜로 두고 전체, Web, Android 3회<br>응답이 범위 전체의 합이라 날짜를 연속 구간으로 묶지 않음<br>`s`는 평균 세션 길이와 같은 조건이고 `segment`도 같음<br>구간 매개변수를 보내지 않아 Amplitude 기본 구간 9개(0~3초, 3~10초, 10~30초, 30~60초, 60~180초, 180~600초, 600~1,800초, 1,800~3,600초, 3,600~86,400초)를 씀<br>응답의 `data.xValues`는 `0s-3s` 같은 `{시작 초}s-{끝 초}s` 구간 이름, `data.series[0]`은 같은 순서의 구간별 세션 수<br>세션이 없는 구간은 응답에서 빠지고 그날 세션이 0건이면 `xValues`와 `series`가 모두 빈 배열이라 `series[0]`도 빈 배열로 봄<br>구간 이름의 시작 초와 끝 초로 기본 구간 위치를 찾고 빠진 구간은 0으로 채움<br>기본 구간에 없는 구간 이름, 같은 구간의 중복, `xValues`와 `series[0]`의 길이 차이, 음수나 정수가 아닌 세션 수는 형식 오류(`parse_error`)<br>일별 지표로 날짜마다 구간별 세션 수 9개 배열을 저장<br>응답은 준비된 날짜의 구간별 합과 그 합의 중앙값 구간, 날짜마다 9칸을 더한 그날 세션 수<br>`s`는 이 조회에도 적용됨(2026-10-28 운영 키로 같은 날짜를 플랫폼과 `user_id` 조건만 바꿔 조회하자 값이 달라짐) |
| 신규 가입자 | `users`를 `created_at`의 KST 날짜로 묶고 팀 계정 제외 목록을 뺌<br>탈퇴 회원도 셈<br>`social_accounts`에 `user_id`가 그 회원인 행이 하나도 없는 회원(`deleted_at`이 있는 행도 행으로 셈)은 뺌<br>누계는 범위 첫날 KST 자정 전에 생성된 회원 수에 일별 `total`을 차례로 더하며 범위 전 회원 수에도 같은 두 제외를 적용<br>가입 경로는 그 회원의 `social_accounts` 중 `connected_at`이 가장 이른 행의 `provider`가 `GOOGLE`, `KAKAO`<br>게스트 이관은 `migrated_at`이 있는 회원 |
| 신규 가입자 플랫폼 | 가입 커스텀 이벤트에 전체, 웹, 앱 조건을 건 `uniques` 3회<br>가입 전환율의 분모는 사용자 활동의 `_new` 전체, 웹, 앱 조회와 같은 조회 정의라 저장 값을 함께 쓰고 없는 날짜만 받음<br>가입 전환율은 날짜와 플랫폼마다 가입 고유 사용자를 `_new` 고유 사용자로 나누고 `_new`가 0이면 `null`<br>일별 지표로 저장<br>Amplitude 값을 받지 못해도 DB 값은 응답하고 그 날짜를 준비 중으로 알림<br>플랫폼 조회의 백그라운드 갱신은 차례 대기를 포함해 5초 한도이고 넘기면 시간 초과 실패로 처리<br>시간 초과면 그때까지 받은 조회 값만 저장하고 나머지 날짜는 준비 중<br>갱신을 기다리는 요청도 이 한도가 끝나면 DB 값과 받은 플랫폼 값으로 바로 응답 |
| 앱 신규 활성 사용자 | 퍼널 조회를 날짜마다 `start`와 `end`를 그 날짜로 두고 1회<br>순서 모드, 전환 창 86,400초, 신규 사용자 기준(`n=new`)<br>1단계는 `country` 조건과 `platform` `Android`인 `_active`, 2단계는 `country` 조건만 건 핵심 활동 커스텀 이벤트<br>2단계에 플랫폼 조건을 두지 않음<br>신규 사용자의 첫 서버 이벤트가 앱 SDK 이벤트보다 먼저 도착하면 `platform`이 비고 1단계가 앱 사용자를 정하기 때문<br>1단계 사용자 수가 그날 앱 신규 사용자, 2단계가 앱 신규 활성 사용자<br>응답이 범위 전체의 값이라 날짜를 연속 구간으로 묶지 않음<br>일별 지표로 날짜마다 두 단계 사용자 수 배열을 저장<br>활성화 비율은 2단계를 1단계로 나누고 1단계가 0이면 `null` |

<br>

### 4-1-18 전환 지표

Amplitude 퍼널과 턴 도달률 플랫폼 조회는 공통 규칙을 따르며 비용과 기간 상한도 그 절의 표에 있다. ([4-1-20 Amplitude 조회 공통](#4-1-20-amplitude-조회-공통))

| 항목 | 규칙 |
|---|---|
| 퍼널 조회 | 순서 모드, 활성 사용자 기준이고 `web-first-visit`, `first-visit-activation`, `android-activation`만 신규 사용자 기준(`n=new`)<br>전환 창은 `web-to-android`만 2,592,000초(30일)이고 나머지는 86,400초<br>단계마다 이벤트 필터에 국내 조건과 플랫폼 조건<br>`login-signup`, `android-activation`, `web-to-android`는 행마다 정한 플랫폼 조건<br>퍼널마다 별도 엔드포인트 호출이라 따로 갱신 |
| `web-first-visit` | 캠페인 간편 제작 퍼널과 같은 6단계와 신규 사용자 기준, 플랫폼 Web, 1회 |
| `creation-entry-chat` | 캠페인 간편 제작 퍼널과 같은 6단계, 활성 사용자 기준, 요청 플랫폼, 1회 |
| `android-first-visit` | `client_login_viewed` → `client_chat_messageInput_submitted`, 플랫폼 Android, 1회 |
| `first-visit-activation` | `_active` → `client_chat_messageInput_submitted` → 이벤트 속성 `turn_number`가 5 이상인 `client_chat_messageInput_submitted`, 신규 사용자 기준, 1회 |
| `login-signup` | `client_login_viewed` → 가입 커스텀 이벤트, 1회<br>1단계만 요청 플랫폼 조건이고 2단계는 국내 조건만<br>앱 신규 사용자의 가입 서버 이벤트는 `platform`이 빌 수 있기 때문 |
| `android-activation` | `_active` → 가입 커스텀 이벤트 → 핵심 활동 커스텀 이벤트, 신규 사용자 기준, 1회<br>1단계만 `platform` `Android` 조건이고 2단계와 3단계는 국내 조건만<br>앱 신규 활성 사용자와 같은 이유 |
| `web-to-android` | `platform` `Web`인 `_active` → `platform` `Android`인 `_active`, 전환 창 30일, 1회<br>두 단계 모두 국내 조건<br>웹과 앱의 이벤트가 같은 Amplitude 사용자로 병합된 사람만 셈 |
| `story-creation` | `client_storyCreate_storyGeneration_requested` → `client_storyCreate_storylineOption_selected` → `client_storyCreate_storyCompletion_requested` → `client_storyCreate_completed`, 1회 |
| `story-detail-chat` | 캠페인 상세 진입 퍼널과 같은 7단계에서 캠페인 조건을 빼고 `storyId`가 있을 때만 1단계와 2단계에 `story_id` 필터, 1회 |
| `guest-limit-login` | `client_guestLimitDialog_shown` → `client_guestLimitDialog_loginButton_clicked` → 로그인 커스텀 이벤트, 1회<br>로그인 커스텀 이벤트는 구글과 카카오 로그인 성공을 묶어 같은 사용자가 두 경로로 로그인해도 한 번 셈<br>웹은 1단계와 2단계 이벤트를 보내지 않아 웹 퍼널은 첫 단계가 0 |
| 턴 도달률 | 범위 안에 생성된 삭제되지 않은 `story_chats`를 `user_id` 유무로 게스트와 회원으로 나누고 `current_turn`이 기준 턴 1, 2, 3, 4, 5, 6, 7, 10, 15, 20, 30, 50 이상인 수를 각각 셈<br>팀 계정 제외 목록 적용 |
| 턴 도달률 플랫폼 | 이벤트 `server_chat_aiMessage_processed_succeeded`에 이벤트 속성 `is_regenerated`가 `false`이고 `turn_number`가 기준 턴(문자열 `"1"`~`"50"`)인 필터를 건 합계(`m=totals`)<br>기준 턴 12개와 웹, 앱 조건으로 24회<br>`segment`가 `guest`면 사용자 속성 `user_id` `is` `(none)`, `member`면 `is not` `(none)` 필터를 더하고 `all`이면 넣지 않음<br>전체는 웹과 앱의 합<br>일별 지표로 저장하고 응답은 준비된 날짜의 합<br>성공 이벤트는 턴 저장 뒤 한 번 보내고 재시도는 같은 `insert_id`라 중복되지 않음<br>Amplitude 값을 받지 못하거나 시간 한도를 넘겨도 DB 값은 응답하며 처리는 신규 가입자 플랫폼과 같음 |
| 게스트에서 회원으로 | 소유 회원의 `users.migrated_at`이 있고 채팅 `created_at`이 그보다 이른 채팅 중 `current_turn`이 5 이상인 수와 6 이상인 수<br>채팅별 이관 시각이 없어 회원의 이관 시각으로 판정 |

<br>

### 4-1-19 기능과 품질 지표

Amplitude 조회는 공통 규칙을 따르며 비용과 기간 상한도 그 절의 표에 있다. ([4-1-20 Amplitude 조회 공통](#4-1-20-amplitude-조회-공통))

| 항목 | 규칙 |
|---|---|
| 기능 사용 조회 | 채팅 메시지 전송 이벤트 합계 1회와 이벤트 속성 `input_mode`가 `choice`, `plain`, `block`인 이벤트 필터를 하나씩 건 합계 3회<br>`client_chat_streamError_shown` 합계 1회<br>`client_chat_loadError_shown`, `client_storyList_loadError_shown`, `client_creditShortageDialog_shown`, `client_creditCharge_viewed`, `client_creditCharge_attendanceButton_clicked`, `client_invite_codeInput_succeeded` 고유 사용자 6회<br>활동량은 `server_chat_aiMessage_processed_succeeded`에 이벤트 속성 `is_regenerated`가 `false`인 필터를 건 합계, `client_storyCreate_completed` 합계, `client_generalCreate_completed` 합계, 핵심 활동 커스텀 이벤트 고유 사용자 4회<br>`platform`이 `web`이면 웹 조건, `android`면 앱 조건, `all`이면 전체 조건의 조회 묶음 하나<br>`segment`가 `guest`면 모든 조회에 사용자 속성 `user_id` `is` `(none)` 이벤트 필터를, `member`면 `is not` `(none)` 필터를 더함 |
| 활동량 | 핵심 활동 사용자 1인당 채팅 메시지 전송 수와 간편 제작 완료 수는 날짜마다 전송 합계와 간편 제작 완료 합계를 핵심 활동 고유 사용자로 나눔<br>핵심 활동 사용자가 0이면 `null` |
| 입력 방식 | `choice`, `plain`, `block`은 각 필터 조회의 합계<br>`unknown`은 전송 합계에서 세 값을 뺀 값 |
| 오류율 | 날짜마다 스트림 오류 합계를 전송 합계로 나눔 |
| 간편 제작 실패율 | `story_creation_requests`에서 `stage`가 `STORY_COMPLETION`이고 `created_at`이 범위 안인 행을 KST 날짜로 묶어 `status`가 `COMPLETED`인 수와 `FAILED`인 수를 셈<br>`PENDING`은 진행 중이라 뺌<br>실패 뒤 같은 `request_id`로 다시 시도하면 같은 행이 바뀌므로 지금 상태로 셈<br>`user_id`가 팀 계정 제외 목록인 행은 빼고 게스트 행은 포함<br>`platform`과 `segment`와 무관하고 Amplitude 조회와 비용 예산을 쓰지 않음 |
| 채팅 옵션 비중 | 범위 안에 생성된 삭제되지 않은 `story_chats`를 `created_at`의 KST 날짜로 묶고 `persona_name_snapshot`이 있는 수와 `model_code`별 수를 셈<br>모델별 턴 수는 범위 안에 생성된 AI 응답 메시지를 메시지 `created_at`의 KST 날짜와 메시지의 `model_code`(그 턴의 청구 모델)로 묶어 셈<br>메시지 `model_code`가 `NULL`이면 `UNRECORDED`로 묶음<br>채팅의 `model_code`는 쓰지 않음<br>재생성 판본은 세지 않고 채팅의 삭제 여부와 생성일은 보지 않음<br>팀 계정 제외 목록 적용 |
| 채팅 옵션 플랫폼 | 채팅 시작 사용자는 이벤트 `client_storyDetail_chatStartButton_clicked`의 고유 사용자를 필터 없이 1회, 이벤트 속성 `persona_type`이 `default`, `persona`, `(none)`인 필터를 하나씩 건 고유 사용자 3회를 전체, 웹, 앱 조건으로 12회<br>`chatStarters`는 필터 없는 값, `chatStartersByPersonaType`은 세 필터 값이고 `(none)`은 키 `none`<br>고유 사용자라 전체는 전체 조건 조회 값<br>모델 턴 수는 턴 도달률 플랫폼과 같은 성공 이벤트에 `is_regenerated` `false`와 `model_code`가 그 모델 코드인 필터를 건 합계를 모델 코드마다 웹, 앱으로 조회하고 전체는 두 값의 합<br>모델 코드는 요청 시점 `chat_models`의 모든 `code`이고 코드마다 저장 키가 따로라 모델이 늘어도 기존 값은 다시 받지 않음<br>`segment` 필터는 턴 도달률 플랫폼과 같음<br>일별 지표로 저장<br>Amplitude 값을 받지 못하거나 시간 한도를 넘겨도 DB 값은 응답하며 처리는 신규 가입자 플랫폼과 같음 |
| AI 비용 | 상태가 성공인 `ai_call_logs`를 `created_at`의 KST 날짜, `feature`, `model`로 묶어 호출 수, `input_token_count`와 `output_token_count`의 합, 토큰 수가 없는 호출 수를 셈<br>`model`이 `NULL`인 기록은 한 묶음<br>금액은 Langfuse에서 받은 날짜별 비용을 같은 기능과 모델 조합에 붙임 ([4-1-23 AI 비용의 Langfuse 조회](#4-1-23-ai-비용의-langfuse-조회))<br>`chat_image`는 성공 호출 수에 실시간 이미지 장당 원가를 곱함<br>턴당 원가와 스토리당 원가의 분모는 AI 호출 기록의 성공 수<br>팀 계정 제외 목록은 적용하지 않음 |

<br>

### 4-1-20 Amplitude 조회 공통

분석 지표, 캠페인 분석, 사용자와 전환과 기능 지표의 Amplitude 조회가 함께 쓰는 규칙이다. 엔드포인트별 조회 구성은 각 절에 있다.

**1. 호출과 조건**

| 항목 | 규칙 |
|---|---|
| 호출 대상 | Amplitude Dashboard REST API<br>이벤트 세분화 `GET /api/2/events/segmentation`, 퍼널 `GET /api/2/funnels`, 리텐션 `GET /api/2/retention`, 평균 세션 길이 `GET /api/2/sessions/average`, 사용자당 세션 수 `GET /api/2/sessions/peruser`, 세션 길이 분포 `GET /api/2/sessions/length`<br>US 데이터 센터 주소<br>API 키와 시크릿 키의 기본 인증 |
| 사용자 속성 조건 | 국가, 플랫폼, 캠페인, 소스 같은 사용자 속성 조건은 세그먼트 `s`가 아니라 이벤트 필터로 넣음<br>`e`의 `filters`에 `subprop_type`이 `user`인 조건이며 퍼널은 단계마다 같은 조건을 넣음<br>`gp:` 접두 속성 이름은 그대로 씀<br>세그먼트는 기본 하나뿐이라 조건 수가 1 |
| 국내 조건 | 사용자 속성 `country`가 `South Korea` 또는 `(none)`인 이벤트 필터<br>캠페인 분석과 푸시 열람은 각 절의 조건을 따름 |
| 조회 조건 | 웹: 국내 조건과 `platform` `Web`<br>앱: 국내 조건과 `platform` `Android`<br>전체: 국내 조건과 `platform` `is` `["Web","Android"]`<br>플랫폼 없음: 국내 조건과 `platform` `(none)` |
| 플랫폼 값 | 고유 사용자, 평균, 세션, 리텐션의 전체는 전체 조건 조회 하나의 값이라 웹과 앱을 함께 쓴 사용자를 한 번 셈<br>이벤트 합계(`m=totals`)의 전체는 이벤트마다 `platform` 값이 하나라 웹과 앱 조회 값의 합과 같음<br>웹과 앱 값을 한 응답에 함께 주는 턴 도달률과 채팅 옵션 플랫폼의 모델 턴 수는 전체 조건을 따로 조회하지 않고 두 값을 더함<br>요청한 플랫폼 하나의 값만 주는 기능 사용은 `all`이면 합계도 전체 조건 묶음 하나로 조회함<br>웹과 앱 두 묶음을 받아 더하면 합계 조회가 두 배라서임<br>플랫폼 없음은 어떤 전체에도 넣지 않음<br>합을 이루는 조회 가운데 하나라도 저장 값이 없는 날짜는 준비 중 날짜이고 나머지 조회만으로 합을 내지 않음<br>국내 조건 밖 국가의 사용자는 로그인 여부와 무관하게 세지 않음 |
| 커스텀 이벤트 | 가입, 로그인, 핵심 활동은 Amplitude 커스텀 이벤트를 `e`나 퍼널 단계의 `event_type`에 이름 그대로 넣음<br>가입 커스텀 이벤트는 `ce:신규 가입 (구글·카카오)`, 로그인 커스텀 이벤트는 `ce:로그인 성공 (구글·카카오)`, 핵심 활동 커스텀 이벤트는 `ce:핵심 활동`이고 구성은 제품 제약([2-4 제품 제약](2-REQUIREMENTS.md#2-4-제품-제약))<br>구성에 든 이벤트 속성 조건은 커스텀 이벤트 정의에 있어 조회에 따로 걸지 않음 |
| 크기 비교 조건 | 턴 번호 5 이상은 `{"subprop_type":"event","subprop_key":"turn_number","subprop_op":"greater or equal","subprop_value":["5"]}` |
| 여러 값 조건 | 사용자 속성과 이벤트 속성 모두 여러 값 중 하나에 맞는 조건은 `subprop_op` `is`에 값 배열을 넣어 OR로 씀<br>예: `{"subprop_type":"event","subprop_key":"utm_medium","subprop_op":"is","subprop_value":["community","social"]}`<br>`in` 연산자는 운영에서 HTTP 400(code 229)으로 거절되어 쓰지 않음 |
| 세그먼트 조건 | 이벤트를 받지 않는 세션 조회와 코호트 조건에만 `s`를 씀 |
| 값이 정해진 묶음 | 플랫폼과 입력 방식처럼 값을 미리 아는 묶음은 묶음 속성을 쓰지 않음<br>값마다 이벤트 필터를 건 같은 이벤트를 따로 조회<br>세분화 요청 하나에는 `e`와 `e2`로 이벤트 둘까지 넣을 수 있음 |
| 값이 열린 묶음 | 유입 소스, 게시글, 푸시 캠페인, 광고 소재, 설치 경로처럼 값을 미리 알 수 없는 묶음만 묶음 속성을 쓰고 한 조회에 하나만 씀 |
| 퍼널 응답 | 조건에 맞는 사용자가 없으면 HTTP 200에 `data`가 빈 배열로 오며 단계마다 0으로 처리<br>`data`가 없거나 `null`이거나 항목의 단계 수가 요청한 단계 수와 다르면 형식 오류로 보고 그 조회를 실패(`parse_error`)로 처리 |
| 묶음 응답 | 묶음 속성을 건 세분화에서 범위 안에 묶음 값이 하나도 없으면 날짜마다 빈 배열로 저장하고 정상 0으로 처리<br>묶음 이름이 없는 계열은 묶음 값이 없는 것으로 보며 그 계열의 값이 모두 0이어야 함<br>묶음 이름이 없는 계열에 0이 아닌 값이 있으면 형식 오류(`parse_error`)로 보고 그 조회를 실패로 처리 |
| 날짜 | `i=1`, `start`와 `end`는 범위의 `YYYYMMDD`<br>Amplitude 프로젝트 시간대가 KST라 응답 날짜를 그대로 씀 |
| 호출 순서 | 한 태스크의 Amplitude 호출은 엔드포인트와 갱신이 달라도 한 번에 하나만 보냄<br>프로젝트 전체의 동시 요청 한도 5를 여러 태스크가 나눠 쓰기 때문 |

조건을 넣는 방식은 2026-10-23 운영 키로 확인했다. 리텐션의 시작과 복귀 이벤트 필터는 세그먼트 방식과 값이 같고 세션 조회는 `s`를 적용하며 이벤트 필터 `platform is (none)`과 `gp:initial_utm_campaign is not`도 의도대로 동작해 광고 외 값이 전체에서 광고를 뺀 값과 같았다.

<br>

**2. 비용 산식**

Amplitude는 요청마다 비용을 매기고 프로젝트 전체에 5분 1,000, 1시간 108,000의 한도를 둔다.

| 항목 | 규칙 |
|---|---|
| 비용 | 일수 × 조건 수 × 유형 비용 |
| 일수 | 요청의 `start`부터 `end`까지의 날짜 수<br>`i`와 무관 |
| 조건 수 | 세그먼트 수 + 세그먼트 안 조건 수<br>`s`가 없으면 기본 세그먼트 하나라 1<br>코호트 조건은 조건으로 셈<br>이벤트 필터는 세지 않음<br>묶음 속성 하나는 세그먼트 4개로 셈 |
| 유형 비용 | 세분화는 이벤트 수, 묶음 속성이 있으면 묶음 하나와 이벤트 하나마다 4를 더함<br>퍼널은 단계 수 × 2, 묶음 속성이 있으면 같은 방식으로 더함<br>리텐션 8<br>세션 4 |

이벤트 하나에 묶음 속성 하나를 건 세분화 조회는 조건 수 1 + 4 = 5, 유형 비용 1 + 4 = 5라 하루 25이고 묶음 속성이 둘이면 9 × 9 = 81이다.

<br>

**3. 비용 예산**

| 항목 | 규칙 |
|---|---|
| 예산 | 태스크마다 최근 5분 동안 500<br>설정값<br>운영 태스크 둘이 프로젝트 한도 1,000을 나눠 쓰는 몫 |
| 예약 | 갱신을 시작할 때 그 갱신에서 보낼 조회 비용 합을 한 번에 예약<br>남은 예산 확인과 예약을 원자적으로 처리해 서로 다른 키의 갱신이 같은 잔여 예산을 함께 통과하지 않음 |
| 일별 지표의 부족 | 받아야 할 날짜가 남은 예산보다 많으면 예산 안에 드는 날짜만 받음<br>하루치도 예약할 수 없으면 호출하지 않고 그 키에 60초 쿨다운<br>받지 못한 날짜는 응답의 준비 중 날짜이고 쿨다운 뒤 요청에서 이어 받음 |
| 범위 지표의 부족 | 조회 하나는 기간을 나눌 수 없어 예약하지 못하면 보내지 않음<br>범위 지표만 받는 엔드포인트에서 `to`가 오늘이나 어제인 범위는 받아야 할 조회 비용 합을 한 번에 예약하고 모자라면 아무 조회도 보내지 않음<br>`to`가 확정일인 범위와 일별 지표를 함께 받는 엔드포인트의 범위 지표는 조회마다 따로 예약해 예산 안에 드는 조회만 보내고 받은 값을 저장<br>호출 직전에 저장 값을 다시 읽어 그 사이 다른 태스크가 저장한 조회는 보내지 않고 예약분을 되돌림<br>보내지 않은 조회는 다음 요청에서 받음<br>범위 값이 하나라도 없으면 사용 불가로 응답하는 엔드포인트(캠페인의 세 퍼널, 누적 도달, 유입 소스)는 그 사이 사용 불가이고 사용자 활동의 MAU처럼 값 없음으로 응답하는 엔드포인트는 그대로<br>아무 조회도 예약하지 못하면 호출하지 않고 그 키에 60초 쿨다운 |
| 반환 | 갱신이 끝나면 성공한 조회의 비용만 남김<br>실패한 조회와 보내지 않은 조회의 예약분은 되돌림 |
| 기간 상한 | 일별 지표는 비어 있는 날짜를 여러 5분에 나눠 받으므로 DB 지표와 같은 366일<br>범위 지표는 한 번에 예약하는 조회 비용 합이 500 안에 들도록 정함<br>캠페인의 세 퍼널은 `to`가 확정일이면 조회 하나의 비용이 500 안에 드는 일수까지 늘리고 누적 도달은 같은 하위 구분의 첫 방문 활성화 퍼널과 같은 상한 |
| 로그 | 예산 부족은 사유 `budget_exceeded` |

<br>

**4. 값 저장과 갱신**

지난 날짜의 Amplitude 값은 다시 받아도 바뀌지 않으므로 DB에 영구 저장하고 비어 있거나 만료된 날짜만 조회한다. 저장 테이블은 태스크가 함께 쓰고 배포 뒤에도 유지된다. ([3-2-5 Amplitude 조회 값](3-2-DB-SCHEMA.md#3-2-5-amplitude-조회-값))

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**기간 쿼리 검증**
KST 날짜 범위 확정`"] --> B["`**저장 값 읽기**
날짜별 유효 판정`"]
    B --> C{"`**값이 없거나 만료된
날짜가 있는가**`"}
    C -->|없음| R["`**응답**
저장 값과 준비 중 날짜`"]
    C -->|있음| D{"`**쿨다운이거나
다른 요청이 갱신 중인가**`"}
    D -->|예| R
    D -->|아니오| S["`**백그라운드 갱신 시작**`"]
    S --> W{"`**저장 값이 없는
날짜가 있는가**`"}
    W -->|없음| R
    W -->|있음| V["`**갱신을 기다림**
끝나거나 10초가 지나면 응답`"]
    V --> R
    S -.-> E
    subgraph BG["`**백그라운드 갱신**`"]
        E{"`**하루치 이상
예약할 수 있는가**`"}
        E -->|아니오| H["`**쿨다운 60초 시작**`"]
        E -->|예| F["`**Amplitude 조회**
최근 날짜부터 예산 안의 날짜를
연속 구간으로 묶어 순서대로`"]
        F -->|성공한 조회| G["`**값 저장**
upsert, 확정 표시`"]
        F -->|실패| H
    end
    style BG fill:#FAFAFA,stroke:#AAAAAA
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,B,C,D,E,G,H,R,S,V,W comp
    class F task
```

응답에는 유효한 값과 만료된 저장 값을 쓴다. 엔드포인트의 조회 가운데 하나라도 저장 값이 없는 날짜는 준비 중 날짜로 알리고 준비된 날짜가 하나도 없으면 사용 불가로 응답한다.

| 항목 | 규칙 |
|---|---|
| 일별 지표 | 날짜마다 값이 따로인 조회<br>분석 지표, 캠페인 추이, 광고 소재, 앱 유입, 사용자 활동의 DAU와 신규 방문자와 사용자당 전송 수, 사용자 세션, 세션 길이 분포, 앱 신규 활성 사용자, 기능 사용, 푸시 열람, 신규 가입자 플랫폼, 턴 도달률 플랫폼, 채팅 옵션 플랫폼<br>조회 정의와 날짜를 키로 날짜마다 한 행 |
| 리텐션 | 코호트 날짜를 키로 그날 코호트의 배열을 한 행으로 저장 |
| 범위 지표 | 범위 전체가 한 값인 조회<br>캠페인의 세 퍼널과 누적 도달과 유입 소스, 전환 퍼널, MAU<br>조회 정의와 `from`, `to`를 키로 한 행 |
| 조회 정의 | 지표 식별자와 매개변수 해시<br>매개변수 해시는 경로, 이벤트, 이벤트 필터, 세그먼트, 집계 방식, 묶음 속성, 퍼널 설정을 정해진 순서로 직렬화한 JSON의 SHA-256<br>캠페인 값, 대상 스토리, 플랫폼, 게스트와 회원 구분, 기준 턴, 모델 코드, 코호트 ID가 해시에 들어가며 정의가 바뀌면 새 키로 다시 받음<br>커스텀 이벤트는 이름만 해시에 들어가 Amplitude에서 구성을 바꿔도 키가 같음 |
| 확정일 | KST 오늘에서 2일 이전까지의 날짜 |
| 일별 값의 유효 | 오늘은 받은 지 10분<br>어제는 오늘 받은 값이며 어제가 된 뒤 하루 한 번 다시 받음<br>확정일은 그 날짜가 끝난 뒤 받은 값이면 확정하고 다시 받지 않음<br>그 날짜 안에 받은 값만 있으면 한 번 더 받아 확정<br>앱 신규 활성 사용자는 전환 창이 다음 날까지 이어져 그 날짜의 다음 날이 끝난 뒤 받은 값만 확정하고 그 전에 받은 값만 있으면 확정일에 한 번 더 받음 |
| 리텐션 값의 유효 | 인덱스 0~31(32칸)이 모두 있고 어느 것도 `incomplete`가 아니면 확정<br>그 전에는 오늘 받은 값이 유효하고 하루 한 번 다시 받음<br>저장 값을 읽을 때 `finalized_at`이 있어도 배열이 이 조건에 맞지 않으면 저장 행의 `finalized_at`을 비우고 확정 전 코호트와 같은 규칙으로 다시 받음 |
| 범위 값의 유효 | `to`가 오늘이나 어제면 받은 지 10분<br>`to`가 확정일이면 `to`가 끝난 뒤 받은 값을 확정<br>퍼널은 전환 창이 `to` 뒤로 이어져 `to`에 전환 창 일수(1일 또는 `web-to-android`의 30일)를 더한 날짜가 끝난 뒤 받은 값만 확정<br>`to`가 확정일이지만 그 날짜가 끝나지 않았으면 오늘 받은 값이 유효하고 하루 한 번 다시 받음 |
| 조회할 날짜 | 일별 지표는 범위 안에서 유효한 값이 없는 날짜만<br>최근 날짜부터 남은 예산으로 받을 수 있는 날짜 수만큼 고르고 연속 구간으로 묶어 구간마다 조회<br>세션 길이 분포와 앱 신규 활성 사용자는 날짜마다 따로 조회<br>호출 직전에 저장 값을 다시 읽어 그 사이 다른 태스크가 저장한 날짜는 뺌<br>그 엔드포인트의 모든 조회에 유효한 값이 있는 날짜는 조회하지 않음 |
| 저장 | 성공한 조회의 값은 바로 upsert<br>확정한 행은 `finalized_at`을 채우고 덮어쓰지 않음 |
| 갱신 실행 | 요청 스레드가 아닌 백그라운드 작업<br>비용 예약, 조회할 날짜 고르기, 호출, 저장, 확정, 쿨다운을 모두 그 작업 안에서 처리<br>시간 한도는 요청이 아니라 백그라운드 갱신에 걸림([5-3-5 재시도와 시간 한도](5-3-ERROR-HANDLING.md#5-3-5-재시도와-시간-한도)) |
| 단일 갱신 | 갱신 표식, 갱신 중에 온 다른 요청의 응답, 갱신 실행기는 [5-2-2 멱등과 1회 처리](5-2-CONCURRENCY.md#5-2-2-멱등과-1회-처리) |
| 요청 대기 | 응답에 쓸 모든 날짜와 범위에 저장 값이 있으면 만료됐어도 기다리지 않고 바로 응답<br>저장 값이 없는 날짜나 범위 값이 있을 때만 그 요청이 시작한 갱신을 최대 10초 기다림<br>10초 안에 끝나면 그 갱신이 받은 값으로 응답하며 저장에 실패한 값도 씀<br>넘으면 그 시각에 DB에 저장된 값만 다시 읽어 준비 중 날짜와 함께 응답하고 저장되지 않은 값은 쓰지 않음<br>갱신은 응답 뒤에도 시간 한도까지 계속 |
| 실패 | 응답 오류, 호출 한도 초과, 시간 초과, 응답 해석 실패면 그 키에 60초 쿨다운<br>실패한 조회 뒤의 조회는 보내지 않음<br>실패 전에 성공한 조회의 값은 저장<br>쿨다운 중 요청은 갱신을 시작하지 않고 저장 값으로 바로 응답<br>자격 증명이 비어 있으면 호출 없이 저장 값으로 응답하고 저장 값도 없으면 사용 불가 |
| 저장 실패 | 저장하지 못한 값은 10초 안에 끝난 갱신을 기다린 요청의 응답에만 쓰임<br>그 날짜는 다음 요청이 시작한 갱신에서 다시 받음 |
| 응답의 `asOf` | 응답에 쓴 확정 전 값 가운데 가장 이르게 받은 시각<br>확정 값만 썼으면 그 가운데 가장 늦게 받은 시각 |

<br>

**5. 새벽 배치와 초기 백필**

화면 요청이 긴 범위를 처음 열 때 여러 5분을 기다리지 않도록 서버가 기본 지표 키의 값을 미리 받아 둔다. 배치와 백필은 화면 요청과 같은 저장소, 같은 비용 예산 계수기, 같은 유효 판정을 쓴다.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**5분마다 실행**`"] --> B{"`**이 5분 슬롯을
선점했는가**`"}
    B -->|아니오| Z["`**종료**`"]
    B -->|예| C{"`**KST 03:00 이후이고
오늘 새벽 배치가 남았는가**`"}
    C -->|예| D["`**새벽 배치**
기본 지표 키의 어제 날짜와
확정 전 리텐션 코호트`"]
    C -->|아니오| E{"`**비어 있는 확정일이
남았는가**`"}
    E -->|예| F["`**초기 백필**
최근 확정일부터`"]
    E -->|아니오| L
    D --> G["`**Amplitude 조회와 값 저장**
배치 몫 안에서`"]
    F --> G
    G --> L["`**AI 비용 확정 값 저장**
Langfuse, 보관 기간 안 확정일`"]
    L --> Z
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,B,C,D,E,F,Z comp
    class G,L task
```

| 항목 | 규칙 |
|---|---|
| 실행 | 5분마다 한 번<br>태스크마다 스케줄러가 돌지만 KST 5분 슬롯마다 Redis `SET NX`로 슬롯 키를 먼저 잡은 태스크 하나만 실행<br>슬롯 키는 10분 뒤 사라짐 |
| 기본 지표 키 | 분석 지표의 일별 조회<br>사용자 활동의 일별 조회(전체, Web, Android, 플랫폼 없음)<br>사용자 세션(평균 세션 길이와 사용자당 세션 수)과 세션 길이 분포의 `segment` `all` 일별 조회<br>앱 신규 활성 사용자 일별 조회<br>기능 사용의 `segment` `all`인 전체, 웹, 앱 일별 조회<br>캠페인 목록에서 종료일이 없는 캠페인의 추이와 광고 소재 일별 조회<br>앱 유입 일별 조회<br>신규 가입자 플랫폼 일별 조회<br>턴 도달률과 채팅 옵션의 `segment` `all` 플랫폼 일별 조회<br>사용자 리텐션의 방문자(`cohort` `visitor`) 코호트 조회<br>푸시 열람의 웹 조회 둘과 앱 조회 둘<br>퍼널, 누적 도달, 유입 소스, MAU 같은 범위 지표는 넣지 않음 |
| 새벽 배치 | KST 03:00 이후 첫 실행부터 시작<br>기본 지표 키의 어제 날짜와 방문자의 확정 전 리텐션 코호트(최근 33일 이내) 가운데 오늘 받은 값이 없는 것을 받음<br>앱 신규 활성 사용자는 어제와 그저께 날짜를 받음<br>푸시 열람은 어제가 그 플랫폼의 측정 시작일 이후인 조회만 받음<br>모두 받으면 그날의 새벽 배치가 끝나고 끝났는지는 저장 값으로 판단 |
| 초기 백필 | 새벽 배치가 남지 않은 실행에서 기본 지표 키의 비어 있는 확정일을 받음<br>리텐션은 범위 안의 확정 전 코호트 가운데 오늘 받은 값이 없는 것도 받음<br>범위는 서비스 시작일(설정값, 기본 2026-07-01)부터 오늘에서 2일 전까지이며 캠페인 추이와 광고 소재는 그 캠페인의 시작일부터<br>푸시 열람의 웹 조회와 앱 조회는 그 플랫폼의 측정 시작일부터이고 측정 시작일이 비어 있으면 받지 않음<br>최근 날짜부터 연속 구간으로 묶어 받고 비어 있는 날짜가 없어지면 저절로 끝남 |
| 예산 몫 | 배치와 백필은 태스크 계수기에서 최근 5분 동안 합쳐 300(설정값)까지만 예약<br>계수기 전체 한도 500은 그대로라 화면 요청은 배치가 쓰지 않은 몫을 먼저 씀<br>몫이 남지 않으면 그 실행의 Amplitude 단계를 끝내고 다음 5분 실행에서 이어 받음 |
| 호출 | 화면 요청의 백그라운드 갱신과 같은 직렬 호출과 시간 한도<br>배치는 따로 백그라운드 갱신을 띄우지 않고 그 실행 안에서 키마다 차례로 갱신<br>키 하나의 조회가 실패하면 그 키에 쿨다운을 걸고 다음 키로 넘어감<br>호출 한도 초과(429)면 프로젝트 한도라 그 실행의 Amplitude 단계를 끝냄 |
| AI 비용 | 슬롯을 잡은 실행마다 Amplitude 단계 뒤에 Langfuse AI 비용의 확정 값을 저장([4-1-23 AI 비용의 Langfuse 조회](#4-1-23-ai-비용의-langfuse-조회))<br>Amplitude 작업이 없거나 배치 몫이 소진되거나 Amplitude가 429여도 실행<br>Amplitude 예산 몫과 따로 Langfuse 호출 제한을 따름 |

<br>

**6. 엔드포인트별 비용**

조회마다 조건 수 × 유형 비용을 하루 비용으로 적었다. 일별 지표의 평소 갱신 비용은 오늘과 어제 이틀치이며 오늘만 만료된 10분 갱신은 하루치다. 첫 조회는 비어 있는 날짜 전부를 받아야 하므로 5분마다 예산 안의 날짜만 받고 나머지는 준비 중 날짜로 응답한 뒤 이어 받는다. 한 번 확정한 날짜는 다시 비용이 들지 않는다. 범위 지표는 `to`가 오늘이나 어제인 범위를 10분마다 범위 전체 비용으로 다시 받고 `to`가 확정일인 범위는 한 번만 받는다. 캠페인 퍼널의 확정 범위가 진행 중 상한보다 길면 조회 하나가 예산 대부분을 쓰므로 조회마다 다른 5분에 받고, 다 받기 전까지 그 엔드포인트는 사용 불가로 응답한다. 새벽 배치와 백필이 기본 지표 키를 미리 채우므로 평소 화면 요청은 대부분 오늘 값만 받는다. 새벽 배치의 하루 비용은 기본 지표 키의 하루치 합 420(분석 지표 12, 사용자 활동 10, 세션 72, 세션 길이 분포 36, 앱 신규 활성 사용자 어제와 그저께 2 × 4, 기능 사용 전체와 웹과 앱 3 × 15, 진행 중 캠페인 하나의 추이 16과 광고 소재 50, 앱 유입 28, 신규 가입자 플랫폼 3, 턴 도달률 플랫폼 24, 모델 둘일 때 채팅 옵션 플랫폼 16, 푸시 열람 웹과 앱 100)에 방문자의 확정 전 리텐션 코호트 최대 33 × 24 = 792를 더한 1,212라 5분당 300씩 다섯 번 안에 끝난다. 앱 측정 시작일이 비어 있으면 푸시 열람이 50이라 1,162다. 여러 엔드포인트를 같은 5분에 갱신하면 합이 500을 넘을 수 있고 예산이 부족한 엔드포인트는 저장 값과 준비 중 날짜로 응답한다. 관리자 페이지는 준비 중 날짜가 있는 카드를 쿨다운 뒤 다시 요청한다.

| 엔드포인트 | 종류 | 조회별 하루 비용 | 하루 비용 | 평소 갱신 비용 | 기본 기간과 첫 조회 비용 | 상한과 첫 조회 |
|---|---|---|---|---|---|---|
| 분석 지표 | 일별 | `_active` 전체, 웹, 앱 3 × (2 × 1) = 6<br>`_new` 전체, 웹, 앱 3 × (2 × 1) = 6<br>조건 수 2는 코호트 세그먼트 때문이며 코호트 ID가 비면 1이라 하루 6<br>범위가 오늘을 포함하지 않으면 오늘 `_active` 세 조회 1 × 6 = 6을 더함 | 12 | 2 × 12 = 24 | 30일<br>30 × 12 = 360 | 366일<br>366 × 12 = 4,392<br>5분마다 41일씩 |
| 캠페인 추이 | 일별 | `_active` 1 × 1 = 1<br>`_new` 전체와 광고 2 × (1 × 1) = 2<br>`_new` 소스 넷 4 × (1 × 1) = 4<br>`_new` 기기 유형 셋 3 × (1 × 1) = 3<br>가입 커스텀 이벤트 전체와 광고 2 × (1 × 1) = 2<br>Android 가입 커스텀 이벤트 1 × 1 = 1<br>이용 횟수 이벤트 셋 3 × (1 × 1) = 3 | 16 | 2 × 16 = 32 | 30일<br>30 × 16 = 480 | 366일<br>366 × 16 = 5,856<br>5분마다 31일씩 |
| 캠페인 간편 제작 퍼널 | 범위 | 6단계 퍼널 전체와 광고 2 × (1 × 6 × 2) = 24 | 24 | 일수 × 24 | 7일<br>7 × 24 = 168 | 20일<br>20 × 24 = 480<br>`to`가 확정일이면 41일<br>조회 하나 41 × 12 = 492, 두 조회를 다른 5분에 받음 |
| 캠페인 첫 방문 활성화 퍼널 | 범위 | 4단계 퍼널 전체와 광고 2 × (1 × 4 × 2) = 16 | 16 | 일수 × 16 | 7일<br>7 × 16 = 112 | 31일<br>31 × 16 = 496<br>`to`가 확정일이면 62일<br>조회 하나 62 × 8 = 496, 두 조회를 다른 5분에 받음 |
| 캠페인 상세 진입 퍼널 | 범위 | 7단계 퍼널 1 × 7 × 2 = 14 | 14 | 일수 × 14 | 7일<br>7 × 14 = 98 | 31일<br>31 × 14 = 434<br>`to`가 확정일이면 35일<br>35 × 14 = 490 |
| 캠페인 누적 도달 | 범위 | 채팅 메시지 전송과 5턴 이상 전송의 전체와 광고 4 × (1 × 1) = 4 | 4 | 일수 × 4 | 7일<br>7 × 4 = 28 | 31일<br>31 × 4 = 124<br>`to`가 확정일이면 62일<br>62 × 4 = 248 |
| 캠페인 광고 소재 | 일별 | 가입 커스텀 이벤트와 5턴 이상 전송의 소재 묶음 2 × ((1 + 4) × (1 + 4)) = 50 | 50 | 2 × 50 = 100 | 30일<br>30 × 50 = 1,500 | 366일<br>366 × 50 = 18,300<br>5분마다 10일씩 |
| 캠페인 유입 소스 | 범위 | `_new` 소스 묶음 (1 + 4) × (1 + 4) = 25<br>페이지 조회 게시글 묶음 (1 + 4) × (1 + 4) = 25 | 50 | 일수 × 50 | 7일<br>7 × 50 = 350 | 10일<br>10 × 50 = 500 |
| 앱 유입 | 일별 | 배너 노출과 클릭, 배너 경유 앱 신규 사용자 3 × (1 × 1) = 3<br>`_new` 설치 경로 묶음 (1 + 4) × (1 + 4) = 25 | 28 | 2 × 28 = 56 | 30일<br>30 × 28 = 840 | 366일<br>366 × 28 = 10,248<br>5분마다 17일씩 |
| 푸시 열람 | 일별 | 웹 푸시, 웹 알림함, 앱 푸시, 앱 알림함의 `utm_campaign` 묶음 4 × ((1 + 4) × (1 + 4)) = 100<br>플랫폼마다 측정 시작일 전 날짜는 조회하지 않아 앱 측정 시작일 전 날짜는 웹 둘의 50 | 100 | 2 × 100 = 200 | 7일<br>7 × 100 = 700<br>5분마다 5일씩 | 366일<br>366 × 100 = 36,600<br>5분마다 5일씩 |
| 캠페인 열람 | 일별 | 푸시 열람과 같은 조회 정의라 같은 저장 값을 씀<br>측정한 플랫폼의 조회만 보내고 측정함이 아니면 조회하지 않음 | 100 | 오늘이 집계 범위 안이면 오늘 하루치 100<br>관리자 웹 알림 열람 하위 구분과 같은 키라 한 번 받으면 함께 씀 | 마지막 회차 선점일부터 오늘까지<br>새벽 배치와 초기 백필이 받은 날짜는 비용 없음 | 366일<br>366 × 100 = 36,600<br>5분마다 5일씩 |
| 사용자 활동 | 일별과 MAU 범위 | `_active` 전체, 웹, 앱, 플랫폼 없음 4 × (1 × 1) = 4<br>`_new` 같은 넷 4 × (1 × 1) = 4<br>채팅 메시지 평균 웹과 앱 2 × (1 × 1) = 2<br>MAU 세분화 `_active` 전체 1 × 30 × (1 × 1) = 30, `to`마다 한 번 | 10 | 2 × 10 + 30 = 50 | 30일<br>30 × 10 + 30 = 330 | 366일<br>366 × 10 + 30 = 3,690<br>5분마다 47일에서 50일씩 |
| 사용자 리텐션 | 코호트 일별 | 방문자, 가입자, 채팅 시작자 모두 전체, Web, Android 3 × (1 × 8) = 24 | 24 | 확정 전 코호트(최근 33일 이내)를 하루 한 번<br>방문자는 새벽 배치가 최대 33 × 24 = 792<br>가입자와 채팅 시작자는 화면 요청 때만 | 7일<br>7 × 24 = 168 | 366일<br>366 × 24 = 8,784<br>5분마다 20일씩 |
| 사용자 세션 | 일별 | 평균 세션 길이와 사용자당 세션 수의 전체, 웹, 앱 6 × (3 × 4) = 72<br>`guest`와 `member`는 `user_id` 조건으로 조회마다 조건 수가 하나 늘어 6 × (4 × 4) = 96 | `all` 72<br>`guest`, `member` 96 | `all` 144<br>`guest`, `member` 192 | 14일<br>`all` 1,008<br>`guest`, `member` 1,344 | 366일<br>`all` 26,352, 5분마다 6일씩<br>`guest`, `member` 35,136, 5일씩 |
| 사용자 세션 길이 분포 | 일별 | 전체, 웹, 앱 3 × (3 × 4) = 36<br>`guest`와 `member`는 3 × (4 × 4) = 48<br>날짜마다 요청 하나라 요청 수는 날짜 수 × 3 | `all` 36<br>`guest`, `member` 48 | `all` 72<br>`guest`, `member` 96 | 14일<br>`all` 504<br>`guest`, `member` 672 | 366일<br>`all` 13,176, 5분마다 13일씩<br>`guest`, `member` 17,568, 10일씩 |
| 앱 신규 활성 사용자 | 일별 | 2단계 퍼널 1 × 2 × 2 = 4<br>날짜마다 요청 하나 | 4 | 어제와 그저께가 확정 전이면 3 × 4 = 12 | 30일<br>30 × 4 = 120 | 366일<br>366 × 4 = 1,464<br>5분마다 125일씩 |
| `web-first-visit` | 범위 | 6단계 퍼널 1 × 6 × 2 = 12 | 12 | 일수 × 12 | 7일<br>7 × 12 = 84 | 31일<br>31 × 12 = 372 |
| `creation-entry-chat` | 범위 | 6단계 퍼널 1 × 6 × 2 = 12 | 12 | 일수 × 12 | 7일<br>7 × 12 = 84 | 31일<br>31 × 12 = 372 |
| `android-first-visit` | 범위 | 2단계 퍼널 1 × 2 × 2 = 4 | 4 | 일수 × 4 | 7일<br>7 × 4 = 28 | 31일<br>31 × 4 = 124 |
| `first-visit-activation` | 범위 | 3단계 퍼널 1 × 3 × 2 = 6 | 6 | 일수 × 6 | 7일<br>7 × 6 = 42 | 31일<br>31 × 6 = 186 |
| `login-signup` | 범위 | 2단계 퍼널 1 × 2 × 2 = 4 | 4 | 일수 × 4 | 7일<br>7 × 4 = 28 | 31일<br>31 × 4 = 124 |
| `android-activation` | 범위 | 3단계 퍼널 1 × 3 × 2 = 6 | 6 | 일수 × 6 | 7일<br>7 × 6 = 42 | 31일<br>31 × 6 = 186 |
| `web-to-android` | 범위 | 2단계 퍼널 1 × 2 × 2 = 4 | 4 | 일수 × 4 | 7일<br>7 × 4 = 28 | 31일<br>31 × 4 = 124 |
| `story-creation` | 범위 | 4단계 퍼널 1 × 4 × 2 = 8 | 8 | 일수 × 8 | 7일<br>7 × 8 = 56 | 31일<br>31 × 8 = 248 |
| `story-detail-chat` | 범위 | 7단계 퍼널 1 × 7 × 2 = 14 | 14 | 일수 × 14 | 7일<br>7 × 14 = 98 | 31일<br>31 × 14 = 434 |
| `guest-limit-login` | 범위 | 3단계 퍼널 1 × 3 × 2 = 6 | 6 | 일수 × 6 | 7일<br>7 × 6 = 42 | 31일<br>31 × 6 = 186 |
| 기능 사용과 안정성 | 일별 | 조건 묶음 하나에 전송 합계와 입력 방식 셋 4 × (1 × 1) = 4<br>스트림 오류 합계 1 × 1 = 1<br>오류와 이프 신호 사용자 수 6 × (1 × 1) = 6<br>활동량 합계 셋과 핵심 활동 사용자 수 4 × (1 × 1) = 4<br>`web`, `android`, `all` 모두 묶음 하나<br>`user_id` 필터는 이벤트 필터라 비용이 같음<br>간편 제작 실패율은 서버 DB라 비용 없음 | 15 | 2 × 15 = 30 | 30일<br>30 × 15 = 450 | 366일<br>366 × 15 = 5,490<br>5분마다 33일씩 |
| 신규 가입자 플랫폼 | 일별 | 가입 커스텀 이벤트의 전체, 웹, 앱 3 × (1 × 1) = 3<br>가입 전환율의 분모 `_new` 전체, 웹, 앱 3 × (1 × 1) = 3은 사용자 활동과 같은 저장 값이라 사용자 활동이 받지 않은 날짜에만 듦 | 3에서 6 | 2 × 6 = 12 | 30일<br>30 × 6 = 180 | 366일<br>366 × 6 = 2,196<br>5분마다 83일씩 |
| 턴 도달률 플랫폼 | 일별 | 성공 이벤트 기준 턴 12개의 웹, 앱 24 × (1 × 1) = 24<br>`segment`마다 따로 | 24 | 2 × 24 = 48 | 30일<br>30 × 24 = 720 | 366일<br>366 × 24 = 8,784<br>5분마다 20일씩 |
| 채팅 옵션 플랫폼 | 일별 | 채팅 시작 사용자 필터 없음과 `persona_type` 셋의 전체, 웹, 앱 12 × (1 × 1) = 12<br>성공 이벤트 모델 코드 n개의 웹, 앱 2n × (1 × 1) = 2n<br>`segment`마다 따로 | 12 + 2n<br>모델 둘이면 16 | 2 × 16 = 32 | 30일<br>30 × 16 = 480 | 366일<br>366 × 16 = 5,856<br>5분마다 31일씩 |

<br>

### 4-1-21 인프라 지표

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A{"`**범위의 60초 캐시가
있는가**`"} -->|예| E["`**응답**`"]
    A -->|아니오| F{"`**쿨다운 중이거나
다른 요청이 갱신 중인가**`"}
    F -->|예| G{"`**만료된 캐시가
있는가**`"}
    G -->|예| E
    G -->|아니오| X["`**사용 불가로 응답**`"]
    F -->|아니오| C["`**세 출처를 나란히 호출**
Prometheus, Redis
설정에 따라 CloudWatch
합쳐 5초`"]
    C -->|하나 이상 성공| D["`**변환과 조립**
실패한 출처의 묶음은 비움
캐시 갱신`"]
    D --> E
    C -->|모두 실패| H["`**쿨다운 60초 시작**`"]
    H --> G
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,D,E,F,G,H,X comp
    class C task
```

**1. 출처와 묶음**

| 출처 | 묶음 | 설정이 비면 |
|---|---|---|
| 관측 서버 Prometheus | `requests`, `hostSystem`, `opensearch`<br>`host-source=prometheus`(운영)이면 `host`(운영 호스트), `rds`(운영 DB)도 | 조회 주소가 비면 이 출처의 묶음 모두 `null`이고 부르지 않음 |
| CloudWatch | `host-source=cloudwatch`(코드 기본값)일 때 `host`, `rds` | 오토스케일링 그룹이 비면 `host`만, RDS 인스턴스가 비면 `rds`만 `null`<br>둘 다 비면 CloudWatch를 부르지 않음<br>운영은 AWS를 지워 쓰지 않음 |
| Redis | `redis` | 설정 없음<br>서버가 쓰는 Redis에 항상 물음 |

- 설정값은 [6-3 환경 변수와 시크릿](6-DEPLOYMENT.md#6-3-환경-변수와-시크릿)이 정한다. `host`, `rds`의 출처는 `MANYAK_ADMIN_INFRA_HOST_SOURCE`가 고른다. 응답 필드 이름(`host`, `rds`)은 출처와 관계없이 같다.
- 출처를 나란히 부르고 전체 시간 한도는 5초다.
- 출처 하나가 실패하면 그 출처의 묶음을 모두 `null`로 두고 묶음 키를 `unavailable`에 넣는다. 설정이 비어 `null`인 묶음은 `unavailable`에 넣지 않는다.
- 부른 출처가 모두 실패하면 응답을 만들지 않는다. 만료된 것이라도 그 범위의 캐시가 있으면 캐시로 응답하고 없으면 사용 불가다.

<br>

**2. CloudWatch(`host-source=cloudwatch`일 때만, 운영 미사용)**

| 항목 | 규칙 |
|---|---|
| 인증 | 서버의 AWS 역할 자격 증명을 AWS SDK 기본 자격 증명 체인으로 씀<br>액세스 키를 설정값으로 두지 않음 |
| 지표 조회 | `GetMetricData` 한 번에 지표마다 `MetricStat` 질의 하나<br>지표, 통계, 단위는 계약의 표<br>운영 호스트의 CPU는 `Average`와 `Maximum` 두 통계를 따로 질의<br>운영 질의 수는 운영 호스트 4, RDS 5로 9개<br>응답에 `NextToken`이 있으면 이어 받음 |
| 결과 확인 | 이어 받은 뒤 질의마다 `StatusCode`가 `Complete`이고 `Messages`에 오류가 없는지 확인<br>`Complete`가 아니거나(`PartialData`, `InternalError`, `Forbidden`) 오류가 있으면 CloudWatch 출처의 실패이며 0으로 채우지 않음 |
| 차원 | 운영 호스트는 `AutoScalingGroupName`<br>인스턴스가 교체되어도 같은 계열로 이어짐<br>RDS는 `DBInstanceIdentifier` |
| 변환 | 지연 시간은 초를 밀리초로 |
| 빈 구간 | 받은 구간만 담고 채우지 않음 |
| 비용 | `GetMetricData`는 요청한 지표 1,000개당 0.01달러<br>응답 하나가 9개라 캐시를 거치지 않은 요청 1,000번에 약 0.09달러 |

<br>

**3. 관측 서버 Prometheus**

| 항목 | 규칙 |
|---|---|
| 경로 | 조회 주소의 `/api/v1/query_range`와 `/api/v1/query`<br>Prometheus 읽기 계정의 기본 인증을 보냄<br>운영 조회 주소는 운영 호스트의 tailnet 출구 `http://obs-home`이며 관측 서버 입구가 이 두 경로만 Prometheus로 넘김<br>Access 서비스 토큰 설정이 있으면 헤더로도 보내지만 운영은 비움 |
| 읽는 계열 | 관측 서버의 기록 규칙이 만든 계열만 읽음<br>원 지표의 이름과 라벨이 바뀌면 기록 규칙에서 맞추고 서버 질의는 그대로 둠 |
| 질의 범위 | 간격(`step`)은 `periodSeconds`<br>점 하나는 그 시각 직전 `periodSeconds` 동안의 값이라 점의 시각에서 `periodSeconds`를 빼 구간 시작으로 바꿈 |
| 요청 수, 5xx 수 | 1분마다 기록된 초당 요청률을 구간 동안 더하고 60을 곱해 건수로 바꾼 뒤 정수로 반올림 |
| 응답 시간 p95 | 버킷별 요청률 계열을 구간 동안 더한 뒤 95번째 백분위<br>구간에 요청이 없어 값이 `NaN`이면 그 점을 뺌 |
| 메모리와 디스크 여유 | 구간 안 최솟값 |
| JVM 메모리 압박 | 구간 안 최댓값 |
| 전체 크기와 클러스터 상태 | 조회 시각의 마지막 값 |
| 빈 구간 | 계열이 없는 구간은 점이 없으며 0으로 채우지 않음<br>계열이 아예 없으면 빈 점 목록이고 실패가 아님 |
| 시간 한도 | 연결 1초, 질의 하나 3초<br>연결은 재사용 |
| 실패 | 질의 하나라도 HTTP 오류, 응답의 `status`가 `success`가 아님, 시간 초과면 Prometheus 출처의 실패 |
| 보관 | Prometheus가 90일 보관<br>기록 규칙은 만든 시각부터 쌓이므로 그 전 구간은 점이 없음 |

기록 규칙 계열은 다음과 같다. 규칙 정의는 `manyak-terraform`의 관측 서버 Prometheus 규칙 디렉터리에 둔다.

| 계열 | 뜻 | 원천 |
|---|---|---|
| `manyak_server:http_requests:rate3m` | 운영 서버의 초당 요청률 | 서버가 보내는 HTTP 요청 지표<br>없는 경로로 온 요청 포함, `/actuator/**` 제외 |
| `manyak_server:http_5xx:rate3m` | 운영 서버가 돌려준 5xx의 초당 요청률<br>5xx가 없으면 0 | 같음 |
| `manyak_server:http_latency_bucket_nostream:rate3m` | 응답 시간 버킷(`le`)별 초당 요청률<br>경로가 `/stream`으로 끝나는 SSE 요청 제외 | 같음 |
| `manyak_prod_host:cpu_usage_percent` | 운영 호스트 CPU 사용률(%)<br>`host.cpu`는 구간 평균, `host.cpuMax`는 구간 최댓값 | 운영 호스트의 노드 지표 |
| `manyak_prod_host:status_check_failed` | 0 정상, 1 실패. 호스트 지표가 5분 넘게 없으면 1<br>`host.statusCheckFailed`는 구간 최댓값 | 같음 |
| `manyak_prod_db:cpu_percent` | 운영 DB(postgres 컨테이너) CPU(%), 호스트 전체 코어 대비<br>`rds.cpu`는 구간 평균 | 운영 호스트의 컨테이너 지표 |
| `manyak_prod_db:free_storage_bytes` | 데이터 볼륨 여유<br>`rds.freeStorageBytes`는 구간 최솟값 | 운영 호스트의 노드 지표 |
| `manyak_prod_db:connections` | DB 연결 수(모든 데이터베이스 합)<br>`rds.connections`는 구간 최댓값 | 운영 호스트의 Postgres 지표 |
| `manyak_prod_db:read_latency_seconds`, `manyak_prod_db:write_latency_seconds` | 데이터 볼륨의 읽기, 쓰기 I/O 한 번 평균 시간(초)<br>서버가 밀리초로 바꾸고 `NaN` 점은 뺌 | 운영 호스트의 노드 지표 |
| `manyak_prod_host:memory_available_bytes` | 운영 호스트의 사용 가능 메모리 | 운영 호스트의 지표 수집 컨테이너가 보내는 호스트 지표 |
| `manyak_prod_host:memory_total_bytes` | 운영 호스트의 전체 메모리 | 같음 |
| `manyak_prod_host:disk_available_bytes` | 마운트 경로(`mountpoint`)별 디스크 여유<br>`/`와 `/data` | 같음 |
| `manyak_prod_host:disk_total_bytes` | 마운트 경로별 디스크 크기 | 같음 |
| `manyak_opensearch:disk_available_bytes` | 관측 서버 OpenSearch 데이터 디스크의 여유 | 관측 서버 수집기가 OpenSearch에서 읽은 노드 지표 |
| `manyak_opensearch:disk_total_bytes` | 그 디스크의 크기 | 같음 |
| `manyak_opensearch:jvm_memory_pressure_percent` | JVM old 영역 사용률(%) | 같음 |
| `manyak_opensearch:cluster_status` | 클러스터 상태<br>0 green, 1 yellow, 2 red | 같음 |

- SSE 채팅 스트림은 응답이 수십 초라 넣으면 p95가 가장 큰 버킷에 붙는다. 그래서 응답 시간에서만 뺀다.
- 프록시가 서버 대신 돌려준 502와 504는 서버 지표에 없어 5xx 수에 들어가지 않는다.
- OpenSearch 데이터 디스크는 같은 서버의 다른 컨테이너와 같이 쓴다. 여유는 OpenSearch만의 몫이 아니다.

<br>

**4. Redis**

| 항목 | 규칙 |
|---|---|
| 조회 | 서버가 쓰는 Redis 연결로 `INFO`와 `DBSIZE` |
| 값 | 조회 시각의 현재 값이며 기간과 무관 |
| 시간 한도 | 1초 |

<br>

**5. 공통**

| 항목 | 규칙 |
|---|---|
| 집계 간격 | 기간 2일 이하 300초, 7일 이하 900초, 그보다 길면 3600초<br>조회 시작이 63일보다 오래되면 3600초<br>63일 규칙은 CloudWatch 보관 기준(5분 단위 63일)에서 왔고 Prometheus는 90일 보관 |
| 시각 | 조회 시작은 `from`의 KST 자정, 끝은 `to` 다음 날 KST 자정과 현재 시각 중 이른 쪽<br>점의 시각은 구간 시작 시각 |
| 캐시 | `from`과 `to`를 키로 응답 전체를 60초 프로세스 메모리에 보관<br>일부 묶음이 빈 응답도 보관하며 다음 갱신에서 실패한 출처를 다시 부름<br>프로세스마다 따로이고 키는 최근 100개 |
| 갱신과 실패 | 같은 키의 만료 뒤 첫 요청 하나만 호출, 나머지는 만료된 캐시 또는 사용 불가<br>부른 출처가 모두 실패하면 그 키에 60초 쿨다운 |
| 집계와의 분리 | 다른 대시보드 응답과 별도 엔드포인트라 출처 장애가 DB 지표와 DB 테이블 크기에 영향을 주지 않음 |

<br>

### 4-1-22 DB 테이블 크기

| 항목 | 규칙 |
|---|---|
| 대상 | `pg_class`의 일반 테이블(`relkind = 'r'`) 가운데 스키마가 `pg_catalog`, `information_schema`, `pg_toast`가 아닌 것 |
| 크기 | 전체는 `pg_total_relation_size`, 본 테이블은 `pg_relation_size`, 인덱스는 `pg_indexes_size`<br>데이터베이스는 `pg_database_size(current_database())` |
| 행 수 | `pg_stat_user_tables.n_live_tup`의 추정치<br>`COUNT(*)`를 하지 않음 |
| 정렬과 개수 | 전체 크기 내림차순으로 `limit`개<br>`tableCount`는 대상 전체 수 |
| 연결 | 서버의 기본 데이터 소스와 읽기 전용 트랜잭션 |
| 캐시 | `limit`를 키로 5분 프로세스 메모리, 태스크마다 따로 |
| 실패 | DB 오류는 공통 처리이고 캐시로 대신 응답하지 않음 |

<br>

### 4-1-23 AI 비용의 Langfuse 조회

| 항목 | 규칙 |
|---|---|
| 호출 대상 | Langfuse Metrics API v2 `GET /api/public/v2/metrics`<br>v1 `GET /api/public/metrics`는 Langfuse Cloud에서 2026-11-16에 지원이 끝나 쓰지 않음<br>질의 JSON 전체를 직렬화해 `query` 쿼리에 URL 인코딩으로 넣음<br>설정한 Langfuse 주소, 공개 키와 비밀 키의 기본 인증 |
| 질의 | 관측(`observations`) 보기에서 비용 합(`totalCost`)과 토큰 합(`totalTokens`)을 추적 이름(`traceName`)과 모델 이름(`providedModelName`)으로 묶고 시간 단위는 1시간<br>v2는 관측 행에 추적 이름이 있어 전날 시작한 추적의 다음 날 관측도 그 관측의 시각으로 집계됨<br>환경 조건은 설정한 Langfuse 환경 이름<br>관측 이름(`name`)이 `이미지 생성:자식`(채팅 실시간 이미지)인 관측은 뺌<br>관측의 성공과 실패는 거르지 않음<br>행 제한은 최대값 1,000으로 요청<br>필드 이름과 행 제한 매개변수는 구현 때 Langfuse v2 문서로 확인 |
| 범위와 날짜 | 논리 범위는 KST 시작일 00:00 이상, 종료일 다음 날 00:00 미만<br>API의 `toTimestamp`는 끝을 포함하므로 다음 날 KST 00:00에서 1밀리초를 뺀 시각을 보냄<br>응답의 1시간 구간 시작 시각이 논리 범위 밖인 행은 버림<br>1시간 단위 값을 그 구간 시작 시각의 KST 날짜로 더함 |
| 기능 매핑 | 추적 이름을 아래 표로 기능에 대응<br>표에 없는 이름은 기능 없이 `unmapped`로 응답하고 합계에 넣음 |
| 원화 변환 | USD 비용 × 설정한 환율 |
| 저장 | `admin_analytics_daily_values`에 지표 이름 `langfuse_ai_cost`로 KST 날짜마다 한 행<br>`value`는 `traceName`, `model`, `costUsd`, `totalTokens` 객체의 배열이고 USD로 저장해 응답 때 원화로 바꿈<br>조회가 정상으로 끝났는데 데이터가 없는 날짜는 빈 배열로 저장해 아직 받지 않은 날짜(행 없음)와 구별<br>`params_hash`는 Langfuse 주소, 공개 키, 환경 이름, 질의 정의(측정값, 묶음, 제외 관측 이름, 시간 단위)를 정해진 순서로 직렬화한 SHA-256<br>`params` 원문에는 공개 키 대신 주소, 환경 이름, 질의 정의만 넣음<br>upsert와 확정 규칙은 Amplitude 값과 같음 |
| 보관 기간 | Langfuse가 원본을 보관 일수(설정값, 기본 30)만 두고 그보다 오래된 구간을 조회하면 시작 시각이 보관 시작점으로 당겨져 일부만 오거나 400이 남<br>보관 시작일은 KST 오늘에서 (보관 일수 − 2)일 전이며 기본값이면 오늘을 포함한 29일<br>이론상 (보관 일수 − 1)일 전까지 남지만 삭제 시각을 알 수 없어 하루를 비움<br>보관 시작일 전 날짜는 Langfuse에 묻지 않음<br>그 날짜에 저장 값이 있으면 확정 여부와 무관하게 쓰고 없으면 보관 기간 밖 날짜로 응답 |
| 유효 판정 | 확정일(KST 오늘 − 2일 이하)은 그 날짜가 끝난 뒤 한 번 받으면 고정<br>어제는 1시간, 오늘은 10분 |
| 받을 날짜 | 범위와 보관 기간이 겹치는 날짜 가운데 유효한 값이 없는 날짜만 최근 날짜부터 연속 구간으로 묶음<br>범위가 보관 시작일에 걸치면 보관 시작일 이후만 조회<br>한 번의 호출 구간은 기본 3일(72시간)<br>응답 행 수가 행 제한 1,000과 같으면 잘렸을 수 있어 저장하지 않고 구간을 반으로 나눠 다시 받음(최소 1시간)<br>1시간 구간 하나가 1,000행이면 형식 오류로 처리<br>화면 요청 하나에서 Langfuse 호출은 최대 6번이고 남은 날짜는 `pendingDates` |
| 호출 간격 | 태스크 안에서 화면 요청과 배치가 같은 직렬화를 써 한 번에 하나만 보내고 호출 사이 1초 이상 |
| 호출 제한 | 429면 `Retry-After`가 있으면 그 시간, 없으면 60초 동안 호출하지 않음<br>대기 상태는 태스크 안에서 화면 요청과 배치가 공유<br>그동안 화면 요청은 저장 값으로 응답하고 받지 못한 날짜는 `pendingDates` |
| 실패 | 연결 실패, 5xx, 400, 시간 초과 10초, 응답 형식 오류는 60초 쿨다운<br>쿨다운 상태는 태스크 안에서 화면 요청과 배치가 공유<br>범위에 저장 값(보관 기간 밖 날짜의 저장 값 포함)이 하나도 없으면 503<br>하나라도 있으면 저장된 날짜만 채우고 보관 기간 안의 나머지는 `pendingDates`, 밖의 나머지는 `expiredDates` |
| 보관 기간 밖만 | 범위의 모든 날짜가 보관 시작일 전이면 호출하지 않으므로 설정 없음, 쿨다운, 호출 제한과 무관하게 정상 응답<br>저장 값이 없는 날짜는 `expiredDates` |
| 배치 저장 | 분석 값 배치([4-1-20 Amplitude 조회 공통](#4-1-20-amplitude-조회-공통))의 실행마다 Amplitude 단계 뒤에 보관 시작일부터 KST 오늘 − 2일까지의 확정일 가운데 확정 값이 없는 날짜를 최근 날짜부터 받아 확정 저장<br>Amplitude 작업 유무, 배치 몫 소진, Amplitude 429, Amplitude 자격 증명과 무관하게 실행<br>평소에는 자정이 지나 새로 확정일이 된 하루, 배포 직후에는 보관 기간 안의 확정일 전부(기본 27일)<br>화면 요청과 같은 3일 구간과 행 제한 분할<br>배치 실행 하나에서 호출은 최대 6번이고 화면 요청의 6번과 따로 셈<br>직렬화, 호출 간격, 429 대기, 실패 쿨다운은 화면 요청과 공유하며 대기나 쿨다운 중이면 그 실행의 AI 비용 단계를 건너뜀<br>남은 날짜는 다음 실행에서 이어 받음<br>Amplitude 비용 예산과 무관 |
| 설정 없음 | 주소, 공개 키, 비밀 키, 환경 이름 가운데 하나라도 비면 호출 없이 503<br>보관 기간 밖만인 범위는 예외 |
| 실시간 이미지 | AI 호출 기록의 `chat_image` 성공 수 × 장당 원가<br>Langfuse 값을 쓰지 않음 |

| Langfuse 추적 이름 | 기능 |
|---|---|
| `채팅 턴` | `chat_response` |
| `채팅 선택지` | `choice_generation` |
| `스토리라인 생성` | `storyline_generation` |
| `스토리 컴파일` | `story_completion` |
| `대화 요약` | `chat_compact` |

- 추적 이름은 AI 명세의 기록 이름이다. 서버 구현 때 운영 Langfuse에서 실제 이름을 확인하고 다르면 이 표와 설정을 함께 고친다. ([CHAT AI 7-3 관측](../../CHAT/AI/7-3-OBSERVABILITY.md), [STORY AI 7-3 관측](../../STORY/AI/7-3-OBSERVABILITY.md))
- 매핑 표는 설정 파일 값이다. 추적 이름을 바꾸면 그 이름의 비용은 매핑을 고칠 때까지 `unmapped`로 보인다.

<br>

### 4-1-24 푸시 열람

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**기간 쿼리 검증**
KST 날짜 범위 확정`"] --> B["`**도달 집계 조회**
NOTIFICATION, 캠페인과 종류`"]
    B --> C["`**열람 값 읽기와 갱신**
웹과 앱 조회마다
그 측정 시작일 이후 날짜만`"]
    C --> D["`**캠페인 값으로 대응**
캠페인 공개 식별자, 종류 코드`"]
    D --> E["`**측정 상태 판정**
플랫폼별 측정
날짜 합과 열람률`"]
    E --> F["`**응답**`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,D,E,F comp
    class B,C task
```

주소, 인증, 조건을 넣는 방식, 비용 예산, 값 저장과 갱신, 부분 응답, 실패 처리는 Amplitude 조회 공통 규칙을 따른다. 열람 정의는 제품 제약에 있다. ([4-1-20 Amplitude 조회 공통](#4-1-20-amplitude-조회-공통), [2-4 제품 제약](2-REQUIREMENTS.md#2-4-제품-제약))

**1. 조회**

| 항목 | 규칙 |
|---|---|
| 도달 집계 | 서버 DB의 발송 결과와 캠페인에서 읽음([NOTIFICATION 4-2-24 다른 도메인과의 경계](../../NOTIFICATION/BACKEND/4-2-CONTRACT.md#4-2-24-다른-도메인과의-경계))<br>캠페인은 마지막 회차의 선점 시각이 범위 안인 관리자 캠페인마다 도달 회원 수와 딥링크 포함 여부<br>활동 알림은 종류와 KST 날짜마다 중복 없이 센 도달 회원 수 |
| 채팅 전환 집계 | 도달 집계와 같은 발송 결과의 도달 회원마다 처리가 끝난 시각을 읽고(NOTIFICATION의 도달 회원 도달 시각 연산) 그 시각 뒤 24시간 안과 앞 24시간 안에 그 회원이 소유한 채팅의 사용자 메시지가 있는지 서버 DB에서 판정<br>캠페인은 범위의 캠페인 공개 식별자 목록으로 도달 회원 도달 시각을 한 번에 읽어 전환을 묶어 판정한 뒤 캠페인별로 나눔(마지막 회차의 도달 회원 전체), 활동 알림은 종류와 KST 날짜마다 판정해 더함<br>분석 도구 조회와 무관하게 늘 계산하고 캐시하지 않음 |
| 호출 대상 | 이벤트 세분화 조회 `GET /api/2/events/segmentation` |
| 조회 | 웹 푸시, 웹 알림함, 앱 푸시, 앱 알림함 4회<br>웹은 페이지 조회 이벤트 `[Amplitude] Page Viewed`, 앱은 알림 열기 이벤트 `client_notification_opened`<br>푸시는 이벤트 속성 `utm_source`가 `push`, 알림함은 `inbox`인 이벤트 필터<br>모두 이벤트 묶음 `utm_campaign` 하나로 고유 사용자, `i=1`, 묶음 값 상한 `limit=1000` |
| 조회 날짜 | 웹 조회는 범위 가운데 웹 측정 시작일 이후 날짜만, 앱 조회는 앱 측정 시작일 이후 날짜만<br>측정 시작일이 비어 있는 플랫폼의 조회는 보내지 않음<br>그 플랫폼의 측정 시작 전 날짜는 그 조회의 준비 중 날짜에 넣지 않음 |
| 측정 구간 없음 | 두 측정 시작일이 모두 비었거나 범위 전체가 설정된 측정 시작일보다 앞서면 조회하지 않음<br>정상 응답이며 준비 중 날짜는 빈 배열, 받은 시각은 `null` |
| 공통 조건 | 국가, 플랫폼, 팀 계정 코호트 조건을 넣지 않음<br>분모인 도달 회원 수가 국가와 무관한 회원 전체이고 팀 계정을 제외하지 않기 때문<br>알림 열기 이벤트는 앱만 보내 플랫폼 조건 없이 앱 값임 |
| 종류 | 일별 지표<br>조회 정의와 날짜로 저장하고 값은 `utm_campaign` 값과 고유 사용자 수의 배열 |
| 대응 | 묶음 값이 캠페인 공개 식별자면 그 캠페인<br>`story_completed`, `story_moderation_completed`, `attendance_reminder`, `credit_expiry_reminder`면 그 종류<br>그 밖의 값은 버림 |
| 기본값 | 쿼리가 없으면 오늘을 포함한 최근 7일 |

<br>

**2. 측정 상태와 계산**

| 대상 | 측정 상태 | 계산 |
|---|---|---|
| 캠페인 | 측정한 플랫폼은 측정 시작일이 설정돼 있고 마지막 회차 선점 시각의 KST 날짜가 그 날 이후인 플랫폼<br>측정한 플랫폼이 없으면 측정 시작 전<br>있으면 딥링크 포함 여부로 판정<br>참이면 측정함, 거짓이면 측정 불가, `null`이면 발송 기록 없음 | 측정함이면 측정한 플랫폼마다 푸시 열람 수와 알림함 열람 수는 그 플랫폼 조회의 범위 안 날짜별 고유 사용자 수의 합<br>측정하지 않은 플랫폼의 값은 `null`<br>합계는 측정한 플랫폼 값의 합<br>열람률은 푸시 열람 합계를 도달 회원 수로 나눈 값<br>측정함이 아니면 열람 값과 열람률이 모두 `null` |
| 활동 알림 | 집계 구간은 범위 가운데 설정된 측정 시작일 중 가장 이른 날 이후 날짜<br>집계 구간이 없으면 측정 시작 전, 있으면 측정함<br>측정한 플랫폼은 측정 시작일이 설정돼 있고 집계 구간 첫날이 그 날 이후인 플랫폼 | 측정함이면 도달 회원 수, 열람 값, 열람률을 모두 집계 구간으로 셈<br>측정하지 않은 플랫폼과 합계는 캠페인과 같음<br>측정 시작 전이면 도달 회원 수는 범위 전체이고 열람 값과 열람률이 `null` |

- 플랫폼은 대상의 시작부터 측정했을 때만 센다. 측정 시작일이 대상의 시작보다 늦은 플랫폼은 그 뒤 날짜에 값이 있어도 `null`이다. 그래서 합계와 열람률은 도달 회원 수와 같은 기간의 값이다.
- 준비 중 날짜가 있으면 열람 수는 준비된 날짜만 더하고 도달 회원 수는 그대로 둔다. 열람률은 일부 날짜의 열람 수를 전체 도달 회원 수로 나눈 값이 된다.
- 같은 회원이 같은 알림을 다른 날 다시 열거나 같은 날 웹과 앱에서 모두 열면 두 번 센다. 열람률이 1을 넘을 수 있다.
- 알림함 열람은 열람률을 계산하지 않는다.
- 채팅 전환 회원 수, 사전 채팅 회원 수, 채팅 전환율은 측정 상태와 무관하게 도달 회원 수가 0보다 크면 늘 값이 있다. 도달 회원 수가 0이면 세 값이 모두 `null`이다. 채팅 전환율은 채팅 전환 회원 수를 도달 회원 수로 나눈다.

<br>

### 4-1-25 캠페인 열람

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**캠페인 식별자 검증**`"] --> B["`**캠페인 도달 요약**
NOTIFICATION
캠페인 하나`"]
    B --> C{"`**캠페인이 있는가**`"}
    C -->|없음| X["`**없는 것으로 응답**`"]
    C -->|있음| D{"`**마지막 회차
선점 시각이 있는가**`"}
    D -->|없음| P["`**발송 기록 없음으로 응답**
분석 도구 조회 없음`"]
    D -->|있음| E["`**집계 범위 확정**
선점 KST 날짜부터 오늘까지
최대 366일`"]
    E --> F{"`**측정함인가**`"}
    F -->|아니오| R["`**응답**`"]
    F -->|예| G["`**열람 값 읽기와 갱신**
측정한 플랫폼의
조회만`"]
    G --> H["`**날짜 합과 열람률**`"]
    H --> R
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,C,D,E,F,H,P,R,X comp
    class B,G task
```

관리자 캠페인 하나의 열람을 그 캠페인의 마지막 발송 시작일부터 센다. 조회 구성, 대응, 측정 상태, 계산은 푸시 열람의 캠페인과 같고 범위만 집계 범위다. ([4-1-24 푸시 열람](#4-1-24-푸시-열람))

| 항목 | 규칙 |
|---|---|
| 캠페인 도달 요약 | NOTIFICATION의 캠페인 하나의 도달 요약 연산으로 선점 시각, 딥링크 포함 여부, 도달 회원 수를 읽음([NOTIFICATION 4-2-24 다른 도메인과의 경계](../../NOTIFICATION/BACKEND/4-2-CONTRACT.md#4-2-24-다른-도메인과의-경계)) |
| 집계 범위 | 마지막 회차 선점 시각의 KST 날짜부터 오늘과 그 날에서 365일 뒤 가운데 이른 날까지 |
| 저장 값 | 푸시 열람과 조회 정의가 같아 같은 키의 저장 값을 함께 씀<br>관리자 웹 알림 열람 하위 구분이나 새벽 배치와 초기 백필이 받은 날짜는 다시 조회하지 않음 |
| 조회 | 측정함이면 측정한 플랫폼의 조회만 보냄<br>측정함이 아니면 분석 도구를 조회하지 않고 받은 시각은 `null`, 준비 중 날짜는 빈 배열 |

- 회차를 다시 실행한 캠페인은 마지막 회차의 선점 날짜부터 센다. 앞 회차의 푸시를 그 전 날짜에 연 열람은 들지 않는다.

<br>

### 4-1-26 수익, 콘텐츠, 몰입, 검수 지표

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**현재 시각 고정**
기간 쿼리로 KST 날짜 범위 확정`"] --> B["`**기간 집계**
주문, 원장, 채팅, 제출본`"]
    B --> C["`**현재 상태 집계**
로트 잔여, 공개 스토리, 보류와 대기`"]
    C --> D["`**응답 조립**
빈 날짜 0 채움, 비율의 분모 0은 null`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,D comp
    class B,C task
```

지표 정의는 제품 제약에 있다. 날짜 범위와 직전 기간은 대시보드 차트와 같고 분석 도구를 쓰지 않으며 캐시하지 않는다. ([2-4 제품 제약](2-REQUIREMENTS.md#2-4-제품-제약), [4-1-7 대시보드 차트](#4-1-7-대시보드-차트))

| 항목 | 규칙 |
|---|---|
| 활성 회원 | `story_messages`에서 `role`이 사용자이고 `created_at`이 범위 안인 행을 `story_chats`로 이어 `user_id`가 있는 채팅의 소유 회원을 중복 없이 셈<br>날짜별 값은 메시지 `created_at`의 KST 날짜로 묶음<br>채팅 삭제 여부는 보지 않음 |
| 결제 | `credit_orders`에서 `completed_at`이 범위 안인 주문을 셈<br>첫 결제는 같은 `user_id`에 `completed_at`이 더 이른 주문도, `completed_at`이 같고 `id`가 더 작은 주문도 없는 주문<br>환불은 그 주문의 `status`가 `REFUNDED`<br>상품은 `product_id`, 금액은 `price_krw`, 지급 이프는 `credit_amount`<br>첫 결제까지 걸린 일수는 `users.created_at`과 첫 주문 `completed_at`의 KST 날짜 차이 |
| 이프 적립과 소모 | 대시보드 차트의 이프 적립과 소모 쿼리를 `reason`으로 묶어 셈 |
| 로트 잔여 | `credit_lots`에서 `remaining`이 0보다 크고 `expires_at`이 없거나 요청 시각보다 뒤인 행<br>회원은 `users.status`가 `DELETED`가 아닌 회원<br>구성은 `transaction_id`가 가리키는 원장의 `reason`이 `PURCHASE`인 로트, 그 밖의 `reason`인 로트, `transaction_id`가 없는 로트로 나눔<br>30일 안 만료는 `expires_at`이 요청 시각부터 30일 안인 행<br>회원별 합으로 잔액 분포 구간을 나누고 로트가 없는 회원은 0 구간 |
| 공개 스토리 | `stories`에서 `status`가 `PUBLISHED`, `visibility`가 `PUBLIC`, `deleted_at`이 없고 `user_id`가 있는 행<br>공개 검수 설정이 켜져 있으면 공개 검수 표시(`publish_review_status`)가 `PENDING`인 행은 뺌. 남이 볼 수 없어서임<br>`REQUIRED`와 `REJECTED`는 체크 제약상 `PRIVATE`이라 공개 범위 조건에서 이미 빠짐<br>설정을 끄면 STORY의 공개 판정처럼 표시를 무시함 ([MODERATION 4-1-14 간편 제작 공개 검수](../../MODERATION/BACKEND/4-1-PIPELINES.md#4-1-14-간편-제작-공개-검수))<br>플레이된 스토리 수도 같은 조건, 순위는 공개 여부와 무관<br>공식 계정은 STORY의 공식 계정 식별로 판정 |
| 다른 회원의 채팅 | `story_chats`에서 `created_at`이 범위 안이고 `deleted_at`이 없으며 `user_id`가 있고 스토리의 `user_id`와 다른 행<br>스토리마다 채팅 수, `user_id`의 중복 없는 수, `current_turn` 합을 셈<br>순위는 채팅 수 내림차순, 턴 합 내림차순, 스토리 `public_id` 순으로 `limit`개 |
| 창작자 | `stories`에서 `created_at`이 범위 안인 행의 `user_id`를 중복 없이 셈<br>직전 기간도 같은 쿼리<br>유지는 두 집합의 교집합 수 |
| 이어 가기 | 날짜마다 전날 사용자 메시지를 보낸 (회원, 채팅) 쌍 가운데 그날 같은 쌍으로 사용자 메시지가 있는 회원을 중복 없이 셈<br>범위 첫날의 전날 값도 같은 쿼리로 구함 |
| 재생성 | `story_message_versions`에서 `created_at`이 범위 안인 행을 KST 날짜로 묶어 셈<br>메시지와 채팅을 이어 소유 회원으로 팀 계정 제외 |
| 고착도 | 날짜마다 그날로 끝나는 30일 범위의 활성 회원 수를 분모로 둠<br>30일 범위는 범위 첫날보다 앞선 날짜도 읽음 |
| 검수 판정 | `story_submissions`에서 `decided_at`이 범위 안인 행을 `status`가 `APPROVED`, `REJECTED`, `FAILED`인 수로 나눠 `decided_at`의 KST 날짜로 묶음<br>처음 제출은 `created_at`의 KST 날짜로 묶은 행 수<br>보류는 `status`가 `PENDING`이고 `held_at`이 있는 행, 대기는 `status`가 `PENDING`이고 `held_at`이 없는 행 |
| 거절 사유 | 거절된 제출본의 `issues` JSON 배열에서 항목의 `rule`과 `type`을 읽어 제출본마다 중복 없이 센 뒤 규칙과 종류로 합산 |
| 팀 계정 제외 | 검수 지표를 뺀 모든 지표에 요약과 같은 제외 목록 적용<br>결제와 원장과 로트는 `user_id`, 채팅과 메시지는 채팅의 `user_id`, 스토리와 창작자는 스토리의 `user_id`<br>공식 계정 소유 스토리는 공개 스토리 수와 순위에 포함 |
| 캐시 | 없음<br>기간 상한 366일이 집계 범위를 제한 |

<br>

### 4-1-27 요일과 시간대 활동

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart LR
    A["`**현재 시각 고정**
기간 쿼리로
KST 날짜 범위 확정`"] --> B["`**지표별 집계**
가입, 메시지,
스토리, 결제를
KST 요일과 시로
묶음`"]
    B --> C["`**날짜 수**
범위의
요일별 날짜 수`"]
    C --> D["`**응답 조립**
빈 칸 0 채움,
평균 계산`"]
    classDef comp fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    class A,D comp
    class B,C task
```

지표 정의는 제품 제약에 있다. 날짜 범위는 대시보드 차트와 같고 분석 도구를 쓰지 않으며 캐시하지 않는다. ([2-4 제품 제약](2-REQUIREMENTS.md#2-4-제품-제약), [4-1-7 대시보드 차트](#4-1-7-대시보드-차트))

| 항목 | 규칙 |
|---|---|
| 요일과 시 | 기준 시각의 epoch 초에 KST 오프셋 9시간(32,400초)을 더해 KST 날짜와 시를 구하고 날짜의 ISO 요일을 씀<br>DB 세션 시간대에 따라 바뀌는 시간대 변환과 날짜 변환을 쓰지 않음<br>KST에는 일광 절약 시간이 없어 오프셋이 고정 |
| 회원 가입 | `users`에서 `created_at`이 범위 안인 행<br>신규 가입자와 같이 `social_accounts`에 그 회원의 행이 하나도 없는 회원은 뺌 |
| 채팅 메시지 | `story_messages`에서 `role`이 사용자이고 `created_at`이 범위 안인 행을 `story_chats`로 이어 셈<br>`hidden_at`과 채팅의 `deleted_at`은 보지 않음<br>`forked_from_turn`이 0보다 큰 채팅은 그 메시지보다 `id`가 작은 AI 응답이 `forked_from_turn`개 이상인 사용자 메시지만 셈 |
| 스토리 생성 | `stories`에서 `created_at`이 범위 안인 행 |
| 결제 | `credit_orders`에서 `completed_at`이 범위 안인 행 |
| 날짜 수 | 범위의 KST 날짜를 ISO 요일로 나눠 셈<br>범위가 7일보다 짧으면 날짜 수가 0인 요일이 있고 그 요일의 칸 평균과 요일 평균은 `null` |
| 팀 계정 제외 | 요약과 같은 제외 목록<br>회원 가입은 회원의 `id`, 채팅 메시지는 채팅의 `user_id`, 스토리는 스토리의 `user_id`, 결제는 주문의 `user_id`<br>`user_id`가 없는 게스트 채팅과 스토리는 포함 |
| 캐시 | 없음<br>기간 상한 366일이 집계 범위를 제한 |
