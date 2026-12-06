---
제목: "[REFACTOR] components/ui에서 shadcn과 기능 컴포넌트 분리"
라벨: refactor
이슈 번호: #
---

## 📝 작업 개요

- (왜 나누는지 본인 말로 — 힌트: shadcn CLI가 `components/ui`에 파일을 추가·덮어씀)

## 🔍 현재 상황

- shadcn 컴포넌트: `button.tsx`, `select.tsx`, `alert-dialog.tsx`
- 그 외 22개 기능·레이아웃 컴포넌트가 같은 폴더에 있음

## 🛠️ 작업 내용

- [ ] 폴더 구조 정하기 (예시, 직접 조정)
  - `components/ui/` — shadcn만
  - `components/layout/` — Header, Footer, Sidebar 계열, DarkMode
  - `components/word/` — TodayWord, TodayWordSwiper, SaveWordBtn, SoundButton, MovetoWordDetails, HskLevelWords, HskLevelCardList
  - `components/common/` — ConfirmModal, LoadingSpinner, Pagination, BackButton, SearchModal, UserGuide
- [ ] import 경로 일괄 수정
- [ ] 8번 이슈(파일명 정리)와 같이 진행할지 결정

## ✅ 확인 방법

- [ ] `bun run build` 통과
- [ ] 주요 페이지 화면이 이전과 같음
