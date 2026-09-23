# Phase 2 — 폴더 던전

> 최초 작성일: 2026-09-23

**목표**: 폴더를 승인하면 메타데이터로 던전이 생성되고 입장할 수 있는 상태

## 이 Phase에서 볼 문서

작업 전에 아래만 연다. 여기 없는 문서는 필요할 때만.

- [폴더 인스턴스 던전](ant-requirements#폴더-인스턴스-던전) FR-FD-001~006
- [프라이버시와 권한](ant-requirements#프라이버시와-권한) FR-PV-001~004
- [폴더 스캔과 Tier 정규화](ant-architecture#폴더-스캔과-tier-정규화)
- [iframe 축소 모드](ant-architecture#iframe-축소-모드) — `env.ts`는 이 Phase에서 만든다

## 착수 전 결정 (기본안)

요구사항 미결(Tier 경계, 확장자 카테고리)과 던전 수치의 기본안이다. 실제 폴더 3~5개(빈 폴더·문서·사진·다운로드·코드 레포)의 `FolderMeta`를 2-2의 집계 함수로 뽑아 경계를 조정하고, 확정값을 [아키텍처 Tier 절](ant-architecture#tier)과 [요구사항 미결 표](ant-requirements#폴더-인스턴스-던전)에 반영한 뒤 2-4에 착수한다.

| 항목 | 기본안 |
|---|---|
| Tier | `TIER_MAX = 5`, `SCALE = 1.2` (파일 1개 → 1, 10개 → 2, 100개 → 3, 1,000개 → 4, 10,000개 이상 → 5). `totalBytes`는 MB 단위로 넣는다 |
| 확장자 카테고리 → 베이스 타입 | 문서(`pdf doc docx txt md hwp`) → 스크롤류 / 이미지(`jpg jpeg png gif webp heic`) → 장신구류 / 실행·압축(`exe dmg app zip 7z`) → 중장갑류 / 그 외 → 무기류 |
| 방 수 | `2 + Tier(subdirCount)` |
| 방마다 몬스터 수 | `Tier(fileCount)` |
| 몬스터 강함 | 필드 웨이브 `5 × Tier(totalBytes) + Tier(maxDepth)` 몬스터와 같은 스탯 |
| 보스 | `Tier(totalBytes) ≥ 4`면 마지막 방에 보스(스탯 ×3) |
| 활성 던전 | 몬스터 스탯 ×1.2, 드랍 확률 ×1.5 |
| 종료 | 마지막 방 클리어 또는 패배 → 필드로 복귀. 패배해도 던전은 남는다 |

## 작업 항목

> 이 목록은 진행 추적기가 아니다 — 이슈·[진행 상태](progress) 참조. 항목 하나 = 이슈 하나.

1. **Tier·시그니처** — `src/scan/tier.ts`(`tier(x)`, `isActive(newestModified, now)`) + `src/scan/signature.ts`(FNV-1a) + 테스트: 빈 폴더 Tier 1, 1억 개도 `TIER_MAX`, 같은 입력 같은 시그니처, 항목 하나 바뀌면 다른 시그니처
2. **스캔** — `src/env.ts` + `src/scan/scan.ts`. 브라우저 순회(두 경로)는 `{ path, size, lastModified }[]`만 모으고, 집계는 순수 함수 `aggregate(entries) → FolderMeta`로 분리해 테스트한다. 순회 상한 50,000. `src/scan/privacy.test.ts`: `scan/` 소스에 `.text(`·`.arrayBuffer(`·`.stream(`·`.slice(` 없음
3. **던전 생성** — `src/sim/dungeon.ts`(`createDungeon(meta)`: 시그니처를 시드로 방·몬스터·보스 결정) + `src/sim/sample-dungeons.ts`(상수 3개) + 테스트: 같은 `meta` 같은 던전, 샘플 3개 모두 생성
4. **던전 진행** — `src/sim/field.ts`·`combat.ts`에 "필드 / 던전 안" 위치 추가: 입장, 방 순회, 보스, 클리어·패배 시 필드 복귀 + 테스트. `golden.test.ts` 확장: 가짜 `FolderMeta` 등록 → 입장 → 클리어 → 복귀
5. **던전 목록 UI** — `src/ui/dungeons.ts`(샘플 표시, 개척 버튼, 입장, 재스캔 → 시그니처가 다르면 리롤) + `src/ui/privacy-notice.ts`(첫 개척 전 1회, FR-PV-004) + jsdom 테스트: 목록 렌더링, 입장·개척 클릭 → 콜백
6. **던전 렌더링** — `src/render/field.ts`: 던전 안이면 던전 이름·방 번호·보스 표시

## 완료 기준

- `npx tsc --noEmit`, `npm test`, `npm run build` 성공
- Chrome: 실제 폴더를 개척 → 목록에 추가 → 입장 → 클리어 후 필드 복귀 (FR-FD-001, 004)
- Firefox: `webkitdirectory` 경로로 같은 흐름
- 폴더에 파일을 하나 추가하고 재스캔하면 던전이 리롤된다 (FR-FD-005)
- 새 게임에서 샘플 던전 3개에 입장할 수 있다 (FR-FD-006)
- 폴더 권한 요청이 읽기 모드다 (FR-PV-001)
