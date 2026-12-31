---
title: Bottomless
date: 2024-12-12
tags: [팀 프로젝트, 게임, 대표]
marp: true
theme: portfolio
style: |
  section { --accent: light-dark(#9a5028, #ffab75); }
---

<!-- _class: media -->

<video src="../../video/BottomLess.mp4" controls muted playsinline preload="metadata"></video>

---

## Bottomless

아이템 수집 / 조합과 전투로 생존하는 TPS 게임

- **개발:** 5명 팀 프로젝트
- **기술:** Unreal 5.3, Unreal Network, Chaos Vehicles
- **플랫폼:** Windows
- **기간:** 2024.02 ~ 2024.11, 2025.04부터 리팩토링
- **수상:** 2024년 경북형 인재양성-취업연계 메타버스 아카데미 프로젝트 챌린지 우수상

![bg right:38% contain](../../overview/image/bottomless/move.png)

---

## 게임 소개와 담당

**Bottomless**는 좀비가 창궐한 포스트아포칼립스 세계에서 생존하는 생존 TPS 게임입니다. 허기, 갈증 수치를 보완하기 위해 아이템을 수집, 조합, 사용하며 생존합니다. 서바이벌 모드와 데스매치 모드를 제공합니다.

### 담당
- 아이템 시스템 프로그래밍
- 탈것 이동 프로그래밍
- 저장, 불러오기 기능 프로그래밍
- 기타 코드 리팩토링
- RestAPI를 이용한 인공지능 API 사용

---

## 게임 화면

<div class="cols">
<div>

![wide 캐릭터 이동](../../overview/image/bottomless/move.png)

</div>
<div>

![wide 차량 탑승](../../overview/image/bottomless/car.png)

</div>
</div>

---

## 전투 코드와 네트워크 처리 분리

<div class="cols">
<div>

**초기 개선**

![diagram 초기 공통 전투 구조](../../overview/image/marp/bottomless-combat-before.svg)

</div>
<div>

**후속 리팩토링**

![diagram 기본 전투와 네트워크 분리 구조](../../overview/image/marp/bottomless-combat-after.svg)

</div>
</div>

- 초기 개선: `UBaseCombatComponent`에 장착, 발사, 재장전, 조준 등의 공통 기능을 모으고 적 캐릭터의 공격을 연결
- 후속 리팩토링: 공통 전투 구현을 `UBCombatComponent`로 옮기고, 이를 상속한 `UUnrealCombatComponent`에 서버 RPC, 멀티캐스트, 복제 처리를 분리
- 기본 전투와 네트워크 동기화의 변경 지점을 나눔

---

## 무기의 목표 계산과 공격 분리

<div class="cols">
<div>

![diagram 목표 계산과 공격 분리 구조](../../overview/image/marp/bottomless-weapon-targeting-attacking.svg)

기존 산탄총 클래스는 산포 좌표 생성부터 트레이스와 명중 수 합산까지 맡았습니다.

</div>
<div>

- 개선 전: 목표 좌표 계산과 공격 처리가 무기 클래스에 함께 구현
- 개선: `AWeapon`이 `Targeting->GetTarget()`으로 좌표를 받고 `Attacking->Fire()`에 좌표 배열을 전달
- 카메라 확대, 스나이퍼 위젯, 감도 변경은 별도의 조준 효과 객체(`UObject`)로 처리

</div>
</div>

---

<!-- _class: dense -->

## 아이템 데이터와 제작 조회

<div class="cols">
<div>

### 아이템 정의와 효과

![diagram 아이템 데이터와 효과 구조](../../overview/image/marp/bottomless-item-data-effect-slides.svg)

`FItemMeta`는 이름 / 아이콘 / 생성 클래스를 보관하고, `ItemManager`는 정보 조회와 액터 생성을 맡습니다. `FItem::Use()`는 문자열에서 생성한 효과 객체를 실행합니다.

> **호출 예시** `Drink:20` → `IPlayerAbility::Drink(20)`

</div>
<div>

### 제작 조회 방식의 변화

![diagram 제작 조회 방식 비교](../../overview/image/marp/bottomless-crafting-lookup.svg)

- 초기에는 두 재료 코드를 일정한 순서로 연결해, 입력 순서가 달라도 같은 키로 결과 아이템을 조회
- 이후 결과 아이템 코드를 키로 재료와 필요 개수를 조회하도록 변경
- 인벤토리는 아이템 코드를 키, 보유 개수를 값으로 관리

</div>
</div>

---

<!-- _class: dense -->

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

## PlayerController 컴포넌트화

- 개선 전: `PlayerController`의 모든 기능을 상속한 한 클래스에 구현
    - `PlayerController`별로 코드의 길이가 김 => 가독성이 떨어짐
    - 코드의 유연성이 떨어짐
- 개선: `PlayerController`의 기능을 항목별로 컴포넌트에 분리하여 구현
    - 전략 패턴을 적용
    - 입력 처리, 조작 액터 변경 시 처리 이벤트, Tab 키 발생 이벤트 등을 컴포넌트에 나누어 구현
    - 코드 가독성 및 재사용성 확보
    - 기능 변경 시 유연성 확보
