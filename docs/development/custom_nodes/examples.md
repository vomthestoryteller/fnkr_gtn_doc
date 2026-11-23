# 패턴 및 예제 (Patterns and Examples) {: #patterns-and-examples }

API 통합 방식, 프로덕션 노드의 UI/UX 패턴, 유연한 아티팩트 처리 방법 같은 고급 패턴과 참고 자료 모음입니다. 임포트, 유틸리티, 타입에 대한 빠른 참조표도 포함되어 있습니다.

## 고급 주제 (Advanced Topics) {: #advanced-topics }

### REST API와 SDK 통합 비교 (REST API vs SDK Integration) {: #rest-api-vs-sdk-integration }

**문제**: Python SDK는 새로운 기능을 지원하는 속도가 REST API보다 느린 경우가 많습니다. REST API 문서에 있는 파라미터가 SDK 라이브러리에는 노출되지 않을 수 있습니다.

**REST API를 직접 사용해야 하는 경우**:

- SDK에 문서화된 API 기능이 없는 경우 (예: Gemini의 `image_config`)
- 새로운 API 파라미터에 즉시 접근해야 하는 경우
- SDK에 버그나 제약이 있는 경우
- 더 가벼운 의존성을 원하는 경우

**REST API 구현 패턴**:

```python
import base64
import requests
from google.oauth2 import service_account
from google.auth.transport.requests import Request

# Authentication
credentials = service_account.Credentials.from_service_account_file(
    service_account_file, scopes=["https://www.googleapis.com/auth/cloud-platform"]
)


def _get_access_token(self, credentials) -> str:
    """Get access token from credentials."""
    if not credentials.valid:
        credentials.refresh(Request())
    return credentials.token


# Build JSON payload matching REST API spec
payload = {
    "contents": {
        "role": "USER",
        "parts": [
            {"text": prompt},
            {"inline_data": {"mime_type": "image/jpeg", "data": base64.b64encode(image_bytes).decode("utf-8")}},
        ],
    },
    "generation_config": {
        "temperature": 1.0,
        "topP": 0.95,
        "candidateCount": 1,
        "response_modalities": ["TEXT", "IMAGE"],
        "image_config": {  # Feature not in SDK!
            "aspect_ratio": "16:9"
        },
    },
}

# Make authenticated request
access_token = self._get_access_token(credentials)
headers = {"Authorization": f"Bearer {access_token}", "Content-Type": "application/json"}

api_endpoint = f"https://{location}-aiplatform.googleapis.com/v1/projects/{project_id}/locations/{location}/publishers/google/models/{model}:generateContent"

response = requests.post(api_endpoint, headers=headers, json=payload, timeout=120)
response.raise_for_status()
response_data = response.json()

# Parse JSON response (handle both camelCase and snake_case)
candidates = response_data.get("candidates", [])
for cand in candidates:
    parts_list = cand.get("content", {}).get("parts", [])
    for part in parts_list:
        if "inlineData" in part or "inline_data" in part:
            inline_data = part.get("inlineData") or part.get("inline_data", {})
            mime = inline_data.get("mimeType") or inline_data.get("mime_type")
            data_b64 = inline_data.get("data", "")
            data_bytes = base64.b64decode(data_b64)
```

**주요 고려 사항**:

1. **의존성**: 전체 SDK(`google-cloud-aiplatform`, `google-genai`) 대신 `google-auth`를 사용하세요
1. **지역별 사용 가능 여부**: 일부 모델은 `global`이 아니라 특정 리전(예: `us-central1`)에서만 동작합니다
1. **모델 이름**: 프리뷰 모델과 안정 모델 사이에서 `-preview` 접미사가 다른지 확인하세요
1. **인증 범위(Scope)**: Vertex AI에는 `https://www.googleapis.com/auth/cloud-platform`을 사용하세요
1. **응답 형식**: camelCase(API)와 snake_case(일부 SDK) 필드 이름을 모두 처리하세요
1. **Base64 인코딩**: REST API는 바이너리 데이터를 base64로 인코딩된 문자열로 받습니다
1. **오류 처리**: 자세한 오류 메시지를 얻으려면 JSON 오류 응답을 파싱하세요

**장단점**:

- ✅ 모든 API 기능에 즉시 접근 가능
- ✅ 더 가벼운 의존성
- ✅ 요청을 완전히 제어 가능
- ❌ 구현 작업이 더 많음
- ❌ 인증과 토큰을 직접 처리해야 함
- ❌ API 변경 사항을 직접 추적해야 함

### 복합 타입 관리 시스템 (Complex Type Management Systems) {: #complex-type-management-systems }

여러 파라미터 사이에서 정교한 타입 협상이 필요한 노드에 사용합니다.

