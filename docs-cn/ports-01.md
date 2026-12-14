# ComfyMath · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `CM_NumberUnaryCondition`　·　菜单 `math/Number`

![NumberUnaryCondition · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `NUMBER` | — |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-2"></a>

### BoolBinaryOperation

工作流标识 `CM_BoolBinaryOperation`　·　菜单 `math/bool`

![BoolBinaryOperation · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Nor` / `Xor` / `Nand` / `And` / `Xnor` / `Or` / `Eq` / `Neq` |
| 必填 | `a` | `BOOLEAN` | 布尔值 |
| 必填 | `b` | `BOOLEAN` | 布尔值 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |

<a name="node-3"></a>

### BoolUnaryOperation

工作流标识 `CM_BoolUnaryOperation`　·　菜单 `math/bool`

![BoolUnaryOperation · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `BOOLEAN` | 布尔值 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |

<a name="node-4"></a>

### BoolToInt

工作流标识 `CM_BoolToInt`　·　菜单 `math/conversion`

![BoolToInt · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `BOOLEAN` | 布尔值 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-5"></a>

### BreakoutVec2

工作流标识 `CM_BreakoutVec2`　·　菜单 `math/conversion`

![BreakoutVec2 · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `VEC2` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-6"></a>

### BreakoutVec3

工作流标识 `CM_BreakoutVec3`　·　菜单 `math/conversion`

![BreakoutVec3 · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `VEC3` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 3 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-7"></a>

### BreakoutVec4

工作流标识 `CM_BreakoutVec4`　·　菜单 `math/conversion`

![BreakoutVec4 · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `VEC4` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 3 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 4 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-8"></a>

### ComposeVec2

工作流标识 `CM_ComposeVec2`　·　菜单 `math/conversion`

![ComposeVec2 · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `x` | `FLOAT` | 浮点数 |
| 必填 | `y` | `FLOAT` | 浮点数 |
| 输出 1 | `VEC2` | `VEC2` | — |

<a name="node-9"></a>

### ComposeVec3

工作流标识 `CM_ComposeVec3`　·　菜单 `math/conversion`

![ComposeVec3 · 接线图](art/node-009.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `x` | `FLOAT` | 浮点数 |
| 必填 | `y` | `FLOAT` | 浮点数 |
| 必填 | `z` | `FLOAT` | 浮点数 |
| 输出 1 | `VEC3` | `VEC3` | — |

<a name="node-10"></a>

### ComposeVec4

工作流标识 `CM_ComposeVec4`　·　菜单 `math/conversion`

![ComposeVec4 · 接线图](art/node-010.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `x` | `FLOAT` | 浮点数 |
| 必填 | `y` | `FLOAT` | 浮点数 |
| 必填 | `z` | `FLOAT` | 浮点数 |
| 必填 | `w` | `FLOAT` | 浮点数 |
| 输出 1 | `VEC4` | `VEC4` | — |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
