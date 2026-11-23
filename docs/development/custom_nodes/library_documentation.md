# 라이브러리 문서 작성하기 (Writing Docs for Your Library) {: #writing-docs-for-your-library }

라이브러리는 자체 문서를 함께 제공할 수 있습니다. 라이브러리의 JSON 파일 옆 `docs/` 폴더에 마크다운 파일을 추가하세요. 편집기의 **Docs** 패널이 이 문서를 보여 주고, 에이전트도 이를 읽을 수 있습니다.

문서가 전혀 없어도 시작할 수 있습니다. 모든 노드에는 설명과 파라미터로 만든 페이지가 자동으로 생기고, 모든 MCP 도구에는 설명과 입력값으로 만든 페이지가 생깁니다. 자동으로 만들어진 페이지로 충분하지 않은 곳에 페이지를 작성하세요.

## 무엇을 어디에 둘까 (What goes where) {: #what-goes-where }

`docs/` 아래 네 개의 폴더는 라이브러리가 등록하는 항목마다 페이지 하나씩을 담습니다. `docs/` 아래의 나머지 모든 것은 라이브러리 전체에 대한 문서입니다.

| 폴더                   | 페이지 하나가 문서화하는 대상 | 페이지 이름 규칙                                                                               |
| ---------------------- | ----------------------------- | ---------------------------------------------------------------------------------------------- |
| `docs/nodes/`          | `nodes`의 노드                | 노드의 클래스 이름(`LoadAudio.md`) 또는 밑줄을 쓴 표시 이름(`load_audio.md`)                   |
| `docs/workflow_nodes/` | `workflow_nodes`의 노드       | 노드 타입                                                                                      |
| `docs/workflows/`      | `workflows`의 템플릿          | `.py`를 뺀 템플릿 파일 이름                                                                    |
| `docs/mcp_tools/`      | `get_mcp_tools`의 MCP 도구    | `SearchDocsRequest.md`처럼 도구의 요청 타입                                                    |

```text
my-library/
  griptape_nodes_library.json
  docs/
    index.md                  # 라이브러리 개요 페이지
    guides/
      getting-started.md      # 라이브러리 전체에 대한 페이지
    nodes/
      LoadAudio.md            # 노드 LoadAudio를 문서화
    workflows/
      color_managed_load.md   # workflows/templates/color_managed_load.py를 문서화
    mcp_tools/
      SearchDocsRequest.md    # MCP 도구 SearchDocsRequest를 문서화
    .agents/skills/           # 라이브러리를 사용하는 에이전트용 스킬 (아래 참조)
```

모든 페이지에 다음 규칙이 적용됩니다.

- 페이지와 그 페이지가 문서화하는 대상을 연결하는 것은 파일 이름뿐입니다. 매니페스트에는 이를 위한 필드가 없으므로, 이름을 바꿔도 둘이 어긋나지 않습니다.
- 페이지는 `docs/nodes/audio/LoadAudio.md`처럼 하위 폴더에 둘 수 있습니다. 폴더 구성은 자유입니다.
- 클래스 이름은 정확히 적으세요. `loadaudio.md`는 대소문자를 구분하지 않는 디스크에서는 동작하지만 다른 디스크에서는 실패합니다.
- 두 페이지가 같은 노드를 주장하면, 폴더 깊이가 가장 얕은 페이지가 우선하고, 그다음에는 경로 순서상 먼저 오는 페이지가 우선합니다.
- 어떤 것과도 일치하지 않는 페이지는 표시되지 않습니다. 페이지가 나타나지 않으면 이름을 확인하세요.
- 표시 이름으로 지은 페이지는 표시 이름이 바뀌면 더 이상 일치하지 않습니다. 클래스 이름으로 지은 페이지는 그 변경에도 유지됩니다.

`docs/` 아래에서 위 네 폴더 밖에 있는 모든 것은 라이브러리 페이지입니다. 폴더와 페이지는 디스크에 놓인 대로 알파벳순으로 나열되며 `index.md`가 맨 앞에 옵니다. 순서를 직접 정하려면 파일 이름 앞에 숫자를 붙이세요(`01-getting-started.md`). 숫자는 표시되지 않습니다. 이름이 점으로 시작하는 폴더는 페이지로 표시되지 않습니다.

