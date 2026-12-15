# ComfyMath · Node reference

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `CM_NumberBinaryOperation` · Menu `math/number`

![NumberBinaryOperation · wiring diagram](../docs-cn/art/node-031.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | Dropdown |
| Required | `a` | `NUMBER` | — |
| Required | `b` | `NUMBER` | — |
| Output 1 | `NUMBER` | `NUMBER` | — |

<a name="node-32"></a>

### NumberUnaryOperation

Workflow ID `CM_NumberUnaryOperation` · Menu `math/number`

![NumberUnaryOperation · wiring diagram](../docs-cn/art/node-032.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | Dropdown |
| Required | `a` | `NUMBER` | — |
| Output 1 | `NUMBER` | `NUMBER` | — |

<a name="node-33"></a>

### Vec2BinaryCondition

Workflow ID `CM_Vec2BinaryCondition` · Menu `math/vec2`

![Vec2BinaryCondition · wiring diagram](../docs-cn/art/node-033.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Eq` / `Neq` |
| Required | `a` | `VEC2` | — |
| Required | `b` | `VEC2` | — |
| Output 1 | `BOOL` | `BOOL` | — |

<a name="node-34"></a>

### Vec2BinaryOperation

Workflow ID `CM_Vec2BinaryOperation` · Menu `math/vec2`

![Vec2BinaryOperation · wiring diagram](../docs-cn/art/node-034.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Add` / `Sub` / `Cross` |
| Required | `a` | `VEC2` | — |
| Required | `b` | `VEC2` | — |
| Output 1 | `VEC2` | `VEC2` | — |

<a name="node-35"></a>

### Vec2ScalarOperation

Workflow ID `CM_Vec2ScalarOperation` · Menu `math/vec2`

![Vec2ScalarOperation · wiring diagram](../docs-cn/art/node-035.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Mul` / `Div` |
| Required | `a` | `VEC2` | — |
| Required | `b` | `FLOAT` | Float |
| Output 1 | `VEC2` | `VEC2` | — |

<a name="node-36"></a>

### Vec2ToScalarBinaryOperation

Workflow ID `CM_Vec2ToScalarBinaryOperation` · Menu `math/vec2`

![Vec2ToScalarBinaryOperation · wiring diagram](../docs-cn/art/node-036.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Dot` / `Distance` |
| Required | `a` | `VEC2` | — |
| Required | `b` | `VEC2` | — |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-37"></a>

### Vec2ToScalarUnaryOperation

Workflow ID `CM_Vec2ToScalarUnaryOperation` · Menu `math/vec2`

![Vec2ToScalarUnaryOperation · wiring diagram](../docs-cn/art/node-037.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | Dropdown |
| Required | `a` | `VEC2` | — |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-38"></a>

### Vec2UnaryCondition

Workflow ID `CM_Vec2UnaryCondition` · Menu `math/vec2`

![Vec2UnaryCondition · wiring diagram](../docs-cn/art/node-038.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `IsZero` / `IsNotZero` / `IsNormalized` / `IsNotNormalized` |
| Required | `a` | `VEC2` | — |
| Output 1 | `BOOL` | `BOOL` | — |

<a name="node-39"></a>

### Vec2UnaryOperation

Workflow ID `CM_Vec2UnaryOperation` · Menu `math/vec2`

![Vec2UnaryOperation · wiring diagram](../docs-cn/art/node-039.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Neg` / `Normalize` |
| Required | `a` | `VEC2` | — |
| Output 1 | `VEC2` | `VEC2` | — |

<a name="node-40"></a>

### Vec3BinaryCondition

Workflow ID `CM_Vec3BinaryCondition` · Menu `math/vec3`

![Vec3BinaryCondition · wiring diagram](../docs-cn/art/node-040.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Eq` / `Neq` |
| Required | `a` | `VEC3` | — |
| Required | `b` | `VEC3` | — |
| Output 1 | `BOOL` | `BOOL` | — |

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)
