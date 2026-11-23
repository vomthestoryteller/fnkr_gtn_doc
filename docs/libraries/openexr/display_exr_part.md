# Display EXR Part

**EXR 파트를 노출 및 디스플레이 변환 또는 OCIO 색상 관리를 적용하여 8비트 RGB (또는 RGBA) PNG로 렌더링합니다.**

카테고리: `EXR`

## 개요 (TL;DR)

- [Load EXR](load_exr.md) 또는 [Read EXR](read_exr.md)에서 `EXRPartArtifact`를 전달받아 RGB 표시 채널을 자동 선택하고 캔버스에서 미리 볼 수 있는 `ImageUrlArtifact`를 출력합니다.
- 두 가지 색상 모드 지원: `basic` (노출 + `sRGB`, `rec709`, `rec1886` 또는 `raw` 디스플레이 변환) 및 `ocio` (연결된 `OCIOColorParamsArtifact`를 통한 OCIO 디스플레이-뷰 변환).
- 파트에서 알파 채널(`A`)이 발견되면 알파가 자동으로 포함됩니다.
- 노드 실행 후 **Open in external viewer** 버튼을 클릭하면 설정된 HDR 뷰어에서 원본 EXR이 열립니다 ([라이브러리 설정](index.md#library-settings) 참조).

## 일반적인 워크플로우 위치

```text
Load EXR → [Display EXR Part] → (이미지 출력)
```

## 노드 미리보기

<!-- TODO: add ../assets/display-exr-part.png screenshot -->

## 입력 (Inputs) {: #inputs }

| 이름 | 타입 | 필수 여부 | 설명 |
| --- | --- | --- | --- |
| `part` | `EXRPartArtifact` | 예 | 렌더링할 EXR 파트입니다. 씬 리니어(scene-linear) HDR 데이터로 간주하며 색역 변환은 적용되지 않습니다. |
| `exposure` | `float` | 아니요 | 톤 매핑 또는 OCIO 변환 전에 적용되는 EV 스톱 단위의 노출입니다. 범위 -10 ~ +10, 기본값 `0.0`. |
| `color_params` | `OCIOColorParamsArtifact` | 아니요 | [OCIO Color Parameters](../opencolorio/ocio_color_parameters.md)에서 전달받습니다. `color_mode`가 `ocio`일 때 필수입니다. |

## 출력 (Outputs) {: #outputs }

| 이름 | 타입 | 설명 |
| --- | --- | --- |
| `image` | `ImageUrlArtifact` | 선택한 디스플레이 변환으로 인코딩된, 캔버스 내 표시용 8비트 RGB 또는 RGBA PNG입니다. |

## 파라미터 (Parameters) {: #parameters }

| 이름 | 타입 | 기본값 | 설명 |
| --- | --- | --- | --- |
| `color_mode` | `basic \| ocio` | OpenColorIO 라이브러리가 설치된 경우 `ocio`, 그렇지 않으면 `basic` | `basic`은 로컬 디스플레이 변환을 사용하고, `ocio`는 연결된 `OCIOColorParamsArtifact`를 사용합니다. |
| `tone_mapping` | `sRGB \| rec709 \| rec1886 \| raw` | `sRGB` | `color_mode`가 `basic`일 때의 디스플레이 변환입니다. [OpenColorIO 연동](index.md#opencolorio-integration)을 참조하세요. `ocio` 모드에서는 숨겨집니다. |
| `embed_color_profile` | `bool` | `false` | 디스플레이 변환을 명시하는 ICC 프로파일을 임베드하여, 색상 관리 뷰어가 `rec709`/`rec1886`/`raw`를 올바르게 표시하도록 합니다. `ocio` 모드에서는 숨겨집니다. |
| `output_file` | `str` | `display_exr.png` | 저장할 파일 이름이며, 프로젝트의 출력 위치를 기준으로 해석됩니다. 저장된 위치는 `image`에 담겨 전달됩니다. |

## 팁 및 주의사항

- **OCIO 모드에는 연결된 `color_params`가 필요합니다.** 이것이 없으면 노드가 명확한 오류와 함께 실패합니다 — OCIO 설정이 없다면 `color_mode`를 `basic`으로 전환하세요.
- **데이터는 씬 리니어(scene-linear)로 간주됩니다.** 입력 색역 변환이 적용되지 않으므로 EXR에 디스플레이 참조(display-referred) 또는 로그(log) 데이터가 저장되어 있는 경우 올바른 소스 색공간과 함께 OCIO 모드를 사용하세요.
- **OCIO 실패는 명확하게 보고됩니다.** 잘못된 설정이나 유효하지 않은 디스플레이/뷰가 지정되면 조용히 `basic` 모드로 대체되는 대신 노드가 실패합니다.
- **`basic` 모드는 1.0을 초과하는 값을 클리핑합니다.** 디스플레이 변환은 하이라이트를 톤 매핑하지 않습니다. `exposure`를 낮추거나 톤 매핑된 뷰를 위해 OCIO 모드를 사용하세요.

## 관련 항목

- [Load EXR](load_exr.md) · [Read EXR](read_exr.md) — `part` 입력을 제공합니다.
- [Display EXR Channel](display_exr_channel.md) — 개별 채널로부터 표시 이미지를 직접 조합합니다.
- [OCIO Color Parameters](../opencolorio/ocio_color_parameters.md) — `color_params` 입력을 제공합니다.
