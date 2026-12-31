---
name: colab-workflows
description: Master orchestrator skill for SMART_PLUGS Colab GPU/TPU TODOs. Enforces global CCU/token rules and routes to the specific Colab sub-skill. Use when running or automating any Colab task in SMART_PLUGS.
---

# Colab Workflows (`SMART_PLUGS`)

This is the master Colab skill. It enforces global CCU/token rules and calls the dedicated sub-skill for each task.

## Global Rules (Every Colab Job)

1. **Dry-run first:** Test scripts locally or on a **CPU** runtime (0 CCUs) with a tiny sample before attaching a GPU.
2. **Match hardware to job:** Start on **T4** (~1.0–1.7 CCUs/hr). Escalate to **L4** or **A100** only if VRAM or runtime requires it.
3. **Auto-release runtime:** Every GPU/TPU script must end with:
   ```python
   from google.colab import runtime
   runtime.unassign()
   ```
4. **Save outputs to Drive:** Write checkpoints, models, and renders to `/content/drive/MyDrive/SMART_PLUGS/...` so disconnects never waste CCUs.
5. **Keep logs quiet:** Write training metrics to files; inspect only the last ~50 lines on failure.
6. **Use a small-AI worker for execution loops:** Design the script with the main frontier model, then delegate dry-runs, `colab log --tail` triage, and output summaries to a smaller/faster worker model.

## Sub-Skills Called by This Workflow

Always load **Fast Reconnect** first, then load the sub-skill matching the active TODO:

| Purpose | Skill File |
| :--- | :--- |
| Survive VM resets & wheel caching (always load first) | `.agents/skills/colab-fast-reconnect/SKILL.md` |
| TODO 1: Load / appliance signature ML | `.agents/skills/colab-tinyml-load-signature/SKILL.md` |
| TODO 2: Fault & arc / overload detection | `.agents/skills/colab-fault-detection/SKILL.md` |
| TODO 3: Thermal & relay-wear sweeps | `.agents/skills/colab-thermal-sweeps/SKILL.md` |
| TODO 4: Headless Blender product renders | `.agents/skills/colab-blender-renders/SKILL.md` |
| TODO 5: Linux CI firmware builds (`SW/`) | `.agents/skills/colab-linux-ci-builds/SKILL.md` |
