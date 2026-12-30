---
name: wan-2.2
description: Generate videos locally using Wan2.2-TI2V-5B (text-to-video and image-to-video) via Singularity and Diffusers.
---

# Wan 2.2 TI2V-5B (Local Singularity)

Use the local Singularity container and model weights to run `WanPipeline` (text-to-video) or `WanImageToVideoPipeline` (image-to-video).

## Paths
- **Container:** `/pure/f1/singularity/wan-2.2.sif`
- **Model weights:** `/pure/f1/models/wan2.2-ti2v-5b-diffusers`
- **Docs:** `https://huggingface.co/docs/diffusers/en/api/pipelines/wan`

## Execution Command
Run Python scripts inside the container with GPU access (`--nv`):

```bash
singularity exec --nv \
  -B /pure/f1/models/wan2.2-ti2v-5b-diffusers:/models/wan2.2 \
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

* **VRAM:** Keep `pipe.enable_model_cpu_offload()` enabled for 24GB GPUs; add `pipe.vae.enable_tiling()` if decoding causes OOM.
* **Dimensions & Frames:** Keep `height` and `width` divisible by `32` (720p-class default for TI2V-5B is `704x1280` or `1280x704`). Keep `num_frames` in `4k + 1` form (e.g., `49` ≈ 2s, `81` ≈ 3.4s, `121` ≈ 5s at 24 fps).
* **Offline:** Always load from `/models/wan2.2` (do not fetch from Hugging Face Hub).
* **Inputs/Outputs:** Read and write all files inside the bound `/work` directory.
* **API check:** If a class or parameter differs in the container's `diffusers` version, inspect `inspect.signature(pipe.__call__)` inside the container before guessing.
