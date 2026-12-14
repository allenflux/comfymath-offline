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

```mermaid
flowchart LR
    N["Vec4ToScalarUnaryOperation"]
    A["op · COMBO<br/>a · VEC4"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `VEC4` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-52"></a>

### Vec4UnaryCondition

工作流标识 `CM_Vec4UnaryCondition`　·　菜单 `math/vec4`

```mermaid
flowchart LR
    N["Vec4UnaryCondition"]
    A["op · COMBO<br/>a · VEC4"] -->|必填| N
    N -->|输出| Z["BOOL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `IsZero` / `IsNotZero` / `IsNormalized` / `IsNotNormalized` |
| 必填 | `a` | `VEC4` | — |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-53"></a>

### Vec4UnaryOperation

工作流标识 `CM_Vec4UnaryOperation`　·　菜单 `math/vec4`

```mermaid
flowchart LR
    N["Vec4UnaryOperation"]
    A["op · COMBO<br/>a · VEC4"] -->|必填| N
    N -->|输出| Z["VEC4"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Neg` / `Normalize` |
| 必填 | `a` | `VEC4` | — |
| 输出 1 | `VEC4` | `VEC4` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)
