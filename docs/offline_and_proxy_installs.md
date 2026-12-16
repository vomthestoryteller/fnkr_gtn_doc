# 오프라인 및 프록시 설치 (Offline and Proxy Installs) {: #offline-and-proxy-installs }

이 페이지는 HTTP(S) 프록시를 통해서만 인터넷에 연결되거나, 자체 인증 기관(CA)으로 TLS를 검사하거나, 인터넷에 전혀 연결되지 않는 네트워크에서 Griptape Nodes를 실행하는 방법을 다룹니다.

Griptape Nodes에는 자체 프록시 설정이 없습니다. 대신 Python의 HTTP 클라이언트, `uv`(Python 패키지 설치 도구), `git`(라이브러리 다운로드 도구), Hugging Face 클라이언트(모델 다운로드 도구) 등 내부 도구가 이미 읽는 표준 환경 변수를 통해 프록시 뒤에서 작동합니다. 완전히 연결이 끊긴 모드는 없습니다. 로그인하거나 라이선스를 활성화하려면 항상 직접 또는 [Admin Server](enterprise/admin_server.md)를 통해 Griptape Cloud에 도달할 수 있는 경로가 필요합니다.

## 네트워크가 필요한 항목 (What needs the network) {: #what-needs-the-network }

| 항목                                                | 연결 대상                                                   | 시점                                                                        |
| --------------------------------------------------- | ----------------------------------------------------------- | --------------------------------------------------------------------------- |
| 로그인, 라이선스 인증, Griptape Cloud 스토리지      | `cloud.griptape.ai` 또는 자체 Admin Server                  | 시작 시, 이후 주기적으로                                                    |
| 엔진 이벤트                                         | `api.nodes.griptape.ai` (WebSocket)                         | 엔진이 실행되는 동안                                                        |
| 노드 라이브러리                                     | GitHub 또는 라이브러리의 Git URL이 가리키는 위치            | 첫 실행 시(표준 라이브러리), 그리고 라이브러리를 설치하거나 업데이트할 때   |
| 라이브러리 Python 의존성                            | PyPI 또는 라이브러리의 자체 패키지 인덱스                   | 라이브러리가 등록될 때                                                      |
| 라이브러리 환경용 Python 인터프리터                 | GitHub (`uv`가 다운로드하는 python-build-standalone)        | 라이브러리 환경이 처음 생성되고 일치하는 Python을 찾지 못했을 때            |
| 모델                                                | Hugging Face                                                | 모델을 다운로드할 때                                                        |
| 데스크톱 앱 업데이트                                | Griptape의 업데이트 피드                                    | [정책으로 비활성화](enterprise/disabling_app_updates.md)하지 않은 경우      |
| 수동 엔진 설치 (`install.sh` / `install.ps1`)       | `astral.sh` (`uv`용), PyPI, GitHub (Python 3.12용)          | 설치 시에만                                                                 |

데스크톱 앱은 Python, 엔진, 에디터, `git`을 번들로 포함합니다. 노드 라이브러리, 그 의존성, 모델은 번들로 포함하지 않습니다.

## 프록시 뒤에서 실행하기 (Running behind a proxy) {: #running-behind-a-proxy }

Griptape Nodes가 시작되는 환경에 표준 프록시 변수를 설정하세요:

```shell
HTTPS_PROXY=http://proxy.example.com:8080
HTTP_PROXY=http://proxy.example.com:8080
NO_PROXY=localhost,127.0.0.1
```

`NO_PROXY`에 `localhost`와 `127.0.0.1`을 유지하세요. 엔진은 채팅 에이전트에 도구를 제공하는 서버처럼 로컬 머신에서 직접 실행하는 서버에 연결하는데, 프록시는 이러한 서버에 도달할 수 없습니다.

데스크톱 앱은 자신의 환경을 엔진으로 전달하지만, 셸 프로필의 변수는 읽지 않습니다. 앱 프로세스가 상속받을 수 있는 위치에 설정하세요. Windows에서는 사용자 또는 시스템 환경 변수로, macOS에서는 `launchctl setenv`로(설정 후 앱 재시작), Linux에서는 데스크톱 세션의 환경에 설정합니다.

Desktop 0.32.0부터는 Admin Server를 통해 트래픽을 라우팅하지 않는 한, 앱이 PAC 파일을 포함한 운영 체제의 프록시 설정 대신 `HTTPS_PROXY`를 통해 자체 로그인 및 API 요청도 전송합니다. 따라서 내부 네트워크의 [Admin Server](enterprise/admin_server.md)처럼 기존 OS 설정이 직접 도달했던 호스트는 `NO_PROXY`에 포함해야 합니다. 그렇지 않으면 요청이 프록시로 전달되어 거부될 수 있으며(주로 `403` 발생), 호스트 자체(`admin-server.example.com`) 또는 하위 모든 호스트를 포괄하는 도메인(`.example.com`)을 지정하면 됩니다.

`git`도 동일한 변수를 읽습니다. 대신 별도의 프록시를 지정하려면 `git config --global http.proxy http://proxy.example.com:8080`을 사용하세요.

## TLS 검사 및 사내 인증서 (TLS inspection and corporate certificates) {: #tls-inspection-and-corporate-certificates }

