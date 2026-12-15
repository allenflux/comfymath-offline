# ComfyMath · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<details>
<summary>跳转到菜单分组</summary>

- [math/Number](#group-1) (1)
- [math/bool](#group-2) (2)
- [math/conversion](#group-3) (14)
- [math/float](#group-4) (5)
- [math/graphics](#group-5) (4)
- [math/int](#group-6) (4)
- [math/number](#group-7) (2)
- [math/vec2](#group-8) (7)
- [math/vec3](#group-9) (7)
- [math/vec4](#group-10) (7)

</details>

<a name="group-1"></a>

### math/Number

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [NumberUnaryCondition](ports-01.md#node-1) | `CM_NumberUnaryCondition` | 2 / 0 | `BOOL` |

<a name="group-2"></a>

### math/bool

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [BoolBinaryOperation](ports-01.md#node-2) | `CM_BoolBinaryOperation` | 3 / 0 | `BOOLEAN` |
| [BoolUnaryOperation](ports-01.md#node-3) | `CM_BoolUnaryOperation` | 2 / 0 | `BOOLEAN` |

<a name="group-3"></a>

### math/conversion

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [BoolToInt](ports-01.md#node-4) | `CM_BoolToInt` | 1 / 0 | `INT` |
| [BreakoutVec2](ports-01.md#node-5) | `CM_BreakoutVec2` | 1 / 0 | `FLOAT` |
| [BreakoutVec3](ports-01.md#node-6) | `CM_BreakoutVec3` | 1 / 0 | `FLOAT` |
| [BreakoutVec4](ports-01.md#node-7) | `CM_BreakoutVec4` | 1 / 0 | `FLOAT` |
| [ComposeVec2](ports-01.md#node-8) | `CM_ComposeVec2` | 2 / 0 | `VEC2` |
| [ComposeVec3](ports-01.md#node-9) | `CM_ComposeVec3` | 3 / 0 | `VEC3` |
| [ComposeVec4](ports-01.md#node-10) | `CM_ComposeVec4` | 4 / 0 | `VEC4` |
| [FloatToInt](ports-02.md#node-11) | `CM_FloatToInt` | 1 / 0 | `INT` |
| [FloatToNumber](ports-02.md#node-12) | `CM_FloatToNumber` | 1 / 0 | `NUMBER` |
| [IntToBool](ports-02.md#node-13) | `CM_IntToBool` | 1 / 0 | `BOOLEAN` |
| [IntToFloat](ports-02.md#node-14) | `CM_IntToFloat` | 1 / 0 | `FLOAT` |
| [IntToNumber](ports-02.md#node-15) | `CM_IntToNumber` | 1 / 0 | `NUMBER` |
| [NumberToFloat](ports-02.md#node-16) | `CM_NumberToFloat` | 1 / 0 | `FLOAT` |
| [NumberToInt](ports-02.md#node-17) | `CM_NumberToInt` | 1 / 0 | `INT` |

<a name="group-4"></a>

### math/float

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [FloatBinaryCondition](ports-02.md#node-18) | `CM_FloatBinaryCondition` | 3 / 0 | `BOOLEAN` |
| [FloatBinaryOperation](ports-02.md#node-19) | `CM_FloatBinaryOperation` | 3 / 0 | `FLOAT` |
| [FloatUnaryCondition](ports-02.md#node-20) | `CM_FloatUnaryCondition` | 2 / 0 | `BOOLEAN` |
| [FloatUnaryOperation](ports-03.md#node-21) | `CM_FloatUnaryOperation` | 2 / 0 | `FLOAT` |
| [NumberBinaryCondition](ports-03.md#node-22) | `CM_NumberBinaryCondition` | 3 / 0 | `BOOL` |

<a name="group-5"></a>

### math/graphics

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [NearestSDXLExtendedResolution](ports-03.md#node-23) | `CM_NearestSDXLExtendedResolution` | 1 / 0 | `INT` |
| [NearestSDXLResolution](ports-03.md#node-24) | `CM_NearestSDXLResolution` | 1 / 0 | `INT` |
| [SDXLExtendedResolution](ports-03.md#node-25) | `CM_SDXLExtendedResolution` | 1 / 0 | `INT` |
| [SDXLResolution](ports-03.md#node-26) | `CM_SDXLResolution` | 1 / 0 | `INT` |

<a name="group-6"></a>

### math/int

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [IntBinaryCondition](ports-03.md#node-27) | `CM_IntBinaryCondition` | 3 / 0 | `BOOL` |
| [IntBinaryOperation](ports-03.md#node-28) | `CM_IntBinaryOperation` | 3 / 0 | `INT` |
| [IntUnaryCondition](ports-03.md#node-29) | `CM_IntUnaryCondition` | 2 / 0 | `BOOL` |
| [IntUnaryOperation](ports-03.md#node-30) | `CM_IntUnaryOperation` | 2 / 0 | `INT` |

<a name="group-7"></a>

### math/number

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [NumberBinaryOperation](ports-04.md#node-31) | `CM_NumberBinaryOperation` | 3 / 0 | `NUMBER` |
| [NumberUnaryOperation](ports-04.md#node-32) | `CM_NumberUnaryOperation` | 2 / 0 | `NUMBER` |

<a name="group-8"></a>

### math/vec2

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Vec2BinaryCondition](ports-04.md#node-33) | `CM_Vec2BinaryCondition` | 3 / 0 | `BOOL` |
| [Vec2BinaryOperation](ports-04.md#node-34) | `CM_Vec2BinaryOperation` | 3 / 0 | `VEC2` |
| [Vec2ScalarOperation](ports-04.md#node-35) | `CM_Vec2ScalarOperation` | 3 / 0 | `VEC2` |
| [Vec2ToScalarBinaryOperation](ports-04.md#node-36) | `CM_Vec2ToScalarBinaryOperation` | 3 / 0 | `FLOAT` |
| [Vec2ToScalarUnaryOperation](ports-04.md#node-37) | `CM_Vec2ToScalarUnaryOperation` | 2 / 0 | `FLOAT` |
| [Vec2UnaryCondition](ports-04.md#node-38) | `CM_Vec2UnaryCondition` | 2 / 0 | `BOOL` |
| [Vec2UnaryOperation](ports-04.md#node-39) | `CM_Vec2UnaryOperation` | 2 / 0 | `VEC2` |

<a name="group-9"></a>

### math/vec3

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Vec3BinaryCondition](ports-04.md#node-40) | `CM_Vec3BinaryCondition` | 3 / 0 | `BOOL` |
| [Vec3BinaryOperation](ports-05.md#node-41) | `CM_Vec3BinaryOperation` | 3 / 0 | `VEC3` |
| [Vec3ScalarOperation](ports-05.md#node-42) | `CM_Vec3ScalarOperation` | 3 / 0 | `VEC3` |
| [Vec3ToScalarBinaryOperation](ports-05.md#node-43) | `CM_Vec3ToScalarBinaryOperation` | 3 / 0 | `FLOAT` |
| [Vec3ToScalarUnaryOperation](ports-05.md#node-44) | `CM_Vec3ToScalarUnaryOperation` | 2 / 0 | `FLOAT` |
| [Vec3UnaryCondition](ports-05.md#node-45) | `CM_Vec3UnaryCondition` | 2 / 0 | `BOOL` |
| [Vec3UnaryOperation](ports-05.md#node-46) | `CM_Vec3UnaryOperation` | 2 / 0 | `VEC3` |

<a name="group-10"></a>

### math/vec4

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Vec4BinaryCondition](ports-05.md#node-47) | `CM_Vec4BinaryCondition` | 3 / 0 | `BOOL` |
| [Vec4BinaryOperation](ports-05.md#node-48) | `CM_Vec4BinaryOperation` | 3 / 0 | `VEC4` |
| [Vec4ScalarOperation](ports-05.md#node-49) | `CM_Vec4ScalarOperation` | 3 / 0 | `VEC4` |
| [Vec4ToScalarBinaryOperation](ports-05.md#node-50) | `CM_Vec4ToScalarBinaryOperation` | 3 / 0 | `FLOAT` |
| [Vec4ToScalarUnaryOperation](ports-06.md#node-51) | `CM_Vec4ToScalarUnaryOperation` | 2 / 0 | `FLOAT` |
| [Vec4UnaryCondition](ports-06.md#node-52) | `CM_Vec4UnaryCondition` | 2 / 0 | `BOOL` |
| [Vec4UnaryOperation](ports-06.md#node-53) | `CM_Vec4UnaryOperation` | 2 / 0 | `VEC4` |
