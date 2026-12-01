# 뉴리젼 아일랜드 — 클래식 메이플형 시작 섬 기획서 (GDD)

> 🔖 **AI note — resuming?** If you're reading this in a new session to continue/resume this game, load the `msw-planning` skill FIRST and follow its resume flow (read `NewLegionStory-Roadmap.md` + `Archive/As-built.md` → reconstruct state → reconcile) — don't edit or implement straight from this doc. **Before touching any `⬜/🟡/✅` state or running a completion, Read the skill's `references/build-management.md` IN FULL.**
> Last updated: 2026-12-02 / Stage: Phase 1 upcoming

## 1. One-line concept

> PC에서 월드에 들어온 뒤 로그인으로 캐릭터를 만들거나 고르고, 시작의 언덕에서 태어나 니나와 베일리에게 물약·버프와 장비를 배운 다음, 전사·궁수·도적·마법사 중 하나를 고르고, 그 직업의 길을 걸으며 조작을 익힌 뒤, 자신의 마을로 나가는 출구 앞에 선다.

마을 맵과 두 번째 대륙은 이 문서 밖에 있다. 위치는 [NewLegionStory-Roadmap.md](NewLegionStory-Roadmap.md)의 M2·M3다.

## 2. Key decisions (immutable baseline)

| Item | Decision | Notes |
|---|---|---|
| Camera/map mode | MapleTile (`TileMapMode` 0) | Body는 `RigidbodyComponent`. 발판은 `FootholdComponent`. 작업 맵은 `map/newregion-island.map`. 2026-12-01에 `TileMapMode` 0을 확인했다 |
| Player | DefaultPlayer | 좌우 이동, 점프, 기본 공격. 전직 외형과 스킬 연출은 이 마일스톤에서 자리만 잡는다 |
| 진행 구조 | 판이 없다 | 한 판이 끝나고 리셋되지 않는다. 접속해서 섬을 지나 마을로 이어 간다 |
| 섬을 처음 걷는 시간 | 한 직업 길 기준 10–20분 (가안) | 제한 시간이 아니다. 숫자를 플레이로 맞춘다 |
| Player count | 혼자 진행 가능 | 다른 플레이어가 없어도 섬을 지나 마을행 출구에 도착한다. 파티와 공유 월드는 로드맵 |
| Priority | 직업별 길이 다르게 느껴지는 튜토리얼 | 콘텐츠 양보다 네 갈래가 한 번씩 끝나는 것 |
| 입장 | 로그인 버튼 뒤 캐릭터 | 아이디·비밀번호 칸은 없다. 닉네임은 월드에서 하나만 존재한다. 한글만 2~8자, 영문만 4~16자. 게임을 시작하면 `HillOfBeginning`에서 태어난다 |

느낌의 기준은 메이플랜드·메이플플래닛 같은 클래식 메이플이다. 이야기와 직업 스킬·이펙트는 새로 만든다. 몬스터, 퀘스트 형식, 지형 리소스는 필요할 때 기존 메이플스토리 자원을 쓴다.

## 3. Core loop (one session)

아래 순서는 처음 섬을 걸어 마을로 이어지는 흐름이다. 게임 판이 아니다.

월드 입장 → 로그인 → 캐릭터 생성(닉네임 중복 확인, 기본 외형) 또는 목록에서 선택 → 게임 시작 → 시작의 언덕 `HillOfBeginning` → 행운이 가득한 길 `LuckyRoad`(니나: 물약·버프) → 베일리의 집 `BaileyHouse`(베일리: 착용·강화·분해) → 공통 시작 A에서 직업 선택 → 그 직업의 길(전사 B, 궁수 C, 도적 D, 마법사 E) → 길 위에서 이동·점프·기본 공격·다음 구간 이동을 순서대로 익힘 → 짧은 몬스터 처리 → 마을행 출구.

출구에 도착하면 섬 튜토리얼이 끝나고 마을로 이어진다. 점수는 없고, 그 흐름이 리셋되지 않는다. 개발 범위인 M1만 출구에서 잠시 끊는다.

