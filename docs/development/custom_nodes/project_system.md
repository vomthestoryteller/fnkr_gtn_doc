# 프로젝트 시스템 활용 (Working with the Project System) {: #working-with-the-project-system }

**프로젝트 시스템 (project system)**은 Griptape Nodes의 중앙 집중식 파일 관리 프레임워크로, 모든 워크플로우에서 파일 구성, 이름 지정, 저장을 처리합니다. 하드코딩된 파일 경로를 없애고, 파일 작업에 일관되고 설정 가능한 방식을 제공합니다. 이 페이지에서는 노드 개발자 측면, 즉 노드가 프로젝트 시스템을 통해 파일을 저장하는 방법을 다룹니다.

## 개념 (Concepts) {: #concepts }

프로젝트 시스템의 개념(워크스페이스, 프로젝트 템플릿, 상황, 매크로, 디렉토리, 환경 변수)은 [프로젝트 시스템 가이드](../../guides/projects/index.md)에 설명되어 있습니다.

- [개요](../../guides/projects/index.md) — 각 구성 요소가 어떻게 맞물리는지 설명합니다
- [상황 (Situations)](../../guides/projects/situations.md) — 이름이 지정된 파일 저장 시나리오, 충돌 정책, 기본 상황 전체 표
- [매크로 (Macros)](../../guides/projects/macros.md) — 파일 경로를 만드는 데 사용하는 템플릿 구문
- [디렉토리 (Directories)](../../guides/projects/directories.md) — 매크로에서 참조하는 논리 이름-경로 매핑
- [사용자 지정 가이드](../../guides/projects/customization.md) — 사용자가 `griptape-nodes-project.yml`을 통해 경로와 상황을 재정의하는 방법

노드 작성자를 위한 요약은 다음과 같습니다. **상황 (situation)**은 파일 저장 시나리오(예: `save_node_output`)의 이름이고, 그 **매크로 (macro)** 템플릿(예: `{outputs}/{node_name?:_}{file_name_base}{_index?:03}.{file_extension}`)이 구체적인 경로를 생성합니다. 사용자는 노드 코드를 전혀 바꾸지 않고도 이 모든 것을 사용자 지정할 수 있습니다.

## 노드에서 프로젝트 시스템 사용하기 (Using the Project System in Nodes) {: #using-the-project-system-in-nodes }

노드에서 프로젝트 파일을 다루는 주요 패턴은 두 가지입니다.

### 패턴 1: ProjectFileParameter (노드 출력에 권장) (Pattern 1: ProjectFileParameter (Recommended for Node Outputs)) {: #pattern-1-projectfileparameter-recommended-for-node-outputs }

노드에 사용자가 사용자 지정할 수 있는 출력 파일 파라미터가 있을 때는 `ProjectFileParameter`를 사용하세요.

```python
from griptape_nodes.exe_types.param_components.project_file_parameter import ProjectFileParameter
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape.artifacts.video_url_artifact import VideoUrlArtifact


class MyVideoNode(ControlNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)

        # Add regular output parameter
        self.add_parameter(
            Parameter(
                name="output_video",
                output_type="VideoUrlArtifact",
                tooltip="Generated video",
                allowed_modes={ParameterMode.OUTPUT},
            )
        )

        # Add project file parameter for output file configuration.
        # `situation` declares which situation this node saves under. It defaults
        # to "save_node_output", but pass it explicitly so the choice is visible.
        self._output_video_file = ProjectFileParameter(
            node=self,
            name="output_video_file",
            default_filename="output_video.mp4",
            situation="save_node_output",
        )
        self._output_video_file.add_parameter()

    def process(self) -> None:
        # ... generate video_bytes ...

        # Use build_file() to get a ProjectFileDestination
        dest = self._output_video_file.build_file()
        saved = dest.write_bytes(video_bytes)

        # Set the output parameter with the saved location
        self.parameter_output_values["output_video"] = VideoUrlArtifact(saved.location)
```

**핵심 사항:**

- `ProjectFileParameter`는 사용자가 설정할 수 있는 UI 파라미터를 만듭니다
- `build_file()`을 호출하여 `ProjectFileDestination` 인스턴스를 가져옵니다
- `write_bytes()`로 파일을 저장합니다
- 저장된 파일의 URL/경로는 `saved.location`으로 접근합니다

**상황이 선택되는 방식:**

`situation` 인수는 노드가 자신의 상황을 선언하는 유일한 위치입니다. 이것은 생성자 인수이며 노드의 파라미터가 아닙니다. 사용자는 노드 화면에서 상황 필드를 보거나 편집하지 않습니다. 기본값은 `save_node_output`이므로 생략해도 유효하지만, 노드를 읽는 사람이 어떤 상황이 사용되는지 알 수 있도록 명시적으로 전달하세요.

