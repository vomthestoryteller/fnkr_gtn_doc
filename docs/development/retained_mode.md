# Griptape Nodes Retained Mode 스크립팅

"Retained Mode"는 Griptape Nodes와 상호작용하기 위한 Python 스크립팅 인터페이스를 제공합니다. 이를 통해 사용자는 단순화된 Python API로 노드, 파라미터, 연결, 플로우를 생성, 수정, 관리할 수 있습니다.

> **참고:** RetainedMode의 실제 임포트 명령은 다음과 같습니다.
>
> ```python
> from griptape_nodes.retained_mode import RetainedMode as cmd
> ```
>
> 다만 편의를 위해 GUI의 스크립트 에디터에서는 이 임포트가 이미 자동으로 되어 있으므로 `cmd.`를 바로 사용할 수 있습니다.

## 스크립트 작업 방식 (Working with Scripts) {: #working-with-scripts }

스크립트를 개발하고 실행하는 주요 방법은 두 가지입니다.

1. **스크립트 에디터 사용 (Using the Script Editor)** - Griptape Nodes 스크립트 에디터에서 직접 스크립트를 작성하고 즉시 실행하여 플로우를 수정하거나 제어합니다.
1. **외부 스크립트 임포트 (Importing External Scripts)** - 재사용할 스크립트 모듈을 외부 파일에 보관하고, 스크립트 에디터에서 Python의 import 시스템으로 임포트한 뒤 임포트한 기능을 실행합니다.

스크립트 에디터는 모든 스크립팅 작업의 주된 진입점입니다.

스크립트는 반복 작업을 자동화할 때 유용합니다. 예를 들어 속성과 연결을 포함해 노드를 복제하거나, 노드 값을 내보내 다른 플로우로 가져오거나, 미리 정의한 노드와 연결로 전체 플로우를 프로그래밍 방식으로 생성하거나, 루프로 많은 노드에 일괄 작업을 수행할 수 있습니다. 또한 Retained Mode를 다른 Python 라이브러리(pandas, numpy, requests 등)와 함께 사용하여 스크립트로 할 수 있는 일을 확장할 수 있습니다.

이 페이지의 나머지 부분은 API 레퍼런스입니다. 플로우 관리, 노드 작업, 파라미터 관리, 연결, 플로우 실행을 다룹니다.

## 플로우 작업 (Flow Operations) {: #flow-operations }

### create_flow

Griptape 시스템 내에 새 플로우를 생성합니다.

```python
cmd.create_flow(flow_name=None, parent_flow_name=None)
```

#### 인수 (Arguments) {: #arguments }

| 이름               | 인수 유형 | 필수 여부 |
| ---------------- | :---: | :---: |
| flow_name        | string | ⚪ |
| parent_flow_name | string | ⚪ |

#### 반환값 (Return Value) {: #return-value }

플로우 생성 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description }

지정한 이름으로 새 플로우를 생성합니다. parent_flow_name을 지정하면 새 플로우는 해당 상위 플로우의 하위 플로우로 생성됩니다.

______________________________________________________________________

### delete_flow

```python
cmd.delete_flow(flow_name)
```

기존 플로우를 삭제합니다.

#### 인수 (Arguments) {: #arguments_1 }

| 이름        | 인수 유형 | 필수 여부 |
| --------- | :---: | :---: |
| flow_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_1 }

플로우 삭제 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_1 }

지정한 플로우를 시스템에서 제거합니다.

______________________________________________________________________

### get_flows

```python
cmd.get_flows(parent_flow_name=None)
```

상위 플로우 안의 모든 플로우를 나열합니다.

#### 인수 (Arguments) {: #arguments_2 }

| 이름               | 인수 유형 | 필수 여부 |
| ---------------- | :---: | :---: |
| parent_flow_name | string | ⚪ |

#### 반환값 (Return Value) {: #return-value_2 }

플로우 목록을 담은 ResultPayload 객체

#### 설명 (Description) {: #description_2 }

지정한 상위 플로우 안의 모든 플로우를 반환합니다. parent_flow_name을 지정하지 않으면 모든 최상위 플로우를 반환합니다.

______________________________________________________________________

### get_nodes_in_flow

```python
cmd.get_nodes_in_flow(flow_name, node_types=None)
```

