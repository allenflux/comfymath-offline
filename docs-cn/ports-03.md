# ComfyMath · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [FloatUnaryOperation](#node-21) | `CM_FloatUnaryOperation` | 2 / 0 | `FLOAT` |
| [NumberBinaryCondition](#node-22) | `CM_NumberBinaryCondition` | 3 / 0 | `BOOL` |
| [NearestSDXLExtendedResolution](#node-23) | `CM_NearestSDXLExtendedResolution` | 1 / 0 | `INT` |
| [NearestSDXLResolution](#node-24) | `CM_NearestSDXLResolution` | 1 / 0 | `INT` |
| [SDXLExtendedResolution](#node-25) | `CM_SDXLExtendedResolution` | 1 / 0 | `INT` |
| [SDXLResolution](#node-26) | `CM_SDXLResolution` | 1 / 0 | `INT` |
| [IntBinaryCondition](#node-27) | `CM_IntBinaryCondition` | 3 / 0 | `BOOL` |
| [IntBinaryOperation](#node-28) | `CM_IntBinaryOperation` | 3 / 0 | `INT` |
| [IntUnaryCondition](#node-29) | `CM_IntUnaryCondition` | 2 / 0 | `BOOL` |
| [IntUnaryOperation](#node-30) | `CM_IntUnaryOperation` | 2 / 0 | `INT` |

<a name="node-21"></a>

### FloatUnaryOperation

工作流标识 `CM_FloatUnaryOperation`　·　菜单 `math/float`

![FloatUnaryOperation · 接线图](art/node-021.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-22"></a>

### NumberBinaryCondition

工作流标识 `CM_NumberBinaryCondition`　·　菜单 `math/float`

![NumberBinaryCondition · 接线图](art/node-022.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Eq` / `Neq` / `Gt` / `Gte` / `Lt` / `Lte` |
| 必填 | `a` | `NUMBER` | — |
| 必填 | `b` | `NUMBER` | — |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-23"></a>

### NearestSDXLExtendedResolution

工作流标识 `CM_NearestSDXLExtendedResolution`　·　菜单 `math/graphics`

![NearestSDXLExtendedResolution · 接线图](art/node-023.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

<a name="node-24"></a>

### NearestSDXLResolution

工作流标识 `CM_NearestSDXLResolution`　·　菜单 `math/graphics`

![NearestSDXLResolution · 接线图](art/node-024.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

<a name="node-25"></a>

### SDXLExtendedResolution

工作流标识 `CM_SDXLExtendedResolution`　·　菜单 `math/graphics`

![SDXLExtendedResolution · 接线图](art/node-025.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `resolution` | `COMBO` | 下拉选项 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

<a name="node-26"></a>

### SDXLResolution

工作流标识 `CM_SDXLResolution`　·　菜单 `math/graphics`

![SDXLResolution · 接线图](art/node-026.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `resolution` | `COMBO` | 下拉选项 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

<a name="node-27"></a>

### IntBinaryCondition

工作流标识 `CM_IntBinaryCondition`　·　菜单 `math/int`

![IntBinaryCondition · 接线图](art/node-027.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Eq` / `Neq` / `Gt` / `Lt` / `Geq` / `Leq` |
| 必填 | `a` | `INT` | 整数 |
| 必填 | `b` | `INT` | 整数 |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-28"></a>

### IntBinaryOperation

工作流标识 `CM_IntBinaryOperation`　·　菜单 `math/int`

![IntBinaryOperation · 接线图](art/node-028.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `INT` | 整数 |
| 必填 | `b` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-29"></a>

### IntUnaryCondition

工作流标识 `CM_IntUnaryCondition`　·　菜单 `math/int`

![IntUnaryCondition · 接线图](art/node-029.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `IsZero` / `IsNonZero` / `IsPositive` / `IsNegative` / `IsEven` / `IsOdd` |
| 必填 | `a` | `INT` | 整数 |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-30"></a>

### IntUnaryOperation

工作流标识 `CM_IntUnaryOperation`　·　菜单 `math/int`

![IntUnaryOperation · 接线图](art/node-030.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Abs` / `Neg` / `Inc` / `Dec` / `Sqr` / `Cube` / `Not` / `Factorial` |
| 必填 | `a` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
