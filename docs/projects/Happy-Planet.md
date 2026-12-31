---
title: Happy Planet
date: 2024-07-14
tags: [개인 프로젝트, 게임, 대표]
marp: true
theme: portfolio
style: |
  section { --accent: light-dark(#176b59, #76d3ad); }
---

<!-- _class: play -->

<div class="demo-fit" style="width: 420px"><iframe src="https://itch.io/embed-upload/18423370?color=333333" title="Happy Planet 데모" loading="lazy" class="full" allowfullscreen></iframe></div>
<div class="play-text">

## Happy Planet

행성을 회전시켜 시간을 조작하고, 유닛을 배치해 자원을 관리하는 시뮬레이션 게임

- **담당:** 전체 시스템 설계 / 개발, UI 설계, Firebase 연동
- **기술:** Unity, C#, Firebase, EHTool
- **플랫폼:** WebGL
- **기간:** 2022년 해커톤 초기 버전, 2023.08 ~ 2024.12 전면 개편, 이후 유지보수
- **수상:** 2022년 경북 게임인 해커톤 4등(팀: IXXP)

</div>

---

### 게임 소개

2022년 경북 게임인 해커톤에서 4등을 수상한 작품(팀: IXXP)을 2023년 8월부터 크게 개편한 게임입니다.

**Happy Planet**은 다양한 유닛을 배치하고 시간의 흐름을 조작하며 자원을 관리하는 시뮬레이션 게임입니다.

행성을 직접 회전시켜 시간을 조작할 수 있으며, 이로 인해 유닛의 행동과 결과가 실시간으로 변화합니다.  

- 정방향 시간: 유닛이 작동하여 자원 생성  
- 역방향 시간: 과거 상태로 회귀하여 모든 행동과 자원이 되돌아감
- 시간 역행은 첫 날 이후로만 되돌아갈 수 있음

---

## 게임 화면

![quad 타이틀](../../overview/image/happy-planet/title.png) ![quad 플레이](../../overview/image/happy-planet/play.png) ![quad 상점](../../overview/image/happy-planet/store.png) ![quad 방문](../../overview/image/happy-planet/other-planet.png)

---

<!-- _class: dense -->

## 행성 소유자에 따른 접근 제어

![diagram 접근 제어 흐름](../../overview/image/marp/happy-planet-access-control.svg)

- `IPlayground`를 통해 소유자와 방문자의 조작 방식을 구분
    - 자신의 행성은 조작할 수 있고, 다른 사용자의 행성은 관찰만 가능
    - 사용자는 독립된 유닛, 자원, 상태를 가진 행성을 여러 개 보유 가능
- Firebase Authentication의 UID로 행성 소유자와 접근자를 비교
- 데이터베이스에서도 UID를 비교해 방문자에게는 읽기 권한만 부여
    - 화면의 조작 제한과 저장소의 쓰기 제한을 함께 적용
- 여행을 누르면 자신의 행성은 바로 이동하고, 상대 행성은 키를 입력해 이동하도록 UX를 개선

---

## 스마트폰 테스트를 위한 WebGL 선택

![bg right:34% contain](../../overview/image/happy-planet/sign-in.png)

Windows PC와 iPhone으로 개발하던 당시에는 iOS 빌드 환경을 마련하기 어려웠습니다. 실제 스마트폰에서 조작을 테스트하고 설치 없이 itch.io 링크로 공유해 피드백을 받기 위해 WebGL을 선택했습니다.

WebGL 빌드에서 Unity Firebase SDK를 사용할 수 없어 `jslib`로 연동했습니다. 비로그인 사용자는 로컬 JSON 저장으로 오프라인 플레이를 지원했습니다.

---

## 플랫폼별 로그인과 데이터 접근 통합

<div class="cols">
<div>

![diagram 플랫폼별 데이터 접근 구조](../../overview/image/marp/happy-planet-platform-data-access.svg)

</div>
<div>

로그인과 데이터 접근을 `IAuth`, `IDatabaseConnector`로 추상화해 플랫폼별 구현을 분리했습니다.

| 구분 | 구현 방식 |
| --- | --- |
| 사용자 식별 | Firebase Authentication UID |
| Firestore | 유닛 변경 이벤트 로그 저장 |
| Realtime Database | 게임 시간과 재화 상태 저장 |

</div>
</div>

---

## 시간 역행과 재진행 처리

> 매 시점의 전체 상태를 저장하는 대신, WAL의 변경 로그 복구 방식에서 착안했습니다.

<div class="cols">
<div>

### 유닛 변경 이벤트의 취소 / 재실행

![diagram 이벤트 취소와 재실행 흐름](../../overview/image/marp/happy-planet-event-rewind.svg)

게임 시간이 이벤트 시각보다 과거가 되면 취소하고, 다시 지나면 재실행합니다. 역행 후 새 행동을 하면 로그 커서부터 새 기록을 씁니다.

</div>
<div>

### 반복 재화의 생산과 회수

![diagram 재화 생산 흐름](../../overview/image/marp/happy-planet-resource-production.svg)

생성 시각, 마지막 획득 시각, 생산 주기와 수명으로 현재 게임 시간에 맞는 생산분을 계산합니다.

</div>
</div>

---

## 재화 처리 조건과 구현 결과

<div class="cols">
<div>

![icon](../../overview/image/reward-processing/reverse.svg) **역행:** 현재 게임 시간이 마지막 획득 시각보다 과거가 되면 해당 획득을 취소합니다.

![icon](../../overview/image/reward-processing/forward.svg) **정방향:** 현재 게임 시간이 다음 생산 시점에 도달하면 재화를 획득합니다.

![icon](../../overview/image/reward-processing/lifetime.svg) **수명:** 만료 시각까지 생산하고, 이후에는 사망 상태의 생산량을 적용합니다.

</div>
<div>

발생 빈도가 높은 재화 획득은 이벤트 로그에서 제외해 저장 공간과 저장 시간을 절약하고 중복 발생을 방지했습니다.

시간 변경 시 이벤트를 취소 / 재실행한 뒤 유닛의 생산 / 회수를 처리합니다.

생성 / 레벨 업의 역행 / 재진행과 반복 생산분의 획득 / 회수를 확인했습니다.

</div>
</div>

---

<!-- _class: dense -->

<div class="cols">
<div>

## `ScriptableObject` 유닛 데이터 관리

- 싱글톤 패턴으로 구현한 UnitManager를 통해 모든 유닛에 대한 일관된 접근 포인트 제공
    - 데이터 관리의 효율성 증대
- 유닛의 아이콘, 이름, 설명, 레벨에 따른 재화 획득 정보를 `ScriptableObject`로 관리
    - 런타임 시 불필요한 메모리 할당을 줄임
    - 디자이너, 기획자가 코드 수정 없이 유닛 데이터를 손쉽게 생성, 수정 가능

</div>
<div>

### Firebase 연동 구조

#### Firebase Authentication

- 유저는 Firebase 인증을 통해 식별됨
- UID를 기반으로 행성 및 데이터 기록

#### Firestore

- 이벤트 로그 저장  
    - 예: `"users"/{UID}/log/{PlanetID}/`
- 각 로그는 유닛 변경 이벤트만 포함 (자원 획득 제외)

#### Realtime Database

- `/metadata/{UID}/{PlanetID}`에 현재 게임 시간 및 자원 상태 저장
- 행성의 재화 정보, 시간 정보를 저장

</div>
</div>
