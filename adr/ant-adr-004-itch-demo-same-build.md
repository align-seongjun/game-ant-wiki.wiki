# ADR-004: itch.io 데모 = 같은 빌드의 iframe 축소 모드 + 샘플 던전

> 최초 작성일: 2026-09-23

- **상태**: Accepted
- **일자**: 2026-09-23
- **대체**: [ADR-003](ant-adr-003-itch-intro-page)

## 맥락

- [ADR-003](ant-adr-003-itch-intro-page)은 itch.io에 링크만 두기로 했다. 그러면 플레이어가 itch.io 안에서 바로 해볼 수 없다.
- itch.io iframe 안에서 막히는 것은 Document PiP와 `showDirectoryPicker`뿐이다. 필드 사냥·드랍·장비는 브라우저 API를 쓰지 않는다.
- 아키텍처가 이미 기능 감지로 분기한다(PiP 미지원 → 탭 모드, 폴더 API 미지원 → `webkitdirectory`). iframe을 "미지원"으로 취급하기만 하면 같은 빌드가 돈다.
- 던전 생성은 `FolderMeta`(집계값)만 입력으로 받으므로, 실제 폴더 없이 상수로 던전을 만들 수 있다.

## 결정

1. **같은 빌드를 두 곳에 올린다** — GitHub Pages(정식판, [ADR-002](ant-adr-002-deploy-repo))와 itch.io(데모). 데모 전용 빌드 모드는 두지 않는다.
2. **iframe 축소 모드**: `self !== top`이면 PiP와 `showDirectoryPicker`를 미지원으로 취급한다. 게임 안에 정식판 링크를 보여준다.
3. **샘플 던전**: 개발자가 정한 `FolderMeta` 상수 3개로 만든 던전을 모든 환경에서 제공한다. "샘플"로 표시하고 "내 폴더로 개척하기"를 옆에 둔다.

## 고려한 대안

| 대안 | 기각 이유 |
|---|---|
| itch.io는 링크만 (ADR-003) | itch.io 안에서 바로 해볼 수 없다 |
| 콘텐츠를 제한한 별도 데모 빌드 | 제한 규칙을 정하고 테스트하는 범위가 늘어난다. 필요해지면 그때 `vite --mode demo`로 추가 |
| itch.io iframe에서 새 창 열기 | iframe과 새 창의 저장소가 분리되고, 팝업 허용 여부를 따로 검증해야 한다 |

## 결과

- itch.io에서는 필드 사냥 + 샘플 던전을 확실히 플레이할 수 있다. 내 폴더 던전은 `webkitdirectory`가 itch.io iframe에서 열리면 보너스로 된다(Phase 5에서 확인).
- itch.io의 HTML5 게임은 모두 같은 출처(`html-classic.itch.zone`)를 쓴다. 저장 키·DB 이름에 `game-ant:` 접두어를 붙인다.
- itch.io 진행과 정식판 진행은 공유되지 않는다(출처가 다르다).
- Vite `base`를 `'./'`(상대 경로)로 한다 — 하위 경로(Pages)와 itch.io 양쪽에서 같은 빌드가 돈다.
- 배포 파이프라인에 butler 업로드 한 단계가 늘어난다. Phase 5의 잘라낼 수 있는 항목이다.
