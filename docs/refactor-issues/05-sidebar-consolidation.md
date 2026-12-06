---
제목: "[REFACTOR] 사이드바 컴포넌트 6개를 하나로 통합"
라벨: refactor
이슈 번호: #
---

## 📝 작업 개요

- (중복 코드가 어떤 문제를 만드는지 본인 말로 — 예: 다크모드 활성 색이 Main은 `blue-600/60`, Mypage는 `blue-800`으로 이미 달라져 있음)

## 🔍 현재 상황

| 파일 | 역할 |
| --- | --- |
| `Sidebar.tsx` | 경로에 따라 Main/Mypage 선택 (데스크톱) |
| `SidebarMobile.tsx` | 경로에 따라 Main/Mypage 선택 (모바일) |
| `MainSidebar.tsx` | 메인 메뉴 + 로그인/로그아웃 (데스크톱) |
| `MainMobileSidebar.tsx` | 메인 메뉴 (모바일) |
| `MypageSidebar.tsx` | 마이페이지 메뉴 (데스크톱) |
| `MypageMobileSidebar.tsx` | 마이페이지 메뉴 (모바일) |

- 활성 메뉴 판단, 로그인 필요 메뉴 처리, 메뉴 렌더링 로직이 반복됨
- 접근성 속성이 파일마다 다름 (`aria-current`, `aria-label` 위치가 제각각)

## 🛠️ 작업 내용

- [ ] (props 설계 — 예: `menus`, `variant: "desktop" | "mobile"`)
- [ ] 공통 로직을 훅으로 분리 (예: `useSidebarNavigation`)
- [ ] 페이지 이동 메뉴는 `button + router.push` 대신 `Link`로 바꿀지 검토
- [ ] 접근성 속성 통일

## ✅ 확인 방법

- [ ] 데스크톱·모바일, 메인·마이페이지 4가지 조합에서 활성 메뉴 표시가 이전과 같음
- [ ] 로그아웃 상태에서 로그인 필요 메뉴 클릭 → 로그인 모달
- [ ] 키보드 Tab만으로 메뉴 이동 가능
