# 커스터마이징 가이드 (Customization Guide) {: #customization-guide }

모든 커스터마이징은 워크스페이스 디렉터리의 `griptape-nodes-project.yml`에서 수행됩니다. 변경하려는 항목만 포함하면 되며, 나머지는 모두 시스템 기본값에서 상속됩니다.

## outputs 디렉터리 경로 변경

모든 노드 출력을 `renders`라는 폴더로 이동합니다:

```yaml
project_template_schema_version: "0.1.0"
name: "My Project"

directories:
  outputs:
    path_macro: "renders"
```

이제 `{outputs}`를 사용하는 모든 시츄에이션은 `outputs` 대신 `renders` 폴더에 저장됩니다.

## inputs 디렉터리 경로 변경

```yaml
project_template_schema_version: "0.1.0"
name: "My Project"

directories:
  inputs:
    path_macro: "source_files"
```

## 커스텀 디렉터리 추가

클라이언트 납품용 디렉터리를 추가합니다:

```yaml
project_template_schema_version: "0.1.0"
name: "My Project"

directories:
  deliverables:
    path_macro: "client/final"
```

이제 모든 매크로에서 `{deliverables}`를 변수로 사용할 수 있습니다.

## 커스텀 시츄에이션 추가

덮어쓰기(overwrite) 정책으로 최종 렌더링을 deliverables 디렉터리에 저장하는 시츄에이션을 추가합니다:

```yaml
project_template_schema_version: "0.1.0"
name: "My Project"

directories:
  deliverables:
    path_macro: "client/final"

situations:
  save_deliverable:
    macro: "{deliverables}/{workflow_name?:_}{file_name_base}.{file_extension}"
    policy:
      on_collision: overwrite
      create_dirs: true
    description: "Final deliverable for client"
```

## 기존 시츄에이션 수정

파일 이름에 항상 워크플로우 이름을 포함하도록 `save_node_output`을 변경합니다:

```yaml
project_template_schema_version: "0.1.0"
name: "My Project"

situations:
  save_node_output:
    macro: "{outputs}/{workflow_name:_}{file_name_base}{_index?:03}.{file_extension}"
```

`macro` 필드만 교체됩니다. 정책(policy), 폴백(fallback) 및 설명(description)은 기본값에서 상속됩니다.

## 환경 변수 추가

매크로에서 사용할 커스텀 값을 정의합니다:

```yaml
project_template_schema_version: "0.1.0"
name: "My Project"

environment:
  CLIENT_CODE: "ACME"
  SEASON: "S03"
```

디렉터리 경로 또는 시츄에이션 매크로에서 참조합니다:

```yaml
directories:
  outputs:
    path_macro: "{CLIENT_CODE}/{SEASON}/renders"
```

## 확장자별 파일 라우팅

각 파일 유형마다 별도의 시츄에이션을 작성하지 않고도 서로 다른 유형의 파일을 서로 다른 하위 폴더로 보내려면 `file_extension_directories`를 사용하세요. 전체 참조는 [파일 확장자 디렉터리](file_extension_directories.md)를 확인하세요.

```yaml
project_template_schema_version: "0.3.0"
name: "My Project"

file_extension_directories:
  png: "images"
  jpg: "images"
  mp4: "videos"
  wav: "audio"

situations:
  save_node_output:
    macro: "{outputs}/{file_extension_directory?:/}{node_name?:_}{file_name_base}{_index?:03}.{file_extension}"
```

확장자는 매크로로도 해석될 수 있습니다. 다른 모든 것은 `outputs` 아래에 유지하면서 비디오만 공유 드라이브로 라우팅하려면 라우팅 값이 루트를 지시하도록 하는 시츄에이션 매크로를 사용하세요:

```yaml
project_template_schema_version: "0.3.0"
name: "My Project"

file_extension_directories:
  png: "{outputs}/images"
  mp4: "{workspace_dir}/shared/videos"

situations:
  save_node_output:
    macro: "{file_extension_directory?:/}{node_name?:_}{file_name_base}{_index?:03}.{file_extension}"
```

## 프로비넌스 설정 (Provenance settings) {: #provenance-settings }

