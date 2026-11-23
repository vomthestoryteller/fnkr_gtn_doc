# 워커를 통한 노드 격리 (Node Isolation with Workers) {: #node-isolation-with-workers }

이 페이지는 라이브러리의 **노드 실행**을 전용 Python 서브프로세스에서 격리하는 방법을 다루는 운영 가이드입니다. 이렇게 하면 라이브러리가 고정한 의존성(`torch`, `transformers`, `diffusers`)이 다른 라이브러리의 의존성과 충돌하지 않습니다. 어떤 의존성이 격리가 필요할 만큼 무거운지는 사용자가 선언하고, 엔진이 그에 따라 실행을 라우팅합니다. 아티스트가 고르는 설정은 없습니다. 실행 경계에서 생기는 실수를 잡아내는 규칙 목록은 [엄격 모드 레퍼런스 (Strict Mode Reference)](strict_mode.md)를 참조하세요.

## 용어 (Vocabulary) {: #vocabulary }

이 페이지 전반에서 사용하는 용어입니다.

- **오케스트레이터 (Orchestrator)** — 메인 Griptape Nodes Python 프로세스입니다. 플로우 그래프, 연결, 파라미터 레지스트리, 설정, 시크릿을 소유합니다. 편집기는 오케스트레이터와 직접 통신합니다. **모든 라이브러리의 노드 클래스는 여기서 가져옵니다**(import). 사용자의 라이브러리도 마찬가지입니다.
- **워커 서브프로세스 (Worker subprocess)** — 라이브러리의 `process` 메서드를 실행하는 별도의 Python 프로세스입니다. 실행 의존성이 있는 라이브러리는 자체 워커를 갖습니다. 워커는 WebSocket 연결(**버스(bus)**)로 오케스트레이터와 통신합니다.
- **`pip_dependencies`와 `pip_dependencies_exec`** — 매니페스트의 두 의존성 집합입니다. 첫 번째는 노드 모듈을 가져오고 노드를 생성하는 데 필요한 것이고, 두 번째는 `process`에만 필요한 것입니다.
- **라이브러리 venv와 `.venv-exec`** — `pip_dependencies`는 오케스트레이터가 사용하는 라이브러리 venv(`<library>/.venv`)에 설치됩니다. `pip_dependencies_exec`는 워커에서만 `sys.path`에 포함되는 `<library>/.venv-exec`에 설치됩니다.
- **`process`와 `aprocess`** — 노드의 실행 메서드입니다. 지금까지처럼 `process(self) -> ...`를 구현하면, 프레임워크가 워커의 이벤트 루프에서 실행될 수 있도록 이를 `async def aprocess(self) -> None`으로 감쌉니다. 엄격 모드 규칙은 "aprocess 안에서"의 동작을 설명하지만, 실제로는 "직접 작성한 `process` 메서드 안에서"를 의미합니다.

## 내 노드에 실행 venv가 필요할까요? (Do my nodes need an execution venv?) {: #do-my-nodes-need-an-execution-venv }

문제는 라이브러리를 격리할지 여부가 아니라, 어떤 의존성이 `process` 시점에만 필요한지 여부입니다.

**`pip_dependencies_exec`에 선언할 것:** 노드가 `process` 안에서 가져오는 무거운 ML 패키지, 즉 `torch`, `transformers`, `diffusers`, `accelerate`, `peft`, `controlnet-aux`, 커스텀 CUDA 휠(wheel)입니다. 이런 고정 버전이 다른 라이브러리와 충돌하며, 이를 오케스트레이터의 임포트 경로 밖에 두는 것이 핵심입니다.

**`pip_dependencies`에 둘 것:** 노드 모듈을 가져오고 노드를 생성하는 데 필요한 모든 것, 즉 노드 파일이 모듈 범위에서 가져오는 패키지, `Parameter` 기본값이나 트레이트(trait)가 건드리는 것, 값 훅이 호출하는 모든 것입니다. 오케스트레이터가 이 집합을 설치하며, 편집기, 워크플로우 로딩, 파라미터 동작이 여기에 의존합니다. 가볍게 유지하세요.

