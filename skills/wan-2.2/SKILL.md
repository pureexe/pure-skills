```markdown
---
name: wan-2.2
description: Generate videos locally using Wan 2.2 (TI2V-5B, T2V-A14B, and I2V-A14B) via Singularity and Diffusers.
---

# Wan 2.2 (Local Singularity)

Use the local Singularity container and model weights to run `WanPipeline` (text-to-video) or `WanImageToVideoPipeline` (image-to-video). **Select the model weight that matches the task and available VRAM.**

## Paths & Model Selection
- **Container:** `/pure/f1/singularity/wan-2.2.sif`
- **Docs:** `https://huggingface.co/docs/diffusers/en/api/pipelines/wan`

| Model Weight Path | Pipeline Class | Best For |
|---|---|---|
| `/pure/f1/models/wan2.2-ti2v-5b-diffusers` | `WanPipeline` or `WanImageToVideoPipeline` | Fast prototyping, lower VRAM (fits easily on 24GB GPUs), or unified T2V/I2V tasks. |
| `/pure/f1/models/wan2.2-t2v-a14b-diffusers` | `WanPipeline` | Highest quality **text-to-video** generation (requires more VRAM/offloading). |
| `/pure/f1/models/wan2.2-i2v-a14b-diffusers` | `WanImageToVideoPipeline` | Highest quality **image-to-video** generation (requires more VRAM/offloading). |

*(Note: Keep the exact directory spelling `wan2.2-i2v-a14b-diffusers` when mounting.)*

## Execution Command
Bind only the selected model directory to `/models/wan2.2` and run with `--nv`:

```bash
MODEL_DIR="/pure/f1/models/wan2.2-t2v-a14b-diffusers"  # Pick matching path from table above

singularity exec --nv \
  -B "${MODEL_DIR}:/models/wan2.2" \
  -B $(pwd):/work \
  /pure/f1/singularity/wan-2.2.sif \
  python3 /work/run_wan.py

```

## Minimal Python Script

```python
import torch
from diffusers import WanPipeline, WanImageToVideoPipeline
from diffusers.utils import export_to_video, load_image

model_path = "/models/wan2.2"
mode = "t2v"  # "t2v" or "i2v"

if mode == "t2v":
    pipe = WanPipeline.from_pretrained(
        model_path,
        torch_dtype=torch.bfloat16,
    )
    pipe.enable_model_cpu_offload()

    output = pipe(
        prompt="A cinematic drone shot of a misty mountain lake at sunrise",
        negative_prompt="blurry, low quality, distorted, static",
        height=704,
        width=1280,
        num_frames=49,  # Use 4k + 1 (e.g., 49, 81, 121)
        num_inference_steps=30,
        guidance_scale=5.0,
        generator=torch.Generator("cuda").manual_seed(42),
    ).frames[0]

elif mode == "i2v":
    pipe = WanImageToVideoPipeline.from_pretrained(
        model_path,
        torch_dtype=torch.bfloat16,
    )
    pipe.enable_model_cpu_offload()

    image = load_image("/work/input.png").convert("RGB")
    output = pipe(
        image=image,
        prompt="The subject slowly turns toward the camera as wind moves the hair",
        negative_prompt="blurry, low quality, distorted, static",
        height=704,
        width=1280,
        num_frames=49,
        num_inference_steps=30,
        guidance_scale=5.0,
        generator=torch.Generator("cuda").manual_seed(42),
    ).frames[0]

export_to_video(output, "/work/output.mp4", fps=24)

```

## Agent Notes

* **Selection rule:** Default to `wan2.2-t2v-a14b-diffusers` for final T2V and `wan2.2-i2v-a14b-diffusers` for final I2V when GPU memory permits. Use `wan2.2-ti2v-5b-diffusers` for quick drafts or constrained VRAM.
* **VRAM:** Keep `pipe.enable_model_cpu_offload()` enabled; for A14B models on single GPUs, add `pipe.vae.enable_tiling()` if decoding causes OOM.
* **Dimensions & Frames:** Keep `height` and `width` divisible by `32` (default `704x1280` or `1280x704`) and `num_frames` in `4k + 1` form (`49`, `81`, `121`).
* **Offline:** Always load from `/models/wan2.2` (do not fetch from Hugging Face Hub).
* **Inputs/Outputs:** Read and write all files inside the bound `/work` directory.
* **API check:** If a parameter differs in the container's `diffusers` version, inspect `inspect.signature(pipe.__call__)` inside the container before guessing.