```python
class IfElse(BaseNode):
    def __init__(self, name: str, metadata: dict[Any, Any] | None = None) -> None:
        super().__init__(name, metadata)

        # Sophisticated connection tracking for type management
        self._possibility_space: list[str] = []  # Types acceptable to output target
        self._locked_type: str | None = None  # Specific type locked by input
        self._connected_inputs: set[str] = set()  # Track input connections
        self._output_connected: bool = False  # Track output connections

    def _update_parameter_types(self) -> None:
        """Update all parameter types based on current state."""
        if self._locked_type:
            # Locked to specific type - everything uses that type
            self.output_if_true.input_types = [self._locked_type]
            self.output_if_false.input_types = [self._locked_type]
            self.output.output_type = self._locked_type
        elif self._possibility_space:
            # Flexible within possibility space
            self.output_if_true.input_types = self._possibility_space.copy()
            self.output_if_false.input_types = self._possibility_space.copy()
            self.output.output_type = ParameterTypeBuiltin.ALL.value
        else:
            # Default state - accept any type
            self.output_if_true.input_types = ["any"]
            self.output_if_false.input_types = ["any"]
            self.output.output_type = ParameterTypeBuiltin.ALL.value
```

**모범 사례**: 여러 입력과 출력 사이에서 데이터를 라우팅하는 노드에는 정교한 타입 관리를 사용하세요.

### 에이전트 노드 (Agentic Nodes) {: #agentic-nodes }

에이전트를 관리하려면 ControlNode를 상속하세요.

```python
from griptape.structures import Agent
from griptape_nodes.exe_types.node_types import ControlNode


class MyAgentNode(ControlNode):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.add_parameter(Parameter(name="agent_in", input_types=["Agent"], type="Agent"))
        self.add_parameter(Parameter(name="agent_out", output_type="Agent"))

    def process(self) -> None:
        agent_state = self.get_parameter_value("agent_in")
        agent = Agent.from_dict(agent_state) if agent_state else Agent()
        # Process with agent
        self.parameter_output_values["agent_out"] = agent.to_dict()
```

### 노드 패밀리를 위한 추상 기본 클래스 (Abstract Base Classes for Node Families) {: #abstract-base-classes-for-node-families }

관련된 노드들이 공통 기능을 공유하도록 추상 기본 클래스를 만드세요.

```python
from abc import abstractmethod
from typing import Any

from griptape_nodes.exe_types.base_iterative_nodes import BaseIterativeStartNode


class BaseCustomIterativeStartNode(BaseIterativeStartNode):
    """Base class for a family of custom iterative start nodes."""

    @abstractmethod
    def _get_compatible_end_classes(self) -> set[type]:
        """Return the set of End node classes that this Start node can connect to."""

    @abstractmethod
    def _get_parameter_group_name(self) -> str:
        """Return the name for the parameter group containing iteration data."""

    @abstractmethod
    def _get_exec_out_display_name(self) -> str:
        """Return the display name for the exec_out parameter."""

    @abstractmethod
    def _get_exec_out_tooltip(self) -> str:
        """Return the tooltip for the exec_out parameter."""

    @abstractmethod
    def _get_iteration_items(self) -> list[Any]:
        """Get the list of items to iterate over."""

    @abstractmethod
    def is_loop_finished(self) -> bool:
        """Return True if the loop has completed all iterations."""
```

**모범 사례**: 추상 기본 클래스를 사용하면 노드 패밀리 전반에서 공통 로직을 공유하면서 특정 메서드의 구현을 강제할 수 있습니다.

### 캐싱 (Caching) {: #caching }

공유 리소스에는 ClassVar를 사용하세요.

```python
from typing import ClassVar, Any


class CachedModelNode(DataNode):
    _cache: ClassVar[dict[str, Any]] = {}

    def get_model(self, model_id: str) -> Any:
        if model_id not in self._cache:
            self._cache[model_id] = load_model(model_id)
        return self._cache[model_id]
```

### 허브 통합 (예: HuggingFace) (Hub Integration) {: #hub-integration-eg-huggingface }

```python
# Gated model detection
is_gated = getattr(model, "gated", False)
model_dict["gated"] = is_gated

# Status updates for gated models
if getattr(model_info, "gated", False):
    self.publish_update_to_parameter("status", "🔒 GATED MODEL - May require approval")
```

### 외부 링크와 상태 업데이트를 위한 ParameterMessage (ParameterMessage for External Links and Status Updates) {: #parametermessage-for-external-links-and-status-updates }

```python
from griptape_nodes.exe_types.core_types import ParameterMessage

# External link example
ParameterMessage(
    name="model_card_link",
    title="Model Card",
    variant="info",
    value="View model documentation",
    button_link=f"https://huggingface.co/{model_id}",
    button_text="View on HuggingFace",
)


# Dynamic status message example
class MyIterativeNode(BaseIterativeStartNode):
    def __init__(self, name: str, metadata: dict[Any, Any] | None = None) -> None:
        super().__init__(name, metadata)

        # Status message parameter for real-time updates
        self.status_message = ParameterMessage(
            name="status_message",
            variant="info",
            value="",
        )
        self.add_node_element(self.status_message)

    def _update_status_message(self, status_type: str = "normal") -> None:
        """Update status message based on current state."""
        if self._total_iterations == 0:
            status = "Completed 0 (of 0)"
        elif status_type == "break":
            status = f"Stopped at {self._current_iteration_count} (of {self._total_iterations}) - Break"
        elif self.is_loop_finished():
            status = f"Completed {self._total_iterations} (of {self._total_iterations})"
        else:
            status = f"Processing {self._current_iteration_count} (of {self._total_iterations})"

        self.status_message.value = status
```

