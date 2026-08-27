---
name: vroid-character-creator
version: 1.0.0
description: "Autonomously navigates VRoid Studio to recreate a 3D avatar from an input image by zooming into specific body sections, adjusting sliders, editing textures from scratch, and iteratively optimizing screen crops against reference crops using CLIP score feedback loops (target >= 0.98)."
author: AI Agent
tools_required:
  - pyautogui
  - pillow
  - torch
  - transformers (CLIP)
  - opencv-python
target_app: VRoid Studio
os_compatibility: Windows / macOS
---

# VRoid Studio Asset Generation Skill

Instructions for an LLM Agent to autonomously operate VRoid Studio to construct 3D avatars matching an input reference image using visual feedback loops and CLIP score maximization.

---

## Prerequisites & Tools Setup

The agent executes actions via Python system calls to capture the screen, compute similarity metrics, and perform OS-level mouse and keyboard control.

```python
import cv2
import torch
import numpy as np
import pyautogui
from PIL import Image
import transformers
from transformers import CLIPProcessor, CLIPModel

# Safety & Execution Delays
pyautogui.PAUSE = 0.15
pyautogui.FAILSAFE = True

# Initialize CLIP Model
model_id = "openai/clip-vit-large-patch14"
clip_model = CLIPModel.from_pretrained(model_id)
clip_processor = CLIPProcessor.from_pretrained(model_id)

def capture_screen(region=None) -> Image.Image:
    """Captures full screen or a bounded region (x, y, width, height)."""
    screenshot = pyautogui.screenshot(region=region)
    return screenshot

def compute_clip_score(img1: Image.Image, img2: Image.Image) -> float:
    """Computes cosine similarity between two image crops (Range -1.0 to 1.0)."""
    inputs = clip_processor(images=[img1, img2], return_tensors="pt", padding=True)
    with torch.no_grad():
        features = clip_model.get_image_features(**inputs)
        features = features / features.norm(p=2, dim=-1, keepdim=True)
        similarity = (features[0] @ features[1].T).item()
    return similarity

```

---

## VRoid Control Mapping & OS Primitive API

### Navigation Controls

* **Orbit Camera:** Middle Mouse Button (MMB) Click + Drag (`pyautogui.dragTo(x, y, button='middle')`)
* **Pan Camera:** `Shift` + MMB Drag or Right Mouse Button (RMB) Click + Drag
* **Zoom In / Out:** Mouse Wheel Scroll (`pyautogui.scroll(clicks)`)
* **Reset View / Focus:** Double-click mesh or press `F`

### GUI Layout Anchors (Relative Viewport Coordinates)

* **Top Navigation Bar:** Tabs for Face, Hair, Body, Outfit, Accessories.
* **Left Panel:** Preset selection and custom asset layers.
* **Right Panel:** Parameter Sliders (e.g., Height, Shoulder Width, Eye Size, Texture Offset).

---

## Execution Workflow

```
       [Input Reference Image]
                  │
                  ▼
┌───────────────────────────────────┐
│ Crop Input into 6 Body Categories │
│ (Head, Torso, L-Arm, R-Arm, Legs, │
│  Feet)                            │
└─────────────────┬─────────────────┘
                  │
                  ▼
┌───────────────────────────────────┐
│ Select Category Tab in VRoid GUI  │
└─────────────────┬─────────────────┘
                  │
                  ▼
┌───────────────────────────────────┐
│ Align VRoid Camera View to Focus  │
│ Target Region                     │
└─────────────────┬─────────────────┘
                  │
                  ▼
┌───────────────────────────────────┐ ◄────────────────┐
│ Perform Slider Optimization /     │                  │
│ Texture Modification              │                  │
└─────────────────┬─────────────────┘                  │
                  │                                    │
                  ▼                                    │ Loop until
┌───────────────────────────────────┐                  │ CLIP Score
│ Crop Rendered Viewport Region     │                  │ >= 0.98 or
└─────────────────┬─────────────────┘                  │ Max Iterations
                  │                                    │
                  ▼                                    │
┌───────────────────────────────────┐                  │
│ Compute CLIP Similarity Score     │                  │
└─────────────────┬─────────────────┘                  │
                  │                                    │
                  ▼                                    │
┌───────────────────────────────────┐                  │
│  Is Target Score (>= 0.98) Met?   │──── No ──────────┘
└─────────────────┬─────────────────┘
                  │ Yes
                  ▼
┌───────────────────────────────────┐
│ Next Body Category / Finalize     │
└───────────────────────────────────┘

```

---

## Step-by-Step Execution Protocol

### Step 1: Input Segmentation

1. Load the input reference image $I_{\text{ref}}$.
2. Use an object detection/keypoint model or bounding box heuristics to extract six discrete crops:
* `head`, `torso`, `left_arm`, `right_arm`, `legs`, `feet`



### Step 2: Camera Focus & Alignment

For each target section, navigate VRoid Studio's UI to the matching section tab, then adjust the camera viewport:

| Target Section | VRoid Category Tab | Camera Focus Action |
| --- | --- | --- |
| **Head** | `Face` / `Hair` | Pan up to head height; scroll wheel **Up** (+500) |
| **Torso** | `Outfit` -> `Tops` | Pan to chest level; scroll wheel **Up** (+200) |
| **Left Arm** | `Outfit` / `Body` | Pan to target center; orbit camera 30° Left |
| **Right Arm** | `Outfit` / `Body` | Pan to target center; orbit camera 30° Right |
| **Legs** | `Outfit` -> `Bottoms` | Pan down to lower body; scroll wheel **Up** (+200) |
| **Feet** | `Outfit` -> `Shoes` | Pan down to floor level; scroll wheel **Up** (+400) |

### Step 3: Parameter Optimization Loop

Execute an iterative gradient-free optimization (e.g., Coordinate Descent or Bayesian Optimization) over available slider coordinates in the Right Panel:

1. **Capture Crop:** Take a screenshot of the viewport region corresponding to the active camera frame: $I_{\text{viewport}}$.
2. **Compute Metric:** Calculate score $S = \text{compute\_clip\_score}(I_{\text{crop}}, I_{\text{viewport}})$.
3. **Adjust Parameters:**
* Move slider $P_i$ by increment $\Delta$.
* Re-capture viewport frame.
* If $S_{\text{new}} > S_{\text{old}}$, retain step; otherwise, reverse or decrement.


4. **Texture Overrides (Custom Assets from Scratch):**
* If slider values plateau at $S < 0.95$, open the **Edit Texture** view for the current slot.
* Clear default layer.
* Use standard drawing/projection tools or paste synthesized texture maps matching $I_{\text{crop}}$ features.



### Step 4: Termination Criteria

* Repeat adjustment until $S \ge 0.98$ for the target section crop.
* Once achieved, move to the next body section in sequence.
* Execute a final full-body orbit screenshot pass to verify overall structural coherence.