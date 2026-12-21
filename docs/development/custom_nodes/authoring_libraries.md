# 라이브러리 작성 (Authoring Libraries) {: #authoring-libraries }

노드는 라이브러리로 배포됩니다. 이 페이지에서는 라이브러리 매니페스트(`griptape_nodes_library.json`), 선언(declarations), 의존성 관리, 문서화 규칙, 그리고 표준 라이브러리에 노드를 기여하는 절차를 다룹니다.

## 노드 라이브러리 만들기 (Creating Node Libraries) {: #creating-node-libraries }

노드를 라이브러리로 묶어 공유하세요. `griptape_nodes_library.json`을 만듭니다.

```json
{
  "name": "Library Name",
  "library_schema_version": "0.11.0",
  "settings": [
    {
      "description": "API keys required by nodes in this library",
      "category": "app_events.on_app_initialization_complete",
      "contents": {
        "secrets_to_register": ["MY_SERVICE_API_KEY", "MY_OTHER_API_KEY"]
      }
    }
  ],
  "metadata": {
    "author": "Author Name",
    "description": "Library description",
    "library_version": "1.0.0",
    "engine_version": "0.55.0",
    "tags": ["AI", "Image Processing"],
    "dependencies": {
      "pip_dependencies": ["pillow", "requests"],
      "pip_install_flags": ["--upgrade"]
    },
    "declarations": [
      { "type": "lifecycle_stage", "stage": "STABLE" },
      {
        "type": "model_catalog",
        "providers": {
          "anthropic": {
            "display_name": "Anthropic",
            "terms_url": "https://www.anthropic.com/legal/commercial-terms",
            "models": {
              "claude_opus_byok": {
                "display_name": "Claude Opus 4 (BYOK)",
                "family": "Claude 4",
                "provider_model_id": "claude-opus-4",
                "key_support": "REQUIRES_CUSTOMER_KEY"
              }
            }
          }
        }
      }
    ]
  },
  "widgets": [
    {
      "name": "MyWidget",
      "path": "widgets/MyWidget.js",
      "description": "Custom UI component for the node"
    }
  ],
  "categories": [
    {
      "image": {
        "title": "Image Processing",
        "description": "Image manipulation nodes",
        "color": "border-purple-500",
        "icon": "Image"
      }
    }
  ],
  "nodes": [
    {
      "class_name": "MyImageNode",
      "file_path": "image/my_image_node.py",
      "metadata": {
        "category": "image",
        "description": "Process images with AI",
        "display_name": "AI Image Processor",
        "icon": "image",
        "group": "processing",
        "declarations": [
          { "type": "model_usage", "model_ids": ["claude_opus_byok"] }
        ]
      }
    }
  ],
  "workflow_nodes": [
    {
      "node_type": "UpscaleAndTag",
      "workflow_path": "workflows/upscale_and_tag.py",
      "metadata": {
        "category": "image",
        "description": "Upscales an image and tags it",
        "display_name": "Upscale and Tag"
      }
    }
  ],
  "workflows": ["workflows/example_workflow.py"],
  "is_default_library": false
}
```

### 라이브러리 구조 (Library Structure) {: #library-structure }

- **settings**: 라이브러리 노드가 사용하는 시크릿/API 키를 등록합니다.
    - 필요한 시크릿을 선언하려면 `secrets_to_register` 배열을 사용하세요.
    - 카테고리는 `app_events.on_app_initialization_complete`여야 합니다.
    - 시크릿은 `GriptapeNodes.handle_request(GetSecretValueRequest(key=...))`로 읽습니다.
