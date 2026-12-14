# ComfyMath · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `CM_FloatToInt`　·　菜单 `math/conversion`

```mermaid
flowchart LR
    N["FloatToInt"]
    A["a · FLOAT"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 浮点数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-12"></a>

### FloatToNumber

工作流标识 `CM_FloatToNumber`　·　菜单 `math/conversion`

```mermaid
flowchart LR
    N["FloatToNumber"]
    A["a · FLOAT"] -->|必填| N
    N -->|输出| Z["NUMBER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 浮点数 |
| 输出 1 | `NUMBER` | `NUMBER` | — |

<a name="node-13"></a>

### IntToBool

工作流标识 `CM_IntToBool`　·　菜单 `math/conversion`

```mermaid
flowchart LR
    N["IntToBool"]
    A["a · INT"] -->|必填| N
    N -->|输出| Z["BOOLEAN"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `INT` | 整数 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |

<a name="node-14"></a>

### IntToFloat

工作流标识 `CM_IntToFloat`　·　菜单 `math/conversion`

```mermaid
flowchart LR
    N["IntToFloat"]
    A["a · INT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `INT` | 整数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-15"></a>

### IntToNumber

工作流标识 `CM_IntToNumber`　·　菜单 `math/conversion`

```mermaid
flowchart LR
    N["IntToNumber"]
    A["a · INT"] -->|必填| N
    N -->|输出| Z["NUMBER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `INT` | 整数 |
| 输出 1 | `NUMBER` | `NUMBER` | — |

<a name="node-16"></a>

### NumberToFloat

工作流标识 `CM_NumberToFloat`　·　菜单 `math/conversion`

```mermaid
flowchart LR
    N["NumberToFloat"]
    A["a · NUMBER"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `NUMBER` | — |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-17"></a>

### NumberToInt

工作流标识 `CM_NumberToInt`　·　菜单 `math/conversion`

```mermaid
flowchart LR
    N["NumberToInt"]
    A["a · NUMBER"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `NUMBER` | — |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-18"></a>

### FloatBinaryCondition

工作流标识 `CM_FloatBinaryCondition`　·　菜单 `math/float`

```mermaid
flowchart LR
    N["FloatBinaryCondition"]
    A["op · COMBO<br/>a · FLOAT<br/>b · FLOAT"] -->|必填| N
    N -->|输出| Z["BOOLEAN"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Eq` / `Neq` / `Gt` / `Gte` / `Lt` / `Lte` |
| 必填 | `a` | `FLOAT` | 浮点数 |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |

<a name="node-19"></a>

### FloatBinaryOperation

工作流标识 `CM_FloatBinaryOperation`　·　菜单 `math/float`

```mermaid
flowchart LR
    N["FloatBinaryOperation"]
    A["op · COMBO<br/>a · FLOAT<br/>b · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `FLOAT` | 浮点数 |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-20"></a>

### FloatUnaryCondition

工作流标识 `CM_FloatUnaryCondition`　·　菜单 `math/float`

```mermaid
flowchart LR
    N["FloatUnaryCondition"]
    A["op · COMBO<br/>a · FLOAT"] -->|必填| N
    N -->|输出| Z["BOOLEAN"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `FLOAT` | 浮点数 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
