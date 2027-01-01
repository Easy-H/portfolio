---
title: Bottomless
header: Bottomless
date: 2024-12-12
tags: [팀 프로젝트, 게임, 대표]
marp: true
theme: overview
size: 16:9
paginate: true
---

<!-- _class: project intro wide bottomless lead -->
<!-- _paginate: false -->

<div class="cols">
<div>

<video poster="../../img/projects/bottomless/video-still.jpg" src="../../video/BottomLess.mp4" controls muted playsinline preload="metadata"></video>

<div class="pair">

![shot 캐릭터 이동](../../img/projects/bottomless/move.png) ![shot 차량 탑승](../../img/projects/bottomless/car.png)

</div>

</div>
<div>

# Bottomless

포스트아포칼립스 환경에서 아이템 수집 / 조합과 전투를 통해 생존하는 TPS 게임입니다.
허기 / 갈증 수치를 보완해야 하며, 서바이벌 모드와 데스매치 모드를 제공합니다.

- **개발 형태:** 팀 프로젝트 (5명)
- **역할:** 아이템 시스템, 차량 탑승 / 하차, 저장 / 불러오기, RestAPI를 이용한 인공지능 API 사용, 코드 리팩토링 담당
- **개발 기간:** 2024.02–11 / 2025.04~ 리팩토링
- **기술 / 플랫폼:** Unreal Engine 5.3 / Windows
- **수상:** 2024년 프로젝트 챌린지 우수상  
  경북형 인재양성-취업연계 메타버스 아카데미
- **GitHub:** <https://github.com/Team-Prepper/BottomLess/tree/Refactoring>
- **플레이 영상:** <https://easy-h.github.io/portfolio/video/BottomLess.mp4>

</div>
</div>

---

<!-- _class: diagram split paired bottomless -->

## 공통 전투와 네트워크 동기화 분리

### 리팩토링 전 / 공통 컴포넌트에 RPC와 복제

![w:540 공통 전투와 RPC 및 복제를 함께 담당한 UBaseCombatComponent](../../img/projects/bottomless/diagrams/bottomless-combat-before.svg)

`UBaseCombatComponent`에 장착 / 발사 / 재장전 / 조준을 모았습니다.
적과 플레이어는 RPC와 복제를 포함한 전투 컴포넌트를 함께 사용했습니다.

### 리팩토링 후 / 네트워크 컴포넌트로 이동

![w:540 UUnrealCombatComponent가 기본 전투 컴포넌트를 상속해 네트워크 처리를 담당하는 구조](../../img/projects/bottomless/diagrams/bottomless-combat-after.svg)

공통 전투는 `UBCombatComponent`로 옮겼습니다.
이를 상속한 `UUnrealCombatComponent`에 서버 RPC / 멀티캐스트 / 복제를 모았습니다.

---

<!-- _class: diagram split diagram-notes bottomless -->

## 목표 좌표 계산과 공격 방식 분리

### 무기의 책임 분리

![w:540 AWeapon이 목표 좌표 계산과 공격 실행을 위임하는 구조](../../img/projects/bottomless/diagrams/bottomless-weapon-targeting-attacking.svg)

기존 산탄총 클래스는 산포 좌표 생성부터 트레이스와 명중 수 합산까지 맡았습니다.
새 `AWeapon`은 `Targeting->GetTarget()`으로 좌표 배열을 받아 `Attacking->Fire()`에 전달합니다.

### 구현에 적용한 방식

- **산포:** 여러 방향의 목표 좌표를 배열로 반환합니다.
- **투사체:** 좌표 배열을 순회하며 각 방향으로 투사체 생성을 요청합니다.
- **조준 효과:** 카메라 확대, 스나이퍼 위젯, 감도 변경은 별도 `UObject` 계열 객체가 처리합니다.

---

<!-- _class: diagram split paired item-data bottomless -->

## 아이템 데이터와 제작 조회

### 아이템 정의와 효과 실행

![w:540 아이템의 표시 정보와 사용 효과를 분리한 구조](../../img/projects/bottomless/diagrams/bottomless-item-data-effect-slides.svg)

`FItemMeta`는 이름 / 아이콘 / 생성 클래스를 보관하고, `ItemManager`는 정보 조회와 액터 생성을 맡습니다.  
`FItem::Use()`는 문자열에서 생성한 효과 객체를 실행합니다.

> **호출 예시**　`Drink:20` → `IPlayerAbility::Drink(20)`

### 제작 조회 방식의 변화

![w:540 재료 코드 기준 조회에서 결과 아이템 기준 조회로 변경한 흐름](../../img/projects/bottomless/diagrams/bottomless-crafting-lookup.svg)

초기에는 재료 두 개의 코드를 일정한 순서로 묶어 키로 사용했습니다. 변경 후에는 결과 아이템별로 필요한 재료를 조회하고, 인벤토리에서 재료별 보유 개수를 확인합니다.

---

<!-- _class: bottomless web-only -->

## 탈것, 저장, AI

<div class="cols">
<div>

### 탈것 시스템 구현
- `Chaos Vehicles`의 `AWheeledVehiclePawn`에 차량 탑승, 하차 기능 구현

### 저장 및 불러오기 기능 구현
- `SaveData`를 이용하여 플레이 데이터 저장
- P2P 방식으로 서버의 진행 상황은 서버에, 각 플레이어가 가진 아이템 정보와 같은 개별 데이터는 클라이언트에 저장
    - 데디케이트 서버에서 플레이어의 일관적인 경험 보장을 위해 플레이어 정보를 클라이언트에 저장

</div>
<div>

### AI 행동 선택을 컨트롤러로 이동

- 개선 전: AI의 행동 선택을 액터에서 처리
    - 적 캐릭터로 지정한 경우 플레이 불가능
- 개선: AI의 행동 선택을 컨트롤러에서 처리
    - 전략 패턴을 적용
    - 적 캐릭터로 고정되었던 캐릭터도 사용자 조작 가능
        - 플레이 가능한 캐릭터 수 증가

</div>
</div>

---

<!-- _class: bottomless web-only -->

## PlayerController 컴포넌트화

- 개선 전: `PlayerController`의 모든 기능을 상속한 한 클래스에 구현
    - `PlayerController`별로 코드의 길이가 김 => 가독성이 떨어짐
    - 코드의 유연성이 떨어짐
- 개선: `PlayerController`의 기능을 항목별로 컴포넌트에 분리하여 구현
    - 전략 패턴을 적용
    - 입력 처리, 조작 액터 변경 시 처리 이벤트, Tab 키 발생 이벤트 등을 컴포넌트에 나누어 구현
    - 코드 가독성 및 재사용성 확보
    - 기능 변경 시 유연성 확보
