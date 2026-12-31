---
name: colab-linux-ci-builds
description: Offload SMART_PLUGS SW/ firmware builds and unit tests to a free CPU Colab Linux runtime. Use for TODO 5 (Linux CI firmware builds).
---

# Colab Linux CI Firmware Builds (`SW/`)

* **Hardware:** **CPU only** (**0 CCUs**).

## Steps

1. Inspect `SW/` (`SW/AGENTS.md`, `SW/CMakeLists.txt`, `SW/config_tasks.yaml`, `SW/Tools/`, `SW/Tests/`) to follow the project's actual build and test setup.
2. Sync `SW/` into the Colab CPU runtime and run the discovered build and test workflow.
3. Collect build and test outputs; no GPU/TPU allocation is needed.
