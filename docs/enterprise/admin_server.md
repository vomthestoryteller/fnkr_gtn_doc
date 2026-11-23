# Admin Server (관리 서버)

Admin Server는 사내 네트워크 안에서 실행되며, Griptape Nodes 애플리케이션 인스턴스를 대신하여 Griptape Cloud 요청을 전달합니다. 인스턴스는 `cloud.griptape.ai`를 직접 가리키는 대신 Admin Server를 가리킵니다. 허용 대상과 클라이언트 프록시 설정을 구성하면 스토리지 및 모델 다운로드와 같은 다른 HTTPS 트래픽도 터널링할 수 있습니다. 방화벽 제어와 함께 사용하면 개별 애플리케이션 인스턴스를 공용 인터넷에서 분리할 수 있습니다.

## 사용하는 이유 (Why use it) {: #why-use-it }

Griptape Nodes를 온프레미스에 배포하는 스튜디오는 대개 모든 애플리케이션 인스턴스가 각자 공용 인터넷에 접속하는 것을 원하지 않습니다. Admin Server를 사용하면 이 연결을 한곳에서 관리할 수 있습니다.

- **인스턴스 잠금.** 애플리케이션이 Cloud 요청과 허용된 HTTPS 다운로드에 Admin Server를 사용하도록 구성한 다음, 방화벽 규칙으로 직접적인 인터넷 접근을 차단합니다.
- **단일 아웃바운드 지점.** 인스턴스마다 인터넷 접근을 열어 주는 대신 방화벽에서 Admin Server 호스트만 허용하고, 그곳에서 아웃바운드 트래픽을 감사합니다.
- **중앙 집중식 구성.** Admin Server를 통해 사내 네트워크 밖으로 나갈 수 있는 Cloud 경로와 HTTPS 대상을 선택합니다.

애플리케이션 인스턴스가 이미 `cloud.griptape.ai`에 직접 접속할 수 있고 사용 환경에서 이것이 허용된다면 Admin Server는 필요하지 않습니다.

