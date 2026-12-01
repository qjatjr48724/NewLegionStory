# HANDOFF

- 문서 버전: 0.7.0
- 갱신: 2026-12-02

## 지금 상태

캐릭터를 고른 뒤의 앞부분이 세 맵으로 정해졌다. 시작의 언덕 `HillOfBeginning`, 행운이 가득한 길 `LuckyRoad`(니나), 베일리의 집 `BaileyHouse`(베일리)다. 구현은 없다. 디스크의 작업 맵은 아직 `map/newregion-island.map`이다. 직업 길은 이 세 맵 다음이다. 버프 확률과 시간, 강화 수치, 분해 결과는 없다.

## 다음에 할 일

1. 로그인 버튼이 있는 입장 화면을 만든다.
2. 닉네임 중복 확인과 기본 외형 선택으로 캐릭터를 만들게 한다.
3. 시작하면 시작의 언덕에서 태어나게 한다. 맵 파일은 Maker에서 만든다.
4. 니나와 베일리 설명을 이어서 붙인다.

## 지금 추천

로그인 버튼이 있는 입장 화면부터 구현한다. 세 맵 파일은 Maker에서 `HillOfBeginning`부터 만들면 된다.

## 계정·키가 필요한 일

- git 원격 생성과 푸시
- `HillOfBeginning`, `LuckyRoad`, `BaileyHouse` 맵 생성과 출시용 Set Starting Map. 사용자가 Maker에서 한다
- 기본 외형 후보, 캐릭터 수 상한, 버프 확률과 시간, 강화 수치, 분해 결과
- `.cursor/mcp.json`과 `.mcp.json`의 MCP 인증은 이 컴퓨터에만 둔다. git에 넣지 않는다.
