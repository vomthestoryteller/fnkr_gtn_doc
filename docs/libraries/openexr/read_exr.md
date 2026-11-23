# Read EXR

**EXR 파일 또는 시퀀스의 한 프레임을 읽어, 볼 수 있는 이미지와 파트 및 채널 디스크립터를 하나의 노드로 출력합니다.**

카테고리: `EXR`

## 개요 (TL;DR)

- `Load EXR → Display EXR Part`의 일반적인 경우를 하나의 노드로 처리합니다: 파일을 지정하면 선택한 파트와 레이어를 PNG로 렌더링합니다.
- 단일 `.exr` 경로, `render.####.exr` 같은 프레임 패턴, 또는 연결된 `Sequence`(**Scan Sequence**에서 전달)를 받을 수 있습니다.
- 실행당 한 프레임을 렌더링합니다. 시퀀스를 순회하려면 **For Loop Start**의 `index`를 `frame`에 연결하세요.
- `EXRPartArtifact`와 `EXRChannelArtifact` 디스크립터 목록도 함께 출력합니다. 파트는 [Display EXR Part](display_exr_part.md)에 연결합니다. [Display EXR Channel](display_exr_channel.md)과 [Save EXR](save_exr.md)는 개별 채널을 받으므로, [Get From List](../../nodes/lists/get_from_list.md)로 `channels`에서 채널을 하나씩 꺼내세요.
- [Display EXR Part](display_exr_part.md)와 동일한 색상 관리를 사용합니다.
- **Open in external viewer** 버튼을 클릭하면 설정된 HDR 뷰어에서 원본 EXR이 열립니다 ([라이브러리 설정](index.md#library-settings) 참조).

## 일반적인 워크플로우 위치

```text
[Read EXR] → (image output)
           ↘ part → Display EXR Part
           ↘ channels → Get From List → Display EXR Channel / Save EXR
```

## 노드 미리보기

<!-- TODO: add ../assets/read-exr.png screenshot -->

## 입력 (Inputs) {: #inputs }

| 이름 | 타입 | 필수 여부 | 설명 |
| --- | --- | --- | --- |
| `path` | `str \| Sequence` | 예 | `.exr` 파일의 경로 또는 `render.####.exr` 같은 프레임 패턴입니다. 연결된 `Sequence`는 그대로 사용됩니다. |
| `part_name` | `str` | 아니요 | 파일에서 읽을 파트입니다. 단일 파트 파일에서는 숨겨집니다. |
| `layer` | `str` | 아니요 | 선택한 파트에서 렌더링할 레이어입니다. 파트에 레이어가 하나뿐이면 숨겨집니다. |
| `frame` | `int` | 아니요 | 디스크의 파일 이름과 일치하는, 읽을 절대 프레임 번호입니다. 단일 파일에서는 숨겨집니다. 순회하려면 **For Loop Start**의 `index`를 연결하세요. |

## 파라미터 (Parameters) {: #parameters }

| 이름 | 타입 | 기본값 | 설명 |
| --- | --- | --- | --- |
| `output_file` | `str` | `read_exr.png` | 저장할 파일 이름이며, 프로젝트의 출력 위치를 기준으로 해석됩니다. 시퀀스의 경우 이름에 프레임 번호가 추가됩니다. 저장된 위치는 `image`에 담겨 전달됩니다. |

### 색상 관리 (Color Management) *(기본적으로 접혀 있음)*

| 이름 | 타입 | 기본값 | 설명 |
| --- | --- | --- | --- |
| `exposure` | `float` | `0.0` | 디스플레이 변환 또는 OCIO 변환 전에 적용되는 EV 스톱 단위의 노출입니다. 범위 −10 ~ +10. |
| `color_mode` | `basic \| ocio` | OpenColorIO 라이브러리가 설치된 경우 `ocio`, 그렇지 않으면 `basic` | `basic`은 로컬 디스플레이 변환을 사용하고, `ocio`는 연결된 `OCIOColorParamsArtifact`를 사용합니다. |
| `tone_mapping` | `sRGB \| rec709 \| rec1886 \| raw` | `sRGB` | `color_mode`가 `basic`일 때의 디스플레이 변환입니다. [OpenColorIO 연동](index.md#opencolorio-integration)을 참조하세요. `ocio` 모드에서는 숨겨집니다. |
| `color_params` | `OCIOColorParamsArtifact` | — | [OCIO Color Parameters](../opencolorio/ocio_color_parameters.md)에서 전달받습니다. `color_mode`가 `ocio`일 때 필수입니다. |
| `embed_color_profile` | `bool` | `false` | 디스플레이 변환을 명시하는 ICC 프로파일을 임베드합니다. `ocio` 모드에서는 숨겨집니다. |

## 출력 (Outputs) {: #outputs }

| 이름 | 타입 | 설명 |
| --- | --- | --- |
| `image` | `ImageUrlArtifact` | 선택한 디스플레이 변환으로 인코딩된 현재 프레임의 8비트 PNG입니다. |
| `part` | `EXRPartArtifact` | 읽은 파트의 디스크립터입니다. |
| `channels` | `list[EXRChannelArtifact]` | 읽은 파트의 채널당 하나의 디스크립터입니다. |

### EXR 정보 (EXR Info) *(기본적으로 접혀 있음)*

| 이름 | 타입 | 설명 |
| --- | --- | --- |
| `image_width` / `image_height` | `int` | 이미지 치수(픽셀)입니다. |
| `part_count` | `int` | 파일의 파트 개수입니다. |
| `channel_count` | `int` | 읽은 파트의 채널 개수입니다. |
| `first_frame` / `last_frame` | `int` | 가장 낮은 프레임 번호와 가장 높은 프레임 번호입니다. 단일 파일은 `0`입니다. |
| `frame_count` | `int` | 프레임 개수입니다. 단일 파일은 `1`입니다. |

## 팁 및 주의사항

- **`part_name`, `layer`, `frame`은 스캔 후에 나타납니다.** 노드가 파일을 읽어 선택할 파트, 레이어, 프레임이 둘 이상 있는지 알게 될 때까지 숨겨져 있습니다.
- **`frame`은 목록 위치가 아니라 디스크의 번호입니다.** `render.1001.exr`–`render.1100.exr`의 경우 프레임 `1001`이 첫 프레임입니다. 루프의 범위는 시퀀스의 첫 프레임과 마지막 프레임으로 설정하세요 (`first_frame` 및 `last_frame` 출력에 표시됩니다).
- **범위를 벗어난 프레임은 실패가 아니라 클램핑됩니다.** 시퀀스 밖의 `frame`은 가장 가까운 첫 프레임 또는 마지막 프레임을 렌더링하며, 결과 상세 정보에 클램핑이 표시됩니다. 범위 안에서 누락된 프레임은 여전히 실패합니다.
- **`openexr.header_only` 설정은 적용되지 않습니다.** Read EXR은 항상 선택한 파트의 픽셀을 디코딩합니다. 픽셀을 로드하지 않고 헤더를 검사하려면 [Load EXR](load_exr.md)을 사용하세요.
- **노드당 하나의 파트만 처리합니다.** 멀티파트 파일의 여러 파트를 한 번에 다루려면 [Load EXR](load_exr.md)을 사용하세요.

## 관련 항목

- [Load EXR](load_exr.md) — 전체 헤더 정보와 모든 파트를 한 번에 제공합니다.
- [Load EXR Sequence](load_exr_sequence.md) — `ForEach` 루프용 프레임별 디스크립터를 제공합니다.
- [Display EXR Part](display_exr_part.md) · [Display EXR Channel](display_exr_channel.md) — 디스크립터를 볼 수 있는 이미지로 렌더링합니다.
