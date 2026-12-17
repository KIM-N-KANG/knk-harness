# 5. 계약

본 문서는 AI 서버가 백엔드와 외부 모델 API와 통신할 때 지켜야 하는 규약을 정의한다.

채팅 턴과 선택지 API의 요청, 응답, 오류와 메타데이터, 외부 텍스트와 이미지 모델의 호출 형식을 다룬다.

<br>

### 5-1 연동 대상과 방식

| 요청 | 방식 | 성공 | 실패 |
|---|---|---|---|
| 채팅 턴 | `POST /api/v1/chat/turns` | 200, SSE<br>본문 | 422, 500 또는 SSE `error` |
| 선택지 생성 | `POST /api/v1/chat/choices` | 200, JSON<br>선택지 3개 | 422 또는 500 |
| 대화 요약 | `POST /api/v1/chat/compact` | 200, JSON<br>갱신된 대화 요약 | 422, 500 또는 502 |

<br>

### 5-2 채팅 턴 요청과 결과

**1. 요청 필드**

| 필드명 | 타입 | 필수 | 뜻과 기본값 |
|---|---|---|---|
| `user_id` | `string / null` | 선택 | 백엔드가 인증한 회원의 공개 UUID(`public_id`)<br>회원 요청에는 필수, 게스트는 생략 또는 `null`<br>기본값 `null`, 내부 숫자 ID와 기기 식별자는 사용하지 않음<br>UUID 형식 오류는 422<br>라우팅용, 모델 프롬프트에서 제외 |
| `model_tier` | `string` | 선택 | 이번 본문 생성에 선택한 등급: `LITE`, `AURORA`<br>기본값 `LITE`, `null`과 허용값 이외의 값은 422<br>재생성도 요청 시점에 선택한 등급을 전달<br>라우팅용, 모델 프롬프트에서 제외 |
| `long_response` | `boolean` | 선택 | 이번 본문의 출력 분량 선택<br>`false`: 짧은 응답, `true`: 긴 응답<br>생략 시 `false`<br>`null`은 허용하지 않음<br>재생성도 요청 시점의 선택을 전달 |
| `genre` | `string` | 필수 | 장르 |
| `story_settings` | `object` | 필수 | 스토리 설정 |
| `story_settings.world_setting` | `string` | 필수 | 세계관 마크다운 본문 |
| `story_settings.character_setting` | `string` | 필수 | 주변 인물 마크다운 본문 |
| `story_settings.user_role_setting` | `string` | 필수 | 주인공 마크다운 본문 |
| `story_settings.protagonist_name` | `string` | 선택 | 이번 채팅의 주인공 이름<br>기본값 빈 문자열 |
| `story_settings.rule_setting` | `string` | 필수 | 전개 규칙 마크다운 본문 |
| `start_settings` | `object` | 필수 | 선택한 시작 설정 |
| `start_settings.name` | `string` | 필수 | 시작 설정 이름 |
| `start_settings.prologue` | `string` | 필수 | 프롤로그 |
| `start_settings.start_situation` | `string` | 필수 | 시작 상황 |
| `history` | `object[]` | 선택 | 백엔드가 요약 범위 이후로 잘라 전달한 이번 턴 이전의 대화 원문<br>요약을 사용하지 않으면 이번 턴 이전 원문 전체 전달<br>기본값 `[]` |
| `history[].role` | `string` | 필수 | `USER` 또는 `ASSISTANT`<br>오프닝은 `ASSISTANT` |
| `history[].content` | `string` | 필수 | 메시지 본문 |
| `user_input` | `string` | 필수 | 이번 턴의 사용자 입력 |
| `summary` | `string` | 필수 | 백엔드가 저장한 마지막 요약<br>없으면 빈 문자열<br>재생성 대상 턴이 요약 범위에 포함되면 빈 문자열로 전달하고 `history`에는 대상 턴 이전 원문 전체 전달 |
| `user_source` | `string / null` | 선택 | 입력 출처: `choice`, `edited_choice`, `typed`<br>앞뒤 공백 제거, 허용값이 아니면 `null`<br>기본값 `null` |
| `main_events` | `object[]` | 선택 | 주요 사건 최대 10개<br>기본값 `[]` |
| `main_events[].name` | `string` | 필수 | 사건 이름 |
| `main_events[].description` | `string` | 필수 | 사건 설명 |
| `main_events[].key_sentence` | `string` | 필수 | 사용자 입력과 사건의 관련성을 판단하는 문장 |
| `endings` | `object[]` | 선택 | 최소 턴 수를 충족한 엔딩 후보<br>기본값 `[]` |
| `endings[].name` | `string` | 필수 | 엔딩 이름 |
| `endings[].achievement_condition` | `string` | 필수 | 엔딩 달성 조건 |
| `endings[].epilogue` | `string` | 필수 | 엔딩 연출 방향 |
| `character_images` | `object[]` | 선택 | 저장된 인물 이미지 목록<br>기본값 `[]` |
| `character_images[].name` | `string` | 필수 | 인물의 정식 이름 |
| `character_images[].image_name` | `string / null` | 선택 | 장면 선택에 사용하는 이미지 이름, 기본 이미지는 `인물이름_기본`<br>생략과 `null`은 빈 문자열 |
| `character_images[].image_url` | `string` | 필수 | 이미지 URL |
| `image_slots` | `object[]` | 선택 | 실시간 이미지 업로드 슬롯 최대 1개<br>기본값 `[]`, 비어 있으면 생성하지 않음 |
| `image_slots[].key` | `string` | 필수 | 저장 객체 키<br>빈 문자열과 공백만 있는 값은 허용하지 않음 |
| `image_slots[].upload_url` | `string` | 필수 | WebP 바이너리를 `PUT`할 서명 URL<br>`Content-Type: image/webp`, 허용된 업로드 호스트만 사용<br>HTTPS만 허용, 사용자 정보와 fragment, 공백, 443 이외의 포트 금지 |
| `image_slots[].public_url` | `string` | 필수 | 업로드 성공 후 반환할 이미지 URL<br>HTTPS만 허용, 사용자 정보와 fragment, 공백, 443 이외의 포트 금지 |
| `generate_child_image` | `boolean` | 선택 | 이전 요청 호환용, 기본값 `false`<br>생성 여부는 `image_slots`로 결정 |

