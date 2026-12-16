# 아티팩트 프로비넌스 (Artifact Provenance) {: #artifact-provenance }

!!! note "포함된 플랜 안내"

    아티팩트 프로비넌스(Artifact provenance)는 Professional 및 Enterprise 플랜에 포함되어 있으며 기본적으로 켜져 있습니다. 다른 플랜에서는 파일이 이전과 동일하게 저장되며 레코드가 기록되지 않습니다.

    Professional에서는 각 프로젝트가 기록할 항목을 직접 선택합니다. Enterprise에서는 조직 관리자가 전체 조직에 대해 설정하며, 일단 관리자가 설정하면 프로젝트에서 이를 변경할 수 없습니다. [기록할 항목 선택하기](#choosing-what-gets-recorded)를 참조하세요.

노드가 이미지, 비디오 또는 오디오 파일을 저장할 때 Griptape Nodes는 워크스페이스의 프로비넌스 폴더에 해당 파일에 대한 **프로비넌스 레코드 (provenance record)**를 기록합니다. 이는 어떤 노드가 어떤 설정으로, 어떤 다른 파일로부터, 어떤 워크플로우에서 해당 파일을 만들었는지 기록한 작은 YAML 파일입니다. 레코드는 절대 편집되거나 덮어쓰이지 않으므로 파일의 레코드는 해당 파일을 생성한 모든 저장 작업의 히스토리가 됩니다.

레코드는 "이 프레임을 만든 프롬프트와 시드는 무엇인가?", "이 편집은 어떤 원본 이미지에서 시작되었는가?", "이 샷을 렌더링한 워크플로우를 다시 가져오려면 어떻게 해야 하는가?"와 같은 질문에 답해줍니다.

## 레코드가 기록되는 대상 (What gets a record) {: #what-gets-a-record }

Griptape Nodes는 노드가 Griptape Nodes를 통해 저장하는 이미지, 비디오 및 오디오 파일을 기록합니다. 노드가 다른 방식으로 직접 작성하는 파일에는 레코드가 생성되지 않으며, 텍스트 파일이나 사용자가 저장하는 워크플로우 파일 같은 다른 종류의 파일도 기록되지 않습니다.

라이브러리 워커(worker)에서 실행되는 노드가 저장한 파일과 이미지 시퀀스 프레임은 아직 기록되지 않습니다.

각 저장 작업마다 고유한 레코드가 생성되므로 기존 파일 위에 덮어써서 저장하면 이전 레코드를 대체하는 대신 그 옆에 새 레코드가 추가됩니다.

## 레코드가 저장되는 위치 (Where records go) {: #where-records-go }

레코드는 워크스페이스 루트에 있는 `griptape-nodes-provenance` 폴더에 저장됩니다. 하나의 폴더가 워크스페이스 내의 모든 워크플로우와 프로젝트에 대한 레코드를 보관하므로 **Save As**를 사용하거나 워크플로우 간에 이동할 때도 파일의 히스토리가 한곳에 유지됩니다.

그 안에는 동일한 레코드를 두 가지 방식으로 찾을 수 있는 두 개의 폴더가 있습니다:

- **`by-path`**는 저장된 각 파일이 위치한 경로를 그대로 미러링합니다. `{workspace_dir}/outputs/images/hero_v001.png`에 대한 레코드는 `griptape-nodes-provenance/by-path/outputs/images/hero_v001.png/` 안에 저장 횟수당 하나의 `.yaml` 파일로 저장됩니다. 워크스페이스 외부에 저장된 파일은 `by-path/_outside_workspace/` 아래에 드라이브 또는 볼륨 이름이 이어지는 경로로 들어갑니다(예: Windows의 경우 `_outside_workspace/C/renders/...`, macOS의 경우 `_outside_workspace/Volumes/Shared/...`).
- **`by-hash`**는 저장된 파일의 콘텐츠 해시 아래에 각 레코드를 정리합니다. Griptape Nodes 외부에서 파일의 바이트를 변경하지 않고 이동하거나 이름을 바꾼 경우에도 여기서 레코드를 찾을 수 있습니다.

```
griptape-nodes-provenance/
├── by-path/
│   └── outputs/
│       └── images/
│           └── edited_image_v001.png/
│               └── 20261204T211852892729Z-c82241b9.yaml    ← 레코드 본체
└── by-hash/
    └── 34/
        └── 347faebaf4a414f369760669e98d3a78af9bc3c873c51df17f836fef2418ab72/
            └── 20261204T211852892729Z-c82241b9.yaml        ← 레코드를 가리키는 포인터
```

레코드의 파일 이름은 **레코드 ID (`record_id`)**입니다. 저장 시각(UTC, 마이크로초 단위) 뒤에 임의의 접미사가 붙는 형태입니다. 폴더의 레코드를 이름순으로 정렬하면 시간순으로 정렬되므로 마지막 파일이 가장 최근의 저장 기록입니다.

저장 위치는 프로젝트의 `griptape-nodes-provenance` [디렉터리](projects/directories.md)와 [`save_artifact_provenance`](projects/situations.md#save_artifact_provenance) 상황(situation)에서 결정됩니다. 프로젝트마다 저장소를 따로 두기 위해 `{project_dir}/griptape-nodes-provenance`처럼 다른 위치를 가리키도록 지정할 수도 있습니다.

## 파일에 대한 레코드 찾기 (Finding the record for a file) {: #finding-the-record-for-a-file }

**경로로 찾기 (By path).** `griptape-nodes-provenance/by-path/`를 연 다음, 워크스페이스 내 저장된 파일의 경로를 따라 파일 자체의 이름이 붙은 폴더까지 내려갑니다. 해당 폴더 안의 각 `.yaml` 파일은 파일의 저장 기록 하나를 나타내며, 이름순으로 마지막 파일이 가장 최근 기록입니다.

**콘텐츠로 찾기 (By content)** (이동되었거나, 이름이 바뀌었거나, 복사된 파일의 경우):

1. 파일의 BLAKE2b-256 해시를 계산합니다. Python 3 사용 시:

    ```bash
    python3 -c "import hashlib, sys; print(hashlib.blake2b(open(sys.argv[1], 'rb').read(), digest_size=32).hexdigest())" path/to/file.png
    ```

    Linux에서는 `b2sum -l 256 path/to/file.png` 명령이 동일한 해시를 출력합니다.

1. `griptape-nodes-provenance/by-hash/<해시의 첫 두 글자>/<전체 해시>/` 폴더를 엽니다.

1. 거기에 있는 각 `.yaml` 파일은 포인터입니다. 파일 내의 `record` 필드가 `griptape-nodes-provenance` 내부의 실제 레코드 경로를 나타냅니다:

    ```yaml
    "schema_version": "1.0.0"
    "record": "by-path/outputs/images/edited_image_v001.png/20261204T211852892729Z-c82241b9.yaml"
    "artifact_path": "{outputs}/images/edited_image_v001.png"
    ```

폴더가 존재하지 않는다면 이 프로비넌스 폴더에는 해당 파일의 현재 바이트와 일치하는 레코드가 없는 것입니다. 파일이 저장된 후 편집되었거나, 다른 곳에서 가져온 파일이거나, 레코드를 다른 프로비넌스 폴더에 보관하는 프로젝트 또는 워크스페이스에서 저장된 경우입니다.

## 레코드가 담고 있는 내용 (What a record holds) {: #what-a-record-holds }

다음 레코드는 기본값인 **Full workflow** 수준으로 저장된 이미지의 예시입니다. 이 워크플로우에서는 **Make Image** 노드가 사각형을 그리고 **Edit Image** 노드가 이를 블러 처리하며, 레코드는 블러 처리된 이미지에 대한 것입니다. 캡처한 머신의 경로는 `{workspace_dir}`로 축약되었고, 페이로드의 생략된 부분은 `...`로 표시되어 있습니다:

```yaml
# Griptape Nodes artifact provenance record (schema 1.0.0).
# One immutable record per save event; never edited or overwritten.
# The 'payload' block is the ONLY faithful representation of node/workflow state.
# Everything else is identity, lineage, and display-level context.
"schema_version": "1.0.0"
"record_id": "20261204T211852892729Z-c82241b9"
"saved_at": "2026-12-04T21:18:52.897205+00:00"
"capture_policy": "full_workflow_snapshot"
"relationship": "produced"
"engine_version": "v0.114.0"
"summary_line": "Edit Image [EditImage, Provenance Demo 0.1.0] in 'provenance_demo_workflow' — output_file='edited_image.png' → {outputs}/images/edited_image_v001.png"

# The saved file's identity: final on-disk truth for this save event.
"artifact":
  "path_at_save": "{workspace_dir}/outputs/images/edited_image_v001.png"
  "macro_path": "{outputs}/images/edited_image_v001.png"
  "file_name": "edited_image_v001.png"
  "content_hash": "blake2b-256:347faebaf4a414f369760669e98d3a78af9bc3c873c51df17f836fef2418ab72"
  "size_bytes": 2914

# Which node performed the save; identity_source says attested vs inferred.
"producing_node":
  "name": "Edit Image"
  "node_type": "EditImage"
  "library_name": "Provenance Demo"
  "library_version": "0.1.0"
  "identity_source": "explicit"

# LOSSY display-only projection of parameter values. Do not rehydrate from this;
# the payload block is the truth. exclude_from_metadata parameters are omitted
# here (and named in parameters_omitted) but present in the payload, when the
# payload holds the node.
"parameters_preview":
  "image":
    "$type": "griptape.artifacts.image_url_artifact:ImageUrlArtifact"
    "type": "ImageUrlArtifact"
    "id": "7aaad6ffbde4410fae20d03b53a74c3c"
    "reference":
    "meta": {}
    "name": "7aaad6ffbde4410fae20d03b53a74c3c"
    "value": "{outputs}/images/made_image_v001.png"
  "blur_radius": 3.0
  "output_file": "edited_image.png"

# Workflow context at save time; absent means the workflow was never saved.
"workflow":
  "name": "provenance_demo_workflow"
  "flow_name": "ControlFlow_1"
  "created": "2026-11-30T12:00:00+00:00"
  "modified": "2026-11-30T12:00:00+00:00"
  "engine_version_created_with": "0.114.0"
"situation":
  "name": "save_node_output"
  "macro": "{outputs}/{file_extension_directory?:/}{sub_dirs?:/}{file_name_base}_v{###}.{file_extension}"
  "policy":
    "on_collision": "create_new"
    "create_dirs": true
  "variables":
    "file_name_base": "edited_image"
    "file_extension": "png"
    "node_name": "Edit Image"

# Lineage: one entry per artifact this save was made from. record_id null =
# chain break (the source has no record). content_hash is the source AS CONSUMED.
"sources":
- "path_at_use": "{workspace_dir}/outputs/images/made_image_v001.png"
  "macro_path": "{outputs}/images/made_image_v001.png"
  "parameter_name": "image"
  "record_id": "20261204T211852415168Z-07f6a497"
  "content_hash": "blake2b-256:92db4156480e1518d59a126efd89c980ca9b698a1b5060eaf2e6c4f40e2ddedd"
  "matches_latest_record": true
  "summary": "Make Image [MakeImage, Provenance Demo 0.1.0] in 'provenance_demo_workflow' — output_file='made_image.png' → {outputs}/images/made_image_v001.png"

# Engine-deserializable truth; each field explains itself below.
"payload":
  "serialized_node":
    # ... the Edit Image node and its parameter values, about 120 lines
# The ENTIRE workflow as a runnable .py workflow file's text.
# Extract workflow_file_content to disk and any Griptape Nodes engine loads it.
  "serialized_workflow":
    "workflow_file_content": |
      # /// script
      # [tool.griptape-nodes]
      # name = "provenance_demo_workflow"
      # engine_version_created_with = "0.114.0"
      # node_libraries_referenced = [["Provenance Demo", "0.1.0"]]
      # ...
      # ///

      async def build_workflow() -> None:
          ...
          with GriptapeNodes.ContextManager().flow(GriptapeNodes.ContextManager().get_current_flow().flow_name):
              node1_name = (await GriptapeNodes.ahandle_request(CreateNodeRequest(node_type='MakeImage', specific_library_name='Provenance Demo', node_name='Make Image', ...))).node_name
              node2_name = (await GriptapeNodes.ahandle_request(CreateNodeRequest(node_type='EditImage', specific_library_name='Provenance Demo', node_name='Edit Image', ...))).node_name
              await GriptapeNodes.ahandle_request(CreateConnectionRequest(source_node_name=node1_name, source_parameter_name='image', target_node_name=node2_name, target_parameter_name='image', initial_setup=True))
              with GriptapeNodes.ContextManager().node(node2_name):
                  await GriptapeNodes.ahandle_request(SetParameterValueRequest(parameter_name='blur_radius', node_name=node2_name, value=decode_value(top_level_unique_values_dict['a416ea84421fa7e1351582da48235bac']), initial_setup=True, is_output=False))
              ...
    "workflow_file_hash": "blake2b-256:fa00655de56cf2eeab6a52ed276427682105d59c9a3fcbcd0af3578e80d7cfbb"
```

| 필드                    | 설명                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `record_id`, `saved_at` | 어떤 저장 작업인지, 그리고 언제 발생했는지(UTC)를 나타냅니다.                                                                                                                                                                                                                                                                                                                                                                                                |
| `capture_policy`        | 레코드가 담고 있는 정보의 양을 [캡처 수준](#capture-levels)의 프로젝트 파일 값으로 나타냅니다.                                                                                                                                                                                                                                                                                                                                                               |
| `summary_line`          | 노드, 라이브러리, 워크플로우, 저장된 파일의 이름을 한 줄로 요약합니다.                                                                                                                                                                                                                                                                                                                                                                                       |
| `artifact`              | 저장된 파일 정보입니다. 파일이 저장된 실제 위치, 프로젝트 경로(동일한 프로젝트를 가진 모든 머신에서 작동하는 `{outputs}/...` 등), 파일 이름, 크기, 콘텐츠 해시를 담고 있습니다. `extension_coerced_from`은 Griptape Nodes가 파일의 실제 내용에 맞춰 확장자를 변경했을 때 나타나며, 노드가 원래 요청했던 확장자를 보유합니다.                                                                                                                                |
| `producing_node`        | 파일을 저장한 노드, 그 타입, 출처 라이브러리 및 버전입니다. `identity_source`는 노드가 자신을 명시한 경우 `explicit`이고, 저장 요청에 노드가 명시되지 않아 실행 중이던 노드를 기록한 경우 `inferred_resolving_node`입니다(여러 노드가 동시에 실행될 때는 이 추정이 틀릴 수 있으며 라이브러리나 버전 정보가 없습니다). 노드를 식별할 수 없을 때는 생략되며, 이 경우 레코드에 미리보기, `sources`, 노드 사본이 포함되지 않습니다. |
| `parameters_preview`    | 프롬프트, 모델, 시드, 블러 반경 등 저장 시점의 노드 설정을 읽기 쉬운 형태로 보여줍니다. 열람 전용이며 정확한 값은 `payload`에 들어 있습니다.                                                                                                                                                                                                                                                                                                                 |
| `parameters_omitted`    | 노드의 라이브러리가 미리보기에서 제외한 설정들의 이름입니다. 제외된 항목이 없으면 생략됩니다.                                                                                                                                                                                                                                                                                                                                                                |
| `workflow`              | 노드가 실행된 워크플로우와 그 생성 및 수정 날짜입니다. 워크플로우가 저장된 적이 없거나 워크플로우 외부에서 파일이 저장된 경우에는 생략됩니다.                                                                                                                                                                                                                                                                                                                |
| `situation`             | 파일 저장 시 거친 저장 규칙과 거기에 채워진 변수 값들입니다.                                                                                                                                                                                                                                                                                                                                                                                                 |
| `sources`               | 이 파일을 만드는 데 사용된 원본 파일들입니다. 아래 설명을 참조하세요.                                                                                                                                                                                                                                                                                                                                                                                        |
| `payload`               | 워크플로우에 다시 붙여넣을 수 있는 노드의 사본이며, **Full workflow** 수준에서는 전체 워크플로우의 사본도 함께 포함됩니다.                                                                                                                                                                                                                                                                                                                                   |

### 원본 및 계보 (Sources and lineage) {: #sources-and-lineage }

`sources`에는 노드가 편집한 이미지나 연장한 비디오 클립처럼 이 파일을 만들기 위해 읽어들인 각 파일에 대한 항목이 하나씩 들어갑니다. 각 항목은 파일이 들어온 파라미터 이름, 경로, 그리고 노드가 읽은 시점의 콘텐츠 해시를 제공합니다.

원본 파일 자체에도 레코드가 있는 경우 `record_id`가 해당 레코드 이름을 가리키고 `summary`가 그 요약 줄을 복사합니다. 따라서 원본의 레코드(해당 `macro_path` 또는 `path_at_use` 폴더 내)를 여는 과정을 반복하여 파일을 만든 모든 단계를 역추적할 수 있습니다. 원본 파일이 최신 레코드 이후에 변경되어 레코드가 이전 버전을 설명하고 있는 경우 `matches_latest_record`는 `false`가 됩니다.

`record_id`가 `null`인 경우는 체인이 끊어진 것입니다. 외부에서 가져온 파일이거나 프로비넌스가 켜지기 전에 저장된 파일처럼 원본에 레코드가 없는 경우이며, 이때도 경로와 해시는 여전히 기록됩니다.

### 페이로드 (The payload) {: #the-payload }

`payload` 블록은 파일을 만든 정확한 상태를 담고 있습니다:

- `serialized_node`: Griptape Nodes가 노드를 복사하고 붙여넣을 때 사용하는 것과 동일한 형식으로 된, 모든 파라미터 값을 포함한 생성 노드입니다. 노드를 직렬화할 수 없는 경우에만 제외되며, 이때 엔진 로그에 해당 노드 이름을 포함한 오류가 기록됩니다.
- `serialized_workflow`: 워크플로우 `.py` 파일의 텍스트(`workflow_file_content`)와 해시로 구성된 전체 워크플로우입니다. **Full workflow** 수준에서만 존재합니다.

**Full workflow** 수준에서 레코드의 크기는 최소한 그 안에 담긴 워크플로우 파일만큼 큽니다.

## 캡처 수준 (Capture levels) {: #capture-levels }

각 레코드는 담을 정보의 양을 결정하는 세 가지 수준 중 하나로 저장됩니다:

| 수준                    | 프로젝트 파일 값         | 레코드가 담는 내용                                                                                                                     |
| ----------------------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Full workflow**       | `full_workflow_snapshot` | **Producing node only**의 모든 내용과 전체 워크플로우의 사본.                                                                          |
| **Producing node only** | `producing_node_only`    | 저장된 파일, 파일을 만든 노드와 그 설정, 원본 파일들, 그리고 워크플로우에 다시 붙여넣을 수 있는 노드의 사본.                           |
| **Off**                 | `no_provenance_recorded` | 레코드가 기록되지 않습니다.                                                                                                            |

기본적으로 이미지, 비디오 및 오디오는 **Full workflow**로 기록됩니다.

수준을 선택하는 방법은 사용 중인 플랜에 따라 다릅니다. [기록할 항목 선택하기](#choosing-what-gets-recorded)를 참조하세요.

## 기록할 항목 선택하기 (Choosing what gets recorded) {: #choosing-what-gets-recorded }

Professional과 Enterprise는 서로 다른 위치에서 프로비넌스를 설정합니다:

|            | Professional                              | Enterprise                                                                   |
| ---------- | ----------------------------------------- | ---------------------------------------------------------------------------- |
| 설정 주체  | 프로젝트를 편집하는 누구나                | 조직 관리자                                                                  |
| 설정 위치  | **Manage Projects**의 **Provenance** 카드 | Permission Editor의 **Provenance** 행                                        |
| 적용 범위  | 편집 중인 프로젝트                        | 템플릿이 적용되는 모든 라이선스 키, 또는 범위가 지정된 프로젝트들            |
| 가능한 작업| 각 파일 종류를 원하는 수준으로 설정       | 각 파일 종류를 원하는 수준으로 설정하며, 프로젝트에서 이를 변경할 수 없음    |

### Professional: 프로젝트별 설정 (Professional: per project) {: #professional-per-project }

**Manage Projects**의 **Provenance** 카드는 편집 중인 프로젝트의 이미지, 비디오 및 오디오에 대한 캡처 수준을 설정합니다. 자세한 내용은 프로젝트 GUI 가이드의 [프로비넌스](projects/gui_guide.md#provenance)를 참조하세요.

![Manage Projects의 Provenance 카드 - Images는 Producing node only, Video는 Full workflow, Audio는 Off로 설정됨](../assets/img/projects/projects-gui-provenance.png)

이 카드는 프로젝트 파일의 `provenance` 블록에 저장되며, [캡처 수준](#capture-levels)의 프로젝트 파일 값을 사용하여 직접 편집할 수도 있습니다:

```yaml
provenance:
  per_artifact_type:
    image: full_workflow_snapshot
    video: producing_node_only
```

여기서는 이미지가 **Full workflow**로, 비디오가 **Producing node only**로 기록되며, 테이블에서 생략된 오디오는 아무것도 기록하지 않습니다. `provenance` 블록이 없는 프로젝트는 [기본값](#capture-levels)을 사용합니다. 자세한 내용은 커스터마이징 가이드의 [프로비넌스 설정](projects/customization.md#provenance-settings)을 참조하세요.

### Enterprise: 조직 전체 설정 (Enterprise: for the whole organization) {: #enterprise-for-the-whole-organization }

관리자는 [Permission Editor](../enterprise/admin_dashboard.md#provenance)의 **Provenance** 행에서, 또는 [Raw Cedar](../enterprise/cedar_policies.md#limit-provenance-records) 템플릿의 `RecordArtifactProvenance` 체크포인트에 대한 `forbid` 규칙을 사용하여 각 파일 종류를 **Full workflow**, **Producing node only** 또는 **Off**로 설정합니다.

![Permission Editor의 Provenance 카테고리 - 이미지 프로비넌스는 Producing node only, 비디오 및 오디오는 Full workflow로 설정됨](../assets/img/enterprise/admin_dashboard-permission_editor-provenance.png)

Enterprise에서는 **Provenance** 카드가 표시되지 않으므로 아티스트가 **Manage Projects**에서 프로비넌스를 변경할 수 없습니다. 관리자가 어느 **Provenance** 행이든 **Full workflow**보다 낮게 설정하거나 Raw Cedar 템플릿에 `RecordArtifactProvenance`를 지정하면 프로젝트 파일의 `provenance` 블록도 무시됩니다. 모든 파일 종류가 **Full workflow**에서 시작하여 관리자의 선택에 따라 낮아집니다. 그전까지는 Professional에서와 마찬가지로 각 프로젝트의 `provenance` 블록이 적용됩니다.

[0.x 템플릿을 사용하는 프로젝트](#projects-on-a-0x-template)처럼 레코드를 저장할 위치가 없는 프로젝트는 레코드가 필요한 파일을 저장할 수 없게 되며, 노드가 실패하고 그 이유를 표시합니다.

프로비넌스 사용 가능 여부는 플랜에 따라 결정되므로, 프로비넌스가 포함되지 않은 플랜에서는 어떤 템플릿으로도 이를 켤 수 없습니다.

## 레코드를 기록할 수 없는 경우 (When a record can't be written) {: #when-a-record-cant-be-written }

Griptape Nodes가 파일의 레코드를 기록할 수 없으면 파일 자체도 저장하지 않습니다. 노드는 실패하고, 프로비넌스 폴더가 있는 드라이브가 가득 찼거나 읽기 전용인 경우 등 레코드를 기록할 수 없었던 이유를 오류로 표시합니다. 덮어쓰려던 기존 파일은 이전 내용을 그대로 유지합니다.

문제를 해결한 후 노드를 다시 실행하세요.

## 0.x 템플릿을 사용하는 프로젝트 (Projects on a 0.x template) {: #projects-on-a-0x-template }

`project_template_schema_version`이 `0.`으로 시작하는 프로젝트에는 레코드가 생성되지 않습니다. 0.x 기본값에는 프로비넌스 폴더와 레코드용 저장 규칙이 없으므로 파일은 레코드 없이 정상적으로 저장됩니다. Enterprise에서는 관리자가 프로비넌스를 설정하면 레코드가 필요한 저장 작업이 실패하게 됩니다([Enterprise: 조직 전체 설정](#enterprise-for-the-whole-organization) 참조). 레코드를 기록하려면 **Manage Projects**에서 "Upgrade schema" 작업을 사용하여 프로젝트를 현재 기본값인 템플릿 스키마 1.x로 업그레이드하세요. 자세한 내용은 [메이저 버전 간 업그레이드](projects/projects.md#upgrading-across-a-major)를 참조하세요. 업그레이드하면 `outputs`, `inputs` 및 기타 프로젝트 디렉터리도 실행 중인 워크플로우의 폴더 안으로 이동합니다([디렉터리](projects/directories.md) 참조).
