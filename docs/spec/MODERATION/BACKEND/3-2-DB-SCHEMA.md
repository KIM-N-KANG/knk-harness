# 3-2 DB 스키마

이 문서는 MODERATION 도메인이 관리하는 PostgreSQL 테이블의 컬럼, 제약, 인덱스와 데이터 수명을 정한다.

다른 도메인의 테이블에서는 MODERATION 도메인이 참조하는 컬럼만 설명한다.

입력값의 검증 규칙은 보안에, 잠금 순서와 회차 규칙은 동시성에, 임대와 재시도 간격은 오류 처리에 있다. ([5-1-4 입력 검증](5-1-SECURITY.md#5-1-4-입력-검증), [5-2 동시성](5-2-CONCURRENCY.md), [5-3-5 재시도와 시간 한도](5-3-ERROR-HANDLING.md#5-3-5-재시도와-시간-한도))

<br>

### 3-2-1 공통 규칙

| 규칙 | 내용 |
|---|---|
| 식별자 | 내부 PK는 `bigint` 자동 증가<br>외부 노출용 `public_id uuid`를 따로 둠 |
| 시각 | `timestamp with time zone`<br>`created_at`의 기본값은 `now()`이며 아래 표에서는 표시하지 않음 |
| 삭제 | 물리 삭제<br>제출본 취소, 스토리 삭제, 회원 탈퇴 시 삭제 |
| FK | 회원과 스토리 삭제 시 함께 삭제(`ON DELETE CASCADE`)<br>회원 행과 스토리 행은 소프트 삭제라 실제 연쇄 삭제는 일어나지 않음 |

<br>

### 3-2-2 관계도

관계도는 데이터 묶음별 소유 관계를 보여준다. 각 상자에는 식별과 연결에 쓰는 컬럼만 표시한다. 전체 컬럼은 아래 표에서 정의한다. 다른 도메인의 테이블은 관계 라벨에 도메인을 적고 컬럼을 생략한다.

```mermaid
erDiagram
    users |o--o{ story_submissions : "ACCOUNT, 소유 회원"
    stories |o--o{ story_submissions : "STORY, 수정 대상"
    users ||--o{ user_blocks : "ACCOUNT, 차단한 회원"
    users ||--o{ user_blocks : "ACCOUNT, 차단된 작성자"
    stories |o--o{ user_blocks : "STORY, 기준 스토리"
    story_submissions {
        bigint id PK
        uuid public_id
        bigint user_id FK
        bigint story_id FK
        varchar status
        integer attempt
    }
    user_blocks {
        bigint id PK
        uuid public_id
        bigint blocker_user_id FK
        bigint blocked_user_id FK
        bigint story_id FK
    }
```

<br>

### 3-2-3 제출본

**`story_submissions`**

일반 제작 등록 또는 수정 1건, 또는 간편 제작 완성본의 공개 검수 1건을 한 행에 저장한다. 승인 전에는 현재 스토리와 분리한다.

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| `id` | bigint | PK | 선점 순서 |
| `public_id` | uuid | NOT NULL, UNIQUE | 외부 식별자 |
| `user_id` | bigint | FK `users.id` CASCADE, CHECK 종류가 `PUBLISH`이거나 NOT NULL | 소유 회원<br>공개 검수는 접수 시점의 스토리 소유 회원이며 게스트 소유 스토리와 탈퇴 정리 뒤는 NULL |
| `story_id` | bigint | FK `stories.id` CASCADE, CHECK 종류가 `CREATE`이거나 NOT NULL | 수정 대상 또는 공개 검수 대상 스토리<br>신규 등록은 승인 시 생성한 스토리로 설정 |
| `kind` | varchar(10) | NOT NULL, CHECK `CREATE` `UPDATE` `PUBLISH` | `PUBLISH`는 간편 제작 완성본의 공개 검수 |
| `payload` | jsonb | NOT NULL, CHECK 객체 | 요청 본문 원본<br>수정은 부분 요청 그대로<br>공개 검수는 빈 객체 |
| `input_form` | jsonb | NOT NULL | 접수 시점의 전체 폼<br>검수 입력 조립과 위치 재대응의 기준 |
| `content_hash` | char(64) | CHECK 종류가 `PUBLISH`일 때만 NOT NULL | 공개 검수 접수 때 검수 대상 필드로 계산한 내용 해시<br>반려 재사용 판정에 씀 ([4-1-14 간편 제작 공개 검수](4-1-PIPELINES.md#4-1-14-간편-제작-공개-검수)) |
| `backfill` | boolean | NOT NULL, 기본 `false`, CHECK 참이면 종류가 `PUBLISH` | 일괄 검수 채우기 작업이 넣은 행<br>선점 순서와 일괄 검수 집계에 씀 |
| `image_copies` | jsonb | NOT NULL, 기본 `{}`, CHECK 객체 | 원본 객체 키와 복사본 키의 매핑<br>재선점 시 재사용, 재제출 시 비움 |
| `status` | varchar(10) | NOT NULL, CHECK `PENDING` `APPROVED` `REJECTED` `FAILED` | |
| `issues` | jsonb | NOT NULL, 기본 `[]`, CHECK 배열 | 위반 항목 목록<br>위치는 검수 입력 원본 기준 |
| `image_errors` | jsonb | NOT NULL, 기본 `[]`, CHECK 배열 | 이미지 오류 목록<br>위치는 검수 입력 원본 기준 |
| `error_code` | varchar(40) | CHECK `FAILED`일 때만 NOT NULL | 실행 실패 코드 |
| `attempt` | integer | NOT NULL, 기본 1, CHECK 양수 | 회차<br>선점과 재제출마다 증가 |
| `retry_count` | integer | NOT NULL, 기본 0, CHECK 0~2 | 예약한 자동 재시도 횟수<br>재제출 시 0 |
| `next_attempt_at` | timestamptz | | 다음 자동 재시도 가능 시각<br>선점 시 NULL |
| `held_at` | timestamptz | CHECK 보류 두 컬럼이 함께 NULL이거나 함께 NOT NULL이면서 `PENDING`이고 `next_attempt_at`이 NULL | 보류 시각 |
| `hold_reason` | text | | 보류 원인 코드<br>마지막 실행 실패의 오류 코드<br>회원 응답에는 노출하지 않고 관리자 보류 목록과 관리자 제출본 목록, 상세에만 |
| `dispatched_at` | timestamptz | | NULL은 미선점<br>값은 마지막 선점의 임대 시작 시각 |
| `created_at` | timestamptz | NOT NULL, 기본 `now()` | 접수 시각<br>목록 정렬 기준 |
| `request_platform`, `request_country`, `request_language`, `request_app_version` | varchar(16), varchar(2), varchar(8), varchar(50) | | 접수 요청의 플랫폼, 국가 코드, 언어 코드, 버전. 보류 알림 메타 줄에 씀<br>모르면 NULL. IP 주소는 저장하지 않음 |
| `updated_at` | timestamptz | NOT NULL, 기본 `now()` | |
| `decided_at` | timestamptz | CHECK `PENDING`이면 NULL, 아니면 NOT NULL | 판정 시각 |

| 인덱스 | 컬럼 |
|---|---|
| `uq_story_submissions_pending` | `story_id` WHERE `story_id IS NOT NULL AND status = 'PENDING'` |
| `uq_story_submissions_unapproved` | `story_id` WHERE `story_id IS NOT NULL AND status <> 'APPROVED'` |
| `ix_story_submissions_owner` | `user_id`, `created_at DESC`, `id DESC` |
| `ix_story_submissions_claim` | `backfill`, `id`, `next_attempt_at`, `dispatched_at` WHERE `status = 'PENDING' AND held_at IS NULL` |

- 승인본은 `story_id`가 NOT NULL이어야 한다.
- 두 부분 유니크 인덱스로 스토리별 대기 1건, 미승인 수정 또는 공개 검수 1건을 제한한다. 신규 등록은 승인 전 `story_id`가 없어 대상이 아니다.
- 선점은 `backfill` 거짓인 행을 먼저, 같은 값끼리는 `id` 순으로 고른다. 일괄 검수 행이 먼저 들어와 있어도 새 접수가 앞선다.
- 공개 검수 행은 회원 API(제출본 상세, 미승인 목록, 재제출, 취소)와 수정 폼의 제출본 메타데이터에 나타나지 않는다. ([4-1-14 간편 제작 공개 검수](4-1-PIPELINES.md#4-1-14-간편-제작-공개-검수))

<br>

### 3-2-4 작성자 차단

**`user_blocks`**

회원 한 명이 작성자 한 명을 차단한 관계를 한 행에 저장한다. 차단 사유는 받지 않는다.

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| `id` | bigint | PK | |
| `public_id` | uuid | NOT NULL, UNIQUE | 외부 식별자<br>내 차단 목록 항목과 해제 경로의 `blockId` |
| `blocker_user_id` | bigint | NOT NULL, FK `users.id` CASCADE | 차단한 회원 |
| `blocked_user_id` | bigint | NOT NULL, FK `users.id` CASCADE, CHECK `blocker_user_id`와 다름 | 차단된 작성자<br>외부에 노출하지 않음 |
| `story_id` | bigint | FK `stories.id` ON DELETE SET NULL | 차단을 요청한 기준 스토리<br>운영 알림과 스토리별 집계에만 씀<br>같은 작성자를 다른 스토리로 다시 차단해도 바꾸지 않음 |
| `created_at` | timestamptz | NOT NULL, 기본 `now()` | 차단 시각<br>목록 정렬 기준 |

| 인덱스 | 컬럼 |
|---|---|
| `uq_user_blocks_pair` | `blocker_user_id`, `blocked_user_id` UNIQUE |
| `ix_user_blocks_blocker_created` | `blocker_user_id`, `created_at DESC`, `public_id DESC` |
| `ix_user_blocks_blocked` | `blocked_user_id` |

- 노출 제외는 `uq_user_blocks_pair`의 선두 컬럼으로 `NOT EXISTS (SELECT 1 FROM user_blocks b WHERE b.blocker_user_id = :요청자 AND b.blocked_user_id = s.user_id)`를 판정한다.
- `ix_user_blocks_blocked`는 탈퇴한 작성자가 받은 차단의 정리에 쓴다.

<br>

### 3-2-5 참조하는 다른 도메인의 컬럼

| 테이블 | 컬럼 | MODERATION이 하는 일 |
|---|---|---|
| `users` | `status` | 접수와 결과 반영 전 계정 상태 확인<br>공개 중단 알림 전 소유 회원의 탈퇴 확인 |
| `users` | `public_id`, `nickname`, `status`, `created_at` | 관리자 제출본 목록의 회원 요약 |
| `admin_accounts` | `user_id` | 관리자 제출본 목록의 회원 요약에서 관리자 여부 판정 |
| `stories` | `public_id`, `user_id`, `deleted_at`, `visibility`, `status` | 소유 판정, 삭제 확인, 수정 폼 조립, 공개 범위 변경 허용 판정 |
| `stories` | `thumbnail_image_url` | 수정 폼의 표지 URL |
| `stories` | `taken_down_at`, `takedown_reason`, `takedown_reason_detail` | 공개 중단 기록과 승인 시 해제<br>공개 범위 단독 변경의 검수 여부 판정 |
| `stories` | `publish_review_status` | 간편 제작 공개 검수의 기록과 승인 시 해제<br>공개 범위 단독 변경의 검수 여부 판정<br>값과 규칙은 MODERATION이 정하고 컬럼은 STORY의 스토리 테이블에 있음 ([STORY 3-2-3 스토리](../../STORY/BACKEND/3-2-DB-SCHEMA.md#3-2-3-스토리)) |
| `stories` | `user_id` | 차단 대상 작성자 판정 |
| `story_reports` | `story_id`, `reason`, `detail`, `created_at` | 관리자 신고 목록과 상세<br>테이블과 접수 규칙은 STORY ([STORY 3-2-5 반응과 신고](../../STORY/BACKEND/3-2-DB-SCHEMA.md)) |
| `story_reports` | `resolved_at`, `resolution`, `resolved_by_user_id` | 신고 처리 기록<br>값과 규칙은 MODERATION이 정하고 컬럼은 STORY의 신고 테이블에 있음 ([3-2-8 신고 처리 컬럼](#3-2-8-신고-처리-컬럼)) |
| `story_creation_sessions` | `story_id`, `status` | 일괄 검수 대상인 간편 제작 스토리 판정 |
| `users` | `nickname`, `profile_image_url`, `status` | 내 차단 목록의 작성자 표시<br>차단 대상 판정 |
| `story_characters` | `public_id`, `name` | 수정 폼 조립과 인물 대응 |
| `story_character_images` | `public_id`, `image_name`, `image_url` | 수정 폼 조립과 유지 이미지 대응 |

<br>

### 3-2-6 데이터 수명

| 데이터 | 삭제 |
|---|---|
| 승인본 | 스토리 삭제, 회원 탈퇴 |
| 대기본, 반려본, 실패본 | 제출본 취소, 스토리 삭제, 회원 탈퇴 |
| 재제출 전 판정 | 재제출 시 덮어씀 |
| 공개 검수 행 | 스토리 삭제, 소유자의 수정 접수(대기본, 반려본, 실패본)<br>회원 탈퇴 때는 지우지 않고 `user_id`만 NULL로 바꿔 탈퇴 뒤에도 공개로 남는 스토리의 검수를 이어감 |
| 작성자 차단 | 해제, 차단한 회원의 탈퇴, 차단된 작성자의 탈퇴 시 물리 삭제<br>기준 스토리가 물리 삭제되면 `story_id`만 NULL |
| 이미지 복사본 객체 | 없음 |
| 신고 처리 기록 | 신고 행과 함께 삭제<br>처리해도 신고 행은 지우지 않음 |

<br>

### 3-2-7 공개 검수 보관 테이블

`story_submissions_publish_archive`는 이전 이미지로 롤백하는 동안 승인된 공개 검수 행을 임시로 보관한다. 평소에는 비어 있다. 앱 코드와 이전 이미지는 읽거나 쓰지 않고, 옮기고 되돌리는 일은 운영 DB 절차로만 한다. ([6-6 적용과 복구](6-DEPLOYMENT.md#6-6-적용과-복구))

| 항목 | 규칙 |
|---|---|
| 컬럼 | `story_submissions`와 같은 이름, 타입, 순서<br>`story_submissions`에 컬럼을 더하면 같은 순서로 함께 더함 |
| 제약 | 기본 키 `id`만 둠<br>기본값, 체크 제약, 외래 키는 두지 않음. 행은 `story_submissions`에서 그대로 옮겨 와 값이 이미 검증돼 있음 |
| 외래 키를 두지 않는 이유 | 롤백 동안 이전 이미지가 회원 탈퇴와 스토리 삭제를 처리함<br>`users`, `stories`를 참조하면 그 삭제가 막히거나 보관 행이 연쇄로 사라짐<br>되돌릴 때 탈퇴 회원은 `user_id`를 비우고 사라진 스토리의 행은 지움 |

<br>

### 3-2-8 신고 처리 컬럼

STORY의 `story_reports`에 처리 상태를 기록하는 컬럼이다. 값이 없으면 미처리다. 신고 접수는 이 컬럼을 쓰지 않는다. ([4-1-17 신고 처리](4-1-PIPELINES.md#4-1-17-신고-처리))

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| `resolved_at` | timestamptz | | 처리 시각<br>NULL이면 미처리 |
| `resolution` | varchar(20) | CHECK `TAKEN_DOWN` `NO_VIOLATION` `STORY_DELETED` | 처리 결과<br>`TAKEN_DOWN` 공개 중단, `NO_VIOLATION` 문제 없음, `STORY_DELETED` 작성자가 이미 삭제한 스토리라 종결 |
| `resolved_by_user_id` | bigint | FK `users.id` | 처리한 관리자<br>API에 노출하지 않음 |

| 제약과 인덱스 | 내용 |
|---|---|
| `chk_story_reports_resolution` | 세 컬럼이 모두 NULL이거나 모두 NOT NULL |
| `idx_story_reports_open` | `created_at`, 조건 `resolved_at IS NULL`<br>미처리 목록과 미처리 집계 |

- 세 컬럼은 기존 행에 NULL로 더한다. 이전 버전이 접수한 신고도 미처리로 들어간다.
- 처리 메모는 컬럼으로 두지 않고 감사 로그에 남긴다.
