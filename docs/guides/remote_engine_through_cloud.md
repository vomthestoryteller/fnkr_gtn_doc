# Griptape Cloud를 통해 원격 엔진에서 라이브러리 실행하기 (Running a Library on a Remote Engine Through Griptape Cloud) {: #running-a-library-on-a-remote-engine-through-griptape-cloud }

이 가이드는 대형 GPU가 장착된 Windows 머신과 같은 두 번째 컴퓨터를 설정하여 특정 라이브러리의 노드를 대신 실행하도록 구성하는 방법을 안내합니다. 사용자는 자신의 컴퓨터에 있는 Griptape Nodes Desktop에서 계속 작업하고 두 엔진은 Griptape Cloud를 통해 연결되므로, 내부 네트워크를 통해 서로 직접 도달할 필요가 없습니다. 예제에서는 Diffusion Library를 사용하지만 워커(worker)에서 노드를 실행하는 모든 라이브러리에 동일한 단계가 적용됩니다.

사용자의 컴퓨터는 **워크스테이션 (workstation)**이고 다른 컴퓨터는 **원격 컴퓨터 (remote computer)**입니다. [다른 컴퓨터에서 노드 실행하기](run_nodes_on_another_computer.md)에서 작동 원리와 각 설정의 역할을 설명하며, 이 페이지에서는 실제 수행 순서를 안내합니다.

```mermaid
flowchart LR
    subgraph WS["Workstation"]
        D["Griptape Nodes Desktop<br/>editor and engine"]
        WC[("Hugging Face cache")]
    end
    subgraph GC["Griptape Cloud"]
        R["Engine registry<br/>and relay"]
    end
    subgraph RC["Remote computer"]
        E["gtn engine"]
        W["Library worker"]
        RCache[("Hugging Face cache")]
    end
    S[("Shared storage<br/>workspace and projects")]

    D -- "library's nodes, results" --- R
    R --- E
    E -- starts --> W
    D -. checks models .-> WC
    W -. loads models .-> RCache
    D --- S
    W --- S
```

워크스테이션은 라이브러리의 노드를 Griptape Cloud를 통해 원격 엔진으로 보내고, 원격 엔진은 이를 워커에서 실행합니다. 각 컴퓨터는 자체 캐시에서 모델을 읽고 공유 워크스페이스에서 파일을 읽습니다.

시작하기 전에 두 컴퓨터가 함께 사용할 워크스페이스를 네트워크 드라이브 같은 공유 스토리지에 두고 양쪽 모두에서 열 수 있는지 확인하세요. 파일 자체는 엔진 간에 전송되지 않습니다.

## 원격 컴퓨터에서 수행할 작업 (On the remote computer) {: #on-the-remote-computer }

### 1. 명령줄에서 Griptape Nodes 설치하기 (1. Install Griptape Nodes from the command line) {: #1-install-griptape-nodes-from-the-command-line }

