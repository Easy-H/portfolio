---
title: Happy Planet
header: Happy Planet
date: 2024-07-14
tags: [개인 프로젝트, 게임, 대표]
marp: true
theme: overview
size: 16:9
paginate: true
---

<!-- _class: project happy intro lead -->
<!-- _paginate: false -->

<div class="cols">
<div>

<div class="demo-fit"><iframe data-poster="../../img/projects/happy-planet/play.png" src="https://itch.io/embed-upload/18423370?color=333333" title="Happy Planet 데모" loading="lazy" allowfullscreen></iframe></div>

</div>
<div>

# Happy Planet

행성을 회전시켜 시간을 조작하고,
유닛을 배치해 자원을 관리하는 시뮬레이션 게임입니다.

사용자는 여러 행성을 보유하고,
다른 사용자의 행성을 방문해 관찰할 수 있습니다.

- **개발 형태:** 개인 프로젝트
- **역할:** 전체 시스템 설계 / 개발, UI 설계, Firebase 연동 담당
- **개발 기간:** 2023.08–2024.12 (해커톤 초기 버전 개편)
- **기술 / 플랫폼:** Unity, C#, Firebase / WebGL
- **GitHub:** <https://github.com/Team-Prepper/Happy-Planet>
- **플레이:** <https://easy-h.itch.io/Happy-Planet>

</div>
</div>

---

<!-- _class: diagram happy -->

## 행성 소유자에 따른 조작과 데이터 접근 제어

![w:950 흐름도](../../img/projects/happy-planet/diagrams/happy-planet-access-control.svg)

사용자는 독립된 유닛 / 자원 / 상태를 가진 행성을 여러 개 보유하고 다른 사용자의 행성을 방문할 수 있습니다. 방문 기능을 제공하면서 다른 사용자의 행성 상태를 변경하지 못하도록 조작과 데이터 접근을 함께 구분했습니다.

- `IPlayground`를 통해 소유자와 방문자의 조작 방식을 구분했습니다. 자신의 행성은 조작할 수 있고, 다른 사용자의 행성은 관찰만 할 수 있도록 했습니다.
- Firebase Authentication의 UID로 행성 소유자와 접근자를 비교했습니다.
- 데이터베이스에서도 소유자와 접근자의 UID를 비교해, 방문자에게는 읽기 권한만 부여했습니다.

화면에서 조작을 제한하는 것과 저장소에서 쓰기 권한을 제한하는 것을 함께 적용했습니다.

---

<!-- _class: happy webgl -->

## 스마트폰 테스트를 위한 WebGL 선택

<div class="cols">
<div>

Windows PC와 iPhone으로 개발하던 당시에는 iOS 빌드 환경을 마련하기 어려웠습니다. 실제 스마트폰에서 조작을 테스트하고 설치 없이 itch.io 링크로 공유해 피드백을 받기 위해 WebGL을 선택했습니다.

WebGL 빌드에서 Unity Firebase SDK를 사용할 수 없어 `jslib`로 연동했습니다. 비로그인 사용자는 로컬 JSON 저장으로 오프라인 플레이를 지원했습니다.

</div>
<div>

![Happy Planet 로그인 화면](../../img/projects/happy-planet/sign-in.png)

</div>
</div>

---

<!-- _class: diagram split platform happy -->

## 플랫폼별 로그인과 데이터 접근 통합

<div class="platform-cols">
<div>

### 플랫폼별 접근 흐름

![w:450 플랫폼마다 다른 데이터 접근 방식](../../img/projects/happy-planet/diagrams/happy-planet-platform-data-access.svg)

</div>
<div>

### 사용자 식별과 클라우드 저장

| 구분              | 구현 방식                   |
| ----------------- | --------------------------- |
| 사용자 식별       | Firebase Authentication UID |
| Firestore         | 유닛 변경 이벤트 로그 저장  |
| Realtime Database | 게임 시간과 재화 상태 저장  |

</div>
</div>

