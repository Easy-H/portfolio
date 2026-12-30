---
title: Happy Planet
date: 2024-07-14
tags: [개인 프로젝트, 게임]
marp: true
style: |
  section {
    place-content: flex-start;
    justify-content: flex-start;
    padding: 56px;
    font-size: 28px;
    background: var(--slide-bg, #fff);
    color: var(--text-main, #222);
    --fgColor-default: var(--text-main, #222);
    --fgColor-accent: var(--accent-color, #0969da);
    --bgColor-muted: var(--secondary-bg, #f6f8fa);
    --bgColor-neutral-muted: var(--accent-soft, #818b981f);
    --borderColor-default: var(--border-color, #d1d9e0);
  }
  h2 { margin: 0 0 24px; color: var(--text-main, #222); }
  h3 { margin: 28px 0 12px; color: var(--text-main, #222); }
  img[alt~="diagram"] { display: block; box-sizing: border-box; width: 100%; height: auto; max-height: 360px; object-fit: contain; margin: 0 auto 20px; padding: 12px; border-radius: 12px; background: #fff; }
  img[alt~="shot"] { height: 430px; margin: 0 8px 16px; border-radius: 8px; }
  p:has(img[alt~="shot"]) { text-align: center; }
  section.intro { font-size: 27px; }
  section.dense { font-size: 25px; }
  section.dense img[alt~="diagram"] { max-height: 210px; }
---

<!-- _class: intro -->

## Happy Planet

행성을 회전시켜 시간을 조작하고, 유닛을 배치해 자원을 관리하는 시뮬레이션 게임

- **담당:** 전체 시스템 설계 / 개발, UI 설계, Firebase 연동
- **기술:** Unity, C#, Firebase, EHTool
- **플랫폼:** WebGL
- **기간:** 2022년 해커톤 초기 버전, 2023.08 ~ 2024.12 전면 개편, 이후 유지보수
- **수상:** 2022년 경북 게임인 해커톤 4등(팀: IXXP)

### 게임 소개

2022년 경북 게임인 해커톤에서 4등을 수상한 작품(팀: IXXP)을 2023년 8월부터 크게 개편한 게임입니다.

**Happy Planet**은 다양한 유닛을 배치하고 시간의 흐름을 조작하며 자원을 관리하는 시뮬레이션 게임입니다.

행성을 직접 회전시켜 시간을 조작할 수 있으며, 이로 인해 유닛의 행동과 결과가 실시간으로 변화합니다.  

- 정방향 시간: 유닛이 작동하여 자원 생성  
- 역방향 시간: 과거 상태로 회귀하여 모든 행동과 자원이 되돌아감
- 시간 역행은 첫 날 이후로만 되돌아갈 수 있음

---

## 게임 화면

![shot 타이틀](../../overview/image/happy-planet/title.png) ![shot 플레이](../../overview/image/happy-planet/play.png) ![shot 상점](../../overview/image/happy-planet/store.png) ![shot 방문](../../overview/image/happy-planet/other-planet.png)

---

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

<!-- _class: dense -->

## WebGL과 플랫폼별 데이터 접근

![diagram 플랫폼별 데이터 접근 구조](../../overview/image/marp/happy-planet-platform-data-access.svg)

- 실제 스마트폰에서 조작과 게임 경험을 확인하고 다른 사람의 피드백을 받고자 함
    - 개발 환경은 Windows PC와 iPhone이었고, Mac이 없어 iOS 빌드 환경을 마련하기 어려웠음
    - 스마트폰 브라우저에서 실행할 수 있고 itch.io에서 설치 없이 링크로 공유할 수 있는 WebGL을 선택
- Unity Firebase SDK가 WebGL 빌드에서 동작하지 않는 문제를 `jslib` 연동으로 해결
- 로그인과 데이터 접근을 `IAuth`, `IDatabaseConnector`로 추상화해 플랫폼별 구현을 분리
- 비로그인 사용자는 로컬 JSON 저장으로 오프라인 플레이 지원

---

## 시간 역행: 유닛 변경 이벤트

![diagram 이벤트 취소와 재실행 흐름](../../overview/image/marp/happy-planet-event-rewind.svg)

- 매 시점의 전체 상태를 저장하는 대신, WAL의 변경 로그 복구 방식에서 착안해 유닛 변경 이벤트를 기록
    - 역행과 재실행이 빈번한 구조에서는 변경 로그를 누적하는 방식이 더 적합
- 현재 게임 시간이 이벤트 발생 시각보다 과거가 되면 취소하고, 다시 지나면 재실행
- 역행 후 새 이벤트가 발생하면 로그 커서 위치에 새 기록을 쓰고 유효 범위를 갱신해 기존 미래 이벤트가 재실행되지 않도록 함

---

## 시간 역행: 재화 생산과 회수

![diagram 재화 생산 흐름](../../overview/image/marp/happy-planet-resource-production.svg)

- 발생 빈도가 높은 재화 획득은 이벤트 로그에서 제외해 저장 공간과 저장 시간을 절약하고 중복 발생을 방지
- **역행:** 현재 게임 시간이 마지막 획득 시각보다 과거가 되면 해당 획득을 취소
- **정방향:** 현재 게임 시간이 다음 생산 시점에 도달하면 재화를 획득
- **수명:** 만료 시각까지 생산하고, 이후에는 사망 상태의 생산량을 적용
- 생성 / 레벨 업의 역행과 재진행, 반복 생산분의 획득과 회수를 확인

---

<!-- _class: dense -->

## `ScriptableObject` 유닛 데이터 관리

- 싱글톤 패턴으로 구현한 UnitManager를 통해 모든 유닛에 대한 일관된 접근 포인트 제공
    - 데이터 관리의 효율성 증대
- 유닛의 아이콘, 이름, 설명, 레벨에 따른 재화 획득 정보를 `ScriptableObject`로 관리
    - 런타임 시 불필요한 메모리 할당을 줄임
    - 디자이너, 기획자가 코드 수정 없이 유닛 데이터를 손쉽게 생성, 수정 가능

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
