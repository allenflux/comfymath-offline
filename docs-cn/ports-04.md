# ComfyMath · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [NumberBinaryOperation](#node-31) | `CM_NumberBinaryOperation` | 3 / 0 | `NUMBER` |
| [NumberUnaryOperation](#node-32) | `CM_NumberUnaryOperation` | 2 / 0 | `NUMBER` |
| [Vec2BinaryCondition](#node-33) | `CM_Vec2BinaryCondition` | 3 / 0 | `BOOL` |
| [Vec2BinaryOperation](#node-34) | `CM_Vec2BinaryOperation` | 3 / 0 | `VEC2` |
| [Vec2ScalarOperation](#node-35) | `CM_Vec2ScalarOperation` | 3 / 0 | `VEC2` |
| [Vec2ToScalarBinaryOperation](#node-36) | `CM_Vec2ToScalarBinaryOperation` | 3 / 0 | `FLOAT` |
| [Vec2ToScalarUnaryOperation](#node-37) | `CM_Vec2ToScalarUnaryOperation` | 2 / 0 | `FLOAT` |
| [Vec2UnaryCondition](#node-38) | `CM_Vec2UnaryCondition` | 2 / 0 | `BOOL` |
| [Vec2UnaryOperation](#node-39) | `CM_Vec2UnaryOperation` | 2 / 0 | `VEC2` |
| [Vec3BinaryCondition](#node-40) | `CM_Vec3BinaryCondition` | 3 / 0 | `BOOL` |

<a name="node-31"></a>

### NumberBinaryOperation

工作流标识 `CM_NumberBinaryOperation`　·　菜单 `math/number`

![NumberBinaryOperation · 接线图](art/node-031.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `NUMBER` | — |
| 必填 | `b` | `NUMBER` | — |
| 输出 1 | `NUMBER` | `NUMBER` | — |

<a name="node-32"></a>

### NumberUnaryOperation

工作流标识 `CM_NumberUnaryOperation`　·　菜单 `math/number`

![NumberUnaryOperation · 接线图](art/node-032.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `NUMBER` | — |
| 输出 1 | `NUMBER` | `NUMBER` | — |

<a name="node-33"></a>

### Vec2BinaryCondition

工作流标识 `CM_Vec2BinaryCondition`　·　菜单 `math/vec2`

![Vec2BinaryCondition · 接线图](art/node-033.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Eq` / `Neq` |
| 必填 | `a` | `VEC2` | — |
| 必填 | `b` | `VEC2` | — |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-34"></a>

### Vec2BinaryOperation

工作流标识 `CM_Vec2BinaryOperation`　·　菜单 `math/vec2`

![Vec2BinaryOperation · 接线图](art/node-034.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Add` / `Sub` / `Cross` |
| 必填 | `a` | `VEC2` | — |
| 必填 | `b` | `VEC2` | — |
| 输出 1 | `VEC2` | `VEC2` | — |

<a name="node-35"></a>

### Vec2ScalarOperation

工作流标识 `CM_Vec2ScalarOperation`　·　菜单 `math/vec2`

![Vec2ScalarOperation · 接线图](art/node-035.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Mul` / `Div` |
| 必填 | `a` | `VEC2` | — |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `VEC2` | `VEC2` | — |

<a name="node-36"></a>

### Vec2ToScalarBinaryOperation

工作流标识 `CM_Vec2ToScalarBinaryOperation`　·　菜单 `math/vec2`

![Vec2ToScalarBinaryOperation · 接线图](art/node-036.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Dot` / `Distance` |
| 必填 | `a` | `VEC2` | — |
| 必填 | `b` | `VEC2` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-37"></a>

### Vec2ToScalarUnaryOperation

工作流标识 `CM_Vec2ToScalarUnaryOperation`　·　菜单 `math/vec2`

![Vec2ToScalarUnaryOperation · 接线图](art/node-037.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `VEC2` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-38"></a>

### Vec2UnaryCondition

工作流标识 `CM_Vec2UnaryCondition`　·　菜单 `math/vec2`

![Vec2UnaryCondition · 接线图](art/node-038.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `IsZero` / `IsNotZero` / `IsNormalized` / `IsNotNormalized` |
| 必填 | `a` | `VEC2` | — |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-39"></a>

### Vec2UnaryOperation

工作流标识 `CM_Vec2UnaryOperation`　·　菜单 `math/vec2`

![Vec2UnaryOperation · 接线图](art/node-039.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Neg` / `Normalize` |
| 必填 | `a` | `VEC2` | — |
| 输出 1 | `VEC2` | `VEC2` | — |

<a name="node-40"></a>

### Vec3BinaryCondition

工作流标识 `CM_Vec3BinaryCondition`　·　菜单 `math/vec3`

![Vec3BinaryCondition · 接线图](art/node-040.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Eq` / `Neq` |
| 必填 | `a` | `VEC3` | — |
| 必填 | `b` | `VEC3` | — |
| 输出 1 | `BOOL` | `BOOL` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)
