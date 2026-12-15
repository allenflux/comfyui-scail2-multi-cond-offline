# SCAIL2 Multi-Cond

[简体中文](README.md) · English

## About

Plan SCAIL2 video segments and keyframes, track heads across frames, and align reference faces with the tracked crops.

**Features**

- Adjust temporal smoothing and padding for head tracking
- Scale and position the reference face along both axes
- Tune edge feathering and color correction during compositing

<details>
<summary>Supported options for common parameters</summary>

- [SCAIL-2 Head Track Crop](docs-en/ports-01.md#node-10) · `crop_mode`  
  `center_follow` · `fixed_canvas`
- [SCAIL-2 Head Track Crop](docs-en/ports-01.md#node-10) · `mask_component_mode`  
  `largest` · `all`
- [SCAIL-2 Align Reference Face To Crop](docs-en/ports-01.md#node-8) · `padding_mode`  
  `edge` · `reflect` · `black` · `white` · `mean`
- [SCAIL-2 Align Reference Face To Crop](docs-en/ports-01.md#node-8) · `provider`  
  `auto` · `cuda` · `cpu`
- [SCAIL-2 Align Reference Face To Crop](docs-en/ports-01.md#node-8) · `window_fit_mode`  
  `shift_inside_reference` · `strict_alignment`

</details>

<a name="catalog"></a>

[Browse all 10 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Track a head and align a reference face</summary>

1. Prepare video and reference portraits.
2. Track and crop the head.
3. Align the reference face to each crop.
4. Composite edits into the original frames.

Nodes · [SCAIL-2 Head Track Crop](docs-en/ports-01.md#node-10) · [SCAIL-2 Align Reference Face To Crop](docs-en/ports-01.md#node-8) · [SCAIL-2 Face Composite Back](docs-en/ports-01.md#node-9)

![Track a head and align a reference face (Chinese diagram)](docs-cn/art/workflow.svg)

![SCAIL-2 Head Track Crop wiring diagram](docs-cn/art/node-010.svg)

</details>

<details>
<summary>Plan two consecutive segments</summary>

Allocate `49` frames each to red and green paper scenes with a `5`-frame overlap and an `81`-frame chunk limit.

Example node · [SCAIL-2 Segment Planner](docs-en/ports-01.md#node-5)

![Plan two consecutive segments](docs-cn/art/node-005.svg)

</details>

## ComfyUI workflow

[Plan two consecutive segments · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/085-scail-segment-plan.json)

The preview should contain `"total_frames": 98`.

[Assign a reference image to each of four segments · JSON](workflow/SCAIL2_scheduled_long_video_template.json) · [Guide segment generation with built-in SAM tracking · JSON](workflow/comfyui_scail2_multi_cond_sample_internal.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-scail2-multi-cond-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `SCAIL-2 Head Track Crop`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
