# SCAIL2 Multi-Cond · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### SCAIL-2/Scheduled

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SCAIL-2 Multi Reference Colored Mask](ports-01.md#node-1) | `SCAIL2MultiReferenceColoredMask` | 5 / 8 | `IMAGE` · `STRING` |
| [SCAIL-2 Scheduled Long Video](ports-01.md#node-2) | `SCAIL2ScheduledLongVideo` | 17 / 17 | `IMAGE` · `STRING` |
| [SCAIL-2 Scheduled Long Video (Internal SAM)](ports-01.md#node-3) | `SCAIL2ScheduledLongVideoWithSAM` | 23 / 10 | `IMAGE` · `STRING` |
| [SCAIL-2 Segment Plan Builder](ports-01.md#node-4) | `SCAIL2SegmentPlanBuilder` | 41 / 0 | `STRING` |
| [SCAIL-2 Segment Planner](ports-01.md#node-5) | `SCAIL2SegmentPlanner` | 5 / 0 | `STRING` |

<a name="group-2"></a>

### SCAIL-2/Scheduled/Chunk Plan

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SCAIL-2 Chunk Keyframe Extractor](ports-01.md#node-6) | `SCAIL2ChunkKeyframeExtractor` | 9 / 1 | `IMAGE` · `STRING` |
| [SCAIL-2 Keyframe Matrix Viewer](ports-01.md#node-7) | `SCAIL2KeyframeMatrixViewer` | 5 / 0 | 执行终点 |

<a name="group-3"></a>

### SCAIL-2/Scheduled/Face Detail

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SCAIL-2 Align Reference Face To Crop](ports-01.md#node-8) | `SCAIL2AlignReferenceFaceToCrop` | 17 / 0 | `IMAGE` · `STRING` |
| [SCAIL-2 Face Composite Back](ports-01.md#node-9) | `SCAIL2FaceCompositeBack` | 14 / 0 | `IMAGE` · `STRING` |
| [SCAIL-2 Head Track Crop](ports-01.md#node-10) | `SCAIL2HeadTrackCrop` | 11 / 3 | `IMAGE` · `MASK` · `STRING` |
