# 트랜스포트 (Transports): 엔진에 연결하기 {: #transports-connecting-into-the-engine }

Griptape Nodes 엔진은 워크플로우를 실행하는 프로그램입니다. 에디터는 엔진과 통신하는 한 가지 방법일 뿐이며, 유일한 방법은 아닙니다. 파이프라인 스크립트, DCC 내부의 패널, 스튜디오 대시보드, 터미널의 명령 등도 모두 엔진에 요청을 보내고 결과를 읽어올 수 있습니다.

**트랜스포트 (transport)**는 외부 프로그램이 엔진에 접속하는 데 사용하는 연결입니다. [MCP 서버](mcp/index.md)를 설정했다면 이미 그곳에서 트랜스포트(stdio, SSE, streamable HTTP, WebSocket)를 선택한 것입니다. 엔진 트랜스포트도 같은 개념이며 방향만 반대입니다. 엔진이 서버에 연결하는 대신, 사용자의 프로그램이 엔진에 연결합니다.

## 트랜스포트 선택하기 (Choosing a transport) {: #choosing-a-transport }

| 트랜스포트         | 접속 가능한 위치                 | 응답 수신 | 기본 활성화                               | 적합한 용도                                                     |
| ------------------ | -------------------------------- | --------- | ----------------------------------------- | --------------------------------------------------------------- |
| `local_socket`     | 같은 머신의 프로그램             | 예        | 예                                        | `gtn request` 명령, 로컬 에이전트 및 스크립트                   |
| `websocket_direct` | `ws://127.0.0.1:18125`           | 예        | 아니요                                    | 같은 머신의 에디터, DCC 패널, 커스텀 프런트엔드                 |
| `http_direct`      | `http://127.0.0.1:18126`         | 아니요    | 아니요                                    | 요청만 보내고 잊는(fire-and-forget) 스크립트, 웹훅, 렌더 팜 훅, 간단한 웹 페이지 |
| `websocket_api`    | Griptape Cloud를 통해 어디서나   | 예        | 예, Griptape Cloud API 키가 설정된 경우   | 브라우저의 에디터로 다른 머신의 엔진을 제어                     |

간단한 기준은 다음과 같습니다.