프로비넌스 레코드는 저장된 파일의 출처(파일을 만든 노드와 설정, 원본 파일들, 워크플로우)를 기록합니다. Griptape Nodes는 아티팩트 프로비넌스가 포함된 라이선스가 있고, 레코드가 저장될 위치를 지정하는 `save_artifact_provenance` 시츄에이션이 프로젝트 템플릿에 정의된 경우에만 이를 기록합니다. 템플릿 스키마 1.x 기본값은 레코드가 기록될 `griptape-nodes-provenance` 디렉터리와 함께 이를 정의하며, 이 시츄에이션이 없는 프로젝트는 이 설정에 무엇이 지정되어 있든 아무것도 기록하지 않습니다. 라이브러리 워커에서 실행되는 노드가 저장한 파일과 이미지 시퀀스 프레임은 아직 기록되지 않습니다. Enterprise에서는 조직 관리자가 프로비넌스를 설정하면 이 설정들은 무시되며, 해당 시츄에이션이 없는 프로젝트는 레코드가 필요한 파일을 저장할 수 없습니다. [아티팩트 프로비넌스](../provenance.md#choosing-what-gets-recorded)를 참조하세요.

`provenance` 블록은 각 파일 종류에 대해 기록할 내용을 설정합니다:

```yaml
provenance:
  per_artifact_type:
    image: full_workflow_snapshot
    video: producing_node_only
```

- `per_artifact_type`은 파일 종류(`image`, `video`, `audio`)를 해당 레코드가 담을 내용에 매핑합니다:

    - `producing_node_only`: 노드의 이름, 타입 및 설정, 원본 파일들, 그리고 정확히 재구성할 수 있도록 직렬화된 노드 자체
    - `full_workflow_snapshot`: 위 내용에 더해 실행 가능한 워크플로우 파일 형태의 전체 워크플로우

    `no_provenance_recorded`는 레코드를 기록하지 않으며, 생략된 파일 종류도 아무것도 기록하지 않습니다. `provenance` 블록이 없으면 이미지, 비디오 및 오디오는 전체 워크플로우 스냅샷(`full_workflow_snapshot`)을 기록합니다. 프로비넌스를 기록하는 애플리케이션은 라이선스에서 수준을 제한하는 경우 등 프로젝트가 요청한 것보다 낮은 수준으로 저장을 제한할 수 있습니다.

레코드가 생성되는 파일은 레코드 없이 저장되지 않습니다. 레코드를 기록할 수 없는 경우 저장은 실패하고 파일 이름과 원인을 알리는 오류를 로그에 남깁니다. 새 파일은 생성되지 않으며 덮어쓰려던 파일은 이전 내용을 그대로 유지합니다.

이 블록은 전체 단위로 대체됩니다. `per_artifact_type`을 설정하면 테이블 전체가 대체되며, `provenance: null`로 설정하면 베이스 프로젝트에서 상속된 블록이 제거됩니다. 레코드는 [`griptape-nodes-provenance`](directories.md) 디렉터리 아래의 [`save_artifact_provenance`](situations.md#save_artifact_provenance) 시츄에이션이 지정하는 위치에 저장됩니다.

## OS 환경 변수 참조 {: #referencing-os-environment-variables }

운영 체제 환경 변수에서 값을 가져옵니다:

```yaml
project_template_schema_version: "0.1.0"
name: "My Project"

environment:
  SHARED_DRIVE: "$STUDIO_SHARED_STORAGE"

directories:
  outputs:
    path_macro: "{SHARED_DRIVE}/renders"
```

OS 환경 변수 `STUDIO_SHARED_STORAGE`가 `/mnt/studio`로 설정되어 있으면 `{outputs}`는 `/mnt/studio/renders`로 해석됩니다.

## 종합 예시

시각 효과(VFX) 프로젝트를 위한 완전한 맞춤형 프로젝트 파일 예시:

```yaml
project_template_schema_version: "0.1.0"
name: "VFX Pipeline"
description: "Customized layout for VFX production"

environment:
  SHOW_CODE: "AURORA"

directories:
  inputs:
    path_macro: "source"
  outputs:
    path_macro: "renders"
  plates:
    path_macro: "source/plates"
  deliverables:
    path_macro: "deliverables/{SHOW_CODE}"

situations:
  save_node_output:
    macro: "{outputs}/{workflow_name?:_}{file_name_base}{_index?:03}.{file_extension}"

  save_deliverable:
    macro: "{deliverables}/{workflow_name?:_}{file_name_base}.{file_extension}"
    policy:
      on_collision: overwrite
      create_dirs: true
    fallback: save_file
    description: "Final deliverable"
```
