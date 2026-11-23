# 노드 개발 시작하기 (Getting Started with Node Development) {: #getting-started-with-node-development }

!!! tip "AI 어시스턴트 및 코딩 에이전트를 위한 안내"

    이 가이드는 AI 코딩 어시스턴트를 위해 후처리된 마크다운으로 제공됩니다. 사이트는 기계 판독이 가능한 전체 인터페이스를 제공합니다. 색인은 [에이전트용 안내](../../for_agents.md)를 참조하세요.

    - **시작하기** (현재 페이지): [Markdown](https://docs.griptapenodes.com/en/stable/development/custom_nodes/getting_started/index.md)
    - **개요**: [Markdown](https://docs.griptapenodes.com/en/stable/development/custom_nodes/index.md)
    - **예제 코드**: [Python 예제 보기](https://raw.githubusercontent.com/griptape-ai/griptape-nodes/main/docs/development/custom_nodes/example_control_node.py)

    **사용법:** AI 어시스턴트에게 다음과 같은 지시와 함께 위 URL을 알려 주세요.
    `"Read this node development guide: [URL] and help me build a custom node"`

이 페이지는 **Griptape Nodes 생태계가 처음인** 개발자가 자신 있게 커스텀 노드를 만들 수 있도록 돕습니다.

이 섹션의 나머지 문서에 있는 더 깊고 포괄적인 기술 자료로 들어가는 초보자용 "입구"입니다. 전체 레퍼런스 페이지 지도는 [개요](index.md)를 참조하세요.

## 코드를 작성하기 전에 머릿속으로 그려 볼 것 (What you'll build (mentally) before you write code) {: #what-youll-build-mentally-before-you-write-code }

큰 그림은 다음과 같습니다.

- **노드 (Node)** 는 **파라미터**(입력/출력/속성)와 `process()` 메서드를 정의하는 Python 클래스입니다.
- **워크플로우 (플로우, Flow)** 는 파라미터로 연결된 노드의 그래프입니다.
- 파라미터는 두 가지 역할을 모두 합니다.
    - **UI 요소** (사용자가 보고, 편집하고, 연결하는 대상)
    - **타입 검사가 적용되는 연결 지점** (무엇이 무엇에 연결될 수 있는지)

### 알맞은 기본 노드 타입 선택하기 (Choose the right base node type) {: #choose-the-right-base-node-type }

- **`DataNode`**: 노드가 데이터를 처리하고 실행 분기가 필요 없을 때 사용합니다.
- **`ControlNode`**: 노드에 명시적인 실행 흐름(control in/out)이 필요할 때 사용합니다.
- **`SuccessFailureNode`**: 성공과 실패에 대해 별도의 제어 흐름 출력을 원할 때 사용합니다.
- **반복 루프 노드**: 엔진의 루프 기본 요소는 `BaseIterativeStartNode` / `BaseIterativeEndNode`를 기반으로 만들어져 있습니다.

확신이 없다면 `DataNode`로 시작하고, 필요할 때만 `ControlNode`/루프 노드로 넘어가세요.

## 빠른 시작 (권장 경로) (Quick start (recommended path)) {: #quick-start-recommended-path }

Griptape 노드를 만들어 본 적이 없다면, 동작하는 노드까지 가는 가장 빠른 길은 다음과 같습니다.

- [라이브러리 템플릿 저장소](https://github.com/griptape-ai/griptape-nodes-library-template/)에서 시작하세요 ([개요](index.md#start-from-the-template-repository) 참조).
- 먼저 `DataNode` 하나만 만드세요 (제어 흐름 없이).
- 일반적인 타입에는 기본 제공 `Parameter*` 헬퍼 구성 요소를 우선 사용하세요.
- `validate_before_node_run()`으로 입력을 검증하세요.
- 시크릿이 필요하면 `GriptapeNodes.SecretsManager()` 대신 `GetSecretValueRequest`로 읽으세요.

## 첫 번째 노드 (최소 예제) (Your first node (minimal example)) {: #your-first-node-minimal-example }

만들 수 있는 가장 작은 유용한 노드입니다. 문자열을 읽고, 변환하고, 문자열을 내보냅니다.

```python
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape_nodes.exe_types.node_types import DataNode


class UppercaseText(DataNode):
    def __init__(self, **kwargs) -> None:
        # Always call the parent constructor so the engine can initialize
        # the node’s internal state and register the node context.
        super().__init__(**kwargs)

        # add_parameter(...) registers a Parameter with the node.
        # Parameters define:
        # - what users can configure (PROPERTY mode),
        # - what can be connected from other nodes (INPUT mode),
        # - what can be connected to other nodes (OUTPUT mode).
        self.add_parameter(
            Parameter(
                name="text",
                # A parameter's "type" is its primary data type in the engine.
                # It influences UI defaults and connection type checking.
                type="str",
                # input_types controls what types can connect INTO this parameter.
                # You can allow multiple incoming types if you need flexible wiring.
                input_types=["str"],
                # default_value is used when nothing is connected and the user
                # hasn't set a value in the UI.
                default_value="Hello Griptape Nodes",
                allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
                tooltip="Input text",
            )
        )

        self.add_parameter(
            Parameter(
                name="uppercased",
                type="str",
                output_type="str",
                allowed_modes={ParameterMode.OUTPUT},
                tooltip="Uppercased output",
            )
        )

    def process(self) -> None:
        # process() is called when the node executes in a flow.
        # Read inputs via get_parameter_value(...) and write outputs via parameter_output_values.
        text = self.get_parameter_value("text") or ""
        self.parameter_output_values["uppercased"] = text.upper()
```

### 진행하면서 테스트하기 (Test as you go) {: #test-as-you-go }

- 노드를 추가하거나 편집한 뒤 간단한 플로우에서 실행해 다음을 확인하세요.
    - 파라미터 UI가 올바르게 보입니다 (입력, 속성, 출력)
    - 출력 값이 UI에서 업데이트됩니다
    - 검증 오류 메시지가 실행 가능한 조치를 알려 줍니다

## 파라미터: 실용적인 모델 (Parameters: the practical model) {: #parameters-the-practical-model }

모든 파라미터는 세 가지 "모드"로 사용할 수 있습니다.

- **입력 (Input)**: 다른 노드의 연결을 받습니다
- **출력 (Output)**: 다른 노드로 연결을 제공합니다
- **속성 (Property)**: 노드 UI에서 사용자가 설정하는 값입니다

### 일반적인 경우에는 `Parameter*` 헬퍼 사용하기 (Use `Parameter*` helpers for common cases) {: #use-parameter-helpers-for-common-cases }

코어 엔진은 `griptape_nodes.exe_types.param_types.*` 아래에 다음과 같은 파라미터 헬퍼 구성 요소를 제공합니다.

- `ParameterString`, `ParameterInt`, `ParameterFloat`, `ParameterBool`
- `ParameterJson`, `ParameterDict`, `ParameterRange`
- `ParameterImage`, `ParameterAudio`, `ParameterVideo`, `Parameter3D`
- `ParameterButton`

이 헬퍼가 유용한 이유는 다음과 같습니다.

- 의도한 `type` / `output_type`과 일반적인 `ui_options`를 고정해 둡니다
- 값을 안전하게 변환하는 `accept_any=True`를 자주 지원합니다
- 여러 UI 옵션을 Python 프로퍼티로 노출해 런타임에 업데이트할 수 있습니다

빠른 참조가 필요하면 파라미터 레퍼런스의
[파라미터 헬퍼 구성 요소](parameters.md#parameter-helper-constructs-parameterstring-parameterint) 섹션을 참조하세요.

### 컨테이너: `ParameterList`와 `ParameterDictionary` (Containers: `ParameterList` and `ParameterDictionary`) {: #containers-parameterlist-and-parameterdictionary }

- **`ParameterList`**: 노드 UI에서 "같은 종류의 여러 항목"이 필요할 때 사용합니다.
    - 조회: `get_parameter_list_value()`는 중첩된 이터러블을 평탄화합니다.
    - 참고: 현재 구현은 거짓으로 평가되는 항목(예: `0`, `False`)을 버립니다. 이런 값을 보존하려면 `get_parameter_value()`를 사용해 직접 평탄화하세요.
- **`ParameterDictionary`**: UI에서 순서가 있는 키/값 항목이 필요할 때 사용합니다.

### 트레이트: UI 동작과 검증 (Traits: UI behaviors and validation) {: #traits-ui-behaviors-and-validation }

트레이트는 파라미터에 붙여 UI와 동작을 추가합니다.

자주 사용하는 트레이트는 다음과 같습니다.

- `Options(...)`: 드롭다운 (직렬화 안정성을 위해 선택지는 `ui_options`에 저장됩니다)
- `Slider(min_val, max_val)`: 슬라이더 UI + 범위 검증
- `FileSystemPicker(...)`: 파일/디렉터리 선택 UI (필터와 워크스페이스 제약 포함)

예시: 숫자 슬라이더 파라미터

```python
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape_nodes.traits.slider import Slider

self.add_parameter(
    Parameter(
        name="temperature",
        type="float",
        default_value=0.7,
        tooltip="Sampling temperature (higher = more random)",
        # This can be a pure PROPERTY, or INPUT+PROPERTY if you want to allow wiring.
        allowed_modes={ParameterMode.INPUT, ParameterMode.PROPERTY},
        # Common pattern in the codebase: attach traits inline via the `traits` argument.
        traits={Slider(min_val=0.0, max_val=2.0)},
    )
)
```

## 검증, 오류 처리, 사용자 경험 (Validation, error handling, and user experience) {: #validation-error-handling-and-user-experience }

초보자에게 좋은 기본 방침은 다음과 같습니다.

- 파라미터 검증에는 `validate_before_node_run()`을 사용하세요
- 실행 가능한 조치를 알려 주는 메시지로 일찍 실패하세요 (무엇을 연결하거나 설정해야 하는지 알려 주세요)
- 노드가 실패할 수 있지만 워크플로우는 계속 진행하고 싶다면 `SuccessFailureNode`를 사용하고 실패 경로를 명시적으로 연결하세요

문서에서 참고할 수 있는 예시입니다.

- 제어 흐름 개념과 상태 보고는 [Start Flow](../../nodes/execution/start_flow.md)와 [End Flow](../../nodes/execution/end_flow.md)를 참조하세요.

## 흔한 함정 (Common gotchas) {: #common-gotchas }

- **`get_parameter_list_value()`는 거짓으로 평가되는 항목을 버립니다**: 리스트에 `0`이나 `False`가 들어갈 수 있다면 `get_parameter_value()`를 사용해 직접 평탄화하세요.
- **`ui_options` 충돌**: `hide=...`와 `ui_options={"hide": ...}`를 함께 전달하면 `ui_options`의 값이 우선합니다.
- **시크릿**: API 키를 하드코딩하지 마세요. `GriptapeNodes.handle_request(GetSecretValueRequest(key=...))`를 사용하세요.

## 시크릿과 구성 (Secrets and configuration) {: #secrets-and-configuration }

노드에 API 키나 다른 시크릿이 필요할 때는 다음과 같이 합니다.

- 라이브러리 구성(`griptape_nodes_library.json`)에 시크릿을 등록하세요
- `GriptapeNodes.handle_request(GetSecretValueRequest(key="NAME"))`로 시크릿을 읽으세요.
    매니저 접근자는 노드가 워커에서 실행되는 동안 거부됩니다. 요청은 시크릿을 소유한
    엔진이 처리하므로 어느 프로세스에서든 동작합니다.

## 실제 예제를 찾을 수 있는 곳 (Where to look for real examples) {: #where-to-look-for-real-examples }

- **표준 라이브러리 노드**: `libraries/griptape_nodes_library/griptape_nodes_library/`
- **엔진 내부** (고급): `src/griptape_nodes/`

## 다음 단계 (Next steps) {: #next-steps }

- 더 깊은 기술 레퍼런스를 읽어 보세요: [파라미터](parameters.md), [실행과 라이프사이클](execution_and_lifecycle.md) 및 이 섹션의 나머지 페이지
- 표준 라이브러리의 노드 몇 개를 살펴보고 사용 사례에 맞는 패턴을 가져다 쓰세요
