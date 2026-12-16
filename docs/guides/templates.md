# 워크플로우 템플릿 (Workflow templates) {: #workflow-templates }

**워크플로우 템플릿 (workflow template)**은 새로운 작업을 시작할 때 기반이 되는 워크플로우입니다. 템플릿을 열어도 원본 템플릿이 편집되지는 않습니다. 에디터가 워크스페이스에 복사본을 만들고 그 복사본을 열기 때문에 템플릿은 원래 상태 그대로 유지됩니다.

두 가지 종류가 있습니다:

- **라이브러리 템플릿 (Library templates)**은 노드 라이브러리와 함께 제공됩니다. 읽기 전용이므로 이를 기반으로 워크플로우를 생성할 수는 있지만 덮어쓰거나, 이름을 바꾸거나, 삭제할 수는 없습니다.
- **개인 템플릿 (Personal templates)**은 **Save as template**을 체크하여 저장한 본인의 워크플로우입니다. 다른 일반 워크플로우처럼 편집하고 삭제할 수 있습니다.

이 페이지는 워크플로우 템플릿만 다룹니다. 프로젝트 템플릿과 [매크로](projects/macros.md)에서 사용하는 `{...}` 경로 패턴은 이와 무관한 기능입니다.

## 템플릿에서 워크플로우 생성하기 (Creating a workflow from a template) {: #creating-a-workflow-from-a-template }

1. **Workflows** 창을 엽니다.
1. 사이드바에서 개인 템플릿을 보려면 **Workspace** 아래의 **Templates**를 선택하고, 라이브러리 템플릿을 보려면 **Global Libraries** 아래에서 해당 라이브러리를 선택합니다. **Create New Workflow** 옆 드롭다운의 **New From Template** 옵션을 선택하면 모든 템플릿을 한 번에 볼 수 있습니다.
1. 템플릿의 이름이나 썸네일, 또는 **Create** 버튼을 클릭합니다.

에디터는 고유한 이름으로 워크스페이스에 템플릿을 복사하고 그 복사본을 엽니다. 복사본은 템플릿의 설명과 썸네일을 유지하며 템플릿이 아닌 일반 워크플로우가 됩니다. 저장하지 않은 변경사항이 있는 워크플로우가 이미 열려 있는 경우 먼저 저장할지 묻습니다.

사용하기 전에 템플릿을 살펴보려면 미리보기(눈 모양) 아이콘을 클릭하세요. 미리보기 내의 **Create from Template**을 클릭하면 복사본이 생성됩니다.

목록에서 파란색 반짝이(sparkles) 배지는 라이브러리 템플릿("Workflow Template")을 나타내고, 보라색 북마크 배지는 개인 템플릿("Personal Template")을 나타냅니다.

## 나만의 템플릿 저장하기 (Saving your own template) {: #saving-your-own-template }

1. 재사용하려는 워크플로우를 엽니다.
1. **Save As**(또는 헤더에서 워크플로우 세부 정보)를 엽니다.
1. **Save as template**을 체크하고 선택적으로 설명과 썸네일을 설정합니다.
1. 저장합니다.

이제 해당 워크플로우가 **Templates** 아래에 표시됩니다. 별도의 템플릿 폴더 없이 워크스페이스의 다른 워크플로우와 함께 저장됩니다. 캔버스의 이미지를 썸네일로 설정하려면 이미지를 마우스 오른쪽 버튼으로 클릭하고 **Make thumbnail**을 선택하세요.

## 개인 템플릿 편집 및 삭제하기 (Editing and deleting a personal template) {: #editing-and-deleting-a-personal-template }

개인 템플릿의 **Create** 버튼에는 두 가지 선택지가 있는 드롭다운이 있습니다:

- **Create new workflow from template**은 위에서 설명한 대로 복사본을 만듭니다.
- **Open template for editing**은 템플릿 자체를 엽니다. 이를 저장하면 템플릿이 업데이트됩니다.

개인 템플릿을 삭제하려면 **Workflows** 창에서 해당 템플릿의 **More actions** 메뉴에 있는 **Delete**를 사용하세요. 에디터의 **File** 메뉴에서는 템플릿을 삭제할 수 없습니다.

## 라이브러리 템플릿 (Library templates) {: #library-templates }

라이브러리는 `griptape_nodes_library.json`의 `workflows` 배열에 워크플로우 파일을 나열합니다. 거기에 파일을 나열하는 것만으로는 템플릿이 되지 않으며, 메타데이터 헤더에 `is_griptape_provided = true`와 `is_template = true`도 필요합니다. 두 설정은 서로 다른 역할을 합니다:

- `is_griptape_provided`는 파일을 라이브러리 자체의 파일로 표시합니다. 덮어쓰거나, 이름을 바꾸거나, 삭제할 수 없으며 열면 복사본이 열립니다.
- `is_template`은 파일을 라이브러리의 템플릿 목록에 표시합니다.

라이브러리 템플릿은 라이브러리가 등록된 상태로 엔진이 시작된 후 **Workflows** 창의 해당 라이브러리 이름 아래에 나타납니다. 어떤 방식으로든 라이브러리 템플릿을 열면 저장되지 않은 복사본이 제공됩니다. **Save**를 누르면 본인 파일을 위한 이름과 폴더를 물으며 라이브러리의 원본 파일은 절대 변경되지 않습니다.

[워크플로우 노드](../development/custom_nodes/authoring_libraries.md#nodes-from-workflow-files)의 기반이 되는 워크플로우도 라이브러리 워크플로우입니다. 엔진이 이를 라이브러리 자체 파일로 표시하므로 헤더에 `is_template = true`만 있으면 라이브러리의 템플릿 목록에 표시됩니다.

현재 라이브러리와 함께 템플릿을 배포하는 작업은 라이브러리 저장소 체크아웃에서 수행하는 수동 프로세스입니다. 작동 방식과 현재 제한 사항은 [griptape-nodes-engine#5329](https://github.com/griptape-ai/griptape-nodes-engine/issues/5329)를 참조하세요.
