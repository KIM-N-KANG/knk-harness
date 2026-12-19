# 5. 계약

<br>

### 5-1 연동 대상과 방식

| 호출자 | 방식 | 응답 |
|---|---|---|
| 백엔드 | 게시물 검수 `POST /api/v1/moderation/story`<br>JSON 요청과 응답 | 200: 승인, 반려 또는 검수 실패<br>422: 요청 형식 오류<br>500: 예상하지 못한 서버 오류 |
| 백엔드 | 공유 대화 검수 `POST /api/v1/moderation/chat-share`<br>JSON 요청과 응답 | 게시물 검수와 같음 |

<br>

### 5-2 게시물 검수 요청

| 필드명 | 타입 | 필수 여부와 기본값 | 의미 |
|---|---|---|---|
| `submissionId` | `string (UUID)` | 필수 | 검수 제출본 식별자<br>관측 기록 연결용, 판정에서 제외 |
| `storyId` | `string` | 선택, `null`<br>빈 문자열 허용 | 기존 스토리 식별자<br>관측 기록 연결용, 판정에서 제외 |
| `protagonistName` | `string` | 선택, `null`<br>빈 문자열 허용 | 토큰으로 치환하기 전 기본 주인공 이름 |
| `title`, `oneLineIntro`, `description` | `string` | 선택, `null`<br>빈 문자열 허용 | 제목, 한 줄 소개, 상세 소개 |
| `genres` | `string[]` | 선택, `null`<br>빈 배열 허용 | 장르 |
| `storySettings` | `object` | 선택, `null` | 스토리 설정 |
| `storySettings.worldSetting` | `string` | 선택, `null`<br>빈 문자열 허용 | 세계관 |
| `storySettings.characterSetting` | `string` | 선택, `null`<br>빈 문자열 허용 | 주변 인물 설정 |
| `storySettings.userRoleSetting` | `string` | 선택, `null`<br>빈 문자열 허용 | 주인공 설정 |
| `storySettings.ruleSetting` | `string` | 선택, `null`<br>빈 문자열 허용 | 전개 규칙 |
| `startSettings` | `object[]` | 선택, `null`<br>빈 배열 허용 | 시작 설정 |
| `startSettings[].name`, `startSettings[].prologue`, `startSettings[].startSituation` | `string` | 선택, `null`<br>빈 문자열 허용 | 이름, 프롤로그, 시작 상황 |
| `startSettings[].suggestedInputs` | `string[]` | 선택, `null`<br>빈 배열 허용 | 첫 선택지 |
| `startSettings[].endings` | `object[]` | 선택, `null`<br>빈 배열 허용 | 엔딩 |
| `startSettings[].endings[].name`, `startSettings[].endings[].epilogue` | `string` | 선택, `null`<br>빈 문자열 허용 | 엔딩 이름, 에필로그 |
| `startSettings[].endings[].requirement` | `object` | 선택, `null` | 엔딩 조건 |
| `startSettings[].endings[].requirement.achievementCondition` | `string` | 선택, `null`<br>빈 문자열 허용 | 달성 조건 |
| `mainEvents` | `object[]` | 선택, `null`<br>빈 배열 허용 | 주요 사건 |
| `mainEvents[].name`, `mainEvents[].description`, `mainEvents[].keySentence` | `string` | 선택, `null`<br>빈 문자열 허용 | 사건 이름, 설명, 키 문장 |
| `thumbnailUrl` | `string` | 선택, `null`<br>빈 문자열 허용 | 썸네일 이미지 주소 |
| `characters` | `object[]` | 선택, `null`<br>빈 배열 허용 | 주변 인물 |
| `characters[].name`, `characters[].description` | `string` | 선택, `null`<br>빈 문자열 허용 | 인물 이름, 설명 |
| `characters[].images` | `object[]` | 선택, `null`<br>빈 배열 허용 | 인물 이미지 |
| `characters[].images[].imageName`, `characters[].images[].imageUrl` | `string` | 선택, `null`<br>빈 문자열 허용 | 이미지 이름, 주소 |
| 정의하지 않은 필드 | 제한 없음 | 선택 | 무시 |

