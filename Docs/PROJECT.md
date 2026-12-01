# New Legion Story — 현재 요구

- 문서 버전: **0.4.3**
- 상태: M1은 뉴리젼 아일랜드만. Phase 1 상세 계획 작성됨. 구현 없음.
- 스냅샷: [versions/v0.4.0.md](versions/v0.4.0.md)
- 기획서: [NewLegionStory-M1-GDD.md](NewLegionStory-M1-GDD.md)
- Phase 1: [NewLegionStory-M1-Phase1.md](NewLegionStory-M1-Phase1.md)
- 로드맵: [NewLegionStory-Roadmap.md](NewLegionStory-Roadmap.md)
- 갱신: 2026-12-01

## 한 줄

PC용 클래식 메이플 조작으로, 뉴리젼 아일랜드에서 네 직업이 갈라지고 각자 마을로 나가는 새 월드를 만든다.

## 확정

| # | 요구 | 버전 |
|---|---|---|
| 1 | 플랫폼은 메이플스토리 월드다 | 0.1.0 |
| 2 | 클래식 메이플 스토리를 가져오지 않고, 다른 이야기로 재구성한다 | 0.1.0 |
| 3 | 스킬셋은 새로 설계한다 | 0.1.0 |
| 4 | 스킬 이펙트를 포함한 연출은 새로 만든다 | 0.1.0 |
| 5 | 이미지와 스킬 이펙트 제작은 AI를 주로 쓴다 | 0.1.0 |
| 6 | 요구가 바뀌면 `Docs/` 버전과 git 태그로 남긴다 | 0.1.0 |
| 7 | 문서 정리와 코드 구현은 Cursor가 한다. Claude Code는 연결하지 않는다 | 0.3.0 |
| 8 | 느낌은 메이플랜드·메이플플래닛이다. 이야기와 스킬·이펙트는 새로 만들고, 몬스터·퀘스트 형식·지형은 필요할 때 기존 자원을 쓴다 | 0.4.0 |
| 9 | 지금은 PC만. 큰 대륙 두 개 중 먼저 뉴리젼 아일랜드를 만든다 | 0.4.0 |
| 10 | A에서 전사·궁수·도적·마법사를 고르고 B·C·D·E로 갈라진다. 섬 다음에는 직업별 마을과 자유 육성이다 | 0.4.0 |
| 11 | 맵은 MapleTile (`TileMapMode` 0), Body는 `RigidbodyComponent`다. M1의 개발 범위는 마을행 출구까지다 | 0.4.0 |
| 12 | 판이 없다. 점수로 승패가 갈리거나 한 판이 리셋되지 않고, 섬에서 마을로 이어 간다 | 0.4.1 |

## 아직 정하지 않은 것

- 네 마을의 고유 이름. 페리온·헤네시스·커닝시티·엘리니아는 구조 비유다
- 주인공, 세력, 두 번째 대륙의 이름
- 길마다 놓을 몬스터 종류와 수
- 직업별 신규 스킬의 이름과 효과

템플릿이 넣어 둔 몬스터 AI 샘플과 맵 3개(`TileMapTemplate`, `RectTileMapTemplate`, `SideViewRectTileMapTemplate`)는 게임 컨텐츠가 아니다. 첫 구현 맵은 사용자가 만든 `map/newresion-island.map`이다. `TileMapMode`는 0이다. 섹터 등록은 아직이다.
