# Changelog

요구 문서의 버전 색인이다. 구현 커밋 전체가 아니다. 옛 항목은 고치지 않고, 위에 새 버전을 추가한다.

## 0.4.4 — 2026-12-01

디스크의 맵 파일 이름이 `map/newregion-island.map`으로 확정됐다. 섹터 entries는 아직 `map://map01`이다. 표현만 고쳤으므로 스냅샷 파일은 만들지 않는다.

## 0.4.3 — 2026-12-01

작업 맵을 사용자가 만든 `map/newresion-island.map`으로 맞췄다. `TileMapMode`는 0이다. 섹터에는 아직 없다. 결정은 그대로라 스냅샷 파일은 만들지 않는다.

## 0.4.2 — 2026-12-01

이번 구현은 마을 맵 없이 뉴리젼 아일랜드만 만들기로 확인했다. Phase 1은 맵 이름 변경, 이동·점프, 직업 선택이다. 결정은 그대로라 스냅샷 파일은 만들지 않는다.

상세 계획: [NewLegionStory-M1-Phase1.md](NewLegionStory-M1-Phase1.md)

## 0.4.1 — 2026-12-01

판 개념이 없다고 못 박았다. 섬을 지나 마을로 이어 가는 월드이고, 한 판이 끝나 리셋되지 않는다. 표현만 고쳤으므로 스냅샷 파일은 만들지 않는다.

## 0.4.0 — 2026-12-01

첫 마일스톤을 뉴리젼 아일랜드로 잡았다. 클래식 메이플 조작, PC, 네 직업 갈래, MapleTile이다. 마을과 두 번째 대륙은 로드맵으로 옮겼다.

스냅샷: [versions/v0.4.0.md](versions/v0.4.0.md)
기획서: [NewLegionStory-M1-GDD.md](NewLegionStory-M1-GDD.md)

## 0.3.0 — 2026-12-01

Claude Code 연결을 중단했다. 무료 요금제로는 Claude Code를 쓸 수 없고, 로그인은 플랜 화면에서 끝난다. 문서 정리와 코드 구현은 Cursor가 한다.

스냅샷: [versions/v0.3.0.md](versions/v0.3.0.md)

## 0.2.0 — 2026-12-01

역할을 나눴다. Claude는 `Docs/`를 정리하고, Cursor는 코드를 구현한다. 연결은 같은 폴더와 git이며, Claude Code로 이 폴더를 열기 전에는 Claude 세션이 없다.

스냅샷: [versions/v0.2.0.md](versions/v0.2.0.md)

## 0.1.0 — 2026-12-01

컨셉 시드를 고정했다. 클래식 메이플을 다른 스토리·스킬셋·이펙트로 다시 만들고, 그림과 이펙트는 AI로 제작한다. Claude와 Cursor가 같은 `Docs/`를 보고, 이후 요구 변경은 스냅샷과 git 태그로 남긴다.

스냅샷: [versions/v0.1.0.md](versions/v0.1.0.md)
