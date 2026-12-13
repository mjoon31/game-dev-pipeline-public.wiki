[홈](https://github.com/mjoon31/game-dev-pipeline-public/wiki) | [전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents)

# 공용 Unity 에디터 도구

> AI 협업과 개발 도구

[포트폴리오 상세 페이지 | 핵심 시스템](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#systems)

햄포차에서 만든 제작 도구를 별도 패키지로 관리합니다.<br>
작품에서 사용할 프리팹과 데이터는 각 프로젝트가 지정합니다.<br>
공용 도구를 수정해도 기존 작품에는 선택한 버전만 적용합니다.

![공용 도구의 중복 처리 검사 — 씬에 놓이는 프리팹과 등록되는 격자 규칙은 서로 다른 대상입니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/07_Tools.png)

[도식 07 설명](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-07) | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/07_Tools.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/07_Tools.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/07_Tools.mmd)

<p><br></p>

<p><br></p>

## 도구별 변경 범위

<div><br></div>

실행 결과를 확인한 범위는 씬 배치와 격자 등록입니다.

<p><br></p>

<p><br></p>

### 씬 초기 구성

- **변경하는 대상** — 지정한 부모 아래에 빠져 있는 프리팹
- **유지하는 대상** — 기존 배치와 직접 조정한 위치

<p><br></p>

<p><br></p>

### 콘텐츠 데이터

- **변경하는 대상** — 기준값과 다른 필드만 일괄 수정
- **유지하는 대상** — 나머지 값과 오류 발생 시 복구할 기존 데이터

<p><br></p>

<p><br></p>

### 저장 ID

- **변경하는 대상** — 값이 비어 있는 항목과 선택한 복제본
- **유지하는 대상** — 기존에 발급한 ID

<p><br></p>

<p><br></p>

### UI 편집

- **변경하는 대상** — 글꼴과 줄바꿈을 미리 본 뒤 선택한 항목
- **유지하는 대상** — 선택하지 않은 UI

<p><br></p>

<p><br></p>

### 소품 그림자

- **변경하는 대상** — 수정한 소품의 그림자만 다시 굽기
- **유지하는 대상** — 나머지 소품의 그림자

<p><br></p>

<p><br></p>

## 씬 배치 도구를 두 번 실행한 결과

<div><br></div>

같은 씬에서 지정한 부모 오브젝트 아래에 대상 프리팹이 있는지 먼저 확인합니다.<br>
2026년 12월 11일 원본 게임이 없는 별도 Windows 환경에서 Unity 2022.3.62f3으로 제작 도구 1.0.0의 배포본과 개발본을 각각 시험했습니다.

- **첫 실행** — 빠진 프리팹 1개 배치
- **같은 조건으로 재실행** — 기존 프리팹을 유지하고 추가 배치 0개
- **씬 저장 후 다시 열기** — 직접 조정한 위치와 연결된 참조 유지

<p><br></p>

<p><br></p>

## 프리팹 등록 도구와의 차이

<div><br></div>

씬 초기 구성은 실제 오브젝트의 중복 배치를 검사합니다.<br>
프리팹 등록 도구는 모델의 점유 칸과 바닥 기준점을 제안하고 배치에 사용할 규칙을 저장합니다.<br>
햄포차에서 확인한 신규 규칙 3개와 재등록 0개는 별도의 Edit Mode 시험 결과입니다.

[프리팹 격자 일괄 등록](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Grid-Registration) | [환경별 검증 결과](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Validation)

---

다음 문서 | [검증과 작업 인계](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Work-Handoff)