플로우 안의 모든 노드를 나열하며, Python 클래스 이름으로 선택적 필터링을 할 수 있습니다.

#### 인수 (Arguments) {: #arguments_3 }

| 이름         | 인수 유형 | 필수 여부 |
| ---------- | :---: | :---: |
| flow_name  | string | 🟢 |
| node_types | list[string] \| None | 🔴 |

#### 반환값 (Return Value) {: #return-value_3 }

노드 이름 목록을 담은 ResultPayload 객체

#### 설명 (Description) {: #description_3 }

지정한 플로우 안의 모든 노드를 반환합니다. `node_types`를 지정하면 Python 클래스 이름이 항목 중 하나와 일치하는 노드만 반환합니다(예: `["StartFlow", "Agent"]`).
`node_types`를 생략하거나 `None`을 전달하면 모든 노드를 반환합니다.

______________________________________________________________________

### run_flow

```python
cmd.run_flow(flow_name)
```

플로우를 실행합니다.

#### 인수 (Arguments) {: #arguments_4 }

| 이름        | 인수 유형 | 필수 여부 |
| --------- | :---: | :---: |
| flow_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_4 }

플로우 실행 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_4 }

지정한 플로우의 실행을 시작합니다.

______________________________________________________________________

### reset_flow

```python
cmd.reset_flow(flow_name)
```

플로우를 초기 상태로 재설정합니다.

#### 인수 (Arguments) {: #arguments_5 }

| 이름        | 인수 유형 | 필수 여부 |
| --------- | :---: | :---: |
| flow_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_5 }

플로우 재설정 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_5 }

플로우의 모든 노드를 해제(unresolve)하여 초기 상태로 되돌립니다.

______________________________________________________________________

### get_flow_state

```python
cmd.get_flow_state(flow_name)
```

플로우의 현재 상태를 반환합니다.

#### 인수 (Arguments) {: #arguments_6 }

| 이름        | 인수 유형 | 필수 여부 |
| --------- | :---: | :---: |
| flow_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_6 }

플로우 상태 정보를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_6 }

지정한 플로우의 현재 실행 상태를 가져옵니다.

______________________________________________________________________

### cancel_flow

```python
cmd.cancel_flow(flow_name)
```

플로우의 실행을 취소합니다.

#### 인수 (Arguments) {: #arguments_7 }

| 이름        | 인수 유형 | 필수 여부 |
| --------- | :---: | :---: |
| flow_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_7 }

플로우 취소 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_7 }

지정한 플로우의 실행을 중지합니다.

______________________________________________________________________

### single_step

```python
cmd.single_step(flow_name)
```

플로우에서 노드 단계를 하나만 실행합니다.

#### 인수 (Arguments) {: #arguments_8 }

| 이름        | 인수 유형 | 필수 여부 |
| --------- | :---: | :---: |
| flow_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_8 }

단계 실행 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_8 }

지정한 플로우에서 노드를 하나만 실행합니다.

______________________________________________________________________

### single_execution_step

```python
cmd.single_execution_step(flow_name)
```

플로우에서 실행 단계를 하나만 실행합니다.

#### 인수 (Arguments) {: #arguments_9 }

| 이름        | 인수 유형 | 필수 여부 |
| --------- | :---: | :---: |
| flow_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_9 }

실행 단계 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_9 }

지정한 플로우에서 실행 단계를 하나만 실행합니다.

______________________________________________________________________

### continue_flow

```python
cmd.continue_flow(flow_name)
```

일시 중지된 플로우의 실행을 계속합니다.

#### 인수 (Arguments) {: #arguments_10 }

| 이름        | 인수 유형 | 필수 여부 |
| --------- | :---: | :---: |
| flow_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_10 }

플로우 계속 실행 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_10 }

이전에 일시 중지된 플로우의 실행을 계속합니다.

## 노드 작업 (Node Operations) {: #node-operations }

### create_node

```python
cmd.create_node(node_type, specific_library_name=None, node_name=None, parent_flow_name=None, metadata=None)
```

새 노드를 생성합니다.

#### 인수 (Arguments) {: #arguments_11 }

| 이름                    | 인수 유형 | 필수 여부 |
| --------------------- | :---: | :---: |
| node_type             | string | 🟢 |
| specific_library_name | string | ⚪ |
| node_name             | string | ⚪ |
| parent_flow_name      | string | ⚪ |
| metadata              | dict | ⚪ |

