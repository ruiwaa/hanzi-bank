---
제목: "[FIX] 급수별 단어 페이지 searchParams 타입 수정"
라벨: bug, typescript
이슈 번호: #
---

## 📝 문제 상황

- (타입이 실제 값과 다르면 어떤 문제가 생길 수 있는지 본인 말로 — 예: `?page=abc`나 `?limit=0`이 들어오면?)

## 🔍 원인

- `src/app/(main)/hsk-level-words/[level]/page.tsx`
  - `searchParams` 타입이 `{ page: number; limit: number; sort: string }`인데 URL에서 오는 값은 항상 문자열(또는 배열/undefined)
  - `Math.ceil(words.totalCount / limit)` — 숫자로 변환한 `currentlimit` 대신 원래 값 `limit`을 씀
  - 잘못된 `level` 값(예: `/hsk-level-words/9`)에 대한 처리 없음 (`levelData`가 undefined)

## 🛠️ 작업 내용

- [ ] `node_modules/next/dist/docs/`에서 이 버전의 `searchParams` 타입 확인
- [ ] (값 검증 방법 — 예: 이미 쓰고 있는 zod로 파싱 / 작은 헬퍼 함수)
- [ ] 없는 급수면 `notFound()` 처리
- [ ] 다른 페이지(`search` 등)에도 같은 패턴이 있는지 확인

## ✅ 확인 방법

- [ ] `?page=abc`, `?limit=0`, `?page=-1` 접근 시 깨지지 않음
- [ ] `/hsk-level-words/9` 접근 시 404
