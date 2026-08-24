---
name: koikatsu-character-creator-agent
description: Comprehensive instructions for a vision-capable LLM agent to autonomously control a PC, navigate the Koikatsu Character Maker UI, and iteratively generate a 3D character card that accurately matches a reference image.
---

# Skill: Koikatsu Character Card Generation from Image

## Overview
Automate a vision-capable LLM agent to control the PC (via mouse/keyboard and OCR/screen parsing) to recreate a 3D character card in the **Koikatsu / Koikatsu Party** Character Maker. The agent will iteratively adjust parameters to visually match a provided reference image and export the final `.png` card.

---

## Prerequisites & Environment

### 1. System & Software
* **Game Executable:** `Koikatu! (32bit/64bit)` or `CharaStudio` (or `Maker.exe`).
* **Required Mods / Plugins:** 
  * **HF Patch** (or standard BepInEx setup).
  * **OverlayMods / MaterialEditor** (for custom textures and exact color matching).
  * **Slider Control / MoreSliders** (to bypass standard limits for precision).

### 2. Agent Capabilities
* **Vision Processing:** Active screen capture (minimum 1 FPS) for side-by-side comparison.
* **UI Interaction:** OCR and icon recognition for finding specific sliders and buttons.
* **Desktop Control:** Precision mouse control (click, drag, scroll) and keyboard input (typing hex codes, names, and using shortcuts).
* **Input Parameter:** A single target reference image (`input_image.png`).

---

## Operational Workflow

### Phase 1: Reference Analysis (Vision Processing)
Before launching the game, analyze `input_image.png` and extract the following core features:
1. **Face & Head:**
   * **Hair:** Base style, extensions, bangs, and lighting properties (Base, Highlight, Shadow colors).
   * **Eyes:** Shape (slanted, round), iris color, pupil pattern, eyebrow shape/arch.
   * **Structure:** Jawline depth, chin width, nose shape.
2. **Body & Proportion:**
   * Overall height and head-to-body ratio.
   * Bust size, shoulder width, waist width, and leg length.
   * Skin tone (extract RGB/Hex) and details (blush, moles, tan lines).
3. **Outfit & Accessories:**
   * Style categories: Top, Bottom, Innerwear, Legwear, Footwear.
   * Accessories: Headwear, glasses, ribbons, etc.
   * Dominant material colors (Primary, Secondary, Detail).

---

### Phase 2: Navigation & UI Initialization
1. **Launch:** Locate the shortcut or executable for "Koikatsu" or the standalone "Character Maker" and launch it.
2. **Setup:** Select the gender (Female/Male) matching the reference image. Wait 3-5 seconds for the UI layout to load completely.
3. **Tab Sequence:** To avoid visual obstruction and overlapping geometry, execute adjustments strictly in this sub-menu order:
   `[Body] ➔ [Face] ➔ [Hair] ➔ [Clothes] ➔ [Accessories] ➔ [Makeup/Details]`

---

### Phase 3: Fine-Tuning & Customization Protocol

For each tab, use OCR to locate the respective sliders/toggles. Ensure you wait 1-2 seconds after selecting an asset for the engine to load it.

#### A. Body Proportions (`[Body]` Tab)
* Adjust global scale first (**Height / Head Size**) to anchor proportions.
* Match the overall silhouette (**Shoulder, Waist, Hip**).
* Tweak limb ratios (**Arm length, Leg length, Thigh thickness**) using slider drags.

#### B. Facial Features (`[Face]` Tab)
* **Head Type:** Select the base mesh preset closest to the target jaw structure.
* **Eyes & Eyebrows:** Adjust vertical position, width, and angle. Use color pickers to input specific RGB/Hex values for the inner/outer iris.
* **Mouth:** Set mouth width, lip thickness, and default resting expression.

#### C. Hairstyle Construction (`[Hair]` Tab)
* Treat hair as modular zones: **Bangs (Front), Main (Back), Sides, and Extensions (Top/Ahoge)**.
* **Color Matching:** Input explicit Hex codes for Base, Tip, Shadow, and Highlight colors to mimic the lighting in the reference.

#### D. Clothing & Accessories (`[Clothes]` & `[Accessory]` Tabs)
* Search the catalog for matching silhouette items.
* **Accessory Adjustments:** For items like hats or glasses, open the advanced panel and manipulate exact coordinates: `Position (X, Y, Z)`, `Rotation (X, Y, Z)`, and `Scale (X, Y, Z)`.

---

### Phase 4: Self-Correction & Verification Loop
Execute this iterative loop during and after Phase 3 to ensure high fidelity:

1. **Capture Canvas:** Press `Spacebar` to hide the UI and take a clean screenshot of the viewport.
2. **Camera Angles:** Validate from the front, side, and 3/4 angles using the right mouse button to rotate and scroll wheel to zoom.
3. **Delta Scoring (0 to 10):** Evaluate the similarity of the current render against `input_image.png` based on hair silhouette, eye shape, body proportions, and clothing match.
4. **Iterative Refinement:**
* If similarity is `< 8.5/10`: Identify the largest discrepancy, restore the UI, and nudge the relevant sliders by ±5 to ±10 units.
* **Custom Asset Trigger:** Track the delta score across iterations. If the score remains below `7.5/10` after 3 consecutive attempts due to geometric limitations of the base game items (e.g., missing a specific hairstyle, unique clothing structure, or accessory), halt UI adjustments.
* **Fallback Action:** Log the specific missing structural piece and automatically invoke the `koikatsu-asset-forge` skill to generate the required custom item from scratch.


---

### Phase 5: Saving & Output
1. **Final Review:** Perform a full 360-degree check to ensure no clipping between hair and clothing.
2. **System Save:** Click the **Save / System** folder icon in the lower right (or top left depending on the UI layout).
3. **Data Entry:** Type the character's name, birthdate, and select a personality using the keyboard.
4. **Export:** Click **Save** to generate the card. 
5. **Validation:** Output a system log confirming the `.png` card was successfully saved to `UserData/chara/female/` (or `male/`). Safely exit the application.

---

## Key Coordinates & Shortcut Reference
* **Hide/Show UI:** `Spacebar` (Toggle)
* **Reset Camera:** `F5` (or UI Camera Reset button)
* **Color Picker Interaction:** Click color field ➔ Type Hex value or adjust HSV sliders ➔ Click `OK`