#### 반환값 (Return Value) {: #return-value_11 }

노드 이름 또는 노드 생성 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_11 }

지정한 유형의 새 노드를 생성합니다. 선택 파라미터로 라이브러리, 노드 이름, 상위 플로우, 메타데이터를 지정할 수 있습니다.

______________________________________________________________________

### delete_node

```python
cmd.delete_node(node_name)
```

기존 노드를 삭제합니다.

#### 인수 (Arguments) {: #arguments_12 }

| 이름        | 인수 유형 | 필수 여부 |
| --------- | :---: | :---: |
| node_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_12 }

노드 삭제 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_12 }

지정한 노드를 시스템에서 제거합니다.

______________________________________________________________________

### run_node

```python
cmd.run_node(node_name)
```

노드 하나를 실행합니다.

#### 인수 (Arguments) {: #arguments_13 }

| 이름        | 인수 유형 | 필수 여부 |
| --------- | :---: | :---: |
| node_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_13 }

노드 실행 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_13 }

지정한 노드를 해석(resolve)하고 실행합니다.

______________________________________________________________________

### get_resolution_state_for_node

```python
cmd.get_resolution_state_for_node(node_name)
```

노드의 해석 상태를 반환합니다.

#### 인수 (Arguments) {: #arguments_14 }

| 이름        | 인수 유형 | 필수 여부 |
| --------- | :---: | :---: |
| node_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_14 }

노드 해석 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_14 }

지정한 노드의 현재 해석 상태를 가져옵니다.

______________________________________________________________________

### get_metadata_for_node

```python
cmd.get_metadata_for_node(node_name)
```

노드의 메타데이터를 반환합니다.

#### 인수 (Arguments) {: #arguments_15 }

| 이름        | 인수 유형 | 필수 여부 |
| --------- | :---: | :---: |
| node_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_15 }

노드 메타데이터를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_15 }

지정한 노드에 연결된 메타데이터를 가져옵니다.

______________________________________________________________________

### set_metadata_for_node

```python
cmd.set_metadata_for_node(node_name, metadata)
```

노드의 메타데이터를 설정합니다.

#### 인수 (Arguments) {: #arguments_16 }

| 이름        | 인수 유형 | 필수 여부 |
| --------- | :---: | :---: |
| node_name | string | 🟢 |
| metadata  | dict | 🟢 |

#### 반환값 (Return Value) {: #return-value_16 }

메타데이터 업데이트 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_16 }

지정한 노드의 메타데이터를 설정합니다.

______________________________________________________________________

### exists

```python
cmd.exists(node)
```

노드가 존재하는지 확인합니다.

#### 인수 (Arguments) {: #arguments_17 }

| 이름   | 인수 유형 | 필수 여부 |
| ---- | :---: | :---: |
| node | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_17 }

노드 존재 여부를 나타내는 불리언 값

#### 설명 (Description) {: #description_17 }

지정한 노드가 존재하면 True, 존재하지 않으면 False를 반환합니다.

______________________________________________________________________

### ls

```python
cmd.ls(**kwargs)
```

시스템의 객체를 나열합니다.

#### 인수 (Arguments) {: #arguments_18 }

| 이름         | 인수 유형 | 필수 여부 |
| ---------- | :---: | :---: |
| \*\*kwargs | dict | ⚪ |

#### 반환값 (Return Value) {: #return-value_18 }

필터 조건과 일치하는 객체 이름 목록

#### 설명 (Description) {: #description_18 }

시스템의 객체를 나열하며, 제공한 조건으로 필터링할 수 있습니다.

## 파라미터 작업 (Parameter Operations) {: #parameter-operations }

### list_params

```python
cmd.list_params(node)
```

노드의 모든 파라미터를 나열합니다.

#### 인수 (Arguments) {: #arguments_19 }

| 이름   | 인수 유형 | 필수 여부 |
| ---- | :---: | :---: |
| node | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_19 }

파라미터 이름 목록

#### 설명 (Description) {: #description_19 }

지정한 노드의 모든 파라미터 목록을 반환합니다.

______________________________________________________________________

### add_param

