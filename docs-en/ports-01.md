# SCAIL2 Multi-Cond · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [SCAIL-2 Multi Reference Colored Mask](#node-1) | `SCAIL2MultiReferenceColoredMask` | 5 / 8 | `IMAGE` · `STRING` |
| [SCAIL-2 Scheduled Long Video](#node-2) | `SCAIL2ScheduledLongVideo` | 17 / 17 | `IMAGE` · `STRING` |
| [SCAIL-2 Scheduled Long Video (Internal SAM)](#node-3) | `SCAIL2ScheduledLongVideoWithSAM` | 23 / 10 | `IMAGE` · `STRING` |
| [SCAIL-2 Segment Plan Builder](#node-4) | `SCAIL2SegmentPlanBuilder` | 41 / 0 | `STRING` |
| [SCAIL-2 Segment Planner](#node-5) | `SCAIL2SegmentPlanner` | 5 / 0 | `STRING` |
| [SCAIL-2 Chunk Keyframe Extractor](#node-6) | `SCAIL2ChunkKeyframeExtractor` | 9 / 1 | `IMAGE` · `STRING` |
| [SCAIL-2 Keyframe Matrix Viewer](#node-7) | `SCAIL2KeyframeMatrixViewer` | 5 / 0 | Output node |
| [SCAIL-2 Align Reference Face To Crop](#node-8) | `SCAIL2AlignReferenceFaceToCrop` | 17 / 0 | `IMAGE` · `STRING` |
| [SCAIL-2 Face Composite Back](#node-9) | `SCAIL2FaceCompositeBack` | 14 / 0 | `IMAGE` · `STRING` |
| [SCAIL-2 Head Track Crop](#node-10) | `SCAIL2HeadTrackCrop` | 11 / 3 | `IMAGE` · `MASK` · `STRING` |

<a name="node-1"></a>

### SCAIL-2 Multi Reference Colored Mask

Workflow ID `SCAIL2MultiReferenceColoredMask` · Menu `SCAIL-2/Scheduled`

![SCAIL-2 Multi Reference Colored Mask · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `driving_track_data` | `SAM3_TRACK_DATA` | — |
| Required | `reference_count` | `INT` | 1 to 8 |
| Required | `object_indices` | `STRING` | Text |
| Required | `sort_by` | `COMBO` | Dropdown |
| Required | `replacement_mode` | `BOOLEAN` | Boolean |
| Optional | `reference_1_track_data` | `SAM3_TRACK_DATA` | — |
| Optional | `reference_2_track_data` | `SAM3_TRACK_DATA` | — |
| Optional | `reference_3_track_data` | `SAM3_TRACK_DATA` | — |
| Optional | `reference_4_track_data` | `SAM3_TRACK_DATA` | — |
| Optional | `reference_5_track_data` | `SAM3_TRACK_DATA` | — |
| Optional | `reference_6_track_data` | `SAM3_TRACK_DATA` | — |
| Optional | `reference_7_track_data` | `SAM3_TRACK_DATA` | — |
| Optional | `reference_8_track_data` | `SAM3_TRACK_DATA` | — |
| Output 1 | `pose_video_mask` | `IMAGE` | Image batch |
| Output 2 | `reference_1_mask` | `IMAGE` | Image batch |
| Output 3 | `reference_2_mask` | `IMAGE` | Image batch |
| Output 4 | `reference_3_mask` | `IMAGE` | Image batch |
| Output 5 | `reference_4_mask` | `IMAGE` | Image batch |
| Output 6 | `reference_5_mask` | `IMAGE` | Image batch |
| Output 7 | `reference_6_mask` | `IMAGE` | Image batch |
| Output 8 | `reference_7_mask` | `IMAGE` | Image batch |
| Output 9 | `reference_8_mask` | `IMAGE` | Image batch |
| Output 10 | `summary` | `STRING` | Text |

<a name="node-2"></a>

### SCAIL-2 Scheduled Long Video

Workflow ID `SCAIL2ScheduledLongVideo` · Menu `SCAIL-2/Scheduled`

![SCAIL-2 Scheduled Long Video · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `vae` | `VAE` | VAE |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `clip_vision` | `CLIP_VISION` | — |
| Required | `pose_video` | `IMAGE` | Image batch |
| Required | `segment_plan` | `STRING` | Text |
| Required | `seed` | `INT` | Integer |
| Required | `cfg` | `FLOAT` | 0.0 to 20.0 |
| Required | `mode` | `COMBO` | `replacement` / `animation` |
| Required | `max_frames` | `INT` | 0 to 100000 |
| Required | `max_chunk_frames` | `INT` | 17 to 81 |
| Required | `overlap_frames` | `INT` | 0 to 33 |
| Required | `reference_count` | `INT` | 1 to 8 |
| Required | `color_correction` | `BOOLEAN` | Boolean |
| Required | `cache_mode` | `COMBO` | Dropdown |
| Optional | `pose_video_mask` | `IMAGE` | Image batch |
| Optional | `reference_1` | `IMAGE` | Image batch |
| Optional | `reference_1_mask` | `IMAGE` | Image batch |
| Optional | `reference_2` | `IMAGE` | Image batch |
| Optional | `reference_2_mask` | `IMAGE` | Image batch |
| Optional | `reference_3` | `IMAGE` | Image batch |
| Optional | `reference_3_mask` | `IMAGE` | Image batch |
| Optional | `reference_4` | `IMAGE` | Image batch |
| Optional | `reference_4_mask` | `IMAGE` | Image batch |
| Optional | `reference_5` | `IMAGE` | Image batch |
| Optional | `reference_5_mask` | `IMAGE` | Image batch |
| Optional | `reference_6` | `IMAGE` | Image batch |
| Optional | `reference_6_mask` | `IMAGE` | Image batch |
| Optional | `reference_7` | `IMAGE` | Image batch |
| Optional | `reference_7_mask` | `IMAGE` | Image batch |
| Optional | `reference_8` | `IMAGE` | Image batch |
| Optional | `reference_8_mask` | `IMAGE` | Image batch |
| Output 1 | `frames` | `IMAGE` | Image batch |
| Output 2 | `used_pose_video_mask` | `IMAGE` | Image batch |
| Output 3 | `used_reference_mask_timeline` | `IMAGE` | Image batch |
| Output 4 | `summary` | `STRING` | Text |

<a name="node-3"></a>

### SCAIL-2 Scheduled Long Video (Internal SAM)

Workflow ID `SCAIL2ScheduledLongVideoWithSAM` · Menu `SCAIL-2/Scheduled`

![SCAIL-2 Scheduled Long Video (Internal SAM) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `vae` | `VAE` | VAE |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `clip_vision` | `CLIP_VISION` | — |
| Required | `pose_video` | `IMAGE` | Image batch |
| Required | `segment_plan` | `STRING` | Text |
| Required | `seed` | `INT` | Integer |
| Required | `cfg` | `FLOAT` | 0.0 to 20.0 |
| Required | `mode` | `COMBO` | `replacement` / `animation` |
| Required | `max_frames` | `INT` | 0 to 100000 |
| Required | `max_chunk_frames` | `INT` | 17 to 81 |
| Required | `overlap_frames` | `INT` | 0 to 33 |
| Required | `reference_count` | `INT` | 1 to 8 |
| Required | `color_correction` | `BOOLEAN` | Boolean |
| Required | `object_indices` | `STRING` | Text |
| Required | `reference_object_indices` | `STRING` | Text |
| Required | `sort_by` | `COMBO` | Dropdown |
| Required | `sam_detection_threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `sam_max_objects` | `INT` | 1 to 16 |
| Required | `sam_detect_interval` | `INT` | 1 to 999 |
| Required | `cache_mode` | `COMBO` | Dropdown |
| Optional | `sam_model` | `MODEL` | Diffusion model |
| Optional | `sam_conditioning` | `CONDITIONING` | Conditioning |
| Optional | `reference_1` | `IMAGE` | Image batch |
| Optional | `reference_2` | `IMAGE` | Image batch |
| Optional | `reference_3` | `IMAGE` | Image batch |
| Optional | `reference_4` | `IMAGE` | Image batch |
| Optional | `reference_5` | `IMAGE` | Image batch |
| Optional | `reference_6` | `IMAGE` | Image batch |
| Optional | `reference_7` | `IMAGE` | Image batch |
| Optional | `reference_8` | `IMAGE` | Image batch |
| Output 1 | `frames` | `IMAGE` | Image batch |
| Output 2 | `used_pose_video_mask` | `IMAGE` | Image batch |
| Output 3 | `used_reference_mask_timeline` | `IMAGE` | Image batch |
| Output 4 | `summary` | `STRING` | Text |

<a name="node-4"></a>

### SCAIL-2 Segment Plan Builder

Workflow ID `SCAIL2SegmentPlanBuilder` · Menu `SCAIL-2/Scheduled`

![SCAIL-2 Segment Plan Builder · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `segment_count` | `INT` | 1 to 8 |
| Required | `segment_1_frames` | `INT` | 1 to 100000 |
| Required | `segment_1_reference` | `INT` | 1 to 8 |
| Required | `segment_1_prompt` | `STRING` | Text |
| Required | `segment_1_negative` | `STRING` | Text |
| Required | `segment_1_boundary_overlap` | `INT` | -1 to 33 |
| Required | `segment_2_frames` | `INT` | 1 to 100000 |
| Required | `segment_2_reference` | `INT` | 1 to 8 |
| Required | `segment_2_prompt` | `STRING` | Text |
| Required | `segment_2_negative` | `STRING` | Text |
| Required | `segment_2_boundary_overlap` | `INT` | -1 to 33 |
| Required | `segment_3_frames` | `INT` | 1 to 100000 |
| Required | `segment_3_reference` | `INT` | 1 to 8 |
| Required | `segment_3_prompt` | `STRING` | Text |
| Required | `segment_3_negative` | `STRING` | Text |
| Required | `segment_3_boundary_overlap` | `INT` | -1 to 33 |
| Required | `segment_4_frames` | `INT` | 1 to 100000 |
| Required | `segment_4_reference` | `INT` | 1 to 8 |
| Required | `segment_4_prompt` | `STRING` | Text |
| Required | `segment_4_negative` | `STRING` | Text |
| Required | `segment_4_boundary_overlap` | `INT` | -1 to 33 |
| Required | `segment_5_frames` | `INT` | 1 to 100000 |
| Required | `segment_5_reference` | `INT` | 1 to 8 |
| Required | `segment_5_prompt` | `STRING` | Text |
| Required | `segment_5_negative` | `STRING` | Text |
| Required | `segment_5_boundary_overlap` | `INT` | -1 to 33 |
| Required | `segment_6_frames` | `INT` | 1 to 100000 |
| Required | `segment_6_reference` | `INT` | 1 to 8 |
| Required | `segment_6_prompt` | `STRING` | Text |
| Required | `segment_6_negative` | `STRING` | Text |
| Required | `segment_6_boundary_overlap` | `INT` | -1 to 33 |
| Required | `segment_7_frames` | `INT` | 1 to 100000 |
| Required | `segment_7_reference` | `INT` | 1 to 8 |
| Required | `segment_7_prompt` | `STRING` | Text |
| Required | `segment_7_negative` | `STRING` | Text |
| Required | `segment_7_boundary_overlap` | `INT` | -1 to 33 |
| Required | `segment_8_frames` | `INT` | 1 to 100000 |
| Required | `segment_8_reference` | `INT` | 1 to 8 |
| Required | `segment_8_prompt` | `STRING` | Text |
| Required | `segment_8_negative` | `STRING` | Text |
| Required | `segment_8_boundary_overlap` | `INT` | -1 to 33 |
| Output 1 | `segment_plan` | `STRING` | Text |
| Output 2 | `summary` | `STRING` | Text |

<a name="node-5"></a>

### SCAIL-2 Segment Planner

Workflow ID `SCAIL2SegmentPlanner` · Menu `SCAIL-2/Scheduled`

![SCAIL-2 Segment Planner · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `segment_plan` | `STRING` | Text |
| Required | `max_frames` | `INT` | 0 to 100000 |
| Required | `pose_frame_count` | `INT` | 0 to 100000 |
| Required | `max_chunk_frames` | `INT` | 17 to 81 |
| Required | `overlap_frames` | `INT` | 0 to 33 |
| Output 1 | `summary` | `STRING` | Text |

<a name="node-6"></a>

### SCAIL-2 Chunk Keyframe Extractor

Workflow ID `SCAIL2ChunkKeyframeExtractor` · Menu `SCAIL-2/Scheduled/Chunk Plan`

![SCAIL-2 Chunk Keyframe Extractor · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `video` | `IMAGE` | Image batch |
| Required | `mode` | `COMBO` | `planner_summary` / `standard_long_video` |
| Required | `max_chunk_frames` | `INT` | 17 to 81 |
| Required | `overlap_frames` | `INT` | 0 to 33 |
| Required | `max_frames` | `INT` | 0 to 100000 |
| Required | `include_final_anchor` | `BOOLEAN` | Boolean |
| Required | `contact_sheet_columns` | `INT` | 1 to 12 |
| Required | `contact_sheet_thumbnail_width` | `INT` | 96 to 1024 |
| Required | `boundary_anchor_mode` | `COMBO` | Dropdown |
| Optional | `planner_summary` | `STRING` | Connected input |
| Output 1 | `boundary_anchor_frames` | `IMAGE` | Image batch |
| Output 2 | `new_chunk_start_frames` | `IMAGE` | Image batch |
| Output 3 | `paired_keyframes` | `IMAGE` | Image batch |
| Output 4 | `contact_sheet` | `IMAGE` | Image batch |
| Output 5 | `summary` | `STRING` | Text |

<a name="node-7"></a>

### SCAIL-2 Keyframe Matrix Viewer

Workflow ID `SCAIL2KeyframeMatrixViewer` · Menu `SCAIL-2/Scheduled/Chunk Plan`

![SCAIL-2 Keyframe Matrix Viewer · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `paired_keyframes` | `IMAGE` | Image batch |
| Required | `summary` | `STRING` | Connected input |
| Required | `filename_prefix` | `STRING` | Text |
| Required | `save_location` | `COMBO` | Dropdown |
| Required | `display_group` | `COMBO` | Dropdown |

This node can serve as a workflow output.

<a name="node-8"></a>

### SCAIL-2 Align Reference Face To Crop

Workflow ID `SCAIL2AlignReferenceFaceToCrop` · Menu `SCAIL-2/Scheduled/Face Detail`

![SCAIL-2 Align Reference Face To Crop · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `face_crop_video` | `IMAGE` | Image batch |
| Required | `reference_image` | `IMAGE` | Image batch |
| Required | `target_frame_index` | `INT` | 0 to 999999 |
| Required | `face_scale` | `FLOAT` | 0.25 to 4.0 |
| Required | `x_offset_ratio` | `FLOAT` | -0.5 to 0.5 |
| Required | `y_offset_ratio` | `FLOAT` | -0.5 to 0.5 |
| Required | `face_size_basis` | `COMBO` | Dropdown |
| Required | `target_face_select` | `COMBO` | Dropdown |
| Required | `reference_face_select` | `COMBO` | Dropdown |
| Required | `padding_mode` | `COMBO` | Dropdown |
| Required | `insightface_model` | `COMBO` | Dropdown |
| Required | `provider` | `COMBO` | Dropdown |
| Required | `det_size` | `INT` | 160 to 2048 |
| Required | `face_detector_backend` | `COMBO` | Dropdown |
| Required | `mediapipe_model_selection` | `COMBO` | Dropdown |
| Required | `mediapipe_min_detection_confidence` | `FLOAT` | 0.01 to 0.99 |
| Required | `window_fit_mode` | `COMBO` | Dropdown |
| Output 1 | `aligned_reference_image` | `IMAGE` | Image batch |
| Output 2 | `debug_preview` | `IMAGE` | Image batch |
| Output 3 | `summary` | `STRING` | Text |

<a name="node-9"></a>

### SCAIL-2 Face Composite Back

Workflow ID `SCAIL2FaceCompositeBack` · Menu `SCAIL-2/Scheduled/Face Detail`

![SCAIL-2 Face Composite Back · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `full_body_video` | `IMAGE` | Image batch |
| Required | `refined_face_video` | `IMAGE` | Image batch |
| Required | `crop_masks` | `MASK` | Mask |
| Required | `crop_manifest` | `STRING` | Connected input |
| Required | `feather_px` | `INT` | 0 to 128 |
| Required | `mask_contract_px` | `INT` | 0 to 128 |
| Required | `color_correction` | `BOOLEAN` | Boolean |
| Required | `color_match_method` | `COMBO` | Dropdown |
| Required | `face_fit_mode` | `COMBO` | Dropdown |
| Required | `frame_mismatch_mode` | `COMBO` | Dropdown |
| Required | `stitch_mask_expand_px` | `INT` | 0 to 128 |
| Required | `stitch_mask_resize_mode` | `COMBO` | Dropdown |
| Required | `stitch_offset_x_px` | `INT` | -128 to 128 |
| Required | `stitch_offset_y_px` | `INT` | -128 to 128 |
| Output 1 | `frames` | `IMAGE` | Image batch |
| Output 2 | `summary` | `STRING` | Text |
| Output 3 | `debug_preview` | `IMAGE` | Image batch |

<a name="node-10"></a>

### SCAIL-2 Head Track Crop

Workflow ID `SCAIL2HeadTrackCrop` · Menu `SCAIL-2/Scheduled/Face Detail`

![SCAIL-2 Head Track Crop · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `full_body_video` | `IMAGE` | Image batch |
| Required | `crop_padding_ratio` | `FLOAT` | 0.0 to 3.0 |
| Required | `square_align` | `INT` | 1 to 256 |
| Required | `temporal_smoothing` | `FLOAT` | 0.0 to 0.98 |
| Required | `mask_expand_px` | `INT` | 0 to 128 |
| Required | `mask_blur_px` | `INT` | 0 to 64 |
| Required | `sam_detection_threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `sam_max_objects` | `INT` | 1 to 8 |
| Required | `sam_detect_interval` | `INT` | 1 to 999 |
| Required | `crop_mode` | `COMBO` | Dropdown |
| Required | `mask_component_mode` | `COMBO` | Dropdown |
| Optional | `head_masks` | `MASK` | Mask |
| Optional | `sam_model` | `MODEL` | Diffusion model |
| Optional | `head_conditioning` | `CONDITIONING` | Conditioning |
| Output 1 | `face_crop_video` | `IMAGE` | Image batch |
| Output 2 | `crop_masks` | `MASK` | Mask |
| Output 3 | `crop_manifest` | `STRING` | Text |
| Output 4 | `debug_preview` | `IMAGE` | Image batch |

[Node index](nodes.md)
