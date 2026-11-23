# 실행과 라이프사이클 (Execution and Lifecycle) {: #execution-and-lifecycle }

이 페이지에서는 노드가 워크플로우 라이프사이클에 참여하기 위해 오버라이드할 수 있는 콜백과, 폴링을 사용하는 외부 API 통합처럼 오래 걸리는 비동기 작업의 패턴을 다룹니다.

## 라이프사이클 콜백 (Lifecycle Callbacks) {: #lifecycle-callbacks }

모든 콜백은 오버라이드할 수 있습니다.

- **allow_incoming_connection**, **allow_outgoing_connection**: 연결 검증을 위해 bool을 반환합니다
- **after_incoming_connection**, **after_outgoing_connection**: 연결 후 로직을 처리합니다
- **after_incoming_connection_removed**, **after_outgoing_connection_removed**: 연결 해제를 처리합니다
- **before_value_set**: 값을 설정하기 전에 수정된 값을 반환합니다
- **after_value_set**: 파라미터 값 변경에 반응합니다
- **validate_before_workflow_run**, **validate_before_node_run**: list[Exception]|None을 반환합니다.
    `validate_before_workflow_run`은 어떤 연결도 값을 전달하기 전에 실행되므로, 연결된 입력이 그 시점에는 아직 기본값을 가지고 있을 수 있습니다. 파라미터를 누락된 것으로 보고하기 전에 연결 여부를 확인하세요. `validate_empty_parameter(..., skip_if_connected=True)`가 이를 처리합니다. `validate_before_node_run`은 노드의 입력이 도착한 후에 실행됩니다.
- **on_griptape_event**: 워크플로우 이벤트를 처리합니다
- **initialize_spotlight**: 스포트라이트 기능을 설정합니다
- **get_next_control_output**: 제어 흐름을 위해 Parameter|None을 반환합니다

### 헬퍼 메서드 (Helper Methods) {: #helper-methods }

- `hide_parameter_by_name()`, `show_parameter_by_name()`
- `append_value_to_parameter()`
- `publish_update_to_parameter()`
- `show_message_by_name()`, `hide_message_by_name()`, `get_message_by_name_or_element_id()`

## 비동기 API 통합 (Asynchronous API Integration) {: #asynchronous-api-integration }

노드가 엔진을 멈추지 않고 오래 걸리는 작업을 수행하는 방법은 두 가지입니다.

1. **`async def aprocess()`를 오버라이드합니다(권장).** 엔진이 자신의 이벤트 루프에서 이를 await하므로, 진정한 비동기 통합(비동기 HTTP 클라이언트, `await asyncio.sleep()` 폴링)이 엔진의 나머지 부분과 동시에 실행됩니다.
1. **`process()`를 오버라이드하고 콜러블을 `yield`합니다(`AsyncResult`).** yield된 각 콜러블은 **백그라운드 스레드에서 동기적으로** 실행됩니다. 엔진은 계속 응답하지만, 작업 자체는 여전히 블로킹되는 순차 코드입니다.

새 통합을 작성한다면 `aprocess()`와 비동기 I/O를 사용하세요. 다시 작성하고 싶지 않은 동기 라이브러리(`requests`, 블로킹 SDK) 기반의 통합에는 `yield` 패턴을 사용하세요.

### `aprocess()`를 이용한 비동기 처리 (권장) (Async Processing with `aprocess()` (Preferred)) {: #async-processing-with-aprocess-preferred }

