# ComfyMath · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [NumberUnaryCondition](#node-1) | `CM_NumberUnaryCondition` | 2 / 0 | `BOOL` |
| [BoolBinaryOperation](#node-2) | `CM_BoolBinaryOperation` | 3 / 0 | `BOOLEAN` |
| [BoolUnaryOperation](#node-3) | `CM_BoolUnaryOperation` | 2 / 0 | `BOOLEAN` |
| [BoolToInt](#node-4) | `CM_BoolToInt` | 1 / 0 | `INT` |
| [BreakoutVec2](#node-5) | `CM_BreakoutVec2` | 1 / 0 | `FLOAT` |
| [BreakoutVec3](#node-6) | `CM_BreakoutVec3` | 1 / 0 | `FLOAT` |
| [BreakoutVec4](#node-7) | `CM_BreakoutVec4` | 1 / 0 | `FLOAT` |
| [ComposeVec2](#node-8) | `CM_ComposeVec2` | 2 / 0 | `VEC2` |
| [ComposeVec3](#node-9) | `CM_ComposeVec3` | 3 / 0 | `VEC3` |
| [ComposeVec4](#node-10) | `CM_ComposeVec4` | 4 / 0 | `VEC4` |

<a name="node-1"></a>

### NumberUnaryCondition

Workflow ID `CM_NumberUnaryCondition` · Menu `math/Number`

![NumberUnaryCondition · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | Dropdown |
| Required | `a` | `NUMBER` | — |
| Output 1 | `BOOL` | `BOOL` | — |

<a name="node-2"></a>

### BoolBinaryOperation

Workflow ID `CM_BoolBinaryOperation` · Menu `math/bool`

![BoolBinaryOperation · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Nor` / `Xor` / `Nand` / `And` / `Xnor` / `Or` / `Eq` / `Neq` |
| Required | `a` | `BOOLEAN` | Boolean |
| Required | `b` | `BOOLEAN` | Boolean |
| Output 1 | `BOOLEAN` | `BOOLEAN` | Boolean |

<a name="node-3"></a>

### BoolUnaryOperation

Workflow ID `CM_BoolUnaryOperation` · Menu `math/bool`

![BoolUnaryOperation · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | Dropdown |
| Required | `a` | `BOOLEAN` | Boolean |
| Output 1 | `BOOLEAN` | `BOOLEAN` | Boolean |

<a name="node-4"></a>

### BoolToInt

Workflow ID `CM_BoolToInt` · Menu `math/conversion`

![BoolToInt · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `BOOLEAN` | Boolean |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-5"></a>

### BreakoutVec2

Workflow ID `CM_BreakoutVec2` · Menu `math/conversion`

![BreakoutVec2 · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `VEC2` | — |
| Output 1 | `FLOAT` | `FLOAT` | Float |
| Output 2 | `FLOAT` | `FLOAT` | Float |

<a name="node-6"></a>

### BreakoutVec3

Workflow ID `CM_BreakoutVec3` · Menu `math/conversion`

![BreakoutVec3 · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `VEC3` | — |
| Output 1 | `FLOAT` | `FLOAT` | Float |
| Output 2 | `FLOAT` | `FLOAT` | Float |
| Output 3 | `FLOAT` | `FLOAT` | Float |

<a name="node-7"></a>

### BreakoutVec4

Workflow ID `CM_BreakoutVec4` · Menu `math/conversion`

![BreakoutVec4 · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `VEC4` | — |
| Output 1 | `FLOAT` | `FLOAT` | Float |
| Output 2 | `FLOAT` | `FLOAT` | Float |
| Output 3 | `FLOAT` | `FLOAT` | Float |
| Output 4 | `FLOAT` | `FLOAT` | Float |

<a name="node-8"></a>

### ComposeVec2

Workflow ID `CM_ComposeVec2` · Menu `math/conversion`

![ComposeVec2 · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `x` | `FLOAT` | Float |
| Required | `y` | `FLOAT` | Float |
| Output 1 | `VEC2` | `VEC2` | — |

<a name="node-9"></a>

### ComposeVec3

Workflow ID `CM_ComposeVec3` · Menu `math/conversion`

![ComposeVec3 · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `x` | `FLOAT` | Float |
| Required | `y` | `FLOAT` | Float |
| Required | `z` | `FLOAT` | Float |
| Output 1 | `VEC3` | `VEC3` | — |

<a name="node-10"></a>

### ComposeVec4

Workflow ID `CM_ComposeVec4` · Menu `math/conversion`

![ComposeVec4 · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `x` | `FLOAT` | Float |
| Required | `y` | `FLOAT` | Float |
| Required | `z` | `FLOAT` | Float |
| Required | `w` | `FLOAT` | Float |
| Output 1 | `VEC4` | `VEC4` | — |

[Node index](nodes.md) · [Next](ports-02.md)
