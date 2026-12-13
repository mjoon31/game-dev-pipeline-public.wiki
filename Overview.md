[홈](https://github.com/mjoon31/game-dev-pipeline-public/wiki) | [전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents)

# 파이프라인 구성과 사용 방법

> 제작 과정

[포트폴리오 상세 페이지 | 프로젝트 개요](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#overview)

기능별로 작업 대화를 나눠도 결정한 규칙과 남은 시험을 찾을 수 있도록 요청과 인계 기준을 정했습니다.

![게임 제작 파이프라인 — 리뷰에서 시작한 기획을 작품별 개발과 공용 도구에 연결합니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/01_Pipeline.png)

[전체 구성 설명](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-01) | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/01_Pipeline.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/01_Pipeline.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/01_Pipeline.mmd)

- **분야** — AI 협업과 게임 개발 자동화
- **개발 기간** — 2026년 12월
- **개발 인원** — 1명, 개인 프로젝트
- **담당 작업** — 파이프라인 구조 설계, Codex 작업 관리, Unity 검증

<p><br></p>

<p><br></p>

## 기획에서 구현까지 이어지는 두 가지 판단

<div><br></div>

[기획과 PoC](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Workflow)에서는 한 판을 더 해보고 싶은 이유를 찾습니다.<br>
다시 도전할 때 바뀐 선택과 그 이유를 기록하고, 채택한 규칙만 제작 명세에 옮깁니다.

[독립 QA](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration)에서는 그 규칙이 실제 게임에서 지켜지는지 확인합니다.<br>
예를 들어 귀환한 뒤에만 보상을 받는 규칙을 채택했다면 정상 귀환, 귀환 실패, 저장 후 재접속을 각각 확인해야 합니다.<br>
한 번 보상이 지급된 기록만으로는 나머지 조건을 판단할 수 없습니다.

<p><br></p>

<p><br></p>

## 작업을 맡길 때

<div><br></div>

목표와 수정할 수 있는 범위, 유지할 동작, 완료를 판단할 조건을 함께 정합니다.<br>
예를 들어 한 판을 시작할 때 역할을 고르는 기능과 진행 중 역할을 바꾸는 기능은 각각 완료 조건을 정합니다.

[기획과 구현 범위 교차 검토](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Cross-Review)

<p><br></p>

<p><br></p>

## 작업을 이어받을 때

<div><br></div>

확정한 규칙과 변경된 파일을 확인하고, 마지막 테스트가 어떤 버전에서 무엇을 검증했는지 대조합니다.<br>
직접 플레이가 남은 항목은 자동 검사 결과와 구분합니다.

[작업 상태 복원과 인계](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Work-Handoff)

<p><br></p>

<p><br></p>

## 다음 게임에 적용할 때

<div><br></div>

[공용 게임 에셋](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Workflow#game-assets)은 화면과 소리에 필요한 제작 자료를 관리하고, 공용 에디터 도구는 Unity에서 반복하는 배치와 편집 작업을 담당합니다.

작품마다 기획, 코드, 프리팹과 데이터는 분리합니다.<br>
공용 프로젝트에서 한 판을 시험하고, 본 제작에는 필요한 에디터 도구와 검증 절차만 가져갑니다.<br>
도구가 업데이트돼도 기존 게임은 선택한 버전을 유지합니다.

[공용 도구 관리](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Unity-Editor-Tools) | [전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents)

---

다음 문서 | [리뷰에서 Unity 제작까지](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Workflow)