```python
import asyncio

import httpx
from griptape_nodes.exe_types.node_types import ControlNode

POLLING_INTERVAL = 10  # seconds (use API-recommended value)
MAX_POLLING_ATTEMPTS = 60  # 10 minutes max


class MyAsyncNode(ControlNode):
    async def aprocess(self) -> None:
        """Process the request asynchronously."""
        try:
            # Set safe defaults
            self._set_safe_defaults()

            # Validate API key
            api_key = self._validate_api_key()

            async with httpx.AsyncClient(timeout=60) as client:
                # Submit task
                task_id = await self._submit_task(client, api_key)

                # Poll for completion
                result = await self._poll_for_completion(client, task_id, api_key)

            # Process result
            self.parameter_output_values["output"] = result

        except Exception as e:
            self._set_safe_defaults()
            self._log(f"Processing failed: {e}")
            raise

    async def _submit_task(self, client: httpx.AsyncClient, api_key: str) -> str:
        response = await client.post(
            "https://api.example.com/v1/tasks",
            json=self._build_payload(),
            headers={"Authorization": f"Bearer {api_key}"},
        )
        response.raise_for_status()
        return response.json()["task_id"]

    async def _poll_for_completion(self, client: httpx.AsyncClient, task_id: str, api_key: str) -> str:
        for attempt in range(MAX_POLLING_ATTEMPTS):
            await asyncio.sleep(POLLING_INTERVAL)  # never time.sleep() in aprocess

            response = await client.get(
                "https://api.example.com/v1/query/task",
                params={"task_id": task_id},
                headers={"Authorization": f"Bearer {api_key}"},
            )
            response.raise_for_status()
            status_data = response.json()

            if status_data["status"] == "Success":
                return status_data["result"]
            if status_data["status"] == "Fail":
                error_msg = status_data.get("error_message", "Unknown error")
                raise RuntimeError(f"Task failed: {error_msg}")
            # Continue polling for "Processing", "Pending", etc.

        raise RuntimeError(f"Task did not complete within {MAX_POLLING_ATTEMPTS * POLLING_INTERVAL} seconds")
```

**핵심 사항:**

- `process()` 대신 `async def aprocess()`를 오버라이드하세요. 엔진이 이를 직접 await합니다
- 전체적으로 비동기 I/O를 사용하세요. 요청에는 `httpx.AsyncClient`를, 폴링 지연에는 `await asyncio.sleep()`을 사용합니다
- `aprocess()` 안에서 블로킹 호출(`requests`, `time.sleep()`)을 하면 엔진의 이벤트 루프가 멈춥니다. 블로킹 함수를 꼭 호출해야 한다면 `await asyncio.to_thread(blocking_fn)`으로 감싸세요
- 기반 클래스의 기본 `aprocess()`는 `process()`를 감싸므로, 노드는 둘 중 하나만 오버라이드하면 됩니다

### 백그라운드 스레드에서의 블로킹 작업 (`process()` + `yield`) (Blocking Work on a Background Thread (`process()` + `yield`)) {: #blocking-work-on-a-background-thread-process-yield }

동기 라이브러리 기반의 통합에서는 `process()`를 오버라이드하고 콜러블을 yield하세요. 엔진은 yield된 각 콜러블을 백그라운드 스레드에서 동기적으로 실행하고, 그 반환값으로 제너레이터를 재개합니다. 엔진은 계속 응답하지만, 이것이 작업 자체를 비동기로 만드는 것은 **아닙니다**.

```python
from griptape_nodes.exe_types.node_types import ControlNode, AsyncResult


class MyBlockingNode(ControlNode):
    def process(self) -> AsyncResult | None:
        """Yield the blocking work to a background thread."""
        yield lambda: self._process()

    def _process(self) -> None:
        """Main processing method (runs synchronously on a background thread)."""
        try:
            # Set safe defaults
            self._set_safe_defaults()

            # Validate API key
            api_key = self._validate_api_key()

            # Submit task
            task_id = self._submit_task(api_key)

            # Poll for completion
            result = self._poll_for_completion(task_id, api_key)

            # Process result
            self.parameter_output_values["output"] = result

        except Exception as e:
            self._set_safe_defaults()
            self._log(f"Processing failed: {e}")
            raise
```

**핵심 사항:**

- `process()`는 `AsyncResult | None`을 반환하고 콜러블을 yield합니다
- yield된 각 콜러블은 백그라운드 스레드에서 동기적으로 실행되며, 제너레이터는 그 반환값으로 재개됩니다
- 기존 동기 코드(`requests`, 블로킹 SDK)에는 문제없지만, 새 통합에는 `aprocess()`를 선호하세요

### 자체 스레드 시작하기 (Starting Your Own Threads) {: #starting-your-own-threads }

엔진은 노드를 실행하는 코드의 컨텍스트에서 노드가 어떤 워크플로우에서 실행되는지 알아냅니다. `aprocess()`, yield된 콜러블, `asyncio.to_thread`는 이 컨텍스트를 함께 전달합니다. 직접 시작한 스레드는 그렇지 않습니다. `threading.Thread`, `ThreadPoolExecutor`, `loop.run_in_executor`는 빈 컨텍스트로 시작합니다. 이런 스레드의 코드는 노드의 워크플로우를 찾을 수 없으므로 `{workflow_dir}`, `{outputs}` 같은 워크플로우 기준 경로를 해석하지 못합니다.

