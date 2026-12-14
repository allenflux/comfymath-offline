# ComfyMath · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Vec4ToScalarUnaryOperation](#node-51) | `CM_Vec4ToScalarUnaryOperation` | 2 / 0 | `FLOAT` |
| [Vec4UnaryCondition](#node-52) | `CM_Vec4UnaryCondition` | 2 / 0 | `BOOL` |
| [Vec4UnaryOperation](#node-53) | `CM_Vec4UnaryOperation` | 2 / 0 | `VEC4` |

<a name="node-51"></a>

### Vec4ToScalarUnaryOperation

工作流标识 `CM_Vec4ToScalarUnaryOperation`　·　菜单 `math/vec4`

![Vec4ToScalarUnaryOperation · 接线图](art/node-051.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `VEC4` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-52"></a>

### Vec4UnaryCondition

工作流标识 `CM_Vec4UnaryCondition`　·　菜单 `math/vec4`

![Vec4UnaryCondition · 接线图](art/node-052.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `IsZero` / `IsNotZero` / `IsNormalized` / `IsNotNormalized` |
| 必填 | `a` | `VEC4` | — |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-53"></a>

### Vec4UnaryOperation

工作流标识 `CM_Vec4UnaryOperation`　·　菜单 `math/vec4`

![Vec4UnaryOperation · 接线图](art/node-053.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Neg` / `Normalize` |
| 必填 | `a` | `VEC4` | — |
| 输出 1 | `VEC4` | `VEC4` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)