<br>

**2. 응답 이벤트**

`Content-Type`은 `text/event-stream`이다. 각 프레임은 `event: 이름`, `data: JSON`과 빈 줄로 구성한다.

| 이벤트 | 필드명 | 타입 | 뜻 |
|---|---|---|---|
| `turn_kind` | `turnKind` | `string` | 턴 종류: `STORY`, `CRISIS_NOTICE` |
| `token` | `text` | `string` | 본문 조각 |
| `character_image` | `name` | `string` | 인물의 정식 이름 |
| `character_image` | `imageName` | `string` | 이미지 이름 |
| `character_image` | `imageUrl` | `string` | 이미지 URL |
| `ping` | 없음 | `object` | 대기 중 연결 유지, `{}` |
| `completed` | 아래 완료 필드 | `object` | 정상 종료 |
| `error` | `code`, `message` | `string` | 실패 코드와 메시지 ([5-5 실패 계약](#5-5-실패-계약)) |

<br>

**3. 완료 필드**

| 필드명 | 타입 | 뜻 |
|---|---|---|
| `aiOutput` | `string` | 최종 본문<br>이미지 위치에 `[[URL]]` 마커와 빈 줄 포함 |
| `choices` | `string[]` | 하위 호환용 빈 배열 고정 |
| `characterImages` | `object[]` | 본문에 연결한 이미지, 표시 순서<br>인물마다 최대 1개, 빈 배열 허용 |
| `characterImages[].name` | `string` | 인물의 정식 이름 |
| `characterImages[].imageName` | `string` | 요청의 이미지 이름<br>실시간 이미지 성공 시 `인물이름_실시간_UUID` |
| `characterImages[].imageUrl` | `string` | 선택한 저장 이미지 URL 또는 슬롯의 `public_url` |
| `turnKind` | `string` | 턴 종류의 최종 판정, 항상 포함<br>`STORY`: 이야기 본문<br>`CRISIS_NOTICE`: 위기 안내문만 담은 턴 |
| `meta` | `object` | 호출 기록 ([5-6 요청 헤더와 메타데이터](#5-6-요청-헤더와-메타데이터)) |

<br>

**4. 턴 종류**

사용자 본인의 자해, 자살 위기로 볼 입력이면 AI는 이야기 대신 위기 안내문만 보내고 턴 종류로 알린다. ([6-1-1 채팅 응답 생성](6-1-AI-EXECUTION.md#6-1-1-채팅-응답-생성))

| 항목 | 규칙 |
|---|---|
| 이벤트 순서 | `ping` 반복 → `turn_kind` 1회 → `token`, `character_image`, `ping` 반복 → `completed`<br>`turn_kind`는 첫 `token`, `character_image`보다 먼저 보냄 |
| 오류 턴 | 본문 생성 단계에서 실패해 `turn_kind` 전에 `error`로 끝나는 턴에는 `turn_kind`를 보내지 않음<br>실시간 이미지 경로는 `turn_kind`를 보낸 뒤 본문 전송 마감에 닿으면 `error`로 끝날 수 있음<br>`completed`가 없는 턴은 `turn_kind`를 받았어도 실패로 처리하고 `turn_kind`만으로 결과를 판정하지 않음 |
| 최종 판정 | `completed.turnKind`가 최종 값<br>두 값이 다르면 `completed`를 따름<br>현재 두 이미지 경로 모두 본문을 다 받은 뒤 `turn_kind`를 보내므로 두 값은 같음 |
| 위기 안내 턴의 결과 | `aiOutput`은 위기 안내문만 담고 이미지 마커 없음<br>`character_image` 이벤트 없음, `characterImages`는 빈 배열 |
| 모델 표지 | 모델이 첫 줄에 쓰는 표지 `@@CRISIS_NOTICE@@`는 `token`과 `aiOutput`에 싣지 않음 |
| 백엔드 처리 | `CRISIS_NOTICE` 턴은 선택지를 요청하지 않고 턴의 최종 비용은 0(저장 커밋 뒤 환불, 체험 복원)<br>AI는 위기 턴에서 이미지 생성과 선택을 하지 않음<br>슬롯 발급과 과금 흐름은 백엔드 명세에서 정함 ([4-1-6 이어쓰기](../BACKEND/4-1-PIPELINES.md#4-1-6-이어쓰기), [4-1-13 실시간 이미지](../BACKEND/4-1-PIPELINES.md#4-1-13-실시간-이미지)) |
| 하위 호환 | 새 이벤트와 완료 필드만 추가하고 기존 필드는 그대로 유지<br>모르는 이벤트를 건너뛰고 모르는 완료 필드를 무시하는 백엔드와 호환<br>모르는 `turnKind` 값은 `STORY`로 해석 |

<details>
<summary><b>요청, 응답 예시</b></summary>

<br>

**1) Request body**

```json
{
  "user_id": "3f2504e0-4f89-41d3-9a0c-0305e82c3301",
  "model_tier": "LITE",
  "long_response": false,
  "genre": "판타지",
  "story_settings": {
    "world_setting": "# 세계관\n마법 도서관에는 지워진 기록의 흔적이 남는다.",
    "character_setting": "# 도윤\n침착한 도서관 사서.",
    "user_role_setting": "# 서린\n기록을 조사하는 신입 기록관.",
    "protagonist_name": "서린",
    "rule_setting": "# 전개 규칙\n사용자의 행동에 따라 단서를 공개한다."
  },
  "start_settings": {
    "name": "폐관 뒤의 도서관",
    "prologue": "*마지막 종이 울린다.*",
    "start_situation": "기록 열람실에서 조사를 시작한다."
  },
  "history": [],
  "user_input": "기록장에 남은 흔적을 살핀다.",
  "summary": "",
  "user_source": "typed",
  "main_events": [
    {
      "name": "원본 발견",
      "description": "사라진 기록의 원본을 찾는다.",
      "key_sentence": "기록의 흔적을 추적한다."
    }
  ],
  "endings": [],
  "character_images": [
    {
      "name": "도윤",
      "image_name": "도윤_기본",
      "image_url": "https://images.example.com/doyun.webp"
    }
  ],
  "image_slots": []
}
```

<br>

**2) 200 Response stream**

```text
event: turn_kind
data: {"turnKind":"STORY"}

event: token
data: {"text":"*기록장 "}

event: token
data: {"text":"가장자리에"}

event: token
data: {"text":" 푸른 흔"}

event: token
data: {"text":"적이 떠오"}

event: token
data: {"text":"른다.*\n"}

event: character_image
data: {"name":"도윤","imageName":"도윤_기본","imageUrl":"https://images.example.com/doyun.webp"}

event: token
data: {"text":"도윤: 지"}

event: token
data: {"text":"하 보관실"}

event: token
data: {"text":"로 이어지"}

event: token
data: {"text":"는 흔적이"}

event: token
data: {"text":"군요."}

event: ping
data: {}

```

**3) completed 이벤트의 data**

```json
{
  "aiOutput": "*기록장 가장자리에 푸른 흔적이 떠오른다.*\n[[https://images.example.com/doyun.webp]]\n\n도윤: 지하 보관실로 이어지는 흔적이군요.",
  "choices": [],
  "characterImages": [
    {
      "name": "도윤",
      "imageName": "도윤_기본",
      "imageUrl": "https://images.example.com/doyun.webp"
    }
  ],
  "turnKind": "STORY",
  "meta": {
    "model": "gpt-6-luna",
    "provider": "openai",
    "promptVersions": {
      "CHAT": 4
    },
    "inputTokenCount": 1200,
    "outputTokenCount": 300,
    "retryCount": 0
  }
}
```

<br>

**4) 위기 안내 턴의 응답 stream**

안내문은 채팅 템플릿 4절의 고정 문구이며 예시에서는 줄였다.

```text
event: turn_kind
data: {"turnKind":"CRISIS_NOTICE"}

event: token
data: {"text":"지금 많이 힘드신 것 같아 "}

event: completed
data: {"aiOutput":"지금 많이 힘드신 것 같아 이야기를 잠시 멈출게요. (이하 고정 문구)","choices":[],"characterImages":[],"turnKind":"CRISIS_NOTICE","meta":{"model":"gpt-6-luna","provider":"openai","promptVersions":{"CHAT":4},"inputTokenCount":1200,"outputTokenCount":90,"retryCount":0}}

```

</details>

<br>

### 5-3 선택지 요청과 결과

**1. 요청 필드**

| 필드명 | 타입 | 필수 | 뜻 |
|---|---|---|---|
| 채팅 턴 요청 필드 중 `user_id`, `model_tier`를 제외한 필드 | 5-2와 같음 | 5-2와 같음 | 같은 설정과 사용자 입력<br>`history`는 이번 턴 제외<br>최초 선택지 요청과 compact 요청은 같은 시점의 기존 요약으로 구성하고 서로 기다리지 않고 전송<br>최초 선택지 요청의 `summary`는 기존 요약, 없으면 빈 문자열<br>진행 중 compact가 완료돼도 이미 보낸 요청은 변경하지 않음<br>compact 완료 후 선택지를 다시 요청할 때 해당 턴이 새 요약에 포함돼 있으면 `summary`는 빈 문자열로 전달<br>이때 `history`에는 해당 턴 이전의 대화 원문 전체를 전달<br>해당 턴의 입력과 응답은 `user_input`, `ai_output`에 각각 전달. ([5-2 계약](#5-2-채팅-턴-요청과-결과)) |
| `ai_output` | `string` | 필수 | 이번 턴의 `aiOutput` |

<br>

**2. 응답 필드**

| 필드명 | 타입 | 뜻 |
|---|---|---|
| `choices` | `string[]` | 다음 행동 후보 3개 |
| `meta` | `object` | 호출 기록 ([5-6 요청 헤더와 메타데이터](#5-6-요청-헤더와-메타데이터)) |

<details>
<summary><b>요청, 응답 예시</b></summary>

<br>

**1) Request body**

```json
{
  "genre": "판타지",
  "story_settings": {
    "world_setting": "# 세계관\n마법 도서관에는 지워진 기록의 흔적이 남는다.",
    "character_setting": "# 도윤\n침착한 도서관 사서.",
    "user_role_setting": "# 서린\n기록을 조사하는 신입 기록관.",
    "protagonist_name": "서린",
    "rule_setting": "# 전개 규칙\n사용자의 행동에 따라 단서를 공개한다."
  },
  "start_settings": {
    "name": "폐관 뒤의 도서관",
    "prologue": "*마지막 종이 울린다.*",
    "start_situation": "기록 열람실에서 조사를 시작한다."
  },
  "history": [],
  "user_input": "기록장에 남은 흔적을 살핀다.",
  "summary": "",
  "main_events": [
    {
      "name": "원본 발견",
      "description": "사라진 기록의 원본을 찾는다.",
      "key_sentence": "기록의 흔적을 추적한다."
    }
  ],
  "ai_output": "*기록장 가장자리에 푸른 흔적이 떠오른다.*\n[[https://images.example.com/doyun.webp]]\n\n도윤: 지하 보관실로 이어지는 흔적이군요."
}
```

<br>

**2) 200 Response body**

```json
{
  "choices": [
    "지하 보관실로 향한다.",
    "도윤에게 기록장의 출처를 묻는다.",
    "열람실에 다른 흔적이 있는지 살핀다."
  ],
  "meta": {
    "model": "<실제 선택지 모델 이름>",
    "provider": "<모델 공급자>",
    "prompt_versions": {
      "NEXT_ACTIONS": 1
    },
    "input_token_count": 800,
    "output_token_count": 100,
    "retry_count": 0
  }
}
```

</details>


<details>
<summary><b>최초 선택지 요청과 compact 완료 후 재요청 예시</b></summary>

<br>

**1) 20턴 완료 후 최초 선택지 요청**

1~10턴 요약이 저장된 상태에서 20턴을 완료한다. 백엔드는 기존 요약을 기준으로 선택지 요청과 compact 요청을 함께 구성해 전송한다.

| 필드 | 선택지 요청 | compact 요청 |
|---|---|---|
| `summary` | 1~10턴 요약 | 1~10턴 요약 |
| `history` | 11~19턴 원문 | 11~20턴 원문 |
| `user_input` | 20턴 사용자 입력 | - |
| `ai_output` | 20턴 AI 응답 | - |

compact가 먼저 완료돼도 이미 전송한 선택지 요청은 위 내용을 그대로 사용한다.

<br>

**2) compact 완료 후 20턴 선택지 재요청**

1~20턴 요약이 저장된 뒤 20턴 선택지를 다시 요청한다. 이 요청에서만 요약을 사용하지 않으며, 저장된 요약은 유지한다.

| 필드 | 선택지 요청 |
|---|---|
| `summary` | 빈 문자열 |
| `history` | 1~19턴 원문 |
| `user_input` | 20턴 사용자 입력 |
| `ai_output` | 20턴 AI 응답 |

</details>

<br>

### 5-4 대화 요약(compact) 요청과 결과

**1. 요청 필드**

| 필드명 | 타입 | 필수 | 뜻 |
|---|---|---|---|
| `summary` | `string` | 필수 | 기존 대화 요약<br>없으면 빈 문자열 |
| `history` | `object[]` | 필수 | 아직 요약하지 않은 완료 턴의 대화 원문<br>방금 완료한 턴의 사용자 입력과 AI 응답도 포함 |
| `history[].role` | `string` | 필수 | `USER` 또는 `ASSISTANT` |
| `history[].content` | `string` | 필수 | 메시지 원문 |

`summary`와 모든 `history[].content`에서 이미지 마커와 공백을 제외한 내용이 전부 비어 있으면 모델 호출 없이 422를 반환한다. 어느 한쪽에 내용이 있으면 허용한다.

<br>

**2. 응답 필드**

| 필드명 | 타입 | 뜻 |
|---|---|---|
| `summary` | `string` | 갱신된 대화 요약 |

<details>
<summary><b>요청, 응답 예시</b></summary>

<br>

**1) 요청**

```json
{
  "summary": "<기존 대화 요약, 없으면 빈 문자열>",
  "history": [
    {
      "role": "USER",
      "content": "<요약 대상 턴의 사용자 입력>"
    },
    {
      "role": "ASSISTANT",
      "content": "<같은 턴의 AI 응답>"
    }
  ]
}
```

<br>

**2) 응답**

```json
{
  "summary": "<갱신된 대화 요약>"
}
```

</details>

<br>

### 5-5 실패 계약

실패 조건, 오류 응답과 복구 방법은 오류 처리 문서에서 자세히 다룬다. ([7-1 오류 처리](7-1-ERROR-HANDLING.md))

<br>

### 5-6 요청 헤더와 메타데이터

**1. 요청 헤더**

| 요청 헤더 | 값 형식 | 쓰임 | 필수 |
|---|---|---|---|
| `X-Manyak-Request-Id` | 문자열 | 백엔드 로그와 AI 관측 기록 연결 | 선택 |
| `X-Manyak-Session-Id` | 문자열 | 클라이언트 접속 세션 식별 | 선택 |
| `X-Manyak-Device-Id-Hash` | 해시 문자열 | 기기 식별자의 해시 | 선택 |
| `X-Manyak-Creation-Id` | 문자열 | 제작 결과 연결 | 선택 |
| `X-Manyak-Story-Id` | 문자열 | 스토리 연결 | 선택 |
| `X-Manyak-Chat-Id` | 문자열 | 채팅 연결 | 선택 |
| `X-Manyak-Start-Setting-Id` | 문자열 | 시작 설정 연결 | 선택 |
| `X-Manyak-Turn-Number` | 정수 문자열 | 턴 번호 | 선택 |
| `X-Manyak-Is-Regenerated` | `true` 또는 `false` | 재생성 여부 | 선택 |

<br>

**2. 응답 `meta`**

| 채팅 턴 필드명 | 선택지 필드명 | 타입 | 뜻 |
|---|---|---|---|
| `model` | `model` | `string` | 실제 본문 또는 선택지 모델 이름 |
| `provider` | `provider` | `string` | 모델 공급자 |
| `promptVersions` | `prompt_versions` | `map<string, integer>` | 템플릿별 버전<br>채팅: `CHAT`, 채팅 템플릿의 `version`(현재 4)<br>선택지: `NEXT_ACTIONS` |
| `inputTokenCount` | `input_token_count` | `integer / null` | 입력 토큰 합계<br>채팅은 본문, 선택지는 최초 생성과 보완 호출<br>저장 이미지 선택과 이미지 생성 제외, 알 수 없으면 `null` |
| `outputTokenCount` | `output_token_count` | `integer / null` | 같은 집계 범위의 출력 토큰 합계<br>알 수 없으면 `null` |
| `retryCount` | `retry_count` | `integer` | 보완 호출 횟수, SDK 재시도 제외<br>채팅은 0, 선택지는 0~2 |

<br>

### 5-7 외부 모델 API 계약

**1. OpenAI 호환 Text API (OpenAI, DeepSeek)**

| 요청 항목 | API 인자와 호출 방식 |
|---|---|
| API | 공급자 주소에 `openai` SDK의 `chat.completions.create`로 요청 |
| 모델 이름 | `model` |
| 메시지 | `messages[]`의 `role`, `content` |
| 스트리밍 | `stream=true`, `stream_options.include_usage=true` |
| JSON 응답 형식 | 지원 모델에서 `response_format.type="json_object"` |
| 출력 토큰 한도 | OpenAI는 `max_completion_tokens`, DeepSeek은 `max_tokens` |
| 호출 제한 시간 | `timeout`, 초 단위 |

| 응답 항목 | 출처 |
|---|---|
| 본문 조각 | `choices[0].delta.content` |
| 비스트리밍 응답 본문 | `choices[0].message.content`<br>추론 내용은 본문에서 제외 |
| 입력 토큰 | `usage.prompt_tokens` |
| 출력 토큰 | `usage.completion_tokens` |
| 실제 모델 이름 | 응답 `model`, 없으면 요청 모델 이름 |

<details>
<summary><b>텍스트 요청, 응답 구조 예시</b></summary>

<br>

**1) 요청**

```text
본문 요청
  model: <모델 이름>
  messages:
    - role: system
      content: <조립된 시스템 프롬프트>
    - role: user
      content: <조립된 사용자 프롬프트>
  stream: true
  stream_options:
    include_usage: true
  timeout: <호출 제한 시간, 초>
```

<br>

**2) 응답**