출구는 마을 이름을 보여 준다. 마을 맵으로 들어가지는 않는다.

메이플랜드의 메이플 아일랜드가 전사는 페리온, 궁수는 헤네시스, 도적은 커닝시티, 마법사는 엘리니아로 보내는 구조와 같다. 페리온·헤네시스·커닝시티·엘리니아는 이름 비유다. 이 월드의 마을 고유 이름은 아직 없다.

## 4. Core systems

- **입장.** 월드에 들어오면 로그인 버튼이 보인다. 누르면 캐릭터 목록으로 간다. 계정 입력칸은 없다.
- **캐릭터.** 생성은 닉네임 중복 확인 뒤에 기본 외형을 고른다. 목록에서 시작하거나 지운다. 지우면 닉네임을 다시 쓸 수 있다. 시작하면 시작의 언덕에서 태어난다.
- **앞부분 튜토리얼.** 시작의 언덕, 행운이 가득한 길, 베일리의 집 순서다. 니나는 물약과 버프를, 베일리는 장비의 착용·강화·분해를 설명한다. 사냥 중 일정 확률로 짧은 버프를 얻을 수 있다.
- **직업 선택.** 이 세 맵 다음의 A에서 전사, 궁수, 도적, 마법사 중 하나를 고른다. 고른 뒤에는 그 직업의 입구만 열린다.
- **직업 길.** B·C·D·E는 같은 섬 안의 서로 다른 동선이다. 각 길은 조작을 가르치면서 진행한다.
- **조작 학습.** 이동, 점프, 기본 공격, 다음 구간으로 나가는 순서. 설명 문구는 짧고, 그 동작을 해야 다음으로 간다.
- **몬스터.** 길을 막는 짧은 전투. 종류와 수는 길마다 작게 두고, 모습은 기존 메이플 몬스터 리소스를 찾아 쓴다.
- **출구.** 길 끝에서 자신의 마을 이름을 보고 섬 튜토리얼이 끝난다.
- **화면.** 현재 직업, 다음으로 할 조작, 출구 안내.

이 마일스톤의 기본 공격은 직업이 다르다는 것을 보여 주는 한 방이다. 직업별 스킬셋과 새 이펙트 전체는 로드맵에 있다.

## 5. System ↔ MSW mapping (real implementation)

| Game system | MSW implementation |
|---|---|
| 입장 화면, 캐릭터 목록, 생성 창 | `.ui` + UIBuilder. 로그인 버튼은 목록을 연다 |
| 닉네임 중복 | 서버의 `GlobalDataStorage`. 닉네임 키 하나당 주인 하나 |
| 계정의 캐릭터 목록 | 서버의 `UserDataStorage`. 닉네임과 고른 외형 |
| 기본 외형 | DefaultPlayer 프리셋. `msw-avatar` |
| 시작의 언덕, 행운이 가득한 길, 베일리의 집 | 맵 아이디 `HillOfBeginning`, `LuckyRoad`, `BaileyHouse`. 포탈로 연결 |
| 니나, 베일리 | NPC 엔티티 `Nina`, `Bailey`. 대화는 `.ui` |
| 물약, 짧은 버프, 장비 착용·강화·분해 | 설명은 이 마일스톤의 앞부분. 확률·시간·강화 수치는 아직 없음 |
| 직업, 튜토리얼 진행, 출구 허용 | 월드 `@Logic` (`JobProgress`). 맵을 바꿔도 직업 선택은 유지 |
| 길 구간, 조작 미션, 포탈 개방 | 섬 맵 엔티티의 `@Component` |
| 이동·점프 | DefaultPlayer + MapleTile의 `RigidbodyComponent` |
| 기본 공격·피격 | `msw-combat-system`. 몬스터 구성은 `msw-general`의 `monster.md` |
| 몬스터 | `.model` + 맵 배치. 스프라이트는 `msw-search`로 찾고 `SpriteRUID`에 넣는다 |
| 직업·길·튜토리얼 문구 | 처음엔 스크립트 상수. 네 길이 쌓이면 `UserDataSet` CSV로 옮긴다 |
| 직업 선택, 조작 안내 | `.ui` + UIBuilder |
| 직업 저장 | `UserDataStorage`에 선택한 직업. 캐릭터와 함께 남긴다 |

