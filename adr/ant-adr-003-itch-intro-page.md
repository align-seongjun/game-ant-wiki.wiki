# ADR-003: itch.io는 소개 페이지로만, 게임은 GitHub Pages에서 서빙

> 최초 작성일: 2026-09-23

- **상태**: Superseded ([ADR-004](ant-adr-004-itch-demo-same-build))
- **일자**: 2026-09-23

## 맥락

- 게임을 itch.io에 공개하기로 했다. 게임을 알리고 사람들이 찾게 하는 데 유리하다.
- itch.io의 HTML5 게임은 itch.io 페이지 안의 **출처가 다른 iframe**(`html-classic.itch.zone`)에서 돈다. 새 창으로 여는 옵션은 개발자가 고를 수 없다(Firefox에서만 호환성 때문에 자동으로 새 창).
- 이 게임의 핵심 API 둘은 그런 iframe 안에서 막힌다.
  - Document PiP `requestWindow()`: 최상위 창이 아니면 `NotAllowedError` ([사양](https://wicg.github.io/document-picture-in-picture/)) → [FR-WG-001](ant-requirements#fr-wg-001-pip-위젯)(P0) 불가
  - `showDirectoryPicker()`: 최상위 창과 출처가 다르면 `SecurityError` ([사양](https://wicg.github.io/file-system-access/)) → [FR-SV-002](ant-requirements#fr-sv-002-승인한-폴더-기억) 불가

## 결정

itch.io에는 빌드를 올리지 않는다. 게임 설명·스크린샷과 GitHub Pages 공개 URL로 가는 **플레이 링크만 담은 소개 페이지**를 만든다. 실제 게임은 [ADR-002](ant-adr-002-deploy-repo)대로 배포 레포 `game-ant`의 GitHub Pages에서 최상위 창으로 연다.

## 고려한 대안

| 대안 | 기각 이유 |
|---|---|
| itch.io iframe 안에서 플레이 | PiP 위젯(P0)과 폴더 기억을 포기해야 한다. 요구사항이 바뀐다 |
| itch.io iframe에서 자기 주소를 새 창으로 열기 | 요구사항은 지키지만, iframe과 새 창의 저장소가 분리되고(Chrome 저장소 분할) 다른 itch.io 게임과 같은 출처를 쓴다. itch.io iframe이 팝업을 허용하는지도 따로 검증해야 한다 |

## 결과

- 배포 파이프라인은 GitHub Pages 하나뿐이다. itch.io 페이지는 사용자가 웹에서 1회 만들고, 릴리스 때 설명·스크린샷만 갱신한다.
- 플레이어는 itch.io에서 링크를 한 번 더 눌러야 한다.
- itch.io 페이지는 Phase 5(배포) 작업 항목에 넣는다.
