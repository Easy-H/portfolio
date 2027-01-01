---
marp: true
theme: default
size: 16:9
paginate: true
lang: ko
style: |
  section {
    --accent: #2456a6;
    --wash: #eaf0fb;
    font-family: Paperlogy, 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif;
    background: #f8fafd;
    color: #1d293d;
    border-top: 7px solid var(--accent);
    padding: 38px 64px 48px;
    justify-content: flex-start;
    font-size: 24px;
    line-height: 1.42;
  }
  section.happy { --accent: #176b59; --wash: #e6f3ec; }
  section.bottomless { --accent: #9a5028; --wash: #f8ede6; }
  section.renderer { --accent: #5144a2; --wash: #eeebfa; }
  section::after { color: #56657b; font-size: 19px; }
  section, section :is(h1, h2, h3, h4, p, li, th, td) {
    word-break: keep-all;
    overflow-wrap: normal;
  }
  h1, h2, h3 { color: #11233e; }
  h2 {
    font-size: 41px;
    letter-spacing: -0.035em;
    line-height: 1.15;
    margin: 0 0 14px;
  }
  h3 { font-size: 29px; margin: 16px 0 4px; }
  p { margin: 6px 0; }
  ul, table { margin: 9px 0; }
  li + li { margin-top: 5px; }
  li::marker { color: var(--accent); }
  table {
    display: table;
    width: 100%;
    font-size: 22px;
    background: white;
  }
  table th, table td { border-color: #dbe3ee; padding: 7px 13px; }
  table th { background: var(--wash); color: #122640; text-align: left; }
  table tr:nth-child(2n) { background: #f4f7fc; }
  a { color: var(--accent); text-underline-offset: 4px; }
  code { background: var(--wash); color: #142a47; }
  section > p:first-child:has(> strong:only-child) { margin: 3px 0 13px; }
  section > p:first-child > strong:only-child {
    display: inline-block;
    color: var(--accent);
    background: var(--wash);
    border-radius: 6px;
    padding: 4px 11px;
    font-size: 17px;
    letter-spacing: 0.025em;
  }
  section.diagram img {
    display: block;
    margin: 0 auto;
    max-height: 195px;
    max-width: 100%;
    object-fit: contain;
  }
  section.split {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    column-gap: 32px;
    align-content: center;
    align-items: start;
  }
  section.split > p:first-child, section.split h2 { grid-column: 1 / -1; }
  section.split h3 {
    grid-row: 3;
    margin: 0;
    padding-top: 10px;
    border-top: 2px solid var(--accent);
    font-size: 26px;
  }
  section.paired > p:has(> img) { grid-row: 4; align-self: center; }
  section.paired img { max-height: 145px; }
  section.paired > p:not(:first-child):not(:has(> img)) { grid-row: 5; font-size: 22px; }
  section.paired h3:first-of-type, section.paired > p:nth-of-type(2),
  section.paired > p:nth-of-type(3) { grid-column: 1; }
  section.paired h3:last-of-type, section.paired > p:nth-of-type(4),
  section.paired > p:nth-of-type(5) { grid-column: 2; }
  section.item-data > blockquote {
    grid-area: 6 / 1;
    margin: 4px 0 0;
    padding: 7px 10px;
    border-left: 3px solid var(--accent);
    background: var(--wash);
    color: inherit;
    font-size: 20px;
  }
  section.item-data > blockquote p { margin: 0; }
  section.item-data > blockquote::before,
  section.item-data > blockquote::after { content: none; }
  section.rewind blockquote {
    grid-area: 3 / 1 / 4 / -1;
    margin: 0 0 18px;
    padding: 6px 14px;
    border-left: 4px solid var(--accent);
    background: var(--wash);
    color: inherit;
    font-size: 21px;
  }
  section.rewind blockquote p { margin: 0; }
  section.rewind h3 { grid-row: 4; }
  section.rewind > p:has(> img) { grid-row: 5; }
  section.rewind > p:not(:first-child):not(:has(> img)) { grid-row: 6; }
  section.cover, section.project {
    background: #101c31;
    color: #e4eaf5;
    border-color: var(--cover-accent, #6d9ff1);
  }
  section.project.happy { --cover-accent: #76d3ad; }
  section.project.bottomless { --cover-accent: #ffab75; }
  section.project.renderer { --cover-accent: #b8aaff; }
  section.project h2 { color: #fff; font-size: 58px; margin-bottom: 5px; }
  section.project h2 + p { color: #f6f8fc; font-size: 25px; }
  section.project ul { font-size: 21px; }
  section.project li::marker, section.project a { color: var(--cover-accent); }
  section.project a[href^="https://"] {
    font-size: 17px;
    overflow-wrap: anywhere;
  }
  section.project::after { color: #aab8ce; }
  section.project {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 1.05fr);
    grid-template-rows: repeat(3, auto);
    column-gap: 52px;
    align-content: center;
    align-items: start;
  }
  section.project h2, section.project h2 + p, section.project ul { grid-column: 1; }
  section.project h2 + p { margin: 12px 0; }
  section.project p:has(> img) {
    grid-area: 1 / 2 / 4 / 3;
    align-self: center;
    display: grid;
    justify-content: center;
    gap: 14px;
    margin: 0;
  }
  section.project img, section.cover img {
    display: block;
    width: 100% !important;
    border-radius: 9px;
  }
  section.project img {
    width: auto !important;
    height: 266px;
    max-width: 100%;
    object-fit: contain;
  }
  section.project.happy {
    grid-template-columns: minmax(0, 1fr) 372px;
    grid-template-rows: repeat(4, auto);
    column-gap: 40px;
  }
  section.project.happy > p:not(:has(> img)) {
    grid-column: 1;
    color: #f6f8fc;
    font-size: 25px;
    margin: 5px 0;
  }
  section.project.happy > h2 + p { margin-top: 12px; }
  section.project.happy > p:has(> img) {
    grid-row: 1 / 5;
    grid-template-columns: repeat(2, 168px);
    gap: 12px;
  }
  section.cover {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 588px;
    grid-template-rows: 1fr repeat(3, min-content) 1fr;
    column-gap: 52px;
    align-content: center;
  }
  section.cover h1 {
    grid-column: 1;
    color: #fff;
    letter-spacing: -0.05em;
    line-height: 1.1;
    margin: 0;
  }
  section.cover h1:first-of-type {
    grid-row: 2;
    color: #dbeafe;
    font-size: 37px;
  }
  section.cover h1:last-of-type { grid-row: 3; font-size: 78px; }
  section.cover h1 + p {
    grid-area: 4 / 1;
    color: #bed5fa;
    font-size: 28px;
    margin: 12px 0 0;
  }
  section.cover p:has(> a) {
    grid-area: 5 / 1;
    align-self: start;
    color: #bed5fa;
    font-size: 19px;
    line-height: 1.6;
    margin: 30px 0 0;
  }
  section.cover a { color: #9cc2ff; }
  section.cover p:has(> img) {
    grid-area: 1 / 2 / 6 / 3;
    display: grid;
    grid-template-columns: 264px minmax(0, 1fr);
    grid-template-rows: repeat(2, auto);
    align-self: center;
    gap: 24px;
    margin: 0;
  }
  section.cover img {
    grid-column: 2;
    height: auto;
    object-fit: contain;
  }
  section.cover img:first-child {
    grid-area: 1 / 1 / 3 / 2;
    height: 100%;
    min-height: 0;
  }
  section.profile p:first-of-type {
    font-size: 27px;
    font-weight: 600;
    color: #11233e;
    margin-bottom: 13px;
    padding: 14px 20px;
    border-left: 4px solid var(--accent);
    background: var(--wash);
  }
  section.profile h3 {
    font-size: 24px;
    margin: 18px 0 0;
  }
  section.profile ul {
    display: grid;
    grid-template-columns: 1.15fr 0.8fr 1fr;
    gap: 20px;
    list-style: none;
    padding: 0;
  }
  section.profile li {
    margin: 0;
    padding-top: 8px;
    border-top: 1px solid #d5dfef;
    font-size: 22px;
  }
  section.profile li strong { display: block; color: var(--accent); font-size: 17px; }
  section.contents ol { padding-left: 38px; margin-top: 16px; }
  section.contents li { padding: 10px 0 12px 12px; }
  section.contents li + li { margin: 0; border-top: 1px solid #d5dfef; }
  section.contents li::marker { font-weight: 700; }
  section.contents li > a { color: var(--project-color); font-size: 29px; font-weight: 700; }
  section.contents li:nth-child(1) { --project-color: #176b59; }
  section.contents li:nth-child(2) { --project-color: #9a5028; }
  section.contents li:nth-child(3) { --project-color: #5144a2; }
  section.contents li:nth-child(4) { --project-color: var(--accent); }
  section.contents li > em { color: #52617a; font-size: 19px; font-style: normal; }
  section.diagram-notes > p:has(> img) { grid-area: 4 / 1; }
  section.diagram-notes > p:nth-of-type(3) { grid-area: 5 / 1; font-size: 22px; }
  section.diagram-notes > ul {
    grid-area: 4 / 2 / 6 / 3;
    padding-left: 24px;
    font-size: 22px;
  }
  section.diagram-notes li + li { margin-top: 8px; }
  section.diagram-notes img { max-height: 195px; }
  section.buffer-layout > p:has(> img) { grid-area: 4 / 1; }
  section.buffer-layout > ul { grid-area: 5 / 1; padding-left: 27px; font-size: 21px; }
  section.buffer-layout > table { grid-area: 4 / 2; font-size: 21px; }
  section.buffer-layout > p:nth-of-type(3) { grid-area: 5 / 2; font-size: 21px; }
  section.mobile-test {
    grid-template-columns: minmax(0, 1fr) 352px;
    grid-template-rows: auto auto auto;
  }
  section.mobile-test > p:first-child { grid-area: 1 / 1; }
  section.mobile-test > h2 { grid-area: 2 / 1; }
  section.mobile-test > blockquote {
    grid-area: 3 / 1;
    align-self: center;
    margin: 0;
    padding: 0;
    border: 0;
    color: inherit;
  }
  section.mobile-test > blockquote p { margin: 0; }
  section.mobile-test > blockquote p + p { margin-top: 8px; }
  section.mobile-test > p:has(> img) {
    grid-area: 1 / 2 / 4 / 3;
    align-self: center;
    margin: 0;
  }
  section.mobile-test img {
    display: block;
    margin: 0 auto;
    max-height: 490px;
    width: auto;
    border-radius: 9px;
  }
  section.platform { grid-template-columns: minmax(0, 4fr) minmax(0, 6fr); }
  section.platform > p:has(> img) { grid-area: 4 / 1; align-self: center; }
  section.platform img { max-height: 250px; }
  section.platform table { grid-area: 4 / 2; font-size: 20px; }
  section.platform th, section.platform td { padding: 7px 9px; }
  section.platform th:first-child, section.platform td:first-child { width: 27%; }
  section.split h3:first-of-type { grid-column: 1; }
  section.split h3:last-of-type { grid-column: 2; }
  section.rewards ul {
    grid-area: 4 / 1 / 6 / 2;
    list-style: none;
    padding: 0;
    margin: 12px 0 0;
  }
  section.rewards li {
    display: flow-root;
    margin: 0 0 12px;
    font-size: 20px;
  }
  section.rewards li img { float: left; margin: 3px 14px 2px 0; }
  section.rewards li strong { display: block; color: var(--accent); font-size: 22px; }
  section.rewards > p:nth-of-type(2) { grid-area: 4 / 2; }
  section.rewards > p:nth-of-type(3) { grid-area: 5 / 2; }
  section.rewards > p:not(:first-child) { font-size: 22px; margin-top: 8px; }
  section.paired > p:nth-of-type(6):not(:has(> img)) {
    grid-area: 6 / 2;
    margin-top: 0;
  }
  section.archive {
    grid-template-columns: repeat(3, minmax(0, 1fr));
    row-gap: 8px;
  }
  section.archive a { font-size: 16px; }
  section.archive > h2 { grid-row: 1; margin-bottom: 16px; }
  section.archive > h3 { grid-row: 2; }
  section.archive > h3:nth-of-type(n+4) { grid-row: 4; }
  section.archive > ul {
    grid-row: 3;
    margin: 0 0 14px;
    padding-left: 22px;
    font-size: 18px;
  }
  section.archive > ul:nth-of-type(n+4) { grid-row: 5; }
  section.archive > :is(h3, ul):nth-of-type(3n+1) { grid-column: 1; }
  section.archive > :is(h3, ul):nth-of-type(3n+2) { grid-column: 2; }
  section.archive > :is(h3, ul):nth-of-type(3n) { grid-column: 3; }

  /* 본문 슬라이드는 제목 시작 높이를 같게 둔다. */
  section.diagram, section.split:not(.archive) {
    padding-top: 56px;
    justify-content: flex-start;
    align-content: start;
  }
  section.mobile-test { grid-template-rows: auto auto 1fr; }
  section.mobile-test > blockquote { align-self: start; margin-top: 18px; }
  .cover-gallery { grid-area: 1 / 2 / 6 / 3; align-self: center; display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .cover-gallery figure { min-width: 0; margin: 0; align-self: center; }
  .cover-gallery figure:first-child { grid-row: span 2; }
  section.cover .cover-gallery img { height: 150px; object-fit: contain; }
  section.cover .cover-gallery figure:first-child img { height: 410px; }
  .cover-gallery figcaption { margin-top: 5px; color: #bed5fa; font-size: 17px; }
  section.rewind-case { justify-content: flex-start; align-content: start; padding-top: 56px; }
  .rewind-axis { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 8px 24px; padding: 8px 14px; background: var(--wash); color: var(--accent); font-weight: 700; }
  .rewind-pair { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 32px; }
  .rewind-pair figure { margin: 8px 0 0; }
  .rewind-pair h3 { margin: 0 0 8px; }
  .rewind-pair img { display: block; width: 100%; height: 176px; object-fit: contain; border-radius: 8px; background: #fff; }
  .rewind-pair figcaption { margin-top: 8px; font-size: 20px; }
---

<!-- _class: cover -->
<!-- _paginate: false -->

# 게임 클라이언트 개발자

# 포트폴리오

이지헌

GitHub <https://github.com/easy-h>  
포트폴리오 <https://easy-h.github.io/portfolio>  
이메일 <skysea001010@gmail.com>

<div class="cover-gallery">
<figure><img src="../img/projects/happy-planet/play.png" alt="Happy Planet 플레이 화면"><figcaption>Happy Planet</figcaption></figure>
<figure><img src="../img/projects/bottomless/move.png" alt="Bottomless 이동 화면"><figcaption>Bottomless</figcaption></figure>
<figure><img src="../img/projects/ehrenderer/lightmap.png" alt="EHRenderer 라이트맵 렌더링"><figcaption>EHRenderer</figcaption></figure>
</div>

---

<!-- _class: profile -->

## 자기소개

제약 안에서 방법을 찾아 게임 기능을 동작하게 만드는
게임 클라이언트 개발자 이지헌입니다.

Unity / Unreal Engine으로 시간 역행 시스템, 플랫폼별 데이터 연동, 게임 기능의 컴포넌트화를 구현해 왔습니다.
C++ / DirectX 11로는 쉐이더 데이터 전달과 머티리얼 구조를 학습하기 위한 렌더링 엔진을 개발했습니다.

Happy Planet을 만들 때는 Mac이 없어 WebGL로 스마트폰 실행 환경을 마련했고, Unity Firebase SDK가 동작하지 않자 jslib로 직접 연결해 우선 돌아가게 만들었습니다. 이후 불편한 부분은 자연스럽게 다듬어 갑니다.

### 주요 기술

- **엔진**  
  ![w:20 Unity](./image/technologies/unity.svg) Unity / ![w:20 Unreal Engine](./image/technologies/unreal-engine.svg) Unreal Engine
- **언어**  
  ![w:20 언어](./image/technologies/code.svg) C# / C++ / HLSL
- **그래픽스 / 서비스**  
  ![w:20 DirectX](./image/technologies/display.svg) DirectX 11 / ![w:20 Firebase](./image/technologies/fire.svg) Firebase

---

<!-- _class: contents -->

## 목차

1. [Happy Planet](#4)  
   이벤트 로그 기반 시간 역행 / 재실행 시스템  
   _Unity / C# / Firebase_
2. [Bottomless](#10)  
   무기 책임 분리와 기본 / 네트워크 전투 구조 개선  
   _Unreal Engine 5.3_
3. [EHRenderer](#14)  
   Shader Reflection 기반 버퍼 / 슬롯 조회와 머티리얼 시스템  
   _C++ / DirectX 11_
4. [기타 프로젝트](#18)

---

<!-- _class: project happy -->

## Happy Planet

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

![Happy Planet 타이틀 화면](../img/projects/happy-planet/title.png) ![Happy Planet 플레이 화면](../img/projects/happy-planet/play.png) ![Happy Planet 상점 화면](../img/projects/happy-planet/store.png) ![Happy Planet 다른 행성 방문 화면](../img/projects/happy-planet/other-planet.png)

---

<!-- _class: diagram happy -->

**Happy Planet**

## 행성 소유자에 따른 조작과 데이터 접근 제어

![w:950 흐름도](../img/projects/happy-planet/diagrams/happy-planet-access-control.svg)

사용자는 독립된 유닛 / 자원 / 상태를 가진 행성을 여러 개 보유하고 다른 사용자의 행성을 방문할 수 있습니다. 방문 기능을 제공하면서 다른 사용자의 행성 상태를 변경하지 못하도록 조작과 데이터 접근을 함께 구분했습니다.

- `IPlayground`를 통해 소유자와 방문자의 조작 방식을 구분했습니다. 자신의 행성은 조작할 수 있고, 다른 사용자의 행성은 관찰만 할 수 있도록 했습니다.
- Firebase Authentication의 UID로 행성 소유자와 접근자를 비교했습니다.
- 데이터베이스에서도 소유자와 접근자의 UID를 비교해, 방문자에게는 읽기 권한만 부여했습니다.

화면에서 조작을 제한하는 것과 저장소에서 쓰기 권한을 제한하는 것을 함께 적용했습니다.

---

<!-- _class: split mobile-test happy -->

**Happy Planet**

## 스마트폰 테스트를 위한 WebGL 선택

> Windows PC와 iPhone으로 개발하던 당시에는 iOS 빌드 환경을 마련하기 어려웠습니다. 실제 스마트폰에서 조작을 테스트하고 설치 없이 itch.io 링크로 공유해 피드백을 받기 위해 WebGL을 선택했습니다.
>
> WebGL 빌드에서 Unity Firebase SDK를 사용할 수 없어 `jslib`로 연동했습니다. 비로그인 사용자는 로컬 JSON 저장으로 오프라인 플레이를 지원했습니다.

![Happy Planet 로그인 화면](../img/projects/happy-planet/sign-in.png)

---

<!-- _class: diagram split platform happy -->

**Happy Planet**

## 플랫폼별 로그인과 데이터 접근 통합

### 플랫폼별 접근 흐름

![w:450 플랫폼마다 다른 데이터 접근 방식](../img/projects/happy-planet/diagrams/happy-planet-platform-data-access.svg)

### 사용자 식별과 클라우드 저장

| 구분              | 구현 방식                   |
| ----------------- | --------------------------- |
| 사용자 식별       | Firebase Authentication UID |
| Firestore         | 유닛 변경 이벤트 로그 저장  |
| Realtime Database | 게임 시간과 재화 상태 저장  |

---

<!-- _class: rewind-case happy -->

**Happy Planet**

## 게임 시간을 기준으로 변경을 취소하고 재실행

<div class="rewind-axis"><span>← 과거로 이동 / 취소와 회수</span><span>다시 진행 → / 재실행과 생산</span></div>

<div class="rewind-pair">
<figure>
<h3>유닛 변경 / 이벤트 로그</h3>
<img src="../img/projects/happy-planet/diagrams/happy-planet-event-rewind.svg" alt="유닛 변경 시각을 기준으로 이벤트를 취소하거나 재실행하는 흐름">
<figcaption>생성 / 레벨 업 / 삭제를 기록합니다. 역행 후 새 행동을 하면 로그 커서부터 덮어써 기존 미래 이벤트를 제외합니다.</figcaption>
</figure>
<figure>
<h3>반복 재화 / 시간 계산</h3>
<img src="../img/projects/happy-planet/diagrams/happy-planet-resource-production.svg" alt="게임 시간과 생산 시점을 비교해 재화를 지급하거나 회수하는 흐름">
<figcaption>생성 시각, 마지막 획득 시각, 생산 주기와 수명으로 유효한 생산분을 다시 계산합니다.</figcaption>
</figure>
</div>


---

<!-- _class: split happy rewards -->

**Happy Planet**

## 재화 처리 조건과 구현 결과

### 게임 시간과 생산 시점에 따른 처리

- ![w:60](../img/projects/happy-planet/reward-processing/reverse.svg) **역행 처리** 현재 게임 시간이 마지막 재화 획득 시각보다 과거가 되면 해당 획득을 취소합니다.
- ![w:60](../img/projects/happy-planet/reward-processing/forward.svg) **정방향 처리** 현재 게임 시간이 다음 생산 시점에 도달하면 재화를 획득하도록 했습니다.
- ![w:60](../img/projects/happy-planet/reward-processing/lifetime.svg) **수명 처리** 수명 만료 시각까지 생산하고, 이후에는 사망 상태의 생산량을 적용합니다.

### 처리 순서와 검증 결과

시간 변경 시 이벤트를 취소 / 재실행한 뒤 유닛의 생산 / 회수를 처리합니다. 생성 / 레벨 변경 이벤트에서는 이벤트 시각까지 정산하도록 했습니다.

생성 / 레벨 업의 역행 / 재진행과 반복 생산분의 획득 / 회수를 확인했습니다. 역행 후 새 행동을 하면 기존 미래 이벤트가 재실행되지 않도록 했습니다.

---

<!-- _class: project bottomless -->

## Bottomless

포스트아포칼립스 환경에서 아이템 수집 / 조합과 전투를 통해 생존하는 게임입니다.

- **개발 형태:** 팀 프로젝트 (5명)
- **역할:** 아이템 시스템, 차량 탑승 / 하차, 저장 / 불러오기, 코드 리팩토링 담당
- **개발 기간:** 2024.02–11 / 2025.04~ 리팩토링
- **기술 / 플랫폼:** Unreal Engine 5.3 / Windows
- **수상:** 2024년 프로젝트 챌린지 우수상  
  경북형 인재양성-취업연계 메타버스 아카데미
- **GitHub:** <https://github.com/Team-Prepper/BottomLess/tree/Refactoring>
- **플레이 영상:** <https://easy-h.github.io/portfolio/video/BottomLess.mp4>

![w:530 move 스크린샷](../img/projects/bottomless/move.png) ![w:530 car 스크린샷](../img/projects/bottomless/car.png)

---

<!-- _class: diagram split paired bottomless -->

**Bottomless**

## 공통 전투와 네트워크 동기화 분리

### 후속 리팩토링 전

![w:540 공통 전투와 RPC 및 복제를 함께 담당한 UBaseCombatComponent](../img/projects/bottomless/diagrams/bottomless-combat-before.svg)

`UBaseCombatComponent`에 장착 / 발사 / 재장전 / 조준을 모았습니다.
적과 플레이어는 RPC와 복제를 포함한 전투 컴포넌트를 함께 사용했습니다.

### 후속 리팩토링 후

![w:540 UUnrealCombatComponent가 기본 전투 컴포넌트를 상속해 네트워크 처리를 담당하는 구조](../img/projects/bottomless/diagrams/bottomless-combat-after.svg)

공통 전투는 `UBCombatComponent`로 옮겼습니다.
이를 상속한 `UUnrealCombatComponent`에 서버 RPC / 멀티캐스트 / 복제를 모았습니다.

---

<!-- _class: diagram split diagram-notes bottomless -->

**Bottomless**

## 목표 좌표 계산과 공격 방식 분리

### 무기의 책임 분리

![w:540 AWeapon이 목표 좌표 계산과 공격 실행을 위임하는 구조](../img/projects/bottomless/diagrams/bottomless-weapon-targeting-attacking.svg)

기존 산탄총 클래스는 산포 좌표 생성부터 트레이스와 명중 수 합산까지 맡았습니다.
새 `AWeapon`은 `Targeting->GetTarget()`으로 좌표 배열을 받아 `Attacking->Fire()`에 전달합니다.

### 구현에 적용한 방식

- **산포:** 여러 방향의 목표 좌표를 배열로 반환합니다.
- **투사체:** 좌표 배열을 순회하며 각 방향으로 투사체 생성을 요청합니다.
- **조준 효과:** 카메라 확대, 스나이퍼 위젯, 감도 변경은 별도 `UObject` 계열 객체가 처리합니다.

---

<!-- _class: diagram split paired item-data bottomless -->

**Bottomless**

## 아이템 데이터와 제작 조회

### 아이템 정의와 효과 실행

![w:540 아이템의 표시 정보와 사용 효과를 분리한 구조](../img/projects/bottomless/diagrams/bottomless-item-data-effect-slides.svg)

`FItemMeta`는 이름 / 아이콘 / 생성 클래스를 보관하고, `ItemManager`는 정보 조회와 액터 생성을 맡습니다.  
`FItem::Use()`는 문자열에서 생성한 효과 객체를 실행합니다.

> **호출 예시**　`Drink:20` → `IPlayerAbility::Drink(20)`

### 제작 조회 방식의 변화

![w:540 재료 코드 기준 조회에서 결과 아이템 기준 조회로 변경한 흐름](../img/projects/bottomless/diagrams/bottomless-crafting-lookup.svg)

초기에는 재료 두 개의 코드를 일정한 순서로 묶어 키로 사용했습니다. 변경 후에는 결과 아이템별로 필요한 재료를 조회하고, 인벤토리에서 재료별 보유 개수를 확인합니다.

---

<!-- _class: project renderer -->

## EHRenderer

렌더링 파이프라인과 쉐이더 데이터 전달 구조를 이해하기 위해 개발한 학습용 렌더링 엔진입니다.

- **개발 형태:** 개인 프로젝트
- **역할:** 렌더링 엔진 설계 / 구현
- **기술:** C++, DirectX 11, HLSL, JSON
- **참고 자료:** Rastertek DirectX 11 튜토리얼  
  <https://www.rastertek.com/tutdx11win10.html>
- **직접 설계:** Shader Reflection으로 버퍼 크기 / 슬롯 조회
- **GitHub:** <https://github.com/easy-h/EHRenderer>

![w:530 texture 스크린샷](../img/projects/ehrenderer/texture.png) ![w:530 lightmap 스크린샷](../img/projects/ehrenderer/lightmap.png)

---

<!-- _class: diagram split buffer-layout renderer -->

**EHRenderer**

## Shader Reflection과 상수 버퍼 배치

### 버퍼 크기와 바인딩 슬롯 조회

![w:540 Shader Reflection부터 GPU 상수 버퍼 생성 및 바인딩까지의 흐름](../img/projects/ehrenderer/diagrams/ehrenderer-shader-reflection.svg)

- 쉐이더별 수동 처리를 범용 `DX11Shader`로 옮겼습니다.
- VS / PS 바이트코드에 `D3DReflect()`를 호출해 `bufferDesc.Size`와 `bindDesc.BindPoint`를 읽습니다.
- `VSSetConstantBuffers()`와 `PSSetConstantBuffers()`에서 각 단계의 슬롯에 연결합니다.

### FadeBuffer의 16바이트 배치

| CPU 버퍼 범위 | HLSL 선언          | 크기     |
| ------------- | ------------------ | -------- |
| [0, 4)        | `float fadeAmount` | 4바이트  |
| [4, 16)       | `float3 padding`   | 12바이트 |

Reflection으로 버퍼 전체 크기와 슬롯을 얻습니다. CPU 데이터는 JSON 배열 순서대로 연속 복사해 총 16바이트를 구성합니다.

---

<!-- _class: diagram split diagram-notes renderer -->

**EHRenderer**

## 공유 쉐이더와 머티리얼별 CPU 데이터

### 공유 쉐이더와 개별 속성

![w:540 두 머티리얼이 쉐이더를 공유하고 그리기 직전에 각자의 CPU 데이터를 업로드하는 흐름](../img/projects/ehrenderer/diagrams/ehrenderer-material-data.svg)

`Material::Initialize()`에서 JSON의 쉐이더 이름으로 공유 객체를 조회합니다. CPU 속성은 머티리얼별 `_slotInfor`에 보관합니다.

### 업로드 시점과 캐시 조건

- **그리기 직전 업로드:** `Material::Render()`에서 `SetSlot()`을 호출해 자기 값을 공유 GPU 상수 버퍼에 올립니다. 버퍼 갱신에는 `D3D11_MAP_WRITE_DISCARD`를 사용합니다.
- **JSON 경로와 캐시:** 같은 경로는 캐시된 `Material` 객체를 공유합니다. CPU 속성을 독립적으로 유지할 머티리얼은 서로 다른 JSON 경로를 사용합니다.

---

<!-- _class: diagram split paired renderer -->

**EHRenderer**

## 머티리얼 속성과 상수 버퍼 초기화

### JSON 속성으로 CPU 버퍼 구성

![w:540 JSON 속성으로 CPU 버퍼 구성 흐름도](../img/projects/ehrenderer/diagrams/ehrenderer-json-buffer.svg)

머티리얼 JSON의 타입과 값을 CPU 데이터로 변환하고, 렌더 시 상수 버퍼로 전달하도록 구성했습니다.
속성이 지정된 CPU 버퍼는 값 초기화한 뒤 데이터를 복사해, 기록하지 않은 영역이 0으로 유지되도록 했습니다.

### 생략한 상수 버퍼의 초기화

![w:540 생략한 상수 버퍼의 초기화 흐름도](../img/projects/ehrenderer/diagrams/ehrenderer-buffer-reset.svg)

생략한 일반 속성 버퍼는 `Material::Render()`에서 `ResetSlot()`을 호출해 0으로 초기화합니다. 전략이 담당하는 슬롯과 행렬 버퍼 슬롯은 이 초기화 대상에서 제외됩니다.

`mat-fade.json`의 `fadeAmount`가 `0.5`이면 쉐이더에서 샘플 색상에 `0.5`를 곱하도록 구성했습니다.

---

<!-- _class: split archive -->

## 기타 프로젝트

### Arena Invader

- **Unity 턴제 보드 게임**
- 기물 이동 / 도착 이벤트 모듈화
- RPC와 시드값 공유로 주사위 동기화
- AI / 사용자 조작 분리
- 4명 팀, 3일 게임잼 2등 (2024.11)
- <https://easy-h.itch.io/arena-invader>

### EHTool

- **Unity 개발 보조 도구**
- 다국어 UI, UI 우선순위 관리
- JSON / XML 데이터 접근 모듈
- Happy Planet / Arena Invader에 활용

### The Sixth Legend

- **Unity 멀티플레이 턴제 RPG**
- 캐릭터 조작 인터페이스 분리
- 로컬 / 네트워크 플레이 지원

### Super Pong Bros

- **Unity 아케이드 게임**
- 오브젝트 풀링
- ScriptableObject로 퀘스트 / 페이즈 관리

### Cross Number

- **Unity 수식 퍼즐 게임**
- 수식 계산 / 클리어 검증
- WebGL Firebase 연동

### Student Survivor

- **Unity 뱀서라이크 게임**
- 인터페이스 기반 퀘스트 / 보상 시스템
- UI 접근 구조 설계
