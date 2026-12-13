# 게임 제작 파이프라인

게임 리뷰에서 찾은 아이디어를 Unity에서 한 판으로 구현하고, 검증한 작업 절차와 도구를 다음 게임에 활용합니다.<br>
이 Wiki에는 직접 정한 기준, Codex와 나눈 작업, 실제 시험에서 확인한 범위를 정리했습니다.

**[전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents)**  /  [도식 10종](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams)  /  [작업 양식 4종](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Templates)  /  [저장소 소개](https://github.com/mjoon31/game-dev-pipeline-public)

<p><br></p>

<p><br></p>

## 제작 흐름

<div><br></div>

![게임 리뷰와 기획, Unity 제작 및 검증 과정을 연결한 전체 도식](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/01_Pipeline.png)

- **[리뷰에서 첫 콘텐츠까지](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Workflow)** — 아이디어를 검증할 질문으로 바꾸고, 시제품에서 확인한 결과를 본 제작에 연결합니다.
- **[캐릭터와 공용 에셋](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Workflow#game-assets)** — 캐릭터 모델 검토와 UI, 시각 효과, 오디오의 제작 절차를 구분합니다.
- **[Codex와 역할 분담](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration)** — 작업 범위를 정하고 기획, 구현, 검증 결과를 대조합니다.

<p><br></p>

<p><br></p>

## 개발 과정에서 해결한 문제

### 손님이 화면 밖으로 나가거나 주문이 잘 잡히지 않을 때

햄포차에서 손님 배치와 주문 판정 범위를 각각 조정했습니다. [화면 위치와 주문 거리 검사](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Orders)에서 실제 확인한 조건과 실기기에서 남은 검사를 구분했습니다.

<p><br></p>

<p><br></p>

### 같은 도구를 두 번 실행했을 때

[씬 배치 시험](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Unity-Editor-Tools)에서는 재실행 시 추가 배치가 0개였습니다. [격자 규칙 등록 시험](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Grid-Registration)에서는 새 규칙 3개만 저장하고 실행 취소 후 기존 규칙이 유지되는지 확인했습니다.

<p><br></p>

<p><br></p>

### 기획이 바뀌거나 작업이 중단됐을 때

[기획을 다시 검토한 경우](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Work-Handoff)와 [중단된 작업을 이어받은 경우](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Resume)를 따로 정리했습니다. 시험을 마친 뒤 다음 담당자가 착수할 수 있는 시점도 확인합니다.

<p><br></p>

<p><br></p>

## 검증 기록과 확장 계획

<div><br></div>

- [환경별 검증 결과](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Validation) — Unity, Windows, Android에서 확인한 범위와 남은 항목
- [향후 확장 계획](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Roadmap) — 캐릭터 스타일, SDK 연동, 서버 협업과 팀 운영 설계

[포트폴리오 상세 페이지](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/) | [햄포차 Wiki](https://github.com/mjoon31/ham-pocha/wiki)
