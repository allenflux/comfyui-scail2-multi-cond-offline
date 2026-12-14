# comfyui\_scail2\_multi\_cond · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SCAIL-2 Multi Reference Colored Mask](#node-1) | `SCAIL2MultiReferenceColoredMask` | 5 / 8 | `IMAGE` · `STRING` |
| [SCAIL-2 Scheduled Long Video](#node-2) | `SCAIL2ScheduledLongVideo` | 17 / 17 | `IMAGE` · `STRING` |
| [SCAIL-2 Scheduled Long Video (Internal SAM)](#node-3) | `SCAIL2ScheduledLongVideoWithSAM` | 23 / 10 | `IMAGE` · `STRING` |
| [SCAIL-2 Segment Plan Builder](#node-4) | `SCAIL2SegmentPlanBuilder` | 41 / 0 | `STRING` |
| [SCAIL-2 Segment Planner](#node-5) | `SCAIL2SegmentPlanner` | 5 / 0 | `STRING` |
| [SCAIL-2 Chunk Keyframe Extractor](#node-6) | `SCAIL2ChunkKeyframeExtractor` | 9 / 1 | `IMAGE` · `STRING` |
| [SCAIL-2 Keyframe Matrix Viewer](#node-7) | `SCAIL2KeyframeMatrixViewer` | 5 / 0 | 执行终点 |
| [SCAIL-2 Align Reference Face To Crop](#node-8) | `SCAIL2AlignReferenceFaceToCrop` | 17 / 0 | `IMAGE` · `STRING` |
| [SCAIL-2 Face Composite Back](#node-9) | `SCAIL2FaceCompositeBack` | 14 / 0 | `IMAGE` · `STRING` |
| [SCAIL-2 Head Track Crop](#node-10) | `SCAIL2HeadTrackCrop` | 11 / 3 | `IMAGE` · `MASK` · `STRING` |

<a name="node-1"></a>

### SCAIL-2 Multi Reference Colored Mask

工作流标识 `SCAIL2MultiReferenceColoredMask`　·　菜单 `SCAIL-2/Scheduled`

```mermaid
flowchart LR
    N["SCAIL-2 Multi Reference Colored Mask"]
    A["driving_track_data · SAM3_TRACK_DATA<br/>reference_count · INT<br/>object_indices · STRING<br/>sort_by · COMBO<br/>另有 1 项"] -->|必填| N
    B["reference_1_track_data · SAM3_TRACK_DATA<br/>reference_2_track_data · SAM3_TRACK_DATA<br/>reference_3_track_data · SAM3_TRACK_DATA<br/>reference_4_track_data · SAM3_TRACK_DATA<br/>另有 4 项"] -->|可选| N
    N -->|输出| Z["pose_video_mask · IMAGE<br/>reference_1_mask · IMAGE<br/>reference_2_mask · IMAGE<br/>reference_3_mask · IMAGE<br/>另有 6 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `driving_track_data` | `SAM3_TRACK_DATA` | — |
| 必填 | `reference_count` | `INT` | 1 ～ 8 |
| 必填 | `object_indices` | `STRING` | 文本 |
| 必填 | `sort_by` | `COMBO` | 下拉选项 |
| 必填 | `replacement_mode` | `BOOLEAN` | 布尔值 |
| 可选 | `reference_1_track_data` | `SAM3_TRACK_DATA` | — |
| 可选 | `reference_2_track_data` | `SAM3_TRACK_DATA` | — |
| 可选 | `reference_3_track_data` | `SAM3_TRACK_DATA` | — |
| 可选 | `reference_4_track_data` | `SAM3_TRACK_DATA` | — |
| 可选 | `reference_5_track_data` | `SAM3_TRACK_DATA` | — |
| 可选 | `reference_6_track_data` | `SAM3_TRACK_DATA` | — |
| 可选 | `reference_7_track_data` | `SAM3_TRACK_DATA` | — |
| 可选 | `reference_8_track_data` | `SAM3_TRACK_DATA` | — |
| 输出 1 | `pose_video_mask` | `IMAGE` | 图像批次 |
| 输出 2 | `reference_1_mask` | `IMAGE` | 图像批次 |
| 输出 3 | `reference_2_mask` | `IMAGE` | 图像批次 |
| 输出 4 | `reference_3_mask` | `IMAGE` | 图像批次 |
| 输出 5 | `reference_4_mask` | `IMAGE` | 图像批次 |
| 输出 6 | `reference_5_mask` | `IMAGE` | 图像批次 |
| 输出 7 | `reference_6_mask` | `IMAGE` | 图像批次 |
| 输出 8 | `reference_7_mask` | `IMAGE` | 图像批次 |
| 输出 9 | `reference_8_mask` | `IMAGE` | 图像批次 |
| 输出 10 | `summary` | `STRING` | 文本 |

<a name="node-2"></a>

### SCAIL-2 Scheduled Long Video

工作流标识 `SCAIL2ScheduledLongVideo`　·　菜单 `SCAIL-2/Scheduled`

```mermaid
flowchart LR
    N["SCAIL-2 Scheduled Long Video"]
    A["model · MODEL<br/>clip · CLIP<br/>vae · VAE<br/>sampler · SAMPLER<br/>另有 13 项"] -->|必填| N
    B["pose_video_mask · IMAGE<br/>reference_1 · IMAGE<br/>reference_1_mask · IMAGE<br/>reference_2 · IMAGE<br/>另有 13 项"] -->|可选| N
    N -->|输出| Z["frames · IMAGE<br/>used_pose_video_mask · IMAGE<br/>used_reference_mask_timeline · IMAGE<br/>summary · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `clip_vision` | `CLIP_VISION` | — |
| 必填 | `pose_video` | `IMAGE` | 图像批次 |
| 必填 | `segment_plan` | `STRING` | 文本 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 20.0 |
| 必填 | `mode` | `COMBO` | `replacement` / `animation` |
| 必填 | `max_frames` | `INT` | 0 ～ 100000 |
| 必填 | `max_chunk_frames` | `INT` | 17 ～ 81 |
| 必填 | `overlap_frames` | `INT` | 0 ～ 33 |
| 必填 | `reference_count` | `INT` | 1 ～ 8 |
| 必填 | `color_correction` | `BOOLEAN` | 布尔值 |
| 必填 | `cache_mode` | `COMBO` | 下拉选项 |
| 可选 | `pose_video_mask` | `IMAGE` | 图像批次 |
| 可选 | `reference_1` | `IMAGE` | 图像批次 |
| 可选 | `reference_1_mask` | `IMAGE` | 图像批次 |
| 可选 | `reference_2` | `IMAGE` | 图像批次 |
| 可选 | `reference_2_mask` | `IMAGE` | 图像批次 |
| 可选 | `reference_3` | `IMAGE` | 图像批次 |
| 可选 | `reference_3_mask` | `IMAGE` | 图像批次 |
| 可选 | `reference_4` | `IMAGE` | 图像批次 |
| 可选 | `reference_4_mask` | `IMAGE` | 图像批次 |
| 可选 | `reference_5` | `IMAGE` | 图像批次 |
| 可选 | `reference_5_mask` | `IMAGE` | 图像批次 |
| 可选 | `reference_6` | `IMAGE` | 图像批次 |
| 可选 | `reference_6_mask` | `IMAGE` | 图像批次 |
| 可选 | `reference_7` | `IMAGE` | 图像批次 |
| 可选 | `reference_7_mask` | `IMAGE` | 图像批次 |
| 可选 | `reference_8` | `IMAGE` | 图像批次 |
| 可选 | `reference_8_mask` | `IMAGE` | 图像批次 |
| 输出 1 | `frames` | `IMAGE` | 图像批次 |
| 输出 2 | `used_pose_video_mask` | `IMAGE` | 图像批次 |
| 输出 3 | `used_reference_mask_timeline` | `IMAGE` | 图像批次 |
| 输出 4 | `summary` | `STRING` | 文本 |

<a name="node-3"></a>

### SCAIL-2 Scheduled Long Video (Internal SAM)

工作流标识 `SCAIL2ScheduledLongVideoWithSAM`　·　菜单 `SCAIL-2/Scheduled`

```mermaid
flowchart LR
    N["SCAIL-2 Scheduled Long Video (Internal SAM)"]
    A["model · MODEL<br/>clip · CLIP<br/>vae · VAE<br/>sampler · SAMPLER<br/>另有 19 项"] -->|必填| N
    B["sam_model · MODEL<br/>sam_conditioning · CONDITIONING<br/>reference_1 · IMAGE<br/>reference_2 · IMAGE<br/>另有 6 项"] -->|可选| N
    N -->|输出| Z["frames · IMAGE<br/>used_pose_video_mask · IMAGE<br/>used_reference_mask_timeline · IMAGE<br/>summary · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `clip_vision` | `CLIP_VISION` | — |
| 必填 | `pose_video` | `IMAGE` | 图像批次 |
| 必填 | `segment_plan` | `STRING` | 文本 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 20.0 |
| 必填 | `mode` | `COMBO` | `replacement` / `animation` |
| 必填 | `max_frames` | `INT` | 0 ～ 100000 |
| 必填 | `max_chunk_frames` | `INT` | 17 ～ 81 |
| 必填 | `overlap_frames` | `INT` | 0 ～ 33 |
| 必填 | `reference_count` | `INT` | 1 ～ 8 |
| 必填 | `color_correction` | `BOOLEAN` | 布尔值 |
| 必填 | `object_indices` | `STRING` | 文本 |
| 必填 | `reference_object_indices` | `STRING` | 文本 |
| 必填 | `sort_by` | `COMBO` | 下拉选项 |
| 必填 | `sam_detection_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `sam_max_objects` | `INT` | 1 ～ 16 |
| 必填 | `sam_detect_interval` | `INT` | 1 ～ 999 |
| 必填 | `cache_mode` | `COMBO` | 下拉选项 |
| 可选 | `sam_model` | `MODEL` | 扩散模型 |
| 可选 | `sam_conditioning` | `CONDITIONING` | 条件数据 |
| 可选 | `reference_1` | `IMAGE` | 图像批次 |
| 可选 | `reference_2` | `IMAGE` | 图像批次 |
| 可选 | `reference_3` | `IMAGE` | 图像批次 |
| 可选 | `reference_4` | `IMAGE` | 图像批次 |
| 可选 | `reference_5` | `IMAGE` | 图像批次 |
| 可选 | `reference_6` | `IMAGE` | 图像批次 |
| 可选 | `reference_7` | `IMAGE` | 图像批次 |
| 可选 | `reference_8` | `IMAGE` | 图像批次 |
| 输出 1 | `frames` | `IMAGE` | 图像批次 |
| 输出 2 | `used_pose_video_mask` | `IMAGE` | 图像批次 |
| 输出 3 | `used_reference_mask_timeline` | `IMAGE` | 图像批次 |
| 输出 4 | `summary` | `STRING` | 文本 |

<a name="node-4"></a>

### SCAIL-2 Segment Plan Builder

工作流标识 `SCAIL2SegmentPlanBuilder`　·　菜单 `SCAIL-2/Scheduled`

```mermaid
flowchart LR
    N["SCAIL-2 Segment Plan Builder"]
    A["segment_count · INT<br/>segment_1_frames · INT<br/>segment_1_reference · INT<br/>segment_1_prompt · STRING<br/>另有 37 项"] -->|必填| N
    N -->|输出| Z["segment_plan · STRING<br/>summary · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `segment_count` | `INT` | 1 ～ 8 |
| 必填 | `segment_1_frames` | `INT` | 1 ～ 100000 |
| 必填 | `segment_1_reference` | `INT` | 1 ～ 8 |
| 必填 | `segment_1_prompt` | `STRING` | 文本 |
| 必填 | `segment_1_negative` | `STRING` | 文本 |
| 必填 | `segment_1_boundary_overlap` | `INT` | -1 ～ 33 |
| 必填 | `segment_2_frames` | `INT` | 1 ～ 100000 |
| 必填 | `segment_2_reference` | `INT` | 1 ～ 8 |
| 必填 | `segment_2_prompt` | `STRING` | 文本 |
| 必填 | `segment_2_negative` | `STRING` | 文本 |
| 必填 | `segment_2_boundary_overlap` | `INT` | -1 ～ 33 |
| 必填 | `segment_3_frames` | `INT` | 1 ～ 100000 |
| 必填 | `segment_3_reference` | `INT` | 1 ～ 8 |
| 必填 | `segment_3_prompt` | `STRING` | 文本 |
| 必填 | `segment_3_negative` | `STRING` | 文本 |
| 必填 | `segment_3_boundary_overlap` | `INT` | -1 ～ 33 |
| 必填 | `segment_4_frames` | `INT` | 1 ～ 100000 |
| 必填 | `segment_4_reference` | `INT` | 1 ～ 8 |
| 必填 | `segment_4_prompt` | `STRING` | 文本 |
| 必填 | `segment_4_negative` | `STRING` | 文本 |
| 必填 | `segment_4_boundary_overlap` | `INT` | -1 ～ 33 |
| 必填 | `segment_5_frames` | `INT` | 1 ～ 100000 |
| 必填 | `segment_5_reference` | `INT` | 1 ～ 8 |
| 必填 | `segment_5_prompt` | `STRING` | 文本 |
| 必填 | `segment_5_negative` | `STRING` | 文本 |
| 必填 | `segment_5_boundary_overlap` | `INT` | -1 ～ 33 |
| 必填 | `segment_6_frames` | `INT` | 1 ～ 100000 |
| 必填 | `segment_6_reference` | `INT` | 1 ～ 8 |
| 必填 | `segment_6_prompt` | `STRING` | 文本 |
| 必填 | `segment_6_negative` | `STRING` | 文本 |
| 必填 | `segment_6_boundary_overlap` | `INT` | -1 ～ 33 |
| 必填 | `segment_7_frames` | `INT` | 1 ～ 100000 |
| 必填 | `segment_7_reference` | `INT` | 1 ～ 8 |
| 必填 | `segment_7_prompt` | `STRING` | 文本 |
| 必填 | `segment_7_negative` | `STRING` | 文本 |
| 必填 | `segment_7_boundary_overlap` | `INT` | -1 ～ 33 |
| 必填 | `segment_8_frames` | `INT` | 1 ～ 100000 |
| 必填 | `segment_8_reference` | `INT` | 1 ～ 8 |
| 必填 | `segment_8_prompt` | `STRING` | 文本 |
| 必填 | `segment_8_negative` | `STRING` | 文本 |
| 必填 | `segment_8_boundary_overlap` | `INT` | -1 ～ 33 |
| 输出 1 | `segment_plan` | `STRING` | 文本 |
| 输出 2 | `summary` | `STRING` | 文本 |

<a name="node-5"></a>

### SCAIL-2 Segment Planner

工作流标识 `SCAIL2SegmentPlanner`　·　菜单 `SCAIL-2/Scheduled`

```mermaid
flowchart LR
    N["SCAIL-2 Segment Planner"]
    A["segment_plan · STRING<br/>max_frames · INT<br/>pose_frame_count · INT<br/>max_chunk_frames · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["summary · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `segment_plan` | `STRING` | 文本 |
| 必填 | `max_frames` | `INT` | 0 ～ 100000 |
| 必填 | `pose_frame_count` | `INT` | 0 ～ 100000 |
| 必填 | `max_chunk_frames` | `INT` | 17 ～ 81 |
| 必填 | `overlap_frames` | `INT` | 0 ～ 33 |
| 输出 1 | `summary` | `STRING` | 文本 |

<a name="node-6"></a>

### SCAIL-2 Chunk Keyframe Extractor

工作流标识 `SCAIL2ChunkKeyframeExtractor`　·　菜单 `SCAIL-2/Scheduled/Chunk Plan`

```mermaid
flowchart LR
    N["SCAIL-2 Chunk Keyframe Extractor"]
    A["video · IMAGE<br/>mode · COMBO<br/>max_chunk_frames · INT<br/>overlap_frames · INT<br/>另有 5 项"] -->|必填| N
    B["planner_summary · STRING"] -->|可选| N
    N -->|输出| Z["boundary_anchor_frames · IMAGE<br/>new_chunk_start_frames · IMAGE<br/>paired_keyframes · IMAGE<br/>contact_sheet · IMAGE<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `video` | `IMAGE` | 图像批次 |
| 必填 | `mode` | `COMBO` | `planner_summary` / `standard_long_video` |
| 必填 | `max_chunk_frames` | `INT` | 17 ～ 81 |
| 必填 | `overlap_frames` | `INT` | 0 ～ 33 |
| 必填 | `max_frames` | `INT` | 0 ～ 100000 |
| 必填 | `include_final_anchor` | `BOOLEAN` | 布尔值 |
| 必填 | `contact_sheet_columns` | `INT` | 1 ～ 12 |
| 必填 | `contact_sheet_thumbnail_width` | `INT` | 96 ～ 1024 |
| 必填 | `boundary_anchor_mode` | `COMBO` | 下拉选项 |
| 可选 | `planner_summary` | `STRING` | 接线输入 |
| 输出 1 | `boundary_anchor_frames` | `IMAGE` | 图像批次 |
| 输出 2 | `new_chunk_start_frames` | `IMAGE` | 图像批次 |
| 输出 3 | `paired_keyframes` | `IMAGE` | 图像批次 |
| 输出 4 | `contact_sheet` | `IMAGE` | 图像批次 |
| 输出 5 | `summary` | `STRING` | 文本 |

<a name="node-7"></a>

### SCAIL-2 Keyframe Matrix Viewer

工作流标识 `SCAIL2KeyframeMatrixViewer`　·　菜单 `SCAIL-2/Scheduled/Chunk Plan`

```mermaid
flowchart LR
    N["SCAIL-2 Keyframe Matrix Viewer"]
    A["paired_keyframes · IMAGE<br/>summary · STRING<br/>filename_prefix · STRING<br/>save_location · COMBO<br/>另有 1 项"] -->|必填| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `paired_keyframes` | `IMAGE` | 图像批次 |
| 必填 | `summary` | `STRING` | 接线输入 |
| 必填 | `filename_prefix` | `STRING` | 文本 |
| 必填 | `save_location` | `COMBO` | 下拉选项 |
| 必填 | `display_group` | `COMBO` | 下拉选项 |

可作为工作流执行终点。

<a name="node-8"></a>

### SCAIL-2 Align Reference Face To Crop

工作流标识 `SCAIL2AlignReferenceFaceToCrop`　·　菜单 `SCAIL-2/Scheduled/Face Detail`

```mermaid
flowchart LR
    N["SCAIL-2 Align Reference Face To Crop"]
    A["face_crop_video · IMAGE<br/>reference_image · IMAGE<br/>target_frame_index · INT<br/>face_scale · FLOAT<br/>另有 13 项"] -->|必填| N
    N -->|输出| Z["aligned_reference_image · IMAGE<br/>debug_preview · IMAGE<br/>summary · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `face_crop_video` | `IMAGE` | 图像批次 |
| 必填 | `reference_image` | `IMAGE` | 图像批次 |
| 必填 | `target_frame_index` | `INT` | 0 ～ 999999 |
| 必填 | `face_scale` | `FLOAT` | 0.25 ～ 4.0 |
| 必填 | `x_offset_ratio` | `FLOAT` | -0.5 ～ 0.5 |
| 必填 | `y_offset_ratio` | `FLOAT` | -0.5 ～ 0.5 |
| 必填 | `face_size_basis` | `COMBO` | 下拉选项 |
| 必填 | `target_face_select` | `COMBO` | 下拉选项 |
| 必填 | `reference_face_select` | `COMBO` | 下拉选项 |
| 必填 | `padding_mode` | `COMBO` | 下拉选项 |
| 必填 | `insightface_model` | `COMBO` | 下拉选项 |
| 必填 | `provider` | `COMBO` | 下拉选项 |
| 必填 | `det_size` | `INT` | 160 ～ 2048 |
| 必填 | `face_detector_backend` | `COMBO` | 下拉选项 |
| 必填 | `mediapipe_model_selection` | `COMBO` | 下拉选项 |
| 必填 | `mediapipe_min_detection_confidence` | `FLOAT` | 0.01 ～ 0.99 |
| 必填 | `window_fit_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `aligned_reference_image` | `IMAGE` | 图像批次 |
| 输出 2 | `debug_preview` | `IMAGE` | 图像批次 |
| 输出 3 | `summary` | `STRING` | 文本 |

<a name="node-9"></a>

### SCAIL-2 Face Composite Back

工作流标识 `SCAIL2FaceCompositeBack`　·　菜单 `SCAIL-2/Scheduled/Face Detail`

```mermaid
flowchart LR
    N["SCAIL-2 Face Composite Back"]
    A["full_body_video · IMAGE<br/>refined_face_video · IMAGE<br/>crop_masks · MASK<br/>crop_manifest · STRING<br/>另有 10 项"] -->|必填| N
    N -->|输出| Z["frames · IMAGE<br/>summary · STRING<br/>debug_preview · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `full_body_video` | `IMAGE` | 图像批次 |
| 必填 | `refined_face_video` | `IMAGE` | 图像批次 |
| 必填 | `crop_masks` | `MASK` | 遮罩 |
| 必填 | `crop_manifest` | `STRING` | 接线输入 |
| 必填 | `feather_px` | `INT` | 0 ～ 128 |
| 必填 | `mask_contract_px` | `INT` | 0 ～ 128 |
| 必填 | `color_correction` | `BOOLEAN` | 布尔值 |
| 必填 | `color_match_method` | `COMBO` | 下拉选项 |
| 必填 | `face_fit_mode` | `COMBO` | 下拉选项 |
| 必填 | `frame_mismatch_mode` | `COMBO` | 下拉选项 |
| 必填 | `stitch_mask_expand_px` | `INT` | 0 ～ 128 |
| 必填 | `stitch_mask_resize_mode` | `COMBO` | 下拉选项 |
| 必填 | `stitch_offset_x_px` | `INT` | -128 ～ 128 |
| 必填 | `stitch_offset_y_px` | `INT` | -128 ～ 128 |
| 输出 1 | `frames` | `IMAGE` | 图像批次 |
| 输出 2 | `summary` | `STRING` | 文本 |
| 输出 3 | `debug_preview` | `IMAGE` | 图像批次 |

<a name="node-10"></a>

### SCAIL-2 Head Track Crop

工作流标识 `SCAIL2HeadTrackCrop`　·　菜单 `SCAIL-2/Scheduled/Face Detail`

```mermaid
flowchart LR
    N["SCAIL-2 Head Track Crop"]
    A["full_body_video · IMAGE<br/>crop_padding_ratio · FLOAT<br/>square_align · INT<br/>temporal_smoothing · FLOAT<br/>另有 7 项"] -->|必填| N
    B["head_masks · MASK<br/>sam_model · MODEL<br/>head_conditioning · CONDITIONING"] -->|可选| N
    N -->|输出| Z["face_crop_video · IMAGE<br/>crop_masks · MASK<br/>crop_manifest · STRING<br/>debug_preview · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `full_body_video` | `IMAGE` | 图像批次 |
| 必填 | `crop_padding_ratio` | `FLOAT` | 0.0 ～ 3.0 |
| 必填 | `square_align` | `INT` | 1 ～ 256 |
| 必填 | `temporal_smoothing` | `FLOAT` | 0.0 ～ 0.98 |
| 必填 | `mask_expand_px` | `INT` | 0 ～ 128 |
| 必填 | `mask_blur_px` | `INT` | 0 ～ 64 |
| 必填 | `sam_detection_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `sam_max_objects` | `INT` | 1 ～ 8 |
| 必填 | `sam_detect_interval` | `INT` | 1 ～ 999 |
| 必填 | `crop_mode` | `COMBO` | 下拉选项 |
| 必填 | `mask_component_mode` | `COMBO` | 下拉选项 |
| 可选 | `head_masks` | `MASK` | 遮罩 |
| 可选 | `sam_model` | `MODEL` | 扩散模型 |
| 可选 | `head_conditioning` | `CONDITIONING` | 条件数据 |
| 输出 1 | `face_crop_video` | `IMAGE` | 图像批次 |
| 输出 2 | `crop_masks` | `MASK` | 遮罩 |
| 输出 3 | `crop_manifest` | `STRING` | 文本 |
| 输出 4 | `debug_preview` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)