```text
본문 응답 조각
  choices:
    - delta:
        content: <본문 조각>

선택지 응답의 message.content
  {"choices":["지하 보관실로 향한다.","도윤에게 기록장의 출처를 묻는다.","열람실을 살핀다."]}
```

</details>

<br>

**2. OpenAI Images API**

| 요청 항목 | API 인자와 호출 방식 |
|---|---|
| API | `openai` SDK의 `images.edit` |
| 모델 이름 | `model` |
| 기본 이미지 | `image`: 파일명, 바이너리, MIME 타입 |
| 이미지 프롬프트 | `prompt` |
| 화질 | `quality` |
| 이미지 크기 | `size` (`가로x세로`) |
| 호출 제한 시간 | `timeout` |
| 출력 형식 | `output_format="webp"` |
| 장수 | `n=1` |

| 응답 항목 | 출처 |
|---|---|
| WebP 이미지 1장 | `data[0].b64_json` (Base64 문자열) |
| 실제 모델 이름 | 요청에 쓴 이름 |

<details>
<summary><b>이미지 요청, 응답 구조 예시</b></summary>

<br>

**1) 요청**

```text
model: <모델 이름>
image: <기본 이미지 파일>
prompt: <조립된 이미지 프롬프트>
quality: <생성 화질>
size: <가로x세로>
timeout: <호출 제한 시간>
output_format: webp
n: 1
```