`index.md`가 없으면 편집기는 그 자리에 라이브러리의 README를 보여 줍니다. README는 흔히 개발자를 위해 쓰이므로, 이 행에는 **Overview** 대신 **README**라는 레이블이 붙습니다. **Overview** 레이블을 쓰려면 `docs/index.md`를 추가하세요. README는 라이브러리 JSON 파일 옆에 있는 파일이며, JSON 파일이 패키지 폴더 안에 있으면 그 위 폴더에 있는 파일입니다. 라이브러리에 `docs/` 폴더가 있든 없든 README로 인정됩니다. `docs/README.md`는 일반 페이지입니다.

## 프론트매터 (Frontmatter) {: #frontmatter }

모든 페이지는 선택 필드 몇 가지로 시작할 수 있습니다.

```yaml
---
title: Shown instead of the default title
description: One or two sentences on what the page covers.
when_to_use: When to pick this over something else.
---
```

- `title`은 기본 제목을 대체합니다. 제목이 없는 노드 페이지는 노드의 표시 이름을, MCP 도구 페이지는 요청 타입을, 라이브러리 페이지는 첫 번째 제목을 사용합니다.
- `description`은 제목 아래에 표시되는 줄입니다. 노드나 MCP 도구 페이지에서는 라이브러리가 등록한 설명을 대체합니다.
- `when_to_use`는 에이전트가 어떤 페이지를 열지 고를 때 참고하는 안내입니다.

알 수 없는 필드는 무시됩니다.

## 좋은 노드 페이지의 구성 (What a good node page has) {: #what-a-good-node-page-has }

노드 페이지는 짧게 유지하세요. 두 개 섹션으로 된 뼈대면 충분합니다.

```markdown
## When to use it

You need a whole-number age and don't want someone typing 400.

## Example

In [Getting started](../guides/getting-started.md), the age feeds the introduction node.
```

파라미터를 직접 나열하지 마세요. 패널이 페이지 아래에 파라미터 표를 보여 줍니다. 툴팁만으로 부족하다면 `## Parameters` 섹션을 추가하고 파라미터마다 `###` 제목을 하나씩 두세요. 그러면 패널이 표에서 각 파라미터 옆에 해당 설명을 보여 줍니다.

```markdown
## Parameters

### age

The slider runs from 1 to 98. A value typed in is held inside that range.
```

### 툴팁을 최소한의 문서로 작성하세요 (Write tooltips as the minimum docs) {: #write-tooltips-as-the-minimum-docs }

페이지가 없는 노드는 파라미터 툴팁이 곧 문서이므로 툴팁이 가장 중요합니다. 툴팁은 문장형 대소문자로 쓰고 그 값이 무엇을 하는지 설명하세요. "How many steps to run. More steps look better and take longer."는 아티스트에게 정보를 줍니다. "Steps"는 그렇지 않습니다.

## MCP 도구 페이지 (Pages for MCP tools) {: #pages-for-mcp-tools }