이렇게 만들어진 UI 파라미터(관례상 `output_file`이라는 이름)는 경로가 아니라 파일 이름을 담습니다. `build_file()`은 그 파일 이름을 `file_name_base`와 `file_extension`으로 나눈 다음 상황의 매크로로 해석하므로, 파라미터 값은 최종 경로의 일부일 뿐입니다. 사용자가 `save_node_output` 노드에 `render.png`를 입력하면 `outputs/MyNode_render.png`가 됩니다.

상황 이름은 파라미터 값에는 표시되지 않지만, `add_parameter()`가 생성하는 툴팁(`Output filename (uses 'save_node_output' situation template)`)에는 나타나며, 사용자는 이를 통해 상황을 알게 됩니다.

사용자는 파라미터의 톱니바퀴 버튼으로 노드별로 상황을 재정의할 수 있습니다. 이 버튼은 노드가 선언한 상황이 미리 채워진 `FileOutputSettings` 노드를 생성합니다. 해당 노드가 연결되면 `build_file()`은 *그 노드의* `FileDestination`을 반환하고, 노드의 `situation` 인수는 우회됩니다. 노드의 동작을 가장 정확히 설명하는 상황을 선택하고, 그 이후의 변경은 사용자에게 맡기세요.

`build_file()`은 `GetConnectedFileDestinationRequest`로 연결된 설정 노드를 읽으며, 이 요청은 설정 노드가 있는 곳에서 응답되므로 노드가 워커 (worker)에서 실행될 때도 동작합니다. `ProjectFileParameter`를 거치지 않고 연결된 설정 노드를 읽는 경우에는 직접 그 요청을 보내고, `griptape_nodes.files.project_file`의 `file_destination_from_spec(spec, self.workflow)`로 대상을 다시 만드세요. 그러면 어떤 스레드에서든 노드의 워크플로우에 기록됩니다. 설정 노드를 이름으로 조회하지 마세요. 워커에는 해당 노드가 없습니다. `ProjectDirectoryParameter`와 `ProjectFileSequenceParameter`는 `GetConnectedDirectoryDestinationRequest`와 `GetConnectedFileSequenceDestinationRequest`를 같은 방식으로 사용합니다.

**❌ 흔한 실수: write_bytes() 반환값을 캡처하지 않음**

```python
# WRONG - Don't do this:
dest = self._output_video_file.build_file()
dest.write_bytes(video_bytes)  # ❌ Return value not captured
artifact = VideoUrlArtifact(dest.location)  # Using dest, not saved file

# This will fail with: "Failed because missing required variables: file_extension, file_name_base"
```

**실패하는 이유:** `{file_extension}`, `{file_name_base}` 같은 매크로 변수는 `build_file()`이 아니라, 파일을 저장하고 저장된 파일 객체를 반환하는 `write_bytes()` 시점에 해석됩니다. 쓰기 전에 `dest.location`을 사용하면 매크로 해석 오류가 발생합니다.

```python
# CORRECT:
dest = self._output_video_file.build_file()
saved = dest.write_bytes(video_bytes)  # ✅ Capture return value
artifact = VideoUrlArtifact(saved.location)  # Use saved file's resolved location
```

`saved` 객체에는 모든 매크로가 채워진, 완전히 해석된 파일 경로가 들어 있습니다.

### 패턴 2: ProjectFileDestination 직접 사용 (유틸리티 함수용) (Pattern 2: ProjectFileDestination Directly (For Utility Functions)) {: #pattern-2-projectfiledestination-directly-for-utility-functions }

유틸리티 함수에서 사용하거나 사용자 설정이 필요 없을 때는 `ProjectFileDestination.from_situation()`을 직접 사용하세요.

```python
from griptape_nodes.files.project_file import ProjectFileDestination
from griptape.artifacts.video_url_artifact import VideoUrlArtifact


def frames_to_video_artifact(frames: list, fps: int = 30, video_format: str = "mp4") -> VideoUrlArtifact:
    """Convert a list of frames to a VideoUrlArtifact."""
    # ... process frames into video_bytes ...

    # Save using project file system
    dest = ProjectFileDestination.from_situation(filename=f"video.{video_format}", situation="save_node_output")
    saved = dest.write_bytes(video_bytes)

    return VideoUrlArtifact(saved.location)
```

**핵심 사항:**

- `from_situation()`을 사용하여 이름이 지정된 상황으로 대상을 만듭니다
- `filename` 파라미터는 기본 파일 이름이며, 상황의 매크로에 의해 변환됩니다
- 상황(예: "save_node_output")이 최종 경로와 충돌 동작을 결정합니다

### 파일을 저장한 노드 이름 지정하기 (Naming the Node That Saved a File) {: #naming-the-node-that-saved-a-file }

