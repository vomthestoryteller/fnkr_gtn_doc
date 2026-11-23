# 에디터를 로컬에서 실행하기 (Running the Editor Locally) {: #running-the-editor-locally }

!!! note

    이 페이지는 명령줄에서 `gtn`으로 Griptape Nodes를 실행하는 경우를 위한 것입니다. [Griptape Nodes Desktop](desktop/app_settings.md)을 사용한다면 이 페이지는 건너뛰세요. 데스크톱 앱이 이미 에디터를 로컬에서 실행합니다.

엔진이 에디터를 직접 제공할 수 있으므로, [nodes.griptape.ai](https://nodes.griptape.ai)의 호스팅 에디터를 열지 않고도 워크플로우를 만들 수 있습니다. 에디터는 사용자의 머신에서 로드되고 [직접 WebSocket](transports.md)을 통해 엔진과 통신하므로, 에디터 트래픽이 머신 밖으로 나가지 않습니다.

![엔진이 127.0.0.1:8126에서 제공하는 에디터](../assets/img/local_editor/local-editor.png)

## 설정하기 (Set it up) {: #set-it-up }

1. 에디터 파일을 추가하는 `editor` extra와 함께 Griptape Nodes를 설치합니다.

    ```bash
    uv tool install 'griptape-nodes[editor]'
    ```

    Griptape Nodes가 이미 설치되어 있다면 `--force`를 추가하여 extra와 함께 다시 설치하세요. 각 Griptape Nodes 버전은 자신과 일치하는 하나의 에디터 버전을 설치합니다.

1. 로컬 에디터가 엔진에 접속하는 데 사용하는 `websocket_direct` 트랜스포트를 켭니다. `griptape_nodes_config.json`에 다음을 추가하세요(파일 위치는 [엔진 설정](configuration.md) 참조).

    ```json
    {
        "transports": {
            "websocket_direct": {
                "enabled": true
            }
        }
    }
    ```

    다른 로컬 트랜스포트와 마찬가지로 `websocket_direct`는 엔진에 라이선스 또는 Griptape Cloud API 키가 있을 때만 시작됩니다.

1. `gtn`으로 엔진을 시작합니다. 준비가 되면 에디터의 주소가 출력됩니다.

    ```text
    Engine is ready to receive events
    Open: http://127.0.0.1:8126/ to access the Workflow Editor
    ```

1. 브라우저에서 해당 주소를 엽니다.

## 주소 변경하기 (Change the address) {: #change-the-address }

에디터는 기본적으로 `http://127.0.0.1:8126/`에서 제공됩니다. 다른 포트를 사용하려면 구성 파일에서 설정하세요.

```json
{
    "editor_server": {
        "port": 9000
    }
}
```

| 설정                 | 기본값      | 환경 변수                    | 설명                           |
| -------------------- | ----------- | ---------------------------- | ------------------------------ |
| `editor_server.host` | `127.0.0.1` | `GRIPTAPE_NODES_EDITOR_HOST` | 에디터가 수신 대기하는 주소입니다. |
| `editor_server.port` | `8126`      | `GRIPTAPE_NODES_EDITOR_PORT` | 에디터가 수신 대기하는 포트입니다. |

환경 변수는 구성 파일보다 우선합니다. 둘 중 하나를 변경한 후에는 엔진을 재시작하세요.

엔진은 지정한 포트를 정확히 그대로 사용합니다. 다른 프로그램이 이미 해당 포트를 사용 중이면 엔진은 오류를 로그에 남기고 로컬 에디터를 건너뛴 채 계속 실행됩니다. 같은 머신의 두 번째 엔진이 일반적인 원인입니다.

!!! warning "이 머신에서만 사용하세요"

    에디터 서버에는 로그인이 없습니다. 이 머신의 프로그램만 접근할 수 있도록 `editor_server.host`를 `127.0.0.1`로 유지하세요. 다른 머신에서 에디터를 사용하려면 [다른 머신의 엔진에 접속하기](transports.md#reach-an-engine-on-another-machine)를 참조하세요.

## 에디터가 시작되지 않을 때 (When the editor doesn't start) {: #when-the-editor-doesnt-start }

엔진의 준비 메시지에 로컬 주소 대신 `Return to: https://nodes.griptape.ai`가 표시되면 로컬 에디터가 시작되지 않은 것입니다. 엔진의 로그를 확인하세요.

- **"Not starting the local editor server: it needs the 'websocket_direct' transport"**: [설정하기](#set-it-up)에 나온 대로 `websocket_direct`를 켜세요.
- **"Editor server could not bind"**: 포트가 사용 중입니다. 다른 프로그램을 중지하거나 [다른 포트를 선택](#change-the-address)하세요.
- **에디터에 대한 내용이 없음**: `editor` extra가 설치되지 않았습니다. `uv tool install --force 'griptape-nodes[editor]'`로 다시 설치하세요.
