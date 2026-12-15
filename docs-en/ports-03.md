# ComfyMath · Node reference

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `CM_FloatUnaryOperation` · Menu `math/float`

![FloatUnaryOperation · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | Dropdown |
| Required | `a` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-22"></a>

### NumberBinaryCondition

Workflow ID `CM_NumberBinaryCondition` · Menu `math/float`

![NumberBinaryCondition · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Eq` / `Neq` / `Gt` / `Gte` / `Lt` / `Lte` |
| Required | `a` | `NUMBER` | — |
| Required | `b` | `NUMBER` | — |
| Output 1 | `BOOL` | `BOOL` | — |

<a name="node-23"></a>

### NearestSDXLExtendedResolution

Workflow ID `CM_NearestSDXLExtendedResolution` · Menu `math/graphics`

![NearestSDXLExtendedResolution · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |

<a name="node-24"></a>

### NearestSDXLResolution

Workflow ID `CM_NearestSDXLResolution` · Menu `math/graphics`

![NearestSDXLResolution · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |

<a name="node-25"></a>

### SDXLExtendedResolution

Workflow ID `CM_SDXLExtendedResolution` · Menu `math/graphics`

![SDXLExtendedResolution · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `resolution` | `COMBO` | Dropdown |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |

<a name="node-26"></a>

### SDXLResolution

Workflow ID `CM_SDXLResolution` · Menu `math/graphics`

![SDXLResolution · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `resolution` | `COMBO` | Dropdown |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |

<a name="node-27"></a>

### IntBinaryCondition

Workflow ID `CM_IntBinaryCondition` · Menu `math/int`

![IntBinaryCondition · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Eq` / `Neq` / `Gt` / `Lt` / `Geq` / `Leq` |
| Required | `a` | `INT` | Integer |
| Required | `b` | `INT` | Integer |
| Output 1 | `BOOL` | `BOOL` | — |

<a name="node-28"></a>

### IntBinaryOperation

Workflow ID `CM_IntBinaryOperation` · Menu `math/int`

![IntBinaryOperation · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | Dropdown |
| Required | `a` | `INT` | Integer |
| Required | `b` | `INT` | Integer |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-29"></a>

### IntUnaryCondition

Workflow ID `CM_IntUnaryCondition` · Menu `math/int`

![IntUnaryCondition · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `IsZero` / `IsNonZero` / `IsPositive` / `IsNegative` / `IsEven` / `IsOdd` |
| Required | `a` | `INT` | Integer |
| Output 1 | `BOOL` | `BOOL` | — |

<a name="node-30"></a>

### IntUnaryOperation

Workflow ID `CM_IntUnaryOperation` · Menu `math/int`

![IntUnaryOperation · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Abs` / `Neg` / `Inc` / `Dec` / `Sqr` / `Cube` / `Not` / `Factorial` |
| Required | `a` | `INT` | Integer |
| Output 1 | `INT` | `INT` | Integer |

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)
