# ComfyMath · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [NumberUnaryCondition](#node-1) | `CM_NumberUnaryCondition` | 2 / 0 | `BOOL` |
| [BoolBinaryOperation](#node-2) | `CM_BoolBinaryOperation` | 3 / 0 | `BOOLEAN` |
| [BoolUnaryOperation](#node-3) | `CM_BoolUnaryOperation` | 2 / 0 | `BOOLEAN` |
| [BoolToInt](#node-4) | `CM_BoolToInt` | 1 / 0 | `INT` |
| [BreakoutVec2](#node-5) | `CM_BreakoutVec2` | 1 / 0 | `FLOAT` |
| [BreakoutVec3](#node-6) | `CM_BreakoutVec3` | 1 / 0 | `FLOAT` |
| [BreakoutVec4](#node-7) | `CM_BreakoutVec4` | 1 / 0 | `FLOAT` |
| [ComposeVec2](#node-8) | `CM_ComposeVec2` | 2 / 0 | `VEC2` |
| [ComposeVec3](#node-9) | `CM_ComposeVec3` | 3 / 0 | `VEC3` |
| [ComposeVec4](#node-10) | `CM_ComposeVec4` | 4 / 0 | `VEC4` |

<a name="node-1"></a>

### NumberUnaryCondition

工作流标识 `CM_NumberUnaryCondition`　·　菜单 `math/Number`

```mermaid
flowchart LR
    N["NumberUnaryCondition"]
    A["op · COMBO<br/>a · NUMBER"] -->|必填| N
    N -->|输出| Z["BOOL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `NUMBER` | — |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-2"></a>

### BoolBinaryOperation

工作流标识 `CM_BoolBinaryOperation`　·　菜单 `math/bool`

```mermaid
flowchart LR
    N["BoolBinaryOperation"]
    A["op · COMBO<br/>a · BOOLEAN<br/>b · BOOLEAN"] -->|必填| N
    N -->|输出| Z["BOOLEAN"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Nor` / `Xor` / `Nand` / `And` / `Xnor` / `Or` / `Eq` / `Neq` |
| 必填 | `a` | `BOOLEAN` | 布尔值 |
| 必填 | `b` | `BOOLEAN` | 布尔值 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |

<a name="node-3"></a>

### BoolUnaryOperation

工作流标识 `CM_BoolUnaryOperation`　·　菜单 `math/bool`

```mermaid
flowchart LR
    N["BoolUnaryOperation"]
    A["op · COMBO<br/>a · BOOLEAN"] -->|必填| N
    N -->|输出| Z["BOOLEAN"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `BOOLEAN` | 布尔值 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |

<a name="node-4"></a>

### BoolToInt

工作流标识 `CM_BoolToInt`　·　菜单 `math/conversion`

```mermaid
flowchart LR
    N["BoolToInt"]
    A["a · BOOLEAN"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `BOOLEAN` | 布尔值 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-5"></a>

### BreakoutVec2

工作流标识 `CM_BreakoutVec2`　·　菜单 `math/conversion`

```mermaid
flowchart LR
    N["BreakoutVec2"]
    A["a · VEC2"] -->|必填| N
    N -->|输出| Z["FLOAT<br/>FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `VEC2` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-6"></a>

### BreakoutVec3

工作流标识 `CM_BreakoutVec3`　·　菜单 `math/conversion`

```mermaid
flowchart LR
    N["BreakoutVec3"]
    A["a · VEC3"] -->|必填| N
    N -->|输出| Z["FLOAT<br/>FLOAT<br/>FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `VEC3` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 3 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-7"></a>

### BreakoutVec4

工作流标识 `CM_BreakoutVec4`　·　菜单 `math/conversion`

```mermaid
flowchart LR
    N["BreakoutVec4"]
    A["a · VEC4"] -->|必填| N
    N -->|输出| Z["FLOAT<br/>FLOAT<br/>FLOAT<br/>FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `VEC4` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 3 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 4 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-8"></a>

### ComposeVec2

工作流标识 `CM_ComposeVec2`　·　菜单 `math/conversion`

```mermaid
flowchart LR
    N["ComposeVec2"]
    A["x · FLOAT<br/>y · FLOAT"] -->|必填| N
    N -->|输出| Z["VEC2"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `x` | `FLOAT` | 浮点数 |
| 必填 | `y` | `FLOAT` | 浮点数 |
| 输出 1 | `VEC2` | `VEC2` | — |

<a name="node-9"></a>

### ComposeVec3

工作流标识 `CM_ComposeVec3`　·　菜单 `math/conversion`

```mermaid
flowchart LR
    N["ComposeVec3"]
    A["x · FLOAT<br/>y · FLOAT<br/>z · FLOAT"] -->|必填| N
    N -->|输出| Z["VEC3"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `x` | `FLOAT` | 浮点数 |
| 必填 | `y` | `FLOAT` | 浮点数 |
| 必填 | `z` | `FLOAT` | 浮点数 |
| 输出 1 | `VEC3` | `VEC3` | — |

<a name="node-10"></a>

### ComposeVec4

工作流标识 `CM_ComposeVec4`　·　菜单 `math/conversion`

```mermaid
flowchart LR
    N["ComposeVec4"]
    A["x · FLOAT<br/>y · FLOAT<br/>z · FLOAT<br/>w · FLOAT"] -->|必填| N
    N -->|输出| Z["VEC4"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `x` | `FLOAT` | 浮点数 |
| 必填 | `y` | `FLOAT` | 浮点数 |
| 必填 | `z` | `FLOAT` | 浮点数 |
| 必填 | `w` | `FLOAT` | 浮点数 |
| 输出 1 | `VEC4` | `VEC4` | — |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
