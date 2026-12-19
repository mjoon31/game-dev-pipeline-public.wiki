# 게임 제작 파이프라인

**개발 기간** — 2026.12.12 ~ 2026.12.17

게임 리뷰에서 찾은 아이디어를 Unity에서 핵심 플레이로 구현하고, 검증한 작업 절차와 도구를 다음 게임에 활용합니다.<br>
이 Wiki에는 직접 정한 기준, Codex와 나눈 작업, 실제 시험에서 확인한 범위를 정리했습니다.

**[전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents)**  /  [구성과 절차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams)  /  [작업 양식 4종](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Templates)  /  [저장소 소개](https://github.com/mjoon31/game-dev-pipeline-public)

<p><br></p>

<p><br></p>

## 제작 흐름

<div><br></div>

![게임 리뷰와 기획, Unity 제작 및 검증 과정을 연결한 전체 구성](https://raw.githubusercontent.com/wiki/mjoon31/game-dev-pipeline-public/images/workflow/01_Pipeline.png)

- **[리뷰에서 첫 콘텐츠까지](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Workflow)** — 대표 플레이 구간을 직접 체험하고 상세 기획 진행, 재시험, 보류를 결정합니다.
- **[본 제작과 아키텍처 선정](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Architecture)** — 작품에 맞는 개발 기준을 정하고 기능별 책임을 나눕니다.
- **[기술 결정과 문제 해결](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Decision-Records)** — 구조를 선택한 이유와 실제 변경 내용, 시험 결과를 연결합니다.
- **[캐릭터와 공용 에셋](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Workflow#game-assets)** — 캐릭터 모델 검토와 UI, 시각 효과, 오디오의 제작 절차를 구분합니다.
- **[Codex와 역할 분담](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration)** — 작업 범위를 정하고 기획, 구현, 검증 결과를 대조합니다.

<p><br></p>

<p><br></p>

## 개발 과정에서 확인한 질문

### 본 제작으로 이어갈 만한가?

<div><br></div>

[핵심 플레이](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Workflow)에서 선택이 달라지는 이유를 관찰하고 계획한 분량까지 재미를 이어갈 수 있는지 살펴봅니다.

<p><br></p>

<p><br></p>

### AI가 요청한 기능을 구현했는가?

<div><br></div>

[독립 QA](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration)에서는 원래 요청과 실제 실행 결과를 대조합니다. [교차 검토 사례](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Cross-Review)에서 기존 기록으로 확인한 범위와 추가 시험이 필요한 조건을 구분했습니다.

<p><br></p>

<p><br></p>

### 작업이 중단됐을 때

<div><br></div>

[중단한 작업을 복원한 기록](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Resume)에서 남은 시험을 찾고 다음 담당자에게 인계하기까지의 과정을 확인할 수 있습니다.

<p><br></p>

<p><br></p>

## 공용 도구와 검증 기록

<div><br></div>

- [공용 에디터 도구](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Unity-Editor-Tools) — 카메라 프리뷰, 소품 그림자, 색상과 카툰화, 카메라 페이드, 격자 배치
- [공용 게임 시스템](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Shared-Game-Systems) — 조리와 제작, 지역 이동과 복귀, 성장과 강화
- [파이프라인 검증 결과](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Validation) — 실제 시험에서 확인한 범위와 남은 항목
- [향후 확장 계획](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Roadmap) — 프로젝트별 캐릭터 스타일, SDK 연동, 서버 협업과 팀 운영 설계

[포트폴리오 상세 페이지](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/)
