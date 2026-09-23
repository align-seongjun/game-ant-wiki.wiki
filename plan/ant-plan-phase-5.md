# Phase 5 — 배포

> 최초 작성일: 2026-09-23

**목표**: 정식판(GitHub Pages)과 itch.io 데모를 공개하고 첫 릴리스 문서(patch-notes·QA)를 남김

## 이 Phase에서 볼 문서

작업 전에 아래만 연다. 여기 없는 문서는 필요할 때만.

- [개요 — 목표 조건](ant-requirements#목표-조건)
- [배포](ant-architecture#배포) · [iframe 축소 모드](ant-architecture#iframe-축소-모드)
- [ADR-004](ant-adr-004-itch-demo-same-build)

## 작업 항목

> 이 목록은 진행 추적기가 아니다 — 이슈·[진행 상태](progress) 참조. 항목 하나 = 이슈 하나.

1. **정식판 안내** — `src/ui/full-version-banner.ts`: `embedded`(`env.ts`)면 "PiP 위젯·폴더 기억은 정식판에서" + 정식판 링크(`target="_blank"`) + jsdom 테스트: embedded일 때만 렌더링
2. **itch.io 업로드** — 사용자가 itch.io에서 프로젝트 생성(종류 HTML, 브라우저 플레이, 임베드 크기는 Phase 4 값) 후 API 키 발급 → `gh secret set BUTLER_API_KEY --repo align-seongjun/game-ant-web`. `deploy.yml`에 butler 설치·`butler push dist align-seongjun/game-ant:html5` 추가. 잘라낼 수 있는 항목
3. **itch.io 실검증** — 데모 페이지에서 필드 사냥·샘플 던전·저장이 되는지, `webkitdirectory` 폴더 선택 창이 열리는지 확인. 결과를 [ADR-004 결과](ant-adr-004-itch-demo-same-build#결과)에 한 줄로 남긴다(열리지 않으면 데모에서 개척 버튼을 숨기는 후속 이슈)
4. **릴리스** — `patch-notes.md`에 `v0.1.0` 항목, `qa/ant-qa-v0.1.0.md`(정식판 Chrome·Firefox + itch.io 데모), `game-ant-web`에 태그 `v0.1.0`

## 완료 기준

- `npm test`, `npm run build` 성공, 배포 워크플로우 성공
- `https://align-seongjun.github.io/game-ant/`에서 Phase 1~4 완료 기준을 다시 확인
- itch.io 데모에서 필드 사냥과 샘플 던전이 플레이된다
- `patch-notes.md`와 QA 체크리스트가 짝으로 올라갔다
