# 파라미터 UI 레퍼런스 (Parameter UI Reference) {: #parameter-ui-reference }

이 페이지는 Python에서 `Parameter`에 선언한 내용과 편집기가 이를 렌더링하는 방식을 대응시켜 보여 줍니다. 파라미터의 UI는 세 가지로 결정됩니다.

1. **파라미터의 `type`**이 위젯을 선택합니다. `str`은 텍스트 필드, `bool`은 토글, `ImageUrlArtifact`는 이미지 뷰어를 사용하는 식입니다.
1. **`ui_options`**가 그 위젯을 조정합니다. 위젯 숨기기, 전체 너비로 늘리기, 텍스트 필드를 여러 줄로 만들기, 웹캠 캡처 버튼 추가하기 등이 있습니다.
1. **트레이트(Traits)**는 UI와 동작을 함께 묶습니다. `Slider`는 슬라이더를 렌더링하고 범위도 검증하며, `Options`는 드롭다운을 렌더링하고 값을 선택지로 제한합니다. 내부적으로 트레이트는 자신의 키를 `ui_options`에 기록하므로, 트레이트는 그 키를 올바르게 설정하는 공식적인 방법입니다.

원하는 기능에 해당하는 [파라미터 헬퍼 클래스](parameters.md#parameter-helper-constructs-parameterstring-parameterint)(`ParameterString`, `ParameterImage`, ...)와 트레이트가 있으면 그것을 우선 사용하세요. 원시 `ui_options` 키는 이 페이지에 나열된 표현 조정에만 사용하세요.

!!! warning "문서화되지 않은 키는 내부용입니다"

    편집기는 이 페이지에 나열된 것보다 더 많은 `ui_options` 키를 읽습니다. 여기에 나열되지 않았거나 트레이트가 내보내지 않는 키는 편집기 내부용이며 예고 없이 변경되거나 사라질 수 있습니다.

## 위젯이 선택되는 방식 (How the widget is chosen) {: #how-the-widget-is-chosen }

편집기는 각 파라미터에 대해 다음 순서로 위젯을 선택합니다.

1. `ui_options`에 `widget`과 `library`가 있으면([`Widget` 트레이트](#traits)가 설정), 편집기는 해당 라이브러리에서 그 커스텀 위젯을 로드합니다.
1. 그렇지 않으면 파라미터의 `type`이 아래 표에서 기본 제공 위젯을 선택합니다. `list[...]` 타입(요소 타입은 무엇이든)은 리스트 위젯을 선택합니다.
1. 매핑이 없는 타입은 인라인 위젯이 전혀 없습니다. 파라미터는 레이블과 연결 핸들을 계속 표시하지만, 그 자리에서 편집할 것은 없습니다.

## 타입별 위젯 매핑 (Type-to-widget mapping) {: #type-to-widget-mapping }

| `type`                                                                                                                                                                                         | 위젯                                                                                                                         |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `str`                                                                                                                                                                                          | 한 줄 텍스트 필드(여러 줄, Markdown, 선택기 변형은 아래의 `ui_options`와 트레이트로 사용)                                    |
| `int`, `float`                                                                                                                                                                                 | 숫자 입력(슬라이더는 `Slider` 트레이트, 단계 크기는 `step`)                                                                  |
| `bool`                                                                                                                                                                                         | 토글 스위치                                                                                                                  |
| `json`, `JsonArtifact`                                                                                                                                                                         | JSON 뷰어/편집기                                                                                                             |
| `python`, `yaml`                                                                                                                                                                               | 구문 강조 코드 편집기                                                                                                        |
| `html`, `xml`                                                                                                                                                                                  | HTML/XML 모드의 코드 편집기                                                                                                  |
| `dict`                                                                                                                                                                                         | 키-값 편집기. 이미지/비디오 비교 슬라이더도 담당합니다([dict 옵션](#dict) 참조)                                              |
| `list`, `list[...]`                                                                                                                                                                            | 요소마다 항목 위젯 하나를 렌더링하는 리스트 편집기                                                                           |
| `button`                                                                                                                                                                                       | 클릭 가능한 버튼(`Button` 트레이트로 구성)                                                                                   |
| `Status`                                                                                                                                                                                       | 상태/메시지 블록                                                                                                             |
| `UrlArtifact`                                                                                                                                                                                  | URL 표시                                                                                                                     |
| `ImageUrlArtifact` / `ImageArtifact`, `VideoUrlArtifact` / `VideoArtifact`, `AudioUrlArtifact` / `AudioArtifact`, `ThreeDUrlArtifact` / `ThreeDArtifact`, `SplatUrlArtifact` / `SplatArtifact` | 미디어 뷰어와 편집기 — 각각의 기능은 [미디어 뷰어 및 편집기](../../guides/editor/media_editors.md)를 참조하세요             |
| 그 외 모든 타입                                                                                                                                                                                | 인라인 위젯 없음. 레이블과 연결 핸들만 표시                                                                                  |

`GLTFArtifact` / `GLTFUrlArtifact`는 하위 호환성을 위해 여전히 (3D 뷰어로) 렌더링됩니다. 새 노드에서는 `ThreeD` 타입을 사용하세요.

## 공통 `ui_options` (모든 타입) (Common `ui_options` (any type)) {: #common-ui_options-any-type }

| 키                          | 효과                                                                                                  |
| --------------------------- | ----------------------------------------------------------------------------------------------------- |
| `hide`                      | 파라미터 전체(레이블, 위젯, 핸들)를 숨깁니다.                                                         |
| `hide_label`                | 이름 레이블을 숨기고 위젯은 유지합니다.                                                               |
| `hide_property`             | 인라인 위젯을 숨기고 레이블과 연결 핸들은 유지합니다.                                                 |
| `display_name`              | 파라미터 이름과 다르게 표시해야 할 때 UI에 표시되는 레이블 텍스트입니다.                              |
| `is_full_width`             | 위젯을 노드의 전체 너비로 늘립니다.                                                                   |
| `parameter_render_location` | 같은 수준의 다른 파라미터에 대해 이 파라미터가 렌더링되는 위치: `"top"`, `"in-order"`(기본값), `"bottom"`. |

## 타입별 `ui_options` (Per-type `ui_options`) {: #per-type-ui_options }

### `str` {: #str }

| 키                 | 효과                                                                     |
| ------------------ | ------------------------------------------------------------------------ |
| `multiline`        | 한 줄 필드 대신 여러 줄 텍스트 영역을 사용합니다.                        |
| `markdown`         | 텍스트를 Markdown으로 렌더링/편집합니다.                                 |
| `placeholder_text` | 필드가 비어 있는 동안 표시되는 플레이스홀더입니다(코드 편집기에서도 동작). |

### `int` / `float` {: #int-float }

| 키             | 효과                                                                                                     |
| -------------- | -------------------------------------------------------------------------------------------------------- |
| `step`         | 입력의 스테퍼가 사용하는 증가량입니다. 엔진도 이 값에 대해 값을 검증합니다.                              |
| `progress_bar` | 값을 편집 가능한 입력 대신 진행률 표시줄로 렌더링합니다(0–100처럼 노드가 보고하는 값에 사용).            |

범위가 있는 슬라이더에는 `ui_options["slider"]`를 직접 작성하는 대신 `Slider` 트레이트를 사용하세요. 이 트레이트는 범위도 검증합니다.
범위가 슬라이더 트랙의 크기만 정해야 하고 사용자가 그 범위를 넘는 값도 직접 입력할 수 있어야 한다면 `soft_limits=True`를 전달하세요.

### 이미지 타입 (Image types) {: #image-types }

| 키                       | 효과                                                                                 |
| ------------------------ | ------------------------------------------------------------------------------------ |
| `clickable_file_browser` | 비어 있는 파라미터를 클릭하면 파일 선택기가 열리며, 드롭하거나 선택한 파일이 업로드됩니다. |
| `expander`               | 뷰어를 확장/축소할 수 있게 합니다.                                                   |
| `crop` / `crop_image`    | 자르기 편집기를 여는 자르기 버튼을 표시합니다.                                       |
| `edit_mask`              | Paint Mask 편집기를 여는 마스크 버튼을 표시합니다.                                   |
| `edit_excalidraw`        | Image Bash를 여는 편집 버튼을 표시합니다.                                            |
| `webcam_capture_image`   | 썸네일을 실시간 웹캠 미리보기와 캡처 버튼으로 바꿉니다.                              |
| `aspect_ratio`           | 표시 영역을 특정 가로세로 비율(예: `"16:9"`)로 고정합니다.                           |
| `object_fit`             | 이미지가 프레임을 채우는 방식입니다(`"contain"` / `"cover"` 같은 CSS object-fit 값). |
| `hide_details`           | 썸네일 아래의 이름/크기/파일 용량 줄을 숨깁니다.                                     |
| `pulse_on_run`           | 노드가 실행되는 동안 뷰어를 깜박이게(pulse) 합니다(오디오에서도 동작).               |

### 오디오 타입 (Audio types) {: #audio-types }

| 키                         | 효과                                                    |
| -------------------------- | ------------------------------------------------------- |
| `clickable_file_browser`   | 클릭하여 찾아보기로 업로드하며, 이미지와 같습니다.      |
| `microphone_capture_audio` | 마이크로 녹음하는 녹음 버튼을 표시합니다.               |
| `pulse_on_run`             | 노드가 실행되는 동안 플레이어를 깜박이게(pulse) 합니다. |

### `dict` {: #dict }

| 키              | 효과                                                                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `compare`       | 딕셔너리(`{"input_image_1": ..., "input_image_2": ...}`)를 이미지 비교 슬라이더로 렌더링합니다. 형태를 검증하려면 `CompareImagesTrait`와 함께 사용하세요. |
| `video_compare` | 딕셔너리를 나란히 비교하는 비디오 비교 플레이어로 렌더링합니다.                                                                                        |

### `json` {: #json }

| 키      | 효과                                               |
| ------- | -------------------------------------------------- |
| `modal` | JSON 편집기를 인라인 대신 모달에서 엽니다.         |

### `list` {: #list }

| 키          | 효과                                            |
| ----------- | ----------------------------------------------- |
| `collapsed` | 리스트를 접힌 상태로 시작합니다.                |
| `columns`   | 항목을 이 개수의 열로 이루어진 그리드로 배치합니다. |

`ParameterList`가 공통 리스트 옵션을 대신 설정해 줍니다 — [ParameterList 패턴](parameters.md#parameterlist-pattern)을 참조하세요.

## 트레이트 (Traits) {: #traits }

트레이트는 `griptape_nodes.traits`에 있으며, 파라미터에서 `add_trait()` 또는 `traits={...}`로 연결합니다. 각 행은 트레이트가 렌더링하는 내용과 트레이트가 관리하는 `ui_options` 키를 나열합니다. 해당 키를 직접 설정하지 말고 트레이트를 설정하세요. 트레이트의 키에 대해서는 트레이트가 저장된 값보다 우선합니다. 노드 코드, 편집기, 저장된 파일 등 모든 `ui_options` 쓰기는 [`state_from_ui_options`](parameters.md#traits)를 거칩니다.

| 트레이트             | 일반적인 타입             | 기능                                                                                                                                                                                                    | 기록하는 `ui_options`                                             |
| -------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `Options`            | `str`, 모든 타입          | 고정된 선택지로 제한되는 드롭다운이며 검색을 선택적으로 지원합니다. `allow_custom=True`로 하면 대신 자동 완성(typeahead) 입력이 됩니다.                                                                  | `simple_dropdown`, `show_search`, `search_filter`, `allow_custom` |
| `MultiOptions`       | `list`                    | 다중 선택 드롭다운.                                                                                                                                                                                     | `multi_options`                                                   |
| `Slider`             | `int`, `float`            | `min_val`과 `max_val` 사이의 슬라이더. `soft_limits=True`가 아니면 범위를 벗어난 값은 검증에 실패합니다.                                                                                                | `slider`                                                          |
| `Clamp`              | `int`, `float`, 시퀀스    | 값을 할당할 때 범위 안으로 고정합니다. 자체 UI는 없습니다.                                                                                                                                              | —                                                                 |
| `Button`             | `button`                  | 버튼의 레이블, 변형(variant), 크기, 클릭 동작을 구성합니다.                                                                                                                                             | `button_label`, `variant`, `size`, `state`, `full_width`          |
| `ColorPicker`        | `str`                     | 색상 선택기를 여는 색상 견본. 형식(`"hex"` 등)을 검증합니다.                                                                                                                                            | `color_picker`                                                    |
| `DatePicker`         | `str`                     | ISO 날짜용 달력 선택기(`include_time=True`로 시간 추가). 형식과 `min`/`max`를 검증합니다.                                                                                                               | `date_picker`                                                     |
| `FileSystemPicker`   | `str`                     | 필터링 옵션이 있는 파일/디렉터리 선택기를 여는 찾아보기 버튼.                                                                                                                                           | `fileSystemPicker`                                                |
| `NumbersSelector`    | `dict`                    | 최소/최대/단계 숫자 범위 선택기.                                                                                                                                                                        | `numbers_selector`                                                |
| `FileFormat`         | `str`                     | 값을 어떤 종류(`image`, `video`, `audio`, `threed`)의 파일 형식으로 표시합니다. 편집기는 이 키를 Start Flow 파라미터에 복사하고 워크플로우 형태가 이를 호스트에 보고합니다. `Options`와 함께 사용하세요. | `file_format`                                                     |
| `CompareImagesTrait` | `dict`                    | 비교 슬라이더가 사용하는 두 이미지 딕셔너리의 형태를 검증합니다(`ui_options["compare"]`와 함께 사용).                                                                                                    | —                                                                 |
| `Widget`             | 모든 타입                 | 기본 제공 위젯을 라이브러리가 제공하는 커스텀 위젯으로 대체합니다.                                                                                                                                      | `widget`, `library`                                               |

생성자 시그니처와 예제는 [파라미터 레퍼런스의 트레이트 섹션](parameters.md#traits)을 참조하세요.

### 선택지가 힌트일 뿐인 경우 (When the choices are only hints) {: #when-the-choices-are-only-hints }

기본적으로 `Options`는 `choices`를 유효한 값의 전체 집합으로 취급합니다. 파라미터는 드롭다운으로 렌더링되고, 목록 밖의 값은 첫 번째 선택지로 되돌려지며, 직접 할당하면 검증에 실패합니다.

목록이 전체 집합이 아니라 편의를 위한 것이라면 `allow_custom=True`를 전달하세요. 파라미터는 사용자가 입력하는 동안 일치하는 선택지를 제안하는 텍스트 필드로 렌더링되며, 사용자가 입력한 값을 그대로 저장합니다.

```python
Parameter(
    name="model",
    type="str",
    tooltip="Pick a suggested model or type your own id",
    traits={Options(choices=SUGGESTED_MODELS, allow_custom=True)},
    default_value=SUGGESTED_MODELS[0],
)
```

이 플래그는 변환기(converter)와 검증기(validator)를 제거하므로, 노드가 이미 가지고 있는 값이 무효가 될 위험 없이 런타임에 `choices`를 교체할 수 있습니다.

목록이 알 수 없는 값이 여전히 유효한 경우에 사용하세요. 예를 들어 노드가 출시된 뒤 공급자가 추가한 모델 id나 사용자 자신의 파인튜닝 모델이 해당합니다. 인식되지 않는 값이 런타임에 실패한다면 기본 동작을 유지하세요. 잘못된 입력을 미리 거부하는 드롭다운이 플로우 도중에 오류가 나는 노드보다 낫기 때문입니다.
