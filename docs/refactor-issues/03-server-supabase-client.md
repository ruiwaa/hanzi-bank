---
제목: "[REFACTOR] 서버 컴포넌트에서 서버용 Supabase 클라이언트 사용"
라벨: refactor
이슈 번호: #
선행 이슈: 02 (services 폴더 이동)
---

## 📝 작업 개요

- (브라우저용 클라이언트를 서버에서 쓰면 왜 문제가 될 수 있는지 본인 말로 — 힌트: 쿠키, 로그인 세션, RLS)

## 🔍 현재 상황

- `src/lib/supabase/client.ts`는 `createBrowserClient`로 만든 클라이언트
- 아래 서버 컴포넌트(async page)가 이 클라이언트를 쓰는 함수를 호출함
  - `src/app/(main)/hsk-level-words/page.tsx` → fetchHskLevelCounts
  - `src/app/(main)/hsk-level-words/[level]/page.tsx` → fetchAllHskLevelWords
  - `src/app/(main)/hsk-level-words/[level]/[id]/page.tsx` → fetchHskWordDetail
- 서버용 `createServerSupabaseClient`(`src/lib/supabase/server.ts`)는 이미 있음

## 🛠️ 작업 내용

- [ ] (서버에서 쓰는 함수가 클라이언트를 어떻게 받을지 — 예: 함수 안에서 직접 생성 / 인자로 주입)
- [ ] 위 3개 함수를 서버 클라이언트로 교체
- [ ] 서버 전용 파일에 `import "server-only"` 추가 검토

## ✅ 확인 방법

- [ ] `bun run build` 통과
- [ ] HSK 급수 목록, 급수별 단어 목록, 단어 상세 페이지가 정상 표시
