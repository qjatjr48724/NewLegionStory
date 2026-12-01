# HANDOFF

- 문서 버전: 0.2.0
- 갱신: 2026-12-01

## 지금 상태

역할이 나뉘어 있다. Claude는 문서, Cursor는 코드다. 로컬 git 태그는 `docs-v0.2.0`까지다. Claude Code 세션은 아직 없다. GDD와 게임 구현은 없다.

## 다음에 할 일

1. Claude Code로 이 폴더를 연다. 경로: `C:\Users\admin\msw\workspaces\NewLegionStory`.
2. 맵 타입을 확정한다. 추천은 MapleTile (`TileMapMode` 0) + `RigidbodyComponent`. 이 결정의 문서 반영은 Claude가 한다.
3. 코어 루프, 첫 빌드 범위, PC/모바일, 혼자/여럿을 정하고 `NewLegionStory-M1-GDD.md`를 쓴다. Claude가 문서 버전을 올린다.
4. GDD가 확정되면 Cursor가 구현한다.
5. 원격 저장소가 생기면 `main`을 푸시한다. 지금은 원격이 없다.

## 지금 추천

Claude Code를 이 폴더에 연결한다. 맵 타입과 GDD 정리는 그 다음, Claude에게 맡긴다.

## 계정·키가 필요한 일

- Claude Code 설치와 로그인
- git 원격 생성과 푸시
- `.cursor/mcp.json`과 `.mcp.json`의 MCP 인증은 이 컴퓨터에만 둔다. git에 넣지 않는다.
