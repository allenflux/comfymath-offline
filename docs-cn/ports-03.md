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

```mermaid
flowchart LR
    N["FloatUnaryOperation"]
    A["op · COMBO<br/>a · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-22"></a>

### NumberBinaryCondition

工作流标识 `CM_NumberBinaryCondition`　·　菜单 `math/float`

```mermaid
flowchart LR
    N["NumberBinaryCondition"]
    A["op · COMBO<br/>a · NUMBER<br/>b · NUMBER"] -->|必填| N
    N -->|输出| Z["BOOL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Eq` / `Neq` / `Gt` / `Gte` / `Lt` / `Lte` |
| 必填 | `a` | `NUMBER` | — |
| 必填 | `b` | `NUMBER` | — |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-23"></a>

### NearestSDXLExtendedResolution

工作流标识 `CM_NearestSDXLExtendedResolution`　·　菜单 `math/graphics`

```mermaid
flowchart LR
    N["NearestSDXLExtendedResolution"]
    A["image · IMAGE"] -->|必填| N
    N -->|输出| Z["width · INT<br/>height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

<a name="node-24"></a>

### NearestSDXLResolution

工作流标识 `CM_NearestSDXLResolution`　·　菜单 `math/graphics`

```mermaid
flowchart LR
    N["NearestSDXLResolution"]
    A["image · IMAGE"] -->|必填| N
    N -->|输出| Z["width · INT<br/>height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

<a name="node-25"></a>

### SDXLExtendedResolution

工作流标识 `CM_SDXLExtendedResolution`　·　菜单 `math/graphics`

```mermaid
flowchart LR
    N["SDXLExtendedResolution"]
    A["resolution · COMBO"] -->|必填| N
    N -->|输出| Z["width · INT<br/>height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `resolution` | `COMBO` | 下拉选项 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

<a name="node-26"></a>

### SDXLResolution

工作流标识 `CM_SDXLResolution`　·　菜单 `math/graphics`

```mermaid
flowchart LR
    N["SDXLResolution"]
    A["resolution · COMBO"] -->|必填| N
    N -->|输出| Z["width · INT<br/>height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `resolution` | `COMBO` | 下拉选项 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

<a name="node-27"></a>

### IntBinaryCondition

工作流标识 `CM_IntBinaryCondition`　·　菜单 `math/int`

```mermaid
flowchart LR
    N["IntBinaryCondition"]
    A["op · COMBO<br/>a · INT<br/>b · INT"] -->|必填| N
    N -->|输出| Z["BOOL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Eq` / `Neq` / `Gt` / `Lt` / `Geq` / `Leq` |
| 必填 | `a` | `INT` | 整数 |
| 必填 | `b` | `INT` | 整数 |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-28"></a>

### IntBinaryOperation

工作流标识 `CM_IntBinaryOperation`　·　菜单 `math/int`

```mermaid
flowchart LR
    N["IntBinaryOperation"]
    A["op · COMBO<br/>a · INT<br/>b · INT"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | 下拉选项 |
| 必填 | `a` | `INT` | 整数 |
| 必填 | `b` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-29"></a>

### IntUnaryCondition

工作流标识 `CM_IntUnaryCondition`　·　菜单 `math/int`

```mermaid
flowchart LR
    N["IntUnaryCondition"]
    A["op · COMBO<br/>a · INT"] -->|必填| N
    N -->|输出| Z["BOOL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `IsZero` / `IsNonZero` / `IsPositive` / `IsNegative` / `IsEven` / `IsOdd` |
| 必填 | `a` | `INT` | 整数 |
| 输出 1 | `BOOL` | `BOOL` | — |

<a name="node-30"></a>

### IntUnaryOperation

工作流标识 `CM_IntUnaryOperation`　·　菜单 `math/int`

```mermaid
flowchart LR
    N["IntUnaryOperation"]
    A["op · COMBO<br/>a · INT"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `op` | `COMBO` | `Abs` / `Neg` / `Inc` / `Dec` / `Sqr` / `Cube` / `Not` / `Factorial` |
| 必填 | `a` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