`pip_dependencies_exec`를 선언하지 않은 라이브러리는 전적으로 편집 시점 전용이며 오케스트레이터에서 실행됩니다. 워커도 없고 직렬화 비용도 없습니다. 이 집합을 선언하면 의존성 격리를 얻는 대신, 아래에서 설명하는 프로세스 간 경계의 비용을 치르게 됩니다.

이 구분은 자신의 코드에 대한 판단이지 성능 조절 다이얼이 아닙니다. 노드 파일에서 모듈 범위로 가져오는 패키지는 원하든 원치 않든 편집 시점 의존성입니다. 오케스트레이터는 그 패키지 없이는 모듈을 가져올 수 없기 때문입니다.

## 실행 의존성 선언 방법 (How to declare execution dependencies) {: #how-to-declare-execution-dependencies }

두 의존성 집합은 모두 `griptape-nodes-library.json`의 `metadata.dependencies` 아래에 있습니다.

```json
{
    "name": "My Library",
    "library_schema_version": "0.14.0",
    "metadata": {
        "author": "<Your Name>",
        "description": "<Description>",
        "library_version": "0.1.0",
        "engine_version": "0.85.0",
        "tags": ["AI", "Custom"],
        "dependencies": {
            "pip_dependencies": [
                "pillow==11.0.0"
            ],
            "pip_dependencies_exec": [
                "torch==2.4.1",
                "transformers==4.45.2"
            ],
            "pip_install_flags": [
                "--extra-index-url",
                "https://download.pytorch.org/whl/cu121"
            ]
        }
    },
    "categories": [],
    "nodes": []
}
```

격리는 특정 휠을 고정할 때만 특정 환경 제어를 제공합니다. 느슨한 `torch>=2.0`은 pip이 찾은 아무 버전으로나 해석되어 개발자의 머신과 사용자의 머신 사이에서 달라집니다. `torch>=2.0`이 아니라 `torch==2.4.1`로 고정하세요. `pip_install_flags`는 두 설치 모두에 적용되며, 설치에 정당하게 필요한 인덱스 URL과 기타 인자를 위한 탈출구입니다.