```python
cmd.add_param(
    node_name,
    parameter_name,
    default_value,
    tooltip,
    type=None,
    input_types=None,
    output_type=None,
    edit=False,
    tooltip_as_input=None,
    tooltip_as_property=None,
    tooltip_as_output=None,
    ui_options=None,
    mode_allowed_input=True,
    mode_allowed_property=True,
    mode_allowed_output=True,
    **kwargs,
)
```

노드에 파라미터를 추가합니다.

#### 인수 (Arguments) {: #arguments_20 }

| 이름                    | 인수 유형 | 필수 여부 |
| --------------------- | :---: | :---: |
| node_name             | string | 🟢 |
| parameter_name        | string | 🟢 |
| default_value         | any | 🟢 |
| tooltip               | string or list | 🟢 |
| type                  | string | ⚪ |
| input_types           | list of strings | ⚪ |
| output_type           | string | ⚪ |
| edit                  | boolean | ⚪ |
| tooltip_as_input      | string or list | ⚪ |
| tooltip_as_property   | string or list | ⚪ |
| tooltip_as_output     | string or list | ⚪ |
| ui_options            | ParameterUIOptions | ⚪ |
| mode_allowed_input    | boolean | ⚪ |
| mode_allowed_property | boolean | ⚪ |
| mode_allowed_output   | boolean | ⚪ |

#### 반환값 (Return Value) {: #return-value_20 }

파라미터 추가 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_20 }

지정한 구성으로 지정한 노드에 파라미터를 추가합니다. edit=True이면 새로 추가하는 대신 기존 파라미터를 수정합니다.

______________________________________________________________________

### del_param

```python
cmd.del_param(node_name, parameter_name)
```

노드에서 파라미터를 제거합니다.

#### 인수 (Arguments) {: #arguments_21 }

| 이름             | 인수 유형 | 필수 여부 |
| -------------- | :---: | :---: |
| node_name      | string | 🟢 |
| parameter_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_21 }

파라미터 제거 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_21 }

지정한 파라미터를 노드에서 제거합니다.

______________________________________________________________________

### param_info

```python
cmd.param_info(node, param) or cmd.param_info("node.param")
```

파라미터 정보를 가져옵니다.

#### 인수 (Arguments) {: #arguments_22 }

| 이름    | 인수 유형 | 필수 여부 |
| ----- | :---: | :---: |
| node  | string | 🟢 |
| param | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_22 }

파라미터 세부 정보를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_22 }

지정한 파라미터의 자세한 정보를 반환합니다. node와 param을 각각 따로 전달하거나 "node.param" 문자열 하나로 전달할 수 있습니다.

______________________________________________________________________

### get_value

```python
cmd.get_value(node, param) or cmd.get_value("node.param")
```

파라미터의 값을 가져옵니다.

#### 인수 (Arguments) {: #arguments_23 }

| 이름    | 인수 유형 | 필수 여부 |
| ----- | :---: | :---: |
| node  | string | 🟢 |
| param | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_23 }

파라미터의 값 또는 실패 결과

#### 설명 (Description) {: #description_23 }

지정한 파라미터의 현재 값을 반환합니다. 컨테이너 유형에 대한 인덱스 접근을 지원합니다(예: "node.param[0]").

______________________________________________________________________

### set_value

```python
cmd.set_value(node, param, value) or cmd.set_value("node.param", value)
```

파라미터의 값을 설정합니다.

#### 인수 (Arguments) {: #arguments_24 }

| 이름    | 인수 유형 | 필수 여부 |
| ----- | :---: | :---: |
| node  | string | 🟢 |
| param | string | 🟢 |
| value | any | 🟢 |

#### 반환값 (Return Value) {: #return-value_24 }

값 업데이트 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_24 }

지정한 파라미터의 값을 설정합니다. 컨테이너 유형에 대한 인덱스 접근을 지원합니다(예: "node.param[0]").

## 연결 작업 (Connection Operations) {: #connection-operations }

### connect

```python
cmd.connect(source, destination)
```

두 파라미터 사이에 연결을 생성합니다.

#### 인수 (Arguments) {: #arguments_25 }

| 이름          | 인수 유형 | 필수 여부 |
| ----------- | :---: | :---: |
| source      | string | 🟢 |
| destination | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_25 }

연결 생성 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_25 }

소스 파라미터에서 대상 파라미터로 연결을 생성합니다. 두 인수 모두 "node.param" 형식이어야 합니다.

