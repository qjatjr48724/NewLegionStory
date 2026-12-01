# HANDOFF

- 문서 버전: 0.3.0
- 갱신: 2026-12-01

## 지금 상태

문서 정리와 코드 구현은 Cursor가 담당한다. Claude Code 로그인은 연결하지 않았다. 로컬 git 태그는 `docs-v0.3.0`까지다. GDD와 게임 구현은 없다.

## 다음에 할 일

1. 맵 타입을 확정한다. 추천은 MapleTile (`TileMapMode` 0) + `RigidbodyComponent`. 클래식 메이플식 횡스크롤, 점프, 사다리, 자유 배치 발판에 맞다.
2. 코어 루프, 첫 빌드 범위, PC/모바일, 혼자/여럿을 정하고 `NewLegionStory-M1-GDD.md`를 쓴다.
3. GDD가 확정되면 Cursor가 그 페이즈를 구현한다.
4. 원격 저장소가 생기면 `main`을 푸시한다. 지금은 원격이 없다.

## 지금 추천

맵 타입을 MapleTile로 확정하고, 이어서 코어 루프와 첫 빌드 범위를 정한다.

## 계정·키가 필요한 일

- git 원격 생성과 푸시
- Claude Code를 다시 쓰려면 Pro, Max, Ultra 중 하나의 결제가 필요하다. 지금은 진행하지 않는다.
- `.cursor/mcp.json`과 `.mcp.json`의 MCP 인증은 이 컴퓨터에만 둔다. git에 넣지 않는다.