- **한 머신 안에서만 사용하나요?** `local_socket` 또는 `websocket_direct`를 사용하세요. 데이터가 머신 밖으로 나가지 않습니다.
- **작업을 시작하기만 하면 되나요?** `http_direct`를 사용하세요. HTTP POST를 보낼 수 있는 프로그램이면 모두 사용할 수 있으며, 연결을 계속 열어 둘 필요가 없습니다.
- **응답이 필요한가요?** `local_socket` 또는 `websocket_direct`를 사용하세요. `http_direct`는 수신만 합니다. 요청이 도착했다는 확인만 돌려주며, 결과는 전송이 가능한 트랜스포트를 통해 전달됩니다([결과 받기](#getting-results-back) 참조).
- **에디터와 엔진이 서로 다른 머신에 있나요?** `websocket_api`를 사용하세요. [에디터와 애플리케이션의 통신 방식](../architecture.md#how-the-editor-reaches-the-application)을 참조하세요.

여러 트랜스포트를 동시에 실행할 수 있습니다. 엔진은 모든 트랜스포트에서 응답합니다.

로컬 트랜스포트(`local_socket`, `websocket_direct`, `http_direct`)는 엔진에 라이선스 또는 Griptape Cloud API 키(`GT_CLOUD_API_KEY`, `gtn init`이 설정)가 있을 때만 시작됩니다. 둘 다 없으면 엔진은 해당 트랜스포트에 필요하다는 로그를 남기고 트랜스포트를 켜지 않습니다.

## 자격 증명 (Credentials) {: #credentials }

자체 서버가 루프백(loopback, 기본값)에 있을 때 에디터는 자동으로 자신을 인증하므로 거기에는 별도로 설정할 것이 없습니다. 루프백이 아닌 주소에 바인딩된 경우에는 `/local-config.json`이 `engineAccessToken: null`을 제공하므로 에디터에도 보낼 토큰이 없습니다. 이 섹션의 나머지 내용은 사용자가 직접 만든 스크립트, DCC 패널 및 커스텀 프런트엔드를 위한 것입니다.

`websocket_direct` 또는 `http_direct`에 대한 모든 연결은 자격 증명(엔진 액세스 토큰 또는 Griptape Cloud 연결 권한(connect grant))을 제시해야 합니다. 이는 브라우저에 열려 있는 웹 페이지와 다른 컴퓨터의 접근을 차단합니다. 단, 사용자의 컴퓨터에서 실행되는 프로그램을 막지는 못합니다. 에디터 서버가 `127.0.0.1`에 바인딩되어 있으면 다른 사용자 계정으로 실행되는 프로그램을 포함해 해당 컴퓨터의 모든 프로그램이 에디터 서버에서 토큰을 읽을 수 있습니다.

에디터의 **Settings > MCP Servers > Connect Other Apps**에서 토큰을 가져오세요([토큰 (Token)](mcp/external_clients.md#token) 참조). 이 토큰은 MCP뿐만 아니라 모든 트랜스포트에서 작동합니다.

- **브라우저 외부의 모든 클라이언트**(스크립트, DCC 패널, 커스텀 프런트엔드)는 WebSocket 업그레이드 또는 HTTP 요청 시 `Authorization: Bearer <token>` 헤더로 이를 전송합니다. 연결 권한(connect grant)은 `http_direct`에서만 해당 헤더에 들어갑니다. `websocket_direct`에서 업그레이드에 담긴 연결 권한은 외부에서 연결해 들어오는 다른 엔진용이므로, 일반 클라이언트는 아래의 `authenticate` 프레임으로 연결 권한을 보냅니다.

- **`websocket_direct`에 연결하는 브라우저**는 WebSocket 업그레이드 시 헤더를 설정할 수 없으므로, 대신 연결의 첫 번째 프레임으로 자격 증명을 전송합니다:

    ```json
    {"type": "authenticate", "payload": {"credential": "<token>"}}
    ```

    엔진은 `{"type": "authenticated"}`로 응답하며 그때까지는 다른 프레임을 처리하지 않습니다. `http_direct`에 POST 요청을 보내는 브라우저는 WebSocket 업그레이드가 아니므로 다른 클라이언트와 마찬가지로 `Authorization` 헤더를 전송합니다.

| 자격 증명 전송 위치                        | 거부 동작                                                                                                                                                                                                                                                                                        |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `websocket_direct`, 업그레이드 `Origin`    | 업그레이드가 Griptape Nodes 에디터가 아니거나 `transport_allowed_origins`에 나열되지 않은 `Origin`(브라우저 페이지)을 지정하면 자격 증명을 확인하기 전에 `403`으로 업그레이드가 거부됩니다. 스크립트나 DCC 패널처럼 `Origin`을 보내지 않는 클라이언트는 영향을 받지 않습니다.                    |
| `http_direct`, `Authorization` 헤더        | 누락되었거나 유효하지 않은 자격 증명에 대해서는 `WWW-Authenticate: Bearer`와 함께 `401`을 반환합니다. 만료되었거나 다른 엔진 또는 조직용이거나 엔진이 아직 확인할 수 없는 연결 권한에 대해서는 `403`을 반환합니다.                                                                             |
| `websocket_direct`, `Authorization` 헤더   | WebSocket이 열리기 전에 업그레이드가 거부됩니다(유효하지 않은 토큰은 `401`, `http_direct`와 동일하게 거부된 연결 권한은 `403`). 여기의 연결 권한은 외부에서 연결해 들어오는 다른 엔진만 허용하므로, 이를 보낸 클라이언트가 `identify` 프레임 이외의 것을 보내면 `1008`로 연결이 닫힙니다. |
| `websocket_direct`, `authenticate` 프레임  | 자격 증명이 누락되었거나 유효하지 않거나 거부된 경우, `authenticate` 이외의 프레임을 먼저 보낸 경우, 또는 5초 이내에 프레임을 보내지 않은 경우 `4401`로 연결이 닫힙니다.                                                                                                                       |
| `websocket_direct`, `authenticate` 프레임  | 엔진이 아직 자격 증명을 확인할 수 없을 때(엔진이 Griptape Cloud에 등록되기 전의 연결 권한이거나 읽을 수 없는 토큰인 경우) `1013`으로 연결이 닫힙니다. 연결을 다시 시도하세요.                                                                                                                   |

자격 증명을 전혀 보낼 수 없는 클라이언트의 경우, `GTN_REQUIRE_ENGINE_ACCESS_TOKEN=false`를 설정하면 로컬 프록시나 터널을 통하는 경우를 포함하여 루프백을 통해 엔진에 도달하는 연결을 자격 증명 없이도 허용합니다(그 외의 경로로 도착하는 연결에는 여전히 자격 증명이 필요함). 이 설정은 안전하지 않습니다. 이 컴퓨터에서 실행되는 모든 프로그램이 엔진을 제어할 수 있게 됩니다. 아래의 origin 검사는 여전히 적용됩니다.

## 트랜스포트 켜고 끄기 (Turning transports on and off) {: #turning-transports-on-and-off }

트랜스포트는 `griptape_nodes_config.json` 파일의 `transports` 키 아래에 트랜스포트 이름별로 설정합니다. 변경하려는 트랜스포트만 지정하면 되며, 나머지는 기본값을 유지합니다. 예를 들어 두 직접(direct) 트랜스포트를 모두 켜려면 다음과 같이 합니다.

```json
{
    "transports": {
        "websocket_direct": {"enabled": true},
        "http_direct": {"enabled": true}
    }
}
```

트랜스포트를 변경한 후에는 엔진을 재시작하세요. 구성 파일의 위치와 로드 순서는 [엔진 설정](configuration.md)을 참조하세요.

[`GTN_CONFIG_` 오버라이드](configuration.md#environment-variable-overrides)를 사용해 환경 변수로도 트랜스포트를 설정할 수 있습니다. 경로는 `transports`, 트랜스포트 이름, 설정 이름 순서이며 이중 밑줄로 연결합니다.

```bash
GTN_CONFIG_TRANSPORTS__HTTP_DIRECT__ENABLED=true gtn
GTN_CONFIG_TRANSPORTS__WEBSOCKET_DIRECT__PORT=19125 gtn
```

`transport_allowed_origins`는 목록이므로 다른 목록 설정과 마찬가지로 구성 파일에서만 설정할 수 있습니다. 환경 변수로 설정한 값은 목록이 아니므로 로그에 오류를 남기고 무시되며, 트랜스포트는 에디터 자체의 origin만 허용합니다.

### 설정 (Settings) {: #settings }

| 설정                                        | 기본값                               | 설명                                                                                                                                                                                                                                                                                                               |
| ------------------------------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `transports.local_socket.enabled`           | `true`                               | 로컬 소켓(Windows에서는 명명된 파이프)을 제공합니다.                                                                                                                                                                                                                                                               |
| `transports.websocket_direct.enabled`       | `false`                              | 로컬 WebSocket을 제공합니다.                                                                                                                                                                                                                                                                                       |
| `transports.websocket_direct.host`          | `127.0.0.1`                          | 수신 대기할 주소입니다.                                                                                                                                                                                                                                                                                            |
| `transports.websocket_direct.port`          | `18125`                              | 수신 대기할 포트입니다.                                                                                                                                                                                                                                                                                            |
| `transports.websocket_direct.advertise_url` | 없음                                 | 수신 대기 주소와 다를 때, 다른 프로그램이 이 엔진에 접속하는 데 사용해야 하는 `ws://` 또는 `wss://` 주소입니다(아래 참조).                                                                                                                                                                                         |
| `transports.http_direct.enabled`            | `false`                              | 로컬 HTTP 엔드포인트를 제공합니다.                                                                                                                                                                                                                                                                                 |
| `transports.http_direct.host`               | `127.0.0.1`                          | 수신 대기할 주소입니다.                                                                                                                                                                                                                                                                                            |
| `transports.http_direct.port`               | `18126`                              | 수신 대기할 포트입니다.                                                                                                                                                                                                                                                                                            |
| `transports.websocket_api.enabled`          | API 키가 있으면 `true`, 없으면 `false` | 원격 에디터가 이 엔진에 접속할 수 있도록 Griptape Cloud에 연결합니다. `GT_CLOUD_API_KEY`가 필요합니다.                                                                                                                                                                                                             |
| `transport_allowed_origins`                 | `[]`                                 | Griptape Nodes 에디터 외에 브라우저에서 `websocket_direct` 또는 `http_direct`를 호출할 수 있도록 허용할 웹 페이지입니다. 엔진의 [MCP 서버](mcp/external_clients.md)도 이 목록에 없는 origin의 브라우저 페이지를 거부하지만 CORS 헤더를 보내지 않으므로 어떤 페이지도 호출할 수 없습니다. `transports` 아래에 중첩되지 않는 최상위 설정입니다. [웹 페이지에서 호출하기](#calling-from-a-web-page)를 참조하세요. |

`advertise_url`은 엔진이 한 주소에서 수신 대기하지만 다른 주소로 접속되는 경우에 중요합니다. 예를 들어 컨테이너에서 실행하거나, 포트 매핑 뒤에 있거나, `0.0.0.0`에서 수신 대기하는 경우입니다. 예: `"advertise_url": "ws://render-node-12.local:18125"`.

!!! warning "필요한 경우가 아니라면 기본 호스트를 유지하세요"

    기본 호스트인 `127.0.0.1`은 같은 머신에서의 연결만 허용합니다. `host`를 `0.0.0.0` 또는 네트워크 주소로 설정하면 해당 포트에 접근할 수 있는 모든 머신이 엔진에 요청을 보낼 수 있습니다. 신뢰할 수 있는 네트워크에서만 이렇게 설정하세요.

    `127.0.0.1`에서도 머신에서 실행 중인 모든 프로그램이 엔진 액세스 토큰을 얻어 로컬 트랜스포트에 연결할 수 있습니다. 사용하는 트랜스포트만 켜세요.

### 설정이 잘못된 경우 (When a setting is wrong) {: #when-a-setting-is-wrong }

엔진은 시작할 때 각 트랜스포트의 설정을 확인합니다. 포트가 범위를 벗어난 것처럼 값이 잘못된 트랜스포트는 **꺼지며**, 엔진은 해당 트랜스포트와 문제를 알리는 경고를 로그에 남깁니다. origin 형식이 아닌 `transport_allowed_origins` 항목은 로그에 오류를 남기고 제외되며 트랜스포트는 켜진 상태로 유지됩니다. 다른 트랜스포트는 계속 시작됩니다. 철자가 틀린 설정 이름이나 엔진이 알지 못하는 트랜스포트 이름은 경고와 함께 무시됩니다.

Griptape Cloud API 키 없이 `websocket_api`를 켜면 역시 경고와 함께 꺼진 상태로 유지됩니다.

엔진에는 결과를 보낼 수 있는 트랜스포트가 최소 하나 필요합니다. `local_socket`, `websocket_direct` 또는 `websocket_api` 중 하나입니다. `http_direct`만으로는 충분하지 않습니다.

## 요청 보내기 (Sending requests) {: #sending-requests }

모든 트랜스포트는 동일한 요청을 전달합니다. 에디터가 노드를 생성하고, 파라미터 값을 설정하고, 플로우를 실행하는 등의 작업에 보내는 요청과 같습니다. 요청은 다음과 같은 JSON 메시지입니다.

```json
{
    "type": "EventRequest",
    "payload": {
        "event_type": "EventRequest",
        "request_type": "ListFlowsInCurrentContextRequest",
        "request_id": "my-request-1",
        "response_topic": "my-app/response",
        "request": {}
    }
}
```

- `request_type`은 요청의 이름이며, `request`에는 해당 요청의 필드가 들어갑니다. 예를 들어 `{}`와 함께 `StartFlowRequest`를 보내면 현재 열려 있는 플로우가 실행되며, `ListFlowsInCurrentContextRequest`는 이름으로 지정할 수 있는 플로우를 나열합니다.
- `request_id`는 원하는 임의의 문자열입니다. 결과에 이 값이 함께 돌아오므로 요청과 결과를 대응시킬 수 있습니다.
- `response_topic`은 결과가 전송되는 곳입니다. 프로그램에 맞는 이름을 정하고 해당 토픽을 수신하세요(다음 섹션 참조).
- `open_workflow_id`는 선택 사항입니다. 요청이 실행되는 열린 워크플로우(예: 탭에 열려 있는 워크플로우)를 지정합니다. 해당 id를 가진 열린 워크플로우가 없으면 요청은 `WorkflowNotOpenResultFailure`와 함께 실패하며 아무 작업도 하지 않습니다. 워크플로우가 아닌 엔진에 대한 요청은 `open_workflow_id`를 무시합니다. `EngineHeartbeatRequest`, 워크플로우 및 라이브러리 목록, `ClearAllObjectStateRequest`, 그리고 이름, id 또는 파일로 워크플로우를 여는 요청(`OpenWorkflowRequest`, `SetWorkflowContextRequest`, `RunWorkflowFromRegistryRequest`, `RunWorkflowFromScratchRequest`)이 여기에 해당합니다. `EnsureWorkflowAndFlowRequest`는 `open_workflow_id`가 지정한 워크플로우에서 동작하며, 생략하면 새 워크플로우를 엽니다. 워크플로우에서 동작하는 요청이 이를 생략하면, 열려 있는 워크플로우가 정확히 하나뿐이더라도 `WorkflowNotNamedResultFailure`와 함께 실패합니다. `open_workflow_id`로 워크플로우를 지정하세요. 경로를 확인하거나 폴더를 나열하는 것처럼 워크플로우 없이도 동작하는 요청은 생략하면 어떤 워크플로우에서도 동작하지 않으므로 `{workflow_dir}`과 `{workflow_name}`이 확인되지 않습니다. 다른 엔진이 `open_workflow_id` 없이 보낸 요청은 어떤 워크플로우에서도 동작하지 않습니다. 워크플로우를 열고 닫는 방법은 [열린 워크플로우](#open-workflows)에서 설명합니다. Python에서는 `RequestClient.request` 또는 `RequestClient.request_batch`에 `open_workflow_id`를 전달하세요.

에디터 내부의 Python에서 동일한 작업을 수행하는 방법은 [Retained Mode 스크립팅](../development/retained_mode.md)에서 설명합니다.

### 결과 받기 (Getting results back) {: #getting-results-back }

결과는 사용자가 지정한 `response_topic`으로, 해당 토픽을 구독한 모든 연결에 전달됩니다. `websocket_direct`와 `local_socket`에서는 다음을 보내 구독합니다.

```json
{"type": "subscribe", "topic": "my-app/response", "payload": {}}
```

이후 결과는 `type`이 `success_result` 또는 `failure_result`인 메시지로 도착하며, `payload` 안에 사용자의 `request_id`가 들어 있습니다. 결과의 `open_workflow_id`는 요청이 실행된 열린 워크플로우를 나타냅니다. 사용자가 지정한 워크플로우이거나, 생략한 경우 실행(run)이 보낸 요청에 대해서는 해당 실행의 워크플로우입니다. 하나의 워크플로우가 아닌 엔진에 대한 요청은 워크플로우를 지정했더라도 `null`입니다. 여기에는 `EngineHeartbeatRequest`와 워크플로우를 열고, 닫고, 이동하고, 삭제하는 요청(`OpenWorkflowRequest`, `CloseWorkflowRequest`, `ClearAllObjectStateRequest` 등)이 포함됩니다. 이 경우 아래 이벤트가 어떤 워크플로우를 열거나 닫았는지 알려 주며, 열기 결과는 `open_workflow`에 워크플로우를 담고 있습니다. 실행 전에 `WorkflowNotOpenResultFailure` 또는 `WorkflowNotNamedResultFailure`로 실패한 요청은 보낸 id(보내지 않았다면 `null`)를 명시하므로, 어떤 워크플로우에 대한 실패인지 구분할 수 있습니다.

플로우가 실행되는 동안 엔진은 실행 이벤트도 보냅니다. 어떤 노드가 실행 중인지, 변경되는 파라미터 값, 실행의 종료 등입니다. 각 이벤트는 `open_workflow_id`에 해당 워크플로우를 명시하며, 어느 워크플로우에도 속하지 않으면 `null`입니다. 게시(publish) 진행 상황은 게시 중인 워크플로우를 명시합니다.

로그 줄은 `LogHandlerEvent` 앱 이벤트로 도착합니다. 노드가 실행 중에 기록한 로그 줄은 `node_name`에 노드를, 앱 이벤트의 `open_workflow_id`에 해당 워크플로우를 명시합니다. 엔진의 다른 로그 줄에는 워크플로우가 명시되지 않습니다.

어떤 클라이언트가 워크플로우를 열거나 닫으면 엔진은 세션의 모든 연결에 이를 알립니다.

- `WorkflowOpenedEvent`는 `ListOpenWorkflowsRequest`가 나열하는 형식으로 `open_workflow`에 워크플로우를 담습니다. 로드된 워크플로우는 빌드가 끝난 후 한 번 알려지며, 그때까지는 `ListOpenWorkflowsRequest`와 하트비트(heartbeat)에서만 나열됩니다. 빌드에 실패하면 `WorkflowClosedEvent` 없이 워크플로우가 닫힙니다.
- `WorkflowClosedEvent`는 `workflow_id`에 워크플로우를 명시하며, 라이브러리 리로드나 프로젝트 전환으로 닫힌 경우를 포함해 닫힌 워크플로우마다 하나씩 보냅니다. 요청이 한 워크플로우를 닫고 다른 워크플로우를 여는 경우에는 열림 이벤트보다 먼저 옵니다. 저장은 어느 쪽도 보내지 않습니다.

열린 워크플로우의 `state`가 바뀔 때도 엔진이 알립니다. `WorkflowStateChangedEvent`는 `workflow_id`에 워크플로우를 명시하고 새 `state`를 담으며, 어느 클라이언트가 편집, 저장 또는 실행했는지와 관계없이 전송됩니다.

이름, 파일, 설명, 썸네일 또는 템플릿 플래그처럼 `ListOpenWorkflowsRequest`가 열린 워크플로우에 대해 나열하는 다른 항목이 바뀔 때는, 어느 요청이 변경했든 상관없이 `WorkflowDetailsChangedEvent`가 현재 상태의 워크플로우를 `open_workflow`에 담아 전달합니다.

### 열린 워크플로우 (Open workflows) {: #open-workflows }

워크플로우마다 탭이 있는 클라이언트는 세 가지 요청과 위의 이벤트들을 사용합니다.

- `ListOpenWorkflowsRequest`는 `engine_run_id`와 `open_workflows`의 열린 워크플로우를 반환하며, 각 항목은 `workflow_id`, `name`, `display_name`, `workflow_file_path`, `is_saved`, `has_active_flow`, `description`, `image`, `is_template`, `state`를 가집니다. 고유하지 않은 `display_name`을 표시하고, 워크플로우는 `workflow_id`로 지정하세요. 연결할 때 이 요청을 보내 탭의 워크플로우를 찾으세요. `workflow_file_path`는 워크플로우가 저장되지 않은 동안에만 `null`이며, 그때 `is_saved`는 false입니다. `image`는 워크플로우의 메타데이터와 동일한 방식으로(`save_workflow_thumbnail` 시츄에이션 아래의 파일 또는 URL) 썸네일을 지정합니다.
- `state`는 워크플로우가 무엇을 하고 있는지 알려 줍니다.
    - `has_unsaved_changes`는 요청이 워크플로우를 변경하면 true가 되고, 저장이 자체 파일에 기록되거나 이름 변경으로 파일이 이동하면 다시 false가 됩니다. 워크플로우를 원래 파일에 그대로 둔 채 하는 다른 이름으로 저장(Save As)은 true를 유지합니다. 워크플로우를 열 때는 false입니다.
    - `run_state`는 중단점(breakpoint)에서 일시 중지된 실행을 포함해 워크플로우의 실행이 진행 중이면 `running`이고, 그렇지 않으면 `idle`입니다.
    - `queued_run_count`는 진행 중인 실행이 끝나기를 기다리는 실행의 수입니다.
    - `last_run_error`는 가장 최근 실행이 실패한 이유를 알려 줍니다. 해당 실행이 성공했거나 취소되었으면 `null`이며, 다음 실행이 시작되면 지워집니다.
    - `undo_label`과 `redo_label`은 `UndoRequest` 및 `RedoRequest`가 되돌리거나 다시 적용할 작업(예: "Set Parameter Value")의 이름을 나타냅니다. 실행 취소하거나 다시 실행할 항목이 없으면 각각 `null`입니다. [실행 취소 및 다시 실행](#undo-and-redo)을 참조하세요.
- `OpenWorkflowRequest`는 `workflow_id` 또는 `workflow_name`으로 워크플로우를 열고, 둘 다 지정하지 않으면 저장되지 않은 새 워크플로우를 엽니다. `create_flow`는 새 워크플로우를 저장하는 데 필요한 최상위 플로우를 만들고, `working_directory`는 저장 전까지 파일을 기록할 위치를 정합니다. 이미 열려 있는 워크플로우는 `already_open`이 설정되어 반환되며, 다른 요청이 아직 열고 있는 중이면 빌드가 끝난 후에 반환됩니다. 이 요청은 기존 워크플로우 옆에 새로 열며 어떤 워크플로우도 닫지 않습니다. 다음과 같은 경우 실패합니다.
    - 알 수 없는 id 또는 이름이면 `WorkflowNotFoundResultFailure`. 저장되지 않은 워크플로우는 닫히거나 재시작되면 여기에 해당합니다.
    - 파일 빌드에 실패하면 `OpenWorkflowResultFailure`.
    - `working_directory`가 파일을 가리키면 `InvalidWorkingDirectoryResultFailure`.
- `CloseWorkflowRequest`는 `workflow_id`가 지정한 워크플로우를 닫으며, 열려 있지 않으면 `already_closed`가 설정되어 반환됩니다. 탭에 다른 워크플로우를 표시하려면 열려 있는 워크플로우를 닫은 다음 다음 워크플로우를 여세요.

모든 요청에서 Griptape 제공 워크플로우를 열면 고유한 `workflow_id`를 가진, 저장되지 않은 새 복사본이 열립니다. 복사본을 처음 저장할 때는 라이브러리 파일의 이름을 따릅니다.

워크플로우 id는 엔진이 재시작될 때까지 유지되며, 재시작하면 `ListOpenWorkflowsRequest`, `AppGetSessionRequest`, `SessionHeartbeatRequest`, `AppInitializationComplete`가 보고하는 `engine_run_id`가 바뀝니다. `engine_run_id`가 바뀌면 보유한 id를 버리세요. `AppInitializationComplete`는 엔진이 시작을 마칠 때 한 번만 전송되므로, 릴레이를 사용하는 클라이언트처럼 재시작 동안 연결을 유지한 클라이언트만 이를 받습니다. 자체 연결이 끊어진 클라이언트는 다시 연결한 후 위 요청 중 하나를 보내세요. 각 워커 엔진은 `is_worker`가 설정된 자체 `AppInitializationComplete`를 보내며, 이는 건너뛰세요.

세션에 연결된 동안 엔진을 추적하려면 연결할 때 `AppGetSessionRequest`를 보내세요. 이 요청은 `session_id`, `engine_version`, `engine_os`, `engine_run_id`, `is_initializing`을 보고하며, `is_initializing`은 시작 시 또는 라이브러리 리로드 시 엔진이 라이브러리와 워크플로우를 로드하는 동안 true로 유지됩니다. 그런 다음 일정 간격으로 `SessionHeartbeatRequest`를 보내세요. 이 요청은 `session_id`, `engine_run_id`, `is_initializing`을 보고하며, 엔진에 세션이 없으면 실패합니다. 재시작된 엔진은 다른 버전을 실행하고 있을 수 있으므로 `engine_run_id`가 바뀌면 `AppGetSessionRequest`를 다시 보내세요. `session_id`가 다른 세션을 가리키면 엔진은 더 이상 사용자의 세션을 보유하고 있지 않은 것입니다.

이전 요청들도 워크플로우를 열고 닫습니다.

- `SetWorkflowContextRequest`와 `RunWorkflowFromRegistryRequest`는 기존 워크플로우 옆에 해당 워크플로우를 엽니다. 클린 슬레이트(clean slate)가 없으면 해당 워크플로우가 열려 있는 동안 `RunWorkflowFromRegistryRequest`는 실패합니다.
- `RunWorkflowFromScratchRequest`와 클린 슬레이트를 사용하는 `RunWorkflowFromRegistryRequest`는 워크플로우를 처음부터 다시 시작합니다. 열려 있으면 먼저 닫습니다. Griptape 제공 워크플로우의 경우 탭이 연 복사본이 아니라, 마지막 클린 슬레이트 실행이 연 복사본을 닫습니다. 다른 열린 워크플로우는 그대로 열려 있습니다.
- `ClearAllObjectStateRequest`는 열려 있는 모든 워크플로우를 닫습니다.
- `RunWorkflowWithCurrentStateRequest`는 `open_workflow_id`가 지정한 워크플로우로 빌드하며, 생략하면 파일을 새 워크플로우로 엽니다.

`RenameWorkflowRequest`, `MoveWorkflowRequest`, `DeleteWorkflowRequest`, `BranchWorkflowRequest`, `MergeWorkflowBranchRequest`, `ResetWorkflowBranchRequest`, `CompareWorkflowsRequest`, `GetWorkflowMetadataRequest`, `SetWorkflowMetadataRequest`, `GetWorkflowInfoRequest`는 `open_workflow_id`가 지정한 워크플로우가 아니라 요청이 지정한 저장된 워크플로우에서 동작하므로, 탭에서 열려 있지 않은 워크플로우의 이름을 바꾸거나 삭제할 수 있습니다. 이름이 바뀌거나 이동해도 유지되는 `workflow_id`로 지정하거나, 이름 변경이나 이동과 함께 바뀌는 `workflow_name`으로 지정하세요. 둘 다 지정한 요청은 두 값이 같은 워크플로우를 가리키지 않으면 실패합니다. `CompareWorkflowsRequest`는 두 번째 워크플로우를 같은 방식으로 `compare_workflow_id` 또는 `compare_workflow_name`으로 지정합니다. `ImportWorkflowAsReferencedSubFlowRequest`, `SaveSubflowToWorkflowRequest`, `GetWorkflowShapeRequest`, `GetWorkflowRunCommandRequest`, `GetPublishOptionsRequest`는 열려 있는 워크플로우에서 동작하면서 저장되었거나 가져온 워크플로우를 지정하며, 같은 방식으로 `workflow_id`를 받습니다. `PublishWorkflowRequest`는 `open_workflow_id`가 지정한 워크플로우를 게시하므로, 함께 주는 `workflow_id`는 그 워크플로우여야 합니다. 요청이나 결과 안의 `workflow_id`는 해당 요청이나 결과가 다루는 워크플로우를 가리키며, 다른 이름으로 저장이 만든 복사본처럼 열려 있지 않을 수도 있습니다. 열려 있는 워크플로우의 이름을 바꾸면 새 파일로 저장됩니다. 열려 있지 않은 워크플로우의 이름을 바꾸면 파일이 이동합니다. 어느 쪽이든 이름 변경이 다른 워크플로우의 파일을 덮어쓰지는 않습니다. `EnsureWorkflowAndFlowRequest`의 결과와 워크플로우를 열거나, 로드하거나, 저장하는 요청의 결과에는 `open_workflow`, 즉 이후 열려 있는 워크플로우가 `ListOpenWorkflowsRequest`가 나열하는 형식으로 들어 있습니다. 저장 후에는 저장의 `workflow_id`를 결과 자체의 `workflow_id`와 비교하세요. 일치하면 열린 워크플로우가 저장된 파일이고, 다르면 저장이 복사본을 기록했으며 원본은 열려 있는 것입니다. `continue_in_copy`를 설정한 다른 이름으로 저장 또는 버전 저장은 열려 있는 워크플로우와 그 `workflow_id` 및 모든 내용을 새 파일로 유지하고, 원래 파일은 새 id를 가진 별도의 워크플로우로 등록합니다. 이때 결과의 `open_workflow`는 새 이름과 파일을 보고합니다. 저장은 다른 열린 워크플로우의 파일을 절대 덮어쓰지 않습니다.

조직에서 라이선스 키를 사용하는 경우 엔진은 각 요청을 라이선스에 대해 확인합니다. 라이선스가 허용하지 않는 요청은 실행되지 않고 거부됩니다.

### 실행 취소 및 다시 실행 (Undo and redo) {: #undo-and-redo }

요청에 원하는 문자열인 `undo_group`이 포함되면 해당 요청은 실행 취소 가능한 요청이 됩니다. 동일한 그룹을 공유하는 요청들은 한 단계로 묶여 실행 취소되므로, 여러 노드를 한 번에 드래그하는 것처럼 사용자가 수행하는 각 작업마다 새로운 그룹을 시작하세요. `undo_label`은 "Move 3 nodes"처럼 해당 단계의 이름을 지정합니다. 이를 생략하면 첫 번째 요청의 이름을 따서 단계 이름이 지정됩니다.

`UndoRequest`는 `open_workflow_id`가 지정한 워크플로우의 마지막 단계를 되돌리고, `RedoRequest`는 이를 다시 적용합니다. 새로운 단계를 시작하면 다시 실행(redo)할 수 있었던 내역이 버려지며, 다시 실행할 때 해당 변경사항 없이 재구성되는 것을 막기 위해 워크플로우를 변경하는 다른 모든 요청도 마찬가지로 다시 실행 내역을 버립니다. 워크플로우 실행(run)이나 워크플로우를 그대로 유지하는 요청은 이를 버리지 않습니다. 워크플로우가 실행 중이거나 단계의 요청이 아직 실행 중일 때는 두 요청 모두 실패합니다. 새로운 단계를 시작하는 요청은 이전 단계의 요청들이 끝날 때까지 대기하므로, 에디터와 에이전트처럼 두 클라이언트가 동시에 편집하더라도 서로의 단계를 쪼개지 않습니다. 읽기 전용 요청처럼 워크플로우를 전혀 변경하지 않는 요청은 어떤 단계에도 속하지 않으므로 단계를 종료시키지도 않고 기다리지도 않습니다.

실행 취소는 해당 단계가 변경한 노드만 변경하며, 각 노드를 그 단계 이전에 저장했을 때 다시 열리는 것과 동일한 상태로 되돌립니다:

- 단계에서 변경하지 않은 노드는 최신 결과와 로드된 모델 등 메모리에 보유한 모든 항목을 유지한 채 그대로 남습니다. 단계에서 위치, 크기 또는 잠금 상태만 변경된 노드는 제자리에서 원래대로 변경됩니다. 그 외에 단계에서 변경된 모든 노드는 다시 빌드되고 다운스트림의 모든 노드와 함께 다시 실행할 대상으로 표시됩니다. 그룹은 멤버들과 함께 다시 빌드됩니다.
- `undo_group`이 없는 요청이나 실행(run)으로 인해 발생한 변경사항은 그 이전 단계와 함께 되돌려집니다. 실행 시작, 단계별 실행(stepping), 취소 및 실행 초기화는 단계로 기록되지 않습니다.
- 워크플로우 변수는 그대로 유지됩니다.
- 각 워크플로우는 최근 100단계를 유지합니다. 워크플로우를 닫거나 엔진을 재시작하면 기록이 지워집니다.

실행 취소는 워크플로우를 변경하는 개별 요청들의 결과를 보내지 않고 워크플로우를 변경합니다. 표시 중인 워크플로우에 대해 어느 클라이언트가 보냈든 `UndoResultSuccess` 또는 `RedoResultSuccess`가 도착하면 워크플로우를 다시 읽으세요. `workflow_rebuilt`가 설정된 `UndoResultFailure` 또는 `RedoResultFailure`가 도착했을 때도 동일하게 다시 읽으세요(실행 취소를 완료할 수 없어 엔진이 워크플로우를 이전 상태로 다시 빌드했으며 노드들의 결과가 소실된 상태입니다). 노드는 이름을 유지하고 파라미터는 요소 ID를 유지하므로 이전과 동일하게 읽히는 항목은 유지할 수 있습니다. 측정한 크기처럼 화면에 표시하는 내용과 엔진의 상태를 맞추기 위해서만 보내는 변경사항은 어떤 `undo_group`에도 넣지 마세요. 워크플로우를 변경하는 요청은 다시 실행할 수 있는 내역을 버리므로, 엔진이 보유한 값과 다를 때만 해당 요청을 보내세요.

### 워크플로우 추적하기 (Following a workflow) {: #following-a-workflow }

연결은 구독한 토픽만 받습니다.

| 토픽                                                 | 전달 내용                                                                                          |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| 사용자가 지정한 `response_topic`                     | 사용자 자신의 요청에 대한 결과                                                                     |
| `sessions/<session_id>/clients/<client_id>/response` | `gtn request`와 `RequestClient`처럼 이를 `response_topic`으로 사용하는 클라이언트의 결과           |
| `sessions/<session_id>/response`                     | `WorkflowOpenedEvent` 같은 엔진 이벤트, 실행 이벤트, 워커 엔진이 보내는 결과                       |

`AppGetSessionRequest`는 `session_id`를 보고하고, `EngineHeartbeatRequest`는 `engine_id`를 보고합니다. 세션이 없으면 세션 토픽은 대신 `engines/<engine_id>/`로 시작하며, 세션을 알지 못하는 클라이언트는 `clients/<client_id>/response`를 사용합니다.

세션 토픽은 열려 있는 모든 워크플로우의 실행 이벤트를 전달합니다. 하나의 워크플로우만 표시하려면 `open_workflow_id`가 해당 워크플로우를 가리키거나 `null`인 메시지만 유지하고 나머지는 건너뛰세요. 다른 클라이언트의 요청 결과도 보려면 세션 토픽을 `response_topic`으로 지정하고 같은 방식으로 결과를 필터링하세요.

## 예제 (Examples) {: #examples }

### 터미널에서 요청 보내기 (Send a request from the terminal) {: #send-a-request-from-the-terminal }

`local_socket`은 `gtn request` 명령으로 사용하는 것이 가장 쉽습니다. 직접 만든 스크립트와 앱에서는 `websocket_direct`가 연결하기 더 간단합니다.

`gtn request` 명령은 `local_socket`을 통해 사용자 머신에서 실행 중인 엔진에 요청 하나를 보내고 결과를 출력합니다. 엔진을 찾고 구독도 알아서 처리하므로 설정할 것이 없습니다.

```bash
gtn request '{"request_type": "ListFlowsInCurrentContextRequest"}'
```

요청의 필드는 `request_type` 옆에 넣으세요. 스크립트에 넣기 전에 요청을 시험해 보는 가장 간단한 방법이며, 셸 스크립트와 로컬 에이전트에서도 잘 동작합니다.

### 파이프라인 스크립트에서 워크플로우 실행하기 (Kick off a workflow from a pipeline script) {: #kick-off-a-workflow-from-a-pipeline-script }

렌더 팜의 후처리(post-job) 스크립트, 게시(publish) 훅, 웹훅은 보통 "시작"만 알리면 됩니다. `http_direct`를 켜면 `curl` 호출 한 번으로 가능합니다(`<token>`은 [자격 증명](#credentials) 참조).

```bash
curl -X POST http://127.0.0.1:18126/events \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
        "type": "EventRequest",
        "payload": {
          "event_type": "EventRequest",
          "request_type": "StartFlowRequest",
          "request_id": "farm-job-1042",
          "response_topic": "farm/response",
          "request": {}
        }
      }'
```

엔진은 요청을 받는 즉시 `202`로 응답합니다.

```json
{"denials": []}
```

이 요청은 엔진에 현재 열려 있는 플로우를 실행합니다. 로드된 다른 플로우를 실행하려면 `request`에 `{"flow_name": "..."}`처럼 이름을 추가하세요. 이름은 `ListFlowsInCurrentContextRequest`의 결과에 있는 것을 사용합니다.

`202`는 *수락됨*을 의미하며 *완료됨*을 의미하지 않습니다. 플로우를 시작할 수 없으면 실패는 `farm/response`로 전달되므로, 스크립트에 결과가 필요하다면 `websocket_direct` 또는 `local_socket`으로 `farm/response`를 구독하는 다른 프로그램을 두세요.

### DCC 패널 또는 커스텀 프런트엔드 연결하기 (Connect a DCC panel or custom frontend) {: #connect-a-dcc-panel-or-custom-frontend }

Nuke, Maya, Houdini 내부의 패널이나 직접 만든 앱은 `websocket_direct` 연결을 열어 둔 채 요청을 보내고, 결과와 진행 상황을 실시간으로 받을 수 있습니다. 다음은 업그레이드에 [자격 증명](#credentials)을 포함한, `websockets` 패키지를 사용하는 최소한의 Python 클라이언트입니다. `additional_headers`에는 `websockets` 14 이상이 필요하며, DCC에 내장된 Python에서 여전히 흔히 쓰이는 이전 릴리스에서는 대신 `extra_headers`를 사용합니다.

```python
import asyncio
import json

import websockets


async def main():
    async with websockets.connect(
        "ws://127.0.0.1:18125",
        additional_headers={"Authorization": "Bearer <token>"},
    ) as ws:
        await ws.send(json.dumps({"type": "subscribe", "topic": "my-panel/response", "payload": {}}))
        await ws.send(
            json.dumps(
                {
                    "type": "EventRequest",
                    "payload": {
                        "event_type": "EventRequest",
                        "request_type": "ListFlowsInCurrentContextRequest",
                        "request_id": "panel-1",
                        "response_topic": "my-panel/response",
                        "request": {},
                    },
                }
            )
        )
        async for raw in ws:
            message = json.loads(raw)
            if message.get("payload", {}).get("request_id") == "panel-1":
                print(message)
                break


asyncio.run(main())
```

먼저 `websocket_direct`를 켜세요. [로컬 에디터](local_editor.md)와 Griptape Nodes Desktop이 이 트랜스포트를 사용합니다. Desktop은 엔진을 시작할 때마다 **Direct Engine WebSocket URL** 설정([앱 설정](desktop/app_settings.md) 참조)에서 `host`와 `port`를 설정하며, 이 값들은 구성 파일을 덮어씁니다. 예를 들어 `0.0.0.0`에서 수신 대기하도록 직접 값을 선택하려면 대신 `gtn`으로 엔진을 실행하세요.

### 웹 페이지에서 호출하기 (Calling from a web page) {: #calling-from-a-web-page }

"Run" 버튼이 있는 작은 스튜디오 대시보드 같은 브라우저 페이지는 `http_direct`로 POST할 수 있습니다. 브라우저는 엔진이 신뢰하는 origin에서만 이를 허용합니다. Griptape Nodes 에디터는 항상 신뢰되며, 직접 만든 페이지의 origin은 `transport_allowed_origins`에 추가하세요.

```json
{
    "transports": {
        "http_direct": {"enabled": true}
    },
    "transport_allowed_origins": ["http://localhost:3000", "https://dashboard.example.com"]
}
```

origin은 스킴, 호스트, 포트만으로 구성됩니다(`https://dashboard.example.com/admin/`이 아니라 `https://dashboard.example.com`). 방문하는 모든 웹 페이지가 엔진에 요청을 보낼 수 있게 되므로 `*`는 허용되지 않습니다. `*`나 경로가 포함된 것처럼 단순한 origin이 아닌 항목은 로그에 오류를 남기고 제외되어 아무것도 허용하지 않으며, 목록의 나머지 항목은 그대로 적용됩니다.

페이지에서는 [자격 증명](#credentials)의 자격 증명을 포함하여 다음과 같이 호출합니다.

```javascript
await fetch("http://127.0.0.1:18126/events", {
  method: "POST",
  headers: {"Content-Type": "application/json", "Authorization": "Bearer <token>"},
  body: JSON.stringify({
    type: "EventRequest",
    payload: {
      event_type: "EventRequest",
      request_type: "StartFlowRequest",
      request_id: "dashboard-1",
      response_topic: "dashboard/response",
      request: {},
    },
  }),
});
```

엔진은 다른 origin의 페이지를 `403`으로 거부합니다. 브라우저는 이를 페이지에 네트워크 오류로 보고하며, 브라우저의 개발자 도구에서 `403`과 페이지를 허용하는 데 필요한 설정을 확인할 수 있습니다. `curl`처럼 브라우저 밖의 스크립트와 프로그램은 `transport_allowed_origins`의 영향을 받지 않지만, [자격 증명](#credentials)에 설명된 자격 증명은 여전히 필요합니다.

### 다른 머신의 엔진에 접속하기 (Reach an engine on another machine) {: #reach-an-engine-on-another-machine }

다른 곳에 있는 에디터에서 워크스테이션이나 서버의 엔진을 제어하려면 `websocket_api`를 사용하세요. 둘 다 Griptape Cloud에 아웃바운드로 연결하고 Griptape Cloud가 둘 사이를 중계하므로 포트를 열 필요가 없습니다. 엔진에 Griptape Cloud API 키가 있으면 자동으로 켜집니다. [아키텍처](../architecture.md#editor-and-engine-on-different-machines)를 참조하세요.

## `http_direct` 레퍼런스 (`http_direct` reference) {: #http_direct-reference }

`http_direct`는 `Content-Type: application/json`과 함께 `POST /` 또는 `POST /events`를 받습니다. 본문은 `gtn request`가 받는 짧은 형식이 아니라 [요청 보내기](#sending-requests)에 나온 전체 요청 메시지여야 합니다. 다른 형식의 본문도 `202`를 받지만 아무것도 실행되지 않으며 엔진은 오류를 로그에 남깁니다.

| 응답  | 의미                                                                                                                                                                                                               |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `202` | 수락됨. 본문에 라이선스가 거부한 요청이 `{"denials": [...]}` 형태로 나열됩니다.                                                                                                                                    |
| `400` | 본문이 유효한 JSON이 아니거나, JSON 객체가 아니거나, 양방향 트랜스포트만 받는 `subscribe` 메시지입니다.                                                                                                            |
| `401` | 자격 증명이 누락되었거나 유효하지 않습니다. [자격 증명](#credentials)을 참조하세요. 응답에 `WWW-Authenticate: Bearer`가 포함됩니다.                                                                                |
| `403` | 거부됨. 페이지의 origin이 `transport_allowed_origins`에 없거나, 연결 권한(connect grant)이 만료되었거나 다른 엔진/조직용이거나 아직 확인할 수 없거나, 라이선스가 연결을 거부했거나 메시지의 모든 요청을 거부했습니다. |
| `404` | 경로가 `/` 또는 `/events`가 아닙니다.                                                                                                                                                                              |
| `405` | 메서드가 `POST`가 아닙니다.                                                                                                                                                                                        |
| `408` | 본문이 도착하는 데 30초 넘게 걸렸습니다.                                                                                                                                                                           |
| `413` | 본문이 64 MiB보다 큽니다.                                                                                                                                                                                          |
| `415` | `Content-Type`이 `application/json`이 아닙니다.                                                                                                                                                                    |
| `503` | 엔진이 지금은 요청을 받을 수 없습니다. 다시 시도하세요.                                                                                                                                                            |

## 관련 문서 (Related pages) {: #related-pages }

- [엔진 설정](configuration.md)에서 구성 파일과 환경 변수 오버라이드를 설명합니다.
- [아키텍처](../architecture.md)에서 에디터, 엔진, Griptape Cloud가 연결되는 방식을 보여 줍니다.
- [MCP](mcp/index.md)에서 엔진이 MCP 서버에 연결하는 반대 방향을 설명합니다.
