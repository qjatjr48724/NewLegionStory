# HANDOFF

- 문서 버전: 0.4.2
- 갱신: 2026-12-01

## 지금 상태

이번 구현 범위는 뉴리젼 아일랜드뿐이다. 마을 맵은 M2다. Phase 1 상세 계획이 있고, 구현은 아직 없다.

## 다음에 할 일

1. `TileMapTemplate`의 `TileMapMode`가 0인지 확인한 뒤 `newregion-island`로 이름을 바꾼다. 섹터 등록은 Maker에서 사용자가 한다.
2. 발판 위에서 걷고 점프하게 만든다.
3. A에서 네 직업 중 하나를 고르면 그 입구만 열리게 만든다.

## 지금 추천

Phase 1의 세 가지를 구현하기 시작한다. 몬스터와 마을 맵은 아직 만들지 않는다.

## 계정·키가 필요한 일

- git 원격 생성과 푸시
- 맵 이름을 바꾼 뒤 `Global/` 섹터에 `map://newregion-island`를 넣는 것은 Maker에서 사용자가 한다
- `.cursor/mcp.json`과 `.mcp.json`의 MCP 인증은 이 컴퓨터에만 둔다. git에 넣지 않는다.