[uv](https://docs.astral.sh/uv/getting-started/installation/)를 설치한 다음 아래 명령을 실행하세요:

```bash
uv tool install griptape-nodes
```

워크스테이션에서 실행 중인 것과 동일한 버전의 Griptape Nodes를 설치하세요. 원격 엔진은 Griptape Nodes Desktop이 아닌 `gtn`으로 실행해야 합니다. Desktop은 엔진을 시작할 때마다 연결 설정을 직접 지정하며 이 설정이 구성 파일을 덮어쓰므로, 원격 엔진을 위해 지정한 설정이 무시됩니다.

### 2. 워크스테이션과 동일한 조직에 로그인하기 (2. Sign in to the same organization as your workstation) {: #2-sign-in-to-the-same-organization-as-your-workstation }

두 엔진은 하나의 Griptape Cloud 조직 내에서만 서로를 찾을 수 있으므로, 원격 엔진의 자격 증명은 워크스테이션이 사용하는 조직에 속해야 합니다. Griptape 계정으로 Desktop에 로그인한 경우 Desktop에서 선택된 조직이 바로 해당 조직입니다. 그 조직의 API 키라면 무엇이든 작동하며 꼭 Desktop이 사용하는 것과 동일한 키일 필요는 없습니다. 워크스테이션이 Griptape Nodes 라이선스로 실행되는 경우 원격 엔진에도 라이선스를 부여하세요.

API 키를 사용하는 경우 한 번의 명령으로 키와 공유 워크스페이스를 설정합니다:

```bash
gtn init --no-interactive --api-key <your-api-key> --workspace-directory <path-to-shared-workspace>
```

라이선스를 사용하는 경우 `gtn init --no-interactive --workspace-directory <path-to-shared-workspace>`를 실행한 다음, 원격 엔진이 시작되는 환경에서 `GRIPTAPE_NODES_LICENSE`를 라이선스 키로 설정하세요.

원격 엔진의 워커는 프로젝트를 전환한 후에도 워크스테이션에 열려 있는 프로젝트로 함께 전환되므로, 라이브러리와 함께 사용할 모든 프로젝트를 원격 엔진도 알고 있어야 합니다. 프로젝트의 `griptape-nodes-project.yml`이 공유 워크스페이스 폴더 자체에 있다면 위 명령으로 충분합니다. 그 외의 다른 프로젝트들은 원격 컴퓨터에서 보이는 경로를 사용하여 원격 엔진 구성 파일의 `projects_to_register` 아래에 프로젝트 경로 또는 프로젝트들이 담긴 폴더를 나열하세요. 어떤 파일인지는 `gtn config list`로 확인할 수 있습니다:

```json
{
  "projects_to_register": ["<path-to-shared-projects-folder>"]
}
```

프로젝트에 상위(parent) 프로젝트가 있는 경우 상위 프로젝트도 함께 등록하세요.

### 3. 라이브러리 설치 및 모델 다운로드하기 (3. Install the library and download its models) {: #3-install-the-library-and-download-its-models }

```bash
gtn libraries download https://github.com/griptape-ai/griptape-nodes-library-diffusers
gtn models download <hugging-face-model-id>
```

워크스테이션과 동일한 라이브러리 버전을 사용하세요. 워크플로우에서 사용하는 모든 모델을 다운로드하세요. `gtn models list`를 실행하면 원격 컴퓨터의 Hugging Face 캐시에 있는 모델을 확인할 수 있습니다. 원격 엔진은 해당 캐시에서만 모델을 로드하며 워크플로우가 실행되는 동안에는 모델을 다운로드하지 않습니다. 워크스테이션에도 동일한 모델이 필요합니다([8단계](#8-download-the-same-models) 참조).

### 4. 연결 설정을 기본값으로 두기 (4. Leave the connection settings at their defaults) {: #4-leave-the-connection-settings-at-their-defaults }

Griptape Cloud를 통할 때 원격 엔진에는 별도의 전송(transport) 설정이 필요하지 않습니다. 자격 증명이 있으면 `websocket_api` 전송이 기본적으로 켜지며, `transports.websocket_direct.advertise_url`은 설정하지 않은 상태로 두어야 합니다. `advertise_url`이 설정되어 있으면 워크스테이션이 Griptape Cloud를 통하지 않고 직접 연결을 시도합니다.

어느 컴퓨터에서든 전송 설정을 변경하는 경우, 해당 컴퓨터 자체의 구성 파일(일반적으로 `~/.config/griptape_nodes/griptape_nodes_config.json`, `gtn config list`로 위치 확인 가능)에 넣으세요. 공유 프로젝트에 있는 구성 파일은 프로젝트가 열려 있는 동안 두 컴퓨터 모두에서 읽히며 [각 컴퓨터의 자체 설정을 덮어씁니다](configuration.md#configuration-loading).

### 5. 원격 엔진의 ID 복사하기 (5. Copy the remote engine's ID) {: #5-copy-the-remote-engines-id }

`gtn self info`는 엔진에 대한 전체 보고서를 출력하며 먼저 라이브러리를 로드하므로 약간의 시간이 걸립니다. ID만 가져오려면 다음을 실행하세요:

```bash
# macOS 및 Linux
gtn self info | grep "Engine ID"
```

```powershell
# PowerShell: 해당 줄 출력
gtn self info | Select-String "Engine ID"
# PowerShell: ID만 클립보드에 복사
(gtn self info | Select-String "Engine ID").Line.Split(":")[1].Trim() | Set-Clipboard
```

```bat
:: 명령 프롬프트 (Command Prompt)
gtn self info | findstr /C:"Engine ID"
```

엔진을 재시작해도 ID는 그대로 유지됩니다.

### 6. 엔진을 시작하고 실행 상태로 유지하기 (6. Start the engine and leave it running) {: #6-start-the-engine-and-leave-it-running }

```bash
gtn
```

Desktop을 시작하기 전에 원격 엔진을 먼저 시작하고, 워크스테이션이 해당 라이브러리의 노드를 실행할 때는 언제나 실행 상태로 유지하세요. Desktop이 시작될 때 원격 엔진이 실행 중이지 않았다면 원격 엔진을 켠 후 에디터에서 **Refresh Libraries**를 클릭하세요.

## 워크스테이션에서 수행할 작업 (On the workstation) {: #on-the-workstation }

### 7. Desktop에 로그인하기 (7. Sign in to Desktop) {: #7-sign-in-to-desktop }

Griptape Nodes Desktop을 열고 [2단계](#2-sign-in-to-the-same-organization-as-your-workstation)에서 사용한 조직으로 로그인하거나 라이선스로 활성화하세요. Desktop은 자체 엔진을 Griptape Cloud에 자동으로 연결하므로 여기서 연결 설정을 변경할 필요는 없습니다. 동일한 버전으로 동일한 라이브러리를 설치하세요.

### 8. 동일한 모델 다운로드하기 (8. Download the same models) {: #8-download-the-same-models }

워크스테이션은 노드를 원격 컴퓨터로 보내기 전에 자체 Hugging Face 캐시에서 노드의 모델을 확인합니다. 캐시에 모델이 없으면 워크스테이션에서 "Model '...' not found in available models!" 또는 "not in the local HF cache" 오류와 함께 노드가 실패하며 원격 컴퓨터에는 아무것도 전달되지 않습니다. **Model Management** 창과 노드의 모델 목록도 워크스테이션의 캐시를 보여줍니다.

따라서 두 컴퓨터 모두에 각 모델을 다운로드하세요. 또는 [공유 또는 관리형 캐시 사용하기](integrations/hugging_face.md#use-a-shared-or-managed-cache)에 설명된 대로 양쪽 컴퓨터에서 `HF_HOME`을 동일한 폴더로 설정하여 공유 스토리지의 단일 캐시를 가리키도록 지정하세요.

### 9. 라이브러리를 원격 엔진으로 보내기 (9. Send the library to the remote engine) {: #9-send-the-library-to-the-remote-engine }

`griptape_nodes_config.json`의 `distributed_execution.library_engines`에 라이브러리를 추가하고 5단계에서 복사한 ID와 짝지어 줍니다:

```json
{
  "distributed_execution": {
    "library_engines": {
      "Griptape Modular Diffusion Nodes Library": "3f2c8e1a-5b7d-4c9e-a0f1-2b3c4d5e6f70"
    }
  }
}
```

라이브러리 이름은 에디터의 Libraries 목록에 표시되는 이름과 정확히 일치해야 합니다. 로드된 라이브러리와 일치하지 않는 이름은 오류 없이 무시되며 해당 라이브러리는 워크스테이션에서 실행됩니다.

이 설정은 워크스테이션 자체의 구성 파일에 넣으세요. Desktop은 엔진의 구성을 `~/.config/griptape_nodes`가 아닌 자체 앱 데이터 폴더에 보관합니다:

- macOS: `~/Library/Application Support/Griptape Nodes/xdg_config_home/griptape_nodes/griptape_nodes_config.json`
- Windows: `%APPDATA%\Griptape Nodes\xdg_config_home\griptape_nodes\griptape_nodes_config.json`
- Linux: `~/.config/Griptape Nodes/xdg_config_home/griptape_nodes/griptape_nodes_config.json`

대신 프로젝트를 통해 설정을 공유하려면 프로젝트의 `griptape-nodes-project.yml` 옆에 있는 `griptape_nodes_config.json`에 넣으세요. 프로젝트가 열려 있는 동안 두 엔진 모두 해당 파일을 읽으며, 원격 컴퓨터는 거기서 자신의 ID를 확인하고 라이브러리를 직접 실행합니다. 열린 프로젝트가 없으면 어느 엔진도 워크스페이스의 구성 파일을 읽지 않습니다. 4단계에서 설명한 대로 전송 설정은 공유 파일에 넣지 마세요.

### 10. 라이브러리를 새로고침하고 작동 확인하기 (10. Refresh the libraries and check it works) {: #10-refresh-the-libraries-and-check-it-works }

에디터에서 **Refresh Libraries**를 클릭하거나 Desktop을 재시작하세요. 그러면 워크스테이션의 엔진 로그에 다음과 같은 줄이 표시됩니다:

```text
Asking 3f2c8e1a-5b7d-4c9e-a0f1-2b3c4d5e6f70 to start worker ... for library 'Griptape Modular Diffusion Nodes Library'.
```

해당 라이브러리를 사용하는 워크플로우를 실행하세요. 노드는 원격 컴퓨터에서 실행되며 결과, 진행 상태 및 미리보기가 에디터에 표시됩니다. 첫 번째 노드는 원격 컴퓨터가 라이브러리를 로드하는 동안 대기하며, Diffusers처럼 큰 라이브러리의 경우 시간이 다소 걸릴 수 있습니다.

위 로그 줄이 나타나지 않으면 라이브러리가 워크스테이션에서 실행되고 있는 것입니다. 9단계에 설명된 대로 라이브러리 이름과 설정이 어느 구성 파일에 있는지 확인하세요.

노드가 실패하면 [문제 해결](run_nodes_on_another_computer.md#troubleshooting)에서 해당 메시지를 찾아보세요.
