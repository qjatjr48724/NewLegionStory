# New Legion Story — Phase 1 detailed plan

> 🔖 **AI note — resuming?** If you're reading this in a new session to continue the build, load the `msw-planning` skill FIRST and resume through it (read `Archive/As-built.md` + the GDD → reconstruct state) — don't treat this as plain implementation and start editing straight from this doc. **Before implementing tasks or updating any `⬜/🟡/✅` state, Read the skill's `references/build-management.md` IN FULL** (state rules · completion cleanups · revision flow).
> Parent doc: NewLegionStory-M1-GDD.md · This Phase's goal: 뉴리젼 아일랜드에서 걷고 점프하고, 네 직업 중 하나를 고르면 그 입구만 열린다.
> **Skills to reference (this Phase)**: `msw-general` `references/platform-maple.md` · `msw-defaultplayer` · `msw-scripting` `references/verify-checklist.md` · `msw-ui-system` · `msw-general` `references/builder-protocol.md` + `builder-protocol-map.md` + `builder-protocol-ui.md`

마을 맵, 몬스터, 기본 공격, 궁수·도적·마법사 길의 끝은 이 Phase에 없다. 그건 Phase 2 이후다.

## Status checklist

> States: ⬜ not started · 🟡 implemented (untested) · ✅ tested.
> All items start ⬜. Mark 🟡 when built, ✅ only after verification passes.

- ⬜ `map/newresion-island.map`을 섹터에 등록한다
- ⬜ 발판 위에서 걷고 점프한다
- ⬜ A에서 직업을 고르면 그 입구만 열린다

## Task detail

### `map/newresion-island.map`을 섹터에 등록한다

- **Goal**: 이후 작업은 사용자가 만든 `map/newresion-island.map`에서 한다. `TileMapMode` 0은 확인했다. 남은 일은 섹터 등록이다.
- **Required systems·components**: 섹터 항목 `map://newresion-island`.
- **Data**: 없음.
- **UI**: 없음.
- **Done (verification) criteria**: `Global/SectorConfig.config`의 entries에 `map://newresion-island`가 있다. 등록은 Maker에서 사용자가 한다.
- **Dependencies**: 없음. 맵 파일과 `TileMapMode` 0은 2026-12-01에 확인했다. 발판은 아직 0개다.
- **Skills to reference (predicted)**: `msw-general` `references/entity.md`, `references/builder-protocol-map.md`, `references/platform.md` §4.

### 발판 위에서 걷고 점프한다

- **Goal**: 시작 지점 A의 발판에서 좌우 이동과 점프가 된다.
- **Required systems·components**: DefaultPlayer, `RigidbodyComponent`, `MovementComponent`, `FootholdComponent`.
- **Data**: 없음. 속도는 DefaultPlayer 기본값에서 시작한다.
- **UI**: 없음.
- **Done (verification) criteria**: 플레이 후 좌우 이동과 점프가 보이고, 콘솔에 `[LEA-3004]`가 없다. 발판 밖으로 떨어지면 다시 서는 위치는 이 과제에서 정하지 않는다.
- **Dependencies**: 섹터 등록. 이동을 보려면 그 전에 발판이 필요하다.
- **Skills to reference (predicted)**: `msw-defaultplayer`, `msw-general` `references/platform-maple.md`.

### A에서 직업을 고르면 그 입구만 열린다

- **Goal**: 전사, 궁수, 도적, 마법사 중 하나를 고르면 그 값이 남고, 고른 직업의 입구만 지나갈 수 있다. 입구 너머의 길은 아직 만들지 않는다.
- **Required systems·components**: 월드 `@Logic` `JobProgress`. 선택 UI `.ui`. 입구 넷은 맵에 둔 차단이거나 포탈이며, 선택 전에는 막혀 있다.
- **Data**: 직업 넷은 스크립트 상수. 선택값은 `_DataStorageService`에 남긴다.
- **UI**: A에 도착하면 네 직업 버튼이 있는 선택 창. 고른 뒤에는 직업 이름만 남는다.
- **Done (verification) criteria**: 네 직업을 각각 골라 저장이 남는지, 고르지 않은 입구는 막히는지 확인한다. 로그에 `[VRF] job=<이름>`이 남는다.
- **Dependencies**: 걷고 점프하기.
- **Skills to reference (predicted)**: `msw-scripting` `references/datastorage.md`, `references/verify-checklist.md` · `msw-ui-system` `references/component-api.md`, `references/runtime-patterns.md` · `msw-general` `references/builder-protocol-ui.md`.

## Risks / cautions

- `TileMapMode` 0이 아니면 `RigidbodyComponent`가 있어도 움직이지 않거나 `[LEA-3004]`가 난다.
- 좌표는 월드 단위다. 1 unit = 100 px.
- `SpriteRUID`가 비면 화면에 나오지 않는다.
- 마을 맵 파일을 이 Phase에서 만들지 않는다.
