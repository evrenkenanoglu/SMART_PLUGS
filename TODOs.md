# 📋 TODOs

Last updated: 2026-12-30. Move items between sections as work progresses.
Use-case reference: `ARCHITECTURE/AI_PROMPTS/google-ai-pro-use-cases.md`.

---

## 📝 TO-DO

### 💳 Google AI Pro Setup & Perks Activation
- [ ] 🔑 Subscribe to **Google AI Pro** and expand all collapsed benefit cards at `one.google.com/about/google-ai-plans/`.
- [ ] ☁️ Join the **Google Developer Program** with the same Google account to claim **$10/month** AI Studio / Cloud API credits and **200 Colab Compute Units (CCUs)/month**.
- [ ] 👨‍👩‍👧‍👦 Enable **Family Sharing** for the **5 TB** storage pool and activate **YouTube Premium Lite**, **Google Health Premium**, and **Google Home Premium** (if available in region).
- [ ] 🔐 Configure headless ADC auth (`gcloud auth application-default login` with Colaboratory scopes) if using `google-colab-cli` from WSL2/Linux.
- [ ] ⚙️ Configure **Personal Intelligence** (opt-in apps only), **Scheduled Actions**, and **Gems** (e.g., daily summary, code-review Gem).

### ⚡ Colab GPU / TPU (`SMART_PLUGS`)
> Instructions: `.agents/skills/colab-workflows/SKILL.md`
- [ ] 📦 **Build Drive wheel cache (0 CCUs):** On a free CPU runtime, mount Drive and populate `/content/drive/MyDrive/SMART_PLUGS/wheels/` per `.agents/skills/colab-fast-reconnect/SKILL.md`.
- [ ] 🔌 **Load / appliance signature ML:** Collect bench current/power waveforms (fridge, heater, motor) → train TinyML classifier on Colab T4/L4 → export INT8 model to `SW/`.
- [ ] 🚨 **Fault & arc/overload detection:** Train anomaly detection on synthetic + bench current/voltage logs; end script with `runtime.unassign()` to avoid idle CCU burn.
- [ ] 🌡️ **Thermal & relay-wear sweeps:** Run Monte Carlo thermal/duty-cycle simulations for `HW/` + `MECHANICAL/` enclosure airflow.
- [ ] 🎨 **Product renders:** Run headless Blender GPU renders from `MECHANICAL/` CAD for datasheets and launch pages.
- [ ] 🛠️ **Linux CI firmware builds (0 CCUs):** Test offloading `SW/` firmware builds and `SW/Tests/` unit tests to a CPU Colab runtime (`.agents/skills/colab-linux-ci-builds/SKILL.md`).
- [ ] 🤖 **Small-AI worker for Colab loops:** Set up and test a fast/small AI worker to handle Colab dry-runs, `colab log --tail` error triage, and artifact/output summaries while keeping script design on the main model.

### 📚 NotebookLM ("Smart Plug Product Bible")
- [ ] 📓 Create a `SMART_PLUGS` notebook (up to 300 sources) and upload datasheets for the relay, current sensor, AC/DC PSU, ESP32-C6-WROOM-1-N8, and AMS1117.
- [ ] ⚖️ Add IEC 60884-1 (temperature rise) and IEC 60664-1 (clearance/creepage) reference texts → cross-check pin specs, strapping pins, and creepage/clearance before PCB fab.

### 🧠 1M-Context / Antigravity (`SW/` + `HW/` + `ARCHITECTURE/`)
- [ ] 🔍 **Full-repo firmware audit:** Review `SW/` C++ tasks, `main.cpp`, `parameters.hpp`, and `CMakeLists.txt` in a single context window.
- [ ] 📌 **Schematic ↔ firmware sync:** Cross-check `HW/` pinouts (main board + UI board) against `SW/` GPIO/ADC configs to catch conflicts early.
- [ ] 🧪 **Automated test expansion:** Generate additional `SW/Tests/` and `pytest` cases directly from `ARCHITECTURE/SPECS/`.
- [ ] 🔎 **Cross-domain review:** Run `.agents/agents/cross-domain-review.agent.md` to verify `HW/` ↔ `SW/` ↔ `MECHANICAL/` ↔ `ARCHITECTURE/SPECS/`.
- [ ] ⚡ **Pilot small-AI worker:** Test a fast/small worker model on triaging `SW/Tests/` output or extracting datasheet tables to CSV.

### 🎬 Flow / Veo / Vids (Marketing & Docs)
- [ ] 🎥 Generate short product promo clips, installation guides, and demo videos from `MECHANICAL/` renders.

---

## 🚧 IN-PROGRESS

- [ ] 📄 Reference docs created for Google AI Pro capabilities and `SMART_PLUGS` use cases (`ARCHITECTURE/AI_PROMPTS/google-ai-pro-use-cases.md`).

---

## ✅ DONE

- [x] 🗂️ Researched Google AI Pro full features, Colab CCU burn-rate optimization, and `SMART_PLUGS` use cases (2026-12-30).
- [x] ⚡ Added generic fast-worker / small-model delegation policy to `.agents/orchestrator.agent.md` (2026-12-30).
