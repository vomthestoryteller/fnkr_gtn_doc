# 직접 프로바이더 호출의 예산 (Budgets for Direct Provider Calls) {: #budgets-for-direct-provider-calls }

Griptape Cloud는 Griptape 프록시를 거치는 모든 호출에 지출 예산을 적용합니다. 모델 프로바이더를 직접 호출하는 노드, 예를 들어 사용자의 OpenAI 또는 Anthropic 키를 쓰는 노드는 프록시를 우회하므로 Cloud가 그 호출을 볼 수 없습니다. 다음 두 요청을 사용하면 이런 노드도 예산에 참여할 수 있습니다.

- `BudgetAccessRequest`는 호출 **전에** 보내며, 호출이 열려 있는 프로젝트의 예산 범위 안에 들어가는지 Cloud에 묻습니다.
- `ReportUsageRequest`는 호출 **후에** 보내며, 호출 비용을 Cloud에 알려 예산에 반영하고 사용량 감사(usage auditing)에 표시되게 합니다.

엔진이 두 요청에 프로젝트, 워크플로우, 엔진, 세션 정보를 자동으로 추가합니다. 두 요청 모두에 `gpt-5-nano`처럼 프로바이더 고유의 모델 이름을 보내세요. 그러면 거부된 호출과 그 호출이 썼을 비용이 사용량 감사에서 같은 모델 아래에 묶입니다. `node_type`에는 노드의 클래스 이름을 전달하세요. `node_id`는 불투명한 ID용입니다. 사용자가 직접 입력하며 공유를 원하지 않을 수 있는 노드 이름은 절대 전달하지 마세요.

## 호출 전: `BudgetAccessRequest` {: #before-the-call-budgetaccessrequest }

```python
from griptape_nodes.retained_mode.events.budget_events import (
    BudgetAccessRequest,
    BudgetAccessResultFailure,
)
from griptape_nodes.retained_mode.griptape_nodes import GriptapeNodes

check = await GriptapeNodes.ahandle_request(
    BudgetAccessRequest(
        model="gpt-5-nano",
        estimated_cost_micro_usd=40_000,
        node_type=type(self).__name__,
    )
)
if isinstance(check, BudgetAccessResultFailure):
    raise check.exception
```

- `aprocess()`에서는 위와 같이 `await GriptapeNodes.ahandle_request(...)`를 사용하세요. 그러면 확인이 Griptape Cloud를 기다리는 동안에도 엔진이 계속 실행됩니다. 동기 `process()`에서는 대신 `GriptapeNodes.handle_request(...)`를 호출하세요.
- 두 요청은 `process()` 또는 `aprocess()`에서, 혹은 이들이 호출하는 코드에서 보내세요. 직접 시작한 스레드나 스레드 풀은 노드가 어느 워크플로우에 있는지 알지 못하므로, 요청에 워크플로우가 지정되지 않고 노드의 워크플로우 태그도 붙지 않습니다. 그런 곳에서는 대신 `self.workflow.handle_request(...)`로 보내세요.
- **실패**는 예산이 호출을 거부했다는 뜻입니다. 호출하지 마세요. `check.exception`을 raise하세요. 실행이 중단되며, 노드 이름과 거부한 모든 예산을 알리는 메시지가 표시되고 편집기에는 "Run blocked" 막대가 나타납니다.
- **성공**은 진행해도 된다는 뜻입니다. Cloud에 연결할 수 없거나 Griptape Cloud 자격 증명이 설정되지 않은 경우 `checked`는 `False`이며, 이때도 호출은 허용됩니다. 네트워크 문제로 작업이 멈춰서는 안 됩니다.
- `estimated_cost_micro_usd`는 선택 사항입니다. 이 값이 없으면 남은 여유가 전혀 없는 예산만 호출을 거부합니다.

## 호출 후: `ReportUsageRequest` {: #after-the-call-reportusagerequest }

프로바이더가 반환한 토큰 수를 보고하세요. 가격 계산은 Griptape Cloud가 하므로 노드에 가격표가 필요 없습니다.

