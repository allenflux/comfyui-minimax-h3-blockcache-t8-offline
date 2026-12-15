# MiniMax H3 BlockCache T8

[简体中文](README.md) · English

## About

Reuse MiniMax H3 block outputs when residuals change little between sampling steps. Limit consecutive cache hits to compare speed and detail.

**Features**

- Set the reuse threshold with `residual_diff_threshold`
- Cap consecutive cache hits with `max_consecutive_hits`
- Choose the cache device and active sampling interval

<a name="catalog"></a>

[View parameters and wiring diagram](#ports)

## Examples

<details>
<summary>Compare quality and runtime with block caching</summary>

Nodes · [MiniMax H3 Block Cache (T8)](#node-1)

![Compare quality and runtime with block caching (Chinese diagram)](docs-cn/art/workflow.svg)

![MiniMax H3 Block Cache (T8) wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [MiniMax H3 Block Cache (T8)](#node-1).

1. Connect the audiovisual model.
2. Set the residual change threshold.
3. Limit consecutive cache hits.
4. Compare quality and sampling time.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-minimax-h3-blockcache-t8-offline@1.0.8 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `MiniMax H3 Block Cache (T8)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>MiniMax H3 Block Cache (T8)</summary>

Workflow ID `MiniMaxH3BlockCacheT8` · Menu `advanced/model_patches`

![MiniMax H3 Block Cache (T8) · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `residual_diff_threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `max_consecutive_hits` | `INT` | 1 to 10 |
| Required | `cache_device` | `COMBO` | Dropdown |
| Required | `metric_stride` | `INT` | 1 to 32 |
| Required | `verbose` | `BOOLEAN` | Boolean |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
