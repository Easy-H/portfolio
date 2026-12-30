---
title: EHRenderer
date: 2026-03-09
tags: [개인 프로젝트, 엔진, DirectX11]
---

EHRenderer는 렌더링 파이프라인과 쉐이더 데이터 전달 구조를 이해하기 위해 개발한 DirectX 11 학습용 렌더링 엔진입니다.
[Rastertek 튜토리얼](https://www.rastertek.com/tutdx11win10.html)을 참고했고, 튜토리얼과 달리 Shader Reflection으로 상수 버퍼 크기와 바인딩 슬롯을 조회하는 구조를 직접 설계했습니다.

![텍스처 렌더링 결과](../../overview/image/ehrenderer/texture.png)
![라이트맵 렌더링 결과](../../overview/image/ehrenderer/lightmap.png)

## Shader Reflection 기반 상수 버퍼 조회

개별 쉐이더 클래스에서 상수 버퍼를 수동으로 처리하던 구조를 범용 `DX11Shader`로 옮겼습니다.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 200
---
flowchart TB
    A["VS / PS 바이트코드<br/>Shader Reflection"] --> B["상수 버퍼 전체 크기<br/>바인딩 슬롯 조회"]
    B --> C["GPU 상수 버퍼 생성<br/>쉐이더 단계별 바인딩"]
    D["JSON 배열 순서로<br/>CPU 속성 데이터 복사"] --> C
```

- VS / PS 바이트코드에 `D3DReflect()`를 호출하고 `bufferDesc.Size`로 상수 버퍼 전체 크기를 조회
- `bindDesc.BindPoint`로 바인딩 슬롯을 저장하고 `VSSetConstantBuffers()`와 `PSSetConstantBuffers()`로 연결
- 쉐이더 시그니처를 분석해 입력 레이아웃을 자동 생성
- 머티리얼의 CPU 속성 데이터는 JSON 배열에 정의한 순서대로 연속 복사
    - 변수별 오프셋 조회와 패딩 자동 처리는 하지 않음
    - `FadeBuffer`는 `float fadeAmount`와 `float3 padding`으로 선언해 총 16바이트를 구성

## 머티리얼별 CPU 데이터와 상수 버퍼

```mermaid
---
config:
  flowchart:
    wrappingWidth: 200
---
flowchart TB
    A["이름으로 조회한 공유 쉐이더"] --> B["머티리얼 A<br/>별도 JSON 경로 / CPU 데이터"]
    A --> C["머티리얼 B<br/>별도 JSON 경로 / CPU 데이터"]
    B --> D["A를 그리기 직전<br/>SetSlot으로 업로드"]
    C --> E["B를 그리기 직전<br/>SetSlot으로 업로드"]
    D --> F["공유 GPU 상수 버퍼 갱신"]
    E --> F
```

- `Material::Initialize()`에서 JSON의 쉐이더 이름으로 공유 객체를 조회하고, 머티리얼별로 CPU 속성 데이터를 보관
- `Material::Render()`는 객체를 그리기 직전에 자신의 값을 `SetSlot()`으로 업로드
    - 상수 버퍼 갱신에는 `D3D11_MAP_WRITE_DISCARD`를 사용
- 같은 JSON 경로는 캐시된 `Material` 객체를 공유하므로, 독립된 데이터가 필요한 머티리얼은 JSON 경로를 나눠 구성

## 생략한 속성의 초기화

```mermaid
---
config:
  flowchart:
    wrappingWidth: 200
---
flowchart TB
    A["JSON 속성 정의"] --> B["값 초기화한 CPU 버퍼에<br/>배열 순서대로 복사"]
    B --> C["Render에서 SetSlot 호출"]
    D["일반 속성 버퍼 생략"] --> E["Render에서 ResetSlot 호출<br/>ZeroMemory로 0 초기화"]
```

- 속성을 지정한 CPU 버퍼는 값 초기화한 뒤 복사해, 기록하지 않은 영역이 0으로 유지
- 생략한 일반 속성 버퍼는 `ResetSlot()`으로 0 초기화
    - 전략이 담당하는 슬롯과 행렬 버퍼 슬롯은 대상에서 제외
