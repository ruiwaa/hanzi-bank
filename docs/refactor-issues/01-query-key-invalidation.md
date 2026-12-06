---
제목: "[FIX] 단어·예문 변경 후 목록과 개수가 갱신되지 않는 문제"
라벨: bug
이슈 번호: #
---

## 📝 문제 상황

- (어떤 동작을 했을 때 화면이 어떻게 됐는지 — 예: 내 단어에서 삭제 버튼을 눌렀는데 …)

## 🔍 원인

- (왜 갱신이 안 되는지 본인 말로 — 힌트: `invalidateQueries`는 쿼리 키를 앞에서부터 한 칸씩 비교함)

관련 파일

| 파일 | 현재 코드 |
| --- | --- |
| `src/hooks/useMywords.ts` | 쿼리 키 `["myWords", params]` (두 번째 자리가 객체) |
| `src/hooks/useDeleteMyWord.ts` | `["myWords", variables.userId]` 무효화 (두 번째 자리가 문자열), `myWordCount` 무효화 없음 |
| `src/hooks/useDeleteMySentence.ts` | `mySentenceCount` 무효화 없음 |
| `src/hooks/useCreateUserExamples.ts` | `mySentences`, `mySentenceCount` 무효화 없음 |

## 🛠️ 해결 방법

- [ ] (쿼리 키를 한곳에서 관리하는 방법 — 예: `src/lib/queryKeys.ts` 팩토리)
- [ ] (각 mutation이 성공했을 때 무효화해야 하는 쿼리 목록)
- [ ] 모든 훅의 문자열 쿼리 키를 팩토리로 교체

## ✅ 확인 방법

- [ ] 단어 저장 → 저장 개수가 바로 바뀐다
- [ ] 단어 삭제 → 내 단어 목록과 저장 개수가 바로 바뀐다
- [ ] 예문 작성 → 내 예문 목록과 예문 개수가 바로 바뀐다
- [ ] 예문 수정·삭제 → 내 예문 목록과 예문 개수가 바로 바뀐다