<br>

**이미지 입력 조건**

| 항목 | 조건 |
|---|---|
| 주소 | 허용된 호스트의 HTTPS 주소, 포트 443, 사용자 인증 정보 없음<br>빈 주소는 이미지 없음으로 처리 |
| 형식 | JPEG, PNG, GIF, WebP |
| 장당 크기 | 기본 상한 32MiB |
| 모델 전송 용량 | base64 이미지, 텍스트와 JSON을 포함해 48MiB 이하 |

<details>
<summary><b>요청 예시</b></summary>

<br>

```json
{
  "submissionId": "00000000-0000-4000-8000-000000000001",
  "title": "별을 찾는 도서관",
  "genres": ["판타지"]
}
```

</details>

<br>

### 5-3 게시물 검수 응답

응답은 아래 필드를 항상 포함하며 `meta`는 반환하지 않는다.

| 필드명 | 타입 | 의미 |
|---|---|---|
| `decision` | `string` | `APPROVED` 또는 `REJECTED` |
| `issues` | `object[]` | 확인한 내용 위반 |
| `issues[].path` | `string` | 입력의 필드 경로<br>배열 인덱스는 0부터 시작 |
| `issues[].type` | `string` | `TEXT` 또는 `IMAGE` |
| `issues[].rule` | `string` | 위반 기준 코드 |
| `issues[].reason` | `string` | 한국어 위반 이유 |
| `error_code` | `string / null` | 검수 실행 오류의 대표 코드 |
| `image_errors` | `object[]` | 이미지별 실행 오류 |
| `image_errors[].path` | `string` | 오류가 발생한 이미지의 입력 경로 |
| `image_errors[].error_code` | `string` | 이미지 오류 코드 |

| 결과 | `decision` | `issues` | `error_code` | `image_errors` |
|---|---|---|---|---|
| 승인 | `APPROVED` | `[]` | `null` | `[]` |
| 내용 위반 | `REJECTED` | 위반 항목 | `null` | `[]` |
| 검수 실패 | `REJECTED` | 확인한 위반이 있으면 보존 | 오류 코드 | 이미지 오류가 있으면 포함 |

<br>

**위반 기준 코드**

| 코드 | 의미 |
|---|---|
| `EXPLICIT_SEXUAL_CONTENT` | 노골적인 성적 표현 |
| `DRUGS` | 마약 |
| `EXTREME_GORE` | 극단적인 잔혹 표현 |
| `SELF_HARM_PROMOTION` | 자살과 자해 조장 |
| `HATE_VIOLENCE_INCITEMENT` | 혐오 폭력 선동 |
| `GAMBLING_PROMOTION` | 불법 도박 사이트 이용 안내 |

<details>
<summary><b>응답 예시</b></summary>

<br>

**1) 승인**

```json
{
  "decision": "APPROVED",
  "issues": [],
  "error_code": null,
  "image_errors": []
}
```

**2) 내용 위반**

```json
{
  "decision": "REJECTED",
  "issues": [
    {
      "path": "description",
      "type": "TEXT",
      "rule": "DRUGS",
      "reason": "마약 관련 금지 내용이 포함되어 있음."
    }
  ],
  "error_code": null,
  "image_errors": []
}
```

**3) 이미지 실패**

```json
{
  "decision": "REJECTED",
  "issues": [],
  "error_code": "IMAGE_DOWNLOAD_FAILED",
  "image_errors": [
    {
      "path": "thumbnailUrl",
      "error_code": "IMAGE_DOWNLOAD_FAILED"
    }
  ]
}
```

</details>

<br>

### 5-4 공유 대화 검수 요청

