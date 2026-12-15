# ComfyMath · Node reference

[Node index](nodes.md) · [Previous](ports-05.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Vec4ToScalarUnaryOperation](#node-51) | `CM_Vec4ToScalarUnaryOperation` | 2 / 0 | `FLOAT` |
| [Vec4UnaryCondition](#node-52) | `CM_Vec4UnaryCondition` | 2 / 0 | `BOOL` |
| [Vec4UnaryOperation](#node-53) | `CM_Vec4UnaryOperation` | 2 / 0 | `VEC4` |

<a name="node-51"></a>

### Vec4ToScalarUnaryOperation

Workflow ID `CM_Vec4ToScalarUnaryOperation` · Menu `math/vec4`

![Vec4ToScalarUnaryOperation · wiring diagram](../docs-cn/art/node-051.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | Dropdown |
| Required | `a` | `VEC4` | — |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-52"></a>

### Vec4UnaryCondition

Workflow ID `CM_Vec4UnaryCondition` · Menu `math/vec4`

![Vec4UnaryCondition · wiring diagram](../docs-cn/art/node-052.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `IsZero` / `IsNotZero` / `IsNormalized` / `IsNotNormalized` |
| Required | `a` | `VEC4` | — |
| Output 1 | `BOOL` | `BOOL` | — |

<a name="node-53"></a>

### Vec4UnaryOperation

Workflow ID `CM_Vec4UnaryOperation` · Menu `math/vec4`

![Vec4UnaryOperation · wiring diagram](../docs-cn/art/node-053.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `op` | `COMBO` | `Neg` / `Normalize` |
| Required | `a` | `VEC4` | — |
| Output 1 | `VEC4` | `VEC4` | — |

[Node index](nodes.md) · [Previous](ports-05.md)
