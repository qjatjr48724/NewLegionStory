# HANDOFF

- 문서 버전: 0.4.3
- 갱신: 2026-12-01

## 지금 상태

`map/newresion-island.map`이 있다. `TileMapMode`는 0, MapleTile이다. 엔티티는 맵 루트, Background, MapleMapLayer, TileMap 네 개다. 발판은 0개다. 섹터 entries는 아직 `map://map01`이다.

## 다음에 할 일

1. Maker에서 섹터에 `map://newresion-island`를 넣는다.
2. 그 맵에 발판을 깔고, 그 위에서 걷고 점프하게 만든다.
3. 시작점 A에서 네 직업 중 하나를 고르면 그 입구만 열리게 만든다.

## 지금 추천

섹터에 `map://newresion-island`를 등록한다. 그 작업은 Maker에서 사용자가 한다. 등록되면 발판과 이동을 구현한다.

## 계정·키가 필요한 일

- git 원격 생성과 푸시
- 섹터 등록은 Maker에서 사용자가 한다
- `.cursor/mcp.json`과 `.mcp.json`의 MCP 인증은 이 컴퓨터에만 둔다. git에 넣지 않는다.
