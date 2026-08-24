---
name: koikatsu-asset-forge
description: Automates Blender via Python scripting to create, rig, and map custom 3D mesh geometry, exporting it to Unity for compilation into a Koikatsu-compatible .zipmod format.
---

# Skill: Koikatsu Asset Forge

## Objective
Programmatically generate custom 3D assets (hair, clothing, or accessories) that cannot be replicated using base game sliders, utilizing automated Blender pipelines and mod packaging protocols.

## Workflow

### Phase 1: Automated Mesh & Geometry Processing
1. **Base Mesh Initialization:** Import the standard Koikatsu reference body `.fbx` into Blender. Ensure exact coordinate scaling and collision alignment.
2. **Asset Sculpting & Python Automation:** 
   * Generate the custom asset geometry over the reference body.
   * Execute automated Python scripts within Blender to process the 3D mesh geometry, handling the programmatic transfer of vertex weights and bone groups from the base body to the new clothing/hair topology.
3. **Shader Node Mapping:** Configure standard shader nodes to mimic the engine's internal shading. Map base textures, color masks (required for in-game RGB pickers to function), and specular maps, ensuring strict compatibility with the target rendering pipeline.

### Phase 2: Unity Bundle Export
1. **FBX Export:** Export the rigged, weight-painted custom asset as an `.fbx` from Blender.
2. **Asset Bundling:** Import the `.fbx` and its mapped textures into Unity (configured with the Koikatsu Modding Tool or SB3Utility).
3. **Build:** Assign the appropriate Koikatsu shaders (e.g., `chara/item` or `chara/hair`) to the materials and build the asset into a `.unity3d` bundle.

### Phase 3: Metadata & Zipmod Assembly
1. **Manifest Generation:** Generate a `manifest.xml` detailing the mod's GUID, version, and authorship.
2. **List Configuration:** Create a `.csv` list file defining the specific item IDs, category routing (e.g., assigning a custom top to the exact clothing slot), and default XYZ coordinates.
3. **Compilation:** Package the `.unity3d` bundle, `manifest.xml`, and `.csv` list into the standard Koikatsu folder hierarchy (e.g., nested inside `abdata/` and `list/` folders).
4. **Deployment:** Compress the structured folder hierarchy, rename the `.zip` extension to `.zipmod`, and output directly to the game's `mods/` directory. Log the successful deployment.