[홈](https://github.com/mjoon31/game-dev-pipeline-public/wiki) | [전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents)

# 프로젝트 확장 계획

> 확장 설계

[포트폴리오 상세 페이지 | 개발과 문제 해결](https://mjoon31.github.io/mjoon31/projects/game-production-pipeline/#problem-solving)

개인 개발에서 사용한 제작 절차를 다른 작품과 팀 환경에 적용하기 위한 계획입니다.<br>
회사 1인 개발과 팀 개발을 가정한 모의 업무에서 배정 조건과 기록 분리를 시험했습니다.

![팀 프로젝트 확장 계획 — 한 기능을 시범 적용하고 실제 병목에 따라 다음 검증 범위를 정합니다.](https://raw.githubusercontent.com/mjoon31/game-dev-pipeline-public/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/10_Roadmap.png)

[팀 확장 계획 설명](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Diagrams#diagram-10) | [PNG](https://github.com/mjoon31/game-dev-pipeline-public/blob/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/10_Roadmap.png) | [SVG](https://github.com/mjoon31/game-dev-pipeline-public/blob/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/10_Roadmap.svg) | [Mermaid](https://github.com/mjoon31/game-dev-pipeline-public/blob/fd1f8a4bf42f64344a017a045e6718c08ed1c911/Diagrams/10_Roadmap.mmd)

<p><br></p>

<p><br></p>

### 새 개인 작품

<div><br></div>

- **먼저 확인할 내용** — 직접 구현할 범위와 재사용할 도구
- **시범 작업** — 시험 장면에서 도구 설치 후 결과 확인

<p><br></p>

<p><br></p>

### 회사 1인 개발

<div><br></div>

- **먼저 확인할 내용** — 사내에서 허용한 자료와 AI 환경
- **시범 작업** — 승인된 기능의 명세와 시험 결과 비교

<p><br></p>

<p><br></p>

### 팀 개발

<div><br></div>

- **먼저 확인할 내용** — 담당 이슈, 파일, 리뷰와 병합 권한
- **시범 작업** — 두 작업이 같은 파일을 변경하는지 확인

<p><br></p>

<p><br></p>

## 검증 절차를 다른 작품에 적용할 때

<div><br></div>

- **독립 검증** — 구현에 참여하지 않은 담당자가 인계 기록만으로 문제를 재현할 수 있는지 확인합니다.
- **직접 플레이** — 처음 플레이하는 사람이 어느 구간에서 망설였는지, 다시 도전할 때 어떤 행동을 바꿨는지 기록합니다.

<p><br></p>

<p><br></p>

## 앞으로 검토할 기능

<div><br></div>

- **[프로젝트별 캐릭터 스타일 비교 계획](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Character-Style)**에서는 작품의 기획 의도와 실제 플레이 시점에 맞춰 비교 기준을 정하고 캐릭터의 개성과 동작이 잘 드러나는지 확인합니다.
- **[외부 SDK 연동 도구 설계](https://github.com/mjoon31/game-dev-pipeline-public/wiki/SDK-Integration)**에서는 클라우드 저장과 보상형 광고를 선택하고 설치 전 충돌을 확인하는 절차를 다룹니다. 구현과 기기 시험은 아직 진행하지 않았습니다.
- **[Unity 클라이언트와 백엔드, DB 협업 설계](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Client-Backend-DB)**에서는 체크포인트 저장 직후 연결이 끊기는 가상 사례를 통해 담당별 역할과 중복 지급 검수 절차를 설명합니다.

<p><br></p>

<p><br></p>

## 팀 개발 검증 계획

<div><br></div>

같은 씬이나 프리팹을 동시에 수정할 때의 충돌 감지와 담당자 변경 후 문제 재현을 우선 검토합니다.<br>
이후 버전 불일치에 따른 복구와 장기 작업 인계까지 검증할 계획입니다.

[팀 개발 시범 적용과 유지 관리 기준](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Team-Operations) | [전체 목차](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Contents)

---

다음 문서 | [캐릭터 스타일 비교](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Character-Style)