______________________________________________________________________

### exec_chain

```python
cmd.exec_chain(*node_names)
```

일련의 노드 사이에 실행 연결을 생성합니다.

#### 인수 (Arguments) {: #arguments_26 }

| 이름           | 인수 유형 | 필수 여부 |
| ------------ | :---: | :---: |
| \*node_names | string(s) | 🟢 |

#### 반환값 (Return Value) {: #return-value_26 }

각 연결 시도의 결과를 담은 딕셔너리

#### 설명 (Description) {: #description_26 }

일련의 노드 사이에 exec_out -> exec_in 연결을 생성하여, 노드들이 순서대로 실행되도록 체인으로 연결합니다.

______________________________________________________________________

### delete_connection

```python
cmd.delete_connection(source_node_name, source_param_name, target_node_name, target_param_name)
```

파라미터 사이의 연결을 삭제합니다.

#### 인수 (Arguments) {: #arguments_27 }

| 이름                | 인수 유형 | 필수 여부 |
| ----------------- | :---: | :---: |
| source_node_name  | string | 🟢 |
| source_param_name | string | 🟢 |
| target_node_name  | string | 🟢 |
| target_param_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_27 }

연결 삭제 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_27 }

지정한 소스 파라미터와 대상 파라미터 사이의 연결을 제거합니다.

______________________________________________________________________

### get_connections_for_node

```python
cmd.get_connections_for_node(node_name)
```

노드의 모든 연결을 나열합니다.

#### 인수 (Arguments) {: #arguments_28 }

| 이름        | 인수 유형 | 필수 여부 |
| --------- | :---: | :---: |
| node_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_28 }

연결 정보를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_28 }

지정한 노드와 관련된 들어오는 연결과 나가는 연결을 모두 반환합니다.

## 라이브러리 작업 (Library Operations) {: #library-operations }

### get_available_libraries

```python
cmd.get_available_libraries()
```

사용 가능한 모든 노드 라이브러리를 나열합니다.

#### 인수 (Arguments) {: #arguments_29 }

없음

#### 반환값 (Return Value) {: #return-value_29 }

라이브러리 이름 목록을 담은 ResultPayload 객체

#### 설명 (Description) {: #description_29 }

시스템에 등록된 모든 노드 라이브러리를 반환합니다.

______________________________________________________________________

### get_node_types_in_library

```python
cmd.get_node_types_in_library(library_name)
```

라이브러리의 모든 노드 유형을 나열합니다.

#### 인수 (Arguments) {: #arguments_30 }

| 이름           | 인수 유형 | 필수 여부 |
| ------------ | :---: | :---: |
| library_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_30 }

노드 유형 이름 목록을 담은 ResultPayload 객체

#### 설명 (Description) {: #description_30 }

지정한 라이브러리에서 사용할 수 있는 모든 노드 유형을 반환합니다.

______________________________________________________________________

### get_node_metadata_from_library

```python
cmd.get_node_metadata_from_library(library_name, node_type_name)
```

노드 유형의 메타데이터를 가져옵니다.

#### 인수 (Arguments) {: #arguments_31 }

| 이름             | 인수 유형 | 필수 여부 |
| -------------- | :---: | :---: |
| library_name   | string | 🟢 |
| node_type_name | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_31 }

노드 유형 메타데이터를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_31 }

지정한 라이브러리에 있는 지정한 노드 유형의 메타데이터를 반환합니다.

## 설정 작업 (Config Operations) {: #config-operations }

### get_config_value

```python
cmd.get_config_value(category_and_key)
```

설정 값을 가져옵니다.

#### 인수 (Arguments) {: #arguments_32 }

| 이름               | 인수 유형 | 필수 여부 |
| ---------------- | :---: | :---: |
| category_and_key | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_32 }

설정 값을 담은 ResultPayload 객체

#### 설명 (Description) {: #description_32 }

지정한 설정 키의 값을 반환합니다.

______________________________________________________________________

### set_config_value

```python
cmd.set_config_value(category_and_key, value)
```

설정 값을 지정합니다.

#### 인수 (Arguments) {: #arguments_33 }

| 이름               | 인수 유형 | 필수 여부 |
| ---------------- | :---: | :---: |
| category_and_key | string | 🟢 |
| value            | any | 🟢 |

