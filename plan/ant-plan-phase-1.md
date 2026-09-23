# Phase 1 — 필드 사냥 코어 루프

> 최초 작성일: 2026-09-23

**목표**: 폴더 없이 모험가가 필드에서 자동 전투하고 드랍을 얻는 루프

## 이 Phase에서 볼 문서

작업 전에 아래만 연다. 여기 없는 문서는 필요할 때만.

- [필드 사냥](ant-requirements#필드-사냥) FR-FH-001~003
- [모듈 경계](ant-architecture#모듈-경계) · [의존 방향](ant-architecture#의존-방향) · [초기화 순서](ant-architecture#초기화-순서-maints) · [난수](ant-architecture#난수)
- [게임 루프](ant-architecture#게임-루프) — 이 Phase는 `window` rAF만. PiP 전환·가시성 처리는 Phase 4
- [테스트 전략](ant-development-guidelines#테스트-전략)

## 착수 전 결정 (기본안)

요구사항 미결 두 건의 기본안이다. 1-3의 밸런스 테스트로 수치만 조정하고, 확정되면 [요구사항 미결 표](ant-requirements#필드-사냥)에서 지운다.

| 항목 | 기본안 |
|---|---|
| 스탯 | `{ hp, maxHp, atk, def, spd }`. `spd` = 초당 공격 횟수. 틱(100ms)마다 공격 게이지 `+= spd × 0.1`, 1 이상이면 공격하고 1을 뺀다 |
| 피해 | `max(1, atk − def)` |
| 웨이브 | 몬스터는 한 번에 1마리. 10마리 처치하면 다음 웨이브. 몬스터 `hp·atk·def` = 기본값 × `1.12^(wave − 1)`, `spd`는 고정 (속도까지 복리로 붙이면 난이도가 급격해짐) |
| 기본 수치 (1-3 밸런스 결과) | 모험가 `hp 60 / atk 7 / def 3 / spd 1`, 몬스터 `hp 8 / atk 2 / def 1 / spd 1`. 장비 없이 웨이브 7~8에서 정체 |
| 패배 | 모험가 HP 0 → 웨이브 −1(최소 1), 처치 수 0, HP 전부 회복 후 재개 |
| 드랍 | 처치마다 30% 확률로 아이템 1개. Phase 1 아이템은 `{ id, name, rarity: 'common', affixes: [] }` — 롤 규칙은 Phase 3 |
| 성장 | 레벨 없음. 강해지는 수단은 장비뿐 |

## 작업 항목

> 이 목록은 진행 추적기가 아니다 — 이슈·[진행 상태](progress) 참조. 항목 하나 = 이슈 하나.

1. **난수** — `src/sim/rng.ts`(mulberry32, `next()`·`int(a, b)`·`pick(arr)`, 상태 읽기/복원) + `rng.test.ts`: 같은 시드 같은 수열, 상태 복원 후 이어지는 수열 일치
2. **상태·전투** — `src/sim/state.ts`(`GameState`·`Stats`·`Item` 타입, `newGame(seed)`) + `src/sim/combat.ts`(`step(state)`: 공격 게이지·피해·처치·패배) + 테스트: 피해 공식, 패배 처리
3. **웨이브·드랍** — `src/sim/field.ts`(몬스터 생성·스케일링·웨이브 진행) + `src/sim/loot.ts`(Phase 1 최소 드랍) + 테스트. `src/sim/balance.test.ts`: 장비 없이 시뮬레이션하면 웨이브 5~8 사이에서 정체하는지 — 안 맞으면 기본값·배율 조정
4. **루프·렌더링** — `src/loop.ts`(고정 간격, [의사코드](ant-architecture#게임-루프) 그대로, `window.requestAnimationFrame`만) + `src/render/field.ts`(모험가·몬스터를 도형으로, HP 막대, 웨이브·처치 수 텍스트)
5. **인벤토리·조립** — `src/ui/inventory.ts`(드랍 목록 패널, 새 아이템 추가 시 갱신) + `inventory.test.ts`(jsdom: 렌더링, 목록 갱신) + `src/main.ts`(초기화 순서 1·3·4. 저장은 Phase 4라 항상 `newGame`)
6. **골든 패스** — `src/sim/golden.test.ts`: `newGame` → 3,000틱(5분) → 처치 ≥ 1, 드랍 ≥ 1, 웨이브 ≥ 2

## 완료 기준

- `npx tsc --noEmit`, `npm test`, `npm run build` 성공
- 브라우저에서 아무 입력 없이 전투 → 드랍이 반복되고 인벤토리에 쌓인다 (FR-FH-001, FR-FH-003)
- 웨이브가 오르고, 지면 한 웨이브 되돌아간다 (FR-FH-002)
