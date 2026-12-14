<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="ComfyMath · 用向量和标量计算图像尺寸与比例"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/005-integer-product.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

输入一组宽高，用同一个比例缩放两条边，再把结果转成整数传给图像节点。也可以在画布上组合布尔判断、整数、浮点数和向量运算。

## 使用示例

![拆分宽高向量 → 分别乘以缩放比例 → 转成整数尺寸 → 接到缩放节点](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **0.1.5**　·　**53** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfymath-offline@0.1.5 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **NumberUnaryCondition**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [NumberUnaryCondition](docs-cn/ports-01.md#node-1) | `CM_NumberUnaryCondition` | 2 / 0 | `BOOL` |
| [BoolBinaryOperation](docs-cn/ports-01.md#node-2) | `CM_BoolBinaryOperation` | 3 / 0 | `BOOLEAN` |
| [BoolUnaryOperation](docs-cn/ports-01.md#node-3) | `CM_BoolUnaryOperation` | 2 / 0 | `BOOLEAN` |
| [BoolToInt](docs-cn/ports-01.md#node-4) | `CM_BoolToInt` | 1 / 0 | `INT` |
| [BreakoutVec2](docs-cn/ports-01.md#node-5) | `CM_BreakoutVec2` | 1 / 0 | `FLOAT` |
| [BreakoutVec3](docs-cn/ports-01.md#node-6) | `CM_BreakoutVec3` | 1 / 0 | `FLOAT` |
| [BreakoutVec4](docs-cn/ports-01.md#node-7) | `CM_BreakoutVec4` | 1 / 0 | `FLOAT` |
| [ComposeVec2](docs-cn/ports-01.md#node-8) | `CM_ComposeVec2` | 2 / 0 | `VEC2` |
| [ComposeVec3](docs-cn/ports-01.md#node-9) | `CM_ComposeVec3` | 3 / 0 | `VEC3` |
| [ComposeVec4](docs-cn/ports-01.md#node-10) | `CM_ComposeVec4` | 4 / 0 | `VEC4` |
| [FloatToInt](docs-cn/ports-02.md#node-11) | `CM_FloatToInt` | 1 / 0 | `INT` |
| [FloatToNumber](docs-cn/ports-02.md#node-12) | `CM_FloatToNumber` | 1 / 0 | `NUMBER` |
| [IntToBool](docs-cn/ports-02.md#node-13) | `CM_IntToBool` | 1 / 0 | `BOOLEAN` |
| [IntToFloat](docs-cn/ports-02.md#node-14) | `CM_IntToFloat` | 1 / 0 | `FLOAT` |
| [IntToNumber](docs-cn/ports-02.md#node-15) | `CM_IntToNumber` | 1 / 0 | `NUMBER` |
| [NumberToFloat](docs-cn/ports-02.md#node-16) | `CM_NumberToFloat` | 1 / 0 | `FLOAT` |
| [NumberToInt](docs-cn/ports-02.md#node-17) | `CM_NumberToInt` | 1 / 0 | `INT` |
| [FloatBinaryCondition](docs-cn/ports-02.md#node-18) | `CM_FloatBinaryCondition` | 3 / 0 | `BOOLEAN` |
| [FloatBinaryOperation](docs-cn/ports-02.md#node-19) | `CM_FloatBinaryOperation` | 3 / 0 | `FLOAT` |
| [FloatUnaryCondition](docs-cn/ports-02.md#node-20) | `CM_FloatUnaryCondition` | 2 / 0 | `BOOLEAN` |
| [FloatUnaryOperation](docs-cn/ports-03.md#node-21) | `CM_FloatUnaryOperation` | 2 / 0 | `FLOAT` |
| [NumberBinaryCondition](docs-cn/ports-03.md#node-22) | `CM_NumberBinaryCondition` | 3 / 0 | `BOOL` |
| [NearestSDXLExtendedResolution](docs-cn/ports-03.md#node-23) | `CM_NearestSDXLExtendedResolution` | 1 / 0 | `INT` |
| [NearestSDXLResolution](docs-cn/ports-03.md#node-24) | `CM_NearestSDXLResolution` | 1 / 0 | `INT` |
| [SDXLExtendedResolution](docs-cn/ports-03.md#node-25) | `CM_SDXLExtendedResolution` | 1 / 0 | `INT` |
| [SDXLResolution](docs-cn/ports-03.md#node-26) | `CM_SDXLResolution` | 1 / 0 | `INT` |
| [IntBinaryCondition](docs-cn/ports-03.md#node-27) | `CM_IntBinaryCondition` | 3 / 0 | `BOOL` |
| [IntBinaryOperation](docs-cn/ports-03.md#node-28) | `CM_IntBinaryOperation` | 3 / 0 | `INT` |
| [IntUnaryCondition](docs-cn/ports-03.md#node-29) | `CM_IntUnaryCondition` | 2 / 0 | `BOOL` |
| [IntUnaryOperation](docs-cn/ports-03.md#node-30) | `CM_IntUnaryOperation` | 2 / 0 | `INT` |
| [NumberBinaryOperation](docs-cn/ports-04.md#node-31) | `CM_NumberBinaryOperation` | 3 / 0 | `NUMBER` |
| [NumberUnaryOperation](docs-cn/ports-04.md#node-32) | `CM_NumberUnaryOperation` | 2 / 0 | `NUMBER` |
| [Vec2BinaryCondition](docs-cn/ports-04.md#node-33) | `CM_Vec2BinaryCondition` | 3 / 0 | `BOOL` |
| [Vec2BinaryOperation](docs-cn/ports-04.md#node-34) | `CM_Vec2BinaryOperation` | 3 / 0 | `VEC2` |
| [Vec2ScalarOperation](docs-cn/ports-04.md#node-35) | `CM_Vec2ScalarOperation` | 3 / 0 | `VEC2` |
| [Vec2ToScalarBinaryOperation](docs-cn/ports-04.md#node-36) | `CM_Vec2ToScalarBinaryOperation` | 3 / 0 | `FLOAT` |
| [Vec2ToScalarUnaryOperation](docs-cn/ports-04.md#node-37) | `CM_Vec2ToScalarUnaryOperation` | 2 / 0 | `FLOAT` |
| [Vec2UnaryCondition](docs-cn/ports-04.md#node-38) | `CM_Vec2UnaryCondition` | 2 / 0 | `BOOL` |
| [Vec2UnaryOperation](docs-cn/ports-04.md#node-39) | `CM_Vec2UnaryOperation` | 2 / 0 | `VEC2` |
| [Vec3BinaryCondition](docs-cn/ports-04.md#node-40) | `CM_Vec3BinaryCondition` | 3 / 0 | `BOOL` |
| [Vec3BinaryOperation](docs-cn/ports-05.md#node-41) | `CM_Vec3BinaryOperation` | 3 / 0 | `VEC3` |
| [Vec3ScalarOperation](docs-cn/ports-05.md#node-42) | `CM_Vec3ScalarOperation` | 3 / 0 | `VEC3` |
| [Vec3ToScalarBinaryOperation](docs-cn/ports-05.md#node-43) | `CM_Vec3ToScalarBinaryOperation` | 3 / 0 | `FLOAT` |
| [Vec3ToScalarUnaryOperation](docs-cn/ports-05.md#node-44) | `CM_Vec3ToScalarUnaryOperation` | 2 / 0 | `FLOAT` |
| [Vec3UnaryCondition](docs-cn/ports-05.md#node-45) | `CM_Vec3UnaryCondition` | 2 / 0 | `BOOL` |
| [Vec3UnaryOperation](docs-cn/ports-05.md#node-46) | `CM_Vec3UnaryOperation` | 2 / 0 | `VEC3` |
| [Vec4BinaryCondition](docs-cn/ports-05.md#node-47) | `CM_Vec4BinaryCondition` | 3 / 0 | `BOOL` |
| [Vec4BinaryOperation](docs-cn/ports-05.md#node-48) | `CM_Vec4BinaryOperation` | 3 / 0 | `VEC4` |
| [Vec4ScalarOperation](docs-cn/ports-05.md#node-49) | `CM_Vec4ScalarOperation` | 3 / 0 | `VEC4` |
| [Vec4ToScalarBinaryOperation](docs-cn/ports-05.md#node-50) | `CM_Vec4ToScalarBinaryOperation` | 3 / 0 | `FLOAT` |
| [Vec4ToScalarUnaryOperation](docs-cn/ports-06.md#node-51) | `CM_Vec4ToScalarUnaryOperation` | 2 / 0 | `FLOAT` |
| [Vec4UnaryCondition](docs-cn/ports-06.md#node-52) | `CM_Vec4UnaryCondition` | 2 / 0 | `BOOL` |
| [Vec4UnaryOperation](docs-cn/ports-06.md#node-53) | `CM_Vec4UnaryOperation` | 2 / 0 | `VEC4` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfymath-offline

Offline-ready, memory-guarded repackaging of [ComfyMath](https://github.com/evanspearman/ComfyMath.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
