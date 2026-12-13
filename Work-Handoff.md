[홈](https://github.com/mjoon31/game-dev-pipeline-public/wiki) | [전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents)

# 검증과 작업 인계

> AI 협업과 개발 도구

[포트폴리오 상세 페이지 | 개발과 문제 해결](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#problem-solving)

작업마다 선행 조건과 완료 근거를 기록합니다.<br>
새 대화에서는 저장된 상태와 실제 변경 파일, 테스트 결과를 대조해 남은 작업부터 재개합니다.

![기획 변경과 중단 작업 복원 — 완료한 기록이 언제 다시 대기하고, 어떤 조건에서 다음 작업이 열리는지 비교합니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/05_Handoff.png)

[도식 05 설명](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-05) | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/05_Handoff.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/05_Handoff.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/281b224a7e2a491835950a2fe6e3b1bab950c3b0/Diagrams/05_Handoff.mmd)

<p><br></p>

<p><br></p>

## 기획이 바뀌었을 때

<div><br></div>

이전 규칙을 기준으로 통과한 시험 결과를 새 규칙에 그대로 쓰지 않도록, 선행 작업이 다시 열리면 뒤따르는 작업도 대기 상태로 변경합니다.

| 시점 | 기획 | 구현 | 검증 |
|---|---|---|---|
| 검증 완료 | 완료 | 완료 | 완료 |
| 재검토 시작 | 재검토 | 대기 | 대기 |

기획에 직접 연결된 구현뿐 아니라 구현에 의존하는 검증까지 다시 대기합니다.<br>
기존 결과는 이전 기록에서 확인할 수 있지만 새 기획의 완료 근거에서는 빠집니다.

2026년 12월 12일 세 작업의 의존 관계를 시험한 결과를 게임 제작 단계로 재구성한 예시입니다.

<p><br></p>

<p><br></p>

## 대화가 중단됐을 때

<div><br></div>

기획 검토가 끝나고 QA 결과가 남은 상태에서 작업을 중단했습니다.<br>
이전 대화를 받지 않은 에이전트가 기록을 읽고 누락된 시험을 찾았습니다.<br>
시험 결과를 기록하자 인계를 시작할 수 있는 상태가 됐고, 내용을 검토한 뒤 완료로 변경했습니다.

작업 복원, 동시 저장, 기록 손상 등을 포함한 격리 시험 10건이 통과했습니다.<br>
개인 작업 기록은 같은 환경에서 마지막으로 저장한 범위까지 복원합니다.

[작업 상태 복원과 인계](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Resume) | [환경별 검증 결과](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Validation)

---

다음 문서 | [환경별 검증 결과](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Validation)
