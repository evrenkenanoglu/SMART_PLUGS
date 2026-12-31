---
name: colab-tinyml-load-signature
description: Train a TinyML load/appliance signature classifier on Colab T4/L4 and export an INT8 C header for SMART_PLUGS SW/. Use for TODO 1 (Load / appliance signature ML).
---

# Colab TinyML: Load / Appliance Signature ML

* **Hardware:** `T4` (escalate to `L4` only for large datasets).
* **Prerequisites:** Apply `.agents/skills/colab-fast-reconnect/SKILL.md` and dry-run on CPU first.

## Steps

1. Prepare a labeled CSV/Parquet dataset of bench waveforms (`I_rms`, `V_rms`, `P_active`, `PF`, or raw ADC windows) on Google Drive.
2. Dry-run feature extraction and 1D-CNN / tiny MLP training on **CPU** (0 CCUs) with 50 rows.
3. Run full training on **T4**, quantize to **INT8** (LiteRT / TFLite Micro), and convert to a C header (`xxd -i model.tflite > model_data.h`).
4. Save `model.tflite` and `model_data.h` to Drive, call `runtime.unassign()`, and integrate `model_data.h` into `SW/`.