**모범 사례**: 정적인 외부 링크, 동적인 상태 업데이트, 지원 중단(deprecation) 안내에는 ParameterMessage를 사용하세요. 지원 중단 안내 패턴(숨겨진 메시지 + `before_value_set` 자동 마이그레이션)의 전체 설명은 [지원 중단된 모델 마이그레이션과 사용자 알림](execution_and_lifecycle.md#deprecated-model-migration-and-user-notification)을 참고하세요.

## 최신 UI/UX 패턴 (Modern UI/UX Patterns) {: #modern-uiux-patterns }

### UI 옵션 (UI Options) {: #ui-options }

지원되는 `ui_options` 키, 각 파라미터 타입이 렌더링하는 위젯, 이를 관리하는 트레이트(trait)는 [파라미터 UI 레퍼런스](parameter_ui_reference.md)에 공식적으로 정리되어 있습니다. 그곳에 나열되지 않은 키는 에디터 내부용이며 예고 없이 변경될 수 있습니다.

#### 숨김 파라미터 모범 사례 (Hidden Parameters Best Practice) {: #hidden-parameters-best-practice }

고급/전문가용 설정처럼 UI에서 파라미터를 숨기려면 `"hide": True`를 사용하세요.

```python
num_images_param = Parameter(
    name="num_images",
    input_types=["int"],
    type="int",
    default_value=1,
    tooltip="Number of images to generate (1-9)",
    allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
    ui_options={
        "display_name": "Number of Images",
        "hide": True,
    },
)
num_images_param.add_trait(Slider(min_val=1, max_val=9))
self.add_parameter(num_images_param)
```

일부 오래된 노드에는 레거시 `"hidden": True` 키도 있지만, `"hide": True`를 사용하는 것이 좋습니다.

**숨김 파라미터의 일반적인 사용 사례:**

- 고급/전문가용 구성 옵션
- 내부 제어 신호
- 디버그 파라미터
- 선택적 고급 기능
- 프로그램에서만 설정해야 하는 파라미터

### 성공/실패 노드 패턴 (Success/Failure Node Pattern) {: #successfailure-node-pattern }

성공하거나 실패할 수 있는 노드는 SuccessFailureNode를 상속하세요.

```python
from griptape_nodes.exe_types.node_types import SuccessFailureNode


class LoadImage(SuccessFailureNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)

        # Add status parameters using the helper method
        self._create_status_parameters(
            result_details_tooltip="Details about the image loading operation result",
            result_details_placeholder="Details on the load attempt will be presented here.",
        )

    def process(self) -> None:
        # Reset execution state at start
        self._clear_execution_status()

        # Clear output values to prevent stale data on errors
        self.parameter_output_values["image"] = None

        try:
            # Processing logic here
            result = load_image()
            self.parameter_output_values["image"] = result

            # Success case
            success_details = f"Image loaded successfully from {source}"
            self._set_status_results(was_successful=True, result_details=f"SUCCESS: {success_details}")

        except Exception as e:
            error_details = f"Failed to load image: {e}"
            self._set_status_results(was_successful=False, result_details=f"FAILURE: {error_details}")
            self._handle_failure_exception(e)
```

**모범 사례**: 실패할 수 있고 사용자에게 상태를 보고해야 하는 작업에는 SuccessFailureNode를 사용하세요.

### 파라미터 초기화 (Parameter Initialization) {: #parameter-initialization }

노드를 생성할 때 파라미터 표시 여부를 초기화하세요.

```python
def _initialize_parameter_visibility(self) -> None:
    """Initialize parameter visibility based on default values."""
    default_model = self.get_parameter_value("model") or "default"
    if default_model == "text-only":
        self.hide_parameter_by_name("image_input")
    else:
        self.show_parameter_by_name("image_input")
```

### 아티팩트 경로 테더링 패턴 (Artifact Path Tethering Pattern) {: #artifact-path-tethering-pattern }

파일을 다루는 노드에서는 아티팩트 테더링 패턴을 사용하여 경로 파라미터와 아티팩트 파라미터를 동기화된 상태로 유지하세요.

```python
from griptape_nodes_library.utils.artifact_path_tethering import (
    ArtifactPathTethering,
    ArtifactTetheringConfig,
)


class LoadImage(SuccessFailureNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)

        # Configuration for artifact tethering
        self._tethering_config = ArtifactTetheringConfig(
            dict_to_artifact_func=dict_to_image_url_artifact,
            extract_url_func=self._extract_url_from_image_value,
            supported_extensions=self.SUPPORTED_EXTENSIONS,
            default_extension="png",
            url_content_type_prefix="image/",
        )

        # Create artifact parameter
        self.image_parameter = Parameter(
            name="image",
            input_types=["ImageUrlArtifact", "ImageArtifact", "str"],
            type="ImageUrlArtifact",
            output_type="ImageUrlArtifact",
            ui_options={"clickable_file_browser": True},
        )

        # Create path parameter using tethering utility
        self.path_parameter = ArtifactPathTethering.create_path_parameter(
            name="path",
            config=self._tethering_config,
            display_name="File Path or URL",
        )

        # Tethering helper keeps parameters in sync
        self._tethering = ArtifactPathTethering(
            node=self,
            artifact_parameter=self.image_parameter,
            path_parameter=self.path_parameter,
            config=self._tethering_config,
        )

    def after_value_set(self, parameter: Parameter, value: Any) -> None:
        # Delegate tethering logic to helper
        self._tethering.on_after_value_set(parameter, value)
        return super().after_value_set(parameter, value)
```

**모범 사례**: 파일/URL 파라미터를 매끄럽게 동기화하려면 아티팩트 테더링을 사용하세요.

## 투모드 UI 패턴 (심플 + 커스텀) (Two-Mode UI Pattern (Simple + Custom)) {: #two-mode-ui-pattern-simple-custom }

**사용 사례**: 초보자에게 친숙한 노드를 만들면서, 고급 사용자에게는 세부 제어 기능을 제공합니다.

**예시**: 음악/영상 생성 API에는 "간단한 설명" 모드와 "세부 제어" 모드가 함께 있는 경우가 많습니다.

### 구현 패턴 (Implementation Pattern) {: #implementation-pattern }

```python
class GenerativeNode(DataNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)

        # Mode selector
        mode_param = Parameter(
            name="custom_mode",
            input_types=["bool"],
            type="bool",
            default_value=False,
            tooltip="Custom Mode: Full control. Simple Mode: Auto-generate from prompt.",
            allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
            ui_options={"display_name": "Custom Mode"},
        )
        self.add_parameter(mode_param)

        # Prompt (meaning changes by mode)
        prompt_param = Parameter(
            name="prompt",
            input_types=["str"],
            type="str",
            default_value="",
            tooltip=[
                {"type": "text", "text": "Custom Mode: Exact lyrics/script"},
                {"type": "text", "text": "Simple Mode: General description"},
            ],
            allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
            ui_options={"multiline": True, "display_name": "Prompt"},
        )
        self.add_parameter(prompt_param)

        # Advanced parameters (custom mode only)
        style_param = Parameter(
            name="style",
            input_types=["str"],
            type="str",
            default_value="",
            tooltip="Style/genre (Custom Mode only)",
            allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
            ui_options={"hide": True},  # Hidden by default
        )
        self.add_parameter(style_param)

        title_param = Parameter(
            name="title",
            input_types=["str"],
            type="str",
            default_value="",
            tooltip="Title (Custom Mode only)",
            allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
            ui_options={"hide": True},  # Hidden by default
        )
        self.add_parameter(title_param)

        # Initialize visibility
        self._initialize_parameter_visibility()

    def _initialize_parameter_visibility(self) -> None:
        """Initialize parameter visibility based on default mode."""
        custom_mode = self.get_parameter_value("custom_mode") or False
        if custom_mode:
            self.show_parameter_by_name("style")
            self.show_parameter_by_name("title")
        else:
            self.hide_parameter_by_name("style")
            self.hide_parameter_by_name("title")

    def after_value_set(self, parameter: Parameter, value: Any) -> None:
        """Update UI based on mode selection."""
        if parameter.name == "custom_mode":
            if value:
                self.show_parameter_by_name("style")
                self.show_parameter_by_name("title")
            else:
                self.hide_parameter_by_name("style")
                self.hide_parameter_by_name("title")

        return super().after_value_set(parameter, value)

    def validate_before_node_run(self) -> list[Exception] | None:
        """Validate based on selected mode."""
        exceptions = []
        custom_mode = self.get_parameter_value("custom_mode")

        if custom_mode:
            # Custom mode requires style and title
            style = self.get_parameter_value("style") or ""
            title = self.get_parameter_value("title") or ""

            if not style.strip():
                exceptions.append(ValueError("Style required in Custom Mode"))
            if not title.strip():
                exceptions.append(ValueError("Title required in Custom Mode"))
        else:
            # Simple mode just needs prompt
            prompt = self.get_parameter_value("prompt") or ""
            if not prompt.strip():
                exceptions.append(ValueError("Prompt required in Simple Mode"))

        return exceptions if exceptions else None
```

**처음 사용하는 사용자를 위한 모범 사례**: 기본값은 심플 모드로 하고, 문서에 이를 권장하는 내용을 적으세요.

```markdown
### Getting Started

#### Simple Mode (Recommended for First-Time Users)

1. Leave "Custom Mode" unchecked
2. Enter a description: "A calm piano melody"
3. Run!

#### Custom Mode (Advanced)

1. Check "Custom Mode"
2. Fill in style, title, and detailed prompt
3. Fine-tune advanced parameters
```

## 음악/오디오 생성 API 패턴 (Music/Audio Generation API Patterns) {: #musicaudio-generation-api-patterns }

### 모델별 글자 수 제한 (Character Limits by Model) {: #character-limits-by-model }

많은 생성 API는 모델마다 글자 수 제한이 다릅니다. 제한 값을 클래스 상수로 저장하세요.

```python
class MusicGenerationNode(DataNode):
    # Prompt length limits by model
    PROMPT_LIMITS_CUSTOM = {
        "V3_5": 3000,
        "V4": 3000,
        "V4_5": 5000,
        "V5": 5000,
    }
    PROMPT_LIMIT_SIMPLE = 500

    # Style length limits by model
    STYLE_LIMITS = {
        "V3_5": 200,
        "V4": 200,
        "V4_5": 1000,
        "V5": 1000,
    }

    TITLE_LIMIT = 80

    def validate_before_node_run(self) -> list[Exception] | None:
        """Validate with model-specific limits."""
        exceptions = []
        model = self.get_parameter_value("model")
        custom_mode = self.get_parameter_value("custom_mode")

        if custom_mode:
            prompt = self.get_parameter_value("prompt") or ""
            prompt_limit = self.PROMPT_LIMITS_CUSTOM.get(model, 3000)
            if len(prompt) > prompt_limit:
                exceptions.append(
                    ValueError(
                        f"Prompt exceeds {prompt_limit} character limit for {model} (current: {len(prompt)} characters)"
                    )
                )

            style = self.get_parameter_value("style") or ""
            style_limit = self.STYLE_LIMITS.get(model, 200)
            if len(style) > style_limit:
                exceptions.append(
                    ValueError(
                        f"Style exceeds {style_limit} character limit for {model} (current: {len(style)} characters)"
                    )
                )

        return exceptions if exceptions else None
```

### 상세 툴팁이 있는 모델 선택 (Model Selection with Detailed Tooltips) {: #model-selection-with-detailed-tooltips }

모델을 비교하려면 딕셔너리 리스트 형식의 툴팁을 사용하세요.

```python
model_param = Parameter(
    name="model",
    input_types=["str"],
    type="str",
    default_value="V5",
    tooltip=[
        {"type": "text", "text": "Model version for generation:"},
        {"type": "text", "text": "• V5: Superior quality, fastest (4 min max)"},
        {"type": "text", "text": "• V4_5PLUS: Richest sound, up to 8 min"},
        {"type": "text", "text": "• V4_5: Superior blending, up to 8 min"},
        {"type": "text", "text": "• V4: Best quality, refined structure (4 min)"},
        {"type": "text", "text": "• V3_5: Creative diversity (4 min)"},
    ],
    allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
)
model_param.add_trait(Options(choices=["V5", "V4_5PLUS", "V4_5", "V4", "V3_5"]))
```

### 듀얼 트랙 출력 패턴 (Dual Track Output Pattern) {: #dual-track-output-pattern }

여러 변형을 생성하는 API에 사용합니다.

```python
# Output parameter for multiple tracks
music_urls_param = Parameter(
    name="music_urls",
    output_type="list[str]",
    type="list[str]",
    tooltip="Download URLs for generated tracks (2 variations)",
    allowed_modes={ParameterMode.OUTPUT},
    settable=False,
    ui_options={"is_full_width": True, "display_name": "Music URLs"},
)
self.add_parameter(music_urls_param)


def process(self) -> None:
    # ... generation logic ...
    urls = self._extract_music_urls(response_data)
    self.parameter_output_values["music_urls"] = urls

    # Build detailed result
    result_lines = [
        f"✓ Generated {len(urls)} track variation(s)",
        "",
        "Music URLs:",
    ]
    for i, url in enumerate(urls, 1):
        result_lines.append(f"{i}. {url}")

    self.parameter_output_values["result_details"] = "\n".join(result_lines)
```

### 장시간 작업 중 상태 업데이트 (Status Updates During Long Operations) {: #status-updates-during-long-operations }

폴링하는 동안 상태 파라미터를 실시간으로 업데이트하세요.

```python
def _poll_for_completion(self, task_id: str, api_key: str) -> dict[str, Any]:
    """Poll API with real-time status updates."""
    for attempt in range(self.MAX_POLLING_ATTEMPTS):
        time.sleep(self.POLLING_INTERVAL)

        # Update status parameter with progress
        status_msg = f"Generating... ({attempt + 1}/{self.MAX_POLLING_ATTEMPTS})"
        self.publish_update_to_parameter("status", status_msg)

        response = requests.get(query_url, headers=headers, params={"ids": task_id})
        # ... check completion ...
```

**모범 사례**: 10초보다 오래 걸리는 작업에는 항상 진행 상황 피드백을 제공하세요.

진행 상황을 보고할 때는 `set_parameter_value` 대신 `publish_update_to_parameter`를 사용하세요. 두 메서드 모두 출력이 있는 모든 파라미터에서 해당 값을 노드가 생성한 값으로 기록하지만, 값이 바뀌는 즉시 에디터로 전송하는 것은 `publish_update_to_parameter`뿐입니다. 이 때문에 실행 도중에도 상태가 보입니다.

## 유연한 아티팩트 처리 (Flexible Artifact Processing) {: #flexible-artifact-processing }

아래 패턴은 이전 워크플로우나 업스트림 노드에서 여전히 `ImageArtifact`로 들어올 수 있는 값을 처리하기 위한 것입니다. 런타임 입력 처리용이며, 새 파라미터를 선언하기 위한 템플릿이 아닙니다. 새 파라미터는 `ImageUrlArtifact`로 선언해야 합니다([파라미터 페이로드 크기](error_handling.md#parameter-payload-size) 참고).

### 아티팩트의 덕 타이핑 (Duck Typing for Artifacts) {: #duck-typing-for-artifacts }

여러 아티팩트 형식을 유연하게 처리하세요.

```python
def _extract_image_value(self, image_input: Any) -> str | None:
    """Extract string value from various image input types."""
    if isinstance(image_input, str):
        return image_input

    try:
        # ImageUrlArtifact: .value holds URL string
        if hasattr(image_input, "value"):
            value = getattr(image_input, "value", None)
            if isinstance(value, str):
                return value

        # ImageArtifact: .base64 holds raw or data-URI
        if hasattr(image_input, "base64"):
            b64 = getattr(image_input, "base64", None)
            if isinstance(b64, str) and b64:
                return b64
    except Exception as e:
        self._log(f"Failed to extract image value: {e}")

    return None
```

### 외부 API를 위한 이미지 형식 변환 (Image Format Conversion for External APIs) {: #image-format-conversion-for-external-apis }

**문제**: 외부 API는 형식 요구 사항이 엄격한 경우가 많습니다(예: JPEG, PNG, WebP만 허용). 그런데 카메라는 3D/연속 촬영 사진을 MPO(Multi Picture Object) 같은 지원되지 않는 형식으로 저장할 수 있습니다.

**해결책**: 지원되지 않는 형식을 자동으로 감지해 변환합니다.

```python
# Import at top of file
from PIL import Image
from io import BytesIO


def _get_image_data(self, image_artifact: ImageArtifact | ImageUrlArtifact) -> str:
    """Convert image to API-compatible format."""
    # ... extract image_bytes ...

    try:
        img = Image.open(BytesIO(image_bytes))

        # Convert unsupported formats (MPO, TIFF, BMP, etc.) to JPEG
        if img.format not in ["JPEG", "PNG", "WEBP"]:
            self._log(f"Converting {img.format} to JPEG for API compatibility")
            # Convert to RGB if needed (for formats like MPO)
            if img.mode not in ["RGB", "L"]:
                img = img.convert("RGB")
            # Save as JPEG to bytes
            output = BytesIO()
            img.save(output, format="JPEG", quality=95)
            image_bytes = output.getvalue()
            mime_type = "image/jpeg"
        else:
            format_to_mime = {"JPEG": "image/jpeg", "PNG": "image/png", "WEBP": "image/webp"}
            mime_type = format_to_mime.get(img.format, "image/jpeg")
    except Exception as e:
        self._log(f"Could not detect image format: {e}")
        mime_type = "image/jpeg"

    # Encode as base64 data URI
    base64_data = base64.b64encode(image_bytes).decode("utf-8")
    return f"data:{mime_type};base64,{base64_data}"
```

**핵심 사항**:

- 모든 이미지 입력 지점(ImageArtifact, ImageUrlArtifact, localhost URL)에 변환을 적용하세요
- 이미지 충실도를 유지하도록 높은 품질(95%)을 사용하세요
- 색상 모드 변환을 처리하세요(MPO는 RGB가 아닌 모드를 쓰는 경우가 많습니다)
- 디버깅을 위해 변환을 로그로 남기세요
- 감지에 실패하면 JPEG로 안전하게 폴백하세요

### 유틸리티 함수 패턴 (Utility Function Patterns) {: #utility-function-patterns }

공통 작업에는 재사용 가능한 유틸리티 함수를 만드세요.

```python
# Connection checking utilities.
#
# These ask through a request rather than reaching for GriptapeNodes.FlowManager(). The manager
# accessor is refused while a node executes in a worker, where connections belong to the
# orchestrator; the request is answered by whichever process owns them.
def _connections_for(node_name: str) -> ListConnectionsForNodeResultSuccess | None:
    from griptape_nodes.retained_mode.events.connection_events import (
        ListConnectionsForNodeRequest,
        ListConnectionsForNodeResultSuccess,
    )
    from griptape_nodes.retained_mode.griptape_nodes import GriptapeNodes

    result = GriptapeNodes.handle_request(ListConnectionsForNodeRequest(node_name=node_name))
    if isinstance(result, ListConnectionsForNodeResultSuccess):
        return result
    return None


def _outgoing_connection_exists(source_node: str, source_param: str) -> bool:
    """Check if a source node/parameter has any outgoing connections."""
    connections = _connections_for(source_node)
    if connections is None:
        return False

    return any(c.source_parameter_name == source_param for c in connections.outgoing_connections)


def _incoming_connection_exists(target_node: str, target_param: str) -> bool:
    """Check if a target node/parameter has any incoming connections."""
    connections = _connections_for(target_node)
    if connections is None:
        return False

    return any(c.target_parameter_name == target_param for c in connections.incoming_connections)
```

**모범 사례**: 연결 확인, 검증, 데이터 처리 같은 공통 작업에는 유틸리티 함수를 만드세요.

### 유연한 이미지 처리 (Flexible Image Processing) {: #flexible-image-processing }

```python
def _image_to_bytes(self, image_artifact) -> bytes:
    """Convert various image artifact types to bytes."""
    if not image_artifact:
        raise ValueError("No input image provided")

    try:
        # Handle dictionary format (serialized artifacts)
        if isinstance(image_artifact, dict):
            image_url_artifact = self._dict_to_image_url_artifact(image_artifact)
            image_bytes = image_url_artifact.to_bytes()
        # Handle artifact objects directly
        elif isinstance(image_artifact, (ImageArtifact, ImageUrlArtifact)):
            image_bytes = image_artifact.to_bytes()
        else:
            # Try generic to_bytes method
            image_bytes = image_artifact.to_bytes()

        # Verify we have valid image data
        if not image_bytes or len(image_bytes) < 100:
            raise ValueError("Image data is empty or too small")

        return image_bytes

    except Exception as e:
        raise ValueError(f"Failed to extract image data: {str(e)}")
```

## 부록 (Appendix) {: #appendix }

### 임포트 (Imports) {: #imports }

```python
# Core imports
from griptape_nodes.exe_types.core_types import (
    Parameter,
    ParameterList,
    ParameterMode,
    ParameterTypeBuiltin,
    ParameterGroup,
    ParameterMessage,
    ControlParameterInput,
    ControlParameterOutput,
)
from griptape_nodes.exe_types.node_types import DataNode, ControlNode, BaseNode, SuccessFailureNode, StartNode, EndNode
from griptape_nodes.exe_types.base_iterative_nodes import BaseIterativeStartNode, BaseIterativeEndNode
from griptape_nodes.traits.options import Options
from griptape_nodes.traits.slider import Slider
from griptape_nodes.traits.color_picker import ColorPicker
from griptape_nodes.traits.file_system_picker import FileSystemPicker

# Artifacts
from griptape.artifacts import ImageArtifact, ImageUrlArtifact, TextArtifact

# Utilities
from griptape_nodes_library.utils.artifact_path_tethering import ArtifactPathTethering, ArtifactTetheringConfig
from griptape_nodes_library.utils.image_utils import (
    dict_to_image_url_artifact,
    load_pil_from_url,
    save_pil_image_with_named_filename,
)
from griptape_nodes_library.utils.file_utils import generate_filename
```

### 유틸리티 함수 레퍼런스 (Utility Function Reference) {: #utility-function-reference }

#### 이미지 유틸리티 (Image Utilities) (`griptape_nodes_library.utils.image_utils`) {: #image-utilities-griptape_nodes_libraryutilsimage_utils }

| 함수                                                | 용도                                                 | 반환값             |
| --------------------------------------------------- | ---------------------------------------------------- | ------------------ |
| `dict_to_image_url_artifact(d)`                     | 딕셔너리 표현을 ImageUrlArtifact로 변환              | `ImageUrlArtifact` |
| `load_pil_from_url(url)`                            | URL에서 PIL 이미지 로드 (localhost 처리)             | `PIL.Image.Image`  |
| `save_pil_image_with_named_filename(img, filename)` | 프로젝트 시스템을 사용해 PIL 이미지 저장 (아래 참고) | `ImageUrlArtifact` |

**사용 예시:**

```python
from griptape_nodes_library.utils.image_utils import (
    dict_to_image_url_artifact,
    load_pil_from_url,
    save_pil_image_with_named_filename,
)

# Convert parameter value to artifact
value = self.get_parameter_value("image")
if isinstance(value, dict):
    artifact = dict_to_image_url_artifact(value)
else:
    artifact = value

# Load as PIL for processing
pil_image = load_pil_from_url(artifact.value)

# Process image...
processed = pil_image.filter(...)

# Save and get output artifact
output_artifact = save_pil_image_with_named_filename(processed, "result.png")
self.parameter_output_values["output"] = output_artifact
```

#### 파일 유틸리티 (File Utilities) (`griptape_nodes_library.utils.file_utils`) {: #file-utilities-griptape_nodes_libraryutilsfile_utils }

| 함수                                        | 용도                  | 반환값 |
| ------------------------------------------- | --------------------- | ------ |
| `generate_filename(node_name, suffix, ext)` | 일관된 파일 이름 생성 | `str`  |

**사용 예시:**

```python
from griptape_nodes_library.utils.file_utils import generate_filename

# Generate filename like "ColorMatch_processed_abc123.png"
filename = generate_filename(self.name, suffix="processed", ext="png")
```

#### 프로젝트 시스템 (Project System) (`griptape_nodes.files.project_file`) {: #project-system-griptape_nodesfilesproject_file }

| 클래스/함수                               | 용도                                          | 반환값                   |
| ----------------------------------------- | --------------------------------------------- | ------------------------ |
| `ProjectFileDestination.from_situation()` | 이름이 지정된 상황(situation)으로 파일 대상 생성 | `ProjectFileDestination` |
| `ProjectFileParameter`                    | 구성 가능한 파일 출력을 위한 파라미터 컴포넌트 | -                        |

**사용 예시:**

```python
from griptape_nodes.files.project_file import ProjectFileDestination

# Save file using project system
dest = ProjectFileDestination.from_situation(filename="output.mp4", situation="save_node_output")
saved = dest.write_bytes(file_bytes)
artifact = VideoUrlArtifact(saved.location)
```

**참고:** 유틸리티 함수 `save_pil_image_with_named_filename()` 등은 내부적으로 프로젝트 시스템을 사용합니다. 새 코드에서는 파일 처리를 완전히 제어할 수 있도록 `ProjectFileParameter` 또는 `ProjectFileDestination`을 직접 사용하는 것을 권장합니다. 자세한 내용은 [프로젝트 시스템 사용하기](project_system.md)를 참고하세요.

### 고급 파라미터 타입 (Advanced Parameter Types) {: #advanced-parameter-types }

- **ControlParameterInput/Output**: 실행 흐름 제어용
- **ParameterGroup**: 관련 파라미터를 접을 수 있는 UI로 구성
- **ParameterMessage**: 상태 업데이트와 외부 링크용
- **ParameterList**: 같은 타입의 입력을 여러 개 받기 위한 용도

### 열거형 (Enumerations) {: #enumerations }

- **NodeResolutionState**: UNRESOLVED, RESOLVING, RESOLVED
- **ParameterMode**: INPUT, OUTPUT, PROPERTY
- **ParameterTypeBuiltin**: STR("str"), BOOL("bool"), INT("int"), FLOAT("float"), ANY("any"), NONE("none"), CONTROL_TYPE("parametercontroltype"), ALL("all")

### 고급 노드 타입 (Advanced Node Types) {: #advanced-node-types }

- **BaseNode**: 커스텀 구현을 위한 가장 기본적인 노드 타입
- **DataNode**: 실행 흐름 없이 데이터를 처리하는 노드용
- **ControlNode**: 실행 흐름을 관리하는 노드용
- **SuccessFailureNode**: 성공하거나 실패할 수 있는 작업용
- **BaseIterativeStartNode/BaseIterativeEndNode**: 반복 작업용
- **AsyncResult**: 블로킹 작업을 백그라운드 스레드에 넘기기 위해 yield하는 제너레이터 타입 (진정한 비동기 작업에는 `async def aprocess()`를 오버라이드하는 것을 권장)

### 커스텀 아티팩트 (Custom Artifacts) {: #custom-artifacts }

BaseArtifact를 상속하고 필요에 따라 메서드를 오버라이드하세요.

```python
from griptape.artifacts import BaseArtifact


class CustomArtifact(BaseArtifact):
    def __init__(self, value: Any, **kwargs):
        super().__init__(value, **kwargs)

    def to_text(self) -> str:
        return str(self.value)
```

### 고급 라이프사이클 메서드 (Advanced Lifecycle Methods) {: #advanced-lifecycle-methods }

#### 스포트라이트 제어 (Spotlight Control) {: #spotlight-control }

조건부 의존성 해석에 사용합니다.

```python
def initialize_spotlight(self) -> None:
    """Custom spotlight initialization - only include evaluate parameter initially."""
    evaluate_param = self.get_parameter_by_name("evaluate")
    if evaluate_param and ParameterMode.INPUT in evaluate_param.get_mode():
        self.current_spotlight_parameter = evaluate_param


def advance_parameter(self) -> bool:
    """Custom parameter advancement with conditional dependency resolution."""
    if self.current_spotlight_parameter is None:
        return False

    # Special handling for conditional parameters
    if self.current_spotlight_parameter is self.evaluate:
        try:
            evaluation_result = self.check_evaluation()
            next_param = self.output_if_true if evaluation_result else self.output_if_false

            if ParameterMode.INPUT in next_param.get_mode():
                self.current_spotlight_parameter.next = next_param
                next_param.prev = self.current_spotlight_parameter
                self.current_spotlight_parameter = next_param
                return True
        except Exception:
            self.current_spotlight_parameter = None
            return False

    return super().advance_parameter()
```

#### 제어 흐름 관리 (Control Flow Management) {: #control-flow-management }

```python
def get_next_control_output(self) -> Parameter | None:
    """Return the appropriate control output based on evaluation."""
    if "evaluate" not in self.parameter_output_values:
        self.stop_flow = True
        return None

    if self.parameter_output_values["evaluate"]:
        return self.get_parameter_by_name("Then")
    return self.get_parameter_by_name("Else")
```
