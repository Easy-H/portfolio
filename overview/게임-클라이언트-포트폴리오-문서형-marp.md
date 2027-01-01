---
marp: true
theme: portfolio-document
paginate: true
lang: ko
style: |
  section {
    padding: 68px 64px 72px;
    background: #fff;
    color: #232b35;
    font-family: Paperlogy, 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif;
    font-size: 17px;
    line-height: 1.49;
    word-break: keep-all;
  }
  h1, h2, h3, h4 { color: #192b42; line-height: 1.23; }
  h1 { font-size: 33px; margin: 0 0 22px; padding-bottom: 16px; border-bottom: 2px solid #345878; }
  h2 { font-size: 26px; margin: 0 0 15px; border-bottom: 1px solid #ccd5e2; padding-bottom: 7px; }
  h3 { font-size: 20px; margin: 29px 0 8px; }
  h4 { font-size: 17px; color: #345878; margin: 19px 0 6px; }
  h3 + h4 { margin-top: 11px; }
  section > :is(h1, h2, h3, h4):first-child { margin-top: 0; }
  p, ul { margin: 7px 0; }
  li + li { margin-top: 1px; }
  a { color: #25578c; overflow-wrap: anywhere; }
  code { font-size: 0.88em; }
  table { display: table; width: 100%; margin: 10px 0 13px; font-size: 15px; }
  table th, table td { padding: 5px 9px; border-color: #d7dfe8; }
  table th { background: #edf2f8; text-align: left; }
  section.overview-page table:last-of-type { table-layout: fixed; }
  section.overview-page table:last-of-type th:first-child { width: 22%; }
  section.overview-page table:last-of-type th:nth-child(2) { width: 24%; }
  section.overview-page table:last-of-type td:last-child { white-space: nowrap; }
  table td { vertical-align: top; }
  table td img { vertical-align: middle; }
  table td img[src*="reward-processing/"] {
    display: block;
    margin: 3px auto 6px;
  }
  p:has(> img:only-child) { margin: 12px 0 14px; }
  p:has(> img:only-child) img {
    display: block;
    margin-inline: auto;
    width: auto;
    max-width: 100%;
    object-fit: contain;
  }
  p:has(> img + img) {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 16px;
    margin: 16px 0 23px;
  }
  p:has(> img + img) img {
    width: auto;
    min-width: 0;
    object-fit: contain;
    border-radius: 6px;
  }
  section.rewind-detail { line-height: 1.40; }
  section.rewind-detail h4 { margin: 12px 0 4px; }
  section.rewind-detail h3 + h4 { margin-top: 8px; }
  section.rewind-detail p { margin: 5px 0; }
  section.rewind-detail p:has(> img:only-child) { margin: 5px 0 7px; }
  section.rewind-detail table {
    table-layout: fixed;
    line-height: 1.35;
    margin: 16px 0 18px;
  }
  section.rewind-detail :is(table, tr, th, td) {
    background: transparent;
    border: 0;
  }
  section.rewind-detail :is(th, td) {
    padding: 3px 8px;
    text-align: center;
  }
  section.rewind-detail th img { display: block; margin: 0 auto; }
  section.rewind-detail td strong { color: #192b42; font-size: 16px; }
  section::after { color: #586778; font-size: 13px; }
---

<!-- _class: overview-page -->

# 게임 클라이언트 개발자 포트폴리오 — 이지헌

GitHub <https://github.com/easy-h>  
포트폴리오 <https://easy-h.github.io/portfolio>  
이메일 <skysea001010@gmail.com>

### 자기소개

제약 안에서 방법을 찾아 게임 기능을 동작하게 만드는 게임 클라이언트 개발자 이지헌입니다.

Unity / Unreal Engine으로 시간 역행 시스템, 플랫폼별 데이터 연동, 게임 기능의 컴포넌트화를 구현해 왔습니다. C++ / DirectX 11로는 쉐이더 데이터 전달과 머티리얼 구조를 학습하기 위한 렌더링 엔진을 개발했습니다.

Happy Planet을 만들 때는 Mac이 없어 WebGL로 스마트폰 실행 환경을 마련했고, Unity Firebase SDK가 동작하지 않자 jslib로 직접 연결해 우선 돌아가게 만들었습니다. 이후 불편한 부분은 자연스럽게 다듬어 갑니다.

### 주요 기술

| 엔진                                                                                                          | 언어                                                   | 그래픽스 / 서비스                                                                                        |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| ![w:16](./image/technologies/unity.svg) Unity / ![w:16](./image/technologies/unreal-engine.svg) Unreal Engine | ![w:16](./image/technologies/code.svg) C# / C++ / HLSL | ![w:16](./image/technologies/display.svg) DirectX 11 / ![w:16](./image/technologies/fire.svg) Firebase |

### 대표 프로젝트

| 대표 프로젝트 | 사용 기술 | 핵심 기여 |
| --- | --- | --- |
| [Happy Planet](#2) | Unity / C# / Firebase | 이벤트 로그 기반 시간 역행 / 재실행 |
| [Bottomless](#6) | Unreal Engine 5.3 | 전투 / 무기의 책임 분리 |
| [EHRenderer](#9) | C++ / DirectX 11 | 상수 버퍼 바인딩 / 머티리얼 관리 |

---



## 1. Happy Planet — 시간 역행 / 재실행 시스템

행성을 회전시켜 시간을 조작하고, 유닛을 배치해 자원을 관리하는 시뮬레이션 게임입니다. 사용자는 여러 행성을 보유하고 다른 사용자의 행성을 방문해 관찰할 수 있습니다.

- **개발 형태 / 역할:** 개인 프로젝트. 전체 시스템 설계 / 개발, UI 설계, Firebase 연동 담당
- **개발 기간:** 2023.08–2024.12 (2022년 해커톤 초기 버전을 전면 개편)
- **기술 / 플랫폼:** Unity, C#, Firebase / WebGL
- GitHub: [https://github.com/Team-Prepper/Happy-Planet](https://github.com/Team-Prepper/Happy-Planet)
- 플레이: [https://easy-h.itch.io/Happy-Planet](https://easy-h.itch.io/Happy-Planet)

![h:184 title 스크린샷](../img/projects/happy-planet/title.png) ![h:184 play 스크린샷](../img/projects/happy-planet/play.png) ![h:184 store 스크린샷](../img/projects/happy-planet/store.png) ![h:184 other-planet 스크린샷](../img/projects/happy-planet/other-planet.png)

### 1-1. 행성 소유자에 따른 조작과 데이터 접근 제어

![h:150 흐름도 1](../img/projects/happy-planet/diagrams/happy-planet-access-control.svg)

사용자는 독립된 유닛 / 자원 / 상태를 가진 행성을 여러 개 보유하고 다른 사용자의 행성을 방문할 수 있습니다. 방문 기능을 제공하면서 다른 사용자의 행성 상태를 변경하지 못하도록 조작과 데이터 접근을 함께 구분했습니다.

- `IPlayground`를 통해 소유자와 방문자의 조작 방식을 구분했습니다. 자신의 행성은 조작할 수 있고, 다른 사용자의 행성은 관찰만 할 수 있도록 했습니다.
- Firebase Authentication의 UID로 행성 소유자와 접근자를 비교했습니다.
- 데이터베이스에서도 소유자와 접근자의 UID를 비교해, 방문자에게는 읽기 권한만 부여했습니다.

화면에서 조작을 제한하는 것과 저장소에서 쓰기 권한을 제한하는 것을 함께 적용했습니다.

---

### 1-2. WebGL 선택과 플랫폼별 데이터 접근 통합

![h:192 흐름도 2](../img/projects/happy-planet/diagrams/happy-planet-platform-data-access.svg)

모바일에서 플레이하기 적합한 게임을 개발하며 실제 스마트폰에서 조작과 게임 경험을 확인하고, 다른 사람에게도 피드백을 받고자 했습니다. 당시 개발 환경은 Windows PC와 iPhone이었고, Mac이 없어 iOS 빌드 환경을 마련하기 어려웠습니다. 이에 스마트폰 브라우저에서 실행할 수 있는 WebGL을 선택했습니다. itch.io를 통해 설치 없이 링크로 게임을 공유할 수 있다는 점도 선택에 영향을 주었습니다.

Unity Firebase SDK가 WebGL 빌드에서 동작하지 않는 문제를 해결하기 위해 `jslib` 연동을 구현했습니다. 로그인과 데이터 접근은 `IAuth`, `IDatabaseConnector`로 추상화해 플랫폼별 구현을 분리했고, 비로그인 사용자는 로컬 JSON 저장으로 오프라인 플레이를 지원했습니다.

로그인 여부와 실행 플랫폼에 따른 차이를 게임 로직에서 분리하기 위해 다음과 같이 구성했습니다.

| 구분               | 구현 방식                                                                       |
| ------------------ | ------------------------------------------------------------------------------- |
| 사용자 식별        | Firebase Authentication의 UID 사용                                              |
| WebGL 연동         | `jslib`로 Firebase 접근 기능 구현                                               |
| 비로그인 저장      | 로컬 JSON 파일로 플레이 데이터 관리                                             |
| 게임 로직의 접근점 | `IAuth`, `IDatabaseConnector` 인터페이스 사용                                   |
| 클라우드 저장      | Firestore에 유닛 변경 이벤트 로그, Realtime Database에 게임 시간 / 재화 상태 저장 |

---

<!-- _class: rewind-detail -->

### 1-3. 이벤트 로그 기반 시간 역행 / 재실행

#### 문제와 선택

시간을 역행하면 유닛 생성 / 레벨 업 / 삭제와 재화 획득을 취소하고, 다시 진행하면 해당 변화를 재적용해야 했습니다. 매 시점의 전체 상태를 저장하는 대신, WAL의 변경 로그 복구 방식에서 착안해 유닛 변경 이벤트를 기록하고 시간에 따라 취소 / 재실행하도록 구현했습니다.

#### 유닛 변경 이벤트의 취소 / 재실행 흐름

![h:154 유닛 변경 이벤트의 취소와 재실행](../img/projects/happy-planet/diagrams/happy-planet-event-rewind.svg)

유닛 생성 / 레벨 업 / 삭제를 발생 시각과 함께 로그로 기록했습니다. 현재 게임 시간이 이벤트 발생 시각보다 과거로 이동하면 취소하고, 다시 해당 시각을 지나면 재실행합니다. 역행 후 새 이벤트가 발생하면 로그 커서 위치에 새 기록을 쓰고 유효 범위를 갱신해 기존 미래 이벤트가 재실행되지 않도록 했습니다.

---

<!-- _class: rewind-detail -->

### 1-4. 게임 시간에 따른 반복 재화 생산 / 회수

![h:150 반복 재화의 생산과 회수](../img/projects/happy-planet/diagrams/happy-planet-resource-production.svg)

반복적인 재화 획득은 이벤트 로그에서 제외했습니다. 유닛의 생성 시각, 마지막 획득 시각, 생산 주기와 수명으로 현재 게임 시간에 맞는 생산분을 계산하고, 시간의 진행 / 역행에 따라 재화를 획득하거나 회수하도록 했습니다.

#### 반복 재화 생산의 시간 계산

게임 시간과 생산 시점을 비교해 다음 세 가지 경우를 처리했습니다.

| ![h:29 역행 처리 아이콘](../img/projects/happy-planet/reward-processing/reverse.svg) | ![h:29 정방향 처리 아이콘](../img/projects/happy-planet/reward-processing/forward.svg) | ![h:29 수명 처리 아이콘](../img/projects/happy-planet/reward-processing/lifetime.svg) |
| --- | --- | --- |
| **역행 처리** | **정방향 처리** | **수명 처리** |
| 현재 게임 시간이 마지막 재화 획득 시각보다 과거가 되면 해당 획득을 취소합니다. | 현재 게임 시간이 다음 생산 시점에 도달하면 재화를 획득하도록 했습니다. | 수명 만료 시각까지 생산하고, 이후에는 사망 상태의 생산량을 적용합니다. |

시간 변경 시 이벤트를 취소 / 재실행한 뒤 유닛의 생산 / 회수를 처리합니다. 생성 / 레벨 변경 이벤트에서는 이벤트 시각까지 정산하도록 했습니다.

#### 구현 결과

생성 / 레벨 업의 역행 / 재진행과 반복 생산분의 획득 / 회수를 확인했습니다. 역행 후 새 행동을 하면 기존 미래 이벤트가 재실행되지 않도록 했습니다.

---

## 2. Bottomless — 게임 시스템 구현과 기존 구조 개선

포스트아포칼립스 환경에서 아이템 수집 / 조합과 전투를 통해 생존하는 게임입니다.

- **개발 형태 / 역할:** 5명 팀 프로젝트. 아이템 시스템, 차량 탑승 / 하차, 저장 / 불러오기, 코드 리팩토링 담당
- **이 문서에서 다루는 기여:** 무기 / 전투 컴포넌트 구조 개선과 아이템 정의 / 효과 / 제작 정보 관리
- **개발 기간:** 2024.02–2024.11 / 2025.04부터 후속 리팩토링
- **기술 / 플랫폼:** Unreal Engine 5.3 / Windows
- 플레이 영상: [https://easy-h.github.io/portfolio/video/BottomLess.mp4](https://easy-h.github.io/portfolio/video/BottomLess.mp4)
- **수상:** 2024년 경북형 인재양성-취업연계 메타버스 아카데미 프로젝트 챌린지 우수상
- GitHub: [https://github.com/Team-Prepper/BottomLess/tree/Refactoring](https://github.com/Team-Prepper/BottomLess/tree/Refactoring)

![h:148 move 스크린샷](../img/projects/bottomless/move.png) ![h:148 car 스크린샷](../img/projects/bottomless/car.png)

### 2-1. 공통 전투 코드와 네트워크 처리의 단계적 분리

#### 후속 리팩토링 전 — 공통 전투 코드 재사용

![h:105 적과 플레이어가 공통 전투와 RPC 및 복제를 함께 사용하는 구조](../img/projects/bottomless/diagrams/bottomless-combat-before.svg)

초기 개선에서는 `UBaseCombatComponent`를 추가해 장착 / 발사 / 재장전 / 조준 등의 공통 기능을 모았습니다. 이어서 적 캐릭터의 공격을 기본 전투 컴포넌트로 연결했습니다. 이 단계에서는 RPC / 복제를 포함한 전투 코드를 적과 플레이어가 함께 사용하도록 정리했습니다.

#### 후속 리팩토링 후 — 기본 전투와 네트워크 책임 분리

![h:105 기본 전투 컴포넌트를 상속한 네트워크 컴포넌트 구조](../img/projects/bottomless/diagrams/bottomless-combat-after.svg)

후속 리팩토링에서는 공통 전투 구현을 `UBCombatComponent`로 옮기고, 이를 상속한 `UUnrealCombatComponent`에 서버 RPC / 멀티캐스트 / 복제 처리를 모았습니다. 이를 통해 기본 전투와 네트워크 동기화의 변경 지점을 나눴습니다.

---

### 2-2. 목표 좌표 계산과 공격 방식 분리

#### 기존 구조의 문제

기존 `AWeaponActor`와 파생 무기 클래스는 목표 좌표 계산과 공격을 함께 처리했습니다. 예를 들어 산탄총 클래스는 산포 좌표 생성, 트레이스, 명중 수 합산을 모두 맡았습니다. 좌표를 만드는 방식과 공격 방식을 각각 바꿀 수 있도록 두 책임을 분리했습니다.

#### 리팩토링 후 호출 흐름

![h:164 AWeapon이 Targeting에서 목표 좌표 배열을 받아 Attacking에 전달하는 흐름](../img/projects/bottomless/diagrams/bottomless-weapon-targeting-attacking.svg)

`AWeapon`은 `Targeting->GetTarget()`에서 목표 좌표 배열을 받아 `Attacking->Fire()`에 전달합니다. 좌표 계산과 히트스캔 / 투사체 공격 구성 요소를 추가해 기존 코드에 연결했습니다.

#### 적용 사례

- **산포 좌표 계산:** 산탄총에 사용할 여러 목표 좌표를 배열로 반환합니다.
- **투사체 공격:** 전달받은 배열을 순회해 각 방향으로 투사체 생성을 요청합니다.
- **조준 효과:** 카메라 확대, 스나이퍼 위젯, 감도 변경은 별도 `UObject` 계열 객체가 담당합니다. 조준 효과는 목표 좌표 계산 및 피격 효과와 별도로 관리합니다.

---

### 2-3. 아이템 표시 / 효과 데이터와 제작 정보 관리

#### 표시 / 생성 정보와 효과 분리

![h:146 FItemData에서 표시 / 생성 메타데이터와 효과 문자열을 분리하고 효과 객체를 실행하는 흐름](../img/projects/bottomless/diagrams/bottomless-item-data-effect-document.svg)

아이템과 표시 / 생성 메타데이터를 분리했습니다. 현재 `FItemData`는 아이템 코드 / 효과 / 메타데이터를 연결하고, `FItemMeta`는 이름 / 아이콘 / 생성 클래스 정보를 보관합니다. `ItemManager`는 표시 정보 조회와 아이템 액터 생성의 진입점을 제공합니다.

#### 문자열 효과의 생성과 실행

`FItem::StringToItemEffect()`는 `Heal`, `Eat`, `Drink` 문자열을 효과 객체로 변환하고, `FItem::Use()`에서 효과의 `Action()`을 호출합니다. 예를 들어 `Drink:20`은 `DrinkEffect(20)`으로 변환되고, 사용하면 대상의 `IPlayerAbility::Drink(20)`이 호출됩니다.

#### 제작 조회 방식의 변경

![h:144 제작 조회 방식 비교. 초기에는 재료 코드로 결과를 조회하고, 변경 후에는 결과 코드로 재료와 필요 개수를 조회합니다.](../img/projects/bottomless/diagrams/bottomless-crafting-lookup.svg)

초기에는 두 재료 코드를 일정한 순서로 연결해, 입력 순서가 달라도 같은 키로 결과 아이템을 조회하도록 구현했습니다. 이후에는 결과 아이템 코드를 키로 재료와 필요 개수를 조회하도록 변경했습니다. 인벤토리는 아이템 코드를 키, 보유 개수를 값으로 관리했습니다.

---

## 3. EHRenderer — 쉐이더 바인딩과 머티리얼 시스템

렌더링 파이프라인과 쉐이더 데이터 전달 구조를 이해하기 위해 개발한 학습용 렌더링 엔진입니다.

- **개발 형태 / 역할:** 개인 프로젝트. 렌더링 엔진 설계 / 구현
- **기술:** C++, DirectX 11, HLSL, JSON
- **참고 자료:** Rastertek DirectX 11 튜토리얼 <https://www.rastertek.com/tutdx11win10.html>
- **직접 설계한 부분:** 튜토리얼과 달리 Shader Reflection으로 상수 버퍼 크기와 바인딩 슬롯을 조회하는 구조
- GitHub: [https://github.com/easy-h/EHRenderer](https://github.com/easy-h/EHRenderer)

![h:118 texture 스크린샷](../img/projects/ehrenderer/texture.png) ![h:118 lightmap 스크린샷](../img/projects/ehrenderer/lightmap.png)

### 3-1. Shader Reflection 기반 상수 버퍼 크기와 슬롯 조회

#### 문제와 선택

개별 쉐이더 클래스에서 상수 버퍼를 수동으로 처리하던 구조를 범용 `DX11Shader`로 옮겼습니다. 쉐이더마다 필요한 버퍼 크기와 바인딩 위치를 얻기 위해 Shader Reflection을 사용했습니다.

#### 구현

![h:150 흐름도 9](../img/projects/ehrenderer/diagrams/ehrenderer-shader-reflection.svg)

- VS / PS 바이트코드에 `D3DReflect()`를 호출하고, `bufferDesc.Size`로 상수 버퍼 전체 크기를 읽었습니다.
- `bindDesc.BindPoint`로 바인딩 슬롯을 저장하고, `VSSetConstantBuffers()`와 `PSSetConstantBuffers()`로 각 단계에 연결했습니다.
- 머티리얼의 CPU 속성 데이터는 JSON 배열에 정의된 순서대로 연속 복사했습니다.

#### 데이터 배치 사례

`FadeBuffer`는 HLSL에서 `float fadeAmount`와 `float3 padding`으로 선언했습니다. JSON의 `float` 값은 CPU 버퍼의 0바이트부터 4바이트, 뒤의 `float3` 값은 4바이트부터 12바이트를 복사해 총 16바이트를 구성합니다.

---

### 3-2. 머티리얼별 CPU 데이터와 상수 버퍼 초기화

![h:150 흐름도 10](../img/projects/ehrenderer/diagrams/ehrenderer-material-data.svg)

`Material::Initialize()`에서 JSON의 쉐이더 이름으로 공유 객체를 조회하고, 머티리얼별 `_slotInfor`에 CPU 속성 데이터를 보관했습니다. `Material::Render()`는 각 객체를 그리기 직전에 자신의 값을 `SetSlot()`으로 업로드합니다. 상수 버퍼 갱신에는 `D3D11_MAP_WRITE_DISCARD`를 사용했습니다.

같은 JSON 경로는 캐시된 동일 `Material` 객체를 공유하므로, 독립된 CPU 데이터를 갖는 머티리얼은 서로 다른 JSON 경로로 구성합니다.

#### JSON 속성 구성과 생략 버퍼 초기화

머티리얼 JSON의 타입과 값을 CPU 데이터로 변환하고, 렌더 시 상수 버퍼로 전달하도록 구성했습니다.

- 속성이 지정된 CPU 버퍼는 값 초기화한 뒤 데이터를 복사해, 기록하지 않은 영역이 0으로 유지되도록 했습니다.

  ![h:72 흐름도 11](../img/projects/ehrenderer/diagrams/ehrenderer-json-buffer.svg)

- 생략한 일반 속성 버퍼는 `Material::Render()`에서 `ResetSlot()`을 호출해 0으로 초기화합니다. 전략이 담당하는 슬롯과 행렬 버퍼 슬롯은 이 초기화 대상에서 제외됩니다.

  ![h:72 흐름도 12](../img/projects/ehrenderer/diagrams/ehrenderer-buffer-reset.svg)

- `mat-fade.json`의 `fadeAmount`가 `0.5`이면 쉐이더에서 샘플 색상에 `0.5`를 곱하도록 구성했습니다.

---

## 기타 프로젝트

### Arena Invader

- **개요:** Unity 턴제 보드 게임
- **기여:** 기물 이동 / 도착 이벤트 모듈화, RPC와 시드값 공유를 이용한 주사위 결과 동기화, AI / 사용자 조작 분리
- **팀 / 기간:** 4명(개발 2, 기획 / 총무 1, 아트 1), 2024년 11월 3일간 게임잼
- 플레이: <https://easy-h.itch.io/arena-invader>
- 2024년 경북 게임인 게임잼 2등

### EHTool

- **개요:** Unity 개발 보조 도구
- **기여:** 다국어 UI, UI 우선순위 관리, JSON/XML 데이터 접근 모듈 구현
- Happy Planet / Arena Invader에 활용

### The Sixth Legend

- **개요:** Unity 멀티플레이 턴제 RPG
- **기여:** 캐릭터 조작 인터페이스 분리, 로컬 / 네트워크 플레이 지원

### Super Pong Bros

- **개요:** Unity 아케이드 게임
- **기여:** 오브젝트 풀링, ScriptableObject 기반 퀘스트 / 페이즈 데이터 관리

### Cross Number

- **개요:** Unity 수식 퍼즐 게임
- **기여:** 수식 계산 / 클리어 검증, WebGL Firebase 연동

### Student Survivor

- **개요:** Unity 뱀서라이크 게임
- **기여:** 인터페이스 기반 퀘스트 / 보상 시스템, UI 접근 구조 설계
