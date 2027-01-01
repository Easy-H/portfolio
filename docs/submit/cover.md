---
title: 게임 클라이언트 포트폴리오
marp: true
theme: overview
size: 16:9
paginate: true
lang: ko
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
<figure><img src="../../img/projects/happy-planet/play.png" alt="Happy Planet 플레이 화면"><figcaption>Happy Planet</figcaption></figure>
<figure><img src="../../img/projects/bottomless/move.png" alt="Bottomless 이동 화면"><figcaption>Bottomless</figcaption></figure>
<figure><img src="../../img/projects/ehrenderer/lightmap.png" alt="EHRenderer 라이트맵 렌더링"><figcaption>EHRenderer</figcaption></figure>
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
  ![w:20 Unity](../../img/technologies/unity.svg) Unity / ![w:20 Unreal Engine](../../img/technologies/unreal-engine.svg) Unreal Engine
- **언어**  
  ![w:20 언어](../../img/technologies/code.svg) C# / C++ / HLSL
- **그래픽스 / 서비스**  
  ![w:20 DirectX](../../img/technologies/display.svg) DirectX 11 / ![w:20 Firebase](../../img/technologies/fire.svg) Firebase

---

<!-- _class: contents -->

## 목차

1. **Happy Planet**  
   이벤트 로그 기반 시간 역행 / 재실행 시스템  
   _Unity / C# / Firebase_
2. **Bottomless**  
   무기 책임 분리와 기본 / 네트워크 전투 구조 개선  
   _Unreal Engine 5.3_
3. **EHRenderer**  
   Shader Reflection 기반 버퍼 / 슬롯 조회와 머티리얼 시스템  
   _C++ / DirectX 11_
4. **기타 프로젝트**
