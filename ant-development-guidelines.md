# ant — 개발 가이드라인

> 최초 작성일: 2026-09-23
> **참조 문서** — 커밋·브랜치 등 전역 규칙은 재진술하지 않는다. 이 프로젝트만의 예외·규칙만 적는다.

## 테스트 전략

| 대상 | 방법 | 환경 |
|---|---|---|
| `sim/`·`scan/tier.ts`·`scan/signature.ts`·`save/save.ts`(마이그레이션) | Vitest 유닛 테스트. 시드를 고정해 결정적으로 | node (기본) |
| `ui/` DOM 패널 | 렌더링 결과 + 클릭→콜백 테스트. 없으면 미완료 (`vitest-dom-testing` 스킬) | 파일 맨 위 `// @vitest-environment jsdom` |
| `render/` 캔버스 | 자동 테스트 안 함. 상태를 읽기만 하므로 로직을 두지 않는다 | — |
| 폴더 선택 창·PiP·IndexedDB 권한 | 브라우저 수동 확인. 릴리스 [QA 체크리스트](qa-index)에 항목으로 | Chrome + Firefox |

### 골든 패스

`sim/` 통합 테스트 하나로 "새 게임 → N틱 진행 → 드랍 획득 → 장착 → 스탯 반영"을 끝까지 돌린다. 폴더 던전이 생기면 가짜 `FolderMeta`로 "등록 → 입장 → 던전 드랍"까지 늘린다. 브라우저 API가 끼는 구간만 수동 확인으로 남긴다.

### 프라이버시 정적 검사 ([FR-PV-002](ant-requirements#fr-pv-002-내용-미열람))

`scan/` 아래 소스에 `.text(`·`.arrayBuffer(`·`.stream(`·`.slice(` 호출이 없는지 파일을 읽어 검사하는 테스트를 하나 둔다. CI(`npm test`)에서 같이 돈다.

### 검증 명령

- 커밋 단위: `npx vitest run <해당 파일>` + `npx tsc --noEmit`
- 기능 완성 단위: `npm test` + `npm run build` (플랫폼은 웹 하나)
