---
title: EHRenderer
date: 2026-03-09
tags: [개인 프로젝트, 엔진, DirectX11, 대표]
marp: true
theme: portfolio
style: |
  section { --accent: light-dark(#5144a2, #b8aaff); }
---

## EHRenderer

EHRenderer는 렌더링 파이프라인과 쉐이더 데이터 전달 구조를 이해하기 위해 개발한 DirectX 11 학습용 렌더링 엔진입니다.
[Rastertek 튜토리얼](https://www.rastertek.com/tutdx11win10.html)을 참고했고, 튜토리얼과 달리 Shader Reflection으로 상수 버퍼 크기와 바인딩 슬롯을 조회하는 구조를 직접 설계했습니다.

<div class="cols">
<div>

![half 텍스처 렌더링 결과](../../overview/image/ehrenderer/texture.png)

</div>
<div>

![half 라이트맵 렌더링 결과](../../overview/image/ehrenderer/lightmap.png)

</div>
</div>

---

## Shader Reflection 기반 상수 버퍼 조회

<div class="cols">
<div>

![diagram 상수 버퍼 조회 흐름](../../overview/image/marp/ehrenderer-shader-reflection.svg)

개별 쉐이더 클래스에서 상수 버퍼를 수동으로 처리하던 구조를 범용 `DX11Shader`로 옮겼습니다.

</div>
<div>

- VS / PS 바이트코드에 `D3DReflect()`를 호출해 `bufferDesc.Size`로 버퍼 전체 크기 조회
- `bindDesc.BindPoint`로 슬롯을 저장하고 `VSSetConstantBuffers()`, `PSSetConstantBuffers()`로 연결
- 쉐이더 시그니처를 분석해 입력 레이아웃 자동 생성

</div>
</div>

---

## FadeBuffer의 16바이트 배치

| CPU 버퍼 범위 | HLSL 선언 | 크기 |
| --- | --- | --- |
| [0, 4) | `float fadeAmount` | 4바이트 |
| [4, 16) | `float3 padding` | 12바이트 |

머티리얼의 CPU 속성 데이터는 JSON 배열에 정의한 순서대로 연속 복사합니다. 변수별 오프셋 조회와 패딩 자동 처리는 하지 않습니다.

---

## 머티리얼별 CPU 데이터와 상수 버퍼

<div class="cols">
<div>

![diagram 머티리얼 데이터 흐름](../../overview/image/marp/ehrenderer-material-data.svg)

</div>
<div>

- `Material::Initialize()`에서 JSON의 쉐이더 이름으로 공유 객체를 조회하고, 머티리얼별로 CPU 속성 데이터를 보관
- `Material::Render()`는 객체를 그리기 직전에 자신의 값을 `SetSlot()`으로 업로드
    - 상수 버퍼 갱신에는 `D3D11_MAP_WRITE_DISCARD`를 사용
- 같은 JSON 경로는 캐시된 `Material` 객체를 공유하므로, 독립된 데이터가 필요한 머티리얼은 JSON 경로를 나눠 구성

</div>
</div>

---

## 생략한 속성의 초기화

<div class="cols">
<div>

![diagram JSON 속성 복사 흐름](../../overview/image/marp/ehrenderer-json-buffer.svg)

![diagram 속성 초기화 흐름](../../overview/image/marp/ehrenderer-buffer-reset.svg)

</div>
<div>

- 속성을 지정한 CPU 버퍼는 값 초기화한 뒤 복사해, 기록하지 않은 영역이 0으로 유지
- 생략한 일반 속성 버퍼는 `ResetSlot()`으로 0 초기화
    - 전략이 담당하는 슬롯과 행렬 버퍼 슬롯은 대상에서 제외

</div>
</div>
