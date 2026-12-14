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

```mermaid
flowchart LR
    N["Vec3BinaryOperation"]
    A["op · COMBO<br/>a · VEC3<br/>b · VEC3"] -->|必填| N
    N -->|输出| Z["VEC3"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Add` / `Sub` / `Cross` |
| 必填 | `a` | `VEC3` | — |
| 必填 | `b` | `VEC3` | — |
| 输出 1 | `VEC3` | `VEC3` | — |

<a name="node-42"></a>

### Vec3ScalarOperation

工作流标识 `CM_Vec3ScalarOperation`　·　菜单 `math/vec3`

```mermaid
flowchart LR
    N["Vec3ScalarOperation"]
    A["op · COMBO<br/>a · VEC3<br/>b · FLOAT"] -->|必填| N
    N -->|输出| Z["VEC3"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Mul` / `Div` |
| 必填 | `a` | `VEC3` | — |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `VEC3` | `VEC3` | — |

<a name="node-43"></a>

### Vec3ToScalarBinaryOperation

工作流标识 `CM_Vec3ToScalarBinaryOperation`　·　菜单 `math/vec3`

```mermaid
flowchart LR
    N["Vec3ToScalarBinaryOperation"]
    A["op · COMBO<br/>a · VEC3<br/>b · VEC3"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Dot` / `Distance` |
| 必填 | `a` | `VEC3` | — |
| 必填 | `b` | `VEC3` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-44"></a>

### Vec3ToScalarUnaryOperation

工作流标识 `CM_Vec3ToScalarUnaryOperation`　·　菜单 `math/vec3`

```mermaid
flowchart LR
    N["Vec3ToScalarUnaryOperation"]
    A["op · COMBO<br/>a · VEC3"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `VEC3` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-45"></a>

### Vec3UnaryCondition

工作流标识 `CM_Vec3UnaryCondition`　·　菜单 `math/vec3`

```mermaid
flowchart LR
    N["Vec3UnaryCondition"]
    A["op · COMBO<br/>a · VEC3"] -->|必填| N
    N -->|输出| Z["BOOL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `IsZero` / `IsNotZero` / `IsNormalized` / `IsNotNormalized` |
| 必填 | `a` | `VEC3` | — |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-46"></a>

### Vec3UnaryOperation

工作流标识 `CM_Vec3UnaryOperation`　·　菜单 `math/vec3`

```mermaid
flowchart LR
    N["Vec3UnaryOperation"]
    A["op · COMBO<br/>a · VEC3"] -->|必填| N
    N -->|输出| Z["VEC3"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Neg` / `Normalize` |
| 必填 | `a` | `VEC3` | — |
| 输出 1 | `VEC3` | `VEC3` | — |

<a name="node-47"></a>

### Vec4BinaryCondition

工作流标识 `CM_Vec4BinaryCondition`　·　菜单 `math/vec4`

```mermaid
flowchart LR
    N["Vec4BinaryCondition"]
    A["op · COMBO<br/>a · VEC4<br/>b · VEC4"] -->|必填| N
    N -->|输出| Z["BOOL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Eq` / `Neq` |
| 必填 | `a` | `VEC4` | — |
| 必填 | `b` | `VEC4` | — |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-48"></a>

### Vec4BinaryOperation

工作流标识 `CM_Vec4BinaryOperation`　·　菜单 `math/vec4`

```mermaid
flowchart LR
    N["Vec4BinaryOperation"]
    A["op · COMBO<br/>a · VEC4<br/>b · VEC4"] -->|必填| N
    N -->|输出| Z["VEC4"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Add` / `Sub` / `Cross` |
| 必填 | `a` | `VEC4` | — |
| 必填 | `b` | `VEC4` | — |
| 输出 1 | `VEC4` | `VEC4` | — |

<a name="node-49"></a>

### Vec4ScalarOperation

工作流标识 `CM_Vec4ScalarOperation`　·　菜单 `math/vec4`

```mermaid
flowchart LR
    N["Vec4ScalarOperation"]
    A["op · COMBO<br/>a · VEC4<br/>b · FLOAT"] -->|必填| N
    N -->|输出| Z["VEC4"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Mul` / `Div` |
| 必填 | `a` | `VEC4` | — |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `VEC4` | `VEC4` | — |

<a name="node-50"></a>

### Vec4ToScalarBinaryOperation

工作流标识 `CM_Vec4ToScalarBinaryOperation`　·　菜单 `math/vec4`

```mermaid
flowchart LR
    N["Vec4ToScalarBinaryOperation"]
    A["op · COMBO<br/>a · VEC4<br/>b · VEC4"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Dot` / `Distance` |
| 必填 | `a` | `VEC4` | — |
| 必填 | `b` | `VEC4` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)
