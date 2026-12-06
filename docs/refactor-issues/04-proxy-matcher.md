---
제목: "[REFACTOR] proxy matcher에서 정적 파일 제외"
라벨: refactor, performance
이슈 번호: #
---

## 📝 작업 개요

- (모든 요청에 proxy가 실행되면 어떤 비용이 생기는지 본인 말로 — 힌트: 요청마다 `supabase.auth.getUser()`가 호출됨)

## 🔍 현재 상황

- `src/proxy.ts`의 `matcher: ["/:path*"]` → `_next/static`, 이미지, favicon 요청에도 실행됨
- 서버 클라이언트 생성 코드가 `src/lib/supabase/server.ts`와 거의 같은 내용으로 중복됨
  (proxy는 `request`/`response` 쿠키를 써야 해서 완전히 같지는 않음)

## 🛠️ 작업 내용

- [ ] `node_modules/next/dist/docs/`에서 이 버전의 proxy matcher 문법 확인
- [ ] matcher에서 정적 파일 경로 제외
- [ ] (proxy용 클라이언트 생성 코드를 `src/lib/supabase/proxy.ts` 같은 파일로 분리할지)
- [ ] (`"/login"`, `"/mypage"` 경로 문자열이 proxy·callback·컴포넌트 여러 곳에 흩어져 있음 — 상수로 모을지)

## ✅ 확인 방법

- [ ] 로그아웃 상태로 `/mypage` 접근 → 로그인 페이지로 이동
- [ ] 로그인 상태로 로그인 페이지 접근 → 홈으로 이동
- [ ] 이미지, 폰트가 정상 로드
