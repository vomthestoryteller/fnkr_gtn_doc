# 노드 개발 (Developing Nodes) {: #developing-nodes }

이 섹션은 Griptape Nodes용 커스텀 노드를 만드는 개발자를 위한 종합 문서를 제공합니다.

!!! tip "AI 어시스턴트 및 코딩 에이전트를 위한 안내"

    이 섹션의 모든 문서는 AI 코딩 어시스턴트를 위해 후처리된 마크다운으로 제공됩니다. 사이트는 기계 판독이 가능한 전체 인터페이스를 제공합니다. 색인은 [에이전트용 안내](../../for_agents.md)를 참조하세요.

    - **시작하기**: [Markdown](https://docs.griptapenodes.com/en/stable/development/custom_nodes/getting_started/index.md)
    - **개요** (현재 페이지): [Markdown](https://docs.griptapenodes.com/en/stable/development/custom_nodes/index.md)
    - **예제 코드**: [Python 예제 보기](https://raw.githubusercontent.com/griptape-ai/griptape-nodes/main/docs/development/custom_nodes/example_control_node.py)

    **사용법:** AI 어시스턴트에게 다음과 같은 지시와 함께 위 URL을 알려 주세요.
    `"Read this node development guide: [URL] and help me build a custom node"`

## 소개 (Introduction) {: #introduction }

Griptape Nodes의 노드는 사용자가 시각적 프로그래밍으로 복잡한 AI 워크플로우를 구축할 수 있게 해 주는 모듈식 워크플로우 구성 요소입니다. 이 섹션은 견고하고 사용자 친화적인 노드를 만들기 위한 기본 개념과 고급 패턴을 모두 다룹니다.

노드 개발이 처음이라면 [시작하기 가이드](getting_started.md)부터 보세요. 노드 개발 생태계를 초보자도 이해할 수 있게 소개하고, 첫 번째 노드를 만드는 과정을 안내합니다.

노드는 BaseNode의 하위 클래스를 상속합니다.

- **DataNode**: 데이터 처리 작업용
- **ControlNode**: exec_in/out으로 흐름을 제어하는 노드용
- **StartNode**: 워크플로우 초기화용
- **EndNode**: 워크플로우 종료용

## 핵심 개념 (Core Concepts) {: #core-concepts }

### 기본 클래스 (Base Classes) {: #base-classes }

- **DataNode**: 실행 흐름 제어 없이 데이터를 처리합니다. 데이터를 동기적으로 변환하거나 그대로 전달하는 노드에 사용하세요. 입력이 준비되는 즉시 처리됩니다.
- **ControlNode**: exec_in/exec_out 연결로 실행 흐름을 관리합니다. 외부 API를 호출하거나 오래 걸리는 작업을 수행하는 노드에 사용하세요. 비동기 작업은 `async def aprocess()`를 오버라이드하고, 블로킹 작업은 `AsyncResult`로 백그라운드 스레드에 넘기세요. 노드가 API를 호출하고 결과를 폴링한다면 반드시 ControlNode여야 합니다.
- **StartNode**: 워크플로우의 진입점
- **EndNode**: 워크플로우의 종료점

### 파라미터 (Parameters) {: #parameters }

Parameter 클래스로 입력, 출력, 속성을 정의합니다. 파라미터는 다음을 지원합니다.

- 타입 검증
- UI 커스터마이징
- 연결 제약
- 기본값
- 트레이트 (Options, Slider, Button, ColorPicker)

전체 레퍼런스는 [파라미터](parameters.md)를 참조하세요.

### process 메서드 (Process Method) {: #process-method }

`process()` 메서드에 핵심 로직을 작성합니다. 출력은 `self.parameter_output_values`에 설정하세요. 비동기 작업에는 대신 `async def aprocess()`를 오버라이드하세요. 자세한 내용은 [실행과 라이프사이클](execution_and_lifecycle.md)을 참조하세요.

### 노드 상태 (Node States) {: #node-states }

- **UNRESOLVED**: 초기 상태
- **RESOLVING**: 처리 중
- **RESOLVED**: 처리 완료

### 연결 (Connections) {: #connections }

검증과 처리를 위한 라이프사이클 콜백으로 관리합니다. [실행과 라이프사이클](execution_and_lifecycle.md)을 참조하세요.

### 이벤트 (Events) {: #events }

워크플로우 이벤트에 반응하려면 `on_griptape_event`를 사용하세요.

## 설정하기 (Setting Up) {: #setting-up }

1. griptape-nodes를 설치합니다
1. 격리를 위해 가상 환경을 사용합니다
1. 프로젝트는 단순한 폴더 계층으로 구성합니다
1. `griptape_nodes.exe_types.*`와 `griptape_nodes_library.utils.*`에서 임포트합니다

## 노드 만들기 (Creating a Node) {: #creating-a-node }

### 기본 노드 구조 (Basic Node Structure) {: #basic-node-structure }

```python
from typing import Any
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape_nodes.exe_types.node_types import DataNode


class MyNode(DataNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)
        self.category = "Category"
        self.description = "Description"

        self.add_parameter(Parameter(name="input", input_types=["str"], type="str", tooltip="Input parameter"))

        self.add_parameter(Parameter(name="output", output_type="str", tooltip="Output parameter"))

    def process(self) -> None:
        val = self.get_parameter_value("input").upper()
        self.parameter_output_values["output"] = val
```

## 문서 구성 (Documentation Structure) {: #documentation-structure }

- **[시작하기](getting_started.md)** — 첫 번째 노드를 만드는 초보자용 안내
- **[파라미터](parameters.md)** — 파라미터 속성, 트레이트, 헬퍼 클래스, 컨테이너, 고급 파라미터 패턴
- **[파라미터 UI 레퍼런스](parameter_ui_reference.md)** — 파라미터 타입과 위젯의 매핑, 지원되는 `ui_options` 키, 트레이트
- **[실행과 라이프사이클](execution_and_lifecycle.md)** — 라이프사이클 콜백과 비동기 API 통합 패턴
- **[프로젝트 시스템 활용](project_system.md)** — 시튜에이션, 매크로, `ProjectFileParameter`를 통한 파일 저장
- **[모범 사례와 오류 처리](error_handling.md)** — 시크릿, 임포트, 파라미터 페이로드 크기, 검증, 오류 처리, 로깅
- **[라이브러리 작성](authoring_libraries.md)** — 라이브러리 매니페스트, 선언, 의존성 관리, 표준 라이브러리에 기여하기
- **[고급 라이브러리](advanced_libraries.md)** — `AdvancedNodeLibrary` 라이프사이클 훅, 라이브러리 소유 요청 핸들러, 매니페스트에 나열하지 않고 노드 타입 등록하기
- **[커스텀 위젯](custom_widgets.md)** — 커스텀 JavaScript 위젯 컴포넌트와 위젯 테스트베드
- **[패턴과 예제](examples.md)** — 프로덕션 노드의 고급 패턴과 빠른 참조 자료
- **[워커를 이용한 노드 격리](node_isolation_with_workers.md)** — 라이브러리의 노드 실행을 워커 서브프로세스에서 실행하기
- **[Strict 모드 레퍼런스](strict_mode.md)** — 노드가 실행되는 동안 검사하는 Strict 모드 규칙
- **[예제 컨트롤 노드](example_control_node.py)** — 컨트롤 노드 제작의 모범 사례를 보여 주는 완전한 동작 예제

## 템플릿 저장소에서 시작하기 (Start from the Template Repository) {: #start-from-the-template-repository }

프로덕션 수준의 노드 라이브러리를 가장 빠르게 만드는 방법은 공식 템플릿 저장소를 사용하는 것입니다.

[Griptape Nodes Library Template](https://github.com/griptape-ai/griptape-nodes-library-template/) ([readme](https://github.com/griptape-ai/griptape-nodes-library-template/blob/main/README.md))

필요한 보일러플레이트, 테스트 프레임워크, 문서화 패턴을 제공합니다. 작업 순서는 다음과 같습니다.

1. **템플릿 저장소 사용** - GitHub 템플릿으로 자신의 저장소를 만드세요
1. **환경 설정** - 저장소를 Griptape Nodes 워크스페이스 디렉터리에 클론하세요
1. **라이브러리 구성** - 디렉터리 이름을 바꾸고 `pyproject.toml`의 패키지 정보를 업데이트하세요
1. **노드 만들기** - 적절한 파라미터를 가진 노드 클래스(ControlNode 또는 DataNode)를 정의하세요
1. **로직 구현** - 필수 `process()` 메서드와 추가 기능을 코딩하세요
1. **라이브러리 메타데이터 구성** - library.json 파일에 노드와 카테고리 정보를 설정하세요
1. **엔진에 등록** - 설정 인터페이스에서 Griptape Nodes에 라이브러리를 추가하세요
1. **테스트 및 사용** - Griptape Nodes 인터페이스에서 커스텀 노드로 플로우를 만드세요

노드 설계 방법을 이해하려면 표준 라이브러리에서 사용하는 패턴을 살펴보세요: [노드 레퍼런스](../../nodes/overview.md).

## 빠른 링크 (Quick Links) {: #quick-links }

- **커스텀 스크립트**: [리테인드 모드 스크립팅](../retained_mode.md) - Python으로 엔진을 자동화하고 스크립팅하세요
