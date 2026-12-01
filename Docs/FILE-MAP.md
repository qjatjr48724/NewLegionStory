# 파일 지도

2026-12-01 기준. 게임 컨텐츠는 아직 없고, 아래는 월드 템플릿과 공용 문서다.

## 같이 보는 문서

| 경로 | 내용 |
|---|---|
| `README.md` | 저장소 입구 |
| `Docs/` | 요구, 버전 스냅샷, 핸드오프. 기획의 단일 기준 |
| `AGENTS.md` | 메이플스토리 월드 엔진 규칙. mswai가 관리 |
| `CLAUDE.md`, `.cursorrules` | `AGENTS.md`를 불러온다. 관리 블록 밖의 한 줄만 프로젝트 포인터 |

## 게임 파일

| 경로 | 내용 | 손대는 곳 |
|---|---|---|
| `RootDesk/MyDesk/` | 스크립트 `.mlua`. 지금은 템플릿 (`UIPopup`, `UIToast`, `Monster`, `PlayerAttack` 등) | 새 스크립트는 여기 |
| `RootDesk/MyDesk/Models/` | 커스텀 `.model`. 아직 없음 | 새 모델은 종류별 하위 폴더 |
| `map/` | `TileMapTemplate`, `RectTileMapTemplate`, `SideViewRectTileMapTemplate` | 맵 |
| `ui/` | UI | UI는 빌더로만 수정 |
| `Global/` | 엔진 기본 모델·설정 | 새 파일을 만들지 않는다. 있는 모델만 빌더로 수정 |
| `Environment/` | API 정의 `.d.mlua` | 읽기 전용 |

## git에 넣지 않는 것

| 경로 | 이유 |
|---|---|
| `.mswai/` | Maker 런타임, 로그, LSP. `.mswai/.gitignore`가 내용 전체를 제외 |
| `.cursor/mcp.json`, `.mcp.json` | MCP 인증 토큰. 이 컴퓨터에만 둔다 |

## 도구 스킬

`.claude/skills/`, `.agents/skills/`는 메이플스토리 월드 제작 스킬이다. 프로젝트 결정문은 여기 쓰지 않는다. 결정은 `Docs/`에 쓴다.
