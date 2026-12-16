# 고급 라이브러리 (Advanced Libraries) {: #advanced-libraries }

대부분의 라이브러리는 `griptape_nodes_library.json` 매니페스트만으로 완전히 설명됩니다. 엔진이 매니페스트를 읽고, 그 안에 명시된 노드 모듈을 가져오고, 해당 클래스를 등록합니다. **고급 라이브러리 (advanced library)**는 선택적으로 작성하는 Python 클래스로, 라이브러리가 자체 수명 주기의 여러 시점, 즉 노드가 로드되기 전, 로드된 후, 등록이 해제되기 전에 코드를 실행할 수 있게 해 줍니다. 또한 라이브러리를 대신해 엔진이 등록할 항목인 요청 핸들러, 사후 디스패치 훅(post-dispatch hook), 이벤트 리스너도 엔진에 전달합니다.

이 페이지는 해당 클래스에 대한 작성자용 레퍼런스입니다. 매니페스트 자체(메타데이터, 카테고리, 선언, 의존성 관리)는 [라이브러리 작성하기 (Authoring Libraries)](authoring_libraries.md)를 참조하세요.

## 직접 작성해야 할까요? (Should I write one?) {: #should-i-write-one }

**다음 경우에는 필요하지 않습니다.** 라이브러리가 매니페스트에 나열할 수 있는 파일에 담긴 고정된 노드 클래스 모음일 때입니다. 이것이 가장 흔한 경우이며, 노드 외에는 Python 코드가 필요 없습니다.

**다음이 필요하다면 작성하세요.**

