# 외부 MCP 클라이언트를 Griptape Nodes에 연결하기

Griptape Nodes는 외부 에이전트(Claude Desktop, Claude Code, Cursor, VS Code 등)가 엔진을 직접 제어할 수 있도록 자체 MCP 서버를 실행합니다. 이 페이지는 본 섹션의 다른 내용과 반대 방향입니다. Griptape Nodes가 외부 MCP 서버를 사용하는 대신, 여기서는 Griptape Nodes 자체를 MCP 서버로 외부에 노출합니다.

## URL

기본적으로 엔진은 다음 주소에서 수신 대기합니다:

```
http://localhost:8125/mcp/
```

전송 프로토콜은 **Streamable HTTP**입니다. 끝에 슬래시(`/`)를 붙이는 것을 권장하며, 슬래시를 생략하는 클라이언트를 위해 서버는 `/mcp`에서도 응답합니다.

## 토큰 (Token) {: #token }

Griptape Nodes는 사용자가 설정한 앱의 연결만 허용합니다. 모든 요청은 `Authorization` 헤더로 전송되는 토큰을 포함해야 합니다:

```
Authorization: Bearer <token>
```

동일한 토큰이 MCP뿐만 아니라 엔진의 다른 직접 전송 계층인 `websocket_direct` 및 `http_direct`에 대한 연결도 허용합니다([자격 증명](../transports.md#credentials) 참조).

가장 쉬운 설정 방법은 에디터를 사용하는 것입니다. **Settings > MCP Servers**를 열고 **Connect Other Apps** 아래에서 엔진이 생성한 토큰을 복사하세요(**Generate Token**은 토큰이 없을 때만 나타납니다). 같은 섹션에 주소와 토큰이 표시되며, **Copy Config** 버튼을 누르면 Claude Code, Cursor, VS Code 또는 Claude Desktop용으로 준비된 구성이 복사됩니다. 새 토큰은 엔진을 재시작할 필요 없이 즉시 작동합니다.

토큰은 `GTN_ENGINE_ACCESS_TOKEN` 시크릿으로 저장됩니다. 환경 변수로 직접 설정하거나 **Secrets** 설정 페이지에서 설정할 수도 있습니다. 환경 변수가 저장된 시크릿보다 우선하며, 이 경우 에디터에서는 값을 변경할 수 없습니다. 예를 들어 `openssl rand -hex 32`의 출력처럼 충분히 긴 임의의 문자열이면 무엇이든 작동합니다. 토큰을 가진 대상은 무엇이든 엔진을 제어할 수 있으므로 외부에 노출되지 않도록 보관하세요.

Griptape Nodes Desktop이 이 엔진을 실행할 때는 Desktop이 자체적으로 토큰을 설정합니다. Connect Other Apps에는 토큰이 읽기 전용으로 표시되며, Desktop 자체 창에서는 Desktop의 [Settings > Engine Access Token](../desktop/app_settings.md#engine-access-token)으로 연결됩니다. 거기서 **Regenerate**를 누르면 엔진이 재시작되므로 실행 중이던 모든 워크플로우가 중지되고, 이전 토큰을 사용하던 앱은 다시 연결하기 전에 새 토큰으로 업데이트해야 합니다.

설정된 토큰이 없으면 엔진은 처음 시작할 때 토큰을 하나 생성하여 `GTN_ENGINE_ACCESS_TOKEN` 시크릿으로 저장하므로 Connect Other Apps에는 항상 표시할 토큰이 있습니다(단, `GTN_REQUIRE_ENGINE_ACCESS_TOKEN=false`인 경우에는 생성되지 않음). 에디터 자체의 채팅 에이전트도 동일한 토큰을 사용합니다. 올바른 토큰이 없는 요청은 `401 Unauthorized`를 받습니다. 웹 페이지도 연결할 수 없습니다. 서버는 CORS 헤더를 보내지 않으므로 브라우저가 페이지에서 응답을 읽지 못하게 차단하며, Griptape Nodes 에디터나 `transport_allowed_origins`에 나열된 origin에서 온 요청이 아니면 브라우저 요청을 즉시 거부합니다.

헤더를 보낼 수 없는 클라이언트의 경우 `GTN_REQUIRE_ENGINE_ACCESS_TOKEN=false`를 설정하세요. 그러면 MCP와 다른 직접 전송 계층은 로컬 프록시나 터널을 통하는 경우를 포함하여 루프백(loopback)을 통해 엔진에 도달하는 요청(MCP의 경우 `Host`가 `localhost` 또는 루프백 주소인 요청에 한함)을 토큰 없이도 수락하며, 그 외의 경로로 도착하는 요청에는 여전히 토큰이 필요합니다. 이렇게 하면 머신에서 실행되는 모든 프로그램이 엔진을 제어할 수 있으므로 해당 머신에서 실행되는 모든 항목을 신뢰할 때만 사용하세요.

## 라이브러리 도구 (Library tools) {: #library-tools }

일부 노드 라이브러리는 자체 MCP 도구를 제공합니다([`get_mcp_tools`](../../development/custom_nodes/advanced_libraries.md#get_mcp_tools) 참조). 이 도구들은 위의 기본 주소에서 제공되지 않습니다. 에디터의 채팅 에이전트는 별도 설정 없이 이 도구들을 사용합니다([라이브러리 도구](../agent/mcp_servers.md#library-tools) 참조).

한 라이브러리의 도구를 사용하려면 해당 라이브러리의 주소를 별도의 서버로 클라이언트에 추가하세요. 주소는 라이브러리 이름을 소문자로 바꾸고, 공백과 구두점을 밑줄로 바꾼 값으로 끝납니다. 라이브러리 이름이 "Acme Render Tools"인 경우:

```
http://localhost:8125/mcp/libraries/acme_render_tools/
```

또는 하나의 서버에서 엔진의 도구와 일부 라이브러리의 도구를 함께 사용하려면, 기본 주소에 라이브러리를 쉼표로 구분하여 추가하세요. "Acme Render Tools"와 "Paint & Composite Tools"의 경우:

```
http://localhost:8125/mcp/?libraries=acme_render_tools,paint_composite_tools
```

## 환경 변수 재정의 (Overrides) {: #overrides }

서버는 다음 환경 변수를 통해 제어할 수 있습니다:

| 변수 | 기본값 | 설명 |
| --- | --- | --- |
| `GTN_MCP_SERVER_HOST` | `localhost` | 바인딩할 IPv4 인터페이스. 명시적으로 지정하려면 `127.0.0.1`을, LAN 연결을 허용하려면 `0.0.0.0`을 사용하세요. |
| `GTN_MCP_SERVER_PORT` | `8125` | TCP 포트. 컴퓨터의 각 엔진마다 고유한 포트가 필요합니다. |
| `GTN_ENGINE_ACCESS_TOKEN` | 최초 1회 생성 | 클라이언트가 이 서버, `websocket_direct` 및 `http_direct`로 전송하는 토큰입니다. [토큰 (Token)](#token)을 참조하세요. |
| `GTN_REQUIRE_ENGINE_ACCESS_TOKEN` | `true` | 이 서버와 다른 직접 전송 계층에서 루프백을 통해 도착하는 요청을 토큰 없이도 수락하려면 `false`로 설정하세요. |

엔진은 `GTN_ENGINE_ACCESS_TOKEN`과 `GTN_REQUIRE_ENGINE_ACCESS_TOKEN`을 제외한 모든 변수를 `.env` 파일을 로드하기 전인 시작 시점에 읽으므로, 엔진을 실행하는 환경에서 설정하세요(`.env` 파일이나 Secrets 페이지의 항목은 적용되지 않음). 위 두 변수는 `.env` 파일이나 Secrets 페이지에서도 가져올 수 있습니다. `GTN_REQUIRE_ENGINE_ACCESS_TOKEN`을 변경한 후에는 엔진을 재시작하세요.

엔진은 정확히 이 주소에서 수신 대기합니다. 포트가 이미 사용 중인 경우(대개 다른 엔진이 점유) 엔진은 시작 시 "Address In Use" 메시지와 함께 중지됩니다. 한 컴퓨터에서 둘 이상의 엔진을 실행하려면 각 엔진에 `GTN_MCP_SERVER_PORT=8135`와 같이 고유한 포트를 부여하고 해당 엔진의 MCP 클라이언트가 그 포트를 가리키도록 설정하세요.

!!! warning "기본적으로 로컬 전용 (Local-only by default)"

    엔진은 `localhost`에 바인딩되므로 동일한 머신에 있는 프로세스만 접근할 수 있습니다. 서버는 Griptape Nodes 에디터와 `transport_allowed_origins`에 있는 origin 이외의 페이지에서 오는 브라우저 요청을 거부하여, DNS 리바인딩(rebinding)이나 기타 방식을 통해 웹 페이지가 접근하는 것을 차단합니다. `0.0.0.0`이나 다른 인터페이스에 바인딩된 경우에는 토큰이 유일한 보호 수단이며 일반 HTTP를 통해 암호화되지 않은 채로 전송됩니다. 신뢰하는 네트워크에서만 포트를 노출하세요.

## 클라이언트 구성 {: #client-configuration }

### Claude Code

`~/.claude.json`에 추가하거나 `claude mcp add` 명령을 사용하세요:

```json
{
  "mcpServers": {
    "griptape-nodes": {
      "type": "http",
      "url": "http://localhost:8125/mcp/",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

### Cursor

전역 접근을 위해 `~/.cursor/mcp.json`을 생성하거나 작업 공간에 `.cursor/mcp.json`을 생성하세요:

```json
{
  "mcpServers": {
    "griptape-nodes": {
      "url": "http://localhost:8125/mcp/",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

### VS Code

작업 공간에 `.vscode/mcp.json`을 생성하거나, **MCP: Open User Configuration**을 통해 사용자 구성 파일을 엽니다:

```json
{
  "servers": {
    "griptape-nodes": {
      "type": "http",
      "url": "http://localhost:8125/mcp/",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

VS Code는 (`mcpServers` 대신) `servers`를 사용하고 `"type": "http"`를 지정해야 한다는 점에 유의하세요.

### 구성에서 워크플로우 지정하기 (Name a workflow in the configuration) {: #name-a-workflow-in-the-configuration }

클라이언트가 특정 워크플로우 하나를 대상으로 하게 하려면, 해당 워크플로우의 id를 `X-Griptape-Workflow-Id` 헤더로 추가하세요. [워크플로우 선택하기](#choose-the-workflow)를 참조하세요. Claude Code의 경우:

```json
{
  "mcpServers": {
    "griptape-nodes": {
      "type": "http",
      "url": "http://localhost:8125/mcp/",
      "headers": { "Authorization": "Bearer <token>", "X-Griptape-Workflow-Id": "<workflow id>" }
    }
  }
}
```

Cursor와 VS Code도 `url` 옆에 같은 `headers` 객체를 사용합니다.

### Claude Desktop

Claude Desktop의 `claude_desktop_config.json`은 `stdio` 서버만 지원하며, **Settings → Connectors → Add custom connector**는 토큰을 전송할 수 없습니다. 대신 구성 파일에서 [`mcp-remote`](https://www.npmjs.com/package/mcp-remote)로 URL을 감싸서 사용하세요:

```json
{
  "mcpServers": {
    "griptape-nodes": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "http://localhost:8125/mcp/", "--header", "Authorization:${GTN_AUTH_HEADER}"],
      "env": { "GTN_AUTH_HEADER": "Bearer <token>" }
    }
  }
}
```

Windows에서 `npx`가 인수 내부의 공백을 유지하지 못하므로, `args`에는 공백을 두지 않고 헤더 값을 `env`에 넣습니다.

## 연결 확인하기 {: #verifying-the-connection }

가장 간단한 비대화형 확인 방법은 [MCP Inspector](https://github.com/modelcontextprotocol/inspector) CLI를 사용하는 것입니다. 엔진이 Streamable HTTP를 사용하므로 `--transport http` 플래그를 전달하세요:

```bash
npx -y @modelcontextprotocol/inspector --cli http://localhost:8125/mcp/ \
  --transport http --method tools/list --header "Authorization: Bearer $GTN_ENGINE_ACCESS_TOKEN"
```

`--transport http`를 지정하지 않으면 inspector가 기본적으로 SSE를 사용하며 `SSE error: Non-200 status code (400)` 에러가 발생합니다. 이는 엔진이 유효한 MCP 세션 없이 들어오는 SSE 스타일의 GET 요청을 거부하기 때문입니다.

Inspector는 브라우저 UI도 제공합니다:

```bash
npx -y @modelcontextprotocol/inspector
```

URL 필드에 `http://localhost:8125/mcp/`를 붙여넣고 전송 방식으로 **Streamable HTTP**를 선택한 뒤 `Authorization` 헤더를 추가합니다. 연결이 `403 Origin not allowed` 또는 네트워크 오류로 실패하는 경우 브라우저가 서버를 직접 호출하고 있는 것입니다. 서버는 해당 origin을 거부하고 CORS 헤더도 보내지 않으므로 `transport_allowed_origins`에 추가해도 해결되지 않습니다. 대신 위의 CLI 명령을 사용하세요.

## 워크플로우 선택하기 (Choose the workflow) {: #choose-the-workflow }

워크플로우를 구축하거나 변경하는 도구 호출은 열려 있는 워크플로우 하나를 대상으로 동작합니다. 클라이언트는 두 가지 방법 중 하나로 대상을 지정합니다.

- **헤더.** 워크플로우의 id를 `X-Griptape-Workflow-Id` 헤더로 보냅니다. `EventRequestBatch` 안의 각 요청을 포함해 모든 도구 호출이 해당 워크플로우를 대상으로 동작합니다. 워크플로우는 저장해도 id를 유지합니다. `ListOpenWorkflowsRequest`는 열려 있는 모든 워크플로우를 id와 함께 나열합니다.
- **세션 자체의 워크플로우.** 헤더를 보내지 않는 클라이언트는 `OpenWorkflowRequest`로 워크플로우를 열 수 있습니다. 열려 있는 워크플로우의 `workflow_id`를 지정하면 해당 워크플로우에서 작업하며, 결과에는 `already_open`이 설정되어 돌아오고 워크플로우에는 아무 변화도 없습니다. 아무것도 지정하지 않고 `create_flow`를 `true`로 설정하면 새 워크플로우를 시작합니다. 같은 MCP 세션의 이후 호출은 그 워크플로우를 대상으로 동작합니다. `open_workflow`에 자신이 연 워크플로우를 보고하는 호출도 같은 효과가 있습니다. 예를 들어 `SetWorkflowContextRequest`, 또는 워크플로우를 여는 경우의 `EnsureWorkflowAndFlowRequest`가 그렇습니다.

호출이 대상으로 하는 워크플로우가 열려 있지 않은 경우(예: 탭을 닫은 경우) 호출은 `WorkflowNotOpenResultFailure`로 실패합니다. 이 결과의 `open_workflows`에는 열려 있는 워크플로우가 나열되므로, 그중 하나를 `OpenWorkflowRequest`로 열 수 있습니다. 세션은 자신의 워크플로우가 닫힌 뒤에도 그 워크플로우를 계속 대상으로 지정하므로, 세션이 `CloseWorkflowRequest` 또는 `ClearAllObjectStateRequest`로 직접 닫은 경우가 아니라면 세션이 다른 워크플로우를 열 때까지 모든 호출이 이렇게 실패합니다. 워크플로우를 닫으려면 `workflow_id`와 함께 `CloseWorkflowRequest`를 보내세요. 헤더나 세션이 어느 워크플로우를 지정하든 해당 `workflow_id`의 워크플로우가 닫힙니다. 헤더도 없고 세션 자체의 워크플로우도 없이 워크플로우를 대상으로 하는 호출은, 엔진에 열려 있는 워크플로우가 정확히 하나뿐이더라도 `WorkflowNotNamedResultFailure`로 실패합니다. 헤더를 보내거나, 먼저 `OpenWorkflowRequest`로 워크플로우를 여세요.

## 실행 취소 (Undo) {: #undo }

에이전트의 변경사항은 도구 호출 단위로 한 번에 하나씩 실행 취소할 수 있으며, `EventRequestBatch`는 한 단계로 묶여 실행 취소됩니다. `UndoRequest` 및 `RedoRequest`를 호출하여 이전 및 다음 단계로 이동하거나, 여러 호출에 동일한 `undo_group`을 설정하여 함께 실행 취소할 수 있습니다. [실행 취소 및 다시 실행](../transports.md#undo-and-redo)을 참조하세요.

## 파라미터 값 (Parameter values) {: #parameter-values }

파라미터 값과 플로우 변수 값은 일반 JSON으로 전달됩니다. JSON에 없는 형식의 값은 가장 가까운 JSON 형태로 전달됩니다. 튜플과 집합은 리스트로, 열거형(enum)은 해당 값으로, 경로는 텍스트로, 아티팩트 및 기타 객체는 필드로 전달됩니다:

```json
{"type": "ImageUrlArtifact", "value": "https://example.com/cat.png"}
```

값을 다시 보낼 때도 일반 JSON으로 보냅니다. 두 종류의 딕셔너리는 감싸진 형태로 전달되며, 받은 형태 그대로 되돌려 보내야 합니다. 자체 `"$type"` 키를 가진 딕셔너리는 그 키가 타입으로 읽히지 않도록 감싸집니다. 키를 텍스트로 변환하면 충돌하는 딕셔너리(예: `1`과 `"1"`)는 항목이 하나도 손실되지 않도록 키-값 쌍으로 전달됩니다:

```json
{"$type": "builtins:dict", "$value": {"$type": "app.bsky.feed.post", "text": "hi"}}
{"$type": "builtins:dict", "$value": [[1, "a"], ["1", "b"]]}
```

열린 파일처럼 JSON으로 작성할 수 없는 값은 표시용 필드에 한해 Python `str()` 결과로 전달됩니다. 예: `"<_io.TextIOWrapper name='notes.txt' mode='r' encoding='UTF-8'>"`. 그 외의 위치에서 결과를 보낼 수 없으면 요청은 해당 값의 이름을 밝히는 실패 메시지와 함께 실패합니다.

## 워크플로우 구축 스킬 (Skill) 설치하기

엔진에는 에이전트에게 위에 설명된 MCP 도구 사용법(콜드 스타트 레시피, `EventRequestBatch`, 일반적인 주의점 등)을 안내하는 [`griptape-nodes-workflows` 스킬](https://docs.griptapenodes.com/en/stable/skills/griptape-nodes-workflows/SKILL/)이 포함되어 있습니다. Claude Code, Cursor, VS Code는 [agentskills.io](https://agentskills.io)의 `name` + `description` 프론트매터 규칙을 따르는 스킬을 기본적으로 로드하므로, 디렉터리에 파일을 배치하기만 하면 설치됩니다.

게시된 마크다운 주소:

```
https://docs.griptapenodes.com/en/stable/skills/griptape-nodes-workflows/SKILL/index.md
```

어떤 범위를 선택하든 디렉터리 이름은 **반드시** `griptape-nodes-workflows`여야 하고(프론트매터의 `name` 필드와 일치해야 함), 파일 이름은 **반드시** `SKILL.md`여야 합니다.

### 클라이언트별 설치 경로

| 클라이언트 | 프로젝트 범위 | 사용자 범위 |
| --- | --- | --- |
| Claude Code | `.claude/skills/griptape-nodes-workflows/SKILL.md` | `~/.claude/skills/griptape-nodes-workflows/SKILL.md` |
| Cursor | `.cursor/skills/griptape-nodes-workflows/SKILL.md` | `~/.cursor/skills/griptape-nodes-workflows/SKILL.md` |
| VS Code (Copilot) | `.github/skills/griptape-nodes-workflows/SKILL.md` | `~/.copilot/skills/griptape-nodes-workflows/SKILL.md` |

Cursor와 VS Code는 `.agents/skills/`(프로젝트) 및 `~/.agents/skills/`(사용자) 경로도 인식하며, VS Code는 추가로 `.claude/skills/` / `~/.claude/skills/`도 인식합니다. 여러 클라이언트가 하나의 폴더를 공유하도록 하려면 `~/.agents/skills/griptape-nodes-workflows/SKILL.md` 위치에 스킬을 배치하세요.

### 단일 명령어로 설치하기

위 표에 따라 `DEST` 경로를 조정한 후 실행하세요:

```bash
DEST="$HOME/.claude/skills/griptape-nodes-workflows"
mkdir -p "$DEST"   && curl -fsSL https://docs.griptapenodes.com/en/stable/skills/griptape-nodes-workflows/SKILL/index.md        -o "$DEST/SKILL.md"
```

채팅창에서 `/skills`를 입력(Claude Code 또는 VS Code)하거나 사용자 지정 메뉴의 Skills 탭을 열어(Cursor) 정상적으로 로드되었는지 확인하세요.
