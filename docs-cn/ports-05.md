# ComfyMath · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Vec3BinaryOperation](#node-41) | `CM_Vec3BinaryOperation` | 3 / 0 | `VEC3` |
| [Vec3ScalarOperation](#node-42) | `CM_Vec3ScalarOperation` | 3 / 0 | `VEC3` |
| [Vec3ToScalarBinaryOperation](#node-43) | `CM_Vec3ToScalarBinaryOperation` | 3 / 0 | `FLOAT` |
| [Vec3ToScalarUnaryOperation](#node-44) | `CM_Vec3ToScalarUnaryOperation` | 2 / 0 | `FLOAT` |
| [Vec3UnaryCondition](#node-45) | `CM_Vec3UnaryCondition` | 2 / 0 | `BOOL` |
| [Vec3UnaryOperation](#node-46) | `CM_Vec3UnaryOperation` | 2 / 0 | `VEC3` |
| [Vec4BinaryCondition](#node-47) | `CM_Vec4BinaryCondition` | 3 / 0 | `BOOL` |
| [Vec4BinaryOperation](#node-48) | `CM_Vec4BinaryOperation` | 3 / 0 | `VEC4` |
| [Vec4ScalarOperation](#node-49) | `CM_Vec4ScalarOperation` | 3 / 0 | `VEC4` |
| [Vec4ToScalarBinaryOperation](#node-50) | `CM_Vec4ToScalarBinaryOperation` | 3 / 0 | `FLOAT` |

<a name="node-41"></a>

### Vec3BinaryOperation

工作流标识 `CM_Vec3BinaryOperation`　·　菜单 `math/vec3`

![Vec3BinaryOperation · 接线图](art/node-041.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Add` / `Sub` / `Cross` |
| 必填 | `a` | `VEC3` | — |
| 必填 | `b` | `VEC3` | — |
| 输出 1 | `VEC3` | `VEC3` | — |

<a name="node-42"></a>

### Vec3ScalarOperation

工作流标识 `CM_Vec3ScalarOperation`　·　菜单 `math/vec3`

![Vec3ScalarOperation · 接线图](art/node-042.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Mul` / `Div` |
| 必填 | `a` | `VEC3` | — |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `VEC3` | `VEC3` | — |

<a name="node-43"></a>

### Vec3ToScalarBinaryOperation

工作流标识 `CM_Vec3ToScalarBinaryOperation`　·　菜单 `math/vec3`

![Vec3ToScalarBinaryOperation · 接线图](art/node-043.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Dot` / `Distance` |
| 必填 | `a` | `VEC3` | — |
| 必填 | `b` | `VEC3` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-44"></a>

### Vec3ToScalarUnaryOperation

工作流标识 `CM_Vec3ToScalarUnaryOperation`　·　菜单 `math/vec3`

![Vec3ToScalarUnaryOperation · 接线图](art/node-044.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `VEC3` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-45"></a>

### Vec3UnaryCondition

工作流标识 `CM_Vec3UnaryCondition`　·　菜单 `math/vec3`

![Vec3UnaryCondition · 接线图](art/node-045.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `IsZero` / `IsNotZero` / `IsNormalized` / `IsNotNormalized` |
| 必填 | `a` | `VEC3` | — |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-46"></a>

### Vec3UnaryOperation

工作流标识 `CM_Vec3UnaryOperation`　·　菜单 `math/vec3`

![Vec3UnaryOperation · 接线图](art/node-046.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Neg` / `Normalize` |
| 必填 | `a` | `VEC3` | — |
| 输出 1 | `VEC3` | `VEC3` | — |

<a name="node-47"></a>

### Vec4BinaryCondition

工作流标识 `CM_Vec4BinaryCondition`　·　菜单 `math/vec4`

![Vec4BinaryCondition · 接线图](art/node-047.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Eq` / `Neq` |
| 必填 | `a` | `VEC4` | — |
| 必填 | `b` | `VEC4` | — |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-48"></a>

### Vec4BinaryOperation

工作流标识 `CM_Vec4BinaryOperation`　·　菜单 `math/vec4`

![Vec4BinaryOperation · 接线图](art/node-048.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Add` / `Sub` / `Cross` |
| 必填 | `a` | `VEC4` | — |
| 必填 | `b` | `VEC4` | — |
| 输出 1 | `VEC4` | `VEC4` | — |

<a name="node-49"></a>

### Vec4ScalarOperation

工作流标识 `CM_Vec4ScalarOperation`　·　菜单 `math/vec4`

![Vec4ScalarOperation · 接线图](art/node-049.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Mul` / `Div` |
| 必填 | `a` | `VEC4` | — |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `VEC4` | `VEC4` | — |

<a name="node-50"></a>

### Vec4ToScalarBinaryOperation

工作流标识 `CM_Vec4ToScalarBinaryOperation`　·　菜单 `math/vec4`

![Vec4ToScalarBinaryOperation · 接线图](art/node-050.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Dot` / `Distance` |
| 必填 | `a` | `VEC4` | — |
| 必填 | `b` | `VEC4` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)