`asyncio.to_thread`를 선호하세요. 자체 스레드나 풀이 필요하다면, 각 작업을 현재 컨텍스트의 자체 복사본 안에서 실행하세요.

```python
import contextvars
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor() as pool:
    futures = [pool.submit(contextvars.copy_context().run, render_frame, frame) for frame in frames]
```

### 장시간 작업을 위한 폴링 패턴 (Polling Pattern for Long-Running Tasks) {: #polling-pattern-for-long-running-tasks }

비동기 작업 처리를 사용하는 API(비디오 생성, 모델 학습 등)와 통합할 때는 3단계 패턴을 구현하세요. 아래 예제는 위의 백그라운드 스레드 패턴에 적합한 동기 `requests` 호출을 사용합니다. `aprocess()`에서는 앞서 보인 것처럼 `httpx.AsyncClient`와 `await asyncio.sleep()`을 대신 사용하세요.

#### 1단계: 작업 제출 (Step 1: Task Submission) {: #step-1-task-submission }

```python
def _submit_task(self, params: dict[str, Any], headers: dict[str, str]) -> dict[str, Any]:
    """Submit task and return response with task_id."""
    payload = self._build_payload(params)

    response = requests.post(self.API_BASE_URL, json=payload, headers=headers, timeout=DEFAULT_TIMEOUT)
    response.raise_for_status()

    response_data = response.json()
    task_id = response_data.get("task_id")
    return response_data
```

#### 2단계: 상태 폴링 (Step 2: Status Polling) {: #step-2-status-polling }

```python
POLLING_INTERVAL = 10  # seconds (use API-recommended value)
MAX_POLLING_ATTEMPTS = 60  # 10 minutes max


def _poll_for_completion(self, task_id: str, headers: dict[str, str]) -> str | None:
    """Poll API for task completion and return result identifier."""
    query_url = "https://api.example.com/v1/query/task"

    for attempt in range(MAX_POLLING_ATTEMPTS):
        time.sleep(POLLING_INTERVAL)  # Wait before each poll

        response = requests.get(
            query_url,
            headers=headers,
            params={"task_id": task_id},  # Use query params, not path
            timeout=DEFAULT_TIMEOUT,
        )
        response.raise_for_status()

        status_data = response.json()
        status = status_data.get("status")

        self._log(f"Polling attempt {attempt + 1}: Status = {status}")

        if status == "Success":
            file_id = status_data.get("file_id")
            return file_id
        elif status == "Fail":
            error_msg = status_data.get("error_message", "Unknown error")
            raise RuntimeError(f"Task failed: {error_msg}")
        # Continue polling for "Processing", "Pending", etc.

    raise RuntimeError(f"Task did not complete within {MAX_POLLING_ATTEMPTS * POLLING_INTERVAL} seconds")
```

#### 3단계: 결과 가져오기 (Step 3: Result Retrieval) {: #step-3-result-retrieval }

```python
def _retrieve_result(self, file_id: str, headers: dict[str, str]) -> str:
    """Retrieve download URL from result identifier."""
    retrieve_url = "https://api.example.com/v1/files/retrieve"

    response = requests.get(retrieve_url, headers=headers, params={"file_id": file_id}, timeout=DEFAULT_TIMEOUT)
    response.raise_for_status()

    response_data = response.json()
    download_url = response_data.get("file", {}).get("download_url")

    return download_url
```

**주요 고려 사항:**

- 항상 API가 권장하는 폴링 간격(보통 5~10초)을 사용하세요
- 무한 루프를 방지하기 위해 적절한 최대 시도 횟수를 설정하세요
- task_id에는 경로 파라미터가 아닌 쿼리 파라미터를 사용하세요(API 문서로 확인)
- 모든 상태를 처리하세요: Success, Fail, Processing, Pending
- 디버깅을 위해 폴링 시도를 로그로 남기세요
- 실패 시 안전한 기본값을 설정하세요