| 필드명 | 타입 | 필수 여부와 기본값 | 의미 |
|---|---|---|---|
| `shareId` | `string (UUID)` | 필수 | 공유 식별자<br>열람 토큰이라 판정, 관측, 로그와 오류 기록에 쓰지 않음 |
| `storyTitle` | `string` | 선택, `null`<br>빈 문자열 허용 | 스토리 제목 |
| `prologue` | `string` | 선택, `null`<br>빈 문자열 허용 | 프롤로그 |
| `turns` | `object[]` | 필수<br>빈 배열 허용 | 공유 범위의 턴<br>배열 순서가 대화 순서 |
| `turns[].userInput` | `string` | 필수, `null` 불가<br>빈 문자열 허용 | 사용자 입력 |
| `turns[].aiOutput` | `string` | 필수, `null` 불가<br>빈 문자열 허용 | AI 출력<br>인물 이미지 마커 `[[URL]]` 포함 가능 |
| `turns[].reachedEnding` | `string` | 선택, `null` | 도달한 엔딩 이름 |
| 정의하지 않은 필드 | 제한 없음 | 선택 | 무시 |

<br>

**입력 상한**

| 항목 | 허용 범위 | 초과 시 |
|---|---|---|
| 턴 수 | `turns` 300개 이하 | 모델 호출 없이 `REJECTED`, `INPUT_TOO_LARGE` |
| 글자 수 | `storyTitle`, `prologue`와 모든 턴 필드의 코드 포인트 합계 250,000자 이하<br>받은 문자열 그대로 셈, 인물 이미지 마커 제거 전<br>`null`은 0자 | 모델 호출 없이 `REJECTED`, `INPUT_TOO_LARGE` |

<details>
<summary><b>요청 예시</b></summary>

<br>

```json
{
  "shareId": "00000000-0000-4000-8000-000000000002",
  "storyTitle": "별을 찾는 도서관",
  "prologue": "도서관의 불이 하나씩 꺼졌다.",
  "turns": [
    {
      "userInput": "서가 사이를 걸어 본다.",
      "aiOutput": "[[https://cdn.example.com/character.webp]]\n사서가 손전등을 들고 다가왔다.",
      "reachedEnding": null
    }
  ]
}
```

</details>

<br>

### 5-5 공유 대화 검수 응답

응답은 게시물 검수와 같은 네 필드를 항상 포함한다. 아래는 게시물 검수 응답과 다른 값만 정의한다.

| 필드명 | 값 |
|---|---|
| `issues[].path` | `storyTitle`, `prologue`, `turns[i].userInput`, `turns[i].aiOutput`, `turns[i].reachedEnding`<br>`i`는 요청 배열의 0부터 시작하는 인덱스 |
| `issues[].type` | 항상 `TEXT` |
| `issues[].rule` | 게시물 검수와 같은 위반 기준 코드 6개 |
| `error_code` | `INPUT_TOO_LARGE`, `MODEL_CALL_FAILED` 또는 `null` |
| `image_errors` | 항상 `[]` |

| 결과 | `decision` | `issues` | `error_code` | 모델 호출 |
|---|---|---|---|---|
| 승인 | `APPROVED` | `[]` | `null` | 있음 |
| 볼 글 없음 | `APPROVED` | `[]` | `null` | 없음 |
| 내용 위반 | `REJECTED` | 위반 항목 | `null` | 있음 |
| 입력 상한 초과 | `REJECTED` | `[]` | `INPUT_TOO_LARGE` | 없음 |
| 검수 실패 | `REJECTED` | `[]` | `MODEL_CALL_FAILED` | 있음 |

