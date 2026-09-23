# ant — 개발 계획

> 최초 작성일: 2026-09-23
> 전체 일정: 2주 안에 배포까지 ([목표 조건](ant-requirements#목표-조건)). 현재 Phase는 [진행 상태](progress)가 알려준다.

## Phase 목록

| Phase | 제목 | 목표 |
|---|---|---|
| 0 | [프로젝트 셋업](ant-plan-phase-0) | `game-ant-web` 레포와 빌드·배포 파이프라인을 만들어 빈 페이지가 배포되는 상태 |
| 1 | [필드 사냥 코어 루프](ant-plan-phase-1) | 폴더 없이 모험가가 필드에서 자동 전투하고 드랍을 얻는 루프 |
| 2 | [폴더 던전](ant-plan-phase-2) | 폴더를 승인하면 메타데이터로 던전이 생성되고 입장할 수 있는 상태 |
| 3 | [절차적 드랍·장비](ant-plan-phase-3) | Tier·확장자 구성비로 아이템을 롤하고 장착해 전투에 반영 |
| 4 | [위젯·저장](ant-plan-phase-4) | PiP 위젯, 안 보이면 일시정지, 로컬 저장·복원 |
| 5 | [배포](ant-plan-phase-5) | 공개 URL에 배포하고 첫 릴리스 문서(patch-notes·QA)를 남김 |

## 주요 기술 리스크

| 리스크 | 내용 | 대응 |
|---|---|---|
| 브라우저 지원 | 폴더 선택 API·Document PiP 모두 Chromium 전용 | 폴더는 `webkitdirectory` 대체, PiP는 탭 모드 ([요구사항](ant-requirements#위젯과-진행-규칙)) |
| 2주 일정 | 솔로·에셋 없음 | Phase 1만으로 플레이 가능한 상태를 먼저 만들고, 이후 Phase는 잘라낼 수 있게 순서 배치 |

## 패키지·디렉토리 구조

> TODO: [기술 스택](ant-architecture#기술-스택) 확정 후 작성
