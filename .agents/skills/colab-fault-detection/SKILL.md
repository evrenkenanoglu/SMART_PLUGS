---
name: colab-fault-detection
description: Train a fault, arc, and overload anomaly detector on Colab T4 from synthetic and bench waveforms for SMART_PLUGS. Use for TODO 2 (Fault & arc/overload detection).
---

# Colab Fault & Arc / Overload Detection

* **Hardware:** `T4` for training; **CPU** (0 CCUs) for evaluation.
* **Prerequisites:** Apply `.agents/skills/colab-fast-reconnect/SKILL.md` and dry-run on CPU first.

## Steps

1. Combine bench current/voltage logs with synthetic fault injections (arc spikes, inrush vs. sustained overload, relay chatter).
2. Train a lightweight autoencoder, decision forest, or tiny neural net on **T4**.
3. Save model weights/thresholds to Drive and call `runtime.unassign()`.
4. Switch to **CPU** (0 CCUs) to evaluate precision and false-positive rates before integrating into `SW/`.
