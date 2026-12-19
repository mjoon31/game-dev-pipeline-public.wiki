[홈](https://github.com/mjoon31/game-dev-pipeline-public/wiki) | [전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents)

# 파이프라인 검증 결과

> AI 협업과 개발 도구

[포트폴리오 상세 페이지 | 개발과 문제 해결](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#problem-solving)

기획을 시험할 수 있는지, 구현 결과를 다른 담당자가 확인할 수 있는지, 작업을 중단해도 다음 단계로 이어지는지 점검했습니다.<br>
아래 결과는 각 시험 당시의 버전과 환경에 한정됩니다.

[변경 통제와 회귀 방지](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Shadow-Regression)에서는 수정 범위를 정하고 기존 동작을 확인하는 방법을 햄포차의 숲 화면으로 설명합니다.

<p><br></p>

<p><br></p>

## 핵심 플레이로 기획 의도를 확인할 수 있는가?

<div><br></div>

**시험 방법** — 공용 PoC에서 시작 역할별 완주와 저장 복원을 시험하고 Windows 빌드에서도 진입, 재시작, 목록 복귀를 확인했습니다.

**결과** — 2026년 12월 11일 Unity 플레이 모드에서 역할별 완주와 저장 복원을 확인했습니다. Windows 빌드 실행까지 통과했으며 에셋 경고 1건과 라이선스 갱신, 종료 관련 메시지가 남았습니다. 당시 소스 커밋은 기록하지 못했습니다.

**남은 판단** — 이 시험으로 확인한 것은 핵심 플레이를 실행하고 정해진 조건을 검사할 수 있다는 점입니다. 반복해서 플레이할 이유와 본 제작 여부는 [직접 플레이 평가](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Workflow)로 판단합니다. 기획 후보 선정부터 최종 채택까지 전 과정을 검증한 기록은 없습니다.

[공용 PoC 시험 기록](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Prototype)

![Unity 자동 검사와 직접 검수 — 2026년 12월 11일 공용 PoC의 한 실행에서 네 단계를 확인했습니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/06_Unity.png)

[Unity 검사 설명](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-06) | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/06_Unity.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/06_Unity.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/06_Unity.mmd)

<p><br></p>

<p><br></p>

## AI가 완료한 작업의 범위를 독립적으로 확인할 수 있는가?

<div><br></div>

**검토 방법** — 기획, 구현, QA 담당자가 기획서와 코드, 실행 기록을 각각 조사했습니다. 게임 시작 시 역할 선택과 플레이 도중 역할을 변경하는 기능을 나눠 대조했습니다.

**결과** — 시작 역할별 완주는 실행 기록에서 확인했습니다. 진행 중 변경은 후속 제안으로 분류해 완료 범위에서 제외했습니다.

**확인 범위** — 기존 자료를 교차 검토했습니다. 다른 담당자가 새로 실행한 결과나 모든 AI 작업의 정확도를 보여주는 자료는 없습니다.

[실제 교차 검토](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Cross-Review) | [독립 QA 절차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration)

<p><br></p>

<p><br></p>

## 근거가 빠지거나 검수 대상이 바뀌면 인계를 멈추는가?

<div><br></div>

2026년 12월 16일, 격리된 예제에서 [본 제작 기준](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Production-Architecture)과 [판단 근거 기록](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Decision-Records)을 확인했습니다. 검수 제출 후 보호 대상이 바뀌면 인계가 중단됐습니다. 완료 판단에 필요한 기록에서 아직 확인하지 않은 범위를 비워 두면 작업을 완료할 수 없었습니다.

이 시험은 작업 기록과 인계 조건을 확인했습니다. 실제 게임에서의 동작과 재수정 비용에 미친 영향은 측정하지 않았습니다.

<p><br></p>

<p><br></p>

## 대화가 끊겨도 남은 검수부터 이어갈 수 있는가?

<div><br></div>

기존 대화 없이 중단 기록에서 남은 QA를 찾아 시험을 마쳤습니다.<br>
인계 상태가 대기에서 착수 가능으로 바뀌었고 별도 검토 후 실제 인계 완료를 기록했습니다.<br>
[복원 전후 상태 비교](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Resume)

2026년 12월 12일 [작업 복원과 인계](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Work-Handoff)을 포함한 격리 시험 10건을 통과했습니다.<br>
12월 13일 역할별 작업 배정과 인계 절차를 다시 시험했습니다.<br>
필수 정보가 빠진 요청을 거부하는지 확인했고, 작업을 중단한 뒤 복원하는 경우와 두 곳에서 동시에 저장하는 경우도 점검했습니다.<br>
회사 1인 개발과 팀 개발을 가정한 모의 업무에서는 배정 조건과 기록 분리를 확인했습니다.

<p><br></p>

<p><br></p>

## 원본 게임이 없는 프로젝트에서 도구를 재사용할 수 있는가?

<div><br></div>

2026년 12월 11일 새 Unity 프로젝트에서 제작 도구 1.0.0의 배포본과 개발본으로 각각 씬을 구성했습니다.<br>
제작 도구와 검증 도구 1.1.0은 각각 설치하고 재설치했습니다.

1.0.0에서는 실제 배치까지 확인했고 1.1.0에서는 패키지 설치를 확인했습니다.<br>
버전별로 확인한 범위가 다릅니다.<br>
1.0.0 배포본과 개발본 모두 첫 실행에 프리팹 1개를 배치하고 재실행 시 추가하지 않았습니다.<br>
씬을 다시 열어도 수동 위치와 참조가 유지됐습니다.<br>
[배치와 격자 등록 시험의 차이](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-07)

<p><br></p>

<p><br></p>

<a id="region-test"></a>

## 지역 이동을 다른 게임에서도 같은 방식으로 처리할 수 있는가?

<div><br></div>

두 Unity 시험 프로젝트에 같은 이동 경로를 만들었습니다. 한쪽은 이동과 복귀를 직접 구현하고 다른 쪽은 공용 기능을 연결했습니다.<br>
두 방식 모두 8개 시험 조건을 통과했습니다. 작품에서 관리하는 이동 코드는 88줄에서 26줄로 줄었습니다. 이번 비교에서는 개발 시간 단축을 확인하지 못했습니다.

[공용 게임 시스템 개발 사례](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Shared-Game-Systems#travel)

<p><br></p>

<p><br></p>

## 개발 프로젝트의 스킬 설치 확인

<div><br></div>

2026년 12월 13일 개발 관련 프로젝트 **8개에서 스킬 설치 52건**을 관리 원본과 대조했고 모두 일치했습니다.<br>
같은 스킬을 두 프로젝트에 설치하면 두 건으로 계산합니다.<br>
아래 공용 에셋 프로젝트의 9건도 이 합계에 포함됩니다.

<p><br></p>

<p><br></p>

<a id="skill-check"></a>

## 공용 에셋 스킬 설치 확인

<div><br></div>

2026년 12월 13일 [공용 에셋 프로젝트에 설치한 스킬 9개](https://github.com/mjoon31/game-dev-pipeline-public/wiki/AI-Collaboration#asset-skills)의 파일을 관리 원본과 대조해 내용이 일치하는 것을 확인했습니다.<br>
이 검사는 설치 상태를 확인한 것으로 실제 결과물의 품질, 외부 서비스 연결과 게임 적용은 검증 범위에 포함되지 않습니다.

[공용 에디터 도구 개발 사례](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Unity-Editor-Tools) | [전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents)

---

다음 문서 | [공용 PoC와 저장 복원](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Prototype)