라이브러리는 `get_mcp_tools`로 요청 타입을 에이전트에 노출할 수 있습니다([고급 라이브러리 (Advanced Libraries)](advanced_libraries.md#get_mcp_tools) 참조). 편집기는 라이브러리를 MCP 서버로 제공하며, 라이브러리에 노드가 있든 없든 Docs 패널은 **MCP server** 아래에 그 도구를 나열합니다.

페이지가 없는 도구는 다음으로 문서화됩니다.

- **독스트링 (docstring).** 요청 클래스의 독스트링이 설명이 됩니다. 도구를 고르는 에이전트를 위해, 도구가 무엇을 하고 언제 쓰는지를 적으세요.
- **필드.** 입력값 표는 요청의 필드에서 만들어집니다. 필드의 설명은 표에서 그 필드를 설명하는 부분이므로 모든 필드에 설명을 붙이세요.
- **읽기 전용 플래그.** `MCPTool(request, read_only=True)`는 "only reads"라고 표시됩니다. 이 플래그가 없으면 패널은 도구가 무언가를 변경할 수 있다고 표시합니다.

더 설명하려면 `docs/mcp_tools/<RequestType>.md`를 추가하세요. 이 페이지의 `title`과 `description`은 자동 생성된 값을 대체하고, 본문은 입력값 표 위에 표시됩니다. 독스트링에 담을 수 없는 내용, 즉 실제 사용 예, 도구를 호출할 순서, 반환되는 결과에 분량을 쓰세요.

## 워크플로우 템플릿 페이지 (Pages for workflow templates) {: #pages-for-workflow-templates }

페이지가 없는 템플릿도 썸네일과 설명은 표시됩니다. 둘 다 템플릿 파일의 메타데이터 헤더에서 가져오므로 거기에 `description`과 `image`를 설정하세요. `image`는 템플릿 파일 옆의 경로이거나 웹 주소입니다. 존재하지 않는 경로는 무시됩니다. `docs/workflows/`의 페이지는 그 아래에 작성자의 글을 추가하며, 이 페이지의 `description`이 파일의 `description`보다 우선합니다.

## 링크, 이미지, 서식 (Links, images and formatting) {: #links-images-and-formatting }

페이지는 GitHub와 편집기에서 모두 잘 읽히는 일반 마크다운입니다.

- 표, 펜스 코드 블록, `> [!NOTE]`와 `> [!WARNING]` 콜아웃이 동작합니다. 원시 HTML은 제거됩니다.
- 다른 페이지로의 링크는 `../guides/color-management.md#aces`처럼 상대 경로를 사용합니다. 편집기는 이를 패널에서 엽니다. 노드 페이지로 링크하면 파라미터와 함께 노드가 열립니다.
- `node:LoadImage`는 같은 라이브러리의 노드로 연결되며 파일을 옮겨도 유지됩니다. GitHub는 이를 렌더링하지 않으므로, GitHub 독자가 중요한 곳에서는 상대 경로를 사용하세요.
- 이미지는 라이브러리 안에 두고 `![The node](assets/load-audio.png)`처럼 상대 경로를 사용하세요. 웹 이미지는 오프라인에서 로드되지 않습니다.
- 페이지당 하나의 아이디어, 아이디어당 하나의 제목 수준을 유지하세요. 좁은 패널에서는 짧은 문장이 더 잘 읽힙니다.

## 에이전트용 스킬 (Skills for agents) {: #skills-for-agents }

라이브러리로 워크플로우를 만드는 에이전트는 `docs/.agents/skills/`의 스킬을 읽습니다. 각 스킬은 `SKILL.md`가 들어 있는 폴더입니다. Docs 패널은 이를 **Skills** 아래에 각 스킬의 `description`과 함께 나열하므로, 아티스트는 라이브러리와 함께 무엇이 제공되는지 확인하고 읽어 볼 수 있습니다. 사람도 따라 할 수 있도록 스킬을 작성하세요.

```text
docs/.agents/skills/color-managed-workflow/SKILL.md
```

```markdown
---
name: color-managed-workflow
description: Build a workflow that keeps colors correct from load to save.
---

1. Start with Load Image set to its original colorspace.
2. ...
```

라이브러리 코드를 작업하는 사람이나 에이전트를 위한 스킬은 여기에 두지 않습니다. 이런 스킬은 저장소 최상위의 `.agents/skills/`에, 개발자 문서는 `dev/docs/`에 두세요. 엔진은 이 둘을 읽지 않습니다.

## 매니페스트와 문서 분리하기 (Keeping the manifest and the docs apart) {: #keeping-the-manifest-and-the-docs-apart }

매니페스트에는 문서 관련 필드가 하나 있으며 선택 사항입니다.

```json
{
  "documentation_path": "../docs"
}
```

기본값은 `docs`입니다. 매니페스트가 패키지 하위 폴더에 있고 `docs/`가 저장소 루트에 있을 때 설정하세요. 위젯의 경로와 마찬가지로 매니페스트를 기준으로 한 상대 경로입니다.

## 직접 해 보기 (Try it) {: #try-it }

1. 노드 이름을 딴 페이지를 추가하고 라이브러리를 다시 로드합니다.
1. 편집기 오른쪽 사이드바에서 **Docs** 패널을 열고 라이브러리를 선택합니다.
1. 노드 아래에 페이지가 나타나고, 그 아래에 파라미터 표가 표시됩니다.

추가한 페이지는 라이브러리를 다시 로드한 뒤에 나타납니다. 이미 있는 페이지의 텍스트를 수정하면 다음에 그 페이지를 열 때 반영됩니다.

[라이브러리 템플릿](https://github.com/griptape-ai/griptape-nodes-library-template)에는 MCP 도구 페이지를 포함해 위의 모든 폴더에 대한 동작하는 예제가 있습니다.
