# 문서 지도

Claude가 이 폴더를 정리한다. Cursor는 구현 전에 읽고, 문서 파일은 고치지 않는다. 엔진 규칙은 `AGENTS.md`에 있다.

## 역할

| 도구 | 하는 일 | 손대지 않는 곳 |
|---|---|---|
| Claude | `Docs/` 요구·스냅샷·CHANGELOG·HANDOFF, 문서 git 태그 | `RootDesk/`, `map/`, `ui/`, `Global/`, `Environment/` |
| Cursor | `.mlua`, `.model`, `.map`, `.ui` 구현과 Maker 검증 | `Docs/`. 사용자가 Cursor 채팅에서 문서 수정을 명시한 경우만 예외 |

연결은 같은 프로젝트 폴더와 git이다. Claude Code로 이 폴더를 열어야 `CLAUDE.md`가 적용된다. 두 채팅은 자동으로 공유되지 않는다. Claude는 Cursor의 구현을 git 로그로 문서에 반영한다.

## 문서

| 문서 | 역할 | 수정 |
|---|---|---|
| [PROJECT.md](PROJECT.md) | 지금 유효한 요구. 항상 최신 | 요구가 바뀔 때 |
| [HANDOFF.md](HANDOFF.md) | 다음에 할 일 | 작업이 끝날 때 |
| [FILE-MAP.md](FILE-MAP.md) | 저장소 폴더가 무슨 파일인지 | 폴더 역할이 바뀔 때 |
| [CHANGELOG.md](CHANGELOG.md) | 버전 색인 | 버전을 올릴 때 한 줄 추가 |
| [versions/](versions/) | 그 시점의 요구 스냅샷. 한 번 쓰면 고치지 않음 | 새 파일만 추가 |

GDD가 생기면 `Docs/NewLegionStory-M1-GDD.md`와 `Docs/NewLegionStory-Roadmap.md`로 둔다. 파일 이름의 게임 슬러그는 ASCII `NewLegionStory`다.

## 버전을 올리는 때

요구가 바뀌면 문서 버전을 올린다. 구현 버그 수정이나 문장만 다듬는 커밋은 버전을 올리지 않는다.

| 자리 | 언제 | 예 |
|---|---|---|
| `0.x.0` minor | 요구가 늘거나 방향이 구체화됨 | 0.1.0 컨셉 → 0.2.0 역할 분리 |
| `0.x.y` patch | 결정은 같고 표현만 고침. 스냅샷은 만들지 않고 CHANGELOG에만 적음 | 0.2.1 |
| 방향이 갈림 | minor를 올리고, PROJECT의 결정 표에 이전 버전을 남김 | 맵 타입을 바꿈 |

이 절차는 Claude가 수행한다.

## 요구를 바꿀 때의 절차

1. `PROJECT.md`와 `HANDOFF.md`를 읽는다.
2. `PROJECT.md`를 새 요구로 고치고, 문서 버전 숫자를 올린다.
3. `versions/vX.Y.Z.md`를 새로 만든다. 이미 있는 버전 파일은 수정하지 않는다.
4. `CHANGELOG.md`에 그 버전의 변경 이유를 추가한다.
5. `HANDOFF.md`의 다음 일을 갱신한다.
6. git 커밋 후 태그 `docs-vX.Y.Z`를 붙인다.

구현 커밋은 문서 커밋과 분리한다. 구현 커밋 본문에는 따른 문서 버전을 적는다. 예: `따른 문서: v0.2.0`.

## 두지 않는 곳

- `RootDesk/` 안의 `.md` — Maker `maker_refresh_workspace`가 MSW 파일이 아닌 것을 지울 수 있다.
- `AGENTS.md`, `CLAUDE.md`, `.cursorrules`의 `managed by mswai` 블록 — 도구가 다시 덮어쓴다. 프로젝트 결정은 `Docs/`에만 쓴다.
