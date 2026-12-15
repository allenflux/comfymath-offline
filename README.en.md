# ComfyMath

[简体中文](README.md) · English

## About

ComfyMath adds scalar and vector math to ComfyUI. Calculate image dimensions, scale both axes together or use a comparison to choose a workflow branch.

**Features**

- Calculate and convert integer, floating-point and Boolean values
- Compute dot products, distances and norms for two- to four-dimensional vectors
- Find the nearest SDXL resolution for a target size

<details>
<summary>Supported operations</summary>

- [IntBinaryOperation](docs-en/ports-03.md#node-28) · `op`  
  `Add` · `Sub` · `Mul` · `Div` · `Mod` · `Pow` · `And` · `Nand` · `Or` · `Nor` · `Xor` · `Xnor` · `Shl` · `Shr` · `Max` · `Min`
- [FloatBinaryOperation](docs-en/ports-02.md#node-19) · `op`  
  `Add` · `Sub` · `Mul` · `Div` · `Mod` · `Pow` · `FloorDiv` · `Max` · `Min` · `Log` · `Atan2`
- [BoolBinaryOperation](docs-en/ports-01.md#node-2) · `op`  
  `Nor` · `Xor` · `Nand` · `And` · `Xnor` · `Or` · `Eq` · `Neq`
- [Vec2ToScalarBinaryOperation](docs-en/ports-04.md#node-36) · `op`  
  `Dot` · `Distance`

</details>

<a name="catalog"></a>

[Browse all 53 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Scale image dimensions</summary>

1. Split a `1280 × 720` vector into width and height.
2. Multiply each value by `0.75` with `Mul`.
3. Convert both results to integers.
4. Connect `960` and `540` to the width and height inputs of a resize node.

Nodes · [BreakoutVec2](docs-en/ports-01.md#node-5) · [FloatBinaryOperation](docs-en/ports-02.md#node-19) · [FloatToInt](docs-en/ports-02.md#node-11)

![Scale image dimensions (Chinese diagram)](docs-cn/art/workflow.svg)

![BreakoutVec2 wiring diagram](docs-cn/art/node-005.svg)

</details>

<details>
<summary>Integer multiplication</summary>

The `Mul` operation multiplies the integers `7` and `6`.

Example node · [IntBinaryOperation](docs-en/ports-03.md#node-28)

![Integer multiplication](docs-cn/art/node-028.svg)

</details>

## ComfyUI workflow

[Integer multiplication · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/005-integer-product.json)

The workflow uses `IntBinaryOperation` to calculate `7 × 6`. The preview should show `42`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfymath-offline@0.1.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `FloatBinaryOperation`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
