# 4-1 인지 구조 설계

<br>

### 4-1-1 서브태스크의 인지 구조

**1. 게시물 검수**

```mermaid
%%{init: {"flowchart": {"curve": "basis", "htmlLabels": true, "nodeSpacing": 24, "rankSpacing": 48}}}%%
flowchart LR
    A["<b>입력</b><br/>게시물 텍스트와 이미지"] --> B["<b>AI 검수</b>"]
    B --> C["<b>응답 검사</b>"]
    C --> D["<b>검수 결과</b>"]
    classDef data fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    classDef check fill:#F4F6F4,stroke:#9BA99E,color:#253C2C
    class A,D data
    class B task
    class C check
```

텍스트와 이미지를 하나의 맥락으로 묶어 모델이 함께 판단한다. 모델의 판정은 코드가 형식과 일관성을 확인한 뒤 결과로 반환한다.

<br>

**2. 공유 대화 검수**

```mermaid
%%{init: {"flowchart": {"curve": "basis", "htmlLabels": true, "nodeSpacing": 24, "rankSpacing": 48}}}%%
flowchart LR
    A["<b>입력</b><br/>제목, 프롤로그<br/>대화 턴"] --> P["<b>상한 확인</b>"]
    P --> B["<b>AI 검수</b>"]
    B --> C["<b>응답 검사</b>"]
    C --> D["<b>검수 결과</b>"]
    P -->|상한 초과 또는 볼 글 없음| D
    classDef data fill:#E8F2E8,stroke:#527A59,color:#182D1D
    classDef task fill:#F5D9C9,stroke:#B97450,color:#452B1D
    classDef check fill:#F4F6F4,stroke:#9BA99E,color:#253C2C
    class A,D data
    class B task
    class P,C check
```

대화 전체를 한 번의 호출로 판단한다. 앞 턴에서 드러난 사실은 뒤 턴을 판정하는 문맥으로 쓰고, 사용자 입력과 AI 출력은 같은 기준으로 판정한다. 대화를 나눠 일부만 판정하지 않으며 상한을 넘으면 코드가 모델 호출 없이 반려한다.

<br>

### 4-1-2 모델과 코드의 책임

| 맡는 쪽 | 맡는 일 |
|---|---|
| 모델 | 표현과 맥락을 해석해 서비스 기준 위반 여부 판단 |
| 코드 | 모델이 검사할 입력 준비, 입력 상한 확인, 응답 유효성 확인, 최종 결과 구성 |
