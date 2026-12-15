# ComfyMath · Node reference

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `CM_Vec3BinaryOperation` · Menu `math/vec3`

![Vec3BinaryOperation · wiring diagram](../docs-cn/art/node-041.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Add` / `Sub` / `Cross` |
| Required | `a` | `VEC3` | — |
| Required | `b` | `VEC3` | — |
| Output 1 | `VEC3` | `VEC3` | — |

<a name="node-42"></a>

### Vec3ScalarOperation

Workflow ID `CM_Vec3ScalarOperation` · Menu `math/vec3`

![Vec3ScalarOperation · wiring diagram](../docs-cn/art/node-042.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Mul` / `Div` |
| Required | `a` | `VEC3` | — |
| Required | `b` | `FLOAT` | Float |
| Output 1 | `VEC3` | `VEC3` | — |

<a name="node-43"></a>

### Vec3ToScalarBinaryOperation

Workflow ID `CM_Vec3ToScalarBinaryOperation` · Menu `math/vec3`

![Vec3ToScalarBinaryOperation · wiring diagram](../docs-cn/art/node-043.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Dot` / `Distance` |
| Required | `a` | `VEC3` | — |
| Required | `b` | `VEC3` | — |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-44"></a>

### Vec3ToScalarUnaryOperation

Workflow ID `CM_Vec3ToScalarUnaryOperation` · Menu `math/vec3`

![Vec3ToScalarUnaryOperation · wiring diagram](../docs-cn/art/node-044.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | Dropdown |
| Required | `a` | `VEC3` | — |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-45"></a>

### Vec3UnaryCondition

Workflow ID `CM_Vec3UnaryCondition` · Menu `math/vec3`

![Vec3UnaryCondition · wiring diagram](../docs-cn/art/node-045.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `IsZero` / `IsNotZero` / `IsNormalized` / `IsNotNormalized` |
| Required | `a` | `VEC3` | — |
| Output 1 | `BOOL` | `BOOL` | — |

<a name="node-46"></a>

### Vec3UnaryOperation

Workflow ID `CM_Vec3UnaryOperation` · Menu `math/vec3`

![Vec3UnaryOperation · wiring diagram](../docs-cn/art/node-046.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Neg` / `Normalize` |
| Required | `a` | `VEC3` | — |
| Output 1 | `VEC3` | `VEC3` | — |

<a name="node-47"></a>

### Vec4BinaryCondition

Workflow ID `CM_Vec4BinaryCondition` · Menu `math/vec4`

![Vec4BinaryCondition · wiring diagram](../docs-cn/art/node-047.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Eq` / `Neq` |
| Required | `a` | `VEC4` | — |
| Required | `b` | `VEC4` | — |
| Output 1 | `BOOL` | `BOOL` | — |

<a name="node-48"></a>

### Vec4BinaryOperation

Workflow ID `CM_Vec4BinaryOperation` · Menu `math/vec4`

![Vec4BinaryOperation · wiring diagram](../docs-cn/art/node-048.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Add` / `Sub` / `Cross` |
| Required | `a` | `VEC4` | — |
| Required | `b` | `VEC4` | — |
| Output 1 | `VEC4` | `VEC4` | — |

<a name="node-49"></a>

### Vec4ScalarOperation

Workflow ID `CM_Vec4ScalarOperation` · Menu `math/vec4`

![Vec4ScalarOperation · wiring diagram](../docs-cn/art/node-049.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Mul` / `Div` |
| Required | `a` | `VEC4` | — |
| Required | `b` | `FLOAT` | Float |
| Output 1 | `VEC4` | `VEC4` | — |

<a name="node-50"></a>

### Vec4ToScalarBinaryOperation

Workflow ID `CM_Vec4ToScalarBinaryOperation` · Menu `math/vec4`

![Vec4ToScalarBinaryOperation · wiring diagram](../docs-cn/art/node-050.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Dot` / `Distance` |
| Required | `a` | `VEC4` | — |
| Required | `b` | `VEC4` | — |
| Output 1 | `FLOAT` | `FLOAT` | Float |

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)
