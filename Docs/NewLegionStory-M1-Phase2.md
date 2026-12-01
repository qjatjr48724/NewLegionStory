# New Legion Story — Phase 2 detailed plan

> 🔖 **AI note — resuming?** If you're reading this in a new session to continue the build, load the `msw-planning` skill FIRST and resume through it (read `Archive/As-built.md` + the GDD → reconstruct state) — don't treat this as plain implementation and start editing straight from this doc. **Before implementing tasks or updating any `⬜/🟡/✅` state, Read the skill's `references/build-management.md` IN FULL** (state rules · completion cleanups · revision flow).
> Parent doc: NewLegionStory-M1-GDD.md · This Phase's goal: 시작의 언덕에서 행운이 가득한 길, 베일리의 집까지 걸으며 물약·버프와 장비를 배운다.
> **Skills to reference (this Phase)**: `msw-general` `references/platform-maple.md` · `msw-ui-system` · `msw-scripting` `references/verify-checklist.md`

직업 선택, 네 갈래 길, 마을 맵은 이 Phase에 없다. 맵 파일은 사용자가 Maker에서 만든다.

## Status checklist

> States: ⬜ not started · 🟡 implemented (untested) · ✅ tested.
> All items start ⬜. Mark 🟡 when built, ✅ only after verification passes.

- ⬜ 시작의 언덕 `HillOfBeginning`이 캐릭터의 첫 맵이다
- ⬜ 행운이 가득한 길 `LuckyRoad`에서 니나가 물약과 버프를 설명한다
- ⬜ 베일리의 집 `BaileyHouse`에서 베일리가 장비의 착용, 강화, 분해를 설명한다

## Task detail

### 시작의 언덕 `HillOfBeginning`이 캐릭터의 첫 맵이다

- **Goal**: 게임을 시작한 캐릭터는 시작의 언덕에 있다. 표시 이름은 시작의 언덕, 맵 아이디는 `HillOfBeginning`이다.
- **Required systems·components**: MapleTile, 발판, SpawnLocation. 다음 맵으로 나가는 포탈.
- **Data**: 없음.
- **UI**: 없음.
- **Done (verification) criteria**: `map/HillOfBeginning.map`이 있고 `TileMapMode`는 0이다. 플레이어가 그 맵의 시작 위치에 있다.
- **Dependencies**: Phase 1의 게임 시작. 맵 생성은 사용자가 Maker에서 한다.
- **Skills to reference (predicted)**: `msw-general` `references/platform-maple.md`, `references/builder-protocol-map.md`.

### 행운이 가득한 길 `LuckyRoad`에서 니나가 물약과 버프를 설명한다

- **Goal**: 시작의 언덕 다음은 행운이 가득한 길이다. 표시 이름은 행운이 가득한 길, 맵 아이디는 `LuckyRoad`다. NPC 니나(`Nina`)가 물약 사용과 버프를 설명한다. 사냥 중 일정 확률로 짧은 버프를 얻을 수 있다.
- **Required systems·components**: 포탈로 연결. NPC 대화. 버프는 서버에서 걸린다.
- **Data**: 확률과 버프 시간은 아직 정하지 않았다.
- **UI**: 니나의 설명 대화.
- **Done (verification) criteria**: `HillOfBeginning`에서 `LuckyRoad`로 이동하고, 니나 설명이 열린다. 로그 `[VRF] map=LuckyRoad npc=Nina`.
- **Dependencies**: 시작의 언덕.
- **Skills to reference (predicted)**: `msw-ui-system`, `msw-scripting` `references/verify-checklist.md`.

### 베일리의 집 `BaileyHouse`에서 베일리가 장비의 착용, 강화, 분해를 설명한다

- **Goal**: 행운이 가득한 길 다음은 베일리의 집이다. 표시 이름은 베일리의 집, 맵 아이디는 `BaileyHouse`다. NPC 베일리(`Bailey`)가 장비 착용, 강화, 분해를 설명한다.
- **Required systems·components**: 포탈로 연결. NPC 대화.
- **Data**: 강화 수치와 분해 결과는 아직 정하지 않았다.
- **UI**: 베일리의 설명 대화.
- **Done (verification) criteria**: `LuckyRoad`에서 `BaileyHouse`로 이동하고, 베일리 설명이 열린다. 로그 `[VRF] map=BaileyHouse npc=Bailey`.
- **Dependencies**: 행운이 가득한 길.
- **Skills to reference (predicted)**: `msw-ui-system`, `msw-scripting` `references/verify-checklist.md`.

## Risks / cautions

- 맵 아이디는 `HillOfBeginning`, `LuckyRoad`, `BaileyHouse`다. 플레이어에게 보이는 이름은 시작의 언덕, 행운이 가득한 길, 베일리의 집이다.
- 확률, 버프 시간, 강화 수치, 분해 결과를 이 문서에 지어 넣지 않는다.
- 직업 갈래는 이 세 맵 다음에 둔다.