### 입력에 따른 동적 엔드포인트 선택 (Dynamic Endpoint Selection Based on Inputs) {: #dynamic-endpoint-selection-based-on-inputs }

노드가 어떤 입력이 연결되어 있는지에 따라 여러 모드로 동작할 수 있는 경우(예: 이미지가 제공되면 image-to-video, 아니면 text-to-video), 단일 URL을 하드코딩하지 말고 process 메서드에서 API 엔드포인트를 동적으로 선택하세요.

```python
IMAGE2VIDEO_URL = "https://api.example.com/v1/videos/image2video"
TEXT2VIDEO_URL = "https://api.example.com/v1/videos/text2video"


def _process(self):
    image_data = self._get_image_data("start_frame")
    has_images = image_data is not None

    if has_images:
        api_url = IMAGE2VIDEO_URL
    else:
        api_url = TEXT2VIDEO_URL

    payload = self._build_payload()
    if image_data:
        payload["image"] = image_data

    response = requests.post(api_url, headers=headers, json=payload, timeout=30)
    # ... polling uses the same api_url for status checks
    poll_url = f"{api_url}/{task_id}"
```

이렇게 하면 사용자가 텍스트만으로 생성하려 할 때 이미지 입력을 요구하지 않으며, 각 모드에 맞는 올바른 API 엔드포인트가 호출됩니다. 폴링 URL은 동일한 기본 엔드포인트를 사용해야 합니다.

### 이미지 아티팩트를 Base64로 변환하기 (Image Artifact Conversion to Base64) {: #image-artifact-conversion-to-base64 }