- **프로세스 전체 리소스를 획득하거나 해제** 해야 할 때(라이브러리 로드 및 언로드 시점): GPU 컨텍스트, 네이티브 SDK용 Python 바인딩, 백그라운드 스레드, 커넥션 풀 등.
- **매니페스트에 나열되지 않은 노드 타입을 등록** 해야 할 때(노드 집합이 데이터 기반이거나 생성되는 경우). [매니페스트에 나열하지 않고 노드 타입 등록하기](#registering-node-types-without-listing-them-in-the-manifest)를 참조하세요.
- **라이브러리가 소유한 요청 타입을 제공** 해서 다른 라이브러리와 노드가 호출할 수 있게 할 때. [`get_request_handlers`](#get_request_handlers)를 참조하세요.
- **제품용 도구를 AI 에이전트에게 제공** 할 때(예: 렌더링 목록 조회나 시작). 엔진의 MCP 서버를 통해 제공합니다. [`get_mcp_tools`](#get_mcp_tools)를 참조하세요.
- **엔진이 이미 소유한 요청을 처리한 뒤에 반응** 해야 할 때(예: 워크플로우가 저장될 때마다 자체 단계를 실행). [`get_post_dispatch_hooks`](#get_post_dispatch_hooks)를 참조하세요.
- **워크플로우가 실행하는 모든 노드를 감시** 할 때(그룹과 루프 안의 노드 포함): 각 노드가 시작되는 시점과 끝나는 방식을 기록하거나, 시간을 측정하거나, 자체 모니터링으로 보낼 수 있습니다. [`get_execution_event_listeners`](#get_execution_event_listeners)와 [타이밍 예제](#example-a-library-that-times-every-node-run)를 참조하세요.
- **엔진 프로세스에서 일어나는 일에 반응** 할 때(예: 설정 변경). [`get_app_event_listeners`](#get_app_event_listeners)를 참조하세요.
- **엔진 요청 타입에 대해 경쟁하는 프로바이더를 등록** 할 때(예: 워크플로우 게시자). [게시 (Publishing)](../../guides/publishing.md)를 참조하세요.
- **플로우의 실행을 차단** 해야 할 때(플로우 자체나 그 주변 그래프가 해당 라이브러리만 아는 규칙을 위반하는 경우). [`validate_flow_before_run`](#validate_flow_before_run)을 참조하세요.

## 연결하기 (Wiring one up) {: #wiring-one-up }

매니페스트에서 `advanced_library_path`로 Python 파일을 지정합니다. 경로는 매니페스트 기준 상대 경로입니다.

```json
{
  "name": "My Library",
  "advanced_library_path": "advanced_library.py",
  "nodes": []
}
```

그다음 해당 파일에서 `AdvancedNodeLibrary`를 상속하고 필요한 훅만 오버라이드하세요. 모든 훅에는 아무 일도 하지 않는 기본 구현이 있습니다.

```python
from griptape_nodes.node_library.advanced_node_library import AdvancedNodeLibrary


class MyLibrary(AdvancedNodeLibrary):
    def after_library_nodes_loaded(self, library_data, library) -> None:
        print(f"Loaded {len(library.get_registered_nodes())} nodes")
```

엔진이 클래스를 찾고 만드는 방식에는 세 가지 규칙이 있습니다. 셋 중 하나라도 어기면 라이브러리 전체가 실패하므로 알아 둘 만합니다.

- **클래스는 해당 파일 안에 정의되어야 합니다.** 엔진은 방금 가져온 모듈의 `__module__`과 일치하는 `AdvancedNodeLibrary` 서브클래스를 모듈에서 찾습니다. 파일로 *가져온(import)* 서브클래스는 건너뜁니다. 구현을 패키지에 두고 싶다면 매니페스트가 지정한 파일에서 그것을 상속하세요.
- **처음 일치하는 클래스가 선택됩니다.** 엔진은 모듈 순서상 조건에 맞는 첫 서브클래스를 선택하고 멈춥니다. 모호함을 피하려면 정확히 하나만 정의하세요.
- **`__init__`은 필수 인자를 받지 않아야 합니다.** 엔진은 인자 없이 클래스를 인스턴스화합니다. 필요한 상태는 `__init__`이나 훅에서 만드세요.

모듈 가져오기에 실패하거나, 조건에 맞는 서브클래스가 없거나, 인스턴스화할 수 없으면 라이브러리는 `UNUSABLE`로 표시되고 등록이 실패하며, 편집기에는 원인 오류와 함께 `AdvancedLibraryLoadFailureProblem`이 표시됩니다.

## 로드 순서 (The load sequence) {: #the-load-sequence }

각 훅이 어디에 놓이는지 이해하는 것이 제대로 동작하는 훅과 조용히 아무 일도 하지 않는 훅의 차이를 만듭니다. 라이브러리를 등록하면 다음이 순서대로 실행됩니다.

| 단계 | 엔진이 하는 일                                                      |
| ---- | ------------------------------------------------------------------- |
| 1    | `griptape_nodes_library.json`을 파싱하고 검증합니다                 |
| 2    | 라이브러리 디렉터리와 해당 venv의 site-packages를 `sys.path`에 추가합니다 |
| 3    | 고급 라이브러리 모듈을 가져오고 클래스를 인스턴스화합니다           |
| 4    | `LibraryRegistry`에 `Library`를 등록합니다                          |
| 5    | 매니페스트가 선언한 라이브러리 설정을 저장합니다                    |
| 6    | **`before_library_nodes_loaded`를 호출합니다**                      |
| 7    | `library_data.nodes`를 순회하며 각 노드 타입을 등록합니다           |
| 8    | 매니페스트의 위젯을 등록합니다                                      |
| 9    | **`after_library_nodes_loaded`를 호출합니다**                       |
| 10   | **`get_request_handlers`를 호출하고** 반환값을 등록합니다           |
| 11   | **`get_mcp_tools`를 호출하고** 반환값을 노출합니다                  |
| 12   | **`get_post_dispatch_hooks`를 호출하고** 반환값을 등록합니다        |
| 13   | **`get_execution_event_listeners`를 호출하고** 반환값을 등록합니다  |
| 14   | **`get_app_event_listeners`를 호출하고** 반환값을 등록합니다        |
| 15   | 라이브러리 적합도(fitness)를 계산하고 라이브러리를 `LOADED`로 표시합니다 |

반드시 새겨 둘 두 가지 결과가 있습니다.

- 클래스는 라이브러리가 등록되기(4단계) 전에 이미 존재하므로(3단계), `__init__`에서 `LibraryRegistry`로 자신을 조회할 수 없습니다.
- 7단계는 6단계가 실행된 *뒤에* `library_data.nodes`를 읽습니다. 이것이 동적 등록을 가능하게 합니다.

등록 해제는 역순에 가깝게 진행됩니다.

| 단계 | 엔진이 하는 일                                                                  |
| ---- | ------------------------------------------------------------------------------- |
| 1    | **`before_library_unregistered`를 호출합니다**                                  |
| 2    | 라이브러리의 앱 및 실행 이벤트 리스너와 디스패치 훅을 제거합니다                |
| 3    | 등록했던 요청 핸들러와 노출했던 MCP 도구를 제거합니다                           |
| 4    | 라이브러리의 위젯 등록을 해제합니다                                             |
| 5    | `LibraryRegistry`에서 라이브러리를 제거합니다                                   |

## 훅 (The hooks) {: #the-hooks }

### `before_library_nodes_loaded`

```python
def before_library_nodes_loaded(self, library_data: LibrarySchema, library: Library) -> None: ...
```

라이브러리가 등록된 뒤, 어떤 노드 타입보다 먼저 실행됩니다. 노드 임포트가 의존하는 사전 조건을 준비하거나 `library_data.nodes`에 노드 정의를 추가할 때 사용하세요.

`library_data`는 복사본이 아니라 `Library`가 가진 실제 `LibrarySchema`입니다. 여기서 변경하면 엔진이 7단계에서 로드하는 내용과 이후 보고하는 내용이 바뀝니다.

이 훅이 예외를 발생시키면 엔진은 `BeforeLibraryCallbackProblem`을 기록하고 **로드를 계속합니다**. 라이브러리는 실패가 아니라 `FLAWED` 상태가 되므로, 훅이 고장 나면 노드는 동작하지만 설정은 실행되지 않은 라이브러리가 만들어집니다. 이 훅이 성공했다고 가정하지 마세요.

### `after_library_nodes_loaded`

```python
def after_library_nodes_loaded(self, library_data: LibrarySchema, library: Library) -> None: ...
```

매니페스트의 모든 노드 타입이 등록된 뒤 한 번 실행됩니다. 이 시점에는 `library.get_registered_nodes()`가 전체 목록을 반환하므로, 완성된 라이브러리를 봐야 하는 작업은 여기서 하면 됩니다.

여기서 `LibraryManager.on_register_event_handler()`로 경쟁 프로바이더 이벤트 핸들러를 등록하기도 하며, 라이브러리가 자신을 워크플로우 게시자로 알리는 방법이 바로 이것입니다.

오류는 before 훅과 같은 방식으로 처리됩니다. `AfterLibraryCallbackProblem`이 기록되고 로드는 계속됩니다.

### `before_library_unregistered`

```python
def before_library_unregistered(self, library_data: LibrarySchema, library: Library) -> None: ...
```

엔진이 무엇이든 해체하기 전에 실행되므로, 이 훅이 실행되는 동안에는 리스너와 핸들러가 여전히 등록되어 있습니다. 로드할 때 획득한 것, 즉 네이티브 바인딩, GPU 컨텍스트, 백그라운드 스레드, 커넥션 풀을 해제하는 데 사용하세요.

여기서 발생한 오류는 **로그에 기록되고 무시됩니다**. 등록 해제는 어떤 경우에도 계속되므로, 정리 코드가 실패해도 엔진이 멈추지 않습니다. 반대로 해제하지 못한 리소스는 조용히 누수됩니다.

### `get_request_handlers`

```python
def get_request_handlers(self) -> list[tuple[type[RequestPayload], Callable]]: ...
```

엔진이 라이브러리를 대신해 등록하고 라이브러리가 언로드될 때 자동으로 등록 해제하는 `(request_type, handler)` 쌍을 반환합니다. 동기 핸들러와 비동기 핸들러 모두 동작합니다. 이를 통해 라이브러리는 자체 노드, 다른 라이브러리, 외부 클라이언트가 모두 호출할 수 있는 서비스를 제공합니다.

만들어야 할 요소는 세 가지입니다. 문맥 속에서 모두 보려면 [실전 예제](#example-a-library-that-serves-a-request-type)를 참조하세요.

**1. 페이로드를 정의합니다.** 요청 타입 하나와 결과 타입 하나 이상이 필요하며, 각각 `PayloadRegistry`에 등록된 데이터클래스여야 WebSocket과 MCP 인터페이스에서 이름으로 해석될 수 있습니다.

```python
@dataclass
@PayloadRegistry.register
class ConvertColorspaceRequest(RequestPayload):
    color: tuple[float, float, float]
    source: str
    target: str


@dataclass
@PayloadRegistry.register
class ConvertColorspaceResultSuccess(WorkflowNotAlteredMixin, ResultPayloadSuccess):
    color: tuple[float, float, float]


@dataclass
@PayloadRegistry.register
class ConvertColorspaceResultFailure(WorkflowNotAlteredMixin, ResultPayloadFailure):
    pass
```

고급 라이브러리와 노드가 모두 가져오는 별도 모듈에 이들을 두세요. 둘 중 어느 쪽이 로드될 때든 라이브러리 디렉터리는 이미 `sys.path`에 있으므로 단순한 `import colorspace_events`가 해석되고, 두 파일이 같은 모듈 객체를 받아 결과적으로 같은 페이로드 클래스를 얻습니다. 이 모듈에는 눈에 띄는 고유한 이름을 지으세요. 모든 라이브러리 디렉터리가 같은 `sys.path`에 올라가므로 `events.py`는 다른 라이브러리의 파일로 해석될 위험이 있습니다.

아티팩트처럼 파라미터 값을 담는 필드는 `griptape_nodes.serialization.values`의 `Value`로 어노테이션해야(`image: Value`) 다른 엔진 프로세스에서도 같은 타입으로 읽힙니다. 편집기 같은 클라이언트는 이를 일반 JSON으로 받습니다. JSON으로 표현할 수 없는 값을 담은 필드는 전송에 실패합니다.

**2. 훅에서 쌍을 반환합니다.**

```python
def get_request_handlers(self) -> list[tuple[type[RequestPayload], Callable]]:
    return [(ConvertColorspaceRequest, self._handle_convert_colorspace)]
```

반환 타입은 일반 `Callable`로 어노테이션하세요. 기반 클래스는 `Callable[[RequestPayload], ResultPayload]`를 선언하는데, 구체적인 요청 타입으로 어노테이션한 핸들러는 파라미터 타입이 반공변(contravariant)이기 때문에 여기에 할당할 수 없습니다. 기반 시그니처에 정확히 맞추는 것보다 핸들러 자체의 어노테이션을 정확하게 유지하는 편이 더 가치 있습니다.

**3. 디스패치합니다.** 오케스트레이터 프로세스의 모든 호출자는 일반 버스를 통해 요청을 보내고 결과를 돌려받습니다.

```python
result = GriptapeNodes.handle_request(ConvertColorspaceRequest(color=(1.0, 0.0, 0.0), source="rgb", target="hsv"))
if result.failed():
    msg = f"Attempted to convert a color in '{self.name}'. Failed because {result.result_details}"
    raise RuntimeError(msg)

success = cast("ConvertColorspaceResultSuccess", result)
```

호출자를 위한 두 가지 규칙이 있습니다.

- **`__init__`이 아니라 `process`에서 디스패치하세요.** 요청을 보내는 노드 생성자는 엔진 시작을 기다리는 핸들러와 교착 상태(deadlock)에 빠질 수 있습니다.
- **항상 실패를 처리하세요.** 제공하는 라이브러리가 설치되지 않았거나, 로드에 실패했거나, 언로드되었을 수 있습니다. 이런 경우 요청에는 핸들러가 아예 없으며, 엔진은 해당 라이브러리의 실패 타입이 아니라 일반적인 실패 결과를 반환합니다. 성공 타입으로 좁히기 전에 `result.failed()`를 확인하세요.

이 메커니즘의 제약 사항은 다음과 같습니다.

- **라이브러리가 요청 타입을 소유해야 합니다.** `RequestPayload` 서브클래스를 자신의 패키지에 정의하세요.
- **요청 타입당 핸들러는 엔진 전체에서 하나입니다.** 이미 핸들러가 있는 타입을 등록하면 예외가 발생하며, `RequestHandlerRegistrationProblem`으로 표시됩니다. 여러 라이브러리가 경쟁하고 호출자가 이름으로 하나를 고르는 요청 타입에는 대신 `after_library_nodes_loaded`에서 `LibraryManager.on_register_event_handler()`를 사용하세요.
- **프로세스별로 등록됩니다.** 모든 라이브러리는 오케스트레이터에 로드되므로, 핸들러는 항상 그곳으로 디스패치된 요청을 처리합니다. 노드가 워커에서 실행되는 라이브러리는 그 워커에도 로드되어 자체 사본을 등록하며, 어느 프로세스도 핸들러 요청을 상대 프로세스로 전달하지 않습니다. [워커를 통한 노드 격리 (Node Isolation with Workers)](node_isolation_with_workers.md)를 참조하세요.

다른 코드는 `library.get_registered_request_handler_types()`로 로드된 라이브러리가 노출하는 것을 알아낸 뒤, `dataclasses.fields()`와 `typing.get_type_hints()`로 각 타입을 살펴볼 수 있습니다.

### `get_mcp_tools`

```python
def get_mcp_tools(self) -> list[MCPTool]: ...
```

엔진의 MCP 서버에서 AI 에이전트에게 도구로 제공할 요청 타입을 반환합니다. Claude Code나 Cursor 같은 외부 클라이언트가 이 서버에 연결합니다. 각 도구는 라이브러리가 [`get_request_handlers`](#get_request_handlers)로 이미 처리하고 있는 요청이므로, 에이전트의 호출은 다른 요청과 똑같이 라이브러리의 핸들러를 실행합니다.

```python
from griptape_nodes.node_library.advanced_node_library import AdvancedNodeLibrary, MCPTool


class RenderLibrary(AdvancedNodeLibrary):
    def get_request_handlers(self):
        return [
            (ListRendersRequest, self._handle_list_renders),
            (StartRenderRequest, self._handle_start_render),
        ]

    def get_mcp_tools(self) -> list[MCPTool]:
        return [
            MCPTool(ListRendersRequest, read_only=True),
            MCPTool(StartRenderRequest),
        ]
```

에이전트는 요청의 이름으로 도구를 봅니다. 도구가 무엇을 하는지는 요청의 독스트링에서, 무엇을 보내야 하는지는 요청의 필드에서 읽습니다. 따라서 제품을 한 번도 본 적 없는 에이전트를 위해 독스트링을 작성하세요. 상태를 읽기만 하는 도구에는 `read_only=True`를 설정하세요. 클라이언트는 이 값을 보고 호출 전에 사용자에게 묻는 절차를 생략합니다.

편집기에서는 채팅 사이드바의 **MCP servers** 드롭다운의 **Libraries** 아래에 라이브러리가 나타나므로, 사용자는 별도 설정 없이 내장 에이전트에게 라이브러리의 도구를 줄 수 있습니다. 에이전트는 `read_only=True`가 아닌 도구를 호출하기 전에 사용자에게 묻습니다.

라이브러리의 도구는 엔진 자체 주소에 포함되지 않으므로, 제품을 쓰지 않는 에이전트가 도구를 로드할 필요가 없습니다. 서버가 기본값 `http://localhost:8125/mcp/`일 때:

| 주소                                  | 제공 내용                                    |
| ------------------------------------- | -------------------------------------------- |
| `/mcp/libraries/<slug>/`              | 해당 라이브러리의 도구만                     |
| `/mcp/?libraries=<slug>,<other slug>` | 엔진의 도구와 지정한 라이브러리들의 도구     |

슬러그는 라이브러리 이름을 소문자로 바꾸고, 공백과 문장 부호가 이어진 부분마다 밑줄 하나로 치환한 것입니다. 예를 들어 "Render Library"는 `render_library`가 됩니다. [외부 MCP 클라이언트 연결 (Connect External MCP Clients)](../../guides/mcp/external_clients.md#library-tools)를 참조하세요.

이 메커니즘의 제약 사항은 다음과 같습니다.

- **처리하는 요청만 노출하세요.** 모든 요청 타입은 `get_request_handlers`에서도 나와야 합니다. 이 규칙을 어긴 도구나 `MCPTool`이 아닌 항목은 `MCPToolRegistrationProblem`으로 보고되며 라이브러리의 도구가 하나도 노출되지 않습니다.
- **Pydantic이 설명할 수 있는 필드를 사용하세요.** 입력 스키마는 Pydantic에서 만들어지므로, 임의의 클래스로 타입을 지정한 필드에는 스키마가 없습니다. 이 경우도 같은 방식으로 보고됩니다.
- **같은 이름이면 처음 도구가 우선합니다.** 요청 이름이 엔진 도구 중 하나와 같으면 결합된 주소는 엔진의 것을 제공합니다. 한 주소의 두 라이브러리가 같은 이름을 쓰면 `?libraries=`에서 먼저 나열된 쪽이 우선합니다.

### `get_post_dispatch_hooks`

```python
def get_post_dispatch_hooks(self) -> list[tuple[type[RequestPayload], Callable]]: ...
```

엔진이 라이브러리를 대신해 등록하고 라이브러리가 언로드될 때 등록 해제하는 `(request_type, callback)` 쌍을 반환합니다. 엔진 자체 핸들러가 해당 요청 타입의 결과를 만든 뒤, 콜백이 `(request, result)`로 호출됩니다. 이를 통해 라이브러리는 자신이 소유하지 않은 요청 타입을 엔진이 처리할 때 감사 로그 추가, 채팅 채널 게시, 내보내기 시작 같은 자체 단계를 실행할 수 있습니다.

이 훅은 [`get_request_handlers`](#get_request_handlers)의 거울상이며, 차이는 소유권입니다.

|                         | `get_request_handlers`         | `get_post_dispatch_hooks`                          |
| ----------------------- | ------------------------------ | -------------------------------------------------- |
| 요청 타입을 소유함      | 예, 엔진 전체에서 핸들러 하나  | 아니요, 여러 라이브러리가 같은 타입에 훅을 걸 수 있음 |
| 실행 시점               | 엔진 핸들러 *대신*             | 엔진 핸들러가 결과를 만든 *뒤*                     |
| 결과를 바꿀 수 있는가   | 그것이 곧 결과임               | 아니요, 알림 전용                                  |

그래서 `WorkflowManager`가 이미 소유하고 있어 `get_request_handlers`로는 소유권을 얻지 못하는 `SaveWorkflowRequest`에도 훅을 걸 수 있습니다.

동기 콜백과 비동기 콜백 모두 동작합니다. 훅에서 쌍을 반환하세요.

```python
def get_post_dispatch_hooks(self):
    return [(SaveWorkflowRequest, self._on_workflow_saved)]


async def _on_workflow_saved(self, request: RequestPayload, result: ResultPayload) -> None:
    if not isinstance(result, SaveWorkflowResultSuccess):
        return
    await self._append_audit_line(result.file_path)
```

이 메커니즘의 제약 사항은 다음과 같습니다.

- **알림 전용입니다.** 반환값은 무시되며, 콜백은 결과를 바꾸거나 작업을 실패시킬 수 없습니다. 예외를 발생시키는 콜백은 로그에 기록되고 그 외에는 무시되며, 같은 요청의 다른 훅을 멈추지 않습니다.
- **두 결과 모두 해당합니다.** 콜백은 성공과 실패 모두에 대해 실행되며, 핸들러에서 빠져나온 예외로부터 합성된 실패도 포함합니다. 위 예제처럼 결과 타입으로 분기해 걸러내세요.
- **대개 분리되어 실행되지만, 항상 그런 것은 아닙니다.** 엔진에 활성 이벤트 루프가 있으면 훅은 분리된(detached) 태스크로 예약되어, 결과가 훅을 기다리지 않고 편집기에 도달합니다. CLI 명령, 부트스트랩 워크플로우 실행, 워커 스레드처럼 그런 루프가 없는 경로도 있으며, 이 경우 훅은 인라인으로 실행되어 **반환될 때까지 호출자를 차단합니다**. 이런 경로에서 훅이 실행될 수 있다면 훅을 빠르게 유지하거나 느린 작업을 프로세스 밖으로 옮기세요.
- **정확한 타입 일치.** 요청 타입에 등록된 훅은 그 타입에서만 실행되며, 서브클래스에는 절대 실행되지 않습니다.
- **읽기 전용 인자.** 요청과 결과를 변경하지 마세요. 둘 다 엔진이 곧 직렬화할 결과 이벤트가 여전히 참조하고 있습니다. `omit_from_result`로 표시된 필드는 받은 요청에서 이미 지워져 있으므로, 훅은 이를 읽는 수단이 아닙니다.
- **훅에서 엔진 요청을 보내지 마세요.** 엔진의 작업 깊이(operation-depth)와 노드 실행 상태는 프로세스 전체에서 공유되므로, 훅에서 보낸 요청은 아직 진행 중인 작업을 교란할 수 있습니다. 대신 HTTP 호출이나 파일 쓰기 같은 외부 작업을 하세요.
- **프로세스별로 등록됩니다.** 훅은 라이브러리를 로드하는 프로세스의 이벤트 매니저에 등록됩니다. 노드가 워커에서 실행되는 라이브러리는 두 프로세스 모두에 로드되므로, 각 사본은 자신의 프로세스가 처리하는 요청만 관찰합니다. [워커를 통한 노드 격리 (Node Isolation with Workers)](node_isolation_with_workers.md)를 참조하세요.
- **내구성이 없습니다.** 프로세스가 종료될 때 아직 진행 중인 훅은 폐기됩니다. 전달이 보장되어야 하는 곳에는 사용하지 마세요.

콜백이 호출 가능하지 않거나 키가 요청 타입이 아니면 그 쌍은 잘못된 형식입니다. 잘못된 쌍은 `PostDispatchHookRegistrationProblem`으로 보고되고 나머지 목록의 등록을 중단시키며 라이브러리는 `FLAWED` 상태가 됩니다. 잘못된 쌍 앞에서 등록된 쌍은 계속 활성 상태이며, 라이브러리가 언로드될 때 제거됩니다.

### `get_execution_event_listeners`

```python
def get_execution_event_listeners(self) -> list[tuple[type[ExecutionPayload], Callable]]: ...
```

`(event_type, callback)` 쌍을 반환합니다. Griptape Nodes가 워크플로우를 실행하는 동안 해당 타입의 이벤트가 발생할 때마다 콜백을 그 이벤트와 함께 호출합니다. 엔진은 라이브러리가 로드될 때 쌍을 등록하고 언로드될 때 제거합니다.

|              | `get_post_dispatch_hooks`    | `get_execution_event_listeners`  | `get_app_event_listeners`          |
| ------------ | ---------------------------- | -------------------------------- | ---------------------------------- |
| 반응 대상    | 엔진이 처리한 요청           | 실행 중에 일어난 일              | 앱에 일어난 일                     |
| 호출 인자    | `(request, result)`          | 이벤트                           | 이벤트                             |
| 동기/비동기  | 둘 다                        | 동기만                           | 둘 다                              |
| 실행 시점    | 요청이 처리된 뒤             | 이벤트가 발생하는 즉시           | 이벤트가 발생하는 즉시             |

리스너 작성 규칙은 다음과 같습니다.

- **빠르게 유지하세요.** 워크플로우는 콜백이 반환되기를 기다리므로, 느린 콜백은 워크플로우를 지연시킵니다. 네트워크 호출이나 파일 쓰기 같은 느린 작업은 백그라운드 스레드에 맡기세요. [타이밍 예제](#example-a-library-that-times-every-node-run)에 방법이 나와 있습니다.
- **동기만 허용됩니다.** `async` 콜백은 `ExecutionEventListenerRegistrationProblem`으로 보고됩니다.
- **알림 전용입니다.** 반환값은 무시됩니다. 콜백이 예외를 발생시키면 오류가 로그에 기록되고 워크플로우는 계속 진행됩니다.
- **이벤트를 수정하지 마세요.** 다른 리스너도 같은 이벤트를 받습니다.
- **정확한 타입 일치.** 이벤트 타입에 등록된 리스너는 그 타입만 수신하며, 서브클래스는 절대 수신하지 않습니다.

콜백이 호출 가능하지 않거나 키가 실행 이벤트 타입이 아니면 그 쌍은 잘못된 형식입니다. 잘못된 쌍은 `ExecutionEventListenerRegistrationProblem`으로 보고되고 나머지 목록의 등록을 중단시키며 라이브러리는 `FLAWED` 상태가 됩니다. 잘못된 쌍 앞에서 등록된 쌍은 계속 활성 상태이며, 라이브러리가 언로드될 때 제거됩니다.

### `get_app_event_listeners`

```python
def get_app_event_listeners(self) -> list[tuple[type[AppPayload], Callable]]: ...
```

앱 이벤트, 즉 Griptape Nodes 자체에 일어나는 일에 대한 `(event_type, callback)` 쌍을 반환합니다. 설정이 바뀔 때의 `ConfigChanged`나 사용자가 프로젝트를 전환할 때의 `CurrentProjectChanged`가 그 예입니다. 예를 들어 설정 하나로 만든 API 클라이언트를 캐시하는 라이브러리는 그 설정이 바뀔 때 클라이언트를 버려서 다음 노드 실행이 새 클라이언트를 만들게 할 수 있습니다.

```python
def get_app_event_listeners(self):
    return [(ConfigChanged, self._on_config_changed)]


def _on_config_changed(self, event: ConfigChanged) -> None:
    # An empty key means the whole configuration was replaced.
    if event.key in ("my_library.base_url", ""):
        self._client = None
```

콜백은 동기 또는 `async`일 수 있습니다. 그 외의 규칙은 [실행 이벤트 리스너](#get_execution_event_listeners)와 같으며, 잘못된 쌍은 `AppEventListenerRegistrationProblem`으로 보고됩니다. 주의할 점이 하나 있습니다. 라이브러리는 Griptape Nodes가 시작되는 동안 로드되므로, `AppInitializationComplete`에 대한 리스너는 자신의 라이브러리를 로드한 그 시작 과정을 수신하지 못합니다. 그런 작업은 대신 [`after_library_nodes_loaded`](#after_library_nodes_loaded)에서 하세요.

### `validate_flow_before_run` {: #validate_flow_before_run }

```python
def validate_flow_before_run(self, flow: ControlFlow, nodes: list[BaseNode]) -> list[Exception] | None: ...
```

프로세스에 로드된 모든 라이브러리에 대해, 사용자가 시작한 새로운 진입점(플로우 시작 또는 단일 노드 해석)에서 모든 노드의 자체 `validate_before_workflow_run()`이 실행된 직후이자 진입점의 어떤 노드도 실행되기 전에 라이브러리당 한 번씩 실행됩니다. `nodes`는 사용자의 라이브러리가 소유한 노드뿐만 아니라 해당 진입점이 실행하려는 모든 노드이므로, 라이선스 한도에 대한 노드 수 확인, 함께 나타나서는 안 되는 두 노드 타입 확인, 누락된 필수 노드 확인처럼 여러 노드를 한꺼번에 살펴봐야만 의미가 있는 규칙을 구현하는 곳입니다. `nodes`에는 그룹 내부에 중첩된 노드들도 포함됩니다.

이 훅은 이 페이지에 있는 훅 중 유일하게 알림 전용(notification only)이 **아닌** 훅입니다. 다른 모든 훅(특히 실행을 감시하지만 관찰만 할 수 있는 [`get_execution_event_listeners`](#get_execution_event_listeners))은 알림 전용이며, 예외를 발생시키는 콜백은 로그에 기록된 뒤 무시되고 실행은 계속 진행됩니다. 반면 여기서는 비어 있지 않은 반환값을 반환하거나 예외를 발생시키면 **플로우 시작이 중단됩니다**:

```python
class LicenseLibrary(AdvancedNodeLibrary):
    def validate_flow_before_run(self, flow: ControlFlow, nodes: list[BaseNode]) -> list[Exception] | None:
        if len(nodes) > self._max_nodes_per_run:
            return [RuntimeError(f"Flow '{flow.name}' exceeds the node limit for this license.")]
        return None
```

반환한 예외들은 노드의 자체 `validate_before_workflow_run()`에서 발생한 예외들과 동일한 리스트에 들어가며, 호출자는 이를 시작된 후 실패한 실행이 아니라 검증 실패(validation failure)로 보게 됩니다.

이 메커니즘의 제약 사항:

- **모든 라이브러리의 훅이 실행됩니다.** 한 곳에서 실패하더라도 엔진은 나머지 라이브러리를 계속 확인합니다. 이미 노드별 `validate_before_workflow_run()` 실패가 처리되는 방식과 동일하게, 등록된 모든 라이브러리의 훅이 실행되고 모든 실패가 수집됩니다. 다음 문제를 찾기 위해 한 라이브러리의 거부를 먼저 고치고 다시 실행할 필요가 없습니다.
- **빠르게 처리하세요.** 실행이 시작되기 전에 이 훅이 반환될 때까지 기다립니다.
- **`nodes`에 포함되는 항목은 진입점에 따라 다릅니다.** 노드를 지정하지 않고 플로우를 시작하면 그룹(일반 `BaseNodeGroup` 또는 `SubflowNodeGroup`, 모든 깊이) 내부에 중첩된 노드를 포함하여 플로우의 모든 노드가 전달됩니다(`SubflowNodeGroup`의 자식 노드들은 그룹 자체의 `nodes`에 속하며 그룹이 실행될 때는 별도의 플로우에 속하므로, 이렇게 포함하지 않으면 최상위 플로우만 보는 검사에서는 보이지 않게 됩니다). 특정 노드부터 플로우를 시작하면 이미 실행되어 다시 실행되지 않을 업스트림 노드를 포함하여 해당 노드의 연결된 컴포넌트(connected component)에 있는 모든 노드가 전달됩니다. 단일 노드를 해석(`ResolveNodeRequest`)하면 플로우의 나머지 부분이 아니라 해당 노드 자체의 의존성 체인만 전달됩니다. `WorkflowNode` 자체의 서브플로우는 모든 경우에서 제외됩니다. 노드가 실행을 시작할 때 비로소 빌드되므로 사전에 확인할 대상이 없기 때문입니다.
- **연속 실행마다 호출되는 것이 아니라 새로운 진입점마다 한 번만 호출됩니다.** 서브플로우나 루프 반복 시작(예: `ForEachGroupNode` 본문)은 새로운 실행이 아니라 이미 진입점에서 검증된 실행의 자동 연속이므로 라이브러리 훅을 다시 호출하지 않습니다.

## 매니페스트에 나열하지 않고 노드 타입 등록하기 (Registering node types without listing them in the manifest) {: #registering-node-types-without-listing-them-in-the-manifest }

노드 집합이 데이터 기반이거나 생성되거나, 매니페스트를 손으로 관리하기 번거로울 만큼 크다면, 매니페스트에 `"nodes": []`를 그대로 두고 `before_library_nodes_loaded`에서 정의를 합성할 수 있습니다.

이것이 가능한 이유는 [로드 순서](#the-load-sequence)의 6단계와 7단계 때문입니다. 훅이 먼저 실행되고, `library_data`는 엔진이 다음에 읽는 것과 같은 객체이며, `library_data.nodes`는 평범한 리스트입니다.

```python
class MyLibrary(AdvancedNodeLibrary):
    def before_library_nodes_loaded(self, library_data, library) -> None:
        library_data.nodes.extend(
            NodeDefinition(
                class_name=spec["class_name"],
                file_path="generated_nodes.py",
                metadata=NodeMetadata(
                    category="dynamic",
                    description=spec["description"],
                    display_name=spec["display_name"],
                ),
            )
            for spec in load_specs()
        )
```

편집기가 읽는 어떤 것도 매니페스트의 `nodes` 목록에서 오지 않습니다. `ListNodeTypesInLibrary`와 `GetAllInfoForLibrary`는 모두 메모리상의 `Library`를 읽으므로, 합성된 노드 타입은 선언된 것과 똑같이 노드 팔레트에 나타납니다. 카테고리는 여전히 매니페스트에서 읽으므로, 합성할 모든 카테고리를 선언하세요. 노드의 카테고리를 선언된 키와 대조해 검증하는 곳은 없으므로 불일치는 조용히 실패합니다. 노드 타입은 정상적으로 등록되지만, 편집기에는 그 노드를 분류할 카테고리가 없습니다.

이 방식으로 추가한 정의는 직접 작성한 정의와 구별되지 않으며, 따라서 로더의 동작을 그대로 물려받습니다. 지연 모듈 로딩, 많은 클래스가 공유하더라도 파일당 한 번만 메모이즈되는 임포트, 저장된 워크플로우·복사한 노드·이미지가 클래스가 정의한 값을 다시 만들 수 있게 하는 안정적인 네임스페이스 별칭(stable-namespace aliasing), 노드별 문제 보고, 올바른 적합도(fitness)가 그것입니다.

### 클래스는 어디에서 오는가 (Where the classes come from) {: #where-the-classes-come-from }

엔진은 `NodeDefinition.file_path`의 파일을 가져온 뒤 `getattr(module, class_name)`을 호출해 노드 타입을 해석합니다. 모듈 수준 `__getattr__`([PEP 562](https://peps.python.org/pep-0562/))이 이를 충족하므로, `class` 문 하나 없이도 파일 하나가 라이브러리의 모든 노드 타입을 뒷받침할 수 있습니다.

```python
def __getattr__(name: str) -> type[DataNode]:
    spec = find_spec(name)
    if spec is None:
        msg = f"module {__name__!r} has no attribute {name!r}"
        raise AttributeError(msg)
    node_class = build_node_class(spec)
    globals()[name] = node_class  # cache: next lookup skips __getattr__
    return node_class
```

만든 클래스는 모듈 전역에 캐시하세요. 같은 노드 타입을 두 번 조회하면 같은 객체를 반환해야 합니다. 엔진이 해석된 클래스를 캐시하고 `isinstance` 검사가 그 클래스와 비교하기 때문입니다.

!!! warning "클래스를 만들 때는 `__module__`을 명시적으로 설정하세요"

    `type(name, bases, namespace)`는 현재 모듈을 자동으로 알려 주지 않습니다. 네임스페이스에 `__module__` 키가 없으면 클래스 생성은 호출 프레임의 전역에서 `__name__`을 읽습니다. `BaseNode` 서브클래스는 `ABCMeta`를 가지므로 그 프레임은 표준 라이브러리의 `abc` 모듈 안에 있고, 결국 클래스가 `__module__ == "abc"`를 갖게 됩니다.

    로드할 때는 아무 문제도 나타나지 않습니다. 실패는 나중에 드러납니다. 저장된 워크플로우를 다시 열 때 `__module__`에서 `__qualname__`을 조회하므로, 클래스가 정의한 값이 클래스가 아닌 일반 데이터로 돌아옵니다. 둘 다 명시적으로 전달하세요.

    ```python
    return type(
        spec["class_name"],
        (DataNode,),
        {
            "__init__": __init__,
            "process": process,
            "__module__": __name__,
            "__qualname__": spec["class_name"],
        },
    )
    ```

### 클래스를 직접 등록하면 안 되는 이유 (Why not register classes directly?) {: #why-not-register-classes-directly }

`Library.register_new_node_type()`과 `Library.register_lazy_node_type()`은 공개 API이며, `after_library_nodes_loaded`에서 호출해도 동작하는 노드 타입이 등록됩니다. 그래도 두 가지 이유로 정의를 합성하는 방식을 권장합니다.

- **적합도 (Fitness).** 엔진은 7단계의 매니페스트 기반 루프를 보고 라이브러리가 성공적으로 로드되었는지 판단합니다. `"nodes": []`인 라이브러리가 after 훅에서 모든 것을 등록하면, 노드 타입이 정상적으로 등록되었더라도 `UNUSABLE`로 평가되고 등록이 실패로 보고됩니다.
- **안정적인 네임스페이스.** 로더는 저장된 워크플로우를 다시 열 때 `griptape_nodes.node_libraries.<library>.<file>`이 해석되도록 대기 중인 안정 모듈 로더(stable-module loader)도 등록합니다. 클래스를 직접 등록하면 이 과정이 생략되며, 그 문제는 사용자가 직접 책임져야 합니다.

### 제한 사항 (Limitations) {: #limitations }

- **선언 검증은 매니페스트만 봅니다.** `model_usage`와 `model_provider_usage` 참조 검증은 디스크에서 읽은 매니페스트에 대해 실행되므로, 합성된 노드의 해당 선언은 검사되지 않습니다. 잘못된 모델 참조는 로드 시점이 아니라 런타임에 실패합니다.
- **노드 이름 충돌 검사는 그대로 적용됩니다.** 합성된 클래스 이름도 선언된 이름과 같은 라이브러리 간 충돌 검사를 거치며, 생성된 이름도 똑같이 쉽게 충돌합니다. 접두사를 붙이세요.

## 예제 (Examples) {: #examples }

완전히 동작하는 라이브러리 일곱 개입니다. 어느 폴더든 워크스페이스의 `libraries` 디렉터리에 복사하고, 편집기의 라이브러리 설정에서 등록한 뒤 엔진을 다시 시작하세요.

### 예제: 요청 타입을 제공하는 라이브러리 (Example: a library that serves a request type) {: #example-a-library-that-serves-a-request-type }

`ConvertColorspaceRequest`를 소유하고, 고급 라이브러리에서 이를 제공하며, 자체 노드에서 소비하는 라이브러리입니다.

- [`griptape_nodes_library.json`](example_request_handler_library/griptape_nodes_library.json): 노드 하나와 고급 라이브러리를 선언하는 매니페스트
- [`colorspace_events.py`](example_request_handler_library/colorspace_events.py): `PayloadRegistry`에 등록된 요청 및 결과 페이로드
- [`advanced_library.py`](example_request_handler_library/advanced_library.py): `get_request_handlers`에서 핸들러를 반환하고 이를 구현
- [`nodes.py`](example_request_handler_library/nodes.py): `process()`에서 요청을 디스패치하고 실패를 처리하는 노드

**Convert Colorspace** 노드를 추가하고, `color`를 `[0, 0.5, 1]`로, `source`를 `rgb`로, `target`을 `hsv`로 설정한 뒤 실행하세요. 같은 엔진의 다른 어떤 라이브러리도 이제 `ConvertColorspaceRequest`를 보내 같은 답을 받을 수 있습니다.

### 예제: 노드 타입을 동적으로 등록하는 라이브러리 (Example: a library that registers node types dynamically) {: #example-a-library-that-registers-node-types-dynamically }

매니페스트에는 노드를 하나도 선언하지 않고 JSON 파일에서 노드 타입 네 개를 등록하는 라이브러리입니다.

- [`griptape_nodes_library.json`](example_dynamic_library/griptape_nodes_library.json): `"nodes": []`와 선언된 카테고리 하나가 있는 매니페스트
- [`node_specs.json`](example_dynamic_library/node_specs.json): 노드 집합의 원본이 되는 데이터
- [`advanced_library.py`](example_dynamic_library/advanced_library.py): `before_library_nodes_loaded`에서 스펙마다 `NodeDefinition` 하나를 합성
- [`generated_nodes.py`](example_dynamic_library/generated_nodes.py): 각 `DataNode` 서브클래스를 필요할 때 만드는 모듈 `__getattr__`

**Dynamic** 카테고리에 노드 네 개가 보여야 합니다. `node_specs.json`에 기존 `operator` 값을 재사용하는 항목을 추가하고 다시 시작하면, 매니페스트나 Python 코드를 전혀 바꾸지 않아도 다섯 번째 노드가 나타납니다.

### 예제: 모든 노드 실행 시간을 측정하는 라이브러리 (Example: a library that times every node run) {: #example-a-library-that-times-every-node-run }

그룹과 루프 안의 노드를 포함해 워크플로우의 모든 노드가 걸린 시간과 각 실행이 어떻게 끝났는지를 기록하는 라이브러리입니다.

- [`griptape_nodes_library.json`](example_node_timing_library/griptape_nodes_library.json): 노드 하나와 고급 라이브러리를 선언하는 매니페스트
- [`advanced_library.py`](example_node_timing_library/advanced_library.py): `NodeStartProcessEvent`와 `NodeFinishProcessEvent`를 수신하고, 백그라운드 스레드에서 노드 실행당 로그 한 줄을 기록
- [`nodes.py`](example_node_timing_library/nodes.py): 측정할 대상이 있도록 지정한 초만큼 기다리는 **Wait** 노드

**Wait** 노드 두 개를 추가하고 서로 다른 `seconds`를 지정한 뒤 연결하고 워크플로우를 실행하세요. 엔진 로그에 각각에 대해 `Wait_1 (WaitNode) succeeded in 2.00s` 같은 줄이 남습니다. **Wait** 노드를 **ForEach Group** 안에 넣으면 반복마다 한 줄과 그룹에 대한 한 줄이 남습니다. 측정 결과를 다른 곳으로 보내려면 `_on_finish`의 로깅 호출만 바꾸면 되며, 라이브러리의 나머지는 그대로입니다.

### 예제: 모든 노드 실행의 입력을 기록하는 라이브러리 (Example: a library that logs the inputs of every node run) {: #example-a-library-that-logs-the-inputs-of-every-node-run }

`NodeStartProcessEvent`는 노드의 이름은 알려 주지만 파라미터 값은 전혀 담고 있지 않습니다. 모델, 프롬프트 또는 다른 입력이 필요한 라이브러리는 이벤트가 도착할 때 요청으로 그 값을 읽습니다.

- [`griptape_nodes_library.json`](example_node_inputs_library/griptape_nodes_library.json): 고급 라이브러리를 선언하고 자체 노드는 없는 매니페스트
- [`advanced_library.py`](example_node_inputs_library/advanced_library.py): 각 `NodeStartProcessEvent`마다 노드의 파라미터를 나열하고, 입력 또는 속성 값을 받는 파라미터만 남기고, 각 값을 읽어 백그라운드 스레드에서 노드 실행당 JSON 객체 하나를 기록

노드가 없는 라이브러리도 유효합니다. `nodes` 목록은 비어 있지만 라이브러리는 여전히 로드되고 리스너를 등록합니다.

아무 워크플로우나 실행하세요. 입력이 있는 노드마다 엔진 로그에 다음과 같은 줄이 남습니다.

```json
{"node_name": "Agent", "node_type": "Agent", "execution_id": "cd88...", "inputs": {"model": "claude-sonnet-5", "prompt": "Write a haiku about rain."}}
```

출력에 대해 알아 둘 점은 다음과 같습니다.

- **값은 노드가 시작될 때 가지고 있는 값입니다.** 노드에 직접 입력한 프롬프트와 상위 노드에서 연결해 받은 프롬프트는 엔진이 이미 연결을 해석했으므로 모두 텍스트로 나타납니다.
- **루프 본문 안의 노드는 대상이 아닙니다.** 루프는 본문을 캔버스 노드의 복사본으로 실행합니다. 이벤트는 캔버스 노드를 가리키는데, 이 노드는 루프가 시작되기 전의 값을 그대로 갖고 있습니다. 따라서 루프 안의 노드는 반복마다 해당 반복이 사용하는 항목이 아니라 같은 값을 기록합니다. 루프 밖의 노드는 올바르게 기록됩니다.
- **긴 텍스트는 잘립니다.** 500자를 넘는 텍스트는 줄여서 기록하며, 로그 줄에 원래 길이가 표시됩니다. 조정하려면 `MAX_VALUE_CHARS`를 변경하세요.
- **객체는 타입만 표시됩니다.** 이미지, 오디오 클립, 드라이버는 `<ImageUrlArtifact>` 같은 타입 이름으로 나타납니다.
- **모델 파라미터 이름이 항상 `model`은 아닙니다.** 라이브러리마다 `model`, `model_name`, `model_id`로 이름을 붙입니다. 이 예제는 모든 입력 파라미터를 기록하므로 이름을 알 필요가 없습니다.
- **프롬프트가 로그에 들어갑니다.** 이 예제는 전체 입력을 엔진 로그에 기록합니다. 워크플로우에서 중요하다면 자체 저장소로 보내거나 비밀 값을 담은 파라미터를 제외하세요. `execution_id`는 `NodeFinishProcessEvent`의 값과 일치하므로, 같은 실행에 대한 타이밍 예제의 줄과 결합할 수 있습니다.

### 예제: 차단 용어가 나오면 실행을 취소하는 라이브러리 (Example: a library that cancels a run on blocked terms) {: #example-a-library-that-cancels-a-run-on-blocked-terms }

선택한 파라미터에서 선택한 단어를 검사하고, 발견하면 플로우를 취소하는 라이브러리입니다. 이는 최선의 노력(best-effort) 검사이지 규정 준수 통제가 아닙니다. 프롬프트가 프로바이더에 이미 도달했을 수 있으며 루프 안의 노드는 전혀 검사되지 않습니다(둘 다 아래에서 다룹니다). 반드시 강제해야 하는 사항에는 이 절의 끝에서 보여 주는 것처럼 예외를 발생시키는 노드를 사용하세요.

- [`griptape_nodes_library.json`](example_node_blocked_terms_library/griptape_nodes_library.json): 고급 라이브러리를 선언하고 자체 노드는 없는 매니페스트
- [`advanced_library.py`](example_node_blocked_terms_library/advanced_library.py): 각 `NodeStartProcessEvent`마다 `BLOCKED_TERMS_BY_PARAMETER`에 이름이 있는 파라미터를 읽고, 차단 용어가 포함되어 있으면 해당 노드의 플로우에 대해 `CancelFlowRequest`를 전송

용어는 파라미터 이름별로 설정합니다.

```python
BLOCKED_TERMS_BY_PARAMETER = {
    "prompt": ("CONFIDENTIAL",),
}
```

- 각 키는 파라미터 이름입니다. `"prompt"`는 `prompt`라는 이름의 파라미터를 가진 모든 노드의 해당 파라미터를 검사합니다.
- 키 `"*"`는 모든 노드의 모든 텍스트 입력을 검사합니다.
- 일치 여부는 대소문자를 구분하지 않습니다. 텍스트 값만 검사됩니다.

**Agent** 노드의 프롬프트에 `CONFIDENTIAL`이 들어 있는 워크플로우를 실행하세요. 엔진 로그에 `Agent_1 contains blocked term 'CONFIDENTIAL'. Cancelled flow ControlFlow_1: CancelFlowResultSuccess` 같은 경고가 남고, 편집기에서 플로우가 취소된 것으로 표시됩니다.

이 예제에서는 세 가지가 특히 틀리기 쉽습니다.

- **취소는 엔진의 이벤트 루프에서 실행됩니다.** 동기 `GriptapeNodes.handle_request`는 핸들러를 임시 루프에서 실행하므로 취소가 "attached to a different loop"라는 오류로 실패합니다. 이 예제는 `asyncio.run_coroutine_threadsafe`로 엔진의 루프에 `GriptapeNodes.ahandle_request`를 예약합니다. 이 호출은 즉시 반환되므로 리스너가 빠르게 유지됩니다.
- **이 방식은 실행을 취소할 뿐, 노드가 시작되는 것을 막지는 않습니다.** 리스너는 알림 전용이며, 취소는 노드가 시작되는 도중에 요청됩니다. 취소가 효력을 발휘할 때 노드는 이미 실행 중일 수 있으므로, 프롬프트가 모델 프로바이더에 도달할 수도 있습니다. 차단된 프롬프트가 절대 전송되어서는 안 된다면, 모델 노드 앞에 텍스트에 해당 용어가 있을 때 오류를 발생시키는 노드를 두세요. 예외를 발생시키는 노드는 다음 노드가 시작되기 전에 실행을 중단합니다. 이 목록 뒤의 스케치를 참조하세요.
- **루프 본문 안의 노드는 대상이 아닙니다.** 검사는 루프가 시작되기 전의 값을 가진 캔버스 노드를 읽습니다. **ForEach**가 각 항목을 **Agent**의 `prompt`에 공급할 때, 해당 용어가 들어 있는 항목은 실행을 취소하지 않습니다. 이 예제는 리스트 안쪽도 들여다보지 않으므로 루프에 공급하는 리스트도 검사할 수 없습니다. 이는 현재의 제한 사항입니다. 라이브러리는 아직 루프의 항목을 검사하거나 중단할 수 없습니다.

규칙을 강제하는 노드는 `process`에서 예외를 발생시키므로, 다음 노드가 시작되기 전에 실행이 중단됩니다. 이 스케치는 텍스트 입력 하나를 가지며, 텍스트에 문제가 없으면 그대로 전달합니다.

```python
class BlockedTermsGate(DataNode):
    def __init__(self, name: str, metadata: dict[Any, Any] | None = None) -> None:
        super().__init__(name, metadata)
        self.add_parameter(ParameterString(name="text", tooltip="Text to check", allow_output=False))
        self.add_parameter(ParameterString(name="checked_text", tooltip="The text, if it is clean", allow_input=False))

    def process(self) -> None:
        text = self.get_parameter_value("text") or ""
        for term in BLOCKED_TERMS:
            if term.lower() in text.lower():
                msg = f"Attempted to pass the text on. Failed because it contains the blocked term '{term}'."
                raise ValueError(msg)
        self.parameter_output_values["checked_text"] = text
```

이 노드를 텍스트를 만드는 노드와 모델 노드 사이에 연결하세요. 더 자세한 정보와 함께 오류를 발생시키는 방법은 [오류 처리 (Error handling)](error_handling.md)를 참조하세요.

### 예제: 노드 출력을 검사하는 라이브러리 (Example: a library that checks node outputs) {: #example-a-library-that-checks-node-outputs }

`NodeFinishProcessEvent`는 실행이 어떻게 끝났는지 알려 주지만 노드의 출력 값은 전혀 담고 있지 않습니다. 노드가 만든 결과를 확인해야 하는 라이브러리는 이벤트가 도착할 때 요청으로 값을 읽습니다. 이는 노드가 실행되기 전에 입력을 검사하는 차단 용어 예제의 거울상입니다.

- [`griptape_nodes_library.json`](example_node_output_check_library/griptape_nodes_library.json): 고급 라이브러리를 선언하고 자체 노드는 없는 매니페스트
- [`advanced_library.py`](example_node_output_check_library/advanced_library.py): 성공한 실행에 대한 각 `NodeFinishProcessEvent`마다 `FLAGGED_TERMS_BY_PARAMETER`에 이름이 있는 파라미터를 읽고, 텍스트 값에 표시 대상 용어가 포함되어 있으면 경고를 기록

용어는 차단 용어 예제와 같은 방식으로 파라미터 이름별로 설정합니다.

```python
FLAGGED_TERMS_BY_PARAMETER = {
    "output": ("CONFIDENTIAL",),
}
```

**Agent** 노드가 텍스트에 `CONFIDENTIAL`을 넣어 답하는 워크플로우를 실행하세요. 엔진 로그에 `Agent_1 (Agent) output 'output' contains flagged term 'CONFIDENTIAL'. execution_id=cd88...` 같은 경고가 남습니다.

이 예제에서 알아 둘 점은 다음과 같습니다.

- **보고만 하며 아무것도 바꾸지 않습니다.** 노드는 이미 끝났으므로 출력은 이미 노드에 있고 다음 노드로 이미 흘러가고 있을 수 있습니다. 표시된 항목에 대응하려면 [차단 용어 예제](#example-a-library-that-cancels-a-run-on-blocked-terms)처럼 `CancelFlowRequest`를 보내되, 취소가 적용되기 전에 다음 노드가 시작될 것을 예상하세요.
- **성공한 실행만 검사합니다.** 실패했거나 취소된 노드에는 완료된 출력이 없습니다.
- **텍스트는 로그에 남지 않습니다.** 경고에는 노드, 파라미터, 용어의 이름만 나옵니다. 텍스트가 필요하면 추가하되, 출력도 프롬프트만큼 민감할 수 있음을 기억하세요.
- **텍스트만 검사합니다.** 이미지나 기타 객체는 건너뜁니다.

### 예제: 플로우 실행을 차단하는 라이브러리 (Example: a library that blocks a flow from running) {: #example-a-library-that-blocks-a-flow-from-running }

디스크의 플래그 파일로 전환되어 엔진을 재시작하지 않고도 터미널에서 통과/실패를 바꿀 수 있는, 플로우 시작을 아예 거부하는 라이브러리입니다:

- [`griptape_nodes_library.json`](example_flow_validation_library/griptape_nodes_library.json): 고급 라이브러리를 선언하고 자체 노드는 없는 매니페스트
- [`advanced_library.py`](example_flow_validation_library/advanced_library.py): `validate_flow_before_run`을 구현하여 플래그 파일이 존재할 때마다 예외를 반환

```sh
touch /tmp/gtn_flow_validation_should_fail   # 다음 플로우 시작이 차단됨
rm /tmp/gtn_flow_validation_should_fail      # 다음 플로우 시작이 성공함
```

아무 워크플로우나 실행해 보세요. 플래그 파일이 있으면 노드가 하나도 실행되기 전에 `StartFlowRequest`가 실패하며, 반환하거나 발생시킨 예외가 그대로 전달되므로 `result_details`에 라이브러리 이름이 포함된 예제 자체 메시지가 담깁니다. 파일을 제거하면 동일한 플로우가 정상적으로 실행됩니다. 단일 노드 해석(`ResolveNodeRequest`)도 동일한 방식으로 차단됩니다. 서브플로우나 루프 반복 시작은 어느 쪽이든 영향을 받지 않습니다. 이는 자체적인 새 진입점이 아니라 이미 진입점에서 검증을 마친 실행의 자동 연속이기 때문입니다.
- **루프 본문 안의 노드는 대상이 아닙니다.** 이벤트는 캔버스 노드를 가리키는데, 이 노드는 루프 전체가 끝난 뒤에야 마지막 반복의 출력만 받습니다. 루프가 진행되는 동안에는 검사가 오래된 출력을 읽게 됩니다.