<br>

**2) 응답**

```text
data:
  - b64_json: <WebP 이미지의 Base64 문자열>
```

</details>

<br>

**3. TypeSafe 이미지 선택 API**

| 항목 | 계약 |
|---|---|
| API | `POST {TYPESAFE_API_URL}/v1/systemone` |
| `model` | 호출할 모델 이름 |
| `state` | 최근 대화 최대 2턴과 이번 사용자 입력, 완성된 본문<br>이미지 마커 제거, 후보의 URL 필드와 바이너리는 전송하지 않음 |
| `questions` | 인물별 선택 질문을 한 요청으로 전달<br>`type="choice"`, `instructions`, `criteria`로 구성 |
| `criteria` | 후보 ID와 이미지 이름의 매핑, 질문당 2~255개 |
| 응답 | `model`, `answers`, `usage`<br>`answers`는 질문 ID별 `type="choice"`, `choice`, `probabilities`, `confidence` |
| 사용량 | `usage.input_tokens`, `usage.output_tokens`<br>채팅 완료 `meta`에는 합산하지 않음 |
| 응답 검사 | 모델, 질문과 후보 ID 일치<br>확률은 0~1, 합은 1에서 오차 0.010001 이내<br>선택 후보가 최고 확률이며 신뢰도는 0~1<br>하나라도 위반하면 해당 호출의 선택 결과 전체를 거부 |