스키마는 `library_registry.py`의 [`Dependencies`](https://github.com/griptape-ai/griptape-nodes-engine/blob/main/src/griptape_nodes/node_library/library_registry.py)입니다.

이전의 `worker_mode_compatibility`와 `suggested_worker_mode` 선언도 여전히 파싱되므로 기존 매니페스트가 로드에 실패하는 일은 없지만, 둘 다 라이브러리의 노드가 어디서 실행되는지에는 영향을 주지 않습니다. 편할 때 제거하세요.

## 오케스트레이터가 라이브러리를 위해 여전히 하는 일 (What the orchestrator still does for your library) {: #what-the-orchestrator-still-does-for-your-library }

이 사실 덕분에 나머지 페이지가 짧아집니다. 또한 이전 엔진을 쓰던 작성자는 직접 들어야만 믿을 사실입니다. **오케스트레이터는 노드 모듈을 실제로 가져옵니다.** 사용자의 클래스가 곧 편집기가 가진 클래스입니다. 따라서 실행 의존성이 있는 라이브러리에서도 다른 라이브러리와 똑같이 다음이 모두 오케스트레이터에서 실행됩니다.

- `__init__`, 모든 `add_parameter` 호출 포함
- `Parameter`의 `converters`, `validators`, `traits`, `Button`의 클릭 핸들러 포함
- 사용자가 값을 편집할 때의 `before_value_set` / `after_value_set`
- 연결 훅: `after_incoming_connection`, `after_outgoing_connection`, `allow_*` 검증기, `*_removed` 변형

`process`만 워커로 갑니다.

## 포기하는 것 (What you give up) {: #what-you-give-up }

프로세스 간 직렬화 비용입니다. 워커 측 노드가 **노드 실행 중에** 오케스트레이터가 소유한 상태(플로우 그래프, 연결, 파라미터 레지스트리, 설정, 시크릿)를 다시 호출하면, 그 요청은 WebSocket 버스를 통해 전달됩니다. 각 호출은 네트워크 왕복이며, 반환된 뷰는 **호출 시점 기준으로 이미 오래된(stale-by-call)** 것입니다. 워커가 읽는 시점에 오케스트레이터는 이미 다음 상태로 넘어갔을 수 있습니다.

실용적인 시사점이 두 가지 있습니다.

- **데이터는 파라미터로 노드에 전달하고, 실행 중에 플로우 상태를 가져오지 마세요.** `process` 안에서 연결이나 인접 노드의 상태를 읽는 것은 동작하지만, 읽을 때마다 오케스트레이터로의 왕복이 발생하고 답은 도착하는 즉시 오래된 것이 됩니다.
- **요청이 공인된 경계입니다.** 읽기와 쓰기 모두 마찬가지입니다. 해당하는 요청(`SetParameterValueRequest`, `AddParameterToNodeRequest`, `RemoveParameterFromNodeRequest` 등)을 보내면 엔진이 왕복을 올바르게 처리합니다.

노드 실행 **밖에서** 발행한 요청은 전달되지 않습니다. 워커가 자신의 상태를 기준으로 응답합니다.

## 직렬화할 수 없는 값 전달하기 (Passing values that cannot be serialized) {: #passing-values-that-cannot-be-serialized }

파이프라인, 잠재 텐서(latent tensor), 실행 중인 드라이버에는 데이터 형태가 없으므로 파라미터 값으로 워커와 오케스트레이터 사이를 이동할 수 없습니다. 이를 만드는 출력을 `serializable=False`로 표시하면 엔진은 객체를 만든 프로세스에 보관하고 키만 보냅니다. 이를 소비하는 노드는 아무것도 선언하지 않고 객체를 평소처럼 읽습니다. GPU 메모리를 잡고 있는 항목을 위한 해제 훅과 컨테이너 및 라이브러리 간 와이어에 대한 제한을 포함한 전체 내용은 [직렬화할 수 없는 값 전달하기 (Passing Values That Cannot Be Serialized)](passing_unserializable_values.md)를 참조하세요.

## 알아 두어야 할 수명 주기 변화 (Lifecycle changes you need to know) {: #lifecycle-changes-you-need-to-know }

### `ExecuteNodeRequest`마다 노드의 새 복사본을 로드합니다 (Each `ExecuteNodeRequest` loads a fresh copy of your node) {: #each-executenoderequest-loads-a-fresh-copy-of-your-node }

`process`가 실행되기 전에, 워커는 저장된 워크플로우를 다시 열 때와 같은 방식으로 노드의 복사본을 로드합니다.

1. 노드의 클래스로 노드를 생성하므로 `__init__`이 선언하는 모든 것이 존재합니다.
1. 오케스트레이터의 노드가 그 외에 가진 구조를 적용합니다. 사용자가 편집기에서 추가한 파라미터, 훅이나 요청이 추가한 파라미터, 리스트 행, `AlterParameterDetailsRequest`로 변경한 타입이나 모드가 해당합니다. 이는 저장된 워크플로우가 기록하는 변경 사항입니다.
1. `initial_setup=True`로 노드의 값을 설정합니다. 워크플로우를 다시 열 때와 똑같이 `before_value_set`은 실행되고 `after_value_set`은 실행되지 않습니다. `set_parameter_value` 오버라이드는 `initial_setup=True`로 실행됩니다.

복사본은 오케스트레이터의 파라미터, 타입, 값을 가집니다. 연결이나 주변의 다른 노드는 없으며, 노드의 코드가 로드되는 동안 보내는 것은 오케스트레이터에 도달하지 않습니다. 그다음 `process`가 실행되고, 이후부터 요청은 평소처럼 오케스트레이터로 전달됩니다. 끝나면 복사본은 폐기됩니다. **노드는 호출 사이에 메모리 내 상태를 유지하지 않습니다.** 다음 실행에서는 새 복사본을 받습니다.

값을 옮기는 지원되는 패턴은 다음과 같습니다.

- **입력**은 매 실행이 시작될 때 오케스트레이터의 노드에서 가져와 `self.parameter_values`에 담겨 도착합니다. `process` 안에서 읽으세요. 이전 호출의 값이 여전히 있다고 가정하지 마세요.
- **출력**은 `self.parameter_output_values`에 넣습니다. 프레임워크가 `process`가 반환된 뒤 이를 오케스트레이터로 돌려보냅니다. `process` 안에서 `self.parameter_output_values["my_param"] = value`를 설정하세요. `process` 안에서 호출한 `self.set_parameter_value("my_param", value)`는 OUTPUT을 허용하는 모든 파라미터에 대해 같은 곳에 도달하므로, 어느 쪽으로 쓰든 안전합니다. OUTPUT을 허용하지 않는 파라미터에는 값을 게시할 포트가 없으며, 실행 중에 그 파라미터에 설정한 값은 워커에 남는 임시 값입니다.
- **호출 간에 유지되어야 하는 상태**는 오케스트레이터에 속합니다. `process` 안에서 `SetParameterValueRequest`를 발행해 권위 있는 값을 갱신하세요. 다음 실행에서 복사본은 그 값을 가진 채 로드됩니다. 실행 도중의 `self.parameter_values[k] = v`로 상태를 이어 가려 하지 마세요. 그 변경은 전파되지 않습니다. OUTPUT이 없는 파라미터에 대한 `self.set_parameter_value`도 마찬가지입니다. 이는 워커 자신의 복사본에 쓰며, `process`가 반환될 때 폐기됩니다.

**동작하지 않는** 것은 `self.foo = ...`를 설정하고 그것이 유지되기를 기대하는 것입니다. 다음 실행에서는 새 복사본을 받습니다.

### 워커를 프로세스 내 실행과 동일하게 유지하는 규칙 (The rules that keep a worker identical to running in-process) {: #the-rules-that-keep-a-worker-identical-to-running-in-process }

이 세 가지 규칙을 따르는 노드는 워커에서도 프로세스 내 실행과 똑같이 동작합니다. 각 규칙은 저장된 워크플로우가 올바르게 다시 열리는 데도 필요하며, 엄격 모드가 각각을 검사합니다(아래 참조).

1. **요청으로 물어보세요.** `process`는 엔진과 그래프 상태를 `GriptapeNodes.handle_request(...)`로만 읽고, 매니저(`GriptapeNodes.ConfigManager()` 등)로는 절대 읽지 않습니다. 워커에서 요청은 오케스트레이터가 응답하지만, 매니저는 워커 자신의 복사본으로 응답합니다.
1. **상태는 파라미터에 둡니다.** `after_value_set`과 연결 훅은 노드의 파라미터와 구조만 바꾸고 `self`의 속성은 바꾸지 않습니다. 이 훅들은 워커의 복사본에서는 실행되지 않으므로, `process`에 필요한 것은 파라미터 값이나 로드가 다시 만드는 것에서 와야 합니다. 이런 상태는 파라미터에 보관하거나(사용자를 위한 것이 아니면 숨김), 필요한 곳에서 값으로부터 도출하세요.
1. **로드는 그래프를 건드리지 않습니다.** `initial_setup`이 설정된 동안과 `before_value_set`에서는 노드 자체(파라미터, 타입, 가시성)만 바꾸고 연결과 다른 노드는 그대로 두세요. 로드는 값보다 먼저 연결을 만들고, 붙여넣기는 값 뒤에 연결을 만들며, 워커의 복사본에는 연결이 없습니다. 그래서 연결에 대해 물으면 노드가 어떻게 로드되었는지에 따라 답이 달라집니다.

### 실행 중 파라미터 목록을 변경해도 전파되지 않습니다 (Mutating the parameter list during execute does not propagate) {: #mutating-the-parameter-list-during-execute-does-not-propagate }

`process`(또는 `aprocess`) 안에서 호출한 `self.add_parameter(...)`와 `self.remove_parameter_element(...)`는 워커의 복사본에만 적용됩니다. 오케스트레이터의 권위 있는 노드는 그 변경을 보지 못합니다.

실행 중에 파라미터를 변경하려면 요청 버스를 통하세요.

- 파라미터를 추가하려면 `AddParameterToNodeRequest`
- 파라미터를 제거하려면 `RemoveParameterFromNodeRequest`

`process` 안에서 `GriptapeNodes.handle_request(...)`로 요청을 발행하세요. 핸들러 측 경로가 변경을 오케스트레이터로 전파합니다. [`parameter-mutation-during-aprocess`](strict_mode.md) 규칙은 실행 중 직접 변경이 있을 때 발동하며 어느 쪽을 써야 하는지 알려 줍니다.

**변경은 실행 중인 노드가 아니라 오케스트레이터의 노드에 반영됩니다.** 이는 여기서 다루는 다른 모든 곳과 같은 규칙, 즉 오케스트레이터가 권위 있는 노드를 보유한다는 규칙이지만, 분명히 짚어 둘 결과가 하나 있습니다. 파라미터를 추가한 바로 그 실행 중에는 그 파라미터를 다시 읽을 수 없습니다. 요청이 성공했고 편집기가 이미 그 파라미터를 표시하고 있더라도, 워커에서 `self.get_parameter_by_name("new_param")`은 `None`을 반환합니다. 다음 실행에는 그 파라미터가 있습니다. 각 복사본은 그 시점의 오케스트레이터 노드에서 로드되기 때문입니다.

### 값 훅은 오케스트레이터에서만 실행됩니다 (Value hooks run on the orchestrator only) {: #value-hooks-run-on-the-orchestrator-only }

`before_value_set` / `after_value_set`은 사용자가 값을 편집할 때 오케스트레이터에서 실행됩니다. 따라서 드롭다운이 바뀔 때 필드를 표시하거나 숨기고 리스트를 늘리는 것처럼 사용자 입력에 반응해 파라미터 목록을 조정하는 훅은 편집 시점에 정상적으로 동작합니다. 워커의 복사본은 훅을 다시 실행하는 대신 오케스트레이터로부터 그 결과로 만들어진 파라미터를 받습니다.

## 설정, 시크릿, 현재 프로젝트는 자동으로 전파됩니다 (Configuration, secrets, and the current project propagate automatically) {: #configuration-secrets-and-the-current-project-propagate-automatically }

오케스트레이터는 설정 변경이 성공한 뒤 등록된 모든 워커에 `ReloadConfigRequest`를 브로드캐스트하고, 각 워커는 공유 설정 파일을 다시 읽습니다. 워커는 모든 시크릿을 오케스트레이터에서 읽으므로 항상 현재 값을 봅니다. 이를 직접 연결할 필요는 없으며 자동으로 이루어집니다.

활성 **프로젝트**도 같은 방식으로 전파됩니다. 워커는 오케스트레이터와 똑같이 부팅합니다. 같은 디스크의 공유 설정에서 현재 프로젝트를 다시 도출하므로, 새로 생성된 워커는 별다른 작업 없이 오케스트레이터의 프로젝트로 시작합니다. 시작 이후 오케스트레이터에서 프로젝트를 전환하면 새 프로젝트가 실행 중인 모든 워커에 전달되어, 환경 변수, 디렉터리 매크로, 상황(situation)/경로 매크로가 두 프로세스에서 같은 프로젝트를 기준으로 해석됩니다. 알아 둘 두 가지 경우가 있습니다.

- 라이브러리 설정을 바꾸는 전환은 워커를 재시작하며, 워커는 부팅할 때 프로젝트를 다시 도출합니다.
- "얕은(shallow)" 전환(워크스페이스와 라이브러리 설정은 같고 환경, 디렉터리, 상황만 다른 경우)은 워커를 재시작하지 **않습니다**. 오케스트레이터가 전환을 브로드캐스트하면 워커가 그 자리에서 새 프로젝트를 적용합니다. 전환은 워커가 이를 적용한 뒤에야 완료되므로, 그 이후에 디스패치된 노드가 오래된 프로젝트를 기준으로 실행되는 일은 없습니다.

이 중 어느 것도 직접 연결할 필요가 없습니다. 워커는 프로젝트 선택을 공유 설정에 다시 저장하지 않으며, 오케스트레이터가 유일한 진실 공급원(single source of truth)입니다.

### 시크릿과 Griptape Cloud 자격 증명 (Secrets and Griptape Cloud credentials) {: #secrets-and-griptape-cloud-credentials }

- 시크릿은 `GriptapeNodes.SecretsManager().get_secret(...)`로 읽으세요. 워커에서는 오케스트레이터에 물어보며, 오케스트레이터가 자체 우선순위에 따라 답합니다.
- Griptape Cloud 자격 증명은 `resolve_cloud_credential`에서 가져와 직접 드라이버에 전달하세요. 워커에서는 오케스트레이터가 워커에게 주는 자격 증명을 반환합니다.
- `GRIPTAPE_NODES_LICENSE`나 `GT_CLOUD_API_KEY`를 `os.environ`에서 읽지 마세요. 워커에서는 비어 있습니다. Griptape의 Cloud 드라이버는 `api_key`를 전달하지 않으면 `os.environ`에서 `GT_CLOUD_API_KEY`를 읽으므로, 항상 전달하세요.
- 워커에서 시크릿을 설정하면 실패합니다. 오케스트레이터에서 설정하세요.

```python
from griptape.drivers.prompt.griptape_cloud import GriptapeCloudPromptDriver

from griptape_nodes.drivers.cloud_credentials import resolve_cloud_credential
from griptape_nodes.retained_mode.griptape_nodes import GriptapeNodes

api_key = resolve_cloud_credential(GriptapeNodes.SecretsManager())
driver = GriptapeCloudPromptDriver(model="gpt-4.1", api_key=api_key)
```

## 체크리스트 (Checklist) {: #checklist }

- [ ] `process`만 필요로 하는 무거운 패키지는 `pip_dependencies_exec`에 선언하고, 노드 모듈을 가져오는 데 필요한 모든 것은 `pip_dependencies`에 남겨 두었습니다
- [ ] 두 집합 모두 특정 버전으로 고정했습니다
- [ ] 설치에 사용자 지정 인덱스 URL이나 다른 인자가 필요하면 `pip_install_flags`를 설정했습니다
- [ ] `process`의 입력과 출력이 직렬화되거나, 출력이 `serializable=False`로 표시되어 있습니다
- [ ] `process` 안에서 `add_parameter` / `remove_parameter_element`를 호출하지 않고, 대신 `GriptapeNodes.handle_request(...)`로 `AddParameterToNodeRequest` / `RemoveParameterFromNodeRequest`를 사용합니다
- [ ] 노드 간 / 플로우 상태는 `process` 안에서 가져오지 않고 파라미터로 전달합니다
- [ ] `process`에서 엔진 상태를 요청으로 읽고, 매니저로는 절대 읽지 않습니다
- [ ] `process`가 의존하는 속성을 `after_value_set`이나 연결 훅에서 `self`에 설정하지 않습니다
- [ ] `initial_setup` 동안 `set_parameter_value`나 `before_value_set`에서 연결이나 다른 노드에 대한 요청을 보내지 않습니다

## 엄격 모드는 안전망입니다 (Strict mode is your safety net) {: #strict-mode-is-your-safety-net }

엔진으로 라이브러리를 로컬에서 실행하고, 일반적인 노드 실행 중에 엔진의 콘솔 출력에서 `strict-mode` 줄을 확인하세요. 워커 출력은 엔진을 실행한 같은 터미널에 나타나며, 오케스트레이터 출력과 구별할 수 있도록 `Worker-<engine-id>` 접두사가 붙습니다. **WARNING**과 **ERROR** 항목을 모두 확인하세요.

규칙은 네 가지입니다. 각 규칙은 노드가 프로세스 내에서 실행될 때는 경고하고, 워커에서는 노드의 실행을 실패시킵니다.

| 규칙                                                   | 검사 시점                                        | 오케스트레이터 | 워커  |
| ------------------------------------------------------ | ------------------------------------------------ | -------------- | ----- |
| [`parameter-mutation-during-aprocess`](strict_mode.md) | `process`가 실행되는 동안                        | WARNING        | ERROR |
| [`graph-access-while-loading`](strict_mode.md)         | 노드가 생성되거나 로드되는 동안                  | WARNING        | ERROR |
| [`state-read-bypassing-requests`](strict_mode.md)      | `process`가 실행되는 동안                        | WARNING        | ERROR |
| [`state-outside-parameters`](strict_mode.md)           | `after_value_set` 또는 연결 훅이 실행될 때       | WARNING        | ERROR |

엄격 모드 줄이 나타나면, 규칙의 해결 메시지가 위의 어느 지침을 어겼는지와 고치는 방법을 정확히 알려 줍니다.
