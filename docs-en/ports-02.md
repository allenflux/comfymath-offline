# ComfyMath · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [FloatToInt](#node-11) | `CM_FloatToInt` | 1 / 0 | `INT` |
| [FloatToNumber](#node-12) | `CM_FloatToNumber` | 1 / 0 | `NUMBER` |
| [IntToBool](#node-13) | `CM_IntToBool` | 1 / 0 | `BOOLEAN` |
| [IntToFloat](#node-14) | `CM_IntToFloat` | 1 / 0 | `FLOAT` |
| [IntToNumber](#node-15) | `CM_IntToNumber` | 1 / 0 | `NUMBER` |
| [NumberToFloat](#node-16) | `CM_NumberToFloat` | 1 / 0 | `FLOAT` |
| [NumberToInt](#node-17) | `CM_NumberToInt` | 1 / 0 | `INT` |
| [FloatBinaryCondition](#node-18) | `CM_FloatBinaryCondition` | 3 / 0 | `BOOLEAN` |
| [FloatBinaryOperation](#node-19) | `CM_FloatBinaryOperation` | 3 / 0 | `FLOAT` |
| [FloatUnaryCondition](#node-20) | `CM_FloatUnaryCondition` | 2 / 0 | `BOOLEAN` |

<a name="node-11"></a>

### FloatToInt

Workflow ID `CM_FloatToInt` · Menu `math/conversion`

![FloatToInt · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `FLOAT` | Float |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-12"></a>

### FloatToNumber

Workflow ID `CM_FloatToNumber` · Menu `math/conversion`

![FloatToNumber · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `FLOAT` | Float |
| Output 1 | `NUMBER` | `NUMBER` | — |

<a name="node-13"></a>

### IntToBool

Workflow ID `CM_IntToBool` · Menu `math/conversion`

![IntToBool · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `INT` | Integer |
| Output 1 | `BOOLEAN` | `BOOLEAN` | Boolean |

<a name="node-14"></a>

### IntToFloat

Workflow ID `CM_IntToFloat` · Menu `math/conversion`

![IntToFloat · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `INT` | Integer |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-15"></a>

### IntToNumber

Workflow ID `CM_IntToNumber` · Menu `math/conversion`

![IntToNumber · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `INT` | Integer |
| Output 1 | `NUMBER` | `NUMBER` | — |

<a name="node-16"></a>

### NumberToFloat

Workflow ID `CM_NumberToFloat` · Menu `math/conversion`

![NumberToFloat · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `NUMBER` | — |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-17"></a>

### NumberToInt

Workflow ID `CM_NumberToInt` · Menu `math/conversion`

![NumberToInt · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `NUMBER` | — |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-18"></a>

### FloatBinaryCondition

Workflow ID `CM_FloatBinaryCondition` · Menu `math/float`

![FloatBinaryCondition · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Eq` / `Neq` / `Gt` / `Gte` / `Lt` / `Lte` |
| Required | `a` | `FLOAT` | Float |
| Required | `b` | `FLOAT` | Float |
| Output 1 | `BOOLEAN` | `BOOLEAN` | Boolean |

<a name="node-19"></a>

### FloatBinaryOperation

Workflow ID `CM_FloatBinaryOperation` · Menu `math/float`

![FloatBinaryOperation · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | Dropdown |
| Required | `a` | `FLOAT` | Float |
| Required | `b` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-20"></a>

### FloatUnaryCondition

Workflow ID `CM_FloatUnaryCondition` · Menu `math/float`

![FloatUnaryCondition · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | Dropdown |
| Required | `a` | `FLOAT` | Float |
| Output 1 | `BOOLEAN` | `BOOLEAN` | Boolean |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
