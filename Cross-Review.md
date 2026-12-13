[홈](https://github.com/mjoon31/game-dev-pipeline-public/wiki) | [전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents)

# 기획과 구현 범위 교차 검토

> 시제품과 작업 복원

[포트폴리오 상세 페이지 | 담당 작업](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#contributions)

한 판을 시작할 때 역할을 선택하는 기능과 진행 중 역할을 변경하는 기획안을 구분한 사례입니다.

![기획과 구현 범위 교차 검토 — 시작 시 역할 선택과 진행 중 역할 변경을 별도 기능으로 구분했습니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/04_Roles.png)

[교차 검토 설명](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-04) | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/04_Roles.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/04_Roles.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/04_Roles.mmd)

[관련 양식 및 작성 예시 | 기능 검수 체크리스트](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Review-Checklist)

<p><br></p>

<p><br></p>

## 자료별 검토 범위

<div><br></div>

Codex에 기획, 구현, QA 관점의 조사를 나누어 맡겼습니다.<br>
각 담당은 같은 작품의 기획서, 게임 코드, 실행 기록을 각각 검토했습니다.

- **기획서** — 진행 중 역할 변경은 후속 제안으로 기록
- **게임 코드** — 한 판을 시작할 때 역할을 선택하는 동작 구현
- **실행 기록** — 시작 역할을 달리해 마지막 전투까지 완주

<p><br></p>

<p><br></p>

## 검토 결과

<div><br></div>

[공용 프로토타입 사례](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Prototype)와 같은 2026년 12월 11일 실행 기록을 대조했습니다.<br>
해당 시험으로 확인한 범위는 **시작 역할별 완주**입니다.<br>
진행 중 역할 변경을 도입할 경우에는 변경 직후 기존 진행 상태가 유지되는지 별도 검사가 필요합니다.

이번 검토는 기존 자료를 대조하는 범위에서 진행했으며 코드 수정이나 새 빌드는 수행하지 않았습니다.

[공용 프로토타입 실행과 저장 복원](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Prototype)

---

다음 문서 | [중단 작업 복원](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Resume)
