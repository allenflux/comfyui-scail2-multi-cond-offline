# SCAIL2 Multi-Cond · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### SCAIL-2/Scheduled

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [SCAIL-2 Multi Reference Colored Mask](ports-01.md#node-1) | `SCAIL2MultiReferenceColoredMask` | 5 / 8 | `IMAGE` · `STRING` |
| [SCAIL-2 Scheduled Long Video](ports-01.md#node-2) | `SCAIL2ScheduledLongVideo` | 17 / 17 | `IMAGE` · `STRING` |
| [SCAIL-2 Scheduled Long Video (Internal SAM)](ports-01.md#node-3) | `SCAIL2ScheduledLongVideoWithSAM` | 23 / 10 | `IMAGE` · `STRING` |
| [SCAIL-2 Segment Plan Builder](ports-01.md#node-4) | `SCAIL2SegmentPlanBuilder` | 41 / 0 | `STRING` |
| [SCAIL-2 Segment Planner](ports-01.md#node-5) | `SCAIL2SegmentPlanner` | 5 / 0 | `STRING` |

<a name="group-2"></a>

### SCAIL-2/Scheduled/Chunk Plan

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [SCAIL-2 Chunk Keyframe Extractor](ports-01.md#node-6) | `SCAIL2ChunkKeyframeExtractor` | 9 / 1 | `IMAGE` · `STRING` |
| [SCAIL-2 Keyframe Matrix Viewer](ports-01.md#node-7) | `SCAIL2KeyframeMatrixViewer` | 5 / 0 | Output node |

<a name="group-3"></a>

### SCAIL-2/Scheduled/Face Detail

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [SCAIL-2 Align Reference Face To Crop](ports-01.md#node-8) | `SCAIL2AlignReferenceFaceToCrop` | 17 / 0 | `IMAGE` · `STRING` |
| [SCAIL-2 Face Composite Back](ports-01.md#node-9) | `SCAIL2FaceCompositeBack` | 14 / 0 | `IMAGE` · `STRING` |
| [SCAIL-2 Head Track Crop](ports-01.md#node-10) | `SCAIL2HeadTrackCrop` | 11 / 3 | `IMAGE` · `MASK` · `STRING` |