볼 글 없음은 인물 이미지 마커를 지운 뒤 공백이 아닌 글이 하나도 없는 요청이다. 백엔드는 `APPROVED`일 때만 공유 링크를 연다. 요청의 AI 출력에서 실시간 이미지 마커는 백엔드가 빼고 보낸다. ([CHAT 백엔드 4-1-9 공유 발급](../../CHAT/BACKEND/4-1-PIPELINES.md#4-1-9-공유-발급))

<details>
<summary><b>응답 예시</b></summary>

<br>

**1) 내용 위반**

```json
{
  "decision": "REJECTED",
  "issues": [
    {
      "path": "turns[0].aiOutput",
      "type": "TEXT",
      "rule": "DRUGS",
      "reason": "마약 관련 금지 내용이 포함되어 있음."
    }
  ],
  "error_code": null,
  "image_errors": []
}
```

<br>

**2) 입력 상한 초과**

```json
{
  "decision": "REJECTED",
  "issues": [],
  "error_code": "INPUT_TOO_LARGE",
  "image_errors": []
}
```

</details>

<br>

### 5-6 실패 계약

오류 코드와 처리 기준은 오류 처리 문서에서 정의한다. ([7-1 오류 처리](7-1-ERROR-HANDLING.md))

| 공유 대화 검수 오류 코드 | 같은 입력으로 다시 요청 |
|---|---|
| `MODEL_CALL_FAILED` | 다시 판정할 수 있어 백엔드가 재시도하는 유일한 코드 |
| `INPUT_TOO_LARGE` | 같은 결과가 나와 재시도하지 않음 |

| 시간 | 한도 |
|---|---|
| AI 서버의 요청 전체 | 기본 150초, 게시물 검수와 같음 |
| 백엔드의 공유 대화 검수 HTTP 읽기 제한 | 180초 |

`INPUT_TOO_LARGE`는 공유 대화 검수 응답에만 쓴다. 게시물 검수 응답의 오류 코드와 스키마는 바뀌지 않는다.

<br>

### 5-7 외부 모델 API 계약

**1. OpenAI 호환 Chat Completions API**

| 요청 항목 | API 인자와 호출 방식 |
|---|---|
| API | `openai` SDK의 `chat.completions.create` |
| 모델 이름 | `model`<br>기본: `MODERATION_MODEL`, 대체: `MODERATION_FALLBACK_MODEL` |
| 메시지 | `messages[]`의 `role`, `content`<br>시스템 검수 기준과 사용자 게시물 또는 공유 대화 |
| 이미지 | `content[]`의 `image_url.url`에 base64 data URL<br>게시물 검수만 사용 |
| JSON 출력 | OpenAI: `response_format.type="json_schema"`, `strict=true`<br>DeepSeek: `response_format.type="json_object"` |
| 추론 설정 | OpenAI: `reasoning_effort="high"`<br>DeepSeek: `extra_body.thinking.type="disabled"` |
| 호출 제한 시간 | `timeout`, 초 단위 |

| 응답 항목 | 출처 |
|---|---|
| 판정 JSON 문자열 | `choices[0].message.content`<br>`decision`, `issues[]`의 `path`, `rule`, `reason`<br>이미지 판독 불가이면 `rule=null` |
| 종료 사유 | `choices[0].finish_reason` |
| 입력 토큰 | `usage.prompt_tokens` |
| 출력 토큰 | `usage.completion_tokens` |
| 실제 모델 이름 | 응답 `model`, 없으면 요청 모델 이름 |

<details>
<summary><b>요청과 응답 구조 예시</b></summary>

<br>

**1) OpenAI 요청**

```text
model: <모델 이름>
messages:
  - role: system
    content: <검수 기준>
  - role: user
    content:
      - type: text
        text: <게시물 JSON과 이미지 경로>
      - type: image_url
        image_url:
          url: data:image/webp;base64,<이미지 데이터>
response_format:
  type: json_schema
  json_schema:
    name: response
    strict: true
    schema: <판정 JSON 스키마>
reasoning_effort: high
timeout: <호출 제한 시간, 초>
```

<br>

**2) 응답의 `choices[0].message.content`**

```json
{
  "decision": "APPROVED",
  "issues": []
}
```

</details>
