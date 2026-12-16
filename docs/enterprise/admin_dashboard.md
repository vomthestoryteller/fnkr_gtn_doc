# Admin Dashboard (관리자 대시보드) {: #admin-dashboard }

Admin Dashboard는 Griptape Nodes 에디터에 내장된 관리 인터페이스입니다. 조직 소유자는 이를 사용하여 라이선스 키를 발급 및 관리하고, 사용자를 액세스 그룹으로 구성하며, 권한 템플릿(로드할 수 있는 라이브러리와 노드, 호출할 수 있는 모델, 열 수 있는 프로젝트)을 통해 각 사용자가 수행할 수 있는 작업을 정밀하게 제어합니다. 또한 플랜에 따라 크레딧 예산을 설정하고 크레딧이 어디에 사용되는지 감사(audit)할 수 있습니다.

## 이용 대상 {: #who-can-use-it }

Admin Dashboard는 **소유한 조직**을 관리하며 Griptape Cloud와 통신합니다. 따라서 **Griptape Cloud 계정으로 로그인한 상태**에서만 사용할 수 있습니다.

데스크톱 애플리케이션에서는 라이선스 키로 활성화된 좌석이 아니라 **Login or Sign-Up**을 통해 로그인한 사용자에게만 대시보드가 표시됩니다. 라이선스 활성화([Admin Server 사용하기](using_the_admin_server.md) 참조)는 클라우드 계정 없이 세션을 생성하므로 관리 대상 좌석에 해당하며 **Admin Dashboard** 메뉴 항목이 절대 표시되지 않습니다. 활성 조직이 소유하지 않은 조직인 경우에도 해당 항목이 숨겨집니다.

둘 이상의 조직을 소유한 경우 대시보드 상단 표시줄의 조직 전환기를 통해 조직 간을 이동할 수 있으며 소유하지 않은 조직으로는 전환할 수 없습니다.

## Admin Dashboard 열기 {: #opening-the-admin-dashboard }

데스크톱 애플리케이션의 오른쪽 상단 모서리에 있는 프로필 메뉴(이름이 표시된 버튼)를 열고 **Admin Dashboard**를 선택합니다.

![Admin Dashboard 항목이 있는 데스크톱 앱 프로필 메뉴](../assets/img/enterprise/admin_dashboard-open_menu.png)

대시보드는 에디터와 별도의 자체 창으로 열리므로 일상 작업과 병행하여 라이선스를 관리할 수 있습니다. **Admin Dashboard**를 다시 선택하면 기존 창에 포커스가 맞춰집니다. 작업이 끝나면 창을 닫아도 에디터에는 영향이 없습니다.

!!! note "웹 에디터에서도 이용 가능"

    Griptape Nodes 웹 에디터에서도 동일한 대시보드를 사용할 수 있습니다: 왼쪽 하단 모서리의 사용자 메뉴를 열고 **Admin Dashboard**를 선택하세요. 웹 에디터에서는 에디터 화면이 대시보드로 전환되며 상단 표시줄의 **Back to Editor** 링크를 클릭하면 워크플로우로 돌아갑니다.

대시보드 구성:

- **상단 표시줄**: **Back to Editor** 링크, 활성 조직(또는 조직 전환기), 로그인한 사용자 정보.
- **사이드바**: **License Keys**, **Access Groups**, **Permission Editor** 섹션과, 조직의 플랜에 포함된 경우 **Spend & Budgets** 및 **Usage Audit** 섹션.
- **Dashboard Settings 메뉴**: 온보딩 가이드 및 문서 링크가 포함된 사이드바 하단 고정 메뉴.

### 시작 안내 대화상자 {: #the-welcome-dialog }

처음 방문하면 조직 현황(할당된 라이선스, 권한 템플릿, 활성 세션)을 한눈에 요약하는 시작 대화상자가 표시되며 세 가지 사이드바 섹션과 연결된 빠른 시작 바로가기가 제공됩니다:

1. **각 사용자를 위한 라이선스 키 생성**: 좌석당 고유 키를 생성하여 사용자에게 전달합니다. 사용자는 Griptape에 키를 붙여넣어 액세스를 활성화합니다.
2. **라이선스 키 세트를 액세스 그룹으로 생성**: 부서나 프로젝트별로 키를 그룹화한 후 전체 그룹에 권한 템플릿을 할당합니다.
3. **프로젝트별 권한 맞춤 설정**: 스튜디오 전체 또는 프로젝트별로 접근을 제어하는 권한 템플릿을 작성합니다.

**Don't show this again**을 선택하면 다시 표시되지 않으며 언제든지 **Dashboard Settings → Onboarding Guide**를 통해 다시 열 수 있습니다.

## 라이선스 키 (License Keys) {: #license-keys }

**License Keys** 섹션은 대시보드의 홈 화면입니다. 사용자당 하나의 라이선스 키를 발급하며 사용자가 데스크톱 앱에 붙여넣을 수 있는 토큰 형태로 전달됩니다([Admin Server 사용하기](using_the_admin_server.md) 참조).

![통계 표시줄과 라이선스 테이블이 있는 License Keys 섹션](../assets/img/enterprise/admin_dashboard-license_keys.png)

### 통계 표시줄 {: #the-stats-bar }

상단의 네 개 타일이 조직의 전반적인 상태를 요약합니다:

| 타일 | 내용 | 클릭 동작 |
| --- | --- | --- |
| **Assigned Licenses** | 전체 라이선스 키 수 및 해지된(revoked) 키 수 | — |
| **Permission Templates** | 전체 템플릿 수 및 할당된 템플릿 수 | — |
| **Sessions** | 활성 세션 수 및 사용 가능한 좌석 수 | Sessions 모달 열기 |
| **API Keys** | 전체 API 키 수 및 활성 키 수 | API Keys 모달 열기 |

