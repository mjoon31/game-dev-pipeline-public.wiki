[홈](https://github.com/mjoon31/game-dev-pipeline-public/wiki) | [전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents)

# 공용 게임 시스템 개발 사례

> AI 협업과 개발 도구

[포트폴리오 상세 페이지 | 핵심 시스템](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#shared-game-systems)

햄포차에서 만든 기능을 다른 게임에 옮길 때, 여러 작품에서 유지할 동작과 작품마다 바꿀 데이터를 나눴습니다.<br>
기획서를 보고 필요한 기능을 고른 뒤, 함께 쓰는 기능과 변경할 범위를 확인합니다. 적용한 작품에서 동작과 실패 후 복구를 다시 시험합니다.

<p><br></p>

<p><br></p>

<a id="craft"></a>

## 1. 조리와 제작

<div><br></div>

재료를 넣고 제작을 시작하면 정해진 시간이 지난 뒤 완성품을 받습니다. 필요한 재료와 수량, 제작 시간은 작품별로 정합니다.

<p><br></p>

<p><br></p>

<a id="travel"></a>

## 2. 지역 이동과 복귀

<div><br></div>

이동을 시작하고 원래 장소로 돌아오는 순서를 분리했습니다. 별도 Unity 프로젝트에서 두 목적지의 도착 위치와 보상을 연결하고 공용 코드는 그대로 사용했습니다.

<p><br></p>

<p><br></p>

<a id="enhance"></a>

## 3. 성장과 강화

<div><br></div>

누적 경험치가 기준에 도달하면 레벨이 오릅니다. 강화할 때는 비용을 확인하고 성공 여부에 따라 능력치를 갱신합니다. 작품마다 필요한 경험치와 강화 비용, 성공 확률을 정합니다.

[공용 에디터 도구](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Unity-Editor-Tools) | [지역 이동 검증 결과](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Validation#region-test) | [전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents)

---

다음 문서 | [검증과 작업 인계](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Work-Handoff)
