[홈](https://github.com/mjoon31/game-dev-pipeline-public/wiki) | [전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents)

# AI 수정 범위 통제와 기존 기능의 회귀 방지

> AI 협업과 개발 도구 | 변경 통제와 독립 QA

[포트폴리오 상세 페이지 | 사례 4](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#shadow-regression)

AI에 작업을 맡기기 전에 **수정할 범위와 유지할 동작**을 정합니다. 작업 후에는 독립 QA가 변경 내역과 실행 기록을 대조해 기존 기능에 문제가 생겼는지 확인합니다.<br>햄포차에서 나무 그림자를 고치다 몬스터와 풀의 그림자까지 달라진 사례를 바탕으로 이 절차를 보완했습니다.

<details open>
<summary><strong>나무</strong></summary>

| 나무 보정 전 | 나무 보정 후 |
| --- | --- |
| [![양쪽 나무 그림자가 없는 꽃바람 숲](https://raw.githubusercontent.com/wiki/mjoon31/game-dev-pipeline-public/images/Shadow-Regression/Tree-Before.png)](https://raw.githubusercontent.com/wiki/mjoon31/game-dev-pipeline-public/images/Shadow-Regression/Tree-Before.png) | [![세 나무 모두 그림자가 보이는 꽃바람 숲](https://raw.githubusercontent.com/wiki/mjoon31/game-dev-pipeline-public/images/Shadow-Regression/Tree-After.png)](https://raw.githubusercontent.com/wiki/mjoon31/game-dev-pipeline-public/images/Shadow-Regression/Tree-After.png) |

좌우 나무의 그림자 복원 및 가운데 나무의 기존 그림자 유지.

</details>

<details>
<summary><strong>몬스터</strong></summary>

| 나무 보정 전 | 나무 보정 후 |
| --- | --- |
| [![나무 보정 전 크루상의 그림자](https://raw.githubusercontent.com/wiki/mjoon31/game-dev-pipeline-public/images/Shadow-Regression/Flower-Forest-Before.png)](https://raw.githubusercontent.com/wiki/mjoon31/game-dev-pipeline-public/images/Shadow-Regression/Flower-Forest-Before.png) | [![나무 보정 후에도 크루상의 윤곽이 유지된 그림자](https://raw.githubusercontent.com/wiki/mjoon31/game-dev-pipeline-public/images/Shadow-Regression/Flower-Forest-Restored.png)](https://raw.githubusercontent.com/wiki/mjoon31/game-dev-pipeline-public/images/Shadow-Regression/Flower-Forest-Restored.png) |

나무 수정 전후 몬스터의 그림자 형상 유지.

</details>

<details>
<summary><strong>풀</strong></summary>

| 나무 보정 전 | 나무 보정 후 |
| --- | --- |
| [![단풍 숲의 풀 그림자](https://raw.githubusercontent.com/wiki/mjoon31/game-dev-pipeline-public/images/Shadow-Regression/Grass-Before.png)](https://raw.githubusercontent.com/wiki/mjoon31/game-dev-pipeline-public/images/Shadow-Regression/Grass-Before.png) | [![단풍 숲의 풀 그림자 유지](https://raw.githubusercontent.com/wiki/mjoon31/game-dev-pipeline-public/images/Shadow-Regression/Grass-After.png)](https://raw.githubusercontent.com/wiki/mjoon31/game-dev-pipeline-public/images/Shadow-Regression/Grass-After.png) |

나무 수정 전후 풀의 그림자 위치와 형상 유지.

</details>

<p><br></p>

<p><br></p>

## 수정 범위를 정하고 결과를 확인하는 절차

<div><br></div>

**작업 전**<br>
공용 코드와 에셋을 함께 쓰는 대상을 찾습니다. 나무만 수정하도록 범위를 지정하고 몬스터와 풀의 정상 화면을 남깁니다.

**작업 후**<br>
바뀐 파일과 참조를 확인하고 같은 구도에서 화면을 비교합니다. 나무를 복구해도 다른 그림자가 달라지면 인계를 보류합니다.

**독립 QA**<br>
구현을 맡은 대화와 별도의 대화에서 변경 내역과 시험 근거를 검토합니다. 주요 변경은 격리된 환경에서 재현한 뒤 통합합니다.

**별도 Unity 시험 결과**<br>지정한 그림자만 바꾼 경우는 통과했습니다. 주변 그림자를 지우거나 모양을 바꾼 경우는 두 가지 모두 검출했습니다.

QA는 실행 기록과 화면을 대조했습니다. 별도 세션에서 같은 시험을 다시 실행하지는 않았습니다.

통합 모의시험에서는 승인 범위를 벗어나거나 필수 검수 기록이 빠진 수정본을 보류했습니다. 실제 작품 적용과 실기기 검증, 비용 절감 효과는 아직 확인하지 않았습니다.

[소품 그림자 도구](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Unity-Editor-Tools#shadow) | [독립 QA의 역할](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration)

[햄포차의 그림자 수정 과정 보기](https://github.com/mjoon31/ham-pocha/wiki/Tree-Shadow-Fix)
