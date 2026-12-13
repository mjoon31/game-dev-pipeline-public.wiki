[홈](https://github.com/mjoon31/game-dev-pipeline-public/wiki)

# 전체 목차

[저장소 소개](https://github.com/mjoon31/game-dev-pipeline-public) | [도식 10종](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams) | [작업 양식](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Templates)

## 포트폴리오 항목별 개발 기록

각 제목은 [포트폴리오 상세 페이지](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/)의 해당 구간으로 연결됩니다.

### [01 프로젝트 개요](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#overview)

작업 요청과 인계 기준, 새 작품에서 재사용하는 범위

- [파이프라인 구성](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Overview)
- [도식 01 전체 구조](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-01)

### [02 제작 과정](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#workflow)

리뷰와 기획, 캐릭터와 공용 에셋 제작 절차, 대표 한 판의 구현과 테스트

- [제작 단계](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Workflow)
- [캐릭터 스타일 비교 계획](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Character-Style)
- [UI, 시각 효과, 배경음악과 효과음](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Workflow#game-assets)
- [공용 PoC 실행 결과](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Prototype)
- [도식 02 제작 흐름](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-02)
- [Unity 검사](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-06)

### [03 담당 작업](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#contributions)

직접 결정한 범위와 Codex에 맡긴 기획, 개발, QA 검토

- [공용 에셋 제작과 검수 스킬](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration#asset-skills)
- [스킬 설치 확인 범위](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Validation#skill-check)
- [프로젝트별 스킬](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration)
- [교차 검토 사례](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Cross-Review)
- [도식 04 교차 검토](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-04)
- [AI 작업 요청](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-03)

### [04 핵심 시스템](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#systems)

프로젝트 연동과 AI 작업 배정, 검증과 인계, 공용 도구 관리

- [Git 자동화](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Git-Automation)
- [공용 도구](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Unity-Editor-Tools)
- [외부 SDK 연동 도구 설계](https://github.com/mjoon31/game-dev-pipeline-public/wiki/SDK-Integration)
- [Unity 클라이언트와 백엔드, DB 협업 설계](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Client-Backend-DB)
- [작업 인계](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Work-Handoff)
- [도식 07 중복 처리](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-07)
- [공개 동기화](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-08)

### [05 개발과 문제 해결](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#problem-solving)

기획 변경, 중복 배치, 작업 중단에 대한 시험 조건과 결과

- [검증 기록](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Validation)
- [작업 복원](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Resume)
- [팀 확장 계획](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Roadmap)
- [팀 개발 확장과 지속 관리 계획](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Team-Operations)
- [도식 05 작업 복원](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-05)
- [개발 환경별 운영](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-09)
- [팀 확장 계획 도식](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-10)

### [06 교육 및 자료](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#resources)

OpenAI Academy 교육 과정과 수료 이력

- [Codex Pathway 수료증](https://oaiacademy.credential.net/4f9a2788-a271-4d18-aa24-e113ba09553d)

<a id="checks"></a>

## 주요 검증 사례

- **기획 변경 후 이전 결과 처리**<br>
  기획을 다시 검토하면 구현과 검증이 대기로 돌아갑니다. 이전 결과는 이력에 남습니다. [선행 조건 변경 시험](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Work-Handoff)
- **씬 배치 도구 재실행**<br>
  첫 실행에서 프리팹 1개를 배치했고, 재실행 시 추가 배치는 0개였습니다. 씬을 다시 열어도 위치와 참조가 유지됐습니다. [배포본과 개발본 비교](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Unity-Editor-Tools)
- **대화 중단 후 작업 복원**<br>
  남은 QA를 마치고 결과를 기록하자 인계 상태가 착수 가능으로 바뀌었습니다. [복원 전후 상태 비교](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Resume)

위 세 사례는 내부 시험 기록을 요약한 자료입니다.<br>
기획 변경 사례는 격리 시험을 게임 제작 단계로 재구성했습니다.<br>
회사와 팀의 협업 방식은 가상 자료로 확인한 범위와 향후 적용 계획을 구분했습니다.

<a id="ham-pocha"></a>

## 햄포차에 적용한 사례

- **작업 분담** — [손님 배치와 주문 수락 범위 조정](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Orders)
  - [AI 작업 분담과 검수](https://github.com/mjoon31/ham-pocha/wiki/AI-Workflow)
- **GitHub Actions** — [승인 파일 31개 비교](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Public-Sync)
  - [공개 동기화 과정](https://github.com/mjoon31/ham-pocha/wiki/AI-Automation)
- **Unity 에디터** — [격자 규칙 일괄 등록과 Undo](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Grid-Registration)
  - [에디터 도구](https://github.com/mjoon31/ham-pocha/wiki/AI-Editor-Tools)
  - [격자 등록 시험 기록](https://github.com/mjoon31/ham-pocha/blob/main/Docs/Test/Logs/2026-11-21_grid-registration.md)
- **Android 업데이트** — [포차 실내 끼임 수정과 실기기 검수](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Android-Review)
  - [기존 Android 테스트 계획](https://github.com/mjoon31/ham-pocha/blob/main/Docs/Test/Android_Test_Plan.md)

Android 테스트 계획은 검수 항목을 설명하는 참고 자료입니다. 업데이트 당시 직접 확인한 결과는 해당 사례에 따로 기록했습니다.

## 작업 양식

- [작업 요청서](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Task-Request)
- [작업 인계서](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Task-Handoff)
- [검수 체크리스트](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Review-Checklist)
- [테스트 보고서](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Test-Report)
