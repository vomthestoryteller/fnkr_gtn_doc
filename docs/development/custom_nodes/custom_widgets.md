# 커스텀 위젯 (Custom Widgets) {: #custom-widgets }

노드는 커스텀 JavaScript 위젯 컴포넌트를 사용하여 표준 파라미터 컨트롤을 넘어서는 풍부하고 인터랙티브한 UI를 제공할 수 있습니다. 위젯은 컨테이너 요소에 렌더링되는 독립형 `.js` 파일이며, 콜백을 통해 값 변경을 프레임워크에 전달합니다.

## 위젯 아키텍처 (Widget Architecture) {: #widget-architecture }

커스텀 위젯은 세 가지 요소로 구성됩니다.

1. **위젯 JS 파일** (`widgets/MyWidget.js`) — UI 컴포넌트
1. **노드 Python 파일** — 파라미터의 `Widget` 트레이트로 위젯을 참조
1. **라이브러리 JSON** (`griptape_nodes_library.json`) — 프레임워크가 위젯을 찾을 수 있도록 등록

```
library_name/
├── griptape_nodes_library.json
├── my_node.py
└── widgets/
    └── MyWidget.js
```

## 위젯 등록하기 (Registering a Widget) {: #registering-a-widget }

`griptape_nodes_library.json`에 `"widgets"` 배열을 추가합니다.

```json
{
  "name": "My Library",
  "widgets": [
    {
      "name": "MyWidget",
      "path": "widgets/MyWidget.js",
      "description": "Description of the widget"
    }
  ],
  "nodes": [ ... ]
}
```

`name`은 Python 쪽 `Widget` 트레이트에서 사용하는 이름과 일치해야 하며, `library` 인자는 JSON 최상위의 `"name"` 필드와 일치해야 합니다.

## 파라미터에 위젯 연결하기 (Attaching a Widget to a Parameter) {: #attaching-a-widget-to-a-parameter }

`Widget` 트레이트를 사용하여 파라미터를 커스텀 위젯에 바인딩합니다. 파라미터의 값은 `props.value`로 위젯에 전달되고, 변경 사항은 `props.onChange`를 통해 다시 전달됩니다.

```python
from griptape_nodes.exe_types.core_types import Parameter, ParameterMode
from griptape_nodes.traits.widget import Widget

self.add_parameter(
    Parameter(
        name="my_data",
        input_types=["list"],
        type="list",
        output_type="list",
        default_value=[],
        tooltip="Data managed by custom widget",
        allowed_modes={ParameterMode.PROPERTY, ParameterMode.OUTPUT},
        traits={Widget(name="MyWidget", library="My Library")},
    )
)
```

## 위젯 JS 함수 시그니처 (Widget JS Function Signature) {: #widget-js-function-signature }

