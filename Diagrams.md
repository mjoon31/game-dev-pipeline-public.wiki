[홈](https://github.com/mjoon31/game-dev-pipeline-public/wiki) | [전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents)

# 게임 제작 파이프라인 도식 10종

> 제작 과정

[포트폴리오 상세 페이지](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/) | [저장소 목차](https://github.com/mjoon31/game-dev-pipeline-public) | [작업 양식 4종](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Templates)

각 도식에 상세 페이지의 해당 구간과 실제 개발 기록을 연결했습니다.<br>
그림은 작업 순서와 판단 기준을 설명하기 위해 다시 그렸습니다.<br>
시험 결과는 연결된 문서에 기재된 환경과 버전에 한정됩니다.

PNG는 이미지로 저장할 때, SVG는 확대해서 볼 때, Mermaid는 작업 순서를 수정할 때 사용할 수 있습니다. Mermaid의 배치는 렌더링 환경에 따라 달라집니다.

- **01 [게임 제작 파이프라인](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-01)**
  - 운영 구조 — [파이프라인 구성과 사용 방법](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Overview)
- **02 [리뷰에서 첫 콘텐츠까지](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-02)**
  - 제작 절차 — [게임 리뷰에서 작품별 Unity 프로젝트까지](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Workflow)
- **03 [Codex 작업 요청과 검수](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-03)**
  - 햄포차 사례 — [Codex 활용과 역할 분담](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration)
- **04 [기획과 구현 범위 교차 검토](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-04)**
  - 검토 사례 — [Codex 활용과 역할 분담](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration)
- **05 [기획 변경과 중단 작업 복원](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-05)**
  - 격리 시험 재구성 — [검증과 작업 인계](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Work-Handoff)
- **06 [Unity 자동 검사와 직접 검수](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-06)**
  - Windows 실행 기록 — [환경별 검증 결과](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Validation)
- **07 [공용 도구의 중복 처리 검사](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-07)**
  - 서로 다른 두 시험 — [공용 Unity 에디터 도구](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Unity-Editor-Tools)
- **08 [승인한 파일만 공개 동기화](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-08)**
  - 햄포차 사례 — [반복 작업과 Git 자동화](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Git-Automation)
- **09 [개발 환경별 역할과 권한](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-09)**
  - 개인 적용과 가상 시험 — [프로젝트 확장 계획](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Roadmap)
- **10 [팀 프로젝트 확장 계획](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-10)**
  - 향후 계획 — [프로젝트 확장 계획](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Roadmap)

<p><br></p>

<p><br></p>

<a id="diagram-01"></a>

## 01 게임 제작 파이프라인

<div><br></div>

[프로젝트 개요](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#overview) | 운영 구조 | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/01_Pipeline.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/01_Pipeline.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/01_Pipeline.mmd)

![게임 제작 파이프라인 — 리뷰에서 시작한 기획을 작품별 개발과 공용 도구에 연결합니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/01_Pipeline.png)

개발자가 목표와 권한을 정하고 필요할 때 기획, 구현, QA 검토를 나눕니다.

도식의 캐릭터 제작과 별도로 [UI, 시각 효과와 오디오](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Workflow#game-assets)를 관리합니다. 작품에 사용할 버전을 정하기 전에 화면과 소리를 함께 비교하는 절차입니다.

[파이프라인 구성과 사용 방법](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Overview) | [공용 프로토타입 실행과 저장 복원](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Prototype)

<p><br></p>

<p><br></p>

<a id="diagram-02"></a>

## 02 리뷰에서 첫 콘텐츠까지

<div><br></div>

[제작 과정](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#workflow) | 제작 절차 | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/02_Workflow.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/02_Workflow.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/02_Workflow.mmd)

![리뷰에서 첫 콘텐츠까지 — 한 판에서 확인할 질문을 정하고 플레이 결과에 따라 다음 작업을 선택합니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/02_Workflow.png)

가상 예시로 시간 표시만 바꿔 경로 선택을 비교합니다. 실제 시험 결과와 구분합니다.

[게임 리뷰에서 작품별 Unity 프로젝트까지](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Workflow) | [공용 프로토타입 실행과 저장 복원](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Prototype)

<p><br></p>

<p><br></p>

<a id="diagram-03"></a>

## 03 Codex 작업 요청과 검수

<div><br></div>

[담당 작업](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#contributions) | 햄포차 사례 | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/03_Request.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/03_Request.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/03_Request.mmd)

![Codex 작업 요청과 검수 — 손님이 보이는 위치와 주문을 받는 범위를 각각 확인했습니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/03_Request.png)

해당 회차에서 플레이 모드와 Android 실기기 조작감은 확인하지 않았습니다.

[Codex 활용과 역할 분담](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration) | [손님 배치와 주문 수락 범위 조정](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Orders)

<p><br></p>

<p><br></p>

<a id="diagram-04"></a>

## 04 기획과 구현 범위 교차 검토

<div><br></div>

[담당 작업](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#contributions) | 검토 사례 | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/04_Roles.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/04_Roles.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/04_Roles.mmd)

![기획과 구현 범위 교차 검토 — 시작 시 역할 선택과 진행 중 역할 변경을 별도 기능으로 구분했습니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/04_Roles.png)

세 역할은 독립적으로 자료를 검토했습니다. 진행 중 변경은 추가 시험이 필요합니다.

[Codex 활용과 역할 분담](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration) | [기획과 구현 범위 교차 검토](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Cross-Review)

<p><br></p>

<p><br></p>

<a id="diagram-05"></a>

## 05 기획 변경과 중단 작업 복원

<div><br></div>

[개발과 문제 해결](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#problem-solving) | 격리 시험 재구성 | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/05_Handoff.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/05_Handoff.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/05_Handoff.mmd)

![기획 변경과 중단 작업 복원 — 완료한 기록이 언제 다시 대기하고, 어떤 조건에서 다음 작업이 열리는지 비교합니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/05_Handoff.png)

기획 재검토와 중단 복원은 별도 사례입니다. 인계 준비와 실제 완료를 구분합니다.

[검증과 작업 인계](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Work-Handoff) | [작업 상태 복원과 인계](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Resume)

<p><br></p>

<p><br></p>

<a id="diagram-06"></a>

## 06 Unity 자동 검사와 직접 검수

<div><br></div>

[개발과 문제 해결](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#problem-solving) | Windows 실행 기록 | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/06_Unity.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/06_Unity.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/06_Unity.mmd)

![Unity 자동 검사와 직접 검수 — 2026년 12월 11일 공용 PoC의 한 실행에서 네 단계를 확인했습니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/06_Unity.png)

네 단계는 통과했습니다. 경고가 있었고 당시 소스 커밋과 직접 플레이 평가는 미확인입니다.

[환경별 검증 결과](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Validation) | [공용 프로토타입 실행과 저장 복원](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Prototype)

<p><br></p>

<p><br></p>

<a id="diagram-07"></a>

## 07 공용 도구의 중복 처리 검사

<div><br></div>

[핵심 시스템](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#systems) | 서로 다른 두 시험 | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/07_Tools.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/07_Tools.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/07_Tools.mmd)

![공용 도구의 중복 처리 검사 — 씬에 놓이는 프리팹과 등록되는 격자 규칙은 서로 다른 대상입니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/07_Tools.png)

씬 배치는 공용 도구 배포본과 개발본, 격자 등록은 햄포차의 격리된 Edit Mode에서 시험했습니다.

[공용 Unity 에디터 도구](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Unity-Editor-Tools) | [프리팹 격자 일괄 등록](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Grid-Registration)

<p><br></p>

<p><br></p>

<a id="diagram-08"></a>

## 08 승인한 파일만 공개 동기화

<div><br></div>

[핵심 시스템](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#systems) | 햄포차 사례 | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/08_Sync.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/08_Sync.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/08_Sync.mmd)

![승인한 파일만 공개 동기화 — 개발 기록을 한 곳에서 관리하고 공개 대상만 별도 저장소에 반영했습니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/08_Sync.png)

햄포차 개발 브랜치의 기록입니다. 이 자료 저장소에서 공개 동기화를 실행한 결과는 아닙니다.

[반복 작업과 Git 자동화](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Git-Automation) | [승인 파일 공개 동기화](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Public-Sync)

<p><br></p>

<p><br></p>

<a id="diagram-09"></a>

## 09 개발 환경별 역할과 권한

<div><br></div>

[담당 작업](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#contributions) | 개인 적용과 가상 시험 | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/09_Profiles.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/09_Profiles.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/09_Profiles.mmd)

![개발 환경별 역할과 권한 — 프로젝트의 소유권과 승인 주체에 따라 AI가 검토할 수 있는 범위를 정합니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/09_Profiles.png)

회사와 팀은 입력 조건과 기록 분리만 시험했습니다. 실제 조직 도입이나 권한 강제는 미검증입니다.

[프로젝트 확장 계획](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Roadmap) | [역할 분담](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration)

<p><br></p>

<p><br></p>

<a id="diagram-10"></a>

## 10 팀 프로젝트 확장 계획

<div><br></div>

[개발과 문제 해결](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#problem-solving) | 향후 계획 | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/10_Roadmap.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/10_Roadmap.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/10_Roadmap.mmd)

![팀 프로젝트 확장 계획 — 한 기능을 시범 적용하고 실제 병목에 따라 다음 검증 범위를 정합니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/10_Roadmap.png)

실제 팀 정책과 코드 리뷰 절차에 맞춰 적용할 계획입니다. 현재 팀 도입 실적은 없습니다.

[프로젝트 확장 계획](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Roadmap) | [현재 시험한 범위](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Validation)

---

다음 문서 | [Codex 역할 분담](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration)
