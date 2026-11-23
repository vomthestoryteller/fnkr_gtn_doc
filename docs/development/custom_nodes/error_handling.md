# 모범 사례와 오류 처리 (Best Practices and Error Handling) {: #best-practices-and-error-handling }

프로덕션 수준 노드를 위한 일반적인 모범 사례를 다룹니다: 시크릿, 임포트, 코드 품질, 오류 처리, 검증, 로깅.

## 모범 사례 (Best Practices) {: #best-practices }

### 핵심 원칙 (Core Principles) {: #core-principles }

- **설명적인 이름과 툴팁**
- **검증기(validator)를 활용한 견고한 오류 처리**
- **노드당 단일 책임**
- **API 키와 시크릿에는 `SecretsManager` 사용**
- **모든 의존성을 모듈 수준에서 임포트**
- **멱등(idempotent)한 process 메서드**

### 시크릿 관리 (Secrets Management) {: #secrets-management }

시크릿은 `GetSecretValueRequest`로 읽으세요.

```python
from griptape_nodes.retained_mode.events.secrets_events import (
    GetSecretValueRequest,
    GetSecretValueResultSuccess,
)
from griptape_nodes.retained_mode.griptape_nodes import GriptapeNodes


class MyNode(DataNode):
    SERVICE_NAME = "MyService"
    API_KEY_NAME = "MY_SERVICE_API_KEY"

    def _validate_api_key(self) -> str:
        result = GriptapeNodes.handle_request(GetSecretValueRequest(key=self.API_KEY_NAME))
        if not isinstance(result, GetSecretValueResultSuccess) or not result.value:
            raise ValueError(f"Missing {self.API_KEY_NAME}")
        return result.value
```

**핵심 사항:**

- 함수 안이 아니라 모듈 수준에서 임포트하세요
- `GriptapeNodes.SecretsManager()` 대신 요청을 사용하세요. 매니저 접근자는
    **노드가 워커에서 실행되는 동안 거부됩니다**. 이와 같은 헬퍼는 `process`(워커 안)와
    검증(오케스트레이터 안) 양쪽에서 호출될 수 있으므로, 매니저 방식은 한쪽 호출자에서는
    동작하고 다른 쪽에서는 예외를 일으킵니다. 요청 방식은 양쪽 모두에서 올바르게 동작합니다.
- 일관성을 위해 `API_KEY_NAME`을 클래스 상수로 정의하세요
- 시크릿을 사용하기 전에 항상 존재하는지 검증하세요

### 파라미터 페이로드 크기 (Parameter Payload Size) {: #parameter-payload-size }

파라미터 값은 두 곳에 통째로 포함될 수 있습니다.

- **저장된 워크플로우 파일.** 워크플로우 직렬화기는 고유한 파라미터 값을 크기 제한 없이 저장되는 `.py` 파일에 인라인으로 씁니다. 값이 가진 Python 상태가 무엇이든 전부 기록됩니다.
- **WebSocket 이벤트.** 요청/응답 이벤트로 전달되는 파라미터 값은 직렬화되어 연결된 모든 클라이언트(에디터 UI, MCP 서버)에 전송됩니다.

두 경로 모두 값의 크기를 먼저 확인하지 않으므로, 기본적으로 큰 값은 저장된 워크플로우 파일과 연결된 모든 클라이언트로 가는 트래픽을 모두 부풀립니다. 노드의 기반 API가 허용하는 한, 큰 바이너리 데이터(이미지, 오디오, 비디오, 3D 에셋, 모델 가중치)는 바이트를 인라인으로 넣지 말고 파일 경로나 URL 같은 참조로 저장하세요.