### 라이선스 테이블 {: #the-license-table }

각 행은 하나의 라이선스 키를 나타내며 다음 정보를 포함합니다:

- **Name**: 해당 좌석 또는 사용자 이름.
- **License Type**: `Interactive`(에디터를 사용하는 사람) 또는 `Headless`(자동화/무인 사용).
- **Status**: `Active`, `Revoked`, `Expired`.
- **Access Groups**: 해당 키가 속한 그룹의 인라인 다중 선택기. 여러 행을 선택한 상태에서 변경하면 선택된 모든 행에 일괄 적용됩니다.
- **Permissions**: 직접 할당되었거나 액세스 그룹을 통해 상속된 모든 권한 템플릿을 나열하는 팝오버(상속된 항목은 소스 그룹 표시). 여기서 템플릿을 제거할 수도 있습니다.
- **Actions**: 편집(Edit), 토큰 재발급(Reissue token), 해지(Revoke), 삭제(Delete).

테이블 상단의 툴바에서 검색, 상태 필터링, **+ Create License Key** 버튼을 제공합니다. 열 헤더 클릭으로 정렬할 수 있으며 열 너비 조절이 가능합니다.

### 라이선스 키 생성 {: #creating-license-keys }

**+ Create License Key**를 클릭합니다. 다음 항목을 입력합니다:

- **License Name(s)**: 하나 이상의 이름. 여러 이름을 입력하면 이름당 하나씩 키가 일괄 생성됩니다.
- **License Type**: `Interactive` 또는 `Headless`. 생성 후에는 **변경할 수 없습니다**.
- **Expiration Date**: 필수 항목으로 1일에서 730일 사이로 설정합니다.
- **Access Groups**: 선택 사항으로 새 키를 기존 그룹에 추가합니다.

![Create License Key 대화상자](../assets/img/enterprise/admin_dashboard-create_license.png)

생성이 완료되면 각 라이선스 토큰이 **단 한 번** 표시됩니다. 토큰을 복사하여 사용자에게 전달하세요. 나중에 다시 조회할 수 없습니다. 토큰을 분실한 경우 해당 라이선스에서 **Reissue**를 사용하여 새 토큰을 생성합니다.

![키 생성 후 표시되는 일회성 라이선스 토큰 대화상자](../assets/img/enterprise/admin_dashboard-license_token.png)

### 라이선스 키 관리 {: #managing-license-keys }

- **Edit**: 키 이름을 변경하고 액세스 그룹 소속을 수정합니다.
- **Reissue token**: 동일한 라이선스에 대해 새 토큰을 생성합니다(예: 원본 분실 시). 새 토큰은 생성 시와 마찬가지로 한 번만 표시됩니다.
- **Revoke**: 키의 기존 세션을 해제하고 새 세션 할당을 차단합니다. 활성(Active) 키만 해지하거나 재발급할 수 있습니다.
- **Delete**: 키를 영구 삭제합니다. 실행 취소할 수 없습니다.

### 세션 (Sessions) {: #sessions }

**Sessions** 타일을 클릭하여 Sessions 모달을 엽니다. 세션 ID, 점유 중인 라이선스 키, 상태, 만료 시간, 생성 시간을 포함하여 조직의 세션을 상태별로 필터링하여 나열합니다. 다음 작업을 수행할 수 있습니다:

- 구성 가능한 유예 기간(grace period)과 함께 세션을 **Release**하여 다른 사용자를 위한 좌석을 확보합니다.
- 세션 기록을 **Delete**합니다.

![활성 세션을 나열하는 Sessions 모달](../assets/img/enterprise/admin_dashboard-sessions.png)

### API 키 (API Keys) {: #api-keys }

**API Keys** 타일을 클릭하여 조직의 Griptape Cloud API 키([Admin Server](admin_server.md) 구동 등에 사용)를 관리하는 API Keys 모달을 엽니다. 키를 생성할 수 있으며(값은 한 번만 표시되므로 즉시 복사 필요), 불필요해진 키를 삭제할 수 있습니다.

![API Keys 모달](../assets/img/enterprise/admin_dashboard-api_keys.png)

## 액세스 그룹 (Access Groups) {: #access-groups }

액세스 그룹은 라이선스 키들을 세트(부서, 팀, 프로젝트 등)로 묶어 전체 세트에 대한 권한을 한 번에 관리할 수 있게 해줍니다. 그룹에 할당된 권한 템플릿은 해당 그룹의 모든 라이선스 키에 적용됩니다.

![Access Groups 섹션](../assets/img/enterprise/admin_dashboard-access_groups.png)

각 행은 하나의 그룹을 나타내며 다음을 포함합니다:

- **Access Group Name**
- **License Keys**: 그룹 내 키들의 인라인 다중 선택기.
- **Permissions**: 그룹에 할당된 권한 템플릿(자체 템플릿 및 Managed 배지가 붙은 Griptape 관리형 템플릿 포함)의 인라인 다중 선택기.

**+ Add New Access Group**으로 그룹을 생성하며 이름을 지정하고 선택적으로 초기 라이선스 키와 권한 템플릿을 연결합니다. 각 행에서 그룹을 편집하거나 삭제할 수 있으며 그룹을 삭제해도 소속 라이선스 키는 삭제되지 않습니다.

## 지출 및 예산 (Spend & Budgets) {: #spend-budgets }

!!! note "이용 가능한 플랜"

    **Spend & Budgets**는 Enterprise 플랜에 포함됩니다. 다른 플랜에서는 사이드바에 표시되지 않습니다.

