# 파라미터 (Parameters) {: #parameters }

파라미터(Parameters)는 노드의 입력, 출력, 속성을 정의합니다. 이 페이지에서는 모든 `Parameter` 속성, 트레이트(Traits) 시스템, 파라미터 헬퍼 클래스, 컨테이너, 그리고 동적 파라미터 구성을 위한 고급 패턴을 다룹니다.

파라미터 타입별 에디터 위젯 매핑, 지원되는 `ui_options` 키, 트레이트에 대한 내용은 [파라미터 UI 레퍼런스](parameter_ui_reference.md)를 참조하세요.

## 파라미터 속성 (Parameter Attributes) {: #parameter-attributes }

`Parameter`의 모든 속성은 다음과 같습니다.

- **name**: str, 고유 식별자이며 공백을 사용할 수 없습니다.
- **tooltip**: UI 도움말 텍스트를 위한 str 또는 list[dict]
- **default_value**: 임의 타입의 기본값
- **type**: str (예: "str", "list[str]", ParameterTypeBuiltin.STR.value)
- **input_types**: 들어오는 연결 타입을 위한 list[str]
- **output_type**: 나가는 연결 타입을 위한 str
- **allowed_modes**: set[ParameterMode] {INPUT, OUTPUT, PROPERTY}
- **ui_options**: UI 커스터마이징을 위한 dict
- **converters**: 값 변환을 위한 list\[Callable\[[Any], Any\]\]
- **validators**: 유효성 검사를 위한 list\[Callable\[[Parameter, Any], None\]\]
- **hide/hide_label/hide_property**: 공통 UI 플래그입니다 (`ui_options`로도 지정할 수 있으며, 충돌 시 `ui_options`가 우선합니다).
- **allow_input/allow_property/allow_output**: 모드를 설정하기 위한 편의 플래그입니다 (`allowed_modes`를 명시적으로 지정하면 무시됩니다).
- **settable**: bool (기본값 True) - 계산/출력 파라미터는 False로 지정합니다.
- **serializable**: bool (기본값 True) - 직렬화할 수 없는 값(드라이버, 파일 핸들 등)에는 False로 지정합니다. 출력에 지정하면 값을 생성한 프로세스에 보관하고, 워커 프로세스 경계를 넘을 때는 키를 전송합니다. 자세한 내용은 [직렬화할 수 없는 값 전달 (Passing Values That Cannot Be Serialized)](passing_unserializable_values.md)을 참조하세요.
- **user_defined**: bool (기본값 False)
- **private**: bool (기본값 False) - 일반 사용자의 편집 대상에서 숨깁니다 (라이브러리/내부용).
- **exclude_from_metadata**: bool (기본값 False) - 저장된 파일 옆이나 내부에 기록되는 메타데이터(사이드카 JSON, PNG에 포함되는 텍스트 청크, 프로비넌스 레코드의 파라미터 미리보기)에서 이 파라미터의 값을 제외합니다. 파라미터 이름은 `parameters_omitted`에 계속 기록되므로 제외 사실을 감사할 수 있습니다. 단, 노드 자체가 직렬화되는 곳(저장된 워크플로우, 복사된 노드, 그리고 노드를 원래 상태로 재구성하는 프로비넌스 레코드의 페이로드)에는 값이 여전히 저장됩니다. 즉, 시크릿을 파일에서 숨기는 수단이 아닙니다. 자격 증명은 시크릿으로 읽고([라이브러리 작성하기](authoring_libraries.md)의 `secrets_to_register` 참조), 어디에도 절대 기록되어서는 안 되는 값에는 `serializable=False`를 설정하세요.
- **parent_container_name**: str|None — 이 파라미터를 `ParameterContainer`(즉 `ParameterList` 또는 `ParameterDictionary`)의 자식으로 지정합니다. 리스트형 소유 관계에 사용합니다.
- **parent_element_name**: str|None — 이 파라미터를 `ParameterGroup`(UI 그룹화 요소) 아래에 중첩합니다. 노드 UI에서 시각적 그룹화에 사용합니다.
- **deprecation**: ParameterDeprecation|None (기본값 None) - 이전 워크플로우가 계속 로드되도록 하기 위해서만 유지되는 파라미터임을 표시하고, 대신 사용할 파라미터의 이름을 지정합니다. [파라미터를 지원 중단(Deprecated)으로 표시하기](#marking-a-parameter-deprecated)를 참조하세요.

## 파라미터 값 (Parameter Values) {: #parameter-values }

파라미터 값은 다음 경우에 직렬화됩니다.

- 워크플로우를 저장할 때
- 노드를 복사할 때
- 워크플로우를 내보낸 이미지에 포함할 때
- 노드가 라이브러리 자체 프로세스에서 실행될 때 ([워커를 이용한 노드 격리 (Node Isolation with Workers)](node_isolation_with_workers.md) 참조)
- 루프 또는 서브플로우 그룹이 **로컬 실행 (Local Execution)** 이외의 **실행 환경 (Execution Environment)** 에서 실행될 때

다음 타입은 그대로 직렬화됩니다.

- `None`, `bool`, `int`, `float`, `str`, 그리고 이들의 리스트와 딕셔너리
- 튜플, 네임드 튜플, 집합, `bytes`, 문자열이 아닌 키를 가진 딕셔너리
- 열거형(enum), `pathlib` 경로, 날짜와 시간, `timedelta`, `UUID`, `Decimal`
- pydantic 모델, 데이터클래스, attrs 클래스
- 아티팩트, 룰셋 등 griptape 객체

그 밖의 클래스를 직렬화하려면 `register_value_codec`으로 데코레이트하고, 위 타입을 반환하는 `to_state()` 메서드와
그 타입으로부터 객체를 다시 만드는 `from_state()` 클래스 메서드를 제공하세요. 하위 클래스도 함께 처리됩니다.

```python
from griptape_nodes.exe_types.core_types import register_value_codec


@register_value_codec
class Palette:
    def __init__(self, colors: list[str]) -> None:
        self.colors = colors

    def to_state(self) -> dict:
        return {"colors": self.colors}

    @classmethod
    def from_state(cls, state: dict) -> "Palette":
        return cls(state["colors"])
```

다른 패키지의 클래스처럼 직접 수정할 수 없는 클래스는 변환 함수를 대신 전달하세요. 변환 함수는 해당 클래스에만
적용되고 하위 클래스에는 적용되지 않으며, 달리 저장할 방법이 없는 클래스에만 사용합니다. 라이브러리를 로드하는
모든 프로세스에서 변환 함수를 사용할 수 있도록 라이브러리의 `before_library_nodes_loaded`에서 등록하세요.

```python
import numpy as np

from griptape_nodes.exe_types.core_types import register_value_codec
from griptape_nodes.node_library.advanced_node_library import AdvancedNodeLibrary


class MyLibrary(AdvancedNodeLibrary):
    def before_library_nodes_loaded(self, library_data, library) -> None:
        register_value_codec(
            np.ndarray,
            to_state=lambda array: {"dtype": str(array.dtype), "shape": list(array.shape), "data": array.tobytes()},
            from_state=lambda state: np.frombuffer(state["data"], state["dtype"]).reshape(state["shape"]),
        )
```

그 밖의 클래스 값은 워크플로우를 저장할 때와 노드를 복사하거나 붙여넣을 때 제외되며, 해당 노드와 파라미터 이름을 알려주는
경고가 로그에 남습니다. 값을 저장할 필요가 전혀 없는 파라미터에는 `serializable=False`를 지정하세요. 그러면 경고 없이 제외됩니다.

## 트레이트 (Traits) {: #traits }

`add_trait()`로 기능을 추가합니다.

- **Options**: `Options(choices=list[str] | list[tuple[str, Any]], show_search: bool = True, search_filter: str = "", allow_custom: bool = False)`
- **Slider**: `Slider(min_val: float, max_val: float, soft_limits: bool = False)` — `soft_limits=True`로 지정하면 범위가
    소프트 리밋이 됩니다. 범위는 슬라이더 트랙의 크기를 결정하지만, 범위 밖에서 직접 입력한 값은 거부되지 않고 허용됩니다.
- **Button**: `Button(label: str = "", variant=..., size=..., button_link=... | on_click=..., get_button_state=...)`
- **ColorPicker**: `ColorPicker(format="hex")`
- **DatePicker**: `DatePicker(include_time: bool = False, min: str | None = None, max: str | None = None)` — 값은
    ISO 8601 로컬 날짜(`2026-10-14`)이며, `include_time=True`이면 날짜와 시간(`2026-10-14T09:30`)입니다.
- **FileSystemPicker**: `FileSystemPicker(...)` (파일/디렉터리 선택 UI)
- **FileFormat**: `FileFormat(kind: FileFormatKind | str)` — 형식 드롭다운의 선택지를 한 종류(`image`, `video`, `audio`, `threed`)의
    파일 형식으로 표시하여, 워크플로우를 실행하는 호스트가 열 수 없는 형식을 숨길 수 있게 합니다.

전체 트레이트 목록, 트레이트가 렌더링하는 위젯, 트레이트가 관리하는 `ui_options` 키는 [파라미터 UI 레퍼런스](parameter_ui_reference.md)를 참조하세요.

**트레이트 상태 저장 (Saving trait state)**: 트레이트는 `to_state()`와 `apply_state()`를 구현하여 상태 저장에 참여합니다. 텍스트, 숫자, 불리언, 그리고 이들로 구성된 리스트나 딕셔너리로 이루어진, 생성자 형태의 상태를 반환하세요. 지원되지 않는 값은 경고와 함께 제외됩니다. 기본 메서드를 사용하는 트레이트에는 저장되는 상태가 없습니다.

**UI 옵션 쓰기 수락 (Accepting UI option writes)**: `state_from_ui_options()`를 구현하면, 노드 코드, 에디터 또는 저장된 파일에서 발생한 `ui_options` 쓰기를 `apply_state()`가 받는 것과 같은 상태로 변환할 수 있습니다. 기본 구현은 쓰기를 무시하며, 변경 가능한 상태가 없는 렌더링 키에 적합합니다. 트레이트가 렌더링하는 내용을 바꿀 수 있었던 쓰기를 트레이트가 수락하지 않으면 로그에 기록됩니다.

## 파라미터 헬퍼 구성 요소 (Parameter helper constructs) (`ParameterString`, `ParameterInt`, ...) {: #parameter-helper-constructs-parameterstring-parameterint }

Griptape Nodes에는 `griptape_nodes.exe_types.param_types.*` 아래에 편의용 `Parameter` 하위 클래스 모음이 포함되어 있습니다.
이 클래스들은 일반적인 파라미터 패턴을 **간단하고, 일관되며, 런타임에 변경 가능**하게 만들기 위해 존재합니다 (많은 클래스가 UI 옵션을 Python 프로퍼티로 노출합니다).

### 빠른 참조 표 (Quick reference table) {: #quick-reference-table }

| Helper            | Enforced `type` / `output_type`               | Default `input_types` behavior                          | Key UI convenience args                                                            | Notes                                                                 |
| ----------------- | --------------------------------------------- | ------------------------------------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `ParameterString` | `"str"` / `"str"`                             | `accept_any=True` → `["any"]` with converter to `str`   | `markdown`, `multiline`, `placeholder_text`, `is_full_width`                       | `type`, `output_type`, `input_types` 생성자 인자는 무시됩니다 |
| `ParameterBool`   | `"bool"` / `"bool"`                           | `accept_any=True` → `["any"]` with converter to `bool`  | `on_label`, `off_label`                                                            | `"true"/"false"`, `"yes"/"no"` 같은 일반적인 문자열을 변환합니다 |
| `ParameterInt`    | `"int"` / `"int"`                             | `accept_any=True` → `["any"]` with converter to `int`   | `step`, `slider`, `min_val`, `max_val`, `validate_min_max`                         | 인자에 따라 제약 트레이트(Clamp/MinMax/Slider)를 추가합니다 |
| `ParameterFloat`  | `"float"` / `"float"`                         | `accept_any=True` → `["any"]` with converter to `float` | `step`, `slider`, `min_val`, `max_val`, `validate_min_max`                         | 인자에 따라 제약 트레이트(Clamp/MinMax/Slider)를 추가합니다 |
| `ParameterDict`   | `"dict"` / `"dict"`                           | `accept_any=True` → `["any"]` with converter to `dict`  | (none)                                                                             | 변환에 `griptape_nodes.utils.dict_utils.to_dict()`를 사용합니다 |
| `ParameterJson`   | `"json"` / `"json"`                           | `accept_any=True` → `["any"]` with converter to JSON    | `button`, `button_label`, `button_icon`                                            | 문자열 → JSON 변환을 안정적으로 처리하기 위해 `json_repair.repair_json()`을 사용합니다 |
| `ParameterRange`  | `"list"` / `"list"`                           | `accept_any=True` → `["any"]` with converter to `list`  | `range_slider` + `min_val/max_val/step`, labels                                    | 범위 슬라이더는 값이 숫자 2개짜리 리스트일 때만 의미가 있습니다 |
| `ParameterImage`  | `"ImageUrlArtifact"` / `"ImageUrlArtifact"`   | `accept_any=True` → `["any"]` (no conversion)           | `clickable_file_browser`, `webcam_capture_image`, `edit_mask`, `pulse_on_run`      | 대부분 UI 편의 기능입니다. 타입 강제 변환이 필요하면 converter를 추가하세요 |
| `ParameterAudio`  | `"AudioUrlArtifact"` / `"AudioUrlArtifact"`   | `accept_any=True` → `["any"]` (no conversion)           | `clickable_file_browser`, `microphone_capture_audio`, `edit_audio`, `pulse_on_run` | 대부분 UI 편의 기능입니다. 타입 강제 변환이 필요하면 converter를 추가하세요 |
| `ParameterVideo`  | `"VideoUrlArtifact"` / `"VideoUrlArtifact"`   | `accept_any=True` → `["any"]` (no conversion)           | `clickable_file_browser`, `webcam_capture_video`, `edit_video`, `pulse_on_run`     | 대부분 UI 편의 기능입니다. 타입 강제 변환이 필요하면 converter를 추가하세요 |
| `Parameter3D`     | `"ThreeDUrlArtifact"` / `"ThreeDUrlArtifact"` | `accept_any=True` → `["any"]` (no conversion)           | `clickable_file_browser`, `expander`, `pulse_on_run`                               | 대부분 UI 편의 기능입니다. 타입 강제 변환이 필요하면 converter를 추가하세요 |
| `ParameterButton` | `"button"` / `"str"`                          | `["str", "any"]`                                        | `label`, `variant`, `size`, `icon`, `state`, `href` / `on_click`                   | **Label은 표시 텍스트이고, `default_value`는 저장되는 값입니다** |

### 헬퍼 공통 동작 (Shared behavior across helpers) {: #shared-behavior-across-helpers }

- 모든 헬퍼는 표준 `Parameter` 생성자 옵션(`allowed_modes` 또는 `allow_input/allow_property/allow_output`, `hide/hide_label/hide_property`, `settable`, `serializable` 등)을 그대로 전달합니다.
- 많은 헬퍼는 `accept_any=True`가 기본값입니다. 이를 활성화하면 헬퍼는 보통 `input_types=["any"]`로 설정하고 converter를 앞에 추가합니다 (예: `ParameterString`은 모든 입력을 `str`로 변환합니다). 엄격한 타입 지정을 원하면 이 옵션을 끄세요.
- 명시적인 편의 파라미터(예: `hide=True`)와 같은 키를 `ui_options`에도 지정하면(예: `ui_options={"hide": False}`), **`ui_options`가 우선**하며 Griptape Nodes가 충돌에 대해 경고합니다.

### 헬퍼별 상세 설명 (Detailed helper notes) {: #detailed-helper-notes }

#### `ParameterString` {: #parameterstring }

- `type="str"`과 `output_type="str"`을 강제합니다.
- `accept_any=True`는 `None` → `""`로 변환하고, 그 외에는 `str(value)`를 사용합니다.
- UI 편의 기능: `markdown`, `multiline`, `placeholder_text`, `is_full_width` (모두 런타임에 설정 가능한 프로퍼티입니다).

#### `ParameterBool` {: #parameterbool }

- `type="bool"`과 `output_type="bool"`을 강제합니다.
- `accept_any=True`는 일반적인 문자열 표현(예: `"true"`, `"yes"`, `"on"`, `"1"`)을 `True`로, (`"false"`, `"no"`, `"off"`, `"0"`)을 `False`로 변환합니다.
- UI 편의 기능: `on_label`, `off_label` (런타임에 설정 가능한 프로퍼티).

#### `ParameterInt` / `ParameterFloat` (`ParameterNumber` 기반) {: #parameterint-parameterfloat-via-parameternumber }

- 숫자 `type` / `output_type`을 강제하며, `accept_any=True`이면 converter를 앞에 추가할 수 있습니다.
- `step`: `ui_options["step"]`에 저장되며 검증됩니다 (값은 현재 step의 배수여야 합니다).
- `slider`, `min_val`, `max_val`, `validate_min_max`: 다음 우선순위에 따라 제약 트레이트 중 하나를 추가합니다.
    - `slider=True`이면 `Slider(min_val, max_val)`
    - `validate_min_max=True`이면 `MinMax(min_val, max_val)`
    - `min_val`과 `max_val`이 제공되면 `Clamp(min_val, max_val)`
- `soft_limits`: `slider=True`와 함께일 때만 유효합니다. 슬라이더의 범위를 소프트 리밋으로 만듭니다. 트랙은 여전히
    `min_val`–`max_val` 범위에 걸쳐 있지만, 범위 밖에서 직접 입력한 값은 예외를 발생시키지 않고 허용됩니다. `soft_limits`
    프로퍼티를 통해 런타임에 읽고 설정할 수도 있습니다.

#### `ParameterJson` {: #parameterjson }

- `type="json"`과 `output_type="json"`을 강제합니다.
- `accept_any=True`는 `json_repair.repair_json()`을 사용해 JSON 문자열을 복구/파싱하려고 시도합니다 (문자열이 아닌 입력은 문자열화도 시도합니다).
- UI 편의 기능: 선택적 에디터 버튼 (`button`, `button_label`, `button_icon`).

#### `ParameterDict` {: #parameterdict }

- `type="dict"`과 `output_type="dict"`를 강제합니다.
- `accept_any=True`는 `to_dict(...)`를 사용해 일반적인 입력을 dict로 변환합니다.

#### `ParameterRange` {: #parameterrange }

- `type="list"`와 `output_type="list"`를 강제합니다.
- `accept_any=True`는 `None` → `[]`, list → list, 그 외 모든 값 → `[value]`로 변환합니다.
- UI 편의 기능: `min_val/max_val/step` 및 레이블 표시 옵션을 가진 `range_slider` (중첩된 `ui_options["range_slider"]` 객체).
- 범위 슬라이더 UI는 값이 정확히 두 개의 숫자 값으로 이루어진 리스트일 때만 적용됩니다.

#### `ParameterImage` (이미지 파라미터에 권장) {: #parameterimage-recommended-for-image-parameters }

**이미지 입력/출력에는 일반 `Parameter` 대신 항상 `ParameterImage`를 사용하세요.** `ParameterImage`는 다음을 제공합니다.

- 자동 `type="ImageUrlArtifact"` 및 `output_type="ImageUrlArtifact"`
- 파일 브라우저, 웹캠 캡처, 마스크 편집을 위한 내장 UI 옵션
- 모든 이미지 처리 노드에서 일관된 동작

또한 파라미터 값의 크기를 작게 유지합니다. `ImageUrlArtifact`는 짧은 URL 문자열만 담지만, 일반 대안인 `ImageArtifact`는 이미지의 전체 바이트 페이로드를 WebSocket 트래픽에 포함시키며, 파라미터를 `serializable=False`로 선언하지 않으면 저장된 워크플로우에도 포함시킵니다. [파라미터 페이로드 크기 (Parameter Payload Size)](error_handling.md#parameter-payload-size)를 참조하세요.

**기본 사용법:**

```python
from griptape_nodes.exe_types.param_types.parameter_image import ParameterImage

# Input image parameter
self.add_parameter(
    ParameterImage(
        name="input_image",
        tooltip="Input image for processing",
        allow_output=False,  # Input only
    )
)

# Output image parameter
self.add_parameter(
    ParameterImage(
        name="output_image",
        tooltip="Generated image result",
        allow_input=False,  # Output only
        allow_property=False,
    )
)
```

**사용 가능한 UI 옵션:**

- `clickable_file_browser`: 이미지 선택을 위한 파일 브라우저 활성화
- `webcam_capture_image`: 웹캠 캡처 활성화
- `edit_mask`: 마스크 편집 오버레이 활성화
- `pulse_on_run`: 이미지가 갱신될 때 시각적 피드백 제공

**동적 표시 패턴 (Dynamic Visibility Pattern):**

특정 모델 타입에서만 나타나야 하는 파라미터에 사용합니다.

```python
def __init__(self, **kwargs) -> None:
    super().__init__(**kwargs)

    # Add image parameter (hidden by default)
    self.add_parameter(
        ParameterImage(
            name="input_image",
            tooltip="Input image for image-to-image generation",
            allow_output=False,
        )
    )

    # Initialize visibility based on default model
    self._initialize_parameter_visibility()


def _initialize_parameter_visibility(self) -> None:
    """Initialize parameter visibility based on default model."""
    model = self.get_parameter_value("model") or "default"
    if model in ["model-with-image-support", "another-model"]:
        self.show_parameter_by_name("input_image")
    else:
        self.hide_parameter_by_name("input_image")


def after_value_set(self, parameter: Parameter, value: Any) -> None:
    """Update visibility when model changes."""
    if parameter.name == "model":
        if value in ["model-with-image-support", "another-model"]:
            self.show_parameter_by_name("input_image")
        else:
            self.hide_parameter_by_name("input_image")
            self.set_parameter_value("input_image", None)  # Clear when hiding

    return super().after_value_set(parameter, value)
```

**일반 `Parameter` 대신 `ParameterImage`를 사용해야 하는 이유:**

| Aspect      | Generic `Parameter`               | `ParameterImage`                            |
| ----------- | --------------------------------- | ------------------------------------------- |
| 타입 안전성 | `type`/`input_types`를 수동으로 설정 | 아티팩트 타입 자동 설정                    |
| UI 기능 | `ui_options`를 수동으로 구성 | 파일 브라우저, 웹캠, 마스크 편집 내장 |
| 일관성 | 구현마다 다름          | 모든 노드에서 표준화됨                   |
| 유지보수 | 보일러플레이트 코드가 많음   | 코드가 적고 더 깔끔함                   |

**레거시 패턴 (사용 지양):**

```python
# ❌ Don't do this - use ParameterImage instead
self.add_parameter(
    Parameter(
        name="input_image",
        input_types=["ImageArtifact", "ImageUrlArtifact", "str"],
        type="ImageArtifact",
        default_value=None,
        tooltip="Input image",
        allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
        ui_options={"display_name": "Input Image"},
    )
)
```

**`ParameterImage`가 더 나은 이유:**

- **작은 파라미터 값:** `ImageArtifact`가 아닌 `ImageUrlArtifact`를 선언합니다. [파라미터 페이로드 크기 (Parameter Payload Size)](error_handling.md#parameter-payload-size)를 참조하세요.
- **표준화된 타입 변환 로직:** ImageArtifact, ImageUrlArtifact, 문자열 입력을 일관되게 처리합니다.
- **내장 UI 기능:** 파일 브라우저, 웹캠 캡처, 마스크 편집
- **적은 보일러플레이트:** 타입과 옵션을 자동으로 구성합니다.
- **견고한 오류 처리:** 다양한 입력 형식(URL, 파일 경로, 데이터 URI)을 문제없이 처리합니다.

**권장 패턴:**

```python
# ✅ Use ParameterImage for cleaner, more maintainable code
self.add_parameter(
    ParameterImage(
        name="input_image",
        tooltip="Input image",
        allow_output=False,
    )
)
```

`ParameterImage`는 노드가 다양한 이미지 입력 타입을 처리하는 방식을 표준화하여 변환 오류를 줄이고 안정성을 높입니다.

#### `ParameterAudio` / `ParameterVideo` / `Parameter3D` {: #parameteraudio-parametervideo-parameter3d }

- 해당하는 `*UrlArtifact` `type` / `output_type`을 강제합니다 (예: `AudioUrlArtifact`, `VideoUrlArtifact`, `ThreeDUrlArtifact`).
- 이 헬퍼들은 주로 UI 옵션(파일 브라우저 / 캡처 / 편집 / 확장기)을 제공합니다. 예를 들어 `str` → 아티팩트 변환이 필요하면 `converters`를 제공하거나 노드의 `before_value_set()` / `process()` 로직에서 처리하세요.
- 이러한 미디어 타입에도 `ParameterImage`와 같은 패턴을 따르세요.
- **오디오 (Audio):** `ParameterAudio`는 `ParameterImage`와 마찬가지로 페이로드 크기 측면에서 중요합니다. 일반 대안인 `AudioArtifact`는 전체 바이트 페이로드를 WebSocket 트래픽에 포함시키며, 파라미터를 `serializable=False`로 선언하지 않으면 저장된 워크플로우에도 포함시킵니다. `AudioUrlArtifact`는 짧은 URL만 담습니다. [파라미터 페이로드 크기 (Parameter Payload Size)](error_handling.md#parameter-payload-size)를 참조하세요.
- **비디오 (Video):** 원시 바이트를 담는 `VideoArtifact` 클래스는 없으므로 그 이름에는 페이로드 크기 위험이 없습니다. 새 노드에서는 `VideoUrlArtifact`를 선언하세요. 실제로 생성되는 타입이기 때문이며, 연결 타입 검사는 타입 이름을 정확히 비교하므로 `"VideoArtifact"`와 `"VideoUrlArtifact"`는 *서로 바꿔 쓸 수 없습니다*. 일부 라이브러리는 두 표기를 모두 수락하도록 `input_types`에 둘 다 나열합니다.
- **3D:** `ThreeDArtifact`도 원시 바이트를 담으므로 (`Parameter3D`가 강제하는) `ThreeDUrlArtifact`를 선호하세요. [파라미터 페이로드 크기 (Parameter Payload Size)](error_handling.md#parameter-payload-size)를 참조하세요.

#### `ParameterButton` {: #parameterbutton }

버튼은 클릭하면 동작을 실행하는 대화형 UI 요소입니다. 예를 들어 파라미터 업데이트, 계산 수행, 상태 간 이동에 사용합니다.

**기본 속성:**

- `type="button"`과 `output_type="str"`을 강제합니다.
- 기본적으로 **속성 전용 (property-only)** UI 요소입니다 (`allow_property=True`, `allow_input=False`, `allow_output=False`).
- `href="..."` (단순 링크) 또는 `on_click=...` (사용자 정의 콜백) 파라미터 중 하나를 받습니다.
- `label`은 버튼에 표시되는 텍스트입니다.
- `icon`은 시각적 아이콘을 추가합니다 (선택 사항).
- `icon_position`은 아이콘 위치("left" 또는 "right", 기본값은 "left")를 제어합니다.

**중요:** `on_click` 핸들러와 `href`는 `Button` 트레이트가 아니라 **`ParameterButton`에 직접** 파라미터로 전달합니다.

**구현 패턴:**

버튼은 `ParameterButtonGroup` 컨테이너로 감싸야 합니다.

```python
from griptape_nodes.exe_types.core_types import ParameterButtonGroup
from griptape_nodes.exe_types.param_types.parameter_button import ParameterButton
from griptape_nodes.traits.button import Button, ButtonDetailsMessagePayload


class MyNode(DataNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)

        # Create button group with context manager
        with ParameterButtonGroup(name="my_button_group") as button_group:
            ParameterButton(
                name="update_button",
                label="Update Date/Time",
                icon="calendar",
                on_click=self._handle_button_click,  # Pass on_click directly
            )
        self.add_node_element(button_group)

        # Add parameter that will be updated by button
        self.add_parameter(
            Parameter(
                name="display_value",
                tooltip="Value updated by button",
                type=ParameterTypeBuiltin.STR.value,
                allowed_modes={ParameterMode.PROPERTY},
                ui_options={
                    "display_name": "Display Value",
                    "readonly": True,  # Prevent manual editing
                },
                default_value="Click button to update",
            )
        )

    def _handle_button_click(
        self,
        button: Button,
        button_payload: ButtonDetailsMessagePayload,
    ) -> None:
        """Button click handler.

        Args:
            button: The Button trait instance
            button_payload: Contains click event details
        """
        # Update parameter value
        new_value = "Updated at " + datetime.now().strftime("%H:%M:%S")
        self.set_parameter_value("display_value", new_value)
```

**그룹 안의 여러 버튼:**

```python
with ParameterButtonGroup(name="navigation_buttons") as nav_buttons:
    ParameterButton(
        name="previous",
        label="Previous",
        icon="arrow-left",
        on_click=self._previous_item,  # Pass on_click directly
    )
    ParameterButton(
        name="next",
        label="Next",
        icon="arrow-right",
        icon_position="right",
        on_click=self._next_item,  # Pass on_click directly
    )
self.add_node_element(nav_buttons)
```

**일반적인 사용 사례:**

1. **표시 값 업데이트**

    ```python
    def _update_datetime(self, button: Button, button_payload: ButtonDetailsMessagePayload) -> None:
        """Update datetime display when button is clicked."""
        current_time = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        self.set_parameter_value("datetime_display", current_time)
    ```

1. **항목 간 이동**

    ```python
    def _next_image(self, button: Button, button_payload: ButtonDetailsMessagePayload) -> None:
        """Increment index and update display."""
        current_index = self.get_parameter_value("image_index")
        self.set_parameter_value("image_index", current_index + 1)
        self._update_display()
    ```

1. **계산 실행**

    ```python
    def _calculate(self, button: Button, button_payload: ButtonDetailsMessagePayload) -> None:
        """Perform calculation and update result parameter."""
        input_value = self.get_parameter_value("input")
        result = self._perform_complex_calculation(input_value)
        self.set_parameter_value("result", result)
    ```

1. **기본값으로 재설정**

    ```python
    def _reset(self, button: Button, button_payload: ButtonDetailsMessagePayload) -> None:
        """Reset parameters to default values."""
        self.set_parameter_value("counter", 0)
        self.set_parameter_value("display", "")
    ```

**링크 버튼 (`on_click`의 대안):**

외부 URL로 단순히 이동하는 경우에 사용합니다.

```python
ParameterButton(
    name="docs_link",
    label="View Documentation",
    icon="external-link",
    href="https://docs.griptape.ai",  # Pass href directly
)
```

**모범 사례:**

- 동작을 명확히 나타내는 설명적인 버튼 레이블을 사용하세요.
- 동작에 맞는 아이콘을 선택하세요 (예: 날짜/시간에는 "calendar", 이동에는 "arrow-left"/"arrow-right").
- 버튼 핸들러는 단일 동작에 집중하여 단순하게 유지하세요.
- 버튼으로만 업데이트되어야 하는 값에는 읽기 전용 파라미터를 사용하세요.
- 버튼 핸들러에서 비용이 큰 작업을 직접 실행하지 마세요 (대신 `process()`가 확인하는 플래그를 사용하는 방법을 고려하세요).
- 관련된 버튼은 하나의 `ParameterButtonGroup`에 함께 묶으세요.

**일반적인 패턴:**

| Pattern        | Button Action                      | Updated Parameter Type      | Use Case                         |
| -------------- | ---------------------------------- | --------------------------- | -------------------------------- |
| 표시 업데이트 | 읽기 전용 텍스트 파라미터를 업데이트 | `PROPERTY` (readonly)       | 현재 시간, 상태, 개수 표시 |
| 탐색     | 인덱스를 증가/감소 | 숨겨진 `PROPERTY` 파라미터 | 이미지 캐러셀, 리스트 탐색    |
| 상태 토글   | 상태 간 전환            | `PROPERTY` 파라미터        | 기능 활성화/비활성화          |
| 동작 트리거 | `process()`가 확인하는 플래그를 설정 | 숨겨진 `PROPERTY` 파라미터 | 데이터 새로 고침, 재계산        |

**전체 예제:**

다음을 보여주는 실제 구현은 `example_control_node.py`와 `image_carousel.py`를 참조하세요.

- 아이콘이 있는 버튼 생성
- 버튼 그룹 사용
- 읽기 전용 파라미터 업데이트
- 핸들러 메서드 시그니처
- 탐색 패턴
- 로케일에 맞는 날짜/시간 형식 지정

## 컨테이너 (Containers) {: #containers }

- **ParameterList**: 여러 자식 `Parameter` 항목을 소유하는 컨테이너 파라미터입니다 (값을 평탄화하려면 `get_parameter_list_value()`를 사용하세요).
- **ParameterDictionary**: 순서가 있는 키/값 쌍을 소유하는 컨테이너 파라미터입니다 (`dict` 타입 값 파라미터 헬퍼인 `ParameterDict`와는 다릅니다).
- **ParameterGroup**: UI 그룹화용

**컨테이너 동작 방식 (중요):**

- 컨테이너 파라미터는 엔진에서 `ParameterContainer` 객체로 표현됩니다. 비어 있어도 **항상 참(truthy)** 입니다 (오래된 캐시 값으로 인한 버그를 피하기 위해 `__bool__()`을 오버라이드합니다).
- `ParameterList`는 여러 UI 편의 옵션(예: `collapsed`, 그리드 표시, 열 개수)을 지원하며, 이 옵션들은 런타임에 `ui_options`로 병합됩니다.
- `ParameterDictionary`는 키/값 쌍 자식의 순서 있는 컬렉션입니다 (순서를 유지하기 위해 내부적으로 리스트로 표현됩니다).

**`parent_container_name`과 `parent_element_name`의 차이 — 매우 중요:**

파라미터에는 서로 다른 목적을 가진 두 개의 부모 포인터 속성이 있습니다.

| Attribute               | Points to                                                     | Purpose                                                                                                                                                                                                     |
| ----------------------- | ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `parent_container_name` | `ParameterContainer` (`ParameterList`, `ParameterDictionary`) | **소유 관계.** 파라미터가 리스트/딕셔너리 컨테이너의 자식입니다. 엔진은 이를 `add_parameter()`, 자식 정리, 값 집계, 직렬화/다시 로드에 사용합니다.                             |
| `parent_element_name`   | `ParameterGroup`                                              | **UI 그룹화.** 파라미터가 노드 UI에서 접을 수 있는 그룹 아래에 시각적으로 중첩됩니다. 엔진은 이를 `add_parameter()` 배치, `_remove_existing_*()` 조회, 직렬화/다시 로드에 사용합니다. |

**두 속성을 혼동하지 마세요.** `parent_element_name`을 써야 할 곳에 `parent_container_name`을 쓰거나 그 반대로 쓰면, 파라미터는 다음과 같이 동작합니다.

1. 의도한 그룹/컨테이너 안이 아니라 노드 루트에 나타납니다.
1. 실행 사이에 정리되지 않습니다 (예: 오래된 출력이 남아 있음).
1. 저장 후 다시 로드할 때 복원되지 않습니다 — 다시 로드 핸들러는 지정한 이름의 `ParameterContainer` 또는 `ParameterGroup`을 찾는데, 타입이 맞지 않으면 저장된 값이 적용되기 전에 파라미터가 아무 알림 없이 버려집니다.

**경험칙:**

- 파라미터를 **`ParameterList`** 또는 **`ParameterDictionary`** 안에 넣나요? → `parent_container_name`을 사용하세요.
- 시각적 구성을 위해 파라미터를 **`ParameterGroup`** 안에 넣나요? → `parent_element_name`을 사용하세요.

```python
# ✅ CORRECT: Nesting under a ParameterGroup for UI grouping
param = ParameterImage(
    name="cell_0_0",
    parent_element_name=self._grid_cells_group.name,  # ParameterGroup
    ...
)

# ❌ WRONG: Using parent_container_name for a ParameterGroup
param = ParameterImage(
    name="cell_0_0",
    parent_container_name=self._grid_cells_group.name,  # BUG: this is a ParameterGroup, not a ParameterContainer
    ...
)
```

## ParameterList 패턴 (ParameterList Pattern) {: #parameterlist-pattern }

같은 타입의 입력을 여러 개 받는 파라미터에 사용합니다.

```python
self.add_parameter(
    ParameterList(
        name="tools",
        input_types=["Tool", "list[Tool]"],
        default_value=[],
        tooltip="Connect individual tools or a list of tools",
        allowed_modes={ParameterMode.INPUT},
    )
)

# Retrieve in process method
tools = self.get_parameter_list_value("tools")  # Always returns a list
for tool in tools:
    # Process each tool
```

**장점:**

- UI에 여러 연결 지점 제공
- 입력의 자동 집계
- 유연한 워크플로우 설계
- Griptape 설계 패턴 준수

**중요한 동작 참고:** `get_parameter_list_value()`는 중첩된 이터러블을 평탄화하고 **거짓(falsey) 항목을 제거합니다**
(예: `0`, `False`, `""`, 빈 dict/list). 거짓 값을 보존해야 한다면 `get_parameter_value()`를 사용하고 평탄화를 직접 처리하세요.

**항목별 변환:** 파일 경로를 아티팩트로 바꾸는 것처럼 항목을 하나씩 변환하려면 `item_converters`를 전달하세요.
`item_converters`는 항목이 자체 행에 설정되든, 연결을 통해 전체 리스트로 도착하든 각 항목에 실행됩니다.
`converters`는 각 행에 실행되며, 연결이 전체 리스트를 전달하면 그 리스트에 실행되지만, 행들로부터 만들어진 값에는 실행되지 않습니다.

```python
from functools import partial

from griptape.artifacts import ImageArtifact, ImageUrlArtifact

from griptape_nodes.utils.artifact_normalization import normalize_artifact_input

ParameterList(
    name="images",
    input_types=["ImageUrlArtifact", "list[ImageUrlArtifact]"],
    tooltip="Images to combine",
    allowed_modes={ParameterMode.INPUT},
    item_converters=[
        partial(normalize_artifact_input, artifact_type=ImageUrlArtifact, accepted_types=(ImageArtifact,))
    ],
)
```

**행과 전체 리스트:** 행은 항목 하나, 항목 타입의 `list[...]`, 또는 타입이 지정되지 않은 `list`를 받습니다. 리스트를
받은 행은 그 항목들을 리스트에 추가하므로, 리스트 값은 행들의 연결(concatenation)이 되며 `max_items`는 그 항목 수를
기준으로 계산합니다. `max_items`를 초과하는 행 값은 거부되며, 수용 가능한 수보다 많은 항목을 전달하는 연결도 마찬가지로 연결이 이루어지기 전에 리스트 이름과 한도를 알려주는 오류와 함께 거부됩니다. 리스트에 `max_items`개의 항목이 차면 항목 추가도 거부됩니다. 아직 값이 없는 항목은 개수에 포함되지 않습니다. 아직 실행되지 않은 소스는 계산할 항목이 없으므로, 한도를 초과하는 플로우는 대신 실행될 때 실패합니다. 리스트가 구체적인 항목 타입을 지정한 경우에는 행이 리스트를 받을 수 있음을 나타내기 위해 `list` 또는 `list[...]`를 함께 선언했더라도 행에 들어온 리스트는 그 항목들을 풀어 추가합니다. 항목들은 `get_parameter_list_value`가 읽는 방식과 동일하게 추가됩니다(리스트 안의 리스트는 모든 깊이에서 풀리고 `None`은 건너뛰므로 `get_parameter_value`와 `get_parameter_list_value`가 동일한 항목들을 반환함). 리스트 자체의 항목이 리스트일 수 있는 경우(`any`, `all` 또는 단독 `list`)에만 행에 들어온 리스트가 하나의 항목이 됩니다.

**연결된 리스트가 한도를 넘어 커지는 경우:** 예를 들어 업스트림 리스트가 커져서 `max_items`로 생성된 리스트에 연결된 항목들의 합계가 `max_items`를 초과하게 되면, 리스트는 이전 항목들을 유지하고 엔진은 리스트의 `over_limit`을 `{"item_count": ..., "max_items": ...}`로 설정합니다. 에디터는 그룹 내부의 리스트를 포함해 이를 기반으로 리스트 아래에 "Too many items" 메시지를 표시합니다. 업스트림 리스트가 줄어들거나, 연결이 삭제되거나, 행이 제거되어 다시 한도 내에 들어오면 `over_limit`은 다시 `None`이 됩니다. 또한 업스트림 노드가 실행될 때, 워크플로우가 열릴 때, 노드가 잠기거나 잠금 해제될 때도 확인됩니다(잠긴 노드는 실행되지 않으므로 한도를 초과하지 않음). 이 상태는 워크플로우와 함께 저장되지 않으며, 리스트의 배지를 건드리지 않고 노드에 요소를 추가하지 않으므로 노드가 배치한 이름과 인덱스는 그대로 유지됩니다.

**전체 리스트 설정:** 아무것도 연결되지 않은 리스트는 항목을 행에 보관하며 자체 값이 없습니다. 읽으면 행들로부터 값을
만들어 냅니다. `SetParameterValueRequest` 또는 `self.set_parameter_value("images", [...])`로 전체 리스트를 설정하면
행들이 항목당 행 하나로 교체됩니다. 다음 세 가지 쓰기는 행을 그대로 둡니다. 노드가 실행되는 동안 수행한 쓰기(노드의 결과로 기록됨),
워크플로우를 로드하는 동안 수행한 쓰기, 그리고 리스트나 그 행의 `before_value_set` 또는 `after_value_set`에서 수행한 쓰기(경고가 로그에 남음)입니다.
항목을 변환하려고 이런 훅에서 리스트를 다시 쓰지 마세요. 대신 `item_converters`를 사용하세요. 리스트 자체에 대한 연결로 값을 받는 리스트는 전달받은 전체 리스트를 그대로 보관합니다.

## 파라미터를 지원 중단(Deprecated)으로 표시하기 (Marking a Parameter Deprecated) {: #marking-a-parameter-deprecated }

파라미터를 교체할 때 기존 파라미터를 바로 삭제할 수 없는 경우가 많습니다. 저장된 워크플로우가 여전히 이름으로 해당 파라미터에 값을 설정하고 연결하기 때문입니다. 기존 파라미터를 유지하면서 대체 파라미터의 이름을 지정하는 `ParameterDeprecation`을 `deprecation`에 설정하세요:

```python
from griptape_nodes.exe_types.core_types import Parameter, ParameterDeprecation, ParameterMode

self.add_parameter(
    Parameter(
        name="image",
        type="ImageArtifact",
        input_types=["ImageArtifact"],
        tooltip="Image to describe. Replaced by 'images'.",
        allowed_modes={ParameterMode.INPUT},
        hide=True,
        deprecation=ParameterDeprecation(replacement="images", deprecation_message="Takes several images now."),
    )
)
```

두 필드 모두 선택 사항입니다. `replacement`는 같은 노드에서 대신 사용할 파라미터의 이름이며, `deprecation_message`는 변경 이유나 읽는 사람에게 필요한 안내를 적습니다.

헬퍼 클래스(`ParameterImage`, `ParameterString`, ...)와 컨테이너(`ParameterList`, ...)도 `deprecation`을 받습니다:

```python
self.add_parameter(
    ParameterImage(
        name="image",
        tooltip="Image to describe. Replaced by 'images'.",
        hide=True,
        deprecation=ParameterDeprecation(replacement="images"),
    )
)
```

`replacement`는 노드가 보유한 파라미터의 이름이어야 합니다. 그렇지 않으면 `DescribeNodeTypeRequest`가 경고를 보고하고 노드의 파라미터를 생략하므로, 노드가 처음 설명될 때 오타가 바로 드러납니다.

`DescribeNodeTypeRequest`는 파라미터의 `deprecation` 필드에 이를 보고하므로 MCP 클라이언트와 내장 채팅은 새 워크플로우에서 지원 중단된 파라미터를 제외하고 대체 파라미터를 사용합니다. 이 정보는 노드가 생성될 때마다 노드의 코드에서 가져오며 저장된 워크플로우에는 절대 기록되지 않으므로 나중에 변경하거나 제거해도 안전합니다.

`deprecation`은 파라미터에 레이블만 붙입니다. 에디터에서 숨기려면 `hide=True`를 사용하세요. 기존 값과 연결을 대체 파라미터로 옮기려면 `before_value_set`과 같은 라이프사이클 훅을 사용하세요. 이전 워크플로우를 여는 아티스트에게 알리려면 [지원 중단된 모델 마이그레이션 및 사용자 알림](execution_and_lifecycle.md#deprecated-model-migration-and-user-notification)에 설명된 대로 `ParameterMessage`를 표시하세요. 노드 전체를 지원 중단하려면 대신 라이브러리 JSON의 노드 `metadata`에 `deprecation`을 설정하세요.

## 일반적인 파라미터 패턴 (Common Parameter Patterns) {: #common-parameter-patterns }

### 플레이스홀더가 있는 검색 입력 (Search Input with Placeholder) {: #search-input-with-placeholder }

```python
Parameter(
    name="search_query",
    input_types=["str"],
    type="str",
    tooltip="Search term to find models",
    allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
    ui_options={"placeholder_text": "e.g., llama, bert, stable-diffusion"},
)
```

### 전체 너비 리스트 출력 (Full-Width List Output) {: #full-width-list-output }

```python
Parameter(
    name="results",
    output_type="list[dict]",
    type="list[dict]",
    tooltip="Search results with full information",
    allowed_modes={ParameterMode.OUTPUT},
    ui_options={"is_full_width": True},
)
```

### 여러 줄 텍스트 입력 (Multiline Text Input) {: #multiline-text-input }

```python
Parameter(
    name="prompt",
    input_types=["str"],
    type="str",
    tooltip="Description of desired output",
    allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
    ui_options={"multiline": True, "placeholder_text": "Describe what you want..."},
)
```

### 브라우저가 있는 파일 경로 (File Path with Browser) {: #file-path-with-browser }

사용자가 디스크에서 파일이나 디렉터리를 선택하게 하려면 `str` 파라미터에 `FileSystemPicker` 트레이트를 추가하세요. 파라미터의 값은 선택한 경로입니다.

```python
from griptape_nodes.traits.file_system_picker import FileSystemPicker

Parameter(
    name="config_path",
    type="str",
    tooltip="Path to the configuration file",
    allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
    traits={
        FileSystemPicker(
            allow_files=True,
            allow_directories=False,
            file_extensions=[".json", ".yaml"],
        )
    },
)
```

`FileSystemPicker`는 기본적으로 디렉터리만 선택하므로, 파일 선택기를 원하면 `allow_files=True`를 전달하세요. 또한 `multiple`, `workspace_only`, 크기 제한, 포함/제외 패턴도 지원합니다. [파라미터 UI 레퍼런스](parameter_ui_reference.md#traits)를 참조하세요.

미디어 파라미터는 방식이 다릅니다. `ParameterImage`, `ParameterAudio`, `ParameterVideo`, `Parameter3D`는 각각 미디어 뷰어에서 클릭하여 찾아보는 자체 업로드 기능(`clickable_file_browser`, 기본적으로 켜져 있음)을 제공하며, 선택한 파일은 업로드되어 경로 문자열이 아니라 `*UrlArtifact`로 노드에 전달됩니다. 미디어에는 `str` 경로 대신 이러한 헬퍼를 사용하세요. 위의 [`ParameterImage`](#parameterimage-recommended-for-image-parameters)를 참조하세요.

## 고급 파라미터 패턴 (Advanced Parameter Patterns) {: #advanced-parameter-patterns }

### 동적 파라미터 표시 (Dynamic Parameter Visibility) {: #dynamic-parameter-visibility }

`after_value_set()` 콜백을 사용하면 컨텍스트에 맞게 반응하는 UI를 만들 수 있습니다.

```python
def after_value_set(self, parameter: Parameter, value: Any) -> None:
    """Update parameter visibility based on model selection."""
    if parameter.name == "model":
        if value == "text-to-image":
            self.hide_parameter_by_name("input_image")
            self.show_parameter_by_name("prompt")
        elif value == "image-to-image":
            self.show_parameter_by_name("input_image")
            self.show_parameter_by_name("prompt")

    return super().after_value_set(parameter, value)
```

### 동적 옵션 업데이트 (Dynamic Options Updates) {: #dynamic-options-updates }

런타임에 파라미터 선택지를 업데이트합니다. 선택지는 트레이트 상태로 저장됩니다.

```python
from griptape_nodes.traits.options import Options


def _update_option_choices(self, param_name: str, choices: list, default_value: str):
    """Update Options trait choices dynamically."""
    param = self.get_parameter_by_name(param_name)
    if not param:
        return

    # Traits are stored as child elements on the Parameter
    # (most commonly, you'll be updating an Options trait)
    for trait in param.find_elements_by_type(Options):
        trait.choices = choices
        break
    self.set_parameter_value(param_name, default_value)
```

### ParameterTransitionComponent를 이용한 동적 파라미터 스키마 (Dynamic Parameter Schemas with ParameterTransitionComponent) {: #dynamic-parameter-schemas-with-parametertransitioncomponent }

일부 노드는 드롭다운(모델 선택기, 모드 선택기, 작업 선택기)을 제공하며, 각 선택지는 서로 다른 입력 및 출력 파라미터 집합을 의미합니다. 단순한 접근 방식(모든 파라미터를 지우고 처음부터 다시 만들기)은 사용자가 설정한 모든 연결을 파괴합니다. `ParameterTransitionComponent`는 현재 파라미터 구성과 새 선택지에 필요한 구성의 차이를 계산한 다음, 이름마다 다음 네 가지 중 하나로 처리하여 이 문제를 해결합니다.

- **유지 (Preserve)** — 이름이 양쪽에 존재하고 시그니처가 동일합니다. 아무것도 건드리지 않습니다.
- **교체 (Replace)** — 이름은 양쪽에 존재하지만 시그니처(타입, 모드 또는 둘 다)가 바뀌었습니다. 컴포넌트는 기존의 들어오는/나가는 연결을 캡처하고, 이전 파라미터를 제거하고, 새 시그니처로 새 파라미터를 추가한 다음, 캡처한 각 연결을 `CreateConnectionRequest`를 통해 다시 디스패치합니다. 플랫폼의 연결 핸들러가 타입 호환성을 검증하므로, 새 시그니처에서도 유효한 연결은 복원되고 더 이상 유효하지 않은 연결은 버려집니다. 연결 재생성은 새 연결과 같은 경로를 거치므로, 값은 들어오는 엣지를 통해 평소처럼 다시 흐릅니다.
- **제거 (Remove)** — 원하는 스키마에 더 이상 그 이름이 없습니다. `RemoveParameterFromNodeRequest`로 제거되며, 모든 연결이 정리됩니다.
- **추가 (Add)** — 새 이름입니다. 호출자가 제공한 팩토리를 통해 추가됩니다.

항상 교체한다는 점의 결과로, 교체된 파라미터에 저장되어 있던 *속성* 값은 사라집니다 (새 Parameter는 빈 상태로 시작합니다). 연결과 그 연결로 다시 흐르는 값은 유지됩니다. 이름과 시그니처가 같은 특정 경우에 이런 동작을 원하지 않는 노드는 시그니처를 동일하게 선언하면 파라미터가 유지 그룹에 남습니다.

#### 예시 — 다중 모델 이미지 생성 (가상) (Walkthrough — Multi-model image generation (hypothetical)) {: #walkthrough-multi-model-image-generation-hypothetical }

> **이 예제에 대한 참고.** 아래에서 사용하는 `MultiModelImageGenerator` 노드는 **가상**입니다. 현재 Griptape에는 존재하지 않으며, 이 예시는 실제로 제공되는 어떤 노드의 동작을 설명하는 것이 아닙니다. 작성자가 `ParameterTransitionComponent` *위에* 만들 법한 노드이고, 아티스트 독자에게 "구성 간 전환" 이야기를 구체적으로 보여주기 때문에 통합된 가상 노드를 사용합니다.
>
> 이 예시는 타입 좁히기(type narrowing)의 동작 원리를 보여줄 뿐, 파라미터 타입에 대한 권장 사항이 아닙니다. 아래에서 `reference_image`를 `ImageArtifact`로 지정한 것은 SDXL과 SD3 사이의 시그니처 변화를 따라가기 쉽게 하려는 목적일 뿐입니다. 실제 노드는 `ImageUrlArtifact`를 선언해야 합니다. [파라미터 페이로드 크기 (Parameter Payload Size)](error_handling.md#parameter-payload-size)를 참조하세요.

**가상 노드.** `MultiModelImageGenerator`에는 **FLUX**, **SDXL**, **Stable Diffusion 3**를 제공하는 **Model** 드롭다운이 있으며, 구성되지 않은 초기 상태를 위한 "— none —" 옵션도 있습니다. 모든 모델이 일부 파라미터를 공유하고, 각 모델은 고유한 추가 파라미터를 가집니다. 모델별 파라미터 구성은 다음과 같습니다.

| Parameter         | FLUX  | SDXL          | SD3               |
| ----------------- | ----- | ------------- | ----------------- |
| `prompt`          | str   | str           | str               |
| `width`           | int   | int           | int               |
| `height`          | int   | int           | int               |
| `seed`            | int   | int           | int               |
| `guidance`        | float | —             | —                 |
| `steps`           | —     | int           | —                 |
| `cfg_scale`       | —     | float         | —                 |
| `reference_image` | —     | **str (URL)** | **ImageArtifact** |
| `negative_prompt` | —     | —             | str               |

`reference_image`가 SDXL과 SD3 모두에 있지만 타입이 다르다는 점에 주목하세요. SDXL의 드라이버는 URL 문자열을 받고, SD3의 드라이버는 Griptape 고유의 `ImageArtifact`를 받습니다. 실제 이미지-투-이미지 API도 정확히 이렇게 갈립니다. 어떤 API는 URL을, 어떤 API는 업로드된 바이트를, 어떤 API는 네이티브 아티팩트 객체를 원합니다.

**사용자 세션.** 아티스트가 워크플로우를 엽니다. `MultiModelImageGenerator` 노드는 선택된 모델 없이 시작하며, Model 드롭다운 자체를 제외하면 파라미터 구성이 비어 있습니다.

**1단계 — 첫 선택 (FLUX).** 아티스트가 **FLUX**를 선택합니다. FLUX의 모든 파라미터(`prompt`, `width`, `height`, `seed`, `guidance`)가 나타납니다. 아티스트는 `TextPrompt` 노드를 `prompt`에 연결하고, `ResolutionPicker` 노드를 `width`와 `height`에 연결하고, `seed`에 `42`를 입력하고, `guidance`는 기본값으로 둡니다. 그리고 렌더링합니다.

*내부 동작:* 컴포넌트는 "현재" 집합이 비어 있고 FLUX의 "원하는" 집합이 가득 차 있음을 확인합니다. 모든 FLUX 파라미터가 `to_add`에 들어갑니다. `to_remove`나 `to_preserve`에는 아무것도 없습니다.

**2단계 — 모델 비교 (FLUX → SDXL).** 아티스트는 같은 프롬프트를 SDXL이 어떻게 처리하는지 보고 싶습니다. 드롭다운을 **SDXL**로 전환합니다.

- `prompt`, `width`, `height` → `to_preserve`. `TextPrompt` 및 `ResolutionPicker`와의 연결은 그대로입니다.
- `seed` → `to_preserve`. 이름이 같고 둘 다 `int`입니다. 값 `42`가 유지됩니다.
- `guidance` → `to_remove`. SDXL에는 없습니다.
- `steps`, `cfg_scale`, `reference_image` → `to_add`. SDXL 전용 파라미터가 나타나 아티스트가 조정할 수 있게 됩니다.

아티스트는 `steps`를 조정하고, `ImageURL` 노드를 `reference_image`에 연결한 다음 렌더링합니다. 1단계에서 설정한 모든 연결이 그대로 살아 있습니다. 아무것도 다시 설정할 필요가 없었습니다.

**3단계 — 시그니처 변경 (SDXL → SD3).** SD3가 궁금해진 아티스트가 드롭다운을 다시 전환합니다.

- `prompt`, `width`, `height`, `seed` → `to_preserve`. 시그니처가 같으므로 아무것도 건드리지 않습니다.
- `reference_image` → `to_replace`. 두 모델 모두 `reference_image`라는 이름을 쓰지만, SDXL은 URL 문자열을, SD3는 `ImageArtifact`를 받습니다. 컴포넌트는 `ImageURL`에서 오는 기존 연결을 캡처하고, 이전 파라미터를 제거하고, `ImageArtifact` 타입의 새 파라미터를 추가한 다음, 캡처한 연결을 `CreateConnectionRequest`를 통해 다시 디스패치합니다. 연결 핸들러는 소스가 `str`을 제공하지만 새 파라미터는 `ImageArtifact`만 받는다는 것을 확인하고 연결을 거부합니다. 결과적으로 `reference_image`는 새 시그니처로 존재하고 연결은 없으며, 아티스트가 아티팩트 소스(예: `LoadImage` 노드)를 연결할 준비가 된 상태가 됩니다.
- `steps`, `cfg_scale` → `to_remove`. SD3는 사용하지 않습니다.
- `negative_prompt` → `to_add`. SD3의 고유 파라미터가 비어 있는 입력 준비 상태로 나타납니다.

타입 좁히기는 아티스트가 기대하는 대로 정확히 동작합니다. `reference_image`가 이전에 `[ImageArtifact, str]`을 받았고 `ImageArtifact`를 제공하는 연결이 있었는데 새 스키마가 이를 `[ImageArtifact]`로 좁혔다면, 교체 경로는 연결을 캡처하고, 파라미터를 다시 만들고, 연결을 다시 디스패치합니다. 플랫폼의 연결 핸들러는 `ImageArtifact`가 여전히 유효함을 확인하고 엣지가 자동으로 복원됩니다. 더 이상 타입 호환이 되지 않는 연결만 버려집니다.

**4단계 — 노드 비우기 (SD3 → 선택 없음).** 아티스트가 이 노드가 맞지 않는다고 판단하고 드롭다운에서 "— none —"을 선택합니다. 노드가 관리하던 모든 것이 `to_remove`로 들어갑니다. `prompt`, `width`, `height`, `seed`, `reference_image`, `negative_prompt`가 모두 사라집니다. 파라미터 구성은 Model 드롭다운만 남은 상태로 돌아갑니다. 아티스트는 처음부터 다시 시작하거나 다른 방식을 선택할 수 있습니다.

#### 노드 작성자가 작성하는 코드 (What the node author writes) {: #what-the-node-author-writes }

```python
from griptape_nodes.exe_types.param_components.parameter_transition_component import (
    ParameterTransitionComponent,
    TransitionParameter,
)

# In MultiModelImageGenerator.__init__:
self._model_params = ParameterTransitionComponent(
    self,
    manages_parameter=lambda p: p.name in self._MODEL_PARAM_NAMES,
)

# In the model-dropdown change handler:
desired = self._build_transition_parameters_for_model(selected_model)  # author's domain logic
self._model_params.transition_to(desired)
```

`_build_transition_parameters_for_model`은 작성자가 구현하는 부분입니다. 컴포넌트는 목록이 어떻게 계산되는지(데이터클래스, 설정 파일, 레지스트리, 직접 작성 등)에 관심이 없으며, 결과로 나온 `list[TransitionParameter]`만 신경 씁니다. `manages_parameter`가 컴포넌트가 보는 노드 파라미터의 범위를 어떻게 한정할지도 작성자가 결정합니다 (여기서는 알려진 모델 파라미터 이름 집합이며, Model 드롭다운 자체와 노드가 소유한 다른 주변 파라미터는 제외합니다).

#### API 레퍼런스 (API reference) {: #api-reference }

**생성자:**

```python
ParameterTransitionComponent(
    node: BaseNode,
    *,
    manages_parameter: Callable[[Parameter], bool],
)
```

- `node` — 파라미터 구성을 소유하는 노드 인스턴스입니다.
- `manages_parameter` — 이 컴포넌트가 관리하는 노드 파라미터를 식별하는 조건 함수입니다. 조건 밖의 모든 것은 건드리지 않습니다.

**`TransitionParameter` 필드:**

- `name: str` — 파라미터 이름이며, 한 번의 `transition_to` 호출 안에서 고유해야 합니다.
- `allowed_modes: frozenset[ParameterMode]` — 파라미터가 지원하는 모드(`INPUT`, `PROPERTY`, `OUTPUT`)입니다. 유지되려면 기존 Parameter의 `allowed_modes`와 일치해야 합니다.
- `input_types: frozenset[str]` — 파라미터가 입력으로 받는 타입 집합이며, 생성 후 `Parameter.input_types`가 반환할 값과 일치해야 합니다. 이 프로퍼티는 기반 요청에 입력 타입이 선언되지 않은 경우 폴백을 적용하므로, *실질적인* 시그니처를 반영하도록 값을 채우세요 (예: `output_type="X"`로 만든 출력 전용 파라미터에는 `Parameter.input_types`가 `[output_type]`으로 폴백하므로 `frozenset({"X"})`를 사용합니다).
- `output_type: str` — 파라미터가 내보내는 타입이며, 생성 후 `Parameter.output_type`이 반환할 값과 일치해야 합니다. `input_types=[X, Y, Z]`로 만든 입력 전용 파라미터에는 프로퍼티가 첫 번째 입력 타입으로 폴백하므로 `X`를 사용합니다.
- `add_request_factory: Callable[[], AddParameterToNodeRequest]` — 실제로 추가가 필요한 파라미터에 대해서만 컴포넌트가 호출하는, 인자 없는 콜러블입니다. 보통 작성자의 빌더 메서드를 감싼 `functools.partial`입니다.

**`TransitionPlan` 필드:**

- `to_preserve: frozenset[str]` — 완전히 그대로 두는 파라미터입니다 (이름과 시그니처가 모두 일치). 아무것도 디스패치되지 않았으므로 연결과 저장된 값은 영향을 받지 않습니다.
- `to_replace: frozenset[str]` — 이름은 같지만 시그니처가 달랐던 파라미터입니다. 컴포넌트는 기존 연결을 캡처하고, 이전 Parameter를 제거하고, 새 Parameter를 추가한 다음, 각 연결을 `CreateConnectionRequest`를 통해 다시 디스패치했습니다 (플랫폼이 타입 호환성을 검증하고, 더 이상 유효하지 않은 연결은 거부합니다). 교체된 파라미터에 저장된 속성 값은 사라지며, 연결 값은 정상적으로 다시 흐릅니다.
- `to_remove: frozenset[str]` — `RemoveParameterFromNodeRequest`로 제거된 파라미터입니다.
- `to_add: frozenset[str]` — `AddParameterToNodeRequest`로 추가된 파라미터입니다.

**시그니처 일치 검사.** 이름이 같은 두 파라미터는 `allowed_modes`, `input_types`, `output_type` *세 가지 모두*가 정확히 일치할 때 일치하는 것으로 간주합니다. 컴포넌트는 이 값들을 기존 Parameter의 공개 프로퍼티(연결 타입 검사에 다른 곳에서도 쓰는 것과 같은 접근자)에서 읽습니다. 입력 타입 목록이 넓어졌거나, 모드가 빠졌거나, 출력 타입이 바뀌는 등 어떤 차이든 파라미터를 교체 그룹에 넣습니다. 이는 방향성 있는 타입 호환성이 아니라 실질 스키마에 대한 동일성 비교입니다. 우연히 할당 호환이 되더라도 선언이 다른 두 파라미터는 서로 다른 스키마 의도를 나타냅니다.

#### 언제 사용하나요 (When to reach for this) {: #when-to-reach-for-this }

- 단일 노드의 파라미터 구성이 **개별적인 사용자 선택**(모델 선택기, 모드 선택기, 작업 선택기)에 따라 달라지는 경우
- 사용자가 일반적인 워크플로우 작성 중에 선택지를 오가며 전환할 것으로 예상되고, 전환할 때마다 연결을 잃으면 안 되는 경우

#### 언제 사용하지 말아야 하나요 (When NOT to reach for this) {: #when-not-to-reach-for-this }

- 값에 따라 파라미터를 **숨기거나 표시**하려는 경우 — `hide_parameter_by_name` / `show_parameter_by_name`을 사용하는 [동적 파라미터 표시](#dynamic-parameter-visibility) 패턴을 사용하세요.
- **드롭다운의 옵션만 업데이트**하면 되는 경우 — [동적 옵션 업데이트](#dynamic-options-updates) 패턴을 사용하세요.
- 파라미터 집합이 고정되어 있고 값만 바뀌는 경우

#### ParameterGroup과 함께 사용하기 (Working with ParameterGroups) {: #working-with-parametergroups }

컴포넌트는 개별 파라미터를 이름으로 관리합니다. 동적 구성에서 그룹을 사용한다면, 새로 추가되는 파라미터가 올바른 그룹에 배치되도록 `add_request_factory`에서 `parent_element_name`을 전달하세요. 그룹 생성과 정리는 호출자가 처리합니다.

### 고급 ParameterList 사용법 (Advanced ParameterList Usage) {: #advanced-parameterlist-usage }

최대한의 유연성을 위해 개별 타입과 리스트 타입을 모두 포함하세요. 여기의 `ImageArtifact` 항목은 이전 워크플로우의 연결을 받아들이기 위한 용도일 뿐이며, 새 리스트 파라미터는 `ImageUrlArtifact`를 기준으로 선언하세요 ([파라미터 페이로드 크기 (Parameter Payload Size)](error_handling.md#parameter-payload-size) 참조).

```python
self.add_parameter(
    ParameterList(
        name="images",
        input_types=[
            "ImageUrlArtifact",
            "ImageArtifact",  # legacy input compatibility only
            "str",
            "list",
            "list[ImageUrlArtifact]",
            "list[ImageArtifact]",  # legacy input compatibility only
        ],
        default_value=[],
        tooltip="Input images (up to 10 images total)",
        allowed_modes={ParameterMode.INPUT},
        ui_options={"expander": True, "display_name": "Input Images"},
    )
)
```

### 다른 리스트에 의해 구동되는 리스트 (Lists Driven by Another List) {: #lists-driven-by-another-list }

같은 노드에 있는 다른 리스트의 각 행마다 동일한 순서로 하나의 행을 유지하게 하려면 `driven_by`를 전달하세요. 드라이버(driver) 리스트를 먼저 선언해야 합니다. 노드가 선언하지 않은 드라이버를 지정하는 리스트는 오류를 발생시킵니다.

```python
self.add_parameter(ParameterList(name="cases", type="str", tooltip="Cases", allowed_modes={ParameterMode.INPUT}))
self.add_parameter(
    ParameterList(
        name="optional_inputs",
        type="any",
        tooltip="Data to pass on for each case",
        allowed_modes={ParameterMode.INPUT},
        driven_by="cases",
        label_from_driver_value=True,
    )
)
```

드라이버의 행이 변경되면 엔진이 피구동(driven) 행을 추가, 제거 및 재정렬하므로 두 리스트의 행 구성이 어긋나지 않습니다. 피구동 행의 이름은 드라이버 행에서 파생되므로 드라이버가 재정렬되어도 자신의 값과 연결을 유지합니다. 드라이버 행을 제거하면 해당 피구동 행과 거기에 연결된 모든 연결도 제거됩니다. 피구동 리스트의 행을 직접 추가, 제거 또는 재정렬하려는 요청은 거부됩니다. 여러 리스트가 동일한 드라이버를 지정할 수 있으며, 피구동 리스트가 다른 리스트를 구동할 수도 있습니다.

피구동 행의 이름은 `<driven list>_for_<driver row name>` 형식이 됩니다. 이미 워크플로우에 자체 행 이름으로 저장되어 있는 리스트가 기본 이름 형식으로 전환되면 드라이버가 처음 변경될 때 기존 행과 그 값 및 연결을 잃게 됩니다. 이를 유지하려면 드라이버 행을 받아 피구동 행이 이미 가지고 있는 이름을 반환하는 함수인 `driven_row_name`을 전달하세요. 이 이름은 노드 내에서 고유해야 하며 동일한 드라이버 행에 대해 매번 같아야 합니다.

기본적으로 피구동 행은 일반 리스트 행처럼 번호가 매겨집니다. `label_from_driver_value=True`를 설정하면 대신 드라이버 행의 값을 표시하며, 그 값이 비어 있는 동안에는 번호를 유지합니다.

드라이버 옆의 피구동 리스트를 읽으려면 행 단위로 순회하며 이름으로 각 피구동 행(`<driven list>_for_<driver row name>`)을 조회하세요. 리스트 자체의 값은 빈 행을 건너뛰므로 짝이 어긋날 수 있습니다.

### UI에서 파라미터 순서 제어 (Controlling Parameter Order in the UI) {: #controlling-parameter-order-in-the-ui }

파라미터는 `add_parameter()`로 추가한 순서대로 UI에 나타납니다. 이는 사용자 경험에 중요하므로, 관련된 파라미터는 논리적으로 묶어야 합니다.

**문제**: `BaseImageProcessor` 같은 기반 클래스는 `__init__`에서 파라미터(예: `input_image`)를 자동으로 추가하므로 원하는 순서와 다를 수 있습니다.

**해결 방법**: `BaseImageProcessor` 대신 `SuccessFailureNode`를 직접 확장하여 파라미터 순서를 완전히 제어하세요.

```python
from griptape_nodes.exe_types.node_types import SuccessFailureNode
from griptape_nodes.exe_types.param_types.parameter_image import ParameterImage


class ColorMatch(SuccessFailureNode):
    """Transfer colors from a reference image to a target image."""

    def __init__(self, name: str, metadata: dict[Any, Any] | None = None) -> None:
        super().__init__(name, metadata)

        # Reference image FIRST - the source of the color palette
        self.add_parameter(
            ParameterImage(
                name="reference_image",
                tooltip="Reference image - the source of the color palette to transfer",
                ui_options={"clickable_file_browser": True, "expander": True},
            )
        )

        # Target image SECOND - the image to modify
        self.add_parameter(
            ParameterImage(
                name="target_image",
                tooltip="Target image - the image to apply the color transfer to",
                ui_options={"clickable_file_browser": True, "expander": True},
            )
        )

        # Additional parameters in desired order...
```

**이 패턴을 사용해야 하는 경우**:

- 의미상 순서가 중요한 두 이미지 노드 (참조 → 대상)
- 기반 클래스가 제공하지 않는 특정 파라미터 그룹화가 필요한 노드
- 기반 클래스의 파라미터 순서가 UX 목표와 충돌하는 경우

**트레이드오프**: 특화된 기반 클래스의 헬퍼 메서드를 잃지만, 노드 UI 구조를 완전히 제어할 수 있습니다.

### 두 이미지 처리 노드 패턴 (Two-Image Processing Node Pattern) {: #two-image-processing-node-pattern }

두 이미지를 함께 처리하는 노드(블렌딩, 색상 매칭, 합성)에는 다음 패턴을 사용하세요.

```python
from typing import Any, ClassVar
from PIL import Image

from griptape.artifacts import ImageUrlArtifact
from griptape_nodes.exe_types.core_types import Parameter
from griptape_nodes.exe_types.node_types import SuccessFailureNode
from griptape_nodes.exe_types.param_types.parameter_image import ParameterImage
from griptape_nodes_library.utils.image_utils import (
    dict_to_image_url_artifact,
    load_pil_from_url,
    save_pil_image_with_named_filename,
)
from griptape_nodes_library.utils.file_utils import generate_filename


class TwoImageProcessor(SuccessFailureNode):
    """Base pattern for nodes processing two images."""

    CATEGORY: ClassVar[str] = "image"

    def __init__(self, name: str, metadata: dict[Any, Any] | None = None) -> None:
        super().__init__(name, metadata)

        # First image input
        self.add_parameter(
            ParameterImage(
                name="image_a",
                tooltip="First input image",
                ui_options={"clickable_file_browser": True, "expander": True},
            )
        )

        # Second image input
        self.add_parameter(
            ParameterImage(
                name="image_b",
                tooltip="Second input image",
                ui_options={"clickable_file_browser": True, "expander": True},
            )
        )

        # Output image
        self.add_parameter(
            ParameterImage(
                name="output_image",
                tooltip="Processed result",
                allowed_modes={ParameterMode.OUTPUT},
            )
        )

    def _get_image_artifact(self, param_name: str) -> ImageUrlArtifact | None:
        """Convert parameter value to ImageUrlArtifact."""
        value = self.get_parameter_value(param_name)
        if value is None:
            return None
        if isinstance(value, dict):
            return dict_to_image_url_artifact(value)
        return value

    def _process_images(self) -> None:
        """Process both images and set output."""
        image_a_artifact = self._get_image_artifact("image_a")
        image_b_artifact = self._get_image_artifact("image_b")

        if not image_a_artifact or not image_b_artifact:
            return

        # Load as PIL images
        pil_a = load_pil_from_url(image_a_artifact.value)
        pil_b = load_pil_from_url(image_b_artifact.value)

        # Process images (override in subclass)
        result_pil = self._do_processing(pil_a, pil_b)

        # Save result
        filename = generate_filename(self.name, suffix="processed")
        output_artifact = save_pil_image_with_named_filename(result_pil, filename)
        self.parameter_output_values["output_image"] = output_artifact

    def _do_processing(self, image_a: Image.Image, image_b: Image.Image) -> Image.Image:
        """Override this method with actual processing logic."""
        raise NotImplementedError

    def after_value_set(self, parameter: Parameter, value: Any) -> None:
        """Trigger live preview when both images are available."""
        if parameter.name in ("image_a", "image_b"):
            image_a = self.get_parameter_value("image_a")
            image_b = self.get_parameter_value("image_b")
            if image_a and image_b:
                self._process_images()

        return super().after_value_set(parameter, value)

    def process(self) -> None:
        """Main processing entry point."""
        self._process_images()
```

**사용된 주요 유틸리티**:

- `dict_to_image_url_artifact()`: dict 표현을 아티팩트로 변환합니다.
- `load_pil_from_url()`: URL(localhost 포함)에서 PIL Image를 로드합니다.
- `save_pil_image_with_named_filename()`: PIL Image를 저장하고 아티팩트를 반환합니다.
- `generate_filename()`: 노드 이름을 포함한 일관된 파일명을 생성합니다.
