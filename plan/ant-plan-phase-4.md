# Phase 4 — 위젯·저장

> 최초 작성일: 2026-09-23

**목표**: PiP 위젯, 안 보이면 일시정지, 로컬 저장·복원

## 이 Phase에서 볼 문서

작업 전에 아래만 연다. 여기 없는 문서는 필요할 때만.

- [위젯과 진행 규칙](ant-requirements#위젯과-진행-규칙) FR-WG-001~003
- [저장](ant-requirements#저장) FR-SV-001~002
- [화면과 PiP 위젯](ant-architecture#화면과-pip-위젯)
- [게임 루프](ant-architecture#게임-루프)
- [저장 데이터](ant-architecture#저장-데이터)

## 착수 전 결정

- **위젯 크기·레이아웃** (요구사항 미결): 목업 1장으로 정한다. 기본안 — PiP 창 `360 × 240`, 위쪽 캔버스(전투 필드) `360 × 140`, 아래쪽 탭 3개(인벤토리·장비·던전). 확정값을 [아키텍처 화면 절](ant-architecture#화면과-pip-위젯)에 기록한다. itch.io 임베드 크기도 같은 값을 쓴다.

## 작업 항목

> 이 목록은 진행 추적기가 아니다 — 이슈·[진행 상태](progress) 참조. 항목 하나 = 이슈 하나.

1. **저장·복원** — `src/save/save.ts`(`saveGame`·`loadSave`·`migrations`, 실패 시 `game-ant:save.bak`) + 테스트: 왕복 저장, 구버전 마이그레이션, 깨진 JSON → 새 게임 + 백업. `main.ts`: 초기화 순서 2·5, 10초마다 저장 (FR-SV-001)
2. **가시성 처리** — `src/loop.ts`: `visibilitychange`로 다시 보이면 `last` 초기화, 숨을 때 저장. 루프가 `now`와 예약 함수를 주입받게 해서 테스트: 긴 공백 뒤 재개해도 틱이 몰아서 돌지 않는다 (FR-WG-002)
3. **PiP 위젯** — `src/pip.ts`(열기, 스타일 복제, `#app` 이동, `pagehide` 복귀) + `loop.ts` rAF 대상 전환 + PiP 버튼(`env.pip`일 때만) + jsdom 테스트: `env.pip`가 거짓이면 버튼 없음 (FR-WG-001, FR-WG-003)
4. **폴더 기억** — `src/save/handles.ts`(IndexedDB 래퍼) + 재스캔 권한 흐름(`queryPermission` → 클릭 안에서 `requestPermission`) (FR-SV-002). 잘라낼 수 있는 항목
5. **위젯 레이아웃** — 착수 전 결정의 크기로 CSS 정리. PiP 창과 탭 모드에서 같은 레이아웃
6. **픽셀 스킨** — CC0 스프라이트 시트 하나(예: Kenney 1-bit)를 `src/render/`에서 `drawImage`로 모험가·몬스터·보스에 입힌다. 이미지 로드 실패 시 기존 사각형으로 그린다. 크기는 5의 위젯 크기 기준. 라이선스 표기는 README. 잘라낼 수 있는 항목

## 완료 기준

- `npx tsc --noEmit`, `npm test`, `npm run build` 성공
- Chrome: PiP 창을 띄우고 다른 앱을 쓰는 동안 전투가 진행된다 (FR-WG-001)
- 다른 탭에 갔다 돌아오면 떠난 시점 상태 그대로다 (FR-WG-002)
- 탭을 닫았다 열면 닫기 직전 상태로 시작한다 (FR-SV-001)
- 재접속 후 폴더를 다시 고르지 않고 재스캔할 수 있다 (FR-SV-002, Chrome)
- Firefox: PiP 버튼 없이 탭 모드로 오류 없이 플레이된다 (FR-WG-003)
