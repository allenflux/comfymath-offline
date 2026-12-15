# ComfyMath

简体中文 · [English](README.en.md)

## 简介

用 ComfyMath 在 ComfyUI 画布上计算图像尺寸、换算比例，或用比较结果控制工作流分支。

**主要功能**

- 整数、浮点数与布尔值之间的运算和转换
- 对二至四维向量求点积、距离和范数
- 查找最接近目标尺寸的 SDXL 分辨率

<details>
<summary>支持的运算</summary>

- [IntBinaryOperation](docs-cn/ports-03.md#node-28) · `op`  
  `Add` · `Sub` · `Mul` · `Div` · `Mod` · `Pow` · `And` · `Nand` · `Or` · `Nor` · `Xor` · `Xnor` · `Shl` · `Shr` · `Max` · `Min`
- [FloatBinaryOperation](docs-cn/ports-02.md#node-19) · `op`  
  `Add` · `Sub` · `Mul` · `Div` · `Mod` · `Pow` · `FloorDiv` · `Max` · `Min` · `Log` · `Atan2`
- [BoolBinaryOperation](docs-cn/ports-01.md#node-2) · `op`  
  `Nor` · `Xor` · `Nand` · `And` · `Xnor` · `Or` · `Eq` · `Neq`
- [Vec2ToScalarBinaryOperation](docs-cn/ports-04.md#node-36) · `op`  
  `Dot` · `Distance`

</details>

<a name="catalog"></a>

[查看全部 53 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>按比例缩放图像尺寸</summary>

例如，把 `1280 × 720` 拆成宽和高，分别用 `Mul` 乘以 `0.75`，再转成整数。把得到的 `960` 和 `540` 接到缩放节点的宽高输入。

相关节点　[BreakoutVec2](docs-cn/ports-01.md#node-5) · [FloatBinaryOperation](docs-cn/ports-02.md#node-19) · [FloatToInt](docs-cn/ports-02.md#node-11)

![按比例缩放图像尺寸](docs-cn/art/workflow.svg)

![BreakoutVec2 接线图](docs-cn/art/node-005.svg)

</details>

<details>
<summary>两个整数相乘</summary>

用 `Mul` 将整数 `7` 和 `6` 相乘。

示例节点　[IntBinaryOperation](docs-cn/ports-03.md#node-28)

![两个整数相乘](docs-cn/art/node-028.svg)

</details>

## ComfyUI 工作流

[两个整数相乘 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/005-integer-product.json)

示例用 `IntBinaryOperation` 计算 `7 × 6`，预览结果应为 `42`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfymath-offline@0.1.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `FloatBinaryOperation`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
