---
name: colab-thermal-sweeps
description: Run Monte Carlo thermal and relay-wear sweeps for SMART_PLUGS HW/ and MECHANICAL/ enclosure airflow on Colab. Use for TODO 3 (Thermal & relay-wear sweeps).
---

# Colab Thermal & Relay-Wear Sweeps

* **Hardware:** **CPU** first (0 CCUs); switch to **T4** only for GPU-accelerated NumPy/CuPy sweeps (>1M samples).
* **Prerequisites:** Apply `.agents/skills/colab-fast-reconnect/SKILL.md`.

## Steps

1. Parameterize ambient temperature, load current (0–16 A), contact resistance, and relay duty cycle from `HW/` calculations.
2. Sweep 10k–100k scenarios, plot worst-case hotspot and temperature-rise curves, and save summary CSV/PNGs to Drive.
3. End with `runtime.unassign()` if a GPU was attached.
4. Cross-check results against IEC 60884-1 limits in `HW/TODOs.md`.