## 6. Roadmap (Phases)

### Phase 1 — 로그인하고 캐릭터로 태어난다

- ⬜ 월드에 들어오면 로그인 버튼이 있는 입장 화면이 나온다. 계정 입력칸은 없다
- ⬜ 캐릭터를 만들 때 닉네임 중복을 확인하고 기본 외형을 고른다
- ⬜ 캐릭터 목록에서 게임을 시작하거나 캐릭터를 지운다. 지우면 그 닉네임은 다시 쓸 수 있다
- ⬜ 게임을 시작하면 `HillOfBeginning`에서 태어나고 입장 화면은 닫힌다. 출시용 시작 맵은 Maker의 Set Starting Map이며 사용자가 지정한다

### Phase 2 — 언덕, 니나, 베일리

- ⬜ 시작의 언덕 `HillOfBeginning`이 캐릭터의 첫 맵이다
- ⬜ 행운이 가득한 길 `LuckyRoad`에서 니나가 물약과 버프를 설명한다. 사냥 중 일정 확률로 짧은 버프를 얻을 수 있다
- ⬜ 베일리의 집 `BaileyHouse`에서 베일리가 장비의 착용, 강화, 분해를 설명한다

### Phase 3 — 움직이고 직업을 고른다

- ⬜ 플레이어가 발판 위에서 좌우로 걷고 점프한다
- ⬜ A에서 네 직업 중 하나를 고르면 그 값이 남고, 그 직업 입구만 열린다

### Phase 4 — 전사 길을 출구까지

- ⬜ 전사 길 B에서 이동, 점프, 기본 공격, 다음 구간 이동을 순서대로 해야 진행된다
- ⬜ 그 길에 몬스터가 있고, 튜토리얼 전투를 넘기면 길이 이어진다
- ⬜ 길 끝에 마을행 출구가 있다. 마을 이름이 보이고, 마을 맵은 열리지 않는다

### Phase 5 — 궁수·도적·마법사 길

- ⬜ 궁수 C, 도적 D, 마법사 E가 각각 다른 동선으로 Phase 4와 같은 구조로 끝난다
- ⬜ 네 출구가 서로 다른 마을 이름을 가리킨다
- ⬜ 직업, 길 순서, 안내 문구를 `UserDataSet` CSV로 옮긴다

### Phase 6 — 프로토타입 정리

- ⬜ `map/`의 맵을 모두 확인하고, 템플릿 샘플 몬스터를 남을 맵에서 제거한다. 확인 대상은 그 시점에 있는 모든 `.map`이다
- ⬜ 게임에 쓰지 않는 템플릿 맵은 지울지 남길지 사용자에게 확인한다. 확인 전에 지우지 않는다

## 7. Data-driven

닉네임은 `GlobalDataStorage`, 캐릭터 목록과 직업은 `UserDataStorage`에 둔다. 직업 넷과 전사 길 순서는 Phase 4까지 스크립트에 둔다. Phase 5에서 직업, 길 단계, 안내 문구를 `UserDataSet` CSV로 옮긴다. CSV가 그 문구의 기준이 된다. 마을 이후의 퀘스트와 사냥터 수치는 이 마일스톤 밖이며 [NewLegionStory-Roadmap.md](NewLegionStory-Roadmap.md) M2에 있다.

## 8. Decisions (this milestone)

