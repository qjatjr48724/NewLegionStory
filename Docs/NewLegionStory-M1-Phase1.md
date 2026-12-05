# New Legion Story — Phase 1 detailed plan

> 🔖 **AI note — resuming?** If you're reading this in a new session to continue the build, load the `msw-planning` skill FIRST and resume through it (read `Archive/As-built.md` + the GDD → reconstruct state) — don't treat this as plain implementation and start editing straight from this doc. **Before implementing tasks or updating any `⬜/🟡/✅` state, Read the skill's `references/build-management.md` IN FULL** (state rules · completion cleanups · revision flow).
> Parent doc: NewLegionStory-M1-GDD.md · This Phase's goal: 로그인으로 캐릭터를 만들거나 고르고, 게임을 시작하면 시작의 언덕에서 태어난다.
> **Skills to reference (this Phase)**: `msw-ui-system` · `msw-general` `references/builder-protocol.md` + `builder-protocol-ui.md` · `msw-scripting` `references/datastorage.md` · `references/verify-checklist.md` · `msw-avatar`

걷기, 점프, 직업 선택, 마을 맵, 몬스터, 기본 공격은 이 Phase에 없다. 걷기와 직업 선택은 Phase 2다.

## Status checklist

> States: ⬜ not started · 🟡 implemented (untested) · ✅ tested.
> All items start ⬜. Mark 🟡 when built, ✅ only after verification passes.

- ✅ 월드에 들어오면 로그인 버튼이 있는 입장 화면이 나온다
- ⬜ 캐릭터를 만들 때 닉네임 중복을 확인하고 기본 외형을 고른다
- ⬜ 캐릭터 목록에서 게임을 시작하거나 캐릭터를 지운다
- ✅ 게임을 시작하면 `HillOfBeginning`에서 태어나고 입장 화면은 닫힌다

## Task detail

### 월드에 들어오면 로그인 버튼이 있는 입장 화면이 나온다

- **Goal**: 플레이어가 월드에 들어오면 화면을 가리는 입장 UI가 먼저 보인다. 버튼 이름은 로그인이다. 누르면 캐릭터 목록으로 간다. 아이디와 비밀번호 칸은 없다. 계정 로그인은 메이플스토리 월드가 이미 끝낸 상태다.
- **Required systems·components**: `.ui` 입장 화면. 버튼은 캐릭터 목록을 연다.
- **Data**: 없음.
- **UI**: 월드 이름과 로그인 버튼. 그 뒤에 캐릭터 목록.
- **Done (verification) criteria**: 플레이하면 입장 화면이 먼저 보이고, 로그인을 누르면 목록이 열린다. 로그에 `[VRF] screen=character-list`가 남는다.
- **Dependencies**: 없음. 메이커 테스트는 지금 열어 둔 맵에서 시작한다.
- **Skills to reference (predicted)**: `msw-ui-system`, `msw-general` `references/builder-protocol-ui.md`.

### 캐릭터를 만들 때 닉네임 중복을 확인하고 기본 외형을 고른다

- **Goal**: 목록의 생성 버튼으로 닉네임을 정하고, 중복이 아니면 기본 외형 하나를 고른 뒤 만든다. 같은 닉네임은 만들 수 없다.
- **Required systems·components**: 서버에서만 저장한다. 닉네임 장부는 `GlobalDataStorage`. 그 계정의 캐릭터 목록은 `UserDataStorage`. 외형은 DefaultPlayer의 프리셋이다.
- **Data**: 닉네임 키 하나당 주인 하나. 캐릭터는 닉네임과 고른 외형을 남긴다. 완성된 한글, 영문, 숫자만 2~16자다. 섞어도 되고 하나만 써도 된다. 자음만 있거나 모음만 있는 한글, 공백, 특수문자는 거절한다. 영문이 들어간 이름은 소문자로 중복을 맞춘다. 외형 후보의 개수와 모습은 아직 정하지 않았다.
- **UI**: 닉네임 입력, 중복 확인, 외형 선택, 생성.
- **Done (verification) criteria**: 새 닉네임은 만들어지고, 이미 있는 닉네임과 길이·문자 규칙에 어긋난 닉네임은 거절된다. 로그에 `[VRF] create nickname=<이름> ok`, `duplicate`, `invalid` 중 하나가 남는다.
- **Dependencies**: 입장 화면.
- **Skills to reference (predicted)**: `msw-scripting` `references/datastorage.md`, `msw-avatar`.

### 캐릭터 목록에서 게임을 시작하거나 캐릭터를 지운다

- **Goal**: 만들어진 캐릭터를 고르면 게임을 시작할 수 있다. 고른 캐릭터를 지우면 목록에서 빠지고, 그 닉네임은 다시 쓸 수 있다.
- **Required systems·components**: `UserDataStorage`의 목록. 삭제 시 `GlobalDataStorage`의 닉네임 키도 지운다.
- **Data**: 한 계정에 캐릭터를 여러 개 둘 수 있다. 상한은 아직 정하지 않았다.
- **UI**: 목록, 시작, 삭제, 생성으로 돌아가는 버튼.
- **Done (verification) criteria**: 시작 로그 `[VRF] start nickname=<이름>`. 삭제 뒤에는 그 닉네임으로 다시 만들 수 있다. 로그 `[VRF] delete nickname=<이름>`.
- **Dependencies**: 캐릭터 생성.
- **Skills to reference (predicted)**: `msw-scripting` `references/datastorage.md`, `references/verify-checklist.md`.

### 게임을 시작하면 `HillOfBeginning`에서 태어나고 입장 화면은 닫힌다

- **Goal**: 시작을 누르면 입장 UI가 닫히고 플레이어는 시작의 언덕 `HillOfBeginning`의 시작 위치에 있다. 출시 후 처음 들어가는 맵도 그 맵이다.
- **Required systems·components**: 시작 위치는 SpawnLocation. 출시용 시작 맵은 그 맵의 **Set Starting Map**. 메이커에서는 Hierarchy의 맵을 우클릭하거나 Window의 Map List에서 지정한다.
- **Data**: 없음.
- **UI**: 입장 화면은 닫힌다.
- **Done (verification) criteria**: 시작 후 입장 버튼이 보이지 않고 플레이어가 `HillOfBeginning`에 있다. 로그 `[VRF] born map=HillOfBeginning`. 맵 파일 생성과 출시용 시작 맵 지정은 사용자가 Maker에서 한다.
- **Dependencies**: 캐릭터 목록에서 시작. 발판이 없으면 공식 가이드대로 화면 한가운데에 놓일 수 있다. 발판은 Phase 2의 맵을 만들 때 깐다.
- **Skills to reference (predicted)**: `msw-defaultplayer`, `msw-general` `references/platform-maple.md`.

## Risks / cautions

- 로그인 버튼에 계정 입력칸을 넣지 않는다.
- 닉네임 확인과 저장은 서버에서만 한다.
- 캐릭터를 지울 때 닉네임 키를 남기면 그 이름을 다시 쓸 수 없다.
- 마을 맵과 직업 길을 이 Phase에서 만들지 않는다.
