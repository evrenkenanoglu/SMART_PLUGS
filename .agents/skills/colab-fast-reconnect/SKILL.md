---
name: colab-fast-reconnect
description: Optimize Colab setup time and survive VM disconnects using a Drive wheel cache, delta requirements, uv, idempotent bootstrap, and checkpoint resume. Use before running any Colab job in SMART_PLUGS.
---

# Colab Fast Reconnect & Setup Optimization

Every Colab disconnect wipes `/content/`. Use this workflow so reconnects take seconds and burn zero paid GPU CCUs on setup.

## Steps

1. **Pre-cache wheels on Google Drive (run once on CPU = 0 CCUs):**
   ```bash
   pip download -r requirements-colab.txt -d /content/drive/MyDrive/SMART_PLUGS/wheels
   ```
   On GPU reconnect, install offline in seconds:
   ```bash
   pip install --no-index --find-links=/content/drive/MyDrive/SMART_PLUGS/wheels -r requirements-colab.txt
   ```
2. **Keep `requirements-colab.txt` delta-only:** Exclude `torch`, `numpy`, `pandas`, `scipy`, and CUDA (pre-installed in Colab). List only the extra packages your script needs.
3. **Use `uv` for online installs:** `pip install -q uv && uv pip install --system -r requirements-colab.txt` is 10–50× faster than `pip`.
4. **Use an idempotent `bootstrap.sh`:** Check if required packages are already importable before installing, sync the repo, and run a `--dry-run` check before starting the GPU job.
5. **Checkpoint + `--resume`:** Store datasets, `.blend` scenes, and checkpoints on Drive (`/content/drive/MyDrive/SMART_PLUGS/...`) and save state every N epochs/frames so disconnects resume instead of restarting.