| Item | Status |
|---|---|
| 맵 타입 MapleTile + `RigidbodyComponent` | Decided |
| PC만. 모바일은 나중에 | Decided. 모바일 → 로드맵 나중에 할 일 |
| 첫 제작은 뉴리젼 아일랜드. 마을 맵은 만들지 않음 | Decided. 2026-12-01 사용자 확인. 마을 맵 → M2 |
| 시작 A, 직업 길 B 전사 / C 궁수 / D 도적 / E 마법사 | Decided |
| 섬을 끝내면 직업별 마을로 가는 구조 | Decided. 마을 맵 자체 → M2 |
| 마을 고유 이름 | Pending. M1 출구 문구를 확정할 때. 그 전에는 전사의 마을, 궁수의 마을, 도적의 마을, 마법사의 마을 |
| 길마다 몬스터 종류와 수 | Pending. Phase 4에서 전사 길을 만들 때 |
| 혼자 플레이로 섬을 지나 출구에 도착 | Decided |
| 판·점수·리셋 없음. 이어 하는 월드 | Decided |
| 로그인 버튼 뒤 캐릭터 생성·선택·삭제. 시작하면 섬에서 태어남 | Decided. 2026-12-01. 계정 입력칸 없음 |
| 닉네임은 월드에서 하나만 | Decided. `GlobalDataStorage` |
| 닉네임 길이 | Decided. 2026-12-02. 한글만 2~8자, 영문만 4~16자. 혼용·숫자·공백·특수문자 거절. 영문은 소문자로 중복 비교 |
| 기본 외형 후보의 개수와 모습 | Pending. Phase 1 생성 화면을 만들기 전에 |
| 한 계정의 캐릭터 수 상한 | Pending. Phase 1 목록을 만들기 전에 |
| 튜토리얼 앞부분 세 맵 | Decided. 2026-12-02. `HillOfBeginning` → `LuckyRoad`(니나) → `BaileyHouse`(베일리) |
| 버프 확률과 시간, 강화 수치, 분해 결과 | Pending. 세 맵 설명을 구현할 때 |
| 베일리의 집 다음 구간 | Pending. 직업 갈래로 이어지지만 연결 맵은 아직 없다 |

## 9. Plan changes

| When | Type | What changed | Reason | Impact |
|---|---|---|---|---|
| 2026-12-01 | Add | M1 기획서를 새로 작성 | 클래식 메이플형 시작 섬과 네 직업 갈래가 확정됨 | 체크리스트는 모두 ⬜. 구현 없음 |
| 2026-12-01 | Modify | 이번 구현은 마을 맵 없이 뉴리젼 아일랜드만 | 사용자가 섬까지만 먼저 만들자고 확인함 | 체크리스트 상태 변화 없음. Phase 1 상세 계획 추가 |
| 2026-12-01 | Modify | 작업 맵 파일을 `map/newregion-island.map`으로 확정 | 사용자가 그 이름으로 맵을 새로 만들었다. `TileMapMode` 0 | 템플릿 이름 변경 과제는 시작 맵 지정으로 바뀜. 상태는 ⬜ |
| 2026-12-01 | Add | 로그인 버튼, 닉네임 중복 확인, 기본 외형, 캐릭터 시작과 삭제 | 사용자가 월드 입장 직후 흐름을 이렇게 정함 | 새 Phase 1. 모두 ⬜. 걷기·직업 선택은 Phase 2로 밀림. 구현 없음 |
| 2026-12-01 | Modify | 출시용 시작 맵은 Set Starting Map | 기본 제작 가이드의 맵 관리는 Hierarchy 또는 Map List다. 속성 창에 섹터 칸은 없다 | Phase 1의 태어남 조건. 상태는 ⬜ |
| 2026-12-02 | Add | 닉네임은 한글 2~8자 또는 영문 4~16자 | 사용자가 이름표에 맞는 상한을 이렇게 정함 | Phase 1 생성 검증에 길이 거절이 추가됨. 상태는 ⬜ |
| 2026-12-02 | Add | 시작의 언덕, 행운이 가득한 길, 베일리의 집 | 사용자가 캐릭터 시작 뒤의 앞부분을 이렇게 정리함 | 새 Phase 2. 모두 ⬜. 걷기·직업 선택은 Phase 3으로 밀림. 태어나는 맵 아이디는 `HillOfBeginning` |
