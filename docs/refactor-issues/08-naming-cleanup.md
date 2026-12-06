---
제목: "[CHORE] 파일명 오타·대소문자 통일 및 console.log 제거"
라벨: chore
이슈 번호: #
---

## 📝 작업 개요

- (이름 규칙을 어떻게 정할지 본인 말로 — 예: 컴포넌트는 PascalCase, 훅은 useCamelCase)

## 🔍 현재 상황

파일명 오타

| 현재 | 수정 |
| --- | --- |
| `search/components/SearchConternt.tsx` | `SearchContent.tsx` |
| `components/ui/UserGuilde.tsx` | `UserGuide.tsx` |
| `components/ui/UserGuildeInfo.tsx` | `UserGuideInfo.tsx` |
| `settings/components/DeleteAccoutSection.tsx` | `DeleteAccountSection.tsx` |
| `MypageMobileSidebar.tsx`의 컴포넌트명 `MypageMoblileSidebar` | `MypageMobileSidebar` |

대소문자 혼용

| 현재 | 수정 |
| --- | --- |
| `hooks/useMywords.ts` | `useMyWords.ts` |
| `hooks/useMysentences.ts` | `useMySentences.ts` |
| `api/updateMysentence.ts` | `updateMySentence.ts` |
| `mySentence/components/mySentenceCard.tsx` | `MySentenceCard.tsx` |
| `hooks/useUpdateUserlevel.ts` | `useUpdateUserLevel.ts` |

함수명과 파일명 불일치

- `getIsSavedWord.ts` 파일 안의 함수명이 `getIsSaveWord`

남아 있는 console.log

- `mypage/mySentence/components/mySentenceCard.tsx:41`
- `app/api/checkNickname.ts:24`
- `app/api/fetchSearchWord.ts:34`
- `app/api/getMyWords.ts:60`
- `(auth)/components/LoginForm.tsx:58`
- `(auth)/components/ForgotPasswordAuthForm.tsx:26`

## 🛠️ 작업 내용

- [ ] 파일명 변경은 `git mv`로 (대소문자만 바뀌는 파일은 macOS에서 인식이 안 될 수 있음 — 두 단계로 이름 변경)
- [ ] import 경로 일괄 수정
- [ ] 디버깅용 console.log 삭제, 에러 로그는 (어떻게 남길지 결정)

## ✅ 확인 방법

- [ ] `bun run build`, `bun run lint` 통과