**Spend & Budgets**에서는 조직이 AI 모델에 사용하는 크레딧의 한도를 설정합니다. 예산(budget)은 쇼, 시퀀스, 아티스트의 라이선스 키, 부서 등 조직의 한 부분에 대해 월 단위 등의 기간 동안 적용하는 크레딧 한도입니다.

Griptape Cloud는 모델이 실행되기 **전에** 해당 호출을 포괄하는 예산을 확인합니다. 호출이 **Hard Limit** 예산의 한도를 초과하게 되면 호출은 거부되고 요금이 청구되지 않으며 해당 노드에서 실행이 중지됩니다. 아티스트는 어느 예산이 실행을 중지시켰는지 확인할 수 있습니다. [예산이 아티스트의 작업을 중지시킬 때 표시되는 내용](#what-artists-see-when-a-budget-stops-them)을 참조하세요.

### 개요 {: #the-overview }

![Spend & Budgets 개요 카드](../assets/img/enterprise/admin_dashboard-spend_overview.png)

| 카드                             | 표시 내용                                                                                                                                                                                                                                                                                                                                  |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Org Balance**                  | 조직이 사용할 수 있는 남은 크레딧.                                                                                                                                                                                                                                                                                                         |
| **Monthly Limits**               | 조직의 월간 상한([조직 전체 상한](#organization-wide-caps) 참조)과 이것이 잔액 이내인지 여부. 그 아래에는 프로젝트, 액세스 그룹, 라이선스 키, Fallback Budget의 월간 한도가 각각 따로 합산되어 표시됩니다. 합계가 상한보다 높으면 **above cap**으로 표시되는데, 상한이 먼저 지출을 중지시키기 때문입니다. 해당 종류에 월간 한도가 생긴 후에만 그 줄이 나타납니다. |
| **Budgets Past Alert Threshold** | 자체 알림 임계값은 넘었지만 아직 한도에는 도달하지 않은 예산의 수. 화살표를 클릭하면 목록이 표시됩니다.                                                                                                                                                                                                                                      |
| **Budget Exhausted**             | 한도에 도달한 예산의 수. 화살표를 클릭하면 목록이 표시됩니다.                                                                                                                                                                                                                                                                              |
| **Purchase History**             | 조직의 가장 최근 크레딧 구매와 구매 시점.                                                                                                                                                                                                                                                                                                  |

**Monthly Limits**는 월간 예산만 집계하는데, 잔액이 월 단위로 소비되기 때문입니다. 하나의 호출이 해당 프로젝트, 라이선스 키, 액세스 그룹에 동시에 집계되므로 이들을 합산하면 같은 호출이 여러 번 계산됩니다. 그래서 네 가지 합계를 분리하여 표시합니다. 프로젝트 합계에는 최상위 프로젝트만 포함되는데, 하위 프로젝트의 지출은 이미 상위 프로젝트에 포함되어 있기 때문입니다.

### 예산 테이블 {: #the-budget-table }

![조직 섹션에 조직 전체 상한과 Fallback Budget이 프로젝트 위에 표시된 Spend & Budgets 페이지](../assets/img/enterprise/admin_dashboard-spend_budgets.png)

예산은 **Organization**, **Projects**, **License Keys**, **Access Groups**의 네 섹션으로 그룹화됩니다. 각 행은 다음을 표시합니다:

- **Scope**: 예산의 이름. 하위 프로젝트의 예산은 상위 프로젝트 아래에 중첩되어 표시됩니다.
- **Spent**: 막대, 한도 대비 사용 비율, 현재 기간에 지출한 금액. 지출이 예산의 알림 임계값을 넘으면 종 아이콘이 나타납니다([알림 임계값](#alert-thresholds) 참조). 하위 프로젝트의 지출은 상위 프로젝트에 포함됩니다.
- **Limit**: 해당 기간에 지출할 수 있는 최대 금액.
- **Enforcement**: **Hard Limit** 또는 **Soft Limit**(아래 참조).
- **Period**: 지출이 다시 시작되는 주기.
- **Resets In**: 기간이 끝나고 지출이 0으로 돌아갈 때까지 남은 시간.

테이블 위의 칩으로 섹션별, 상태별(**Past alert threshold**, **Reached 100%**, **Hard Limit**, **Soft Limit**), 또는 **Favourites**나 **Frozen** 예산별로 필터링할 수 있습니다. **Total Spent**는 조직이 지출한 총액입니다. 하나의 호출이 프로젝트, 라이선스 키, 액세스 그룹에 동시에 집계되므로 행을 합산하지 않고 크레딧 내역에서 가져옵니다. 크레딧 내역에서 가져오기 때문에 행에는 포함되는 사용자 자체 제공자 키(own provider keys)로 수행한 호출은 제외됩니다([예산에 집계되는 항목](#what-counts-toward-a-budget) 참조). 검색 상자는 이름, 금액, 기간과 일치하며 `over 80%` 같은 검색어도 이해합니다.

예산을 편집, 즐겨찾기, 동결 또는 삭제하려면 해당 행 위에 마우스를 올리고 **⋮**를 클릭합니다.

### 예산이 포괄할 수 있는 대상 {: #what-a-budget-can-cover }

예산을 생성할 때 **Scope Type**을 선택합니다:

- **Organization**: 프로젝트, 키, 그룹과 관계없이 조직이 지출하는 모든 것. [조직 전체 상한](#organization-wide-caps)을 참조하세요.
- **Projects**: 프로젝트와 그 아래의 모든 것. 먼저 엔진을 선택하면 해당 프로젝트가 나열되며 어느 깊이의 프로젝트든 선택할 수 있습니다. 쇼에 대한 예산은 그 안의 모든 시퀀스와 샷을 포괄하며, 그 안의 시퀀스에 대해 별도의 예산을 추가할 수도 있습니다. 이 예산은 테이블에서 쇼 아래에 중첩됩니다.
- **License Keys**: 작업 중인 프로젝트와 관계없이 하나의 라이선스 키가 지출하는 모든 것.
- **Access Groups**: 액세스 그룹에 속한 라이선스 키가 지출하는 모든 것. 두 그룹에 속한 키는 양쪽에 모두 집계되므로 **Access Groups** 섹션에는 합계가 표시되지 않습니다.

하나의 호출은 보통 둘 이상의 예산에 해당합니다. 예를 들어 시퀀스, 쇼, 아티스트의 키, 아티스트의 부서가 모두 해당될 수 있습니다. **해당 호출을 포괄하는 모든 Hard Limit 예산에 호출을 위한 여유가 있어야** 하므로 가장 빠듯한 예산이 결정합니다.

### Organization 섹션 {: #the-organization-section }

**Organization** 섹션은 테이블 맨 위, **Projects** 위에 있습니다. 조직 전체 상한과 Fallback Budget이 여기에 있습니다.

#### 조직 전체 상한 (Organization-wide caps) {: #organization-wide-caps }

조직 전체 상한은 프로젝트, 키, 그룹과 관계없이 조직이 지출하는 모든 것을 제한합니다. **+ Create Budget**과 **Organization** 스코프 유형으로 생성하거나, 상한이 없을 때 Organization 섹션의 **Add organization budget**으로 생성합니다. 기간마다 하나씩 설정할 수 있으므로 일간 상한을 월간 상한과 함께 운영할 수 있습니다. 월간 상한은 **Monthly Limits** 카드에 표시되는 수치입니다. 상한은 [Fallback Budget](#the-fallback-budget)을 대체하지 않습니다. 프로젝트 예산에 속하지 않는 지출은 양쪽에 모두 집계됩니다.

#### Fallback Budget {: #the-fallback-budget }

모든 조직에는 Organization 섹션의 마지막에 표시되는 **Fallback Budget**이 있습니다. Griptape Cloud는 누군가 조직의 예산을 처음 열 때(예: Spend & Budgets) 이를 생성하며, 그전까지는 프로젝트 예산 밖의 지출을 제한하는 것이 없습니다. 이 예산은 어떤 프로젝트 예산에도 속하지 않는 지출을 제한하며, 프로젝트 정보가 없거나 Griptape Cloud가 읽을 수 없는 프로젝트 세부 정보가 있는 호출도 포함합니다. **Hard Limit**이므로 해당 지출이 기간 내 한도에 도달하면 한도를 올리거나 기간이 초기화될 때까지 그러한 호출이 중지됩니다. 새 조직의 Fallback Budget은 월 $100로 시작합니다. 이미 한도를 설정했다면 그 한도가 유지됩니다. 한도와 기간을 변경하거나, **Soft Limit**으로 전환하거나, 동결할 수 있지만 삭제할 수는 없습니다.

다른 예산은 이 지출을 Fallback Budget에서 덜어주지 않습니다. 프로젝트가 없는 호출이나 자체 예산이 없는 프로젝트의 호출은 Fallback Budget과 이를 포괄하는 모든 조직 전체, 라이선스 키, 액세스 그룹 예산에 집계되며, 그중 어느 것이든 호출을 중지시킬 수 있습니다. 따라서 조직이 프로젝트에 예산을 책정하지 않으면 조직 전체 상한에 여유가 있더라도 Fallback Budget이 해당 작업을 제한합니다. 이를 방지하려면 프로젝트에 자체 예산을 부여하거나 Fallback Budget의 한도를 올리세요.

### 예산 생성 {: #creating-a-budget }

**+ Create Budget**을 클릭합니다.

![Comp 액세스 그룹에 대해 월 $7,000 예산을 입력한 Create New Budget 대화상자](../assets/img/enterprise/admin_dashboard-create_budget.png)

- **Scope Type**을 선택한 다음 포괄할 프로젝트, 라이선스 키 또는 액세스 그룹을 선택합니다. **Organization** 예산은 선택할 항목이 없으며 모든 지출을 포괄합니다. 스코프는 나중에 변경할 수 없습니다.
- **Name**: 예산이 테이블과 아티스트에게 표시되는 중지 메시지에 나타나는 이름. 기본값은 스코프의 이름입니다.
- **Set Budget Limit**: 기간에 대한 한도(달러 단위).
- **Freeze Budget Limit**: [예산 동결](#freezing-a-budget)을 참조하세요.
- **Limit Enforcement**:
    - **Hard Limit**: 한도를 초과하게 되는 호출은 실행되지 않습니다.
    - **Soft Limit**: 한도를 넘어도 호출이 계속 실행되며 행에는 한도에 도달했음이 표시됩니다. 누구도 중지시키지 않고 지출을 모니터링할 때 사용합니다.
- **Period**: **Daily**, **Weekly**, **Monthly**, **Yearly**, **Lifetime**. 기간은 UTC 자정에 달력 기준으로 시작하며 주는 월요일에 시작합니다. Lifetime 예산은 초기화되지 않습니다.
- **Alert Thresholds**: 한도의 75%에서 100% 사이에서 조직 소유자에게 이메일을 보낼 비율. 100%에서도 이메일이 전송됩니다(아래 참조).

#### 알림 임계값 (Alert Thresholds) {: #alert-thresholds }

예산의 알림 임계값은 **Spent** 열에 표시됩니다. 막대에는 임계값 위치에 표시선이 있으며 지출이 임계값을 넘으면 주황색(amber)으로 바뀌고 비율 옆에 종 아이콘이 나타납니다. 종 아이콘 위에 마우스를 올리면 "Spend has passed this budget's 90% alert threshold."와 같이 임계값을 확인할 수 있습니다. 임계값이 둘 이상인 예산은 가장 낮은 값을 사용합니다. 100%에서는 막대 전체가 빨간색으로 바뀌고 종 아이콘이 사라집니다. **Past alert threshold** 칩과 **Budgets Past Alert Threshold** 카드에는 종 아이콘이 표시된 예산이 나열됩니다.

![알림 임계값을 넘은 예산: 표시선 이후 막대가 주황색으로 바뀌고 종 아이콘이 나타남](../assets/img/enterprise/admin_dashboard-alert_threshold.png)

예산이 임계값을 넘으면 조직 소유자에게 이메일이 전송됩니다. 한도를 낮추는 등 편집으로 인해 이미 임계값을 넘은 상태가 된 예산도 포함됩니다. 또한 모든 예산은 선택한 임계값이나 한도의 Hard/Soft 여부와 관계없이 100%에서 이메일을 보내며, 호출을 거부한 **Hard Limit** 예산은 아직 전송되지 않았다면 100% 이메일을 보냅니다. 같은 시점에 넘은 임계값은 가장 높은 값에 대해 이메일 한 통만 전송되며, 기간 중 나중에 넘은 임계값은 이메일을 한 통 더 보냅니다. 한도를 임계값 위로 다시 올리면 해당 임계값이 초기화되므로 다시 넘으면 새 이메일이 전송됩니다.

!!! note "알림 이메일 수신자"

    알림 이메일은 조직의 소유자, 즉 조직을 생성한 계정에만 전송됩니다. 다른 사람에게 보내거나 예산별로 설정할 수 없습니다.

### 예산 동결 (Freezing a budget) {: #freezing-a-budget }

예산을 동결하면 남은 한도와 관계없이 그 아래의 모든 작업이 즉시 중지됩니다. 쇼를 보류하거나 걷잡을 수 없는 지출을 막을 때 사용합니다. 행의 **⋮** 메뉴에서 **Freeze**를 선택하거나, 예산을 생성 또는 편집할 때 **Freeze Budget Limit**을 선택합니다. 행이 흐리게 표시되고 **Frozen** 배지가 나타납니다. **Unfreeze**를 선택하면 다시 작업이 허용되며 한도와 지출은 변경되지 않습니다.

![Frozen 배지와 함께 흐리게 표시된 동결된 시퀀스 예산](../assets/img/enterprise/admin_dashboard-frozen_budget.png)

### 예산에 집계되는 항목 {: #what-counts-toward-a-budget }

모든 예산은 두 종류의 호출을 집계합니다:

- 조직의 **Griptape 크레딧**으로 결제한 호출.
- 조직 자체 제공자 API 키를 사용하여 Griptape Cloud를 통과하는 호출.

자체 키를 사용한 호출은 크레딧을 사용한 것과 동일하게 해당 모델에 대한 Griptape의 가격으로 평가되므로, 제공자 자체 청구서가 시사하는 것보다 예산을 더 빠르게 소진합니다. Griptape가 가격을 정하지 않은 모델에 대한 자체 키 호출은 $0으로 집계됩니다. **Hard Limit** 예산이나 동결된 예산은 크레딧 호출을 중지시키는 것과 마찬가지로 자체 키 호출도 중지시킵니다.

Griptape Cloud를 거치지 않고 엔진에서 제공자로 직접 전송되는 호출은 집계되지 않습니다. 예산이 집계하는 대상을 변경하는 설정은 없습니다.

### 예산이 아티스트의 작업을 중지시킬 때 표시되는 내용 {: #what-artists-see-when-a-budget-stops-them }

예산이 호출을 거부하면 노드가 실패하고 실행이 그 지점에서 중지됩니다. 캔버스 상단에 **Run blocked** 표시줄이 나타나 해당 노드와 이를 중지시킨 모든 예산의 이름을 알려줍니다. 예:

> Budget stopped this run. 'Hero Plate Upscale' was blocked by the budget "Storm Approach". Contact your Griptape administrator.

예산이 응답을 중지시킬 때는 에이전트 채팅에도 비슷한 메시지가 표시됩니다. 거부된 호출에는 요금이 청구되지 않습니다. 작업을 계속하려면 예산의 한도를 올리거나, 동결을 해제하거나, 기간이 초기화될 때까지 기다리세요. 아티스트에게 표시되는 내용은 [워크플로우 실행](../guides/editor/running_workflows.md#when-a-budget-stops-a-run)과 [에이전트 가이드](../guides/agent/index.md#when-a-budget-stops-a-reply)를 참조하세요.

## 사용량 감사 (Usage Audit) {: #usage-audit }

!!! note "이용 가능한 플랜"

    **Usage Audit**은 Professional 및 Enterprise 플랜에 포함됩니다. 다른 플랜에서는 사이드바에 표시되지 않습니다.

**Usage Audit**은 조직의 크레딧이 어디에 사용되었는지 보여주므로, 어떤 쇼, 아티스트, 모델이 지출하고 있는지 확인하고 이에 맞춰 예산을 설정할 수 있습니다.

![Usage Audit 개요](../assets/img/enterprise/admin_dashboard-usage_audit.png)

### 날짜 선택 {: #choosing-the-dates }

페이지는 최근 30일로 열립니다. 다른 범위를 선택하려면 **Date Range** 카드의 버튼(페이지를 열었을 때는 **Last 30 days**로 표시됨)을 클릭합니다. 빠른 범위(**Last 1 day**, **Last 30 days**, **Last 90 days**, **This month**) 중 하나를 선택하면 즉시 적용되며, 직접 날짜를 설정한 후 **Apply**를 클릭할 수도 있습니다. 페이지의 모든 차트와 합계는 이 범위를 사용합니다.

![Usage Audit 날짜 범위 선택기](../assets/img/enterprise/admin_dashboard-usage_date_range.png)

### 탭 {: #the-tabs }

- **Overview**: 범위 내 총 지출, 프로젝트별, 라이선스 키별, 액세스 그룹별, 모델 제공자별 지출, 그리고 각 종류(이미지, 비디오, 3D, 텍스트)별 호출 수.
- **Projects**: 목록에서 프로젝트를 선택하여 시간에 따른 지출, 사용한 모델, 예산 대비 현황을 확인합니다. 목록은 프로젝트와 동일한 방식으로 중첩되며 예산의 알림 임계값을 넘은 프로젝트에는 경고 아이콘이 표시됩니다.
- **License Keys**: 라이선스 키별로 동일하게 제공됩니다.
- **Access Groups**: 액세스 그룹별로 동일하게 제공됩니다. 두 그룹에 속한 키는 양쪽에 모두 집계되므로 그룹 합계가 조직의 실제 지출보다 클 수 있습니다.
- **Per Model**: 모델 제공자별 지출과 각 제공자 내 모델별 지출.

![장편 영화의 지출과 예산을 보여주는 Projects 탭](../assets/img/enterprise/admin_dashboard-usage_audit_projects.png)

### 사용량 내보내기 {: #exporting-usage }

**Export**를 클릭하면 날짜 범위 내의 모든 지출 기록을 호출당 한 행씩 다운로드하여 자체 보고서에 사용할 수 있습니다.

![CSV 및 JSON Lines 형식이 있는 Export 메뉴](../assets/img/enterprise/admin_dashboard-usage_export.png)

- **Format**: 스프레드시트용 **CSV** 또는 스크립트용 **JSON Lines**.
- **Tags**: 열로 포함할 태그(예: `project`). 선택 해제하지 않으면 모두 포함됩니다.

파일에는 차트에서 제외되는 사용자 자체 제공자 계정의 호출과 거부된 호출이 포함됩니다. 파일은 서버에서 준비되므로 메뉴를 닫거나 페이지를 벗어나도 되며, 준비가 완료되면 알림으로 다운로드를 제공합니다.

## 권한 에디터 (Permission Editor) {: #permission-editor }

Permission Editor에서는 라이선스 키가 수행할 수 있는 작업을 결정하는 명명된 정책인 **권한 템플릿(permission templates)**을 작성합니다. 템플릿은 액세스 그룹에 할당되거나 개별 라이선스 키에 직접 할당됩니다. 키의 유효 권한은 할당된 모든 템플릿의 조합이며 명시적 거부(explicit deny)가 항상 허용보다 우선합니다.

![템플릿 목록과 템플릿 세부 패널이 있는 Permission Editor](../assets/img/enterprise/admin_dashboard-permission_editor.png)

### 템플릿 목록 {: #template-list }

왼쪽 패널에는 두 개의 탭으로 템플릿이 나열됩니다:

- **Admin**: 조직 관리자가 작성한 템플릿. 전체 편집 가능.
- **Griptape (read-only)**: Griptape이 작성하고 유지 관리하는 템플릿. 액세스 그룹이나 라이선스 키에 연결하고 내용을 감사할 수 있지만 수정할 수는 없습니다.

검색창으로 두 탭 모두 필터링할 수 있습니다. **+ Create Template**을 클릭하면 생성 대화상자가 열립니다.

### 템플릿 생성 {: #creating-a-template }

생성 대화상자에서 다음 항목을 설정합니다:

- **Template Name**
- **Authoring mode**:
    - **Permission Builder**: 아래 설명된 시각적 빌더로 권한을 구성합니다(권장 모드).
    - **Raw Cedar**: 생성 후 [Cedar](https://www.cedarpolicy.com/) 에디터에서 직접 정책을 작성합니다. 원시 Cedar 템플릿에는 시각적 빌더를 사용할 수 없습니다.
- **Scope** (빌더 모드 전용): **Studio-wide** 또는 **Project-scoped** (아래 참조).

![Create Permission Template 대화상자](../assets/img/enterprise/admin_dashboard-create_template.png)

### 권한 빌더 (Permission Builder) {: #the-permission-builder }

빌더 템플릿을 선택하면 상단부터 하단까지 구성된 세부 정보 패널이 열립니다:

#### 범위 (Scope) {: #scope }

템플릿은 다음 중 하나입니다:

- **Studio-wide**: 라이선스가 사용되는 모든 곳에서 스튜디오 전체에 적용됩니다.
- **Project-scoped**: 엔진의 특정 프로젝트 템플릿에 연결됩니다. 해당 문(statement)은 엔진이 그 프로젝트 또는 프로젝트 상위 계층에서 작업하는 동안에만 적용됩니다.

범위 행에서는 **Engine**도 선택합니다. 엔진을 연결하면 설치된 라이브러리, 프로젝트 템플릿, 모델, 모델 공급자를 포함하는 매니페스트를 불러옵니다. 이 매니페스트가 빌더의 선택기를 채우므로 리소스를 이름으로 선택할 수 있습니다. 프로젝트 범위 템플릿에는 엔진의 프로젝트 템플릿 중에서 **Linked project**도 필요합니다.

#### 기본 접근 자세 (Default access) {: #default-access }

명시적으로 구성하지 않은 항목에 대해 적용할 기본 보안 자세:

- **Exploration (Allow all)**: 기본적으로 모든 것이 허용되며 특정 항목을 거부합니다. R&D 및 룩뎁 작업에 적합합니다.
- **Production (Deny All)**: 기본적으로 모든 것이 거부되며 특정 항목을 허용합니다. 제작 중인 프로젝트를 위한 잠금 자세입니다.

나중에 자세를 변경하더라도 명시적인 권한별 설정값은 유지됩니다.

#### 할당 대상 (Assign to) {: #assign-to }

템플릿을 **액세스 그룹** 및/또는 개별 **라이선스 키**에 직접 연결합니다. 그룹을 통한 할당은 그룹 내 모든 키에 도달합니다.

#### 권한 목록 (Permissions) {: #permissions }

권한 목록은 카테고리별로 그룹화된 기능 카탈로그입니다. 각 행은 **Allow** 또는 **Deny**로 설정하거나 기본 자세를 따르도록 **Default**로 둘 수 있으며, 대부분의 행은 **특정 리소스로 범위를 지정**할 수 있습니다(예: 모든 라이브러리가 아닌 특정 라이브러리만 거부):

| 카테고리 | 기능 | 제어 내용 | 범위 지정 가능 대상 |
| --- | --- | --- | --- |
| **Libraries** | Use libraries | 노드 라이브러리 로드 | 특정 라이브러리 |
| **Libraries** | Use libraries by lifecycle stage | 특정 수명 주기 단계(`STABLE`, `BETA`, `ALPHA`, `LABS`, `DEPRECATED`)의 라이브러리 로드 | 수명 주기 단계 |
| **Nodes** | Use nodes by lifecycle stage | 특정 수명 주기 단계의 노드 사용 | 수명 주기 단계 |
| **Nodes** | Use nodes that run arbitrary code | 라이브러리 선언에서 임의의 Python을 실행하도록 표시된 노드 | 범위 지정 불가 |
| **Projects** | Use projects | 프로젝트 로드 및 활성화 | 특정 프로젝트 |
| **Models** | Use model providers | 공급자 아래의 모든 모델. 거부된 모델은 선택기에서 필터링되고 호출이 차단됨(노드 생성은 가능) | 특정 공급자 |
| **Models** | Use model families | 특정 제품군(예: Claude 4, GPT-4)의 모델. 공급자와 동일한 필터링 및 차단 적용 | 특정 제품군 |
| **Models** | Use specific models | ID별 개별 모델. 동일한 필터링 및 차단 적용 | 특정 모델 |
| **Video** | Use video codecs | 코덱별 비디오 읽기 및 쓰기(예: `h264`, `hevc`, `prores`) | 특정 코덱 |
| **Provenance** | Record image provenance, Record video provenance, Record audio provenance | 저장된 각 이미지, 비디오 또는 오디오 파일이 생성 방식에 대해 기록하는 내용. 이 행들에는 고유한 선택지가 있습니다([프로비넌스](#provenance) 참조). | 범위 지정 불가 |

동일한 라이선스 키에 적용되는 다른 템플릿이나 액세스 그룹과 설정이 충돌하는 경우 충돌하는 템플릿과 키 이름을 표시하는 경고가 해당 행에 나타납니다. 예를 들어 이 템플릿에서는 허용하지만 할당된 그룹 템플릿에서는 거부하는 기능이 있을 수 있습니다. 거부(Deny)가 항상 허용보다 우선합니다.

![기본 자세, 할당 및 권한 목록을 보여주는 빌더 템플릿](../assets/img/enterprise/admin_dashboard-permission_builder.png)

#### 프로비넌스 (Provenance) {: #provenance }

!!! note "포함된 플랜 안내"

    **Provenance** 행은 권한 템플릿을 생성하고 편집할 수 있는 Enterprise 플랜용입니다. Professional에도 [아티팩트 프로비넌스](../guides/provenance.md)가 포함되어 있지만, **Manage Projects**의 **Provenance** 카드에서 프로젝트별로 설정합니다([프로비넌스](../guides/projects/gui_guide.md#provenance) 참조).

[아티팩트 프로비넌스](../guides/provenance.md)가 포함된 플랜에서는 노드가 Griptape Nodes를 통해 저장하는 각 아티팩트에 대해 기본적으로 전체 워크플로우를 담는 프로비넌스 레코드가 생성됩니다. 현재는 이미지, 비디오 및 오디오가 대상입니다([레코드가 기록되는 대상](../guides/provenance.md#what-gets-a-record) 참조). **Provenance** 행을 사용하면 더 적은 정보를 기록하도록 설정할 수 있습니다. 파일 종류마다 하나의 행(**Record image provenance**, **Record video provenance**, **Record audio provenance**)이 있으며 각각 세 가지 선택지가 있습니다:

- **Full workflow:** 각 파일을 만든 노드와 그 설정, 원본 파일들, 그리고 전체 워크플로우를 기록합니다. 플랜과 프로젝트가 설정한 대로 레코드를 유지하며 템플릿에는 아무것도 추가하지 않습니다.
- **Producing node only:** 노드, 설정, 원본 파일들은 기록하지만 워크플로우는 제외합니다.
- **Off:** 이 종류의 파일에 대해서는 아무것도 기록하지 않습니다.

![이미지 프로비넌스는 Producing node only로, 비디오 및 오디오는 Full workflow로 설정된 Provenance 카테고리](../assets/img/enterprise/admin_dashboard-permission_editor-provenance.png)

이 행들은 **Full workflow**에서 시작하며 수준을 낮추기만 할 수 있습니다:

- **허용(Allow)은 없습니다.** 프로비넌스는 플랜과 함께 제공되며, 프로비넌스가 포함되지 않은 플랜에서는 어떤 템플릿으로도 이를 켤 수 없습니다.
- **Production (Deny All)은 이를 끄지 않습니다.** **Production (Deny All)**로 설정된 템플릿도 플랜이 설정한 대로 프로비넌스를 유지합니다. 기록을 중단하려면 행을 **Off**로 설정하세요.
- **제한은 누적됩니다.** 여러 템플릿이 동일한 라이선스 키에 적용되는 경우 각 파일 종류에 대해 가장 낮은 선택지가 우선합니다. 한 템플릿에서 **Producing node only**이고 다른 템플릿에서 **Off**이면 **Off**가 됩니다.
- **프로젝트에서는 이를 변경할 수 없습니다.** 어느 행이든 **Full workflow**보다 낮게 설정되면 프로젝트 자체의 [프로비넌스 설정](../guides/projects/customization.md#provenance-settings)은 무시되고 모든 파일 종류가 **Full workflow**에서 시작합니다. 0.x 템플릿을 사용하는 프로젝트처럼 레코드를 저장할 위치가 없는 프로젝트는 레코드가 필요한 파일을 저장할 수 없게 됩니다. 모든 행이 **Full workflow**인 경우에는 템플릿이 아무것도 추가하지 않으며 각 프로젝트의 설정이 적용됩니다.

세 행을 모두 **Off**로 설정하면 프로비넌스 레코드 기록이 중단됩니다. **Project-scoped**(프로젝트 범위) 템플릿은 엔진이 해당 프로젝트 또는 이를 상속받는 프로젝트에서 작업하는 동안에만 프로비넌스를 제한합니다. 이 경우에도 모든 프로젝트의 자체 설정은 무시되므로, 범위 밖의 프로젝트는 **Full workflow**로 기록합니다.

레코드가 제한된 저장 작업도 파일 자체는 정상적으로 저장합니다. 레코드만 더 작아지거나 생략됩니다.

#### 컴파일된 Cedar 정책 {: #compiled-cedar }

빌더는 선택 사항을 [Cedar](https://www.cedarpolicy.com/) 정책 문으로 컴파일합니다. Griptape Nodes는 인가 검사 지점에서 이 문을 평가합니다. **Compiled Cedar Policy** 섹션은 기본적으로 접혀 있으며 마지막 저장 시점의 Cedar를 보여줍니다. 자세한 내용은 [Cedar 정책](cedar_policies.md)을 참조하세요.

### 원시 Cedar 템플릿 (Raw Cedar) {: #raw-cedar-templates }

**Raw Cedar** 모드로 생성된 템플릿은 빌더를 건너뛰고 구문 유효성 검사가 포함된 Cedar 에디터를 표시합니다(구문 오류가 있는 템플릿은 저장할 수 없음). 이 검증은 액션이나 속성 이름을 엔진의 Cedar 스키마와 대조하지 않으므로 해당 이름을 주의 깊게 검토하세요. 에디터 상단의 읽기 전용 문 요약이 문별로 정책을 분석하여 보여주며 동일한 **Assign to** 컨트롤이 적용됩니다. 새 원시 템플릿은 빌더의 Exploration 기본값과 마찬가지로 `permit(principal, action, resource);`(모두 허용)으로 시작합니다.

권한 카탈로그에서 필요한 규칙을 다루지 않을 때 원시 템플릿을 작성하세요. [Cedar 정책](cedar_policies.md)에는 검사 지점, 리소스 속성, 문이 일치할 수 있는 컨텍스트 정보가 예제와 함께 설명되어 있습니다.

### Griptape 관리형 템플릿 {: #griptape-managed-templates }

**Griptape (read-only)** 탭에서 템플릿을 선택하면 설명, 부여하는 권한의 문별 분석, 전체 Cedar 소스코드가 포함된 읽기 전용 상세 뷰가 표시됩니다. 관리형 템플릿은 편집하거나 삭제할 수 없으며 액세스 그룹 및 라이선스 키에 연결하거나 연결 해제하는 것만 가능합니다.

## 전체적인 배포 흐름 {: #how-it-fits-together }

일반적인 배포 절차는 다음과 같습니다:

1. Permission Editor에서 **권한 템플릿 생성**: 예를 들어 R&D용 "Exploration" 템플릿과 승인된 라이브러리 및 모델 공급자만 허용하는 잠금형 "Production" 템플릿을 생성합니다.
2. 각 팀이나 프로젝트별로 **액세스 그룹 생성** 후 각 그룹에 적절한 템플릿을 할당합니다.
3. 각 키를 적절한 액세스 그룹에 추가하면서 **사용자당 라이선스 키 생성** 후 각 사용자에게 토큰을 전달합니다.
4. 사용자는 데스크톱 앱에 토큰을 붙여넣어(온프레미스 배포의 경우 [Admin Server](admin_server.md) 지정) 좌석을 **활성화**합니다. 라이선스 활성화 사용자는 에디터만 이용할 수 있으며 Admin Dashboard는 표시되지 않습니다.
5. License Keys 섹션에서 좌석을 모니터링 및 관리합니다: 활성 **세션** 확인, 정체된 세션 **해제**, 분실된 토큰 **재발급**, 퇴사자 발생 시 키 **해지**.
6. 플랜에 포함된 경우 [Spend & Budgets](#spend-budgets)에서 각 쇼, 키 또는 부서별로 **예산을 설정**하고, [Usage Audit](#usage-audit)에서 크레딧이 어디에 사용되는지 확인합니다.