위젯은 ES 모듈의 default export입니다. 이 함수는 컨테이너 DOM 요소와 props 객체를 받으며, 정리(cleanup) 함수를 반환해야 합니다. 위젯이 마운트된 후 변경 사항을 받으려면 정리 함수 대신 `cleanup`과 `update`를 가진 객체를 반환하세요([실시간 파라미터 동기화](#live-parameter-sync) 참고).

```javascript
export default function MyWidget(container, props) {
  const { value, onChange, disabled, height } = props;

  // Build your UI inside `container`
  // Call `onChange(newValue)` when the user changes data
  // Respect `disabled` to prevent interaction when appropriate

  // Return a cleanup function
  return () => {
    // Remove event listeners, dispose resources
  };
}
```

**Props:**

| Prop       | 타입       | 설명                                             |
| ---------- | ---------- | ------------------------------------------------ |
| `value`    | `any`      | 현재 파라미터 값(Python 기본값과 일치)           |
| `onChange` | `function` | 업데이트된 값을 프레임워크로 보내는 콜백         |
| `disabled` | `boolean`  | 위젯을 읽기 전용으로 만들어야 하는지 여부        |
| `height`   | `number`   | 권장 높이(픽셀 단위, 0이거나 없을 수 있음)       |

## 실시간 파라미터 동기화 (Live Parameter Sync) {: #live-parameter-sync }

많은 위젯은 노드에 자체 파라미터가 따로 있는 값을 편집합니다. 예를 들어 크롭 편집기는 노드가 슬라이더로 보여 주는 `left`, `top`, `width`, `height`와 동일한 값을 편집합니다. 이러한 파라미터를 `Widget` 트레이트의 `synced_parameters`에 나열하면 위젯이 이를 직접 읽고 씁니다. 그러면 각 값의 사본은 파라미터 하나뿐이므로 노드가 값을 위젯으로 또는 그 반대로 복사할 필요가 없고, 사용자가 둘 중 어느 쪽을 드래그하든 위젯과 슬라이더가 서로 따라갑니다.

### 동기화 파라미터 선언하기 (Declaring Synced Parameters) {: #declaring-synced-parameters }

```python
from griptape_nodes.exe_types.param_types.parameter_dict import ParameterDict
from griptape_nodes.traits.widget import Widget

self.add_parameter(
    ParameterDict(
        name="my_editor",
        default_value={"image_url": ""},
        traits={
            Widget(
                name="MyEditorWidget",
                library="My Library",
                synced_parameters=["left", "top", "width", "height"],
            )
        },
    )
)
```

- `synced_parameters`의 각 이름은 같은 노드에 있는 파라미터이며 타입은 상관없습니다. 이 예제에서 노드에는 슬라이더 같은 `left`, `top`, `width`, `height` 파라미터도 있습니다.
- 위젯 자체의 파라미터에는 파라미터가 아닌 것(예: 노드가 표시용으로 준비하는 이미지 URL)만 보관합니다. 동기화 파라미터를 여기에 복사하지 마세요. 위젯 값의 키가 동기화 파라미터와 같은 이름이면 파라미터의 값이 우선합니다.
- 노드에는 연결 훅이나 잠금 상태 처리가 필요하지 않습니다. 에디터가 어떤 동기화 파라미터에 들어오는 연결이 있는지 파악하여 `props.locked`로 위젯에 전달합니다.

### 동기화 파라미터 읽기와 쓰기 (Reading and Writing Synced Parameters) {: #reading-and-writing-synced-parameters }

| Prop           | 설명                                                                                                                                                                                                                                                                          |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `value`        | 위젯 자체의 값에 각 동기화 파라미터의 현재 값이 해당 이름으로 병합된 것입니다. 컨트롤을 드래그하는 동안에는 진행 중인 값이 병합됩니다. 이는 위젯의 값이 dict일 때 적용됩니다. 다른 값 타입은 변경 없이 위젯에 전달됩니다.                                                       |
| `onChange`     | 평소처럼 커밋합니다. 동기화 파라미터의 이름에 해당하는 키는 해당 파라미터 자체의 컨트롤이 설정하는 것과 같은 방식으로 그 파라미터에 설정됩니다. 나머지는 위젯 자체의 파라미터에 저장됩니다. 변경되지 않은 값과 잠긴 파라미터는 건너뜁니다.                                       |
| `onLiveChange` | 동기화 파라미터 이름과 진행 중인 값으로 이루어진 dict를 받습니다. 노드에 있는 해당 파라미터의 컨트롤이 드래그에 맞춰 움직입니다. 값은 에디터 안에만 있고 엔진으로 전송되지 않습니다. 다음 `onChange`가 이를 커밋합니다.                                                        |
| `locked`       | 들어오는 연결이 있는 동기화 파라미터의 `string[]`입니다. `synced_parameters`가 설정되면 항상 존재합니다. 값의 일부가 아닌 에디터 상태이며, 워크플로우와 함께 저장되지 않습니다.                                                                                                  |

`{ cleanup, update }`를 반환하는 위젯은 다음 중 하나라도 변경될 때마다 `update`가 호출됩니다. 위젯 자체의 값, 동기화 파라미터의 커밋된 값 또는 진행 중인 값, 또는 잠금 목록입니다.

```javascript
export default function MyEditorWidget(container, props) {
  let { value, onChange, onLiveChange } = props;
  let locked = props.locked || [];
  let left = value.left ?? 0;
  let dragging = false;

  function handleUpdate(newProps) {
    value = newProps.value || {};
    onChange = newProps.onChange;
    onLiveChange = newProps.onLiveChange;
    locked = newProps.locked || [];
    // During a drag the incoming value is this widget's own live value, so keep the local one.
    if (!dragging && "left" in value) left = value.left;
    render();
  }

  handle.addEventListener("pointerdown", () => {
    dragging = !locked.includes("left");
  });

  handle.addEventListener("pointermove", (e) => {
    if (!dragging) return;
    left = positionFrom(e);
    onLiveChange?.({ left });
    render();
  });

  handle.addEventListener("pointerup", () => {
    if (!dragging) return;
    dragging = false;
    // Pass the whole value: keys left out are removed from the widget's own parameter.
    onChange({ ...value, left });
  });

  // ... setup, render() ...

  return { cleanup, update: handleUpdate };
}
```

**위젯 요구 사항:**

1. **`{ cleanup, update }`를 반환하세요.** 정리 함수만 반환하거나 아무것도 반환하지 않는 위젯은 마운트될 때의 값을 그대로 유지합니다.
1. **`onChange`에 전체 값을 전달하세요.** 동기화 키는 해당 파라미터로 가고, 나머지는 모두 위젯 자체의 값을 대체하므로 생략한 키는 그 값에서 제거됩니다.
1. **`update`를 가볍게 유지하세요.** 드래그의 모든 프레임마다 실행됩니다. DOM을 다시 만들지 말고 변경된 부분만 업데이트하세요.
1. **`props.locked`를 준수하세요.** 잠긴 파라미터는 연결로 구동되므로, 예를 들어 잠긴 핸들에 not-allowed 커서를 표시하는 식으로 직접 조작을 비활성화하세요. 에디터는 잠긴 파라미터에 대한 실시간 값과 커밋된 값을 무시합니다.

동기화 파라미터는 이를 지원하는 에디터가 필요합니다. 이전 에디터는 `synced_parameters`를 무시하며, 위젯에는 자체 값만 보입니다.

## 핵심 패턴과 함정 (Critical Patterns and Pitfalls) {: #critical-patterns-and-pitfalls }

### 변경은 드물게 전달하세요 — 키 입력마다 전달하지 마세요 (Emit Changes Sparingly — Not on Every Keystroke) {: #emit-changes-sparingly-not-on-every-keystroke }

`onChange`를 호출하면 프레임워크 상태 업데이트가 일어나 활성 요소의 포커스를 빼앗습니다. 텍스트 입력에서는 키를 누를 때마다 textarea가 포커스를 잃어 타이핑이 불가능해집니다. 이는 커스텀 위젯에만 해당하는 문제가 아닙니다. Griptape Nodes 에디터의 기본 `TextComponent`도 같은 패턴을 사용합니다.

- **로컬 상태**(내부 데이터 배열, 카운터, 테두리 색상)는 모든 `input` 이벤트에서 즉시 업데이트합니다.
- **`onChange`**는 `blur`일 때만 호출합니다. 즉 사용자가 필드 밖을 클릭하거나 탭으로 벗어날 때입니다.
- **개별 컨트롤**(버튼, 스테퍼, 드래그 종료)은 포커스를 유지하지 않으므로 `onChange`를 즉시 호출합니다.

```javascript
// Local state updates on every keystroke — UI stays responsive
textarea.addEventListener("input", (e) => {
  localData[index].text = e.target.value;
  // Update character counters, border colors, etc. here
});

// Emit to framework only when the user leaves the field
textarea.addEventListener("blur", () => {
  localData[index].text = textarea.value;
  onChange(structuredClone(localData));
});

// Discrete controls (buttons, steppers) can emit immediately
button.addEventListener("pointerdown", (e) => {
  e.stopPropagation();
  localData[index].value++;
  onChange(structuredClone(localData));
  render();
});
```

> **포커스를 복원하려고 `requestAnimationFrame`을 쓰면 안 되나요?** 키 입력마다 `onChange`를 호출한 다음 `requestAnimationFrame`으로 포커스를 복원하려는 시도는 안정적으로 동작하지 않습니다. 프레임워크의 React 렌더링 주기가 비동기로 완료될 수 있어 포커스 복원이 그것과 경합하기 때문입니다.

### 노드 드래그 간섭 방지 (Prevent Node Drag Interference) {: #prevent-node-drag-interference }

노드 캔버스는 패닝과 노드 이동을 위해 드래그 이벤트를 처리합니다. 위젯 안의 인터랙티브 요소는 이벤트 전파를 중단하고 `nodrag` / `nowheel` CSS 클래스를 사용해야 합니다.

```javascript
// On the outermost wrapper
const wrapper = document.createElement("div");
wrapper.className = "my-widget nodrag nowheel";

// On interactive child elements (textareas, sliders, etc.)
textarea.addEventListener("pointerdown", (e) => e.stopPropagation());
textarea.addEventListener("mousedown", (e) => e.stopPropagation());
```

### 키보드 단축키 간섭 방지 (Prevent Keyboard Shortcut Interference) {: #prevent-keyboard-shortcut-interference }

노드 에디터는 캔버스 수준에서 키보드 단축키를 바인딩합니다. 예를 들어 `Delete`를 누르면 선택한 노드가 삭제됩니다. 위젯 안의 텍스트 입력에 포커스가 있어도 키보드 이벤트가 위로 버블링되므로 이 단축키가 여전히 작동합니다. 텍스트 입력을 격리하려면 `keydown`에서 전파를 중단하세요.

```javascript
textarea.addEventListener("keydown", (e) => e.stopPropagation());
```

이렇게 하면 사용자가 텍스트를 편집하는 동안 Delete 키로 노드가 삭제되는 일을 막고, 다른 캔버스 수준 단축키(복사, 붙여넣기, 노드 수준 실행 취소)가 일반적인 텍스트 편집을 방해하는 것도 막습니다.

### 텍스트 입력의 `user-select: none` 재정의 (Override `user-select: none` for Text Inputs) {: #override-user-select-none-for-text-inputs }

위젯 래퍼는 보통 드래그 중 의도치 않은 텍스트 선택을 막기 위해 `user-select: none`을 설정합니다. 이 값은 자식 요소로 전파되어 textarea 편집을 막습니다. 명시적으로 재정의하세요.

```css
textarea {
  user-select: text;
  -webkit-user-select: text;
}
```

### 값을 전달하기 전에 복제하기 (Clone Values Before Emitting) {: #clone-values-before-emitting }

`onChange`에는 항상 내부 상태에 대한 참조가 아니라 새 복사본을 전달하세요. 그렇지 않으면 프레임워크와 위젯이 같은 객체를 공유하게 되어 찾기 어려운 버그가 발생합니다.

```javascript
onChange(localData.map((item) => ({ ...item })));
```

### 문서 수준 리스너 정리하기 (Clean Up Document-Level Listeners) {: #clean-up-document-level-listeners }

`document`에 리스너를 붙이는 경우(예: 드래그 앤 드롭 또는 바깥 클릭 시 닫기), 정리 함수에서 제거하세요.

```javascript
document.addEventListener("pointerdown", onDocumentClick, true);

return () => {
  document.removeEventListener("pointerdown", onDocumentClick, true);
};
```

### 리스트 항목에 안정적인 ID 부여하기 (Assign Stable IDs to List Items) {: #assign-stable-ids-to-list-items }

순서를 바꿀 수 있는 리스트(예: 드래그 앤 드롭 샷 편집기)를 관리하는 위젯을 만들 때는 배열 인덱스와 분리된 고유 ID를 각 항목에 부여하세요. 안정적인 ID가 없으면 위젯이 처음부터 다시 렌더링되고 항목의 정체성이 위치에 묶여 있기 때문에, 드래그 앤 드롭으로 순서를 바꾸는 중에 텍스트 필드 내용 같은 항목 속성이 사라질 수 있습니다.

```javascript
let nextItemId = 1;

function assignId(item) {
  if (!item.id) {
    item.id = `item-${nextItemId++}`;
  } else {
    const num = parseInt(item.id.replace("item-", ""), 10);
    if (!isNaN(num) && num >= nextItemId) {
      nextItemId = num + 1;
    }
  }
  return item;
}

// On initialization — preserve existing IDs from saved data
let items = value.map((v) => assignId({ ...v }));

// When adding new items
items.push(assignId({ name: "New Item", text: "" }));
```

ID는 순서 변경, 재렌더링, `onChange`를 통한 왕복에서도 유지됩니다. 표시 이름(예: "Shot1", "Shot2")은 시각적 위치에 따라 다시 번호를 매길 수 있고 `id`는 그대로 유지됩니다.

### DOM 헬퍼에서 `disabled` 속성 올바르게 처리하기 (Handle the `disabled` Attribute Correctly in DOM Helpers) {: #handle-the-disabled-attribute-correctly-in-dom-helpers }

속성 객체로부터 요소를 만드는 DOM 헬퍼 함수를 작성하는 경우 `disabled` 속성에 주의하세요. `setAttribute("disabled", false)`를 사용해도 비활성 상태가 제거되지 **않습니다**. 어떤 형태로든 속성이 존재하기만 하면 요소가 비활성화됩니다. 대신 프로퍼티를 사용하세요.

```javascript
if (key === "disabled") {
  element.disabled = !!val;
}
```

### 목록 끝에 드롭 표시기 보여 주기 (Show Drop Indicators at End of List) {: #show-drop-indicators-at-end-of-list }

드래그 앤 드롭 순서 변경을 구현할 때, 드롭 대상 표시기(예: 파란색 테두리)는 목록의 마지막 항목을 지나서 드래그할 때도 나타나야 합니다. 일반적인 방법은 드래그 위치가 모든 항목보다 아래일 때, 존재하지 않는 다음 항목의 `border-top` 대신 마지막 항목에 `border-bottom`을 표시하는 것입니다.

```javascript
if (dragOverIndex === items.length && item.index === lastIndex) {
  item.el.style.borderBottom = "2px solid #4a9eff";
} else if (item.index === dragOverIndex) {
  item.el.style.borderTop = "2px solid #4a9eff";
}
```

### 합계 제약 적용하기 (최소/최대 합계) (Enforce Aggregate Constraints (Min/Max Totals)) {: #enforce-aggregate-constraints-minmax-totals }

리스트 항목의 숫자 값이 특정 범위 안의 합계여야 하는 경우(예: 총 길이 3–15초), 두 방향 모두에서 제약을 적용하세요.

- **상한:** 합계가 최댓값을 초과하게 되면 증가 스테퍼와 "추가" 버튼을 비활성화합니다.
- **하한:** 어떤 항목을 줄이면 합계가 최솟값 아래로 내려가게 되면 감소 스테퍼를 비활성화합니다.
- **삭제 시 자동 보정:** 항목을 제거하면 합계가 최솟값 아래로 떨어지는 경우, 남은 마지막 항목의 값을 늘려 차이를 보충합니다.

```javascript
const MIN_TOTAL = 3;
const MAX_TOTAL = 15;

// Disable decrease if total would go below minimum
const wouldGoBelow = totalValue() - 1 < MIN_TOTAL;
const canDecrease = !disabled && item.value > MIN_VALUE && !wouldGoBelow;

// On delete — auto-compensate to maintain minimum total
trash.addEventListener("pointerdown", (e) => {
  e.stopPropagation();
  if (items.length <= 1) return;
  items.splice(index, 1);
  const total = totalValue();
  if (total < MIN_TOTAL) {
    const lastItem = items[items.length - 1];
    lastItem.value += MIN_TOTAL - total;
  }
  emitChange();
  render();
});
```

사용자가 유효한 범위를 이해할 수 있도록 상태 표시줄에 두 경계를 모두 표시하세요(`"8s (3–15s)"`). 범위를 벗어나면 빨간색으로 강조하세요.

## 예제: 리스트 기반 편집기 위젯 (Example: List-Based Editor Widget) {: #example-list-based-editor-widget }

구조화된 항목의 리스트를 관리하며 추가, 삭제, 순서 변경, 인라인 편집을 지원하는 위젯은 흔한 패턴입니다. 핵심 구현 사항은 다음과 같습니다.

- **안정적인 ID:** 순서 변경과 `onChange`를 통한 왕복에서도 유지되는 고유 `id`를 각 항목에 부여합니다.
- **드래그 앤 드롭 순서 변경:** 드래그 핸들에 `pointerdown`을 붙이고, 시각적 피드백을 위해 떠 있는 복제본을 만들고, `pointermove`로 삽입 위치를 추적하며, `pointerup`에서 순서 변경을 확정합니다. `onChange`는 드롭 이후에만 호출합니다. 중간과 목록 끝 위치 모두에 드롭 표시기를 보여 줍니다.
- **스테퍼 컨트롤:** 제약이 있는 숫자 값(예: 길이 1–15초)에는 드롭다운 메뉴 대신 ▲/▼ 스테퍼 버튼을 사용합니다. 제약(항목별 최소/최대, 전체 항목의 최소/최대 합계)을 위반하게 되는 버튼은 비활성화합니다.
- **합계 제약:** 전체 항목에 대해 최소 및 최대 합계를 모두 적용합니다. 삭제 시 자동 보정하여 하한을 유지합니다([합계 제약 적용하기](#enforce-aggregate-constraints-minmax-totals) 참고).
- **검증 제약:** 입력을 조용히 무시하는 대신 추가 버튼과 스테퍼 화살표를 비활성화하여 한도(최대 항목 수, 최대 합계 값, 최대 텍스트 길이)를 적용합니다.
- **상태 피드백:** 사용자가 유효한 범위와 컨트롤이 비활성화된 이유를 이해할 수 있도록 현재 개수와 한도를 보여 주는 작은 상태 표시줄을 표시합니다(예: `"3 / 6 shots"`, `"8s (3–15s)"`).
- **텍스트 입력 격리:** 노드 드래그와 키보드 단축키 간섭을 막기 위해 `pointerdown`, `mousedown`, `keydown`에서 전파를 중단합니다. `onChange`는 `blur`일 때만 전달합니다.

```python
# Python side — list parameter with widget
self.add_parameter(
    Parameter(
        name="items",
        input_types=["list"],
        type="list",
        output_type="list",
        default_value=[{"name": "Item1", "duration": 2, "description": ""}],
        allowed_modes={ParameterMode.PROPERTY, ParameterMode.OUTPUT},
        traits={Widget(name="MyListEditor", library="My Library")},
    )
)
```

```javascript
// JS side — skeleton for a list editor widget
export default function MyListEditor(container, props) {
  const { value, onChange, disabled } = props;

  // Stable ID assignment
  let nextId = 1;
  function assignId(item) {
    if (!item.id) item.id = `item-${nextId++}`;
    return item;
  }

  let items = Array.isArray(value)
    ? value.map((v) => assignId({ ...v }))
    : [assignId({ name: "Item1", duration: 2, description: "" })];

  function emitChange() {
    if (!disabled && onChange) {
      onChange(items.map((item) => ({ ...item })));
    }
  }

  function render() {
    container.innerHTML = "";
    const wrapper = document.createElement("div");
    wrapper.className = "nodrag nowheel";

    items.forEach((item, index) => {
      // ... build item row with drag handle, stepper, textarea, trash ...

      // Text input — local update on input, emit on blur
      textarea.addEventListener("input", (e) => {
        items[index].description = e.target.value;
      });
      textarea.addEventListener("blur", () => {
        items[index].description = textarea.value;
        emitChange();
      });

      // Isolate text input from node-level events
      textarea.addEventListener("pointerdown", (e) => e.stopPropagation());
      textarea.addEventListener("mousedown", (e) => e.stopPropagation());
      textarea.addEventListener("keydown", (e) => e.stopPropagation());
    });

    container.appendChild(wrapper);
  }

  render();

  return () => { /* cleanup document-level listeners */ };
}
```

## 위젯 테스트베드 (Widget Testbed) {: #widget-testbed }

**widget-testbed**는 전체 Griptape Nodes 환경 밖에서 커스텀 위젯 컴포넌트를 테스트하고 개발하기 위한 독립형 React + Vite 애플리케이션입니다. 위젯 UI와 동작을 빠르게 반복 개선할 수 있는, 핫 리로드를 지원하는 가벼운 개발 환경을 제공합니다.

### 목적 (Purpose) {: #purpose }

Griptape Nodes의 커스텀 위젯은 자체 DOM과 상태를 직접 관리하는 명령형(imperative) JavaScript 함수입니다. widget-testbed를 사용하면 다음을 할 수 있습니다.

- **빠른 프로토타이핑**: 개발 중 즉각적인 핫 리로드로 위젯 동작을 테스트합니다
- **격리된 테스트**: 전체 Griptape Nodes 애플리케이션을 실행하지 않고 위젯 UI/UX를 작업합니다
- **상태 관리 검증**: 복잡한 상태 전환과 사용자 상호작용을 테스트합니다
- **여러 위젯 개발**: 서로 다른 위젯 테스트를 쉽게 전환합니다
- **UI 문제 디버깅**: 깨끗한 환경에서 위젯의 렌더링 출력과 상태를 검사합니다

### 사용 시기 (When to Use) {: #when-to-use }

widget-testbed는 다음과 같은 경우에 사용하세요.

- 커스텀 위젯 컴포넌트를 처음부터 새로 만들 때
- 위젯 동작 문제(포커스 손실, 드래그 앤 드롭, 이벤트 처리)를 디버깅할 때
- 위젯 상태 관리와 `onChange` 콜백 패턴을 테스트할 때
- 노드 에디터의 간섭 없이 위젯의 모양과 레이아웃을 확인할 때
- 복잡한 내부 상태(리스트, 편집기, 다단계 폼)를 관리하는 위젯을 개발할 때

### 파일 구조 (File Structure) {: #file-structure }

```
widget-testbed/
├── index.html              # Entry HTML with minimal styling
├── package.json            # Dependencies (React 19, Vite 6)
├── vite.config.js          # Vite configuration with React plugin
├── src/
│   ├── main.jsx            # React app entry point
│   ├── App.jsx             # Main test harness with controls
│   └── WidgetHost.jsx      # React wrapper for imperative widgets
└── node_modules/           # Dependencies
```

### 주요 컴포넌트 (Key Components) {: #key-components }

#### WidgetHost.jsx {: #widgethostjsx }

`WidgetHost` 컴포넌트는 Griptape Nodes 위젯과 동일한 `(container, props)` 시그니처를 사용하는 명령형 위젯 함수를 호스팅하는 React 래퍼입니다. 위젯의 마운트, 업데이트, 언마운트 수명 주기를 처리하면서 불필요한 재렌더링을 방지합니다.

**주요 기능:**

- **명령형 위젯 지원**: 컨테이너 요소와 props로 위젯 함수를 호출합니다
- **스마트 재마운트**: 값이 외부에서 변경될 때(예: Reset 버튼)에만 위젯을 다시 마운트합니다
- **onChange 구분**: 변경이 위젯에서 발생했는지 부모에서 발생했는지 추적합니다
- **정리 관리**: 언마운트되거나 다시 마운트될 때 위젯의 정리 함수를 올바르게 호출합니다

**Props:**

| Prop       | 타입       | 설명                                                        |
| ---------- | ---------- | ----------------------------------------------------------- |
| `widgetFn` | `function` | 렌더링할 위젯 함수 (container, props) => cleanup            |
| `value`    | `any`      | 현재 위젯 값                                                |
| `onChange` | `function` | 위젯이 변경을 전달할 때 호출되는 콜백                       |
| `disabled` | `boolean`  | 위젯을 읽기 전용으로 만들지 여부(기본값: false)             |
| `height`   | `number`   | 권장 높이(픽셀 단위, 기본값: 0)                             |

**구현 패턴:**

```javascript
import WidgetHost from "./WidgetHost";
import MyWidget from "../../path/to/widgets/MyWidget.js";

export default function App() {
  const [value, setValue] = useState(initialValue);
  const [disabled, setDisabled] = useState(false);

  return (
    <WidgetHost
      widgetFn={MyWidget}
      value={value}
      onChange={setValue}
      disabled={disabled}
    />
  );
}
```

#### App.jsx {: #appjsx }

다음을 제공하는 메인 테스트 하니스입니다.

- **위젯 마운트**: `WidgetHost`를 통해 위젯을 임포트하고 렌더링합니다
- **상태 컨트롤**: 비활성 상태를 전환하는 체크박스
- **디버그 패널**: 현재 위젯 상태의 JSON 보기(체크박스로 전환)
- **초기화 기능**: 위젯을 초기 상태로 되돌리는 버튼
- **시각적 레이아웃**: Griptape Nodes의 미학에 맞는 깔끔한 다크 테마 UI

### 위젯 테스트하기 (Testing a Widget) {: #testing-a-widget }

**1. 의존성을 설치합니다.**

```bash
cd widget-testbed
npm install
```

**2. App.jsx를 업데이트하여 위젯을 임포트합니다.**

```javascript
import MyWidget from "../../my-library/widgets/MyWidget.js";

const INITIAL_VALUE = { /* your initial state */ };

export default function App() {
  const [value, setValue] = useState(INITIAL_VALUE);
  const [disabled, setDisabled] = useState(false);
  const [showDebug, setShowDebug] = useState(true);

  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 24 }}>
      <h1 style={{ fontSize: 18, fontWeight: 600, color: "#eee" }}>
        MyWidget Testbed
      </h1>

      <div style={{ display: "flex", gap: 12, alignItems: "center" }}>
        <label style={{ display: "flex", alignItems: "center", gap: 6, fontSize: 13 }}>
          <input
            type="checkbox"
            checked={disabled}
            onChange={(e) => setDisabled(e.target.checked)}
          />
          Disabled
        </label>
        <label style={{ display: "flex", alignItems: "center", gap: 6, fontSize: 13 }}>
          <input
            type="checkbox"
            checked={showDebug}
            onChange={(e) => setShowDebug(e.target.checked)}
          />
          Show JSON
        </label>
        <button
          onClick={() => setValue(INITIAL_VALUE)}
          style={{
            padding: "4px 12px",
            fontSize: 12,
            background: "#333",
            border: "1px solid #555",
            borderRadius: 4,
            color: "#ccc",
            cursor: "pointer",
          }}
        >
          Reset
        </button>
      </div>

      <div
        style={{
          border: "1px solid #333",
          borderRadius: 8,
          overflow: "hidden",
        }}
      >
        <WidgetHost
          widgetFn={MyWidget}
          value={value}
          onChange={setValue}
          disabled={disabled}
        />
      </div>

      {showDebug && (
        <pre
          style={{
            background: "#1a1a1a",
            border: "1px solid #333",
            borderRadius: 8,
            padding: 12,
            fontSize: 11,
            color: "#8c8",
            overflow: "auto",
            maxHeight: 300,
          }}
        >
          {JSON.stringify(value, null, 2)}
        </pre>
      )}
    </div>
  );
}
```

**3. 개발 서버를 시작합니다.**

```bash
npm run dev
```

**4. 브라우저에서 엽니다.**

`http://localhost:5173`(또는 터미널에 표시된 포트)으로 이동하세요.

### 개발 워크플로우 (Development Workflow) {: #development-workflow }

**일반적인 개발 사이클:**

1. **위젯 코드 작성**: 위젯 `.js` 파일을 만들거나 수정합니다
1. **테스트베드 업데이트**: `App.jsx`에서 위젯을 임포트합니다
1. **개발 서버 실행**: 핫 리로드를 위해 `npm run dev`를 실행합니다
1. **상호작용 테스트**: 위젯을 클릭하고, 입력하고, 드래그하며 상호작용합니다
1. **상태 확인**: JSON 디버그 패널에서 상태 변화를 확인합니다
1. **엣지 케이스 테스트**: Reset 버튼과 Disabled 토글로 엣지 케이스를 테스트합니다
1. **반복**: 위젯 코드를 수정하고 업데이트를 즉시 확인합니다

**일반적인 테스트 시나리오:**

- **포커스 관리**: 텍스트 필드에 입력하여 `onChange` 시 포커스를 잃지 않는지 확인합니다
- **드래그 앤 드롭**: 순서 변경을 테스트하고 항목의 정체성이 유지되는지 확인합니다
- **상태 전환**: 항목을 추가/제거하고 상태가 올바르게 업데이트되는지 확인합니다
- **비활성 모드**: disabled를 전환하여 위젯이 읽기 전용이 되는지 확인합니다
- **외부 상태 변경**: Reset 버튼으로 위젯이 외부 업데이트를 처리하는지 확인합니다
- **이벤트 전파**: 클릭/드래그가 부모에 간섭하지 않는지 확인합니다(`nodrag` 클래스 사용)
- **키보드 단축키**: Delete, Ctrl+C 등이 노드 수준 동작을 일으키지 않는지 테스트합니다

### WidgetHost 패턴 상세 (WidgetHost Pattern Details) {: #widgethost-pattern-details }

`WidgetHost` 컴포넌트는 중요한 문제를 해결합니다. 바로 **위젯 자체가 `onChange`를 발생시킬 때 불필요한 위젯 재마운트를 방지**하는 것입니다. 이것이 없으면 키를 누를 때마다 위젯이 파괴되고 다시 만들어져 포커스와 내부 상태를 잃게 됩니다.

**동작 방식:**

1. **플래그 기반 변경 추적**: `isWidgetChangeRef`가 현재 변경이 위젯에서 비롯되었는지 추적합니다
1. **조건부 재마운트**: `value`가 외부에서 변경될 때(`onChange`가 아닌 경우)에만 위젯을 다시 마운트합니다
1. **안정적인 onChange 콜백**: 불필요한 effect 트리거를 막기 위해 `useCallback`을 사용합니다
1. **언마운트 시 정리**: 위젯이 파괴되거나 값이 외부에서 변경될 때 위젯의 정리 함수를 호출합니다

**핵심 구현:**

```javascript
const isWidgetChangeRef = useRef(false);

const stableOnChange = useCallback(
  (newValue) => {
    isWidgetChangeRef.current = true;  // Mark as widget-originated change
    onChange?.(newValue);
  },
  [onChange],
);

useEffect(() => {
  if (isWidgetChangeRef.current) {
    isWidgetChangeRef.current = false;  // Clear flag and skip re-mount
    return;
  }

  // External value change: re-mount widget
  const cleanup = widgetFn(container, { value, onChange: stableOnChange, disabled, height });
  return cleanup;
}, [widgetFn, value, disabled, height, stableOnChange]);
```

이 패턴은 `onChange` 호출 전반에서 위젯이 내부 DOM과 상태를 유지하도록 보장하여 포커스 손실과 같은 재마운트 문제를 방지합니다.

### 모범 사례 (Best Practices) {: #best-practices }

**widget-testbed를 사용할 때:**

- **프로덕션 props와 일치시키기**: Griptape Nodes와 동일한 prop 이름(`value`, `onChange`, `disabled`, `height`)을 사용하세요
- **비활성 상태 테스트**: 위젯이 `disabled` prop을 준수하는지 항상 확인하세요
- **정리 확인**: 위젯의 정리 함수가 이벤트 리스너를 올바르게 제거하는지 확인하세요
- **엣지 케이스 테스트**: Reset 버튼으로 위젯이 외부 값 변경을 어떻게 처리하는지 테스트하세요
- **상태 검사**: 상태 흐름을 이해할 수 있도록 JSON 디버그 패널을 계속 표시해 두세요
- **키보드 이벤트 테스트**: `keydown`의 `stopPropagation`이 노드 수준 단축키를 막는지 확인하세요
- **마우스 이벤트 테스트**: `pointerdown`/`mousedown`의 `stopPropagation`이 노드 드래그를 막는지 확인하세요
- **복제 확인**: `onChange`가 내부 상태에 대한 참조가 아니라 복제된 데이터를 받는지 확인하세요

**하지 말아야 할 것:**

- `widget-testbed/`를 라이브러리 저장소에 커밋하지 마세요(개발 도구입니다)
- 프로덕션 전용 기능(노드 연결, 워크플로우 실행)을 테스트하지 마세요
- 테스트베드 동작이 프로덕션과 정확히 일치한다고 가정하지 마세요(최종 테스트는 항상 Griptape Nodes에서 하세요)

### 예제: MultiShotEditor 테스트베드 (Example: MultiShotEditor Testbed) {: #example-multishoteditor-testbed }

현재 테스트베드 구성은 Kling 라이브러리의 `MultiShotEditor` 위젯을 테스트합니다.

```javascript
import MultiShotEditor from "../../kling/widgets/MultiShotEditor.js";

const INITIAL_SHOTS = [{ name: "Shot1", duration: 2, description: "" }];

export default function App() {
  const [shots, setShots] = useState(INITIAL_SHOTS);
  // ... controls and debug UI ...

  return (
    <WidgetHost
      widgetFn={MultiShotEditor}
      value={shots}
      onChange={setShots}
      disabled={disabled}
    />
  );
}
```

이는 드래그 앤 드롭 순서 변경, 추가/제거 기능, 여러 텍스트 입력을 갖춘 샷 객체 배열을 관리하는 복잡한 위젯의 테스트베드 패턴을 보여 줍니다.
