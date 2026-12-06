# 리팩토링 이슈 초안

GitHub 이슈로 발행하기 전에 쓰는 초안 모음입니다.
각 파일의 `( )` 부분을 직접 채운 뒤 **Issues → New issue**에서 `Bug` 또는 `Refactor` 템플릿을 골라 붙여 넣어 발행합니다.
(템플릿은 `.github/ISSUE_TEMPLATE/`에 있으며, 기본 브랜치 `dev`에 병합된 뒤부터 New issue 화면에 보입니다.)
발행 후 파일 맨 위 `이슈 번호`에 번호를 적어 두면 PR과 연결하기 쉽습니다.

| 순서 | 파일 | 유형 | 우선순위 |
| --- | --- | --- | --- |
| 1 | [01-query-key-invalidation.md](./01-query-key-invalidation.md) | 버그 수정 | 높음 |
| 2 | [02-move-api-to-services.md](./02-move-api-to-services.md) | 구조 리팩토링 | 높음 |
| 3 | [03-server-supabase-client.md](./03-server-supabase-client.md) | 구조 리팩토링 | 높음 |
| 4 | [04-proxy-matcher.md](./04-proxy-matcher.md) | 성능 | 중간 |
| 5 | [05-sidebar-consolidation.md](./05-sidebar-consolidation.md) | 중복 제거 | 중간 |
| 6 | [06-components-folder.md](./06-components-folder.md) | 폴더 구조 | 중간 |
| 7 | [07-search-params-types.md](./07-search-params-types.md) | 타입 | 낮음 |
| 8 | [08-naming-cleanup.md](./08-naming-cleanup.md) | 정리 | 낮음 |

2번과 3번은 같은 파일을 건드리므로 **2번 → 3번** 순서로 진행합니다.
6번과 8번도 파일 이동이 겹치므로 연달아 진행하는 것이 충돌이 적습니다.