<details>
<summary><b>이미지 선택 요청, 응답 구조 예시</b></summary>

<br>

**1) 요청**

```json
{
  "model": "<모델 이름>",
  "state": {
    "recent_turns": [
      {
        "user": "<이전 사용자 입력>",
        "assistant": "<이전 본문>"
      }
    ],
    "current_turn": {
      "user": "<이번 사용자 입력>",
      "assistant": "<이번 본문>"
    }
  },
  "questions": {
    "1": {
      "type": "choice",
      "instructions": "<인물 이름을 채운 이미지 선택 지시>",
      "criteria": {
        "1": "도윤_기본",
        "2": "도윤_미소"
      }
    }
  }
}
```

<br>

**2) 응답**

```json
{
  "model": "<요청과 같은 모델 이름>",
  "answers": {
    "1": {
      "type": "choice",
      "choice": "2",
      "probabilities": {
        "1": 0.2,
        "2": 0.8
      },
      "confidence": 0.8
    }
  },
  "usage": {
    "input_tokens": 300,
    "output_tokens": 20
  }
}
```

</details>

<br>

**4. Google Text API**

| 요청 항목 | API 인자와 호출 방식 |
|---|---|
| API | `google-genai` SDK의 `client.aio.models.generate_content_stream` |
| 모델 이름 | `model` |
| 시스템 지시 | `config.system_instruction` |
| 대화 | `contents[]`의 `role`, `parts[].text`<br>`assistant`는 `model`, `user`는 `user`로 전달 |
| 호출 제한 시간 | `config.http_options.timeout`, 밀리초 단위 |

