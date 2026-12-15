# SCAIL2 Multi-Cond

简体中文 · [English](README.en.md)

## 简介

为 SCAIL2 长视频规划分段和关键帧，用彩色遮罩区分多个参考对象。

**主要功能**

- 可调节头部跟踪的时间平滑度和裁剪边距
- 参考人脸对齐支持缩放与横纵偏移
- 回贴时可调整边缘羽化和颜色校正方式

<details>
<summary>常用参数的可选值</summary>

- [SCAIL-2 Head Track Crop](docs-cn/ports-01.md#node-10) · `crop_mode`  
  `center_follow` · `fixed_canvas`
- [SCAIL-2 Head Track Crop](docs-cn/ports-01.md#node-10) · `mask_component_mode`  
  `largest` · `all`
- [SCAIL-2 Align Reference Face To Crop](docs-cn/ports-01.md#node-8) · `padding_mode`  
  `edge` · `reflect` · `black` · `white` · `mean`
- [SCAIL-2 Align Reference Face To Crop](docs-cn/ports-01.md#node-8) · `provider`  
  `auto` · `cuda` · `cpu`
- [SCAIL-2 Align Reference Face To Crop](docs-cn/ports-01.md#node-8) · `window_fit_mode`  
  `shift_inside_reference` · `strict_alignment`

</details>

<a name="catalog"></a>

[查看全部 10 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>跟踪头部并对齐参考人脸</summary>

处理长视频时，先规划分段与关键帧，用不同颜色的遮罩区分多个参考对象。跟踪头部并裁剪后，将参考人脸对齐到局部区域，再合成回原帧。

相关节点　[SCAIL-2 Head Track Crop](docs-cn/ports-01.md#node-10) · [SCAIL-2 Align Reference Face To Crop](docs-cn/ports-01.md#node-8) · [SCAIL-2 Face Composite Back](docs-cn/ports-01.md#node-9)

![跟踪头部并对齐参考人脸](docs-cn/art/workflow.svg)

![SCAIL-2 Head Track Crop 接线图](docs-cn/art/node-010.svg)

</details>

<details>
<summary>规划两个连续片段</summary>

为红纸和绿纸两个场景各分配 `49` 帧，设置 `5` 帧重叠和 `81` 帧分块上限。

示例节点　[SCAIL-2 Segment Planner](docs-cn/ports-01.md#node-5)

![规划两个连续片段](docs-cn/art/node-005.svg)

</details>

## ComfyUI 工作流

[规划两个连续片段 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/085-scail-segment-plan.json)

预览文本应包含 `"total_frames": 98`。

[为四段视频分别设置参考图 · JSON](workflow/SCAIL2_scheduled_long_video_template.json) · [用内置 SAM 跟踪引导分段生成 · JSON](workflow/comfyui_scail2_multi_cond_sample_internal.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-scail2-multi-cond-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `SCAIL-2 Head Track Crop`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-scail2-multi-cond-offline

Offline-ready, memory-guarded repackaging of [comfyui_scail2_multi_cond](https://github.com/TTPlanetPig/comfyui_scail2_multi_cond.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`7` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `1` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