```python
from griptape_nodes.retained_mode.events.budget_events import ReportUsageRequest

await GriptapeNodes.ahandle_request(
    ReportUsageRequest(
        input_tokens=1_000,
        output_tokens=500,
        cache_read_tokens=900,
        provider="openai",
        model="gpt-5-nano",
        activity_type="chat_completion",
        node_type=type(self).__name__,
        correlation_id=check.correlation_id,
    )
)
```

- `input_tokens`는 캐시된 토큰을 포함한 프롬프트 토큰의 **총합**입니다. `cache_read_tokens`는 그중 캐시된 몫이고, `cache_write_tokens`는 캐시에 기록된 토큰입니다. 프로바이더가 보고하지 않으면 둘 중 해당하는 것을 생략하세요. 프로바이더마다 총합을 보고하는 방식이 다릅니다.

    | 프로바이더         | `input_tokens`                                                             | `cache_read_tokens`                   | `cache_write_tokens`                       |
    | ------------------ | -------------------------------------------------------------------------- | ------------------------------------- | ------------------------------------------ |
    | OpenAI             | `prompt_tokens`                                                            | `prompt_tokens_details.cached_tokens` | `prompt_tokens_details.cache_write_tokens` |
    | Anthropic          | `input_tokens` + `cache_read_input_tokens` + `cache_creation_input_tokens` | `cache_read_input_tokens`             | `cache_creation_input_tokens`              |
    | Bedrock (Converse) | `inputTokens` + `cacheReadInputTokens` + `cacheWriteInputTokens`           | `cacheReadInputTokens`                | `cacheWriteInputTokens`                    |

    Anthropic과 Bedrock은 입력 수에서 캐시된 토큰을 제외합니다. 따라서 이들의 입력 수만 전달하면 너무 적게 보고되며, 캐시 수가 입력 수를 초과하는 보고서는 Griptape Cloud가 거부합니다.

- 호출에 오디오 입력이 포함되었다면 `input_audio_tokens`도 함께 보내세요. 이는 `input_tokens` 중 오디오가 차지하는 몫이며 캐시된 오디오를 포함합니다. 또한 `cache_audio_read_tokens`, 즉 그 오디오 중 캐시된 몫도 보내세요. 캐시된 오디오는 `cache_read_tokens`에도 포함됩니다. OpenAI는 입력 오디오를 `prompt_tokens_details.audio_tokens`로 보고합니다. 오디오가 없는 호출에서는 둘 다 생략하세요.

- 노드가 pydantic-ai로 모델을 실행한다면 `RunUsage` 수치를 오디오까지 그대로 전달하세요. `RunUsage.input_tokens`는 이미 모든 프로바이더에서 총합이며, `input_audio_tokens`와 `cache_audio_read_tokens`도 같은 규칙을 따릅니다.

- 토큰 수와 함께 `model`은 필수입니다. Griptape Cloud가 모델별로 가격을 계산하기 때문입니다. 확인 요청에서 쓴 것과 같은 프로바이더 모델 이름을 보내세요.

- 토큰 수는 채팅 완성(chat completion)으로 가격이 계산됩니다. 채팅 호출에서는 `activity_type`을 생략하거나 `chat_completion`으로 설정하세요. 다른 종류의 호출에는 대신 `declared_cost_micro_usd`를 보내세요.

- 노드가 비용은 알지만 토큰 수는 없다면 대신 `declared_cost_micro_usd`(미국 달러의 100만분의 1 단위)를 보내세요. 둘 중 하나만 보내고 둘 다 보내지는 마세요.

- 보고는 백그라운드로 전송되며 즉시 반환됩니다. 잠시 재시도한 뒤 포기하며, 엔진 로그에 한 줄을 남깁니다.

- **보고 때문에 노드를 실패시키지 마세요.** 결과는 무시하세요. 토큰 수도 선언 비용도 없거나 둘 다 있는 보고는 사유와 함께 실패로 반환됩니다. 모델이나 캐시 수 같은 나머지는 Griptape Cloud가 검증하며, 거부된 보고는 로그에 기록되고 폐기됩니다. 어느 경우든 노드는 계속 진행합니다.

- 확인 요청의 성공 결과에서 받은 `correlation_id`를 전달하면 Cloud가 확인과 보고를 짝지을 수 있습니다.