Admin Server의 위치와 이를 통과하는 트래픽을 보여 주는 다이어그램은 [아키텍처 (Architecture)](../architecture.md#on-premises-configuration)를 참조하세요.

## Admin Server 받기 (Getting the Admin Server) {: #getting-the-admin-server }

Admin Server는 엔터프라이즈 고객에게 제공됩니다. 배포 환경용 Admin Server를 받으려면 [Foundry에 문의](https://www.foundry.com/products/griptape/request-demo)하세요.

## 기능 (Capabilities) {: #capabilities }

- **Cloud 요청 전달.** 애플리케이션의 Griptape Cloud 요청을 구성된 업스트림(기본값은 `https://cloud.griptape.ai`)으로 전달하며 호출자의 `Authorization` 헤더를 그대로 유지하므로, 라이선스와 세션이 Admin Server를 거쳐도 계속 작동합니다. 인증과 권한 부여의 최종 권한은 Griptape Cloud에 있습니다.
- **시작 시 검증.** 시작할 때 운영자의 Griptape Cloud API 키를 한 번 검증하므로, 잘못 구성된 배포는 나중에 문제를 일으키지 않고 부팅 시점에 즉시 실패합니다.
- **아웃바운드(egress) 필터링.** 사내 네트워크 밖으로 나갈 수 있는 Cloud 경로를 정확히 선택할 수 있습니다(선택 사항, [`forwarding`](#forwarding) 참조).
- **HTTPS 터널링.** 허용된 대상으로 가는 HTTPS 트래픽을 터널링합니다.
- **상태 확인 엔드포인트.** 로컬 `GET /health` 엔드포인트가 liveness 및 readiness 프로브용으로 `{"status":"ok"}`를 반환합니다.
- **구조화된 로깅.** 각 Cloud 요청은 완료 시점에 한 번 기록되며(메서드, 경로, 상태, 지연 시간, 클라이언트 IP, 기록된 바이트 수), 감사를 위해 JSON 또는 텍스트 형식을 사용합니다. 터널은 종료될 때 대상, 바이트 수, 지속 시간을 기록합니다.

## 구성 (Configuration) {: #configuration }

Admin Server는 `config.yaml` 파일에서 설정을 읽습니다. 구성은 다음 순서로 결정되며, 뒤에 오는 소스가 앞의 소스를 덮어씁니다.

1. 내장 기본값
1. `config.yaml` 파일 (기본 경로이며, 시작할 때 다른 경로를 지정할 수 있음)
1. 환경 변수

!!! note "타임아웃 기본값과 터널링 지원"

    여기에 표시된 서버 타임아웃 기본값은 Admin Server 0.3.0 이상에 적용됩니다. 버전을 확인하려면 `./server -version`을 실행하세요. 이전 버전에서는 `read_timeout`과 `write_timeout`의 기본값이 `30s`이므로 스트리밍 응답이 도중에 끊깁니다. 설정할 값은 [아래 경고](#server)를 참조하세요.

    HTTPS 터널링에는 Admin Server 0.4.0 이상이 필요합니다.

기본값을 사용한 전체 `config.yaml`은 다음과 같습니다.

```yaml
server:
  host: "0.0.0.0"
  port: 8080
  read_header_timeout: "10s"
  write_stall_timeout: "60s"
  idle_timeout: "120s"
  shutdown_timeout: "10s"

upstream:
  base_url: "https://cloud.griptape.ai"
  timeout: "120s"
  # Name of the environment variable that holds the Griptape Cloud API key.
  # The key value is never stored here — only the variable name.
  api_key_env: "GT_CLOUD_API_KEY"

logging:
  level: "info"   # debug | info | warn | error
  format: "json"  # json | text

forwarding:
  mode: "allow_all"  # allow_all | allow | deny
  rules: []

tunnel:
  allowed_hosts: []  # Empty disables HTTPS tunnels.
  idle_timeout: "5m"
```

### server {: #server }

| 키                    | 기본값    | 설명                                                                                                                                                                           |
| --------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `host`                | `0.0.0.0` | 서버가 수신 대기하는 주소입니다.                                                                                                                                               |
| `port`                | `8080`    | 서버가 수신 대기하는 포트입니다.                                                                                                                                               |
| `read_header_timeout` | `10s`     | 요청 헤더가 도착해야 하는 제한 시간입니다(`10s`와 같은 기간 문자열).                                                                                                           |
| `write_stall_timeout` | `60s`     | 클라이언트에 대한 단일 쓰기가 연결이 끊어지기 전까지 막혀 있을 수 있는 시간입니다. 매 쓰기 전에 다시 설정되므로 응답에 걸리는 전체 시간을 제한하지 않습니다. `0`이면 비활성화됩니다. |
| `idle_timeout`        | `120s`    | 요청 사이에 유휴 keep-alive 연결을 열어 두는 시간입니다.                                                                                                                       |
| `shutdown_timeout`    | `10s`     | 정상 종료(graceful shutdown) 중에 진행 중인 요청과 터널이 끝나야 하는 제한 시간입니다.                                                                                         |
| `read_timeout`        | `0` (꺼짐) | **더 이상 사용되지 않음.** *전체* 요청을 읽는 제한 시간이므로 업로드에 걸릴 수 있는 시간을 제한합니다. `read_header_timeout`을 사용하세요.                                      |
| `write_timeout`       | `0` (꺼짐) | **더 이상 사용되지 않음.** *전체* 응답을 쓰는 제한 시간입니다. `0`보다 큰 값은 스트리밍 응답을 도중에 끊습니다. `write_stall_timeout`을 사용하세요.                             |

!!! warning "`write_timeout`은 스트리밍 응답을 끊습니다"

    이 페이지와 예제 구성의 이전 버전에는 `read_timeout: "30s"`와 `write_timeout: "30s"`가 포함되어 있었습니다. `config.yaml`에 이 두 줄 중 하나라도 있다면 **`"0"`으로 설정하세요**.

    ```yaml
    server:
      read_timeout: "0"
      write_timeout: "0"
    ```

    `"0"` 설정은 모든 버전에서 올바릅니다. 해당 줄을 *삭제*하는 방법은 기본값이 이미 `0`인 0.3.0 이상에서만 작동합니다. 이전 빌드에서는 삭제한 줄이 그 빌드의 기본값인 `30s`로 돌아가므로 응답이 계속 끊깁니다. 모든 배포가 0.3.0 이상이 되면 해당 줄을 완전히 삭제해도 됩니다.

    `write_timeout`은 요청이 도착한 시점부터 측정되는 전체 응답에 대한 제한 시간이며, 유휴 타임아웃이 아닙니다. 에이전트 응답은 토큰 단위로 스트리밍되며 30초보다 오래 걸리는 경우가 흔하므로, 제한 시간이 지나면 서버가 응답을 도중에 끊습니다. Griptape Nodes에서는 채팅 응답이 문장 중간에서 멈추는 현상으로 나타나며, 애플리케이션 로그에는 다음과 같이 표시됩니다.

    ```text
    httpx.RemoteProtocolError: peer closed connection without sending complete message body
    ```

    `write_stall_timeout`이 이를 대체합니다. 단일 쓰기가 막혀 있을 수 있는 시간을 제한하므로, 멈춘 클라이언트는 여전히 연결이 끊어지지만 정상적인 스트림은 필요한 만큼 계속 실행됩니다.

    이를 테스트하기 위해 파일을 편집할 필요는 없습니다. 환경 변수가 `config.yaml`보다 우선합니다.

    ```bash
    export SERVER_WRITE_TIMEOUT=0
    # then restart the Admin Server
    ```

### upstream {: #upstream }

| 키            | 기본값                      | 설명                                                                                                                                                                                                                                                                                                                                               |
| ------------- | --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `base_url`    | `https://cloud.griptape.ai` | 서버가 요청을 전달하는 Griptape Cloud 루트입니다.                                                                                                                                                                                                                                                                                                  |
| `timeout`     | `120s`                      | Griptape Cloud가 응답을 *시작*하기를 기다리는 시간입니다. 응답에 걸리는 전체 시간은 제한하지 않으므로 스트리밍 응답에는 영향이 없습니다. 스트리밍되지 **않는** 요청은 전체 답변이 준비될 때까지 아무것도 보내지 않으므로 기본값을 넉넉하게 잡았습니다. 긴 생성 작업에서 `502 Bad Gateway`가 반환되면 이 값을 늘리세요. |
| `api_key_env` | `GT_CLOUD_API_KEY`          | Griptape Cloud API 키를 보관하는 환경 변수의 **이름**입니다.                                                                                                                                                                                                                                                                                       |

Admin Server에는 Griptape Cloud API 키가 필요하며, 시작할 때 이 키를 검증하여 운영자가 Griptape 조직을 소유하고 있는지 확인합니다. 이 키는 요청 경로에서는 사용되지 **않습니다**. 애플리케이션은 여전히 자체 `Authorization` 헤더를 보내며, 이 헤더는 변경 없이 그대로 전달됩니다.

키 값은 `config.yaml`에 저장되지 않습니다. 대신 `api_key_env`가 키를 읽어 올 환경 변수의 이름을 지정하며(기본값 `GT_CLOUD_API_KEY`), 키는 환경에 설정합니다.

```bash
export GT_CLOUD_API_KEY="gt-..."
```

다른 변수 이름을 사용하려면 `api_key_env`를 설정하고 해당 이름으로 키를 export하세요.

!!! warning "API 키를 절대 커밋하지 마세요"

    API 키는 `config.yaml`이 아니라 환경에 보관하세요. 설정 파일에는 키를 읽어 올 환경 변수의 이름만 있으므로, 버전 관리에 체크인할 수 있는 파일에 키 자체를 둘 필요가 없습니다.

### logging {: #logging }

| 키       | 기본값 | 설명                                                |
| -------- | ------ | --------------------------------------------------- |
| `level`  | `info` | 로그 상세 수준: `debug`, `info`, `warn`, `error`.   |
| `format` | `json` | 로그 출력 형식: `json` 또는 `text`.                 |

Admin Server는 로그를 표준 출력과 표준 오류로 기록하며 로그 파일은 만들지 않습니다. 로그 파일이 필요하면 시작할 때 리디렉션하거나(`./server -config config.yaml > admin-server.log 2>&1`), 컨테이너 런타임 또는 서비스 관리자가 스트림을 수집하도록 하세요. 로그 수집기에 전달하지 않고 사람이 직접 읽을 때는 `format: "text"`로 설정하세요.

다음 로그 줄은 요청과 터널을 진단할 때 유용합니다.

| 로그 줄                                     | 의미                                                                                                                                                                                                                         |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `starting server`                           | `config.yaml`과 환경 변수 재정의가 이미 적용된 서버 및 업스트림 타임아웃을 나열합니다.                                                                                                                                       |
| `response stream aborted before completion` | 응답을 끝낼 수 없었습니다. `bytes_out`(어디까지 전송되었는지)과 `request_id`가 포함됩니다. 일반적인 원인은 사용자가 응답 도중 탭을 닫는 것이므로 경고로 기록되며, 다른 원인은 쓰기 제한 시간이 경과한 경우입니다.               |
| `panic recovered`                           | Admin Server의 버그입니다. 호출자는 `500`을 받았습니다. 보고할 가치가 있습니다.                                                                                                                                              |
| `tunnels configured`                        | 시작 시 적용된 허용 호스트와 터널 유휴 타임아웃을 나열합니다.                                                                                                                                                                |
| `tunnel closed`                             | HTTPS 터널이 종료되었습니다. `info` 수준으로 `target`, `client_ip`, `bytes_up`, `bytes_down`, `duration`과 함께 기록됩니다.                                                                                                   |
| `tunnel rejected`                           | 터널을 열 수 없었습니다. `warn` 수준으로 `reason` 및 `target`과 함께 기록됩니다.                                                                                                                                             |

### forwarding {: #forwarding }

`forwarding` 블록은 Admin Server를 통해 나갈 수 있는 Cloud 경로를 제어합니다. 이는 업스트림 자체의 접근 제어 위에 추가되는 사내 네트워크용 아웃바운드 제어입니다. Cloud 리버스 프록시 요청에만 적용되며 HTTPS 터널에는 적용되지 않습니다. 터널 대상은 [`tunnel.allowed_hosts`](#tunnel)로 제어합니다.

| 키      | 기본값      | 설명                                                                                                  |
| ------- | ----------- | ----------------------------------------------------------------------------------------------------- |
| `mode`  | `allow_all` | `allow_all`, `allow`, `deny` 중 하나입니다(아래 참조).                                                |
| `rules` | _(비어 있음)_ | 허용하거나 거부할 경로입니다. 각 규칙은 절대 경로이며, 끝에 `/*`를 붙이면 접두사 일치가 됩니다.       |

세 가지 모드는 다음과 같습니다.

- **`allow_all`** (기본값) — 모든 경로를 전달합니다. `rules`는 무시됩니다.
- **`deny`** — 일치하는 경로를 **제외한** 모든 것을 전달합니다. 몇 가지 예외만 막을 때 가장 적합합니다.
- **`allow`** — 일치하는 경로**만** 전달합니다. 명시적이고 최소한의 범위만 허용하는 잠금 방식입니다.

각 규칙은 절대 경로입니다. 끝에 `/*`를 붙이면 접두사 일치가 되며(`/api/proxy/*`는 `/api/proxy`와 그 아래의 모든 경로와 일치), 붙이지 않으면 정확히 일치해야 합니다. 허용되지 않은 경로는 `403 {"error":"path not permitted"}`로 로컬에서 응답하며 업스트림에는 도달하지 않습니다.

예를 들어 Griptape Cloud 모델 프록시는 사내에 두고 나머지는 모두 전달하려면 다음과 같이 설정합니다.

```yaml
forwarding:
  mode: "deny"
  rules:
    - "/api/proxy/*"
```

가장 엄격한 방식으로 운영하려면 `allow` 모드를 사용하고 애플리케이션이 런타임에 필요로 하는 Cloud 경로만 나열하세요. 그 외의 Cloud 경로는 전달되지 않습니다. 다음은 필수 경로이며, `allow` 모드에서 이 중 하나라도 빠뜨리면 Admin Server가 시작되지 않습니다. 각 경로는 `/*`로 끝나는 접두사 규칙으로 작성해야 하며, `"/api/users"`나 `"/api/users/"` 같은 정확히 일치하는 규칙은 인정되지 않습니다.

```yaml
forwarding:
  mode: "allow"
  rules:
    - "/api/sessions/*"        # session allocation and lifecycle, including /api/sessions/{id}
    - "/api/session-renew/*"   # keep a session alive
    - "/api/session-release/*" # end a session
    - "/api/users/*"           # fetched on startup and on every heartbeat
    - "/api/organizations/*"   # fetched on startup and on every heartbeat
```

이는 제품이 실행되기 위해 반드시 필요한 최소 집합입니다. 허용하려는 Cloud 기능이 있는 경우에만 규칙을 추가하세요(예: 모델 프록시용 `/api/proxy/*`).

!!! note "인증이 아닌 아웃바운드 제어"

    전달 규칙은 어떤 경로가 사내 네트워크 밖으로 나갈 수 있는지를 결정할 뿐 인증이 아닙니다. 누가 무엇을 호출할 수 있는지에 대한 최종 권한은 Griptape Cloud에 있습니다. 애플리케이션이 런타임에 필요로 하는 핵심 경로(세션 수명 주기, 사용자, 조직 경로)는 절대 차단할 수 없습니다. 구성이 이를 차단하게 되면 Admin Server는 시작을 거부하고 문제가 되는 경로를 알려 줍니다. 따라서 제품을 실수로 망가뜨리지 않고 아웃바운드를 강화할 수 있습니다.

### tunnel {: #tunnel }

`tunnel` 블록은 Cloud 요청과 동일한 리스너 및 포트에서 HTTPS `CONNECT` 요청을 제어합니다. `allowed_hosts` 목록이 비어 있으면 터널이 비활성화됩니다. 설정은 시작 시 읽히므로 변경한 후에는 Admin Server를 다시 시작하세요.

| 키              | 기본값        | 설명                                                                                                                      |
| --------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `allowed_hosts` | _(비어 있음)_ | 허용된 대상 호스트 이름이며, 각 항목에 선택적으로 포트를 지정할 수 있습니다. 포트가 없는 항목은 `443` 포트만 허용합니다. |
| `idle_timeout`  | `5m`          | 양쪽 모두 이 시간 동안 데이터를 보내지 않으면 터널을 닫습니다. `0`이면 비활성화됩니다. 터널의 전체 지속 시간에는 제한이 없습니다. |

URL이나 경로 규칙이 아니라 호스트 이름을 사용하세요. `allowed_hosts`에는 다음과 같이 항목을 작성합니다.

| 사용하지 마세요              | 대신 사용            | 허용되는 대상                                                                                                                      |
| ---------------------------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `"https://github.com"`       | `"github.com"`       | `github.com:443`만 허용됩니다. URL 스킴은 제외하세요.                                                                              |
| `"github.com/downloads/*"`   | `"github.com"`       | 다운로드 경로뿐 아니라 `github.com:443`의 모든 경로가 허용됩니다. 경로 제한은 지원되지 않습니다.                                   |
| `"https://example.com:8443"` | `"example.com:8443"` | `8443` 포트의 `example.com`만 허용됩니다. 포트는 유지하고 URL 스킴은 제외하세요.                                                   |
| `*.hf.co` (따옴표 없는 YAML) | `"*.hf.co"`          | `hf.co`의 모든 하위 도메인(중첩된 하위 도메인 포함)이 허용되지만 `hf.co` 도메인 자체는 제외됩니다. YAML에서 와일드카드 항목은 따옴표로 감싸야 합니다. |

앞쪽 `*.` 와일드카드만 지원합니다. 잘못된 항목이 있으면 시작되지 않습니다. TLS는 종단 간(end-to-end)으로 유지되므로 Admin Server는 터널 내부의 경로를 제한하거나 콘텐츠를 검사할 수 없습니다.

!!! warning "리스너 접근 제한"

    Admin Server에 대한 접근을 신뢰할 수 있는 네트워크 클라이언트로 제한하세요. Admin Server에 접근할 수 있는 클라이언트는 구성된 대상으로 터널을 열 수 있습니다.

    와일드카드 도메인은 해당 DNS 운영자를 신뢰하는 경우에만 허용하세요. Admin Server는 허용된 호스트 이름이 확인되는 모든 주소로 연결하므로, 호스트 이름 허용 목록은 IP 주소 제한이 아닙니다.

## 환경 변수 재정의 (Environment variable overrides) {: #environment-variable-overrides }

모든 서버 설정은 환경 변수로 재정의할 수 있으며, 환경 변수는 `config.yaml`보다 우선합니다.

| 변수                         | 기본값                      | 설명                                                                       |
| ---------------------------- | --------------------------- | -------------------------------------------------------------------------- |
| `GT_CLOUD_API_KEY`           | _(필수)_                    | Griptape Cloud API 키(또는 `upstream.api_key_env`로 지정한 변수)입니다.    |
| `SERVER_HOST`                | `0.0.0.0`                   | 수신 대기 주소입니다.                                                      |
| `SERVER_PORT`                | `8080`                      | 수신 대기 포트입니다.                                                      |
| `SERVER_READ_HEADER_TIMEOUT` | `10s`                       | 요청 헤더 제한 시간입니다.                                                 |
| `SERVER_WRITE_STALL_TIMEOUT` | `60s`                       | 읽기를 멈춘 클라이언트에 대한 쓰기당 제한 시간입니다.                      |
| `SERVER_IDLE_TIMEOUT`        | `120s`                      | 유휴 keep-alive 연결 제한 시간입니다.                                      |
| `SERVER_SHUTDOWN_TIMEOUT`    | `10s`                       | 정상 종료 제한 시간입니다.                                                 |
| `SERVER_READ_TIMEOUT`        | `0` (꺼짐)                  | **더 이상 사용되지 않음.** 전체 요청 읽기 제한 시간으로 업로드 시간을 제한합니다. |
| `SERVER_WRITE_TIMEOUT`       | `0` (꺼짐)                  | **더 이상 사용되지 않음.** 전체 응답 쓰기 제한 시간으로 스트리밍 응답을 끊습니다. |
| `UPSTREAM_BASE_URL`          | `https://cloud.griptape.ai` | 업스트림 Griptape Cloud 루트입니다.                                        |
| `UPSTREAM_TIMEOUT`           | `120s`                      | 업스트림 응답 헤더 제한 시간입니다.                                        |
| `UPSTREAM_API_KEY_ENV`       | `GT_CLOUD_API_KEY`          | API 키를 보관하는 환경 변수의 이름입니다.                                  |
| `LOG_LEVEL`                  | `info`                      | 로그 상세 수준입니다.                                                      |
| `LOG_FORMAT`                 | `json`                      | 로그 출력 형식입니다.                                                      |
| `FORWARDING_MODE`            | `allow_all`                 | `allow_all`, `allow`, `deny` 중 하나입니다.                                |
| `FORWARDING_RULES`           | _(비어 있음)_               | 허용하거나 거부할 경로의 쉼표로 구분된 목록입니다.                         |
| `TUNNEL_ALLOWED_HOSTS`       | _(비어 있음)_               | 허용된 터널 대상의 쉼표로 구분된 목록이며, 포트를 선택적으로 지정할 수 있습니다. |
| `TUNNEL_IDLE_TIMEOUT`        | `5m`                        | 터널 비활성 타임아웃이며, `0`이면 비활성화됩니다.                          |

기간 값에는 `30s`, `2m`처럼 단위가 있어야 하며, `0`은 타임아웃을 비활성화합니다. 단위가 없는 값(`SERVER_READ_TIMEOUT=30`)은 요청한 것과 다른 타임아웃으로 조용히 실행되는 대신 Admin Server가 시작을 거부하게 만듭니다.

## 실행하기 (Running it) {: #running-it }

1. 환경에 Griptape Cloud API 키를 설정합니다.

    ```bash
    export GT_CLOUD_API_KEY="gt-..."
    ```

1. `config.yaml`을 준비하고([구성](#configuration) 참조) Admin Server를 시작합니다. 기본적으로 `0.0.0.0:8080`에서 수신 대기하며 `https://cloud.griptape.ai`로 전달합니다.

1. Griptape Nodes 애플리케이션 인스턴스가 `cloud.griptape.ai` 대신 Admin Server의 주소를 가리키도록 설정합니다. 다른 HTTPS 트래픽의 경우 [기타 HTTPS 트래픽 라우팅](#routing-other-https-traffic)도 함께 따르세요.

API 키가 없거나 유효하지 않거나 업스트림에 연결할 수 없으면 Admin Server는 이유를 기록하고 서비스를 시작하지 않고 종료하므로 구성 문제가 시작 시점에 드러납니다.

## 기타 HTTPS 트래픽 라우팅 (Routing other HTTPS traffic) {: #routing-other-https-traffic }

Admin Server는 라이브러리 설치, 모델 다운로드, 에셋 전송 및 워크플로우에 필요한 기타 서비스의 HTTPS 연결을 터널링할 수 있습니다. 이 기능에는 Admin Server 0.4.0 이상이 필요합니다. Cloud 엔드포인트만 설정해서는 이 트래픽이 라우팅되지 않습니다.

서버의 `config.yaml`에 대상을 추가한 후 서버를 다시 시작하세요. 다음은 일반적인 Griptape Nodes 작업에 권장되는 시작 구성입니다.

```yaml
tunnel:
  allowed_hosts:
    - "gtcazureservicesaprod.blob.core.windows.net"  # Griptape Cloud asset uploads and downloads
    - "github.com"                                 # GitHub repositories for node libraries
    - "pypi.org"                                   # Python package index for library dependencies
    - "files.pythonhosted.org"                     # Python package files downloaded from PyPI
    - "huggingface.co"                             # Hugging Face model repositories
    - "*.hf.co"                                    # Hugging Face subdomains serving model files
  idle_timeout: "5m"
```

배포 환경에 필요하지 않은 대상은 제거하세요. 리디렉션과 워크플로우에서 사용하는 공급자에 추가 호스트가 필요할 수 있습니다. 허용하려는 호스트만 추가하세요.

### 데스크톱 애플리케이션 (Desktop application) {: #desktop-application }

데스크톱 HTTPS 라우팅의 사전 요구 사항과 단계는 [Admin Server를 통해 HTTPS 트래픽 라우팅하기](using_the_admin_server.md#route-https-traffic-through-the-admin-server)를 참조하세요.

### 독립 실행형 엔진 (Standalone engine) {: #standalone-engine }

데스크톱 앱 외부에서 실행되는 엔진의 경우 엔진의 **실행 환경**에 다음 변수를 설정하고, `admin-server`를 실제 Admin Server 호스트 이름으로 바꾸세요.

```bash
export GT_CLOUD_BASE_URL=http://admin-server:8080
export HTTPS_PROXY=http://admin-server:8080
export NO_PROXY=localhost,127.0.0.1,admin-server
```

`GT_CLOUD_BASE_URL`은 엔진의 Cloud API 엔드포인트를 설정합니다. `HTTPS_PROXY`는 이를 지원하는 클라이언트가 다른 HTTPS 요청을 Admin Server를 통해 터널링하도록 지정합니다. `NO_PROXY`는 로컬 요청과 Admin Server 요청이 터널을 거치지 않도록 합니다.

이 환경에서 엔진을 실행하거나 서비스 또는 컨테이너 구성에 변수를 설정하세요. 엔진과 다운로드를 수행하는 모든 프로세스가 이 변수를 상속받아야 합니다. 모든 클라이언트가 프록시 환경 변수를 따르는 것은 아니므로 워크플로우에서 사용하는 클라이언트를 확인하세요.

`HTTP_PROXY`를 Admin Server로 설정하지 **마세요**. Admin Server는 일반 HTTP 포워드 프록시 트래픽을 지원하지 않으며, 이러한 요청은 의도한 대상이 아닌 구성된 Cloud 업스트림으로 전달됩니다.

### 관리되는 데스크톱 설정 (Managed desktop settings) {: #managed-desktop-settings }

`GTN_DESKTOP_SERVER_URL` 및 `GTN_DESKTOP_ROUTE_TRAFFIC_THROUGH_SERVER`를 사용하면 저장된 데스크톱 설정을 재정의할 수 있습니다. 값과 실행 방법은 [데스크톱 환경 변수](../guides/desktop/environment_variables.md)를 참조하세요.

이 설정은 방화벽 적용을 대신하지 않습니다. 프록시 설정을 무시하는 클라이언트의 직접 인터넷 접근을 차단하려면 방화벽 규칙을 사용하세요.

## 문제 해결 (Troubleshooting) {: #troubleshooting }

- **채팅 응답이 문장 중간에서 멈추거나**, 애플리케이션이 `peer closed connection without sending complete message body`를 기록합니다. 스트리밍 응답이 끊긴 것입니다. 거의 항상 `config.yaml`에 `write_timeout`이 설정되어 있기 때문입니다. [위의 경고](#server)를 참조하세요. 이 값을 `"0"`으로 설정하거나(또는 파일보다 우선하는 `export SERVER_WRITE_TIMEOUT=0`을 사용) 다시 시작하세요.

    Admin Server 자체 로그로 확인할 수 있습니다. `starting server` 줄에 사용 중인 모든 타임아웃이 표시되므로 먼저 그곳에서 `write_timeout`을 확인하세요. `response stream aborted before completion` 경고는 서버가 응답을 종료했으며 그때까지 몇 바이트를 전송했는지 보여 줍니다. `write_timeout=0s`인데도 응답이 계속 잘린다면 다른 곳에서 끊기고 있는 것이므로, Admin Server 앞단의 로드 밸런서, 인그레스 컨트롤러, TLS 종단 장치를 확인하세요. 각각 자체 응답 타임아웃이 있습니다.

- **스트리밍되지 않는 긴 생성 작업에서 `502 Bad Gateway`가 발생합니다.** `upstream.timeout`은 Griptape Cloud가 응답을 *시작*하기까지 걸릴 수 있는 시간을 제한하며, 스트리밍되지 않는 생성 작업은 전체 답변이 준비될 때까지 아무것도 보내지 않습니다. 이 값을 늘리세요.

- **대용량 업로드가 중간에 실패합니다.** `read_timeout`은 요청 본문이 도착하는 데 걸리는 전체 시간을 제한하므로 실질적으로 업로드 크기를 제한합니다. 0.3.0 이상에서는 기본적으로 꺼져 있습니다. `config.yaml`에 이 값이 설정되어 있다면 `"0"`으로 설정하세요.

- **서버가 시작되지 않습니다.** `GT_CLOUD_API_KEY`가 설정되어 있고 유효한지 확인하세요. Admin Server는 시작할 때 이를 검증하며, 검증할 수 없으면 실패 처리(fail closed)합니다. 환경 변수를 지목하는 시작 오류(`invalid SERVER_WRITE_TIMEOUT: "30" is not a duration`)는 기간 값에 단위가 빠졌다는 뜻이므로 `30s`를 사용하세요.

- **모든 요청에서 `502`가 발생합니다.** Admin Server가 업스트림에 연결할 수 없습니다. `upstream.base_url`로의 네트워크 아웃바운드, DNS 확인, 사내 프록시의 TLS 가로채기를 확인하세요.

- **`403 {"error":"path not permitted"}`.** `forwarding` 규칙이 해당 경로를 차단하고 있습니다. 해당 경로가 나갈 수 있어야 한다면 `forwarding.mode` / `forwarding.rules`를 조정하세요.

- **`403 {"error":"tunnel host not permitted"}`.** `tunnel rejected` 로그의 `target`을 포트까지 포함하여 `tunnel.allowed_hosts`와 비교하세요. 빈 목록은 터널을 비활성화하며, 와일드카드는 기본 도메인을 포함하지 않습니다. 리디렉션으로 다른 호스트에 연결될 수도 있습니다. 허용 목록을 변경한 후에는 다시 시작하고 `TUNNEL_ALLOWED_HOSTS` 재정의가 있는지 확인하세요.

- **`502 {"error":"tunnel host unreachable"}`.** 대상은 허용되었지만 Admin Server가 연결할 수 없습니다. 로그에 표시된 호스트와 포트에 대한 Admin Server의 DNS 및 아웃바운드 방화벽 접근을 확인하세요.

- **일정 시간 동안 활동이 없는 후 HTTPS 터널이 닫힙니다.** `tunnel.idle_timeout`의 기본값은 `5m`입니다. 클라이언트에 더 긴 일시 중지가 필요하면 이 값을 늘리거나 `"0"`으로 설정하여 유휴 상태에 따른 종료를 비활성화하세요. 이 타임아웃은 활성 다운로드의 지속 시간을 제한하지 않습니다.