#### 반환값 (Return Value) {: #return-value_33 }

설정 업데이트 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_33 }

지정한 설정 키의 값을 지정합니다.

______________________________________________________________________

### get_config_category

```python
cmd.get_config_category(category=None)
```

카테고리의 모든 설정 값을 가져옵니다.

#### 인수 (Arguments) {: #arguments_34 }

| 이름       | 인수 유형 | 필수 여부 |
| -------- | :---: | :---: |
| category | string | ⚪ |

#### 반환값 (Return Value) {: #return-value_34 }

카테고리 설정 값을 담은 ResultPayload 객체

#### 설명 (Description) {: #description_34 }

지정한 카테고리의 모든 설정 값을 반환합니다. 카테고리를 지정하지 않으면 모든 설정 값을 반환합니다.

______________________________________________________________________

### set_config_category

```python
cmd.set_config_category(category=None, contents={})
```

카테고리의 설정 값을 지정합니다.

#### 인수 (Arguments) {: #arguments_35 }

| 이름       | 인수 유형 | 필수 여부 |
| -------- | :---: | :---: |
| category | string | ⚪ |
| contents | dict | ⚪ |

#### 반환값 (Return Value) {: #return-value_35 }

카테고리 설정 업데이트 상태를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_35 }

지정한 카테고리의 모든 설정 값을 제공한 contents로 지정합니다.

## 유틸리티 작업 (Utility Operations) {: #utility-operations }

### run_arbitrary_python

```python
cmd.run_arbitrary_python(python_str)
```

임의의 Python 코드를 실행합니다.

#### 인수 (Arguments) {: #arguments_36 }

| 이름         | 인수 유형 | 필수 여부 |
| ---------- | :---: | :---: |
| python_str | string | 🟢 |

#### 반환값 (Return Value) {: #return-value_36 }

실행 상태와 결과를 담은 ResultPayload 객체

#### 설명 (Description) {: #description_36 }

제공한 Python 코드 문자열을 Griptape 환경에서 실행합니다.

## 예제 (Examples) {: #examples }

### 플로우와 노드 생성 (Creating a Flow and Nodes) {: #creating-a-flow-and-nodes }

```python
# 새 플로우 생성
flow = cmd.create_flow(flow_name="MyFlow")

# 플로우에 노드 두 개 생성
node1 = cmd.create_node(node_type="CreateText", node_name="MyText", parent_flow_name="MyFlow")
node2 = cmd.create_node(node_type="RunAgent", node_name="MyAgent", parent_flow_name="MyFlow")
```

### 파라미터 값 설정과 연결 생성 (Setting Parameter Values and Creating Connections) {: #setting-parameter-values-and-creating-connections }

```python
# 파라미터 값 설정
cmd.set_value("MyText.text", "This is a sample text to summarize.")

# 두 노드 연결
cmd.connect("MyText.text", "MyAgent.prompt")
```

### 플로우 실행 (Running a Flow) {: #running-a-flow }

```python
# 플로우 실행
cmd.run_flow("MyFlow")

# 결과 가져오기
summary = cmd.get_value("MyAgent.output")
print(summary)  # <요약 결과가 출력됩니다!>
```

### 파라미터 다루기 (Working with Parameters) {: #working-with-parameters }

```python
# 노드에 새 파라미터 추가
cmd.add_param(
    node_name="MyAgent",
    parameter_name="sunglasses",
    default_value=100,
    tooltip="The coolness of sunglasses",
    type=["int"],
)

# 새 파라미터의 값 설정
cmd.set_value("MyAgent.sunglasses", 50)

# 파라미터 변경
cmd.add_param(node_name="MyAgent", parameter_name="sunglasses", tooltip="The coolness of sunglasses if halved", edit=1)
```

### 나열과 조회 (Listing and Querying) {: #listing-and-querying }

```python
# 플로우의 모든 노드 나열
nodes = cmd.get_nodes_in_flow("MyFlow")
print(nodes)  # ["MyText","MyAgent"]

# 노드의 모든 파라미터 나열
params = cmd.list_params("MyAgent")
print(params)  # ["agent", "prompt_driver", "tools", "rulesets", "prompt", "prompt_context", "output"]

# 노드가 존재하는지 확인
if cmd.exists("MyText"):
    print("MyText node exists")  # True
```