<!--
로그인과 데이터 접근은 `IAuth`, `IDatabaseConnector`로 추상화해 플랫폼별 구현을 분리했습니다. 로그인 여부와 실행 플랫폼에 따른 차이를 게임 로직에서 분리하기 위한 구성입니다.
-->

---

<!-- _class: rewind-case happy -->

## 게임 시간을 기준으로 변경을 취소하고 재실행

<div class="rewind-axis"><span>← 과거로 이동 / 취소와 회수</span><span>다시 진행 → / 재실행과 생산</span></div>

<div class="rewind-pair">
<figure>
<h3>유닛 변경 / 이벤트 로그</h3>
<img src="../../img/projects/happy-planet/diagrams/happy-planet-event-rewind.svg" alt="유닛 변경 시각을 기준으로 이벤트를 취소하거나 재실행하는 흐름">
<figcaption>생성 / 레벨 업 / 삭제를 기록합니다. 역행 후 새 행동을 하면 로그 커서부터 덮어써 기존 미래 이벤트를 제외합니다.</figcaption>
</figure>
<figure>
<h3>반복 재화 / 시간 계산</h3>
<img src="../../img/projects/happy-planet/diagrams/happy-planet-resource-production.svg" alt="게임 시간과 생산 시점을 비교해 재화를 지급하거나 회수하는 흐름">
<figcaption>생성 시각, 마지막 획득 시각, 생산 주기와 수명으로 유효한 생산분을 다시 계산합니다.</figcaption>
</figure>
</div>


---

<!-- _class: split happy rewards -->

## 재화 처리 조건과 구현 결과

### 게임 시간과 생산 시점에 따른 처리

- ![w:60](../../img/projects/happy-planet/reward-processing/reverse.svg) **역행 처리** 현재 게임 시간이 마지막 재화 획득 시각보다 과거가 되면 해당 획득을 취소합니다.
- ![w:60](../../img/projects/happy-planet/reward-processing/forward.svg) **정방향 처리** 현재 게임 시간이 다음 생산 시점에 도달하면 재화를 획득하도록 했습니다.
- ![w:60](../../img/projects/happy-planet/reward-processing/lifetime.svg) **수명 처리** 수명 만료 시각까지 생산하고, 이후에는 사망 상태의 생산량을 적용합니다.

### 처리 순서와 검증 결과

시간 변경 시 이벤트를 취소 / 재실행한 뒤 유닛의 생산 / 회수를 처리합니다. 생성 / 레벨 변경 이벤트에서는 이벤트 시각까지 정산하도록 했습니다.

생성 / 레벨 업의 역행 / 재진행과 반복 생산분의 획득 / 회수를 확인했습니다. 역행 후 새 행동을 하면 기존 미래 이벤트가 재실행되지 않도록 했습니다.

---

<!-- _class: happy dense web-only -->

## `ScriptableObject` 유닛 데이터 관리

- 싱글톤 패턴으로 구현한 UnitManager를 통해 모든 유닛에 대한 일관된 접근 포인트 제공
  - 데이터 관리의 효율성 증대
- 유닛의 아이콘, 이름, 설명, 레벨에 따른 재화 획득 정보를 `ScriptableObject`로 관리
  - 런타임 시 불필요한 메모리 할당을 줄임
  - 디자이너, 기획자가 코드 수정 없이 유닛 데이터를 손쉽게 생성, 수정 가능

### Firebase 연동 구조

- **Firebase Authentication**
  - 유저는 Firebase 인증을 통해 식별됨
  - UID를 기반으로 행성 및 데이터 기록
- **Firestore**
  - 이벤트 로그 저장
    - 예: `"users"/{UID}/log/{PlanetID}/`
  - 각 로그는 유닛 변경 이벤트만 포함 (자원 획득 제외)
- **Realtime Database**
  - `/metadata/{UID}/{PlanetID}`에 현재 게임 시간 및 자원 상태 저장
  - 행성의 재화 정보, 시간 정보를 저장
