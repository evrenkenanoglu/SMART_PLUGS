---
name: colab-blender-renders
description: Run headless Blender CUDA GPU product renders from SMART_PLUGS MECHANICAL/ CAD on Colab T4/L4. Use for TODO 4 (Product renders).
---

# Colab Headless Blender Product Renders

* **Hardware:** `T4` or `L4` (Cycles CUDA GPU rendering).
* **Prerequisites:** Apply `.agents/skills/colab-fast-reconnect/SKILL.md` and save `.blend` scenes + outputs on Drive.

## Steps

1. Export `.STL` / `.OBJ` / `.GLB` from `MECHANICAL/` locally and build/verify the `.blend` scene (camera, lighting, materials) at low samples on your PC.
2. Upload the `.blend` file to Drive (`/content/drive/MyDrive/SMART_PLUGS/`), install Blender in Colab, and render headless:
   ```bash
   blender -b /content/drive/MyDrive/SMART_PLUGS/render.blend \
     -o /content/drive/MyDrive/SMART_PLUGS/out/frame_#### -F PNG -f 1 -- --cycles-device CUDA
   ```
3. Call `runtime.unassign()` immediately after rendering finishes.
