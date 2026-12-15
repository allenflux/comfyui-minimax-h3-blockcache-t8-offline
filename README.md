# MiniMax H3 BlockCache T8

简体中文 · [English](README.en.md)

## 简介

在 MiniMax H3 采样时比较相邻步骤的残差变化，变化较小时复用后续计算结果。

**主要功能**

- 用 `residual_diff_threshold` 控制缓存复用条件
- 用 `max_consecutive_hits` 限制连续命中次数
- 可指定缓存设备和参与缓存的采样区间

<a name="catalog"></a>

[查看参数与接线图](#ports)

## 示例

<details>
<summary>比较缓存对画质与耗时的影响</summary>

相关节点　[MiniMax H3 Block Cache (T8)](#node-1)

![比较缓存对画质与耗时的影响](docs-cn/art/workflow.svg)

![MiniMax H3 Block Cache (T8) 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [MiniMax H3 Block Cache (T8)](#node-1)。

采样时比较相邻步骤的残差变化，在变化较小时复用已有结果。先限定连续复用次数，再调节阈值，比较同一镜头的耗时和细节。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-minimax-h3-blockcache-t8-offline@1.0.8 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `MiniMax H3 Block Cache (T8)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>MiniMax H3 Block Cache (T8)</summary>

工作流标识 `MiniMaxH3BlockCacheT8`　·　菜单 `advanced/model_patches`

![MiniMax H3 Block Cache (T8) · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `residual_diff_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `max_consecutive_hits` | `INT` | 1 ～ 10 |
| 必填 | `cache_device` | `COMBO` | 下拉选项 |
| 必填 | `metric_stride` | `INT` | 1 ～ 32 |
| 必填 | `verbose` | `BOOLEAN` | 布尔值 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-minimax-h3-blockcache-t8-offline

Offline-ready, memory-guarded repackaging of [comfyui-minimax-h3-blockcache-T8](https://github.com/T8mars/comfyui-minimax-h3-blockcache-T8.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
