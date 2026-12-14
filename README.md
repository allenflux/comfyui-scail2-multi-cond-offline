<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="SCAIL2 Multi-Cond · 逐帧跟踪头部并对齐多位人物的参考脸"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/085-scail-segment-plan.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

为 SCAIL2 长视频规划分段和关键帧，用彩色遮罩区分多个参考对象。还可以跟踪头部、对齐参考人脸，再把处理后的区域合成回原帧。

## 使用示例

![准备视频与参考人像 → 跟踪头部并裁剪 → 将参考人脸对齐到裁剪区 → 把处理结果合成回原帧](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.3**　·　**10** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-scail2-multi-cond-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **SCAIL-2 Multi Reference Colored Mask**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SCAIL-2 Multi Reference Colored Mask](docs-cn/ports-01.md#node-1) | `SCAIL2MultiReferenceColoredMask` | 5 / 8 | `IMAGE` · `STRING` |
| [SCAIL-2 Scheduled Long Video](docs-cn/ports-01.md#node-2) | `SCAIL2ScheduledLongVideo` | 17 / 17 | `IMAGE` · `STRING` |
| [SCAIL-2 Scheduled Long Video (Internal SAM)](docs-cn/ports-01.md#node-3) | `SCAIL2ScheduledLongVideoWithSAM` | 23 / 10 | `IMAGE` · `STRING` |
| [SCAIL-2 Segment Plan Builder](docs-cn/ports-01.md#node-4) | `SCAIL2SegmentPlanBuilder` | 41 / 0 | `STRING` |
| [SCAIL-2 Segment Planner](docs-cn/ports-01.md#node-5) | `SCAIL2SegmentPlanner` | 5 / 0 | `STRING` |
| [SCAIL-2 Chunk Keyframe Extractor](docs-cn/ports-01.md#node-6) | `SCAIL2ChunkKeyframeExtractor` | 9 / 1 | `IMAGE` · `STRING` |
| [SCAIL-2 Keyframe Matrix Viewer](docs-cn/ports-01.md#node-7) | `SCAIL2KeyframeMatrixViewer` | 5 / 0 | 执行终点 |
| [SCAIL-2 Align Reference Face To Crop](docs-cn/ports-01.md#node-8) | `SCAIL2AlignReferenceFaceToCrop` | 17 / 0 | `IMAGE` · `STRING` |
| [SCAIL-2 Face Composite Back](docs-cn/ports-01.md#node-9) | `SCAIL2FaceCompositeBack` | 14 / 0 | `IMAGE` · `STRING` |
| [SCAIL-2 Head Track Crop](docs-cn/ports-01.md#node-10) | `SCAIL2HeadTrackCrop` | 11 / 3 | `IMAGE` · `MASK` · `STRING` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