아래의 `ImageArtifact` 분기는 이전에 저장된 워크플로우나 아직 업데이트되지 않은 업스트림 노드에서 여전히 들어올 수 있는 값을 계속 처리하기 위해 존재합니다. 새 파라미터는 `ImageArtifact`가 아니라 (`ParameterImage`를 통해) `ImageUrlArtifact`를 선언해야 합니다. [파라미터 페이로드 크기](error_handling.md#parameter-payload-size)를 참조하세요.

**중요: Localhost URL 처리**

외부 API로 이미지를 보낼 때, 정적 스토리지의 ImageUrlArtifact URL은 localhost이므로 외부 서비스에서 접근할 수 없습니다. 항상 localhost URL을 감지하여 base64로 변환하세요.

```python
import base64


def _get_image_data(self, image_artifact: ImageArtifact | ImageUrlArtifact) -> str:
    """Convert image artifact to URL or base64 data URI."""

    # ImageUrlArtifact - check if localhost or public URL
    if isinstance(image_artifact, ImageUrlArtifact):
        url = image_artifact.value

        # Localhost URLs must be converted to base64 for external APIs
        if url.startswith(("http://localhost", "http://127.0.0.1", "https://localhost", "https://127.0.0.1")):
            self._log(f"Converting localhost URL to base64: {url[:100]}...")
            response = requests.get(url, timeout=30)
            response.raise_for_status()
            image_bytes = response.content

            # Detect MIME type from headers
            mime_type = response.headers.get("content-type", "image/jpeg")
            if not mime_type.startswith("image/"):
                mime_type = "image/jpeg"

            base64_data = base64.b64encode(image_bytes).decode("utf-8")
            return f"data:{mime_type};base64,{base64_data}"

        # Public URLs can be passed through
        self._log(f"Using public URL: {url[:100]}...")
        return url

    # ImageArtifact - use .base64 property (preferred method)
    if isinstance(image_artifact, ImageArtifact):
        # PREFERRED: Use built-in properties
        if hasattr(image_artifact, "base64") and hasattr(image_artifact, "mime_type"):
            base64_data = image_artifact.base64  # Raw base64 (no prefix)
            mime_type = image_artifact.mime_type  # e.g., 'image/jpeg'

            # Check if already has data URI prefix
            if base64_data.startswith("data:"):
                self._log("Using ImageArtifact.base64 (already has data URI)")
                return base64_data

            # Add data URI prefix
            self._log(f"Using ImageArtifact.base64 with mime_type: {mime_type}")
            return f"data:{mime_type};base64,{base64_data}"

        # FALLBACK: Manual byte extraction
        self._log("Falling back to manual base64 encoding")
        if hasattr(image_artifact, "value") and hasattr(image_artifact.value, "read"):
            image_artifact.value.seek(0)
            image_bytes = image_artifact.value.read()
        elif hasattr(image_artifact, "data"):
            if isinstance(image_artifact.data, bytes):
                image_bytes = image_artifact.data
            elif hasattr(image_artifact.data, "read"):
                image_artifact.data.seek(0)
                image_bytes = image_artifact.data.read()
            else:
                raise ValueError("Unsupported ImageArtifact format")
        else:
            raise ValueError("Unsupported ImageArtifact format")

        # Detect MIME type with PIL
        mime_type = "image/jpeg"
        try:
            from PIL import Image
            from io import BytesIO

            img = Image.open(BytesIO(image_bytes))
            format_to_mime = {"JPEG": "image/jpeg", "PNG": "image/png", "WEBP": "image/webp"}
            mime_type = format_to_mime.get(img.format, "image/jpeg")
        except Exception:
            pass

        base64_data = base64.b64encode(image_bytes).decode("utf-8")
        return f"data:{mime_type};base64,{base64_data}"

    raise ValueError("Unsupported artifact type")
```

**핵심 사항:**

1. **항상 localhost URL을 감지하세요** - 외부 API는 접근할 수 없습니다
1. **ImageArtifact.base64 속성을 사용하세요** - Griptape의 올바른 방식입니다(원시 base64를 반환)
1. **ImageArtifact.mime_type 속성을 사용하세요** - MIME 타입을 자동으로 감지합니다
1. **어떤 경로가 사용되었는지 로그로 남기세요** - 디버깅에 필수입니다
1. **localhost 파일을 다운로드하세요** - API로 보내기 전에 base64로 변환합니다

**파라미터 정의:**

```python
Parameter(
    name="image_input",
    input_types=["ImageUrlArtifact", "ImageArtifact"],  # ImageArtifact: legacy input compatibility only
    type="ImageUrlArtifact",
    tooltip="Image input (file or URL)",
    ui_options={"clickable_file_browser": True},  # Enable file browser
)
```

### 다중 이미지 입력 검증 (Multi-Image Input Validation) {: #multi-image-input-validation }

노드가 여러 이미지 파라미터를 받을 때는 파라미터를 명확히 식별하는 재사용 가능한 검증 메서드를 사용하세요. 위와 마찬가지로 `ImageArtifact` 분기는 레거시 입력 처리를 위한 것이며, 새 파라미터를 `ImageArtifact`로 선언할 이유가 아닙니다.

```python
def _validate_image(self, image_artifact: ImageArtifact | ImageUrlArtifact, param_name: str) -> list[Exception]:
    """Validate image with parameter name in error messages."""
    exceptions = []

    if isinstance(image_artifact, ImageArtifact):
        # Get image bytes
        if hasattr(image_artifact, "value") and hasattr(image_artifact.value, "read"):
            image_artifact.value.seek(0)
            image_bytes = image_artifact.value.read()
            image_artifact.value.seek(0)
        else:
            return exceptions

        # Validate size
        size_mb = len(image_bytes) / (1024 * 1024)
        if size_mb >= 20:
            exceptions.append(ValueError(f"{param_name} size must be < 20MB (current: {size_mb:.1f}MB)"))

        # Validate format and dimensions
        try:
            from PIL import Image
            from io import BytesIO

            img = Image.open(BytesIO(image_bytes))

            if img.format not in ["JPEG", "PNG", "WEBP"]:
                exceptions.append(ValueError(f"{param_name} format must be JPG, PNG, or WebP (current: {img.format})"))

            width, height = img.size
            short_edge = min(width, height)
            if short_edge <= 300:
                exceptions.append(ValueError(f"{param_name} short edge must be > 300px (current: {short_edge}px)"))
        except ImportError:
            self._log("PIL not available for validation")
        except Exception as e:
            self._log(f"Error validating {param_name}: {e}")

    return exceptions


def validate_before_node_run(self) -> list[Exception] | None:
    """Validate all image parameters."""
    exceptions = []

    # Validate each image parameter independently
    first_frame = self.get_parameter_value("first_frame_image")
    if first_frame:
        exceptions.extend(self._validate_image(first_frame, "first_frame_image"))

    last_frame = self.get_parameter_value("last_frame_image")
    if last_frame:
        exceptions.extend(self._validate_image(last_frame, "last_frame_image"))

    return exceptions if exceptions else None
```

**이점:**

- 어떤 이미지 파라미터에 문제가 있는지 알려 주는 명확한 오류 메시지
- 여러 이미지 입력에 걸쳐 재사용 가능한 검증 로직
- 각 파라미터에 대한 독립적인 검증
- 사용자에게 실행 가능한 피드백 제공

### 모델 의존적 파라미터 관리 (Model-Dependent Parameter Management) {: #model-dependent-parameter-management }

모델마다 지원하는 파라미터 조합이 다를 때:

```python
def after_value_set(self, parameter: Parameter, value: Any) -> None:
    """Handle model-dependent parameter visibility and options."""
    if parameter.name == "model":
        if value == "AdvancedModel":
            # Show model-specific parameters
            self.show_parameter_by_name("advanced_option")

            # Update dropdown choices dynamically
            resolution_param = self.get_parameter_by_name("resolution")
            if resolution_param:
                for child in resolution_param.children:
                    if hasattr(child, "choices"):
                        child.choices = ADVANCED_MODEL_RESOLUTIONS
                        break
        else:
            # Hide and reset for other models
            self.hide_parameter_by_name("advanced_option")

            # Update to standard choices
            resolution_param = self.get_parameter_by_name("resolution")
            if resolution_param:
                for child in resolution_param.children:
                    if hasattr(child, "choices"):
                        child.choices = STANDARD_RESOLUTIONS
                        break
                self.set_parameter_value("resolution", "720P")

    return super().after_value_set(parameter, value)
```

**모델별 검증:**

```python
def validate_before_node_run(self) -> list[Exception] | None:
    """Validate model-specific parameter combinations."""
    exceptions = []

    model = self.get_parameter_value("model")
    duration = self.get_parameter_value("duration")
    resolution = self.get_parameter_value("resolution")

    # Example: 10s only for specific model/resolution
    if duration == 10:
        if model != "AdvancedModel":
            exceptions.append(ValueError("10s duration only supported by AdvancedModel"))
        elif resolution == "4K":
            exceptions.append(ValueError("10s duration not supported with 4K resolution"))

    # Model-specific parameter requirements
    if model in ["ModelB", "ModelC"]:
        required_param = self.get_parameter_value("required_for_model_b_c")
        if not required_param:
            exceptions.append(ValueError(f"Parameter required for {model}"))

    return exceptions if exceptions else None
```

### 지원 중단된 모델의 마이그레이션과 사용자 알림 (Deprecated Model Migration and User Notification) {: #deprecated-model-migration-and-user-notification }

모델 제공업체가 엔드포인트를 지원 중단할 때(예: 프리뷰 모델이 GA 대체 모델로 교체됨), 노드는 저장된 워크플로우를 자동으로 마이그레이션하면서 사용자에게 알려야 합니다. 이 패턴은 함께 동작하는 세 가지 구성 요소를 사용합니다.

1. 이전 모델 이름을 대체 모델에 매핑하는 `DEPRECATED_MODELS` 딕셔너리
1. 닫을 수 있는 정보 배너 역할을 하는, 숨겨진 `ParameterMessage` 요소
1. 지원 중단된 값이 적용되기 전에 가로채서 교체하는 `before_value_set` 라이프사이클 훅

**1단계: 지원 중단 매핑과 현재 모델 정의**

```python
from griptape_nodes.exe_types.core_types import Parameter, ParameterMessage
from griptape_nodes.traits.button import Button

MODELS = [
    "veo-3.1-generate-001",
    "veo-3.1-fast-generate-001",
]

# Mapping of deprecated model names to their replacements.
# When a saved workflow references one of these, the node auto-migrates.
DEPRECATED_MODELS: dict[str, str] = {
    "veo-3.1-generate-preview": "veo-3.1-generate-001",
    "veo-3.1-fast-generate-preview": "veo-3.1-fast-generate-001",
    "veo-3.0-generate-001": "veo-3.1-generate-001",
    "veo-2.0-generate-001": "veo-3.1-generate-001",
}
```

**2단계: `__init__`에 숨겨진 ParameterMessage 추가**

UI에서 모델 선택기 근처에 나타나도록 모델 파라미터 뒤에 배치하세요. `hide=True`는 필요할 때까지 보이지 않게 합니다. `on_click`이 있는 `Button` 트레이트는 사용자에게 "Dismiss" 버튼을 제공합니다.

```python
def __init__(self, **kwargs):
    super().__init__(**kwargs)

    # ... model parameter added above ...

    # Hidden deprecation notice — shown when a deprecated model is detected
    self.add_node_element(
        ParameterMessage(
            name="model_deprecation_notice",
            title="Model Deprecation Notice",
            variant="info",
            value="",
            traits={
                Button(
                    full_width=True,
                    on_click=lambda _, __: self.hide_message_by_name("model_deprecation_notice"),
                )
            },
            button_text="Dismiss",
            hide=True,
        )
    )
```

**3단계: `before_value_set`을 구현하여 지원 중단된 모델 가로채기**

`before_value_set`은 파라미터의 값이 적용되기 전에 실행됩니다. `after_value_set`(및 모델 값에 의존하는 모든 로직)이 대체 값을 보게 되므로, 지원 중단된 모델을 대체 모델로 바꾸기에 적합한 위치입니다.

```python
def before_value_set(self, parameter: Parameter, value: Any) -> Any:
    """Auto-migrate deprecated models and show a deprecation notice."""
    if parameter.name == "model" and value in DEPRECATED_MODELS:
        replacement = DEPRECATED_MODELS[value]
        message = self.get_message_by_name_or_element_id("model_deprecation_notice")
        if message is not None:
            message.value = (
                f"The '{value}' model has been deprecated. "
                f"The model has been updated to '{replacement}'. "
                "Please save your workflow to apply this change."
            )
            self.show_message_by_name("model_deprecation_notice")
        value = replacement

    return super().before_value_set(parameter, value)
```

**4단계: 사용자가 유효한 모델을 선택하면 알림 숨기기**

`after_value_set`에서 현재 모델이 지원 중단되지 않았다면 배너를 닫습니다. 이는 마이그레이션 후 사용자가 직접 다른 모델을 선택하는 경우를 처리합니다.

```python
def after_value_set(self, parameter: Parameter, value: Any) -> None:
    if parameter.name == "model":
        # ... model-specific logic (update duration choices, etc.) ...
        if value not in DEPRECATED_MODELS:
            self.hide_message_by_name("model_deprecation_notice")

    return super().after_value_set(parameter, value)
```

**전체 동작 방식:**

1. 사용자가 `"veo-3.1-generate-preview"`로 저장된 워크플로우를 엽니다.
1. 프레임워크가 저장된 값으로 `before_value_set`을 호출합니다.
1. 훅이 `DEPRECATED_MODELS`에서 해당 값을 감지하고 `"veo-3.1-generate-001"`로 바꾼 뒤 정보 배너를 표시합니다.
1. `after_value_set`이 대체 값으로 실행됩니다. 유효한 GA 모델을 보게 되므로 모델 의존적 UI 업데이트(길이 선택지, 파라미터 표시 여부 등)가 올바르게 동작합니다.
1. 사용자에게 배너가 표시됩니다: *"The 'veo-3.1-generate-preview' model has been deprecated. The model has been updated to 'veo-3.1-generate-001'. Please save your workflow to apply this change."*
1. 사용자는 배너를 닫을 수 있으며, 다음에 유효한 모델을 선택하면 배너가 자동으로 숨겨집니다.

**사용된 주요 API 메서드:**

| 메서드                                         | 용도                                              |
| ---------------------------------------------- | ------------------------------------------------- |
| `self.add_node_element(ParameterMessage(...))` | 노드에 메시지 요소를 추가합니다                   |
| `self.get_message_by_name_or_element_id(name)` | 값을 업데이트하기 위해 메시지 요소를 가져옵니다   |
| `self.show_message_by_name(name)`              | 숨겨진 메시지를 표시합니다                        |
| `self.hide_message_by_name(name)`              | 메시지를 다시 숨깁니다                            |

**참조 구현:**

- `griptape_nodes_library/config/prompt/griptape_cloud_prompt.py`의 `GriptapeCloudPrompt` (표준 라이브러리)
- `griptape-nodes-library-googleai` 외부 라이브러리의 `VeoVideoGenerator`, `VeoImageToVideoGenerator`, `VeoTextToVideoWithRef`

### API 통합을 위한 향상된 디버그 로깅 (Enhanced Debug Logging for API Integration) {: #enhanced-debug-logging-for-api-integration }

외부 API와 통합하는 노드에는 문제를 빠르게 진단할 수 있도록 포괄적인 디버그 로깅을 구현하세요.

```python
# Task Submission - Log full response
def _submit_task(self, params: dict, headers: dict) -> dict:
    response = requests.post(API_URL, json=payload, headers=headers)
    response.raise_for_status()

    response_data = response.json()
    self._log(f"Task submission response: {json.dumps(response_data, indent=2)}")
    return response_data


# Payload Sizes - Log data sizes before sending
def _log_request(self, payload: dict) -> None:
    if "first_frame_image" in payload:
        img_len = len(payload.get("first_frame_image", ""))
        self._log(f"first_frame_image data length: {img_len} chars (~{img_len / 1024:.1f}KB)")

    if "last_frame_image" in payload:
        img_len = len(payload.get("last_frame_image", ""))
        self._log(f"last_frame_image data length: {img_len} chars (~{img_len / 1024:.1f}KB)")


# Error Responses - Log full API error details
def _poll_for_completion(self, task_id: str, headers: dict) -> str:
    status_data = response.json()
    status = status_data.get("status")

    if status == "Fail":
        # Log complete error response for debugging
        self._log(f"Full API error response: {json.dumps(status_data, indent=2)}")
        error_msg = status_data.get("error_message", "Unknown error")
        raise RuntimeError(f"Task failed: {error_msg}")


# Processing Paths - Log which code path is executed
def _get_image_data(self, image_artifact) -> str:
    if isinstance(image_artifact, ImageUrlArtifact):
        if url.startswith("http://localhost"):
            self._log(f"Converting localhost URL to base64: {url[:100]}...")
        else:
            self._log(f"Using public URL: {url[:100]}...")
    elif isinstance(image_artifact, ImageArtifact):
        if hasattr(image_artifact, "base64"):
            self._log(f"Using ImageArtifact.base64 with mime_type: {mime_type}")
        else:
            self._log("Falling back to manual base64 encoding")
```

**로그로 남길 항목:**

- **전체 API 응답** (제출, 폴링, 가져오기)
- **페이로드 크기** (특히 base64 데이터)
- **처리 경로** (어떤 코드 분기가 실행되는지)
- 사용 중인 **모델/파라미터 조합**
- **오류 상세** (API의 전체 오류 응답)

**이점:**

- 실패가 발생하는 위치를 빠르게 파악
- 어떤 데이터가 전송되는지 이해
- 어떤 코드 경로가 실행되는지 추적
- 정확한 API 오류 메시지와 코드 확인
- 문제를 재현하지 않고도 디버깅

### API 문서 검증 (API Documentation Verification) {: #api-documentation-verification }

**중요한 모범 사례:** API 사양은 항상 문서에서 직접 확인하세요.

**피해야 할 흔한 함정:**

1. **모델 이름**: 대소문자를 정확히 확인하세요(`video-01`이 아니라 `MiniMax-Hailuo-02`)
1. **엔드포인트**: 정확한 URL을 확인하세요(`/v1/video_generation/{id}`가 아니라 `/v1/query/video_generation`)
1. **파라미터**: 쿼리 파라미터인지 경로 파라미터인지 확인하세요
1. **응답 구조**: 정확한 필드 이름을 확인하세요(`file_id` 대 `file_list`)
1. **폴링 간격**: API가 권장하는 값을 사용하세요

**예: 올바른 폴링과 잘못된 폴링:**

```python
# ✅ CORRECT: Query parameter
response = requests.get("https://api.example.com/v1/query/task", params={"task_id": task_id})

# ❌ INCORRECT: Path parameter (unless API specifies this)
response = requests.get(f"https://api.example.com/v1/query/task/{task_id}")
```

**문서에 접근할 수 없을 때:**

- 웹 페이지(예: JavaScript 중심 문서)에 접근할 수 없음을 명시적으로 밝히세요
- 사용자에게 관련 문서 섹션을 제공해 달라고 요청하세요
- 검증 없이 API 패턴을 가정하거나 추측하지 마세요
- 코드 샘플이 제공되면 구현을 업데이트하세요
