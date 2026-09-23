# ant — 아키텍처

> 최초 작성일: 2026-09-23
> **참조 문서** — 지금 Phase 계획의 "이 Phase에서 볼 문서"가 가리키는 절만 연다. 결정 이유는 [ADR](adr-index).

**목차**: [기술 스택](#기술-스택) · [배포](#배포) · [화면과 PiP 위젯](#화면과-pip-위젯) · [게임 루프](#게임-루프) · [폴더 스캔과 Tier 정규화](#폴더-스캔과-tier-정규화) · [저장 데이터](#저장-데이터)

---

## 기술 스택

> 결정: [ADR-001](ant-adr-001-tech-stack)

| 항목 | 선택 |
|---|---|
| 언어 | TypeScript |
| 빌드 | Vite |
| 테스트 | Vitest (DOM UI는 파일 단위 `// @vitest-environment jsdom`) |
| 렌더링 | 전투 필드 = Canvas 2D, 메뉴(인벤토리·장비·던전 목록) = DOM |
| 런타임 의존성 | 없음. 난수·IndexedDB 래퍼도 직접 작성 |

디렉토리 구조는 [개발 계획](ant-plan#패키지디렉토리-구조).

### 모듈 경계

| 모듈 | 역할 | DOM·브라우저 API |
|---|---|---|
| `sim/` | 전투·웨이브·던전 생성·드랍 롤·난수. `GameState`를 제자리에서 갱신한다(복사하지 않는다) | 쓰지 않는다 — Node에서 테스트 가능해야 한다 |
| `scan/` | 폴더 → `FolderMeta`(집계값) 변환, Tier·시그니처 계산 | 폴더 API는 `scan.ts`에만 |
| `render/` | `GameState`를 읽어 캔버스에 그린다. 상태를 바꾸지 않는다 | Canvas |
| `ui/` | DOM 패널. 유저 입력을 콜백으로 올린다 | DOM |
| `save/` | localStorage 저장·마이그레이션, IndexedDB 폴더 핸들 | Storage |
| `loop.ts`·`pip.ts`·`main.ts` | 루프 구동, PiP 창 전환, 조립 | 전부 |

### 의존 방향

```
main ─▶ env, save, ui, render, loop, pip
loop ─▶ sim, render          ui ─▶ sim (액션 함수), scan
scan ─▶ env                  save ─▶ sim (타입만)
sim  ─▶ (없음)
```

`sim/`은 아무것도 import하지 않는다(자기 안의 모듈만). UI는 상태를 직접 고치지 않고 `sim/`의 액션 함수(`equip(state, itemId)` 등)를 부른다. 상태 소유자는 `main.ts`가 만든 `GameState` 객체 하나다.

### 초기화 순서 (`main.ts`)

1. `env` 평가 (import 시점)
2. `loadSave()` → 있으면 복원, 없거나 실패하면 `newGame(seed)` ([저장 데이터](#저장-데이터))
3. `#app` 구성: 캔버스 + DOM 패널 생성, UI 콜백을 `sim/` 액션에 연결
4. `startLoop(state)` ([게임 루프](#게임-루프))
5. `visibilitychange`·`pagehide`에 저장 등록

폴더 핸들(IndexedDB)은 기동 때 읽지 않는다 — 유저가 재스캔을 누를 때 해당 던전 것만 연다.

### 난수

`sim/rng.ts`에 시드를 받는 PRNG(mulberry32) 하나를 둔다. `Math.random`은 쓰지 않는다 — 같은 폴더가 같은 던전을 만들어야 하고([FR-FD-004](ant-requirements#fr-fd-004-매핑-규칙)), 테스트가 결정적이어야 한다.

- 필드 드랍·전투: 게임 전체 RNG 하나. 상태(32bit 정수)를 저장 데이터에 포함한다.
- 던전 생성: 폴더 [시그니처](#시그니처)를 시드로 새 RNG를 만든다.

---

## 배포

> 결정: [ADR-002](ant-adr-002-deploy-repo) · [ADR-004](ant-adr-004-itch-demo-same-build)

**같은 빌드를 두 곳에 올린다** — 정식판은 GitHub Pages, 데모는 itch.io. GitHub 무료 요금제는 private 레포에서 Pages를 쓸 수 없어서 코드와 공개 사이트를 레포 두 개로 나눈다.

| 레포 | 공개 | 내용 |
|---|---|---|
| `game-ant-web` | private | 소스 코드. 이슈·PR·Actions가 여기서 돈다 |
| `game-ant` | public | 빌드 결과물(`dist/`)만. `gh-pages` 브랜치에서 Pages 서빙 |

| 배포처 | URL | 창 |
|---|---|---|
| 정식판 (GitHub Pages) | `https://github.seongjun.me/game-ant/` (계정 사용자 사이트의 커스텀 도메인. `align-seongjun.github.io/game-ant/`는 여기로 301) | 최상위 창 — 모든 기능 |
| 데모 (itch.io) | `https://align-seongjun.itch.io/game-ant` | itch.io 페이지 안 iframe — [축소 모드](#iframe-축소-모드) |

### 파이프라인

`game-ant-web`의 `main`에 push되면 `.github/workflows/deploy.yml`이:

1. `npm ci` → `npm test` → `npm run build`
2. `peaceiris/actions-gh-pages`의 `external_repository: align-seongjun/game-ant`로 `dist/`를 `game-ant`의 `gh-pages`에 push
3. butler를 내려받아 `butler push dist align-seongjun/game-ant:html5` — Actions secret `BUTLER_API_KEY`

- 인증: SSH deploy key. 공개키는 `game-ant`에 **쓰기 권한** deploy key로, 비밀키는 `game-ant-web`의 Actions secret `DEPLOY_KEY`로 등록한다. 개인 토큰(PAT)은 쓰지 않는다 — 한 레포에만 권한이 걸리게.
- Vite `base: './'` — 상대 경로로 빌드해 Pages 하위 경로와 itch.io 양쪽에서 같은 빌드가 돈다. 라우팅이 없는 단일 페이지라 가능하다.
- itch.io 프로젝트는 사용자가 웹에서 1회 만든다(종류 HTML, "브라우저에서 플레이"). 임베드 크기는 위젯 레이아웃과 함께 Phase 4에서 정한다.
- 공개 레포에 올라가는 것은 번들된 JS뿐이다. 소스맵은 만들지 않는다(`build.sourcemap: false`, Vite 기본값).

---

## 화면과 PiP 위젯

화면 전체를 루트 요소 하나(`#app`)에 담는다. 그 안에 캔버스(전투 필드)와 DOM 패널이 있다.

### PiP 전환 ([FR-WG-001](ant-requirements#fr-wg-001-pip-위젯))

1. `documentPictureInPicture.requestWindow({ width, height })` — 유저 클릭 핸들러 안에서만 호출 가능
2. 원래 문서의 `<style>`·`<link rel=stylesheet>`를 PiP 문서 `<head>`에 복제
3. `pipWindow.document.body.append(#app)` — 요소를 **옮긴다**. 캔버스 컨텍스트와 이벤트 리스너가 그대로 유지된다
4. PiP 창의 `pagehide`에서 `#app`을 원래 문서로 되돌린다

미지원 환경(`!env.pip` — 아래 [iframe 축소 모드](#iframe-축소-모드))에서는 PiP 버튼을 렌더링하지 않는다([FR-WG-003](ant-requirements#fr-wg-003-pip-미지원-브라우저)).

### iframe 축소 모드

> 결정: [ADR-004](ant-adr-004-itch-demo-same-build)

itch.io는 게임을 출처가 다른 iframe에서 돌린다. 그 안에서는 Document PiP(`NotAllowedError`)와 `showDirectoryPicker`(`SecurityError`)가 막힌다. 기능 감지를 `env.ts` 한 곳에 모은다.

```ts
export const embedded = window.self !== window.top
export const env = {
  pip: !embedded && 'documentPictureInPicture' in window,
  dirPicker: !embedded && 'showDirectoryPicker' in window,
}
```

- 다른 모듈은 `'… in window'`를 직접 검사하지 않고 `env`만 본다 — iframe 조건을 빠뜨리면 버튼은 보이는데 누르면 예외가 난다.
- `embedded`면 화면에 정식판 링크("PiP 위젯·폴더 기억은 정식판에서")를 보여준다.

위젯 크기·레이아웃은 요구사항 미결 — Phase 4 착수 전 목업으로 정한다.

---

## 게임 루프

`loop.ts`. 시뮬레이션은 고정 간격, 렌더링은 프레임마다.

```
TICK_MS = 100
frame(now):
  acc += min(now - last, 1000)   // 한 프레임 최대 1초분만 따라잡는다
  last = now
  while acc >= TICK_MS: sim.step(state); acc -= TICK_MS
  render(state)
  schedule(frame)
```

### 어느 창의 rAF로 도는가

`requestAnimationFrame`은 문서마다 따로 돈다. 원래 탭이 숨으면 그 탭의 rAF는 멈추므로, **PiP 창이 열려 있으면 `pipWindow.requestAnimationFrame`으로, 아니면 `window.requestAnimationFrame`으로** 다음 프레임을 예약한다. 전환 시점(PiP 열림·닫힘)에 예약 대상을 바꾼다. `setInterval`·`setTimeout`은 쓰지 않는다.

### 일시정지·재개 ([FR-WG-002](ant-requirements#fr-wg-002-안-보이면-일시정지))

- 진행 조건: `PiP 창이 열려 있음 || document.visibilityState === 'visible'`
- 조건이 거짓이 되면 rAF가 알아서 멈춘다(숨은 문서는 rAF를 호출하지 않는다). 별도 정지 코드는 필요 없다.
- `visibilitychange`로 다시 보이게 되면 `last = performance.now()`로 초기화해 **멈춘 시간을 버린다**. 위 `min(…, 1000)`은 초기화가 빠진 경우의 안전망이다.
- 숨을 때 한 번 저장한다([저장 데이터](#저장-데이터)).

---

## 폴더 스캔과 Tier 정규화

`scan/`. 결과는 파일 경로가 아니라 **집계값**(`FolderMeta`)이다 — 경로·파일명은 저장하지 않는다.

### 분기

| 조건 | 방법 | 핸들 저장 | 재스캔 |
|---|---|---|---|
| `env.dirPicker` | `showDirectoryPicker({ mode: 'read' })` → `entries()` 재귀 순회 | 가능 ([FR-SV-002](ant-requirements#fr-sv-002-승인한-폴더-기억)) | 버튼 한 번 |
| 그 외 | `<input type="file" webkitdirectory>` → `FileList`의 `webkitRelativePath` | 불가 | 폴더를 다시 골라야 함 |

- 파일 메타데이터는 `handle.getFile()`이 돌려주는 `File`의 `name`·`size`·`lastModified`만 읽는다. `text()`·`arrayBuffer()`·`stream()`·`slice()`는 호출하지 않는다([FR-PV-002](ant-requirements#fr-pv-002-내용-미열람)) — [개발 가이드라인](ant-development-guidelines#테스트-전략)의 정적 검사로 막는다.
- 순회 상한: 파일 50,000개. 넘으면 거기서 멈추고 그때까지의 값으로 계산한다(Tier 최대값에 이미 도달하므로 결과는 같다). 순회는 `await`마다 양보하므로 UI가 멈추지 않는다.

### `FolderMeta`

| 필드 | 값 | 던전 매핑 ([FR-FD-004](ant-requirements#fr-fd-004-매핑-규칙)) |
|---|---|---|
| `subdirCount` | 하위 폴더 수(재귀) | 구역·방 수 |
| `fileCount` | 파일 수(재귀) | 몬스터 수 |
| `totalBytes` | 크기 합 | 몬스터 강함·보스 |
| `extCounts` | `{ 확장자: 개수 }` | 몬스터·아이템 타입 |
| `newestModified` | 가장 최근 `lastModified` | 활성 던전 |
| `maxDepth` | 최대 깊이 | 던전 레벨 |
| `signature` | 아래 | 변경 감지·던전 시드 |

### 샘플 던전 ([FR-FD-006](ant-requirements#fr-fd-006-샘플-던전))

`sim/sample-dungeons.ts`에 `FolderMeta` 상수 3개(예: 문서·사진·다운로드 성격). 폴더 스캔 없이 같은 던전 생성 경로를 탄다. 저장하지 않는다 — 코드 상수라 항상 목록에 있다. 수치는 확장자 매핑·Tier 경계가 정해지는 Phase 2에서 정한다.

### Tier

속성마다 따로 계산한다.

```
tier(x) = clamp(1 + floor(log10(x + 1) * SCALE), 1, TIER_MAX)
```

`TIER_MAX = 5`로 시작한다. `SCALE`과 속성별 경계값은 요구사항 미결 — 실제 폴더 몇 개로 분포를 재서 Phase 2에서 정한다. 빈 폴더(x=0)는 Tier 1이다.

활성 던전: `now - newestModified < 7일`.

### 시그니처

모든 파일의 `상대경로|size|lastModified`를 정렬해 이어 붙이고 32bit 해시(FNV-1a)를 낸다.

- 같은 폴더 → 같은 시그니처 → 같은 시드 → 같은 던전 (FR-FD-004 결정성)
- 파일 추가·삭제·수정 → 시그니처가 바뀜 → 리롤 ([FR-FD-005](ant-requirements#fr-fd-005-내용-변경-시-리롤))
- 브라우저는 폴더 자체의 수정일을 주지 않으므로 이 값이 변경 감지의 유일한 기준이다.
- 상대경로는 해시 입력으로만 쓰고 저장하지 않는다.

---

## 저장 데이터

`save/`. 서버 없음.

### 게임 상태 — localStorage

키 `game-ant:save`, 값은 JSON 하나. 접두어는 itch.io의 모든 게임이 같은 출처를 쓰기 때문이다([ADR-004](ant-adr-004-itch-demo-same-build)).

```ts
{
  version: 1,
  rng: number,              // 게임 RNG 상태
  wave: number,
  adventurer: { hp, stats },   // 레벨 없음 — 성장은 장비로만
  equipment: { [slot]: Item },
  inventory: Item[],
  dungeons: {
    id: string,             // 등록 순 고유값
    name: string,           // 폴더 이름 (최상위만)
    meta: FolderMeta,       // 집계값만, 경로 없음
    hasHandle: boolean
  }[]
}
```

- 저장 시점: 시뮬레이션 10초마다 + 문서가 숨을 때(`visibilitychange` → hidden) + `pagehide`.
- 버전: 로드 시 `version`이 현재보다 낮으면 `migrations[v]`를 차례로 적용한다. 높거나 파싱 실패면 새 게임으로 시작하고 원본을 `game-ant:save.bak`에 남긴다(데이터를 조용히 버리지 않는다).

### 폴더 핸들 — IndexedDB

localStorage는 `FileSystemDirectoryHandle`을 담을 수 없다.

- DB `game-ant`, 스토어 `handles`, 키 = 던전 `id`, 값 = 핸들. IndexedDB API를 직접 쓰는 30줄 안쪽 래퍼(`save/handles.ts`).
- 재접속 후 재스캔: `handle.queryPermission({ mode: 'read' })`가 `'granted'`면 바로 순회, `'prompt'`면 유저 클릭 안에서 `requestPermission`을 부른다(브라우저가 제스처를 요구한다).
- `webkitdirectory`로 등록한 던전은 `hasHandle: false` — 목록과 마지막 `meta`는 남고, 재스캔할 때만 폴더를 다시 고른다.