- **metadata.dependencies**: 라이브러리를 로드할 때 설치되는 PIP 패키지입니다.
- **metadata.declarations** / 노드별 **metadata.declarations**: 타입이 지정된 식별 속성(수명 주기 단계, 임의 Python 실행), 라이브러리 수준의 모델 카탈로그, 그리고 그 카탈로그를 가리키는 노드별 참조입니다. 아래의 [라이브러리 및 노드 선언](#library-and-node-declarations)을 참조하세요.
- **beta_features**: 사용자가 편집기의 Beta Features 페이지에서 켤 수 있는 실험적 기능입니다. 아래의 [베타 기능](#beta-features)을 참조하세요.
- **widgets**: 커스텀 JS 위젯 컴포넌트를 등록합니다([커스텀 위젯](custom_widgets.md) 참조).
- **categories**: UI에서 색상과 아이콘으로 노드를 그룹화합니다.
- **nodes**: 노드 클래스, 파일 경로, 메타데이터를 나열합니다.
- **advanced_library_path**: `AdvancedNodeLibrary` 서브클래스를 선언하는 선택적 Python 파일입니다. 로드와 언로드 시 코드를 실행하거나, 요청 타입을 소유하거나, 매니페스트에 나열되지 않은 노드 타입을 등록해야 하는 라이브러리에 사용합니다([고급 라이브러리](advanced_libraries.md) 참조).
- **workflow_nodes**: Python 클래스 대신 저장된 워크플로우 파일에서 생성되는 노드입니다. 아래의 [워크플로우 파일에서 만든 노드](#nodes-from-workflow-files)를 참조하세요.
- **workflows**: 템플릿 워크플로우 파일입니다.

**중요:** `secrets_to_register` 배열은 라이브러리에 필요한 시크릿을 시스템에 알려 줍니다. 사용자는 UI 또는 환경 변수를 통해 이 시크릿을 구성하라는 안내를 받습니다.

디렉터리 구조는 평평하게(flat) 유지하세요. 엔진이 라이브러리를 자동으로 등록하고 로드합니다.

### 워크플로우 파일에서 만든 노드 (Nodes From Workflow Files) {: #nodes-from-workflow-files }

노드가 반드시 Python 클래스일 필요는 없습니다. `workflow_nodes` 항목이 저장된 워크플로우를 가리키게 하면
엔진이 노드 타입을 대신 생성합니다.

```jsonc
"workflow_nodes": [
  {
    "node_type": "UpscaleAndTag",
    "workflow_path": "workflows/upscale_and_tag.py",
    "metadata": {
      "category": "image",
      "description": "Upscales an image and tags it",
      "display_name": "Upscale and Tag"
    }
  }
]
```

| 필드            | 의미                                                                                           |
| --------------- | ---------------------------------------------------------------------------------------------- |
| `node_type`     | 노드가 등록되는 이름입니다. 저장된 워크플로우에 이 이름이 나타납니다.                          |
| `workflow_path` | 저장된 워크플로우 `.py`의 경로이며, `griptape_nodes_library.json`을 기준으로 한 상대 경로입니다. |
| `metadata`      | `nodes` 배열이 사용하는 것과 동일한 노드 메타데이터 블록입니다: 카테고리, 설명, 표시 이름 등.   |

**워크플로우에는 Start Flow 노드와 End Flow 노드가 필요합니다.** 이 노드들이 노드의 파라미터를 정의합니다.

- **Start Flow** 노드의 컨트롤이 아닌 모든 파라미터는 노드의 **입력**이 됩니다.
- **End Flow** 노드의 컨트롤이 아닌 모든 파라미터는 노드의 **출력**이 됩니다.
- 노드는 자체 Flow In과 Flow Out을 제공하므로, 워크플로우의 컨트롤 파라미터는 노출되지
    않습니다.
- End Flow 노드에 내장된 **Status** 파라미터(`was_successful`, `result_details`)도 노출되지
    않습니다. 이 파라미터는 사용자가 노출한 어떤 것이 아니라 End Flow 노드 자체의 실행 결과를 보고합니다.
    이 이름 중 하나를 가진 사용자 자신의 파라미터는 `Status`라는 파라미터 그룹에도 넣은 경우에만
    제외됩니다.

Start Flow 또는 End Flow 노드 하나에서만 사용되는 파라미터 이름은 이름 그대로 유지됩니다. 두 Start
Flow 노드가 모두 `prompt`를 노출하면, 어느 쪽도 사라지지 않도록 두 파라미터 모두 노드 이름으로 한정됩니다
(`Start_Flow.prompt`, `Start_Flow_2.prompt`). 파라미터 이름에는 공백을 쓸 수 없으므로 노드 이름의 공백은
밑줄로 바뀝니다. Start Flow 노드와 End Flow 노드 양쪽에 나타나는 이름은 입력이자 출력인 하나의
파라미터가 됩니다.

노드가 실행되면 엔진은 워크플로우를 노드 자체 플로우의 하위 서브플로우로 로드하고, 노드의 입력 값을
Start Flow 노드에 복사한 뒤 실행하고, End Flow 값을 노드의 출력으로 다시 복사합니다. 서브플로우는 같은
세션의 이후 실행에서 재사용되며 저장된 워크플로우에는 기록되지 않으므로, 사용자의 파일에는 노드 뒤의
워크플로우 사본이 아니라 노드만 담깁니다.

워크플로우는 직접 또는 다른 워크플로우를 통해 자기 자신을 다시 가리키는 Workflow 노드를 포함할 수 있습니다. 해당 노드가 실제로 실행될 때만 재귀 호출이 일어나므로 재귀를 멈추는 분기(branch) 뒤에 배치하세요. 하나의 엔진 프로세스 내에서 단계를 계산하여 `max_workflow_recursion_depth` 단계를 초과하면 실행이 실패하며, "Isolated Execution"으로 설정된 그룹이나 루프는 카운트를 다시 시작합니다. 자세한 내용은 [워크플로우 노드 재귀 깊이](../../guides/configuration.md#workflow-node-recursion-depth-max_workflow_recursion_depth)를 참조하세요.

**배포하기 전에 편집기에서 워크플로우를 저장하세요.** 파라미터 형태는 워크플로우 파일 맨 위의 메타데이터
헤더에서 읽으며, 이 헤더는 편집기가 저장할 때 작성합니다. 저장된 형태가 없는 워크플로우(Start Flow와 End
Flow 노드가 없거나, 헤더가 없는 직접 작성한 파일)는 라이브러리 문제로 보고되며 해당 노드는 등록되지 않습니다.

이 워크플로우는 그 자체로도 워크플로우로 등록되므로, 라이브러리가 로드되는 즉시 `workflows` 목록에 있는
워크플로우와 함께 편집기의 워크플로우 선택기에서 사용자의 라이브러리 아래에 표시됩니다. 템플릿으로 만들려면
메타데이터 헤더에 `is_template = true`를 설정하세요. 노드를 뒷받침하기 위해서만 존재하는 워크플로우를
선택기에서 숨기려면 대신 `is_internal = true`를 설정하세요.

### 라이브러리 및 노드 선언 (Library and Node Declarations) {: #library-and-node-declarations }

선언(declarations)은 라이브러리 또는 개별 노드에 타입이 지정된 메타데이터를 붙입니다. `declarations` 배열의 각 항목은 선언 클래스를 선택하는 `type` 판별자(discriminator)를 가진 객체입니다. 현재 어휘는 수명 주기 단계 속성, 노드별 참조가 있는 라이브러리 수준 모델 카탈로그, 임의 Python 실행 속성을 다룹니다. 이후 엔진 릴리스에서는 같은 필드 아래에 더 많은 선언 타입이 추가됩니다.

`metadata.declarations`(라이브러리 수준)와 노드별 `metadata.declarations`는 모두 리스트를 받습니다. 리스트의 순서는 중요하지 않습니다. 이 필드의 기본값은 `[]`이므로, 이전 스키마 버전(`0.6.0`, `0.4.0`, `0.1.0`)의 라이브러리도 변경 없이 로드됩니다.

#### `lifecycle_stage` {: #lifecycle_stage }

라이브러리 또는 특정 노드의 수명 주기 단계입니다. 값은 다음과 같습니다.

| 값           | 의미                                                                |
| ------------ | ------------------------------------------------------------------- |
| `STABLE`     | 성숙한 단계이며 프로덕션 사용을 목적으로 합니다.                    |
| `BETA`       | 기능은 완성되었으나 아직 안정화 중입니다.                           |
| `ALPHA`      | 초기 구현 단계이며 호환성이 깨지는 변경이 있을 수 있습니다.         |
| `LABS`       | 탐색 단계이며 제거될 수 있습니다.                                   |
| `DEPRECATED` | 제거 예정이며, 기존 사용처는 대체 항목으로 이전해야 합니다.         |

의미:

- **라이브러리 수준에서 선언이 없는 것은 의도적으로 `STABLE`과 구별됩니다.** `lifecycle_stage` 선언이 없는 라이브러리는 "명시되지 않음" 상태이며, 소비하는 쪽은 `STABLE`로 조용히 가정하지 말고 이를 명시적으로 표시해야 합니다(`<No lifecycle stage provided by library author>`).
- **노드 수준에서 선언이 없으면 "라이브러리의 단계를 상속"한다는 뜻입니다.** 노드 수준의 `lifecycle_stage`는 라이브러리의 값을 덮어씁니다.

##### 노드 지원 중단하기 (Deprecating a node) {: #deprecating-a-node }

노드를 폐기하려면 저장된 워크플로우가 계속 열릴 수 있도록 매니페스트에 노드를 유지한 채 해당 노드의 `metadata`에 `deprecation` 항목을 추가하세요:

```json
{
  "class_name": "SeedanceVideoGeneration",
  "file_path": "video/seedance_video_generation.py",
  "metadata": {
    "category": "video",
    "description": "Generates a video with the Seedance 1.x models.",
    "display_name": "Seedance Video Generation",
    "deprecation": {
      "deprecation_message": "Use Seedance 2.0 Video Generation instead.",
      "removal_version": "2.0.0"
    }
  }
}
```

두 필드 모두 선택 사항입니다. 메시지에는 대체할 노드의 이름을 지정하세요. 에디터는 노드의 Deprecated 배지와 문서 페이지에 이 메시지를 표시합니다.

노드 수준의 `lifecycle_stage`를 `DEPRECATED`로 설정해도 메시지 없이 노드가 지원 중단으로 표시됩니다. 아티스트에게 대신 사용할 노드를 안내할 수 있으므로 `deprecation`을 사용하는 것이 좋습니다.

엔진은 지원 중단된 노드를 라이브러리의 문제(problems) 목록이 아니라 `LoadLibraryMetadataFromFileResultSuccess`의 `deprecated_nodes` 목록으로 전달합니다. 따라서 지원 중단된 노드 외에 다른 문제가 없는 라이브러리는 정상(healthy) 상태로 로드되며, 클라이언트는 지원 중단된 노드를 오류가 아닌 안내로 표시할 수 있습니다. 지원 중단된 라이브러리의 단계만 상속받은 노드는 라이브러리 자체의 단계가 이미 이를 나타내므로 이 목록에 포함되지 않습니다.

#### `model_catalog` {: #model_catalog }

라이브러리의 노드가 사용할 수 있는 서드파티 모델에 대한 라이브러리 수준 선언이며, `provider → model` 레지스트리로 구성됩니다. 두 수준의 식별자는 모두 딕셔너리 키입니다(키 자체가 노드 참조와 관리자 정책에서 쓰이는 안정적인 핸들입니다). 각 항목은 UI용 `display_name`과 선택적인 `terms_url`, `notes`를 가집니다. 각 `Model`은 추가로 `key_support`(필수), 선택적인 `family` 그룹 태그, 선택적인 업스트림 `provider_model_id`를 선언합니다.

`key_support` 값은 어떤 종류의 API 키가 호출을 승인하는지 관리자에게 알려 줍니다.

| 값                                      | 의미                                                                                |
| --------------------------------------- | ----------------------------------------------------------------------------------- |
| `REQUIRES_CUSTOMER_KEY`                 | 고객이 제공한 API 키만 사용합니다.                                                  |
| `SUPPORTS_CUSTOMER_KEY_OR_GRIPTAPE_KEY` | 고객 키와 Griptape가 제공하는 키 모두 사용할 수 있습니다.                           |
| `REQUIRES_GRIPTAPE_KEY`                 | Griptape가 제공하는 키만 사용합니다.                                                |
| `NO_KEY_REQUIRED`                       | 모델이 로컬에서 실행되거나 API 키가 필요하지 않습니다(예: Ollama에서 호스팅하는 모델). |

`notes`(provider와 model 양쪽에서 사용 가능)는 항목과 함께 표시되는 자유 형식의 작성자 안내입니다. "BYOK에는 공급자별 프롬프트 드라이버 주입이 필요합니다"처럼 다른 필드에 맞지 않는 주의 사항에 사용하세요.

```jsonc
{
  "type": "model_catalog",
  "providers": {
    "anthropic": {
      "display_name": "Anthropic",
      "terms_url": "https://www.anthropic.com/legal/commercial-terms",
      "models": {
        "claude_opus_byok": {
          "display_name": "Claude Opus 4 (BYOK)",
          "family": "Claude 4",
          "provider_model_id": "claude-opus-4",
          "key_support": "REQUIRES_CUSTOMER_KEY"
        },
        "claude_opus_griptape": {
          "display_name": "Claude Opus 4 (Griptape Key)",
          "family": "Claude 4",
          "provider_model_id": "claude-opus-4",
          "key_support": "REQUIRES_GRIPTAPE_KEY"
        }
      }
    },
    "kling": {
      "display_name": "Kling",
      "terms_url": "https://app.klingai.com/global/about/terms",
      "models": {
        "kling_v2": {
          "display_name": "Kling v2",
          "provider_model_id": "kling-v2-master",
          "key_support": "REQUIRES_GRIPTAPE_KEY"
        }
      }
    },
    "ollama": {
      "display_name": "Ollama",
      "key_support": "NO_KEY_REQUIRED",
      "notes": "Local runtime; models enumerated at runtime, none declared here."
    }
  }
}
```

알아 두면 좋은 규칙은 다음과 같습니다.

- **`family`는 단순한 태그입니다.** 관련 모델을 표시용으로 묶습니다(예: 위의 두 Claude 4 항목). 컨테이너가 아니며 모델 식별의 일부도 아니므로, 의미 있는 패밀리가 없는 공급자는 그냥 생략하면 됩니다.
- **`key_support`는 기본적으로 모델에 둡니다.** 모든 `Model`이 자신의 값을 선언합니다. 키 요구 사항이 서로 다른 동일한 업스트림 모델은 서로 다른 딕셔너리 키 아래의 두 모델이 됩니다(위의 `claude_opus_byok`와 `claude_opus_griptape` 참조). `ModelProvider`도 선택적인 `key_support`를 받지만, 모델을 전혀 선언하지 않을 때만 사용됩니다(예: `key_support=NO_KEY_REQUIRED`가 유일하게 의미 있는 신호인 Ollama 같은 로컬 런타임 공급자).
- **모델 ID는 전체 라이브러리에서 고유해야 합니다.** Pydantic이 각 공급자의 `models` 딕셔너리 안에서의 고유성을 자동으로 강제하며, 공급자 간 충돌은 라이브러리 로드 시 `DuplicateModelIdProblem`으로 감지됩니다.
- **라이브러리당 `model_catalog`는 최대 하나입니다.** 두 개를 선언하면 검증 시 거부되므로, 공급자를 하나로 병합하세요.

노드의 모델 선택 드롭다운은 `Kling v2`가 아니라 공급자 자체의 모델 id(`kling-v2-master`)를 저장하며, `ModelAccessComponent`가 이를 권한 계층이 기준으로 삼는 카탈로그 키로 해석합니다. 표시 이름을 대신 저장하면 선택을 해석할 수 없으므로 라이선스 정책에 대해 확인할 수 없습니다. 드롭다운이 과거에 다른 값을 저장했다면, 카탈로그 항목의 이름을 그 값에 맞춰 바꾸지 말고 컴포넌트의 `deprecated_values` 매핑으로 저장된 값을 마이그레이션하세요.

```python
self._model_access = ModelAccessComponent(
    node=self,
    parameter=model_param,
    model_choices=["kling-v2-master", "kling-v2-1-master"],
    default_model="kling-v2-master",
    deprecated_values={"Kling v2": "kling-v2-master", "Kling v2.1": "kling-v2-1-master"},
)
```

각 키는 워크플로우 로드를 포함해 값이 할당되는 모든 곳에서 허용되며, 매핑된 선택지로 마이그레이션됩니다. 키는 드롭다운에 표시되지 않으므로, 모델을 폐기하려면 `model_choices`에서 `deprecated_values`로 옮기고 대체 모델을 가리키게 하세요. 매핑된 모든 값은 `model_choices` 중 하나여야 하며 어떤 키도 이미 선택지여서는 안 됩니다. 둘 중 하나라도 어기면 노드가 생성될 때 예외가 발생합니다. 폐기하는 모델이 `default_model`이기도 했다면 같은 수정에서 `default_model`이 대체 모델을 가리키게 하세요. `default_model`은 폐기된 키가 아니라 항상 현재의 선택지를 가리켜야 하며, 그렇지 않으면 컴포넌트가 예외를 발생시킵니다.

저장된 워크플로우는 저장 당시의 드롭다운도 함께 보관합니다. 이러한 워크플로우가 열릴 때 `ModelAccessComponent`는 저장된 드롭다운이 현재 `deprecated_values` 키가 된 모델을 여전히 나열하고 있는지, 그리고 현재 선택지도 아니고 `deprecated_values` 키도 아닌 항목은 나열하지 않는지 확인합니다. 조건이 맞으면 컴포넌트는 노드의 현재 `model_choices`로부터 드롭다운을 다시 빌드하므로, 노드에 별도의 복구 코드를 작성하지 않아도 폐기된 모델이 사라집니다. 엔진은 폐기된 모델의 이름을 밝히는 경고를 로그에 남기고, 노드도 해당 모델 이름을 포함한 "Model list updated" 메시지를 표시하며(모델이 다음에 할당되면 다시 숨겨짐), 저장된 선택 값은 `deprecated_values`의 대체 모델로 이동합니다. 컴포넌트는 이 메시지를 `<parameter name>_model_list_updated`라는 이름의 숨겨진 `ParameterMessage`로 노드 자체에 추가합니다. 워크플로우 파일은 아티스트가 저장하기 전까지는 다시 작성되지 않습니다. 이를 위해 별도의 컨버터를 직접 추가하지 마세요. 따라서 복구 로직이 인식할 수 있도록 폐기된 모델은 반드시 `deprecated_values`로 옮겨야 합니다. 노드가 의도적으로 채운 드롭다운(예: 서드파티 공급자의 목록)은 `model_choices`와 `deprecated_values` 키 외부의 모델을 하나 이상 포함하는 한 그대로 유지됩니다.

`model_choices` 외부의 그 외 다른 저장된 값은 워크플로우가 로드될 때 첫 번째 선택지로 교체됩니다. 노드의 목록이 과거에 개방형(예: 공급자에서 동적으로 가져온 목록)이었다면 저장되었을 수 있는 모든 값을 매핑할 수 없습니다. 대신 그러한 값을 저장된 그대로 유지하려면 `keep_unlisted_values=True`를 전달하세요. 그러면 파라미터는 해당 이름을 표시하는 "Model Not Available" 배지를 보여주고, 기존 선택 게이트(`query_for_denial` / `raise_if_denied` / `selection_denial` / `raise_if_selection_denied`)가 그 이름으로 이를 보고하므로 조용히 다른 모델을 사용하는 대신 해당 모델 이름을 밝히며 실행이 실패합니다. 라이선스 거부를 위해 이미 호출하고 있는 것 외에 `validate_before_workflow_run`이나 `process`에서 추가로 호출할 것은 없습니다. 만약 "Model 'x' is not permitted. ..."처럼 `denial.reason()`을 감싸 자체 메시지를 만들고 있다면 대신 `selection_denial_message()`를 호출하세요. 거부가 라이선스 거부일 때만 해당 라이선스 문구를 포함한 전체 문장을 반환합니다.

드롭다운은 여전히 `model_choices`만 제공하며, `deprecated_values` 키는 여전히 대체 모델로 마이그레이션됩니다.

노드가(예를 들어 드라이버가 연결된 동안) `Options` 트레이트를 제거했다가 나중에 복원하는 경우 `reinstall_options()`를 호출하세요. 파라미터에 이미 있는 `Options` 트레이트를 교체하므로 먼저 제거할 필요가 없습니다.

##### `model_usage` {: #model_usage }

노드는 딕셔너리 키로 하나 이상의 카탈로그 모델을 참조합니다. 노드가 구체적으로 지정된 모델 집합에 묶일 때 사용하세요. 각 항목은 라이브러리 로드 시 카탈로그 어딘가의 모델로 해석되어야 하며, 해석되지 않은 참조는 `UnresolvedModelUsageReferenceProblem`으로 나타납니다.

```jsonc
{ "type": "model_usage", "model_ids": ["claude_opus_byok", "kling_v2"] }
```

##### `model_provider_usage` {: #model_provider_usage }

노드는 하나 이상의 공급자 전체를 참조합니다. 노드가 런타임에 공급자가 제공하는 모든 모델을 동적으로 열거할 때 사용하세요. 각 항목은 카탈로그에 선언된 공급자로 해석되어야 하며, 해석되지 않은 참조는 `UnresolvedModelProviderUsageReferenceProblem`으로 나타납니다.

```jsonc
{ "type": "model_provider_usage", "provider_ids": ["anthropic", "ollama"] }
```

두 가지 사용 선언은 서로 독립적입니다. 노드는 어떤 조합이든 가질 수 있습니다. 예를 들어 "이 공급자가 제공하는 모든 모델과 다른 공급자의 특정 모델 두 개"처럼 쓸 수 있습니다.

#### `arbitrary_python_execution` {: #arbitrary_python_execution }

노드가 런타임에 제공된 임의의 Python 코드(예: 아티스트가 작성한 스크립트)를 실행한다고 선언합니다. 노드 수준에서만 사용합니다. 이는 보안과 관련된 식별 정보이며, 소비하는 쪽(UI)은 노드가 실행되기 전에 아티스트에게 경고할 수 있습니다. 이 선언이 없으면 노드가 임의의 Python을 실행하지 않는다는 뜻입니다.

| 필드                        | 의미                                                                      |
| --------------------------- | ------------------------------------------------------------------------- |
| `executes_arbitrary_python` | 노드가 검증되지 않은, 런타임에 제공된 Python을 실행하면 `true`입니다.     |

```jsonc
"declarations": [
  { "type": "arbitrary_python_execution", "executes_arbitrary_python": true }
]
```

#### 선언 조합하기 (Combining declarations) {: #combining-declarations }

노드는 어떤 선언 조합이든 가질 수 있습니다. 예를 들어 두 모델을 사용하는 Labs 노드는 다음과 같습니다.

```jsonc
"metadata": {
  "category": "labs",
  "description": "Labs node demonstrating multiple declarations.",
  "display_name": "Labs Node",
  "declarations": [
    { "type": "lifecycle_stage", "stage": "LABS" },
    { "type": "model_usage", "model_ids": ["claude_opus_byok", "kling_v2"] }
  ]
}
```

이후 엔진 릴리스에서 추가되는 새 선언 타입은 스키마 버전을 올리지 않고 같은 `declarations` 필드 아래에 추가 방식으로 들어옵니다.

### 베타 기능 (Beta Features) {: #beta-features }

베타 기능을 사용하면 라이브러리에 새 기능을 포함해 배포하되, 사용자가 직접 써 보기로 선택할 때까지 꺼 둘 수 있습니다. 사용자의 기능은 편집기의
[베타 기능](../../guides/editor/beta_features.md) 설정 페이지의 **Engine** 그룹에 표시되며, 사용자는 여기서 기능을 켜고 끕니다.
사용자가 어느 라이브러리의 기능인지 알 수 있도록, 각 기능의 `description`에 라이브러리의 노드 이름을 적으세요.

각 기능은 `griptape_nodes_library.json` 최상위의 `beta_features` 리스트에 선언하며, `name`, `metadata`, `nodes`와
같은 수준에 둡니다. `metadata`의 일부가 아닙니다.

```jsonc
"beta_features": [
  {
    "id": "sharpen_after_upscale",
    "name": "Sharpen after upscaling",
    "description": "Adds a Sharpen setting to the Upscale Image node.",
    "owner": "@your-github-handle",
    "remove_by": "2027-03-31"
  }
]
```

`remove_by`는 기능을 추가한 날로부터 180일을 넘지 않는 범위에서 원하는 날짜로 설정하세요.

| 필드          | 의미                                                                                                                    |
| ------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `id`          | 영문 소문자와 숫자로 이루어진 단어를 밑줄 하나로 연결한 형식이며, 문자로 시작해야 합니다. 라이브러리 안에서 고유해야 합니다. |
| `name`        | Beta Features 페이지에 표시되는 짧은 레이블입니다.                                                                      |
| `description` | 무엇이 어디에서 바뀌는지 사용자에게 알려 주는 한두 문장입니다.                                                          |
| `default`     | 선택 사항입니다. 아직 선택하지 않은 사용자에게 기능이 켜져 있는지 여부입니다. 기본값은 `false`입니다.                   |
| `owner`       | 기능을 마무리하거나 제거할 책임이 있는 사람입니다.                                                                      |
| `remove_by`   | 기능을 표준으로 만들거나 제거해야 하는 `YYYY-MM-DD` 형식의 날짜입니다. 추가한 날로부터 최대 180일입니다.                 |

노드에서 `self.is_beta_feature_enabled("<id>")`로 기능을 확인하세요. 이 메서드는 사용자의
선택을 반환하며, 선택하지 않았다면 `default`를 반환합니다. **기능이 사용하는 파라미터는 항상 생성하고,
기능 여부에 따라 숨기거나 표시하기만 하세요.** 그러면 기능을 켠 사람이 저장한 워크플로우도 기능을 끈 사람이 열 수 있고,
그 반대도 마찬가지입니다.

```python
from typing import Any

from griptape_nodes.exe_types.core_types import Parameter
from griptape_nodes.exe_types.node_types import DataNode


class UpscaleImage(DataNode):
    def __init__(self, name: str, metadata: dict[str, Any] | None = None) -> None:
        super().__init__(name, metadata)

        self.add_parameter(
            Parameter(name="image", input_types=["ImageArtifact"], type="ImageArtifact", tooltip="Image to upscale")
        )
        self.add_parameter(Parameter(name="upscaled_image", output_type="ImageArtifact", tooltip="The upscaled image"))

        # Created for everyone, shown only to users who turned the beta feature on.
        self.add_parameter(
            Parameter(
                name="sharpen",
                input_types=["float"],
                type="float",
                default_value=0.0,
                tooltip="How much to sharpen the image after upscaling",
            )
        )
        if not self.is_beta_feature_enabled("sharpen_after_upscale"):
            self.hide_parameter_by_name("sharpen")

    def process(self) -> None:
        image = self.get_parameter_value("image")
        upscaled = upscale(image)

        if self.is_beta_feature_enabled("sharpen_after_upscale"):
            upscaled = sharpen(upscaled, self.get_parameter_value("sharpen"))

        self.parameter_output_values["upscaled_image"] = upscaled
```

알아 두면 좋은 규칙은 다음과 같습니다.

- **한 항목의 실수가 라이브러리 로드를 막지는 않습니다.** 누락된 필드, 잘못된
    `id`, 중복된 `id`는 라이브러리 문제로 보고되며 해당 기능만 제외됩니다. 다른
    기능과 노드는 계속 동작합니다.
- **선언하지 않은 id를 확인하면 `false`를 반환하고** 해당 기능 이름을 담은 경고를 기록합니다.
- **사용자가 모든 베타 기능을 끄면 `is_beta_feature_enabled`는 항상 `false`를 반환합니다.**
    **Enable beta features** 스위치로 끈 경우, `default`가 `true`인 기능이라도 마찬가지입니다. 해당 기능에 대한
    사용자의 선택은 보존되며, 스위치를 다시 켜면 다시 적용됩니다.
- **`__init__`에서의 확인은 노드가 생성될 때만 실행됩니다.** 사용자가 기능을 켜거나
    끄면, 캔버스에 이미 있는 노드는 사용자가 노드를 새로 고치거나, 다시 추가하거나, 워크플로우를 다시 열 때까지
    표시되던 파라미터를 그대로 유지합니다. `process`에서의 확인은 다음 실행부터 새 값을 봅니다.
- **`remove_by`가 지나면 기능은 항상 `default`를 사용합니다.** 기능은 Beta
    Features 페이지에서 사라지며, 기능을 표준으로 만들거나 제거할 때까지 라이브러리가 문제를 보고합니다.
    `remove_by`가 180일보다 멀리 설정된 경우에도 보고됩니다.
- **사용자의 선택은 라이브러리별로 저장됩니다.** 사용자 설정의 `library_beta_features` 아래에, 라이브러리 이름을
    소문자로 바꾸고 공백과 구두점을 밑줄로 바꾼 값을 키로 사용합니다. "Acme
    Image Tools"는 `library_beta_features.acme_image_tools.sharpen_after_upscale`가 됩니다. 영문자 a~z와
    숫자만 이어지므로, 이런 문자가 하나도 없는 라이브러리 이름은 베타 기능을 가질 수 없으며,
    이름이 같은 키로 변환되는 로드된 라이브러리 두 개는 라이브러리 문제로 보고됩니다.
- **라이브러리 스키마 `0.14.0` 이전에 릴리스된 엔진은 `beta_features`를 무시합니다.** 추가할 때는
    `library_schema_version`을 `0.14.0` 이상으로 설정하세요.

## uv 의존성 관리를 사용한 라이브러리 구조 (Library Structure with uv Dependency Management) {: #library-structure-with-uv-dependency-management }

**최신 방식**: Minimax 라이브러리 패턴을 따라 빠르고 재현 가능한 의존성 관리를 위해 `uv`를 사용하세요.

### 디렉터리 구조 (Directory Structure) {: #directory-structure }

```
library-name/
├── pyproject.toml              # uv configuration
├── uv.lock                     # Lock file (generated)
├── LICENSE                     # License file
├── README.md                   # Documentation
├── CHANGELOG.md                # Version history
├── .gitignore                  # Ignore rules
└── library_name/
    ├── griptape_nodes_library.json  # Library metadata
    └── node_file.py
```

### pyproject.toml 구성 (pyproject.toml Configuration) {: #pyprojecttoml-configuration }

```toml
[project]
name = "library-name"
version = "1.0.0"
description = "Description of your library"
authors = [
    {name = "Your Name", email = "email@example.com"}
]
readme = "README.md"
requires-python = ">=3.12"
dependencies = [
    "requests",
    # Add other packages your nodes import at runtime
]

[dependency-groups]
dev = ["griptape-nodes-engine", "pytest", "pyright", "ruff"]

[tool.uv.sources]
griptape-nodes-engine = { git = "https://github.com/griptape-ai/griptape-nodes-engine", rev = "latest" }

[tool.hatch.build.targets.wheel]
packages = ["library_name"]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

#### 엔진을 런타임 의존성으로 나열하지 마세요 (Do not list the engine as a runtime dependency) {: #do-not-list-the-engine-as-a-runtime-dependency }

엔진은 라이브러리를 로드하는 호스트이지, 라이브러리가 끌어오는 패키지가 아닙니다. `griptape-nodes-engine`을 `[project] dependencies`에 넣지 마세요.

- 그렇지 않으면 라이브러리를 설치할 때 **두 번째 엔진**이 설치됩니다. 엔진은 라이브러리의 가상 환경을 자체 import 경로의 맨 앞에 두므로, 그 두 번째 사본이 실제로 실행 중인 엔진을 가릴 수 있으며, 그 결과 발생하는 오류는 라이브러리 오류가 아니라 엔진 버그처럼 보입니다.
- `uv sync`가 기본적으로 dev 그룹을 설치하므로 `[dependency-groups] dev`만으로도 테스트, 타입 검사기, 편집기가 참조할 엔진이 제공됩니다. 개발 워크플로우는 달라지지 않습니다.
- 라이브러리에 필요한 엔진 버전은 라이브러리 JSON의 `engine_version`에 둡니다. 엔진이 라이브러리를 로드할 때 실제로 확인하는 값이 이것이며, pyproject의 지정자는 로드 시 참조되지 않습니다.

두 곳에 모두 선언하면 같은 사실을 두 번 관리해야 하고, 두 값은 서로 어긋나게 됩니다.

!!! note "라이브러리 패키징과 함께 바뀝니다"

    라이브러리가 자체 환경의 패키지로 해석되는 방식이 도입되면, 엔진은 일반적인 범위 지정 의존성(`griptape-nodes-engine>=X,<Y`)이 되고 그 단일 해석이 `engine_version` 검사를 대체합니다. 그것이 출시되기 전까지는 위의 레이아웃을 사용하세요.

### 라이브러리 구성 (하위 디렉터리 내부) (Library Configuration (inside subdirectory)) {: #library-configuration-inside-subdirectory }

`griptape_nodes_library.json`을 라이브러리 하위 디렉터리 안에 두세요.

```json
{
  "name": "Library Name",
  "library_schema_version": "0.1.0",
  "settings": [
    {
      "description": "API keys required by nodes",
      "category": "app_events.on_app_initialization_complete",
      "contents": {
        "secrets_to_register": ["API_KEY_NAME"]
      }
    }
  ],
  "nodes": [
    {
      "class_name": "NodeClassName",
      "file_path": "node_file.py", // Relative to library subdirectory
      "metadata": {
        "category": "category_name",
        "description": "Node description",
        "display_name": "Node Display Name"
      }
    }
  ]
}
```

### README의 설치 안내 (Installation Instructions in README) {: #installation-instructions-in-readme }

uv(권장)와 pip(대체) 설치 방법을 모두 제공하세요.

````markdown
## Installation

### Option 1: Using uv (Recommended)

1. Clone or download this library

2. Install dependencies:

   ```bash
   cd library-name
   uv sync
   ```

3. Place in Griptape Nodes libraries directory

### Option 2: Automatic Installation

1. Place folder in libraries directory
2. Dependencies install automatically via pip
````

### 락 파일 생성 (Generate Lock File) {: #generate-lock-file }

```bash
cd library-name
uv sync
```

**장점:**

- 빠른 설치(Rust 기반)
- 락 파일을 통한 재현 가능한 빌드
- griptape-nodes와의 직접적인 GitHub 통합
- pip 설치와의 하위 호환

## 노드 라이브러리 문서화 패턴 (Documentation Patterns for Node Libraries) {: #documentation-patterns-for-node-libraries }

라이브러리는 편집기의 Docs 패널에 표시되는 문서를 함께 제공할 수 있습니다. [라이브러리용 문서 작성](library_documentation.md)을 참조하세요. 아래 패턴은 README용입니다.

### 포괄적인 README 구조 (Comprehensive README Structure) {: #comprehensive-readme-structure }

```markdown
# Library Name

Brief description and key features.

## Features

- Bullet list of main capabilities
- Include model options
- Highlight unique features

## Installation

### Option 1: Using uv (Recommended)

Steps for uv installation

### Option 2: Automatic Installation

Steps for pip installation

## Getting Started

### Simple Mode (Recommended for First-Time Users)

Minimal example with explanations

### Custom Mode (Advanced)

Advanced example showing all features

## Parameters

### Basic Parameters

Table with Name, Type, Description

### Advanced Parameters (Hidden by Default)

Table with Name, Type, Default, Description

### Output Parameters

Table with outputs

## Model Comparison

Table comparing models:
| Model | Max Duration | Quality | Speed | Character Limits |

## Character Limits

Clear tables showing limits by model/mode

## API Rate Limits

Document:

- Concurrency limits
- Generation time expectations
- File retention policies

## Example Workflows

3-5 complete examples covering common use cases

## Error Handling

Common errors and solutions

## Troubleshooting

FAQ-style troubleshooting guide

## API Reference

Link to official API docs

## Best Practices

Tips for optimal usage

## Support

Where to get help

## Version History

Link to CHANGELOG
```

### 문서화할 만한 문제 해결 항목 (Troubleshooting Entries Worth Documenting) {: #troubleshooting-entries-worth-documenting }

두 가지 오류는 자주 발생하므로 라이브러리 README의 문제 해결 섹션에서 다루는 것이 좋습니다.

#### 오류: "Missing required variables: file_extension, file_name_base" (Error: "Missing required variables: file_extension, file_name_base") {: #error-missing-required-variables-file_extension-file_name_base }

**전체 오류:**

```text
ERROR: Attempted to resolve macro path. Failed because missing required variables: file_extension, file_name_base
ERROR: Attempted to create download URL. Failed with file_path='{outputs}/{node_name?:_}{file_name_base}{_index?:03}.{file_extension}'
```

**원인:** `write_bytes()`의 반환 값을 캡처하지 않았습니다. `saved.location` 대신 `dest.location`을 사용했습니다.

**잘못된 코드:**

```python
dest = self._output_file.build_file()
dest.write_bytes(video_bytes)  # ❌ Return value not captured
artifact = VideoUrlArtifact(dest.location)  # Using dest, not saved file
```

**해결 방법:**

```python
dest = self._output_file.build_file()
saved = dest.write_bytes(video_bytes)  # ✅ Capture the saved file
artifact = VideoUrlArtifact(saved.location)  # Use saved file's resolved location
```

**설명:** 매크로 변수는 `write_bytes()`가 실제로 파일을 저장할 때 채워집니다. `write_bytes()`가 반환하는 `saved` 객체에 완전히 해석된 경로가 들어 있습니다.

#### 오류: 이미지 파라미터의 타입 변환 문제 (Error: Type Conversion Issues with Image Parameters) {: #error-type-conversion-issues-with-image-parameters }

**증상:** 이미지 파라미터가 서로 다른 입력 타입을 일관되게 처리하지 못하거나, URL, 파일 경로, 아티팩트를 노드 간에 전달할 때 오류가 발생합니다.

**문제:** 수동 타입 구성을 가진 일반 `Parameter`를 사용하면 타입 변환 로직이 표준화되지 않습니다.

```python
# ❌ Inconsistent type handling
Parameter(
    name="image",
    input_types=["ImageArtifact", "ImageUrlArtifact", "str"],
    type="ImageArtifact",
)
```

**해결 방법:** 표준화된 타입 변환을 위해 `ParameterImage`를 사용하세요.

```python
# ✅ Standardized type handling
ParameterImage(
    name="image",
    tooltip="Input image",
    allow_output=False,
)
```

**장점:**

- `ImageArtifact` 대신 `ImageUrlArtifact`를 선언하여 파라미터 값을 작게 유지합니다 — [파라미터 페이로드 크기](error_handling.md#parameter-payload-size)를 참조하세요.
- ImageArtifact, ImageUrlArtifact, 문자열을 일관되게 처리합니다.
- URL, 파일 경로, 데이터 URI를 기본으로 지원합니다.
- 다양한 입력 형식에 대해 오류를 우아하게 처리합니다.
- 복잡한 워크플로우에서 타입 변환 오류를 줄입니다.

### 모델 비교 표 (Model Comparison Table) {: #model-comparison-table }

여러 모델을 제공하는 서비스에는 항상 비교 표를 포함하세요.

```markdown
| Model | Max Duration | Quality  | Speed   | Character Limits          |
| ----- | ------------ | -------- | ------- | ------------------------- |
| V5    | 4 min        | Superior | Fastest | Prompt: 5000, Style: 1000 |
| V4_5  | 8 min        | High     | Fast    | Prompt: 5000, Style: 1000 |
| V4    | 4 min        | Best     | Medium  | Prompt: 3000, Style: 200  |
```

## 표준 라이브러리에 기여하기 (Contributing to the Standard Library) {: #contributing-to-the-standard-library }

독립 실행형 라이브러리를 만드는 것이 아니라 핵심 `griptape_nodes_library`에 노드를 추가할 때는 다음 절차를 따르세요.

### 1. 기능 브랜치 만들기 (Create a Feature Branch) {: #1-create-a-feature-branch }

```bash
cd griptape-nodes
git checkout -b feature/add-color-match-node
```

### 2. 노드 파일 추가하기 (Add the Node File) {: #2-add-the-node-file }

노드를 적절한 카테고리 하위 디렉터리에 배치하세요.

```
libraries/griptape_nodes_library/griptape_nodes_library/
├── image/
│   ├── color_match.py      # New node file
│   ├── load_image.py
│   └── save_image.py
├── text/
├── audio/
└── ...
```

### 3. griptape_nodes_library.json 업데이트하기 (Update griptape_nodes_library.json) {: #3-update-griptape_nodes_libraryjson }

`libraries/griptape_nodes_library/griptape_nodes_library.json`에서 세 가지를 업데이트하세요.

#### a. 라이브러리 버전 올리기 (Increment the library version) {: #a-increment-the-library-version }

```json
{
  "metadata": {
    "library_version": "0.59.0" // Was 0.58.0
  }
}
```

#### b. 새 pip 의존성 추가하기 (Add any new pip dependencies) {: #b-add-any-new-pip-dependencies }

```json
{
  "metadata": {
    "dependencies": {
      "pip_dependencies": [
        "existing-dep",
        "color-matcher" // New dependency
      ]
    }
  }
}
```

#### c. 노드 항목 추가하기 (Add the node entry) {: #c-add-the-node-entry }

```json
{
  "nodes": [
    {
      "class_name": "ColorMatch",
      "file_path": "griptape_nodes_library/image/color_match.py",
      "metadata": {
        "category": "image",
        "description": "Transfer color characteristics from a reference image to a target image",
        "display_name": "Color Match",
        "icon": "palette",
        "group": "edit"
      }
    }
  ]
}
```

### 4. 문서 추가하기 (Add Documentation) {: #4-add-documentation }

`docs/nodes/<category>/<node_name>.md`에 문서 페이지를 만드세요.

```markdown
# Color Match

Transfer color characteristics from a reference image to a target image.

## What It Does

Applies the color palette from a reference image to a target image...

## Parameters

### Inputs

| Parameter       | Type             | Description                 |
| --------------- | ---------------- | --------------------------- |
| reference_image | ImageUrlArtifact | Source of the color palette |
| target_image    | ImageUrlArtifact | Image to apply colors to    |

### Outputs

| Parameter    | Type             | Description          |
| ------------ | ---------------- | -------------------- |
| output_image | ImageUrlArtifact | Color-matched result |

## Example Usage

1. Connect a reference image with desired colors
2. Connect the target image to transform
3. Run the node

## Technical Details

Uses the color-matcher library with histogram matching...
```

### 5. mkdocs.yml 내비게이션 업데이트하기 (Update mkdocs.yml Navigation) {: #5-update-mkdocsyml-navigation }

`mkdocs.yml`의 내비게이션에 문서 페이지를 추가하세요.

```yaml
nav:
  - Nodes Reference:
      - Image:
          - Load Image: nodes/image/load_image.md
          - Save Image: nodes/image/save_image.md
          - Color Match: nodes/image/color_match.md # New entry
```

### 6. 품질 검사 실행하기 (Run Quality Checks) {: #6-run-quality-checks }

커밋하기 전에 포맷팅과 검사를 실행하세요.

```bash
make format        # Auto-format code
make check/lint    # Check for linting issues
make check/types   # Check for type errors
```

계속 진행하기 전에 발생한 문제를 모두 수정하세요.

### 7. 커밋하고 PR 만들기 (Commit and Create PR) {: #7-commit-and-create-pr }

```bash
git add .
git commit -m "feat(image): add ColorMatch node for color transfer"
git push -u origin HEAD
gh pr create --title "Add ColorMatch node" --body "## Summary
- Adds ColorMatch node for transferring colors between images
- Uses color-matcher library
- Includes documentation

## Test plan
- [ ] Load two images
- [ ] Run color match
- [ ] Verify output has reference colors"
```

### 표준 라이브러리와 외부 라이브러리 비교 (Standard Library vs External Library) {: #standard-library-vs-external-library }

| 항목         | 표준 라이브러리                             | 외부 라이브러리                   |
| ------------ | ------------------------------------------- | --------------------------------- |
| 위치         | `griptape-nodes` 저장소                     | 별도 저장소                       |
| 설치         | 기본 포함                                   | 사용자가 설치                     |
| 검토         | PR 승인 필요                                | 자체 배포                         |
| 의존성       | 핵심 `griptape_nodes_library.json`에 추가   | 자체 `griptape_nodes_library.json` |
| 버전 관리    | 핵심 라이브러리 버전을 따름                 | 독립적인 버전 관리                |
| 문서         | 메인 문서 사이트에 추가                     | 라이브러리의 README               |

**표준 라이브러리에 기여해야 하는 경우:**

- 노드가 많은 사용자에게 폭넓게 유용합니다.
- 독점/유료 API 의존성이 없습니다.
- 안정적이고 충분히 테스트된 구현입니다.
- 모든 코드 품질 기준을 따릅니다.

**외부 라이브러리를 만들어야 하는 경우:**

- 틈새 사용 사례입니다.
- 유료 API 키가 필요합니다.
- 실험적이거나 빠르게 변경됩니다.
- 독립적인 릴리스 주기를 원합니다.
