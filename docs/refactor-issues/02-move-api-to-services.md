---
제목: "[REFACTOR] src/app/api의 Supabase 함수를 services 폴더로 이동"
라벨: refactor
이슈 번호: #
---

## 📝 작업 개요

- (왜 옮겨야 하는지 본인 말로 — 힌트: App Router에서 `app/api` 폴더가 보통 무엇을 위한 자리인지)

## 🔍 현재 상황

- `src/app/api/`에 Supabase를 직접 호출하는 함수 파일 31개가 있음
- 실제 라우트 핸들러는 `src/app/api/account/delete/route.ts` 하나뿐인데 같은 폴더에 섞여 있음

## 🛠️ 작업 내용

- [ ] 도메인별 폴더로 나누기 (예시, 직접 조정)
  - `services/words/` — fetchAllHskLevelWords, fetchHskLevelCounts, fetchHskWordDetail, fetchMainLevelWord, fetchSearchWord, fetchTodayWords
  - `services/my-words/` — getMyWords, getMyWordCount, getIsSavedWord, saveWord, deleteMyWord
  - `services/sentences/` — getMySentences, getMySentenceCount, createUserExamples, updateMysentence, deleteMySentence
  - `services/user/` — fetchUser, getUserProfile, createUser, checkNickname, updateUserProfile, updateUserLevel, updateUserEmail, syncUserEmail, uploadProfileImage, deleteAccount
  - `services/auth/` — login, loginWithGoogle, logout, signup, resetUserPassword, updateUserPassword
- [ ] `src/app/api/`에는 `account/delete/route.ts`만 남기기
- [ ] import 경로 일괄 수정
- [ ] (함수명 규칙을 하나로 통일할지 — `fetch*` / `get*` 혼용 중. 8번 이슈와 같이 할지 결정)

## ✅ 확인 방법

- [ ] `bun run build` 통과
- [ ] 로그인, 단어 저장, 예문 작성, 회원 탈퇴가 이전과 똑같이 동작