프록시가 조직의 인증 기관(CA)으로 HTTPS 트래픽에 재서명하는 경우, 각 도구가 해당 CA를 신뢰해야 합니다:

- **`uv` (라이브러리 의존성).** 데스크톱 앱은 이미 `uv`가 운영 체제의 인증서 저장소를 사용하도록 지시하므로 OS가 신뢰하는 CA가 작동합니다. 수동 엔진 설치의 경우 `UV_SYSTEM_CERTS=1`을 직접 설정하세요.
- **`git` (라이브러리 다운로드).** macOS와 Windows에서 `git`은 OS 인증서 저장소를 사용합니다. Linux에서 데스크톱 앱에 번들된 `git`은 자체 CA 번들을 사용하므로, 사내 CA가 포함된 PEM 파일을 `GIT_SSL_CAINFO`에 지정하세요.
- **엔진 자체의 HTTPS 및 WebSocket 연결**은 운영 체제의 인증서 저장소를 기준으로 검증합니다. 해당 저장소에 사내 CA를 설치하세요.

`UnknownIssuer` 또는 `CERTIFICATE_VERIFY_FAILED`가 언급된 인증서 오류는 일반적으로 이 중 하나가 누락되었음을 의미합니다.

## 내부 패키지 인덱스 사용하기 (Using an internal package index) {: #using-an-internal-package-index }

라이브러리 의존성은 자체 환경 변수를 읽는 `uv`로 설치됩니다. PyPI 대신 내부 PyPI 미러에서 설치하려면 다음을 설정하세요:

```shell
UV_DEFAULT_INDEX=https://pypi.internal.example.com/simple
```

`uv`가 내부 python-build-standalone 미러에서 Python 인터프리터를 가져오게 하려면 `UV_PYTHON_INSTALL_MIRROR`를 설정하세요. 전체 목록은 [uv 환경 변수 레퍼런스](https://docs.astral.sh/uv/reference/environment/)를 참조하세요.

라이브러리는 매니페스트(`pip_install_flags`)에 자체 인덱스를 선언할 수도 있으며, 이는 라이브러리 작성자가 설정합니다.

## 인터넷 연결이 없는 경우 (Without internet access) {: #without-internet-access }

워크플로우가 런타임에 필요로 하는 모든 항목은 로컬에 둘 수 있지만, 먼저 인터넷 연결이 가능한 머신에서 가져와 배치해야 합니다:

- **라이브러리.** 각 라이브러리를 머신(또는 내부 Git 서버)에 클론하고 디스크에서 등록하세요. **Settings → Libraries**에서 **Libraries To Register** 아래의 **Add Library** 버튼은 이미 보유한 `griptape_nodes_library.json`을 허용합니다. 내부 Git URL도 **Libraries** 패널의 **Add Library**에서 작동합니다.
- **자체 도구가 제공하는 라이브러리.** 스튜디오가 패키지 관리자, 컨테이너 이미지 또는 런처를 통해 라이브러리와 패키지를 직접 설치하는 경우 `library.provisioned_by = "environment"`를 설정하세요. 그러면 엔진은 `GTN_LIBRARY_PATHS`에 나열된 라이브러리만 로드하며, 라이브러리를 다운로드, 업데이트 또는 설치하거나 이를 위한 Python 환경을 빌드하지 않습니다. 자세한 내용은 [관리형 환경에서 실행하기](guides/managed_environment.md)를 참조하세요.
- **라이브러리 의존성.** `uv`가 내부 인덱스를 가리키도록 하거나(위 참조), 연결된 상태에서 각 라이브러리의 의존성을 한 번 설치하세요. 이후 `UV_OFFLINE=1`을 설정하여 `uv`가 네트워크 연결을 시도하지 않도록 중단하세요. 그러면 보유하지 않은 패키지가 필요한 설치는 멈추지(hang) 않고 즉시 실패합니다.
- **모델.** 연결된 상태에서 모델을 다운로드하거나 Hugging Face 캐시를 머신에 복사하세요. `HF_HUB_OFFLINE=1`을 설정하여 Hugging Face 클라이언트가 Hub에 연결하지 않도록 하거나, `HF_ENDPOINT`를 설정하여 내부 미러를 사용하세요.
- **데스크톱 앱 업데이트.** [정책 파일](enterprise/disabling_app_updates.md)로 업데이트를 끄고 새 버전을 직접 배포하세요.

`library.dependency_install_behavior = "never"`는 라이브러리 등록을 오프라인으로 만들지 않습니다. 이 설정은 라이브러리가 의존하는 다른 라이브러리를 엔진이 다운로드하는 것만 중단하며, Python 의존성은 여전히 `uv`로 설치됩니다. 모든 라이브러리 다운로드 및 설치를 중단하는 설정은 `library.provisioned_by = "environment"`입니다.

라이선스 인증에는 여전히 Griptape Cloud가 필요합니다. 직접적인 인터넷 연결이 없는 네트워크에서는 [Admin Server](enterprise/admin_server.md)를 외부에 도달하는 단일 호스트로 실행하고, 네트워크 경계를 통과하는 정확한 항목은 [아키텍처](architecture.md)를 참조하세요.
