# ant — requirements

> 통합 스냅샷: 세분화 원본은 [requirements/index](requirements-index)를 참조하세요. 이 페이지는 요구사항 ID와 한 줄 요약만 모읍니다 — 설명·수용 기준은 각 영역 페이지가 원본입니다.
> 기준: 2026-09-23

**한 줄 요약**: 길드마스터가 모험가를 관리하는 방치형 웹 게임. 개발자가 만든 필드에서 상시 파밍하고, 유저가 승인한 실제 폴더의 메타데이터로 보너스 던전을 만든다. 2주 안에 웹으로 배포한다. ([전체 개요](ant-req-overview))

| ID | 우선순위 | 요약 | 영역 |
|---|---|---|---|
| FR-FH-001 | P0 | 모험가 자동 전투·드랍 | [필드 사냥](ant-req-field-hunt) |
| FR-FH-002 | P0 | 웨이브·스탯 스케일링 | [필드 사냥](ant-req-field-hunt) |
| FR-FH-003 | P0 | 폴더 승인 없이도 항상 사냥 가능 | [필드 사냥](ant-req-field-hunt) |
| FR-FD-001 | P0 | 폴더 선택 = 던전 개척 | [폴더 던전](ant-req-folder-dungeon) |
| FR-FD-002 | P0 | 메타데이터만 사용 | [폴더 던전](ant-req-folder-dungeon) |
| FR-FD-003 | P0 | 로그 스케일 Tier 정규화 | [폴더 던전](ant-req-folder-dungeon) |
| FR-FD-004 | P0 | 폴더 속성 → 던전 속성 매핑 | [폴더 던전](ant-req-folder-dungeon) |
| FR-FD-005 | P1 | 폴더 내용 변경 시 리롤 | [폴더 던전](ant-req-folder-dungeon) |
| FR-LT-001 | P0 | Tier → 희귀도 가중치·스탯 범위 | [절차적 드랍](ant-req-loot) |
| FR-LT-002 | P0 | 확장자 구성비 → 베이스 타입 | [절차적 드랍](ant-req-loot) |
| FR-LT-003 | P0 | affix 풀 랜덤 롤 | [절차적 드랍](ant-req-loot) |
| FR-LT-004 | P0 | 장비 착용 → 전투 스탯 반영 | [절차적 드랍](ant-req-loot) |
| FR-LT-005 | P1 | 희귀도 색상 코딩 | [절차적 드랍](ant-req-loot) |
| FR-WG-001 | P0 | Document PiP 위젯 | [위젯·진행 규칙](ant-req-widget) |
| FR-WG-002 | P0 | 안 보이면 일시정지 | [위젯·진행 규칙](ant-req-widget) |
| FR-WG-003 | P1 | PiP 미지원 브라우저는 탭 모드 | [위젯·진행 규칙](ant-req-widget) |
| FR-SV-001 | P0 | 로컬 자동 저장·복원 | [저장](ant-req-save) |
| FR-SV-002 | P1 | 승인 폴더 기억 | [저장](ant-req-save) |
| FR-PV-001 | P0 | 읽기 전용 | [프라이버시·권한](ant-req-privacy) |
| FR-PV-002 | P0 | 파일 내용 미열람 | [프라이버시·권한](ant-req-privacy) |
| FR-PV-003 | P0 | 외부 전송 없음 | [프라이버시·권한](ant-req-privacy) |
| FR-PV-004 | P1 | 승인 전 안내 | [프라이버시·권한](ant-req-privacy) |

## 미결 (요구사항 단계)

| 항목 | 결정 시점 | 영역 |
|---|---|---|
| 스케일링 공식, 패배 처리 | Phase 1 | [필드 사냥](ant-req-field-hunt) |
| 확장자 카테고리 목록, Tier 경계값 | Phase 2 착수 전 | [폴더 던전](ant-req-folder-dungeon) |
| 희귀도 등급·색상, affix 풀 | Phase 3 착수 전 | [절차적 드랍](ant-req-loot) |
| 위젯 크기·레이아웃 | Phase 4 착수 전 | [위젯·진행 규칙](ant-req-widget) |
