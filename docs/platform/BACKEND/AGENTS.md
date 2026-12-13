# 백엔드 플랫폼 기반

기능별 계약과 구조는 도메인 세트에서 관리한다. 과거 통합 Design의 기능 설명을 현재 계약으로 사용하지 않는다.

<br>

### 1 문서와 도메인

이 폴더의 번호는 도메인 BACKEND 세트의 단계 번호와 비교하지 않는다.

| 공통 기반 | 위치 |
|---|---|
| 기술 환경, 요청 경계, 남용 방지, 보안 설정, 공통 오류와 요청 제한 | [1-ARCHITECTURE.md](1-ARCHITECTURE.md) |
| 메트릭 수집과 집계 | [2-OBSERVABILITY.md](2-OBSERVABILITY.md) |
| 런타임 설정 | [3-CONFIGURATION.md](3-CONFIGURATION.md) |
| 공통 API와 상태 확인 | [서비스 인터페이스](../../reference/SERVICE-INTERFACES.md) |
| 환경과 배포 | [배포](../../operations/DEPLOYMENT.md) |
| 기존 BE 결정 원문 | [백엔드 결정 기록](../../reference/decisions/BACKEND.md) |

| 도메인 | 현재 구조 |
|---|---|
| ACCOUNT | [저장 구조](../../spec/ACCOUNT/BACKEND/3-2-DB-SCHEMA.md), [실행](../../spec/ACCOUNT/BACKEND/4-1-PIPELINES.md), [세트 안내](../../spec/ACCOUNT/BACKEND/AGENTS.md) |
| PAYMENT | [저장 구조](../../spec/PAYMENT/BACKEND/3-2-DB-SCHEMA.md), [실행](../../spec/PAYMENT/BACKEND/4-1-PIPELINES.md), [세트 안내](../../spec/PAYMENT/BACKEND/AGENTS.md) |
| CHAT | [저장 구조](../../spec/CHAT/BACKEND/3-2-DB-SCHEMA.md), [실행](../../spec/CHAT/BACKEND/4-1-PIPELINES.md), [세트 안내](../../spec/CHAT/BACKEND/AGENTS.md) |
| STORY | [저장 구조](../../spec/STORY/BACKEND/3-2-DB-SCHEMA.md), [실행](../../spec/STORY/BACKEND/4-1-PIPELINES.md), [세트 안내](../../spec/STORY/BACKEND/AGENTS.md) |
| MODERATION | [저장 구조](../../spec/MODERATION/BACKEND/3-2-DB-SCHEMA.md), [실행](../../spec/MODERATION/BACKEND/4-1-PIPELINES.md), [세트 안내](../../spec/MODERATION/BACKEND/AGENTS.md) |
| NOTIFICATION | [저장 구조](../../spec/NOTIFICATION/BACKEND/3-2-DB-SCHEMA.md), [실행](../../spec/NOTIFICATION/BACKEND/4-1-PIPELINES.md), [세트 안내](../../spec/NOTIFICATION/BACKEND/AGENTS.md) |

<br>

### 2 코드 위치

[서버 안내](../../../../manyak-server/AGENTS.md), [Flyway](../../../../manyak-server/src/main/resources/db/migration), [DB 문서](../../../../manyak-server/dbdoc)에서 코드와 스키마를 대조한다.
