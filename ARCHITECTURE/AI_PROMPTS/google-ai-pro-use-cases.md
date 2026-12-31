# Google AI Pro Use Cases — `SMART_PLUGS`

## Colab GPU / TPU (200 CCUs/month)
* **Load / appliance signature ML:** Train TinyML on current/power waveforms (fridge vs. heater vs. motor) → export INT8 model to `SW/`.
* **Fault & arc/overload detection:** Train anomaly detection on synthetic + bench current/voltage logs.
* **Thermal & relay-wear sweeps:** Run Monte Carlo thermal/duty-cycle simulations for `HW/` + `MECHANICAL/` enclosure airflow.
* **Product renders:** Headless Blender GPU renders from `MECHANICAL/` CAD for marketing/datasheets.
* **Linux CI firmware builds (0 CCUs):** Run CMake/unit tests (`SW/Tests/`) on CPU Colab when offloading from Windows.

## NotebookLM (300 sources/notebook)
* **Smart Plug "Product Bible":** Upload relay, current-sensor, AC/DC PSU, MCU datasheets + CE/UL/IEC clearance rules → verify creepage/clearance & pin specs before PCB fab.

## 1M-Context / Antigravity (`SW/` + `HW/` + `ARCHITECTURE/`)
* **Full-repo firmware review:** Audit `SW/` C++ tasks, `parameters.hpp`, and `CMakeLists.txt` in one shot.
* **Schematic ↔ firmware sync:** Cross-check `HW/` pinouts against `SW/` GPIO/ADC configs to catch conflicts early.
* **Automated test generation:** Expand `SW/Tests/` and `pytest` suites from `ARCHITECTURE/` specs.

## Flow / Veo / Vids
* **Launch & assembly media:** Generate product promo clips, installation guides, and demo videos from `MECHANICAL/` renders.
