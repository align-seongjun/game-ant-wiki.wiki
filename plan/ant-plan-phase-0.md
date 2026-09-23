# Phase 0 — 프로젝트 셋업

> 최초 작성일: 2026-09-23

**목표**: `game-ant-web` 레포와 빌드·배포 파이프라인을 만들어 빈 페이지가 배포되는 상태

## 이 Phase에서 볼 문서

작업 전에 아래만 연다. 여기 없는 문서는 필요할 때만.

- [기술 스택](ant-architecture#기술-스택)
- [배포](ant-architecture#배포)
- [패키지·디렉토리 구조](ant-plan#패키지디렉토리-구조)
- [테스트 전략](ant-development-guidelines#테스트-전략)

## 작업 항목

> 이 목록은 진행 추적기가 아니다 — [진행 상태](progress) 참조. Phase 0은 코드 레포가 생기기 전 셋업이라 **이슈로 옮기지 않는다**(`project-bootstrap-order.md` 5번).

1. **프로젝트 CLAUDE.md** — `08-game-ant/CLAUDE.md`. 섹션 0이 위키 [Home](Home)·[진행 상태](progress)를 가리킨다. 이슈 워크플로우 절은 3번에서 추가한다.
2. **코드 로컬 스캐폴드** — `08-game-ant/game-ant-web/`
   - `npm create vite@latest game-ant-web -- --template vanilla-ts`, 템플릿 예제(`counter.ts`, 로고, 예제 CSS) 삭제, `<title>ant</title>`
   - `vite.config.ts`: `base: './'`
   - `npm i -D vitest jsdom`, `package.json` scripts: `"test": "vitest run --passWithNoTests"`, `"build": "tsc && vite build"`(템플릿 기본)
   - 첫 커밋만 `main`에 — `git config hooks.allowMainCommit true`로 허용 후 커밋하고 바로 `--unset`
3. **GitHub 연동** — `github-project-bootstrap` 스킬. 레포 셋: `game-ant-web`(private), `game-ant-wiki`(public, README만 두고 Wiki 탭에 이 위키 push), `game-ant`(public, 배포물). Phase 1~5를 마일스톤·이슈로, Projects 보드
4. **배포 파이프라인** — `chore/deploy-pipeline` 브랜치 → PR
   - deploy key: `ssh-keygen -t ed25519 -N '' -f /tmp/game-ant-deploy` → `gh repo deploy-key add /tmp/game-ant-deploy.pub --repo align-seongjun/game-ant --allow-write --title actions` → `gh secret set DEPLOY_KEY --repo align-seongjun/game-ant-web < /tmp/game-ant-deploy` → 로컬 키 두 파일 삭제
   - `.github/workflows/deploy.yml`: `main` push 시 `npm ci` → `npm test` → `npm run build` → `peaceiris/actions-gh-pages@v4`(`deploy_key`, `external_repository: align-seongjun/game-ant`, `publish_dir: ./dist`). itch.io 단계는 Phase 5
   - 첫 배포 뒤 `game-ant`의 Pages 소스를 `gh-pages` 브랜치로: `gh api -X POST repos/align-seongjun/game-ant/pages -f 'source[branch]=gh-pages' -f 'source[path]=/'`

## 완료 기준

- `game-ant-web`에서 `npm test`·`npm run build` 성공
- PR 병합 뒤 Actions 워크플로우 성공
- `curl -s https://align-seongjun.github.io/game-ant/ | grep '<title>ant</title>'` 통과
- `project-setup-check` 스킬 통과