`Parameter(serializable=False)`([파라미터 속성](parameters.md#parameter-attributes) 참조)는 **첫 번째 경로만** 다룹니다. 값이 저장된 워크플로우 파일에 들어가지 않게 하므로, 드라이버, 파일 핸들, 큰 임시 버퍼처럼 절대 저장되면 안 되는 값에 알맞은 선택입니다. 하지만 두 번째 경로에는 영향이 없어서 값은 여전히 연결된 모든 클라이언트로 전송됩니다. WebSocket 경로를 파라미터별로 제외하는 방법은 없으므로, 값을 작게 유지하는 것이 유일한 수단입니다. 출력에서는 같은 선언이 추가로 값을 그것을 만든 프로세스에 보관하고, 워커 프로세스 경계를 넘을 때는 키만 보냅니다. [직렬화할 수 없는 값 전달하기](passing_unserializable_values.md)를 참조하세요.

!!! warning "파라미터 값을 작게 유지하세요"

    `griptape.artifacts.BlobArtifact`는 원시 바이트를 저장하고, `ImageArtifact` / `AudioArtifact`는 둘 다 이것의 하위 클래스입니다. 따라서 이런 타입을 파라미터 타입으로 쓰는 노드는 바이트 페이로드 전체를 연결된 모든 클라이언트로 보내고, 파라미터를 `serializable=False`로 선언하지 않으면 저장된 워크플로우에도 기록합니다. 대신 `ImageUrlArtifact` / `AudioUrlArtifact`를 사용하세요(`ParameterImage` / `ParameterAudio` 헬퍼 클래스가 이를 강제합니다. [파라미터](parameters.md#parameterimage-recommended-for-image-parameters) 참조). 이 타입은 가리키는 파일이 아무리 커도 짧은 URL 문자열만 보관합니다.

    원시 바이트는 `BlobArtifact`와 그 하위 클래스에만 있는 것이 아닙니다. `ThreeDArtifact`도 바이트를 보관합니다(다만 바이트를 WebSocket으로 보내지는 않습니다). 타입 이름이 안전해 보이는지가 아니라, 파라미터가 실제로 보관할 값의 크기로 판단하세요.

### 임포트 모범 사례 (Import Best Practices) {: #import-best-practices }

**의존성은 항상 함수 안이 아니라 모듈 수준에서 임포트하세요.**

❌ **나쁜 예** - 조건부/지연 임포트:

```python
def _get_image_data(self, image_artifact):
    try:
        from PIL import Image  # Don't do this
        from io import BytesIO
        img = Image.open(BytesIO(image_bytes))
```

✅ **좋은 예** - 모듈 수준 임포트:

```python
# At top of file
from PIL import Image
from io import BytesIO


def _get_image_data(self, image_artifact):
    img = Image.open(BytesIO(image_bytes))
```

**왜 그럴까요?**

- 의존성이 명확하게 드러납니다
- 파일 곳곳에서 중복 임포트를 피할 수 있습니다
- Python 모범 사례(PEP 8)를 따릅니다
- 누락된 의존성을 일찍 발견하기 쉽습니다
- IDE 지원과 코드 자동 완성이 더 좋습니다

**예외**: 설치되어 있지 않을 수도 있는 진정한 선택적 의존성에만 조건부 임포트를 사용하세요.

```python
def process(self) -> None:
    try:
        from huggingface_hub import HfApi
    except ImportError:
        error_msg = "huggingface_hub library not installed"
        self.parameter_output_values["output"] = None
        raise ImportError(error_msg)
```

### 임포트 구성 (Import Organization) {: #import-organization }

표준 순서로 임포트를 구성하고 그룹 사이에 빈 줄을 두세요.

```python
# Standard library imports
import base64
import logging
from typing import Any

# Third-party imports
import requests
from PIL import Image

# Local/Griptape imports
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape_nodes.exe_types.node_types import DataNode
from griptape_nodes.retained_mode.griptape_nodes import GriptapeNodes
```

### 서드파티 라이브러리의 타입 검사 (Type Checking for Third-Party Libraries) {: #type-checking-for-third-party-libraries }

서드파티 라이브러리를 임포트할 때 타입 검사 오류가 발생할 수 있습니다. 상황에 맞는 `type: ignore` 주석을 사용하세요.

#### 시나리오 1: 라이브러리는 설치되어 있지만 타입 스텁이 없음 (Scenario 1: Library Installed but Missing Type Stubs) {: #scenario-1-library-installed-but-missing-type-stubs }

설치되어 있지만 타입 어노테이션이 없는 라이브러리(`sklearn`, `ultralytics`, `supervision` 등)의 경우:

```python
# ✅ Library exists but has no type stubs
from sklearn.cluster import KMeans  # type: ignore[import-untyped]
from ultralytics import YOLO  # type: ignore[import-untyped]
from supervision import Detections  # type: ignore[import-untyped]
```

#### 시나리오 2: CI 타입 검사 환경에 라이브러리가 설치되어 있지 않음 (Scenario 2: Library Not Installed in CI Type Checking Environment) {: #scenario-2-library-not-installed-in-ci-type-checking-environment }

런타임 의존성이지만 CI 타입 검사 환경에는 설치되어 있지 않은 라이브러리(`color-matcher`, 특수 처리 라이브러리 등)의 경우:

```python
# ✅ Library not installed in type checking environment
from color_matcher import ColorMatcher  # type: ignore[reportMissingImports]
from color_matcher.normalizations import norm_img_to_uint8  # type: ignore[reportMissingImports]
```

#### 어떤 것을 언제 사용할까 (When to Use Which) {: #when-to-use-which }

| 오류 유형              | 주석                                   | 사용 시점                        |
| ---------------------- | -------------------------------------- | -------------------------------- |
| `import-untyped`       | `# type: ignore[import-untyped]`       | 라이브러리 설치됨, 타입 스텁 없음 |
| `reportMissingImports` | `# type: ignore[reportMissingImports]` | 라이브러리가 CI 환경에 없음      |

**일반 지침:**

- 둘 다 가능하다면 `import-untyped`가 더 정확하므로 권장됩니다
- 타입 검사 중에 라이브러리를 사용할 수 없다면 `reportMissingImports`가 필요합니다
- 실제로 어떤 오류가 나는지는 CI 로그에서 확인하세요

### 함수 파라미터 관리 (Function Parameter Management) {: #function-parameter-management }

데이터클래스를 사용해 함수 인자 수를 적게(6개 미만) 유지하세요.

❌ **나쁜 예** - 파라미터가 너무 많음:

```python
def process_bbox(self, x: int, y: int, width: int, height: int,
                 dilation_percent: float, img_width: int, img_height: int):
    # Process bounding box
```

✅ **좋은 예** - 데이터클래스 사용:

```python
from dataclasses import dataclass

@dataclass
class BoundingBox:
    x: int
    y: int
    width: int
    height: int
    dilation_percent: float
    img_width: int
    img_height: int

def process_bbox(self, bbox: BoundingBox):
    # Process bounding box using bbox.x, bbox.y, etc.
```

**이점:**

- 가독성 향상
- 타입 안전성
- 유지보수 용이
- 코드 자체가 문서 역할

### 코드 품질 (Code Quality) {: #code-quality }

**추가 린팅 모범 사례:**

- 모든 줄(빈 줄 포함)에서 후행 공백을 제거하세요
- 일관된 들여쓰기를 사용하세요(공백만, 탭 금지)
- 가능하면 줄 길이를 120자 미만으로 유지하세요
- 설명적인 변수 이름을 사용하세요
- 불필요한 Python 패키징 뼈대를 추가하지 마세요. `__init__.py` 파일은 실제로 패키지를 원할 때(또는 선택한 패키징 방식에 필요할 때)만 만드세요.

#### 커밋 전 검사 (필수) (Pre-commit checks (required)) {: #pre-commit-checks-required }

`griptape-nodes`에 커밋하기 전에 포매팅과 검사를 실행하고 오류를 모두 수정하세요.

```bash
make format
make check/lint
make check/types
```

#### 노드 문서와 내비게이션 (Node docs + navigation) {: #node-docs-navigation }

코어 라이브러리에 새 노드를 추가할 때는 노드 레퍼런스 문서도 함께 추가하세요.

- 문서 페이지 생성 위치: `docs/nodes/<category>/<node>.md`
- `mkdocs.yml`의 `nav -> Nodes Reference -> <Category>` 아래에 추가

#### 흔한 함정 (Common gotchas) {: #common-gotchas }

- 저장소 전체 린트/타입 검사는 **추적되지 않는(untracked)** 파일에서도 문제를 찾아낼 수 있습니다. 검사를 실행하거나 PR을 준비할 때는 저장소에 추적되지 않는 폴더/파일(예: 복사해 둔 임시 폴더)을 남겨 두지 마세요.
- ruff가 함수 복잡도(예: `C901`, `PLR0912`)를 지적하면 억제하기보다 더 작은 헬퍼로 리팩터링하는 쪽을 택하세요.
- **`parent_container_name` ≠ `parent_element_name`**: 이 두 `Parameter` 속성은 비슷해 보이지만 용도가 완전히 다릅니다. `parent_container_name`은 `ParameterContainer`(리스트/딕셔너리 소유 관계)용이고, `parent_element_name`은 `ParameterGroup`(UI 그룹화)용입니다. 둘을 혼동하면 파라미터가 노드 루트에 놓이고, 실행 사이의 정리가 건너뛰어지며, 저장/다시 불러오기 때 조용히 사라집니다. 둘의 차이는 [컨테이너](parameters.md#containers) 섹션에서 자세히 설명합니다.

## 프로덕션 오류 처리 (Production Error Handling) {: #production-error-handling }

### 오류 메시지 작성하기 (Writing Error Messages) {: #writing-error-messages }

노드가 실패하면 에디터는 메시지 옆에 노드 이름과 예외 타입을 표시합니다.
아티스트를 위해 메시지를 작성하고, 에디터가 이미 보여 주는 내용은 빼세요.

- **노드 이름으로 시작하지 마세요.** 에디터는 어느 노드가 실패했는지 알고 있습니다. 엔진이
    맨 앞의 `"{self.name}: "`를 대신 제거해 주지만, 새 코드에서는 추가하지 마세요.
- **무엇이 잘못됐는지, 어떻게 해야 하는지 알려 주세요.** "Invalid input."보다
    "Image is required for editing. Connect an image to 'Input Image'."가 더 좋습니다.
- **제공자의 응답을 메시지에 그대로 붙여 넣지 마세요.** 덤프한 딕셔너리는 이유를 묻어 버립니다.
    대신 `NodeError`로 첨부하세요(아래 참조).

❌ **나쁜 예** - 이름 접두사와 덤프된 응답:

```python
raise RuntimeError(f"{self.name}: Processing failed.\n\nFull API response:\n{response_json}")
```

✅ **좋은 예** - 메시지에는 이유를 담고 나머지는 첨부한 `NodeError`:

```python
from griptape_nodes.exe_types.core_types import NodeError, NodeErrorLink

raise NodeError(
    f"Processing failed: {response_json['status_detail']['details']}",
    fields={"generation_id": response_json["generation_id"]},
    response=response_json,
)
```

`NodeError`는 선택적 키워드 인자 세 개를 받습니다. 에디터는 각각을 오류 패널의 별도 위치에 표시합니다.

| 인자       | 용도                                                                                                                   | 제한                                                                                                     |
| ---------- | ---------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `fields`   | 사용자가 지원팀에 알려야 할 수 있는 레이블이 붙은 값(예: 요청 ID).                                                     | 텍스트 또는 숫자 값.                                                                                     |
| `response` | 제공자의 응답 본문. 필요할 때 세부 정보를 확인할 수 있습니다.                                                          | 본문만 가능하며 헤더는 불가. 16KB를 넘으면 긴 문자열이 잘립니다. 그래도 너무 크거나 JSON이 아니면 버려집니다. |
| `links`    | `NodeErrorLink(label=..., url=...)`. 실패를 설명하는 페이지, 또는 사용자가 문제를 해결할 수 있는 에디터 내 위치.        | 최대 3개. `http`, `https`, 또는 에디터 내 위치를 가리키는 `#`. 레이블은 최대 80자.                       |

```python
raise NodeError(
    "Image format 'image/heic' is not supported.",
    links=[
        NodeErrorLink(label="Supported image formats", url="https://docs.griptapenodes.com/nodes/load-image#formats")
    ],
)
```

제한을 넘은 항목은 버려지고, 오류의 나머지는 계속 에디터에 전달됩니다. `NodeError`는
노드가 워커에서 실행될 때도 똑같이 동작합니다. 다른 예외 타입도 여전히 동작하며 메시지와
타입이 표시되지만, 에디터는 `NodeError`에서만 `fields`, `response`, `links`를 읽습니다.

#### 제공자 호출용 헬퍼 (Helpers for provider calls) {: #helpers-for-provider-calls }

`NodeError`에는 모든 제공자 호출이 공통으로 겪는 각 실패 유형을 위한 생성자가 있습니다.
직접 헬퍼를 작성하는 대신 이것을 사용하세요.

| 헬퍼                                                   | 사용 시점                                                                                |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| `NodeError.from_missing_secret(name, key_url=...)`     | API 키가 설정되지 않았을 때. 설정(Settings)의 해당 시크릿으로 연결하는 링크를 포함합니다. |
| `NodeError.from_http_response(response, provider=...)` | 노드가 사용할 수 없는 응답이 돌아왔을 때. `requests` 또는 `httpx` 응답을 받습니다.       |
| `NodeError.from_request_exception(e, provider=...)`    | 호출에서 예외가 발생했을 때. 응답이 있는 예외, 타임아웃, 연결 실패를 처리합니다.         |
| `NodeErrorLink.from_secret(name, label)`               | 직접 메시지를 작성하면서 "설정에서 이 시크릿 열기" 링크를 넣고 싶을 때.                  |

```python
def validate_before_node_run(self) -> list[Exception] | None:
    if not self._api_key():
        return [NodeError.from_missing_secret("ACME_API_KEY", key_url="https://acme.example/keys")]
    return None


try:
    response = requests.post(url, json=payload, timeout=60)
    response.raise_for_status()
except requests.RequestException as e:
    raise NodeError.from_request_exception(e, provider="Acme", secret_name="ACME_API_KEY") from e
```

`from_http_response`는 상태 코드, 요청 ID(헤더 또는 본문에서 가져옴), 오류 코드를 `fields`에
담고, JSON 본문을 `response`로 첨부합니다. 본문이 JSON이 아니면 텍스트의 앞부분을 첨부합니다.
본문에 제공자 자신의 설명이 있으면 그것이 메시지가 되며, 검증 문제 목록도 포함됩니다.
그렇지 않으면 상태에 맞는 평이한 문장이 됩니다. 401 또는 403은 키가 거부되었다고 알려 주고,
`secret_name`을 지정하면 "Update the API key" 링크를 포함합니다. 사용자가 알려야 할 수 있는
다른 정보는 `fields={"job_id": ...}`로 전달하세요. 2xx 응답의 본문이 JSON이 아닌 경우에도
연결 실패로 보고되지 않도록 `from_http_response`를 호출하세요.

#### 흔한 실패 (Common failures) {: #common-failures }

- **서비스 호출에서 예외가 발생합니다.** SDK 자체의 예외를 잡아서
    `raise NodeError(...) from e`로 다시 발생시키세요. `from e`는 로그에 원래 트레이스백을
    유지합니다. 제공자의 설명을 메시지로 사용하고, 상태 코드와 요청 ID는 `fields`에 넣으세요.
- **필요한 API 키가 없습니다.** `validate_before_node_run`에서 확인해 노드가 시작되기 전에
    실패하게 하세요. 정확한 키 이름을 밝히고 **Settings → API Keys & Secrets**에서 추가하라고
    알려 주세요. 검증 예외도 `NodeError`일 수 있으므로 링크를 담을 수 있습니다. `#`로 시작하는
    링크는 에디터 내 위치를 열어 주므로 사용자가 곧바로 키로 이동할 수 있습니다.
    `NodeErrorLink(label="Add the API key", url=f"#settings-secrets?filter={quote(API_KEY_NAME)}")`
    (`quote`는 `urllib.parse`에서 가져옵니다). 어떤 `#` 링크를 열지는 에디터가 결정하며,
    어딘가로 이동하는 링크만 따라가고 무언가를 변경하는 링크는 절대 따라가지 않습니다.
- **폴링이 포기됩니다.** 노드가 얼마나 오래 기다렸는지와 다음에 무엇을 해야 하는지 알려 주세요.
    사용자가 나중에 확인할 수 있도록 작업 또는 생성 ID를 `fields`에 넣으세요.
- **응답에 이미지 데이터가 들어 있습니다.** 그대로 첨부하세요. 16KB를 넘는 응답은 엔진이
    줄입니다. base64 데이터는 그 길이로 대체되고 2000자를 넘는 문자열은 잘립니다. 그래도
    너무 클 때만 버려집니다.
- **사용자가 "Stop"을 클릭합니다.** 이것은 실패가 아니므로 실패로 보고하지 마세요.
    `asyncio.CancelledError`나 `BaseException`을 잡지 마세요. `except Exception`은
    취소를 통과시킵니다.

에디터에서 각 실패 유형을 직접 보려면
[example_node_error_node.py](example_node_error_node.py)를 샌드박스 라이브러리 폴더에 복사하고,
노드를 플로우에 추가한 다음 "Failure"를 선택해 실행하세요. 실패한 제공자 작업, 거부된 HTTP
요청, 지원되지 않는 입력, 누락된 API 키, 평범한 `KeyError`, 검증 문제를 다룹니다.

### 포괄적인 검증 (Comprehensive Validation) {: #comprehensive-validation }

복잡한 검증에는 `validate_before_node_run()`을 사용하세요.

```python
def validate_before_node_run(self) -> list[Exception] | None:
    """Validate parameters before running the node."""
    exceptions = []

    model = self.get_parameter_value("model")
    if model == "advanced":
        images = self.get_parameter_list_value("images") or []
        if len(images) > MAX_IMAGES:
            exceptions.append(ValueError(f"Maximum {MAX_IMAGES} images allowed, got {len(images)}"))

    return exceptions if exceptions else None
```

### 연결 검증 패턴 (Connection Validation Patterns) {: #connection-validation-patterns }

여러 연결 요구 사항이 있는 복잡한 노드의 경우:

```python
def _validate_iterative_connections(self) -> list[Exception]:
    """Validate that all required connections are properly established."""
    errors = []
    node_type = self._get_base_node_type_name()

    # Check if exec_out has outgoing connections
    if not _outgoing_connection_exists(self.name, self.exec_out.name):
        errors.append(
            Exception(
                "Missing required connection from 'On Each Item'. "
                f"REQUIRED ACTION: Connect {node_type} Start to interior loop nodes. "
                "The start node must connect to other nodes to execute the loop body."
            )
        )

    # Check if loop has outgoing connection to End
    if self.end_node is None:
        errors.append(
            Exception(
                "Missing required tethering connection. "
                f"REQUIRED ACTION: Connect {node_type} Start 'Loop End Node' to {node_type} End 'Loop Start Node'. "
                "This establishes the explicit relationship between start and end nodes."
            )
        )

    return errors
```

**모범 사례**: 어떤 연결이 빠졌고 어떻게 고쳐야 하는지 사용자에게 정확히 알려 주는, 자세하고 실행 가능한 오류 메시지를 제공하세요. 에디터는 반환된 각 예외를 한 줄씩 나열하므로, 문제를 하나의 메시지로 합치지 말고 문제당 예외 하나씩 반환하세요.

### 안전한 기본값 패턴 (Safe Defaults Pattern) {: #safe-defaults-pattern }

예외를 발생시키기 전에 항상 안전한 기본값을 설정하세요.

```python
def _set_safe_defaults(self) -> None:
    """Set safe default values for all outputs."""
    self.parameter_output_values["result"] = None
    self.parameter_output_values["status"] = "error"
    self.parameter_output_values["count"] = 0


def process(self) -> None:
    try:
        # Processing logic
        result = process_data()
        self.parameter_output_values["result"] = result
    except Exception as e:
        self._set_safe_defaults()
        raise RuntimeError(f"Processing failed: {str(e)}") from e
```

### URL 구성 (URL Construction) {: #url-construction }

안전한 URL 구성에는 `urllib.parse.urljoin()`을 사용하세요.

```python
from urllib.parse import urljoin
import os


def __init__(self, **kwargs):
    super().__init__(**kwargs)

    # Safe URL construction
    base = os.getenv("API_BASE_URL", "https://api.example.com")
    base_slash = base if base.endswith("/") else base + "/"
    api_base = urljoin(base_slash, "api/")
    self._endpoint = urljoin(api_base, "v1/process/")
```

## 로깅 모범 사례 (Logging Best Practices) {: #logging-best-practices }

### 안전한 로깅 패턴 (Safe Logging Pattern) {: #safe-logging-pattern }

로깅 실패가 실행을 중단시키지 않도록 하세요.

```python
from contextlib import suppress
import logging

logger = logging.getLogger(__name__)


def _log(self, message: str) -> None:
    """Safe logging with exception suppression."""
    with suppress(Exception):
        logger.info(message)
```

### 요청 정제 (Request Sanitization) {: #request-sanitization }

로그에서 민감한 데이터를 정제하세요.

```python
from copy import deepcopy
import json

PROMPT_TRUNCATE_LENGTH = 100


def _log_request(self, payload: dict[str, Any]) -> None:
    """Log request with sanitized sensitive data."""
    with suppress(Exception):
        sanitized_payload = deepcopy(payload)

        # Truncate long prompts
        prompt = sanitized_payload.get("prompt", "")
        if len(prompt) > PROMPT_TRUNCATE_LENGTH:
            sanitized_payload["prompt"] = prompt[:PROMPT_TRUNCATE_LENGTH] + "..."

        # Redact base64 image data
        if "image" in sanitized_payload:
            image_data = sanitized_payload["image"]
            if isinstance(image_data, str) and image_data.startswith("data:image/"):
                parts = image_data.split(",", 1)
                header = parts[0] if parts else "data:image/"
                b64_len = len(parts[1]) if len(parts) > 1 else 0
                sanitized_payload["image"] = f"{header},<base64 data length={b64_len}>"

        self._log(f"Request: {json.dumps(sanitized_payload, indent=2)}")
```
