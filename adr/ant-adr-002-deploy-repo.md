# ADR-002: private 코드 레포 + public 배포 레포로 GitHub Pages 배포

> 최초 작성일: 2026-09-23

- **상태**: Accepted
- **일자**: 2026-09-23

## 맥락

- 코드 레포 `game-ant-web`은 private으로 둔다(문서는 public 위키 전용 레포 `game-ant-wiki`로 따로 공개).
- 배포처는 GitHub Pages로 정했다. 그런데 GitHub 무료 요금제는 **private 레포에서 Pages를 쓸 수 없다**.

## 결정

빌드 결과물만 담는 **public 배포 레포 `game-ant`** 를 따로 만든다. `game-ant-web`의 Actions가 빌드해서 `game-ant`의 `gh-pages` 브랜치로 push하고, Pages는 `game-ant`에서 서빙한다. 인증은 `game-ant`에만 쓰기 권한이 있는 SSH deploy key. 상세 절차는 [아키텍처 — 배포](ant-architecture#배포).

## 고려한 대안

| 대안 | 기각 이유 |
|---|---|
| 코드 레포를 public으로 | 코드 비공개 방침과 어긋난다 |
| Cloudflare Pages / Netlify / Vercel | private 레포에서 무료로 되지만, GitHub 밖 서비스 계정·연동이 하나 더 생긴다. 사용자가 GitHub Pages를 선택 |
| 위키 전용 레포 `game-ant-wiki`에서 Pages 서빙 | 레포를 하나 덜 만들지만 URL이 `/game-ant-wiki/`가 되고, 문서 안내용 레포와 배포 결과물이 섞인다 |

## 결과

- GitHub 레포가 셋이 된다: `game-ant-web`(private, 코드), `game-ant-wiki`(public, 문서), `game-ant`(public, 배포물).
- 번들된 JS는 공개된다. 소스맵은 만들지 않는다.
- private 레포의 Actions는 무료 분량(월 2,000분) 안에서 돈다 — 빌드 한 번에 1~2분이라 충분하다.
- deploy key 등록은 사용자가 웹 UI 또는 `gh`로 1회 한다(Phase 0).
