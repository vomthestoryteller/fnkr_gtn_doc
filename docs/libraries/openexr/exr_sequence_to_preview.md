# EXR Sequence to Preview

**EXR 프레임 시퀀스를 노출 및 디스플레이 변환 또는 OCIO 색상 관리를 적용하여 MP4 또는 MOV 미리보기 비디오로 인코딩합니다.**

카테고리: `EXR`

## 개요 (TL;DR)

- `Sequence`(**Scan Sequence**에서 전달)를 받아 모든 프레임을 8비트로 변환한 뒤 ffmpeg로 인코딩합니다.
- [Display EXR Part](display_exr_part.md)와 동일한 색상 모드를 사용합니다: `basic` 디스플레이 변환 또는 연결된 `OCIOColorParamsArtifact`를 통한 `ocio`.
- `basic` 모드에서는 디스플레이 변환에 맞도록 비디오의 색상 전달 특성(color transfer characteristics)을 태그합니다. `ocio` 출력은 태그하지 않습니다. 비디오는 ICC 프로파일을 담을 수 없으므로 `embed_color_profile` 스위치는 없습니다.
- 프레임 변환은 설정 가능한 개수의 워커에서 병렬로 실행됩니다.

## 일반적인 워크플로우 위치

```text
Scan Sequence → [EXR Sequence to Preview] → (video output)
```

## 노드 미리보기

<!-- TODO: add ../assets/exr-sequence-to-preview.png screenshot -->

## 입력 (Inputs) {: #inputs }

| 이름 | 타입 | 필수 여부 | 설명 |
| --- | --- | --- | --- |
| `sequence` | `Sequence` | 예 | **Scan Sequence**에서 전달받은 EXR 프레임 시퀀스입니다. |
| `color_params` | `OCIOColorParamsArtifact` | 아니요 | [OCIO Color Parameters](../opencolorio/ocio_color_parameters.md)에서 전달받습니다. `color_mode`가 `ocio`일 때 필수입니다. |

## 파라미터 (Parameters) {: #parameters }

| 이름 | 타입 | 기본값 | 설명 |
| --- | --- | --- | --- |
| `frame_rate` | `float` | `24.0` | 출력 프레임 레이트(fps)입니다. |
| `part_index` | `int` | `0` | 모든 프레임에서 읽을, 0부터 시작하는 EXR 파트 인덱스입니다. |
| `exposure` | `float` | `0.0` | 디스플레이 변환 또는 OCIO 변환 전에 적용되는 EV 스톱 단위의 노출입니다. 범위 −10 ~ +10. |
| `color_mode` | `basic \| ocio` | OpenColorIO 라이브러리가 설치된 경우 `ocio`, 그렇지 않으면 `basic` | `basic`은 로컬 디스플레이 변환을 사용하고, `ocio`는 연결된 `OCIOColorParamsArtifact`를 사용합니다. |
| `tone_mapping` | `sRGB \| rec709 \| rec1886 \| raw` | `sRGB` | `color_mode`가 `basic`일 때의 디스플레이 변환입니다. [OpenColorIO 연동](index.md#opencolorio-integration)을 참조하세요. `ocio` 모드에서는 숨겨집니다. |
| `format` | `mp4 \| mov` | `mp4` | 출력 컨테이너입니다. |
| `processing_speed` | `fast \| balanced \| quality` | `balanced` | 인코딩 속도와 품질 간의 균형입니다. |
| `output_file` | `str` | `preview.mp4` | 저장할 파일 이름이며, 프로젝트의 출력 위치를 기준으로 해석됩니다. 저장된 위치는 `video`에 담겨 전달됩니다. |

### 고급 (Advanced) *(기본적으로 접혀 있음)*

| 이름 | 타입 | 기본값 | 설명 |
| --- | --- | --- | --- |
| `threads` | `int` | `4` | 동시에 실행되는 프레임 변환 워커의 수입니다 (1–16). |

## 출력 (Outputs) {: #outputs }

| 이름 | 타입 | 설명 |
| --- | --- | --- |
| `video` | `VideoUrlArtifact` | 인코딩된 미리보기 비디오입니다. |
| `frame_count` | `int` | 시퀀스의 전체 프레임 개수입니다. |
| `frames_processed` | `int` | 지금까지 완료된 프레임 수이며 변환에 실패한 프레임도 포함합니다. 실행 중에 업데이트됩니다. |

## 팁 및 주의사항

- **모든 프레임의 변환이 실패하면** 노드는 ffmpeg 오류가 아니라 프레임별 오류를 보고합니다.
- **`mov`를 선택할 때는 `output_file`의 이름을 바꾸세요.** 파일 이름 기본값은 `preview.mp4`이며 `format`에 맞춰 자동으로 바뀌지 않습니다.
- **`rec1886`은 BT.709로 태그됩니다.** 감마 2.4에 해당하는 비디오 태그가 없으므로 플레이어는 이를 BT.709로 처리합니다.
- **`fast`는 품질을 희생해 속도를 높입니다.** 빠른 확인에는 `fast`를, 공유할 미리보기에는 `quality`를 사용하세요.

## 관련 항목

- [Load EXR Sequence](load_exr_sequence.md) — 사용자 정의 프레임별 작업을 위한 프레임별 디스크립터를 제공합니다.
- [Read EXR](read_exr.md) — 시퀀스의 한 프레임을 검사합니다.
