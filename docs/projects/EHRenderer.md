---
title: EHRenderer
header: EHRenderer
date: 2026-03-09
tags: [개인 프로젝트, 엔진, DirectX11, 대표]
marp: true
theme: overview
size: 16:9
paginate: true
---

<!-- _class: project intro wide renderer lead -->
<!-- _paginate: false -->

<div class="cols">
<div>

<div class="stack">

![shot 텍스처 렌더링 결과](../../img/projects/ehrenderer/texture.png) ![shot 라이트맵 렌더링 결과](../../img/projects/ehrenderer/lightmap.png)

</div>

</div>
<div>

# EHRenderer

렌더링 파이프라인과 쉐이더 데이터 전달 구조를 이해하기 위해 개발한 학습용 렌더링 엔진입니다.

- **개발 형태:** 개인 프로젝트
- **역할:** 렌더링 엔진 설계 / 구현
- **기술:** C++, DirectX 11, HLSL, JSON
- **참고 자료:** Rastertek DirectX 11 튜토리얼  
  <https://www.rastertek.com/tutdx11win10.html>
- **직접 설계:** Shader Reflection으로 버퍼 크기 / 슬롯 조회
- **GitHub:** <https://github.com/easy-h/EHRenderer>

</div>
</div>

---

<!-- _class: diagram split buffer-layout renderer -->

## Shader Reflection과 상수 버퍼 배치

### 버퍼 크기와 바인딩 슬롯 조회

![w:540 Shader Reflection부터 GPU 상수 버퍼 생성 및 바인딩까지의 흐름](../../img/projects/ehrenderer/diagrams/ehrenderer-shader-reflection.svg)

- 쉐이더별 수동 처리를 범용 `DX11Shader`로 옮겼습니다.
- VS / PS 바이트코드에 `D3DReflect()`를 호출해 `bufferDesc.Size`와 `bindDesc.BindPoint`를 읽습니다.
- `VSSetConstantBuffers()`와 `PSSetConstantBuffers()`에서 각 단계의 슬롯에 연결합니다.

### Reflection으로 확인한 16바이트 / FadeBuffer

| CPU 버퍼 범위 | HLSL 선언          | 크기     |
| ------------- | ------------------ | -------- |
| [0, 4)        | `float fadeAmount` | 4바이트  |
| [4, 16)       | `float3 padding`   | 12바이트 |

Reflection으로 버퍼 전체 크기와 슬롯을 얻습니다. CPU 데이터는 JSON 배열 순서대로 연속 복사해 총 16바이트를 구성합니다.

---

<!-- _class: diagram split diagram-notes renderer -->

## 공유 쉐이더와 머티리얼별 CPU 데이터

### 공유 쉐이더와 개별 속성

![w:540 두 머티리얼이 쉐이더를 공유하고 그리기 직전에 각자의 CPU 데이터를 업로드하는 흐름](../../img/projects/ehrenderer/diagrams/ehrenderer-material-data.svg)

`Material::Initialize()`에서 JSON의 쉐이더 이름으로 공유 객체를 조회합니다. CPU 속성은 머티리얼별 `_slotInfor`에 보관합니다.

### 업로드 시점과 캐시 조건

- **그리기 직전 업로드:** `Material::Render()`에서 `SetSlot()`을 호출해 자기 값을 공유 GPU 상수 버퍼에 올립니다. 버퍼 갱신에는 `D3D11_MAP_WRITE_DISCARD`를 사용합니다.
- **JSON 경로와 캐시:** 같은 경로는 캐시된 `Material` 객체를 공유합니다. CPU 속성을 독립적으로 유지할 머티리얼은 서로 다른 JSON 경로를 사용합니다.

---

<!-- _class: diagram split paired renderer -->

## 머티리얼 속성과 상수 버퍼 초기화

### JSON 속성으로 CPU 버퍼 구성

![w:540 JSON 속성으로 CPU 버퍼 구성 흐름도](../../img/projects/ehrenderer/diagrams/ehrenderer-json-buffer.svg)

머티리얼 JSON의 타입과 값을 CPU 데이터로 변환하고, 렌더 시 상수 버퍼로 전달하도록 구성했습니다.
속성이 지정된 CPU 버퍼는 값 초기화한 뒤 데이터를 복사해, 기록하지 않은 영역이 0으로 유지되도록 했습니다.

### 생략한 상수 버퍼의 초기화

![w:540 생략한 상수 버퍼의 초기화 흐름도](../../img/projects/ehrenderer/diagrams/ehrenderer-buffer-reset.svg)

생략한 일반 속성 버퍼는 `Material::Render()`에서 `ResetSlot()`을 호출해 0으로 초기화합니다. 전략이 담당하는 슬롯과 행렬 버퍼 슬롯은 이 초기화 대상에서 제외됩니다.

`mat-fade.json`의 `fadeAmount`가 `0.5`이면 쉐이더에서 샘플 색상에 `0.5`를 곱하도록 구성했습니다.