`ProjectFileParameter.build_file()`을 통해 저장된 파일에는 파일을 저장한 노드, 그 라이브러리 및 라이브러리 버전이 표시되므로 프로비넌스 레코드([프로비넌스 설정](../../guides/projects/customization.md#provenance-settings) 참조)가 올바른 노드를 기록합니다. `ProjectFileDestination.from_situation()`을 직접 호출할 때도 동일하게 작동하도록 `producing_node`를 전달하세요:

```python
from griptape_nodes.retained_mode.file_metadata.provenance import ProducingNodeIdentity

dest = ProjectFileDestination.from_situation(
    filename="video.mp4",
    situation="save_node_output",
    producing_node=ProducingNodeIdentity(name=self.name, node_type=type(self).__name__),
)
```

이를 생략하면 레코드는 실행 중인 노드로부터 노드를 추정하며 추정했다는 사실을 기록합니다. 여러 노드가 동시에 실행될 때는 이 추정이 잘못된 노드를 가리킬 수 있습니다.

엔진 자체는 프로비넌스를 기록하지 않습니다. 애플리케이션이 `EventManager.set_artifact_capture_hook`으로 아티팩트 캡처 훅을 설치하여 이를 추가하며, 프로토콜은 `retained_mode/managers/artifact_capture.py`에 문서화되어 있습니다. 훅이 설치되지 않은 상태에서는 저장 작업이 전달하는 프로비넌스 정보가 무시됩니다.

### 스레드 또는 스레드 풀에서 저장하기 (Saving from a Thread or Thread Pool) {: #saving-from-a-thread-or-thread-pool }

`{outputs}` 같은 매크로는 노드가 속한 워크플로우를 기준으로 해석됩니다. `File`, `FileDestination`, `Directory`, `FileSequence`는 자신이 만들어진 워크플로우를 유지하므로 어떤 스레드에서든 그곳에 기록합니다. `ProjectFileParameter.build_file()`과 다른 파라미터 빌더는 `threading.Thread`나 `ThreadPoolExecutor` 작업 안을 포함해 어디에서 호출하든 노드의 워크플로우를 기준으로 만듭니다.

```python
with ThreadPoolExecutor() as pool:
    list(pool.map(lambda job: self._output_file.build_file().write_bytes(render(job)), jobs))
```

일반 스레드나 풀의 코드는 자신이 어떤 워크플로우를 위해 일하는지 알지 못하므로, 그곳에서 `ProjectFileDestination.from_situation()`이나 `File(...)`로 만든 핸들에는 자체 워크플로우가 없습니다. `process()` 또는 `aprocess()`에서 핸들을 만들어 스레드에 넘기거나, 워크플로우를 명시하세요. `ProjectFileDestination.from_situation_in_workflow(self.workflow, ...)`를 호출하거나, `File`, `FileDestination`, `Directory`, `FileSequence` 생성자에 `workflow=self.workflow`를 전달합니다.

그런 스레드에서 직접 보내는 `ResolveMacroPathRequest`나 `CreateStaticFileDownloadUrlFromPathRequest` 같은 요청에도 같은 내용이 적용됩니다. 이 요청들은 그곳에서 워크플로우를 지정하지 않으므로 `{workflow_dir}`이 빠지고, 기본 프로젝트의 `{outputs}`는 워크플로우 폴더가 아닌 워크스페이스 아래로 해석됩니다. `self.workflow.handle_request(...)`로 보내거나, 노드의 컨텍스트 복사본에서 스레드를 시작하세요.

```python
threading.Thread(target=contextvars.copy_context().run, args=(work,)).start()
```

## StaticFilesManager에서 마이그레이션 (Migration from StaticFilesManager) {: #migration-from-staticfilesmanager }

### 이전 패턴 (지원 중단) (Old Pattern (Deprecated)) {: #old-pattern-deprecated }

```python
from griptape_nodes.retained_mode.griptape_nodes import GriptapeNodes
import uuid


def old_save_video(video_bytes: bytes) -> VideoUrlArtifact:
    filename = f"{uuid.uuid4()}.mp4"
    url = GriptapeNodes.StaticFilesManager().save_static_file(video_bytes, filename)
    return VideoUrlArtifact(url)
```

### 새 패턴 (New Pattern) {: #new-pattern }

```python
from griptape_nodes.files.project_file import ProjectFileDestination


def new_save_video(video_bytes: bytes) -> VideoUrlArtifact:
    dest = ProjectFileDestination.from_situation(filename="video.mp4", situation="save_node_output")
    saved = dest.write_bytes(video_bytes)
    return VideoUrlArtifact(saved.location)
```

**마이그레이션의 이점:**

- 더 이상 UUID를 생성할 필요가 없습니다
- 모든 노드에서 일관된 파일 구성
- 프로젝트 템플릿을 통한 사용자 설정 가능 파일 경로
- 더 나은 파일 추적 및 관리
- 이름 충돌 자동 처리

## 일반적인 상황과 사용 시점 (Common Situations and When to Use Them) {: #common-situations-and-when-to-use-them }

- **`save_node_output`**: 노드가 생성하는 파일(이미지, 비디오, 오디오 등)을 위한 기본 상황
- **`copy_external_file`**: 외부 소스에서 파일을 가져오거나 복사할 때
- **`download_url`**: URL에서 파일을 다운로드할 때
- **`save_preview`**: 썸네일이나 미리보기 이미지를 생성할 때
- **`save_static_file`**: 실행 간에 변하지 않는 정적 에셋용

기본 상황, 그 매크로, 충돌 정책의 전체 표는 [상황 (Situations)](../../guides/projects/situations.md#default-situations)을 참조하세요.

사용자는 두 가지 방법으로 이 모든 것(경로, 매크로, 충돌 정책)을 재정의할 수 있으며, 노드는 어느 쪽이든 따르기 위해 코드를 변경할 필요가 없습니다.

- **프로젝트 전체**: `griptape-nodes-project.yml`에서 상황을 다시 정의하면 그 상황을 사용하는 모든 노드에 적용됩니다. [사용자 지정 가이드](../../guides/projects/customization.md)를 참조하세요.
- **노드별**: `ProjectFileParameter`의 톱니바퀴 버튼은 해당 노드에만 상황, 매크로, 충돌 정책을 재정의하는 `FileOutputSettings` 노드를 연결합니다.

## 모범 사례 (Best Practices) {: #best-practices }

1. 파일을 저장할 때는 **항상 프로젝트 시스템을 사용**하세요. 하드코딩된 경로는 절대 사용하지 마세요
1. **올바른 패턴 선택**: 사용자가 설정할 수 있는 출력에는 `ProjectFileParameter`를, 유틸리티 함수에는 `ProjectFileDestination`을 사용하세요
1. **의미에 맞는 상황 사용**: 작업을 가장 잘 설명하는 상황을 고르세요
1. **이름 지정은 매크로에 맡기기**: UUID나 타임스탬프를 직접 생성하지 마세요. 상황의 매크로와 충돌 정책이 처리하도록 하세요
1. **임시 파일을 올바르게 처리**: 중간 처리에는 Python의 `tempfile`을 사용하고, 최종 결과만 프로젝트 시스템으로 저장하세요
1. **임시 파일 정리**: 프로젝트 시스템으로 복사한 후에는 항상 임시 파일을 정리하세요

## 예제: 완전한 비디오 처리 노드 (Example: Complete Video Processing Node) {: #example-complete-video-processing-node }

```python
import tempfile
from pathlib import Path
from typing import Any

from griptape.artifacts.video_url_artifact import VideoUrlArtifact
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape_nodes.exe_types.node_types import ControlNode, AsyncResult
from griptape_nodes.exe_types.param_components.project_file_parameter import ProjectFileParameter
from griptape_nodes.files.file import File


class ProcessVideo(ControlNode):
    def __init__(self, **kwargs) -> None:
        super().__init__(**kwargs)

        self.add_parameter(
            Parameter(
                name="input_video",
                input_types=["VideoUrlArtifact"],
                type="VideoUrlArtifact",
                tooltip="Input video to process",
            )
        )

        self.add_parameter(
            Parameter(
                name="output_video",
                output_type="VideoUrlArtifact",
                tooltip="Processed video",
                allowed_modes={ParameterMode.OUTPUT},
            )
        )

        # Add project file parameter for output
        self._output_video_file = ProjectFileParameter(
            node=self,
            name="output_video_file",
            default_filename="processed_video.mp4",
            situation="save_node_output",
        )
        self._output_video_file.add_parameter()

    def process(self) -> AsyncResult:
        yield lambda: self._process()

    def _process(self) -> None:
        # Get input video
        input_artifact = self.get_parameter_value("input_video")
        input_bytes = File(input_artifact.value).read_bytes()

        # Process in temporary location
        with tempfile.NamedTemporaryFile(suffix=".mp4", delete=False) as temp_file:
            temp_path = Path(temp_file.name)

        try:
            # Write input to temp file
            temp_path.write_bytes(input_bytes)

            # ... perform processing on temp_path ...

            # Read processed result
            output_bytes = temp_path.read_bytes()

            # Save using project system
            dest = self._output_video_file.build_file()
            saved = dest.write_bytes(output_bytes)

            # Set output
            self.parameter_output_values["output_video"] = VideoUrlArtifact(saved.location)

        finally:
            # Clean up temporary file
            if temp_path.exists():
                temp_path.unlink()
```
