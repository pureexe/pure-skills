---
name: qwen-image-2.1
description: Generate or edit images locally using Qwen-Image 2.1 via Singularity and Diffusers.
---

# Qwen-Image 2.1 (Local Singularity)

Use the local Singularity container and model weights to run `QwenImage21Pipeline` for text-to-image generation and image editing.

## Paths
- **Container:** `/pure/f1/singularity/qwen-image-2.1.sif`
- **Model weights:** `/pure/f1/models/qwen-image-2.1`
- **Docs:** `https://huggingface.co/docs/diffusers/en/api/pipelines/qwenimage21`

## Execution Command
Run Python scripts inside the container with GPU access (`--nv`):

```bash
singularity exec --nv \
  -B /pure/f1/models/qwen-image-2.1:/models/qwen-image-2.1 \
  -B $(pwd):/work \
  /pure/f1/singularity/qwen-image-2.1.sif \
  python3 /work/run_qwen_image.py

```

## Minimal Python Script

```python
import torch
from diffusers import QwenImage21Pipeline
from PIL import Image

model_path = "/models/qwen-image-2.1"

pipe = QwenImage21Pipeline.from_pretrained(
    model_path,
    torch_dtype=torch.bfloat16,
).to("cuda")

# 1. Text-to-Image
image = pipe(
    prompt="A futuristic lab workstation with holographic displays",
    negative_prompt="blurry, low quality",
    width=1024,
    height=1024,
    num_inference_steps=30,
    guidance_scale=4.0,
    generator=torch.Generator("cuda").manual_seed(42),
).images[0]

image.save("/work/output.png")

# 2. Image Editing (optional: uncomment if editing an input image)
# init_image = Image.open("/work/input.png").convert("RGB")
# edited = pipe(
#     prompt="Change the lighting to warm sunset glow",
#     image=init_image,
#     num_inference_steps=30,
#     guidance_scale=4.0,
# ).images[0]
# edited.save("/work/edited.png")

```

## Agent Notes

* **VRAM:** If running out of memory on 24GB GPUs, replace `.to("cuda")` with `pipe.enable_model_cpu_offload()` and/or call `pipe.enable_vae_tiling()`.
* **Offline:** Always load from `/models/qwen-image-2.1` (do not fetch from Hugging Face Hub).
* **Inputs/Outputs:** Read and write all files inside the bound `/work` directory.
* **API check:** If a parameter name differs in the container's `diffusers` version, inspect `inspect.signature(pipe.__call__)` inside the container before guessing.