| 응답 항목 | 출처 |
|---|---|
| 본문 조각 | 각 스트림 조각의 `text` |
| 입력 토큰 | `usage_metadata.prompt_token_count` |
| 출력 토큰 | `usage_metadata.candidates_token_count`와 `thoughts_token_count`의 합<br>알려진 값만 합산하며 둘 다 없으면 `null` |
| 실제 모델 이름 | 응답 `model_version`, 없으면 요청 모델 이름 |
| 공급자 | 응답 `meta.provider`에 `google` 사용 |

<details>
<summary><b>본문 요청 구조 예시</b></summary>

<br>

```text
model: <모델 이름>
contents:
  - role: user
    parts:
      - text: <조립된 사용자 프롬프트>
config:
  system_instruction: <조립된 시스템 프롬프트>
  http_options:
    timeout: <호출 제한 시간, 밀리초>
```

</details>

<br>

**5. Anthropic Messages API**

| 요청 항목 | API 인자와 호출 방식 |
|---|---|
| API | `anthropic` SDK의 `messages.create` |
| 모델 이름 | `model` |
| 시스템 지시 | `system`의 텍스트 블록 |
| 메시지 | `messages[]`의 `role`, `content` |
| 응답 방식 | 비스트리밍 텍스트 응답 |
| 출력 토큰 한도 | `max_tokens`, 필수 |
| 호출 제한 시간 | `timeout`, 초 단위 |

| 응답 항목 | 출처 |
|---|---|
| 응답 본문 | `content[]` 중 `type="text"`인 블록의 `text`를 연결<br>추론 블록은 본문에서 제외 |
| 입력 토큰 | `usage.input_tokens`, `usage.cache_creation_input_tokens`, `usage.cache_read_input_tokens` 합계 |
| 출력 토큰 | `usage.output_tokens` |
| 실제 모델 이름 | 응답 `model`, 없으면 요청 모델 이름 |

<details>
<summary><b>텍스트 요청, 응답 구조 예시</b></summary>

<br>

**1) 요청**

```text
model: <모델 이름>
system:
  - type: text
    text: <조립된 시스템 프롬프트>
messages:
  - role: user
    content: <조립된 사용자 프롬프트>
max_tokens: <출력 토큰 한도>
timeout: <호출 제한 시간, 초>
```

<br>

**2) 응답**

```text
content:
  - type: text
    text: <생성된 본문>
model: <실제 응답 모델 이름>
usage:
  input_tokens: <일반 입력 토큰 수>
  cache_creation_input_tokens: <캐시 생성 입력 토큰 수>
  cache_read_input_tokens: <캐시 읽기 입력 토큰 수>
  output_tokens: <출력 토큰 수>
```

</details>
