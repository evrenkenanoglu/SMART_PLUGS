---
name: project-navigation
description: Navigate SMART_PLUGS across ARCHITECTURE/, HW/, MECHANICAL/, and SW/, and load the right domain-specific AI rules. Use when starting a cross-domain task or locating authoritative files.
---

# Project Navigation (`SMART_PLUGS`)

## Top-Level Layout

- `AGENTS.md` — Always-on root policy for all AI tools.
- `TODOs.md` — Project-wide AI & product tracking.
- `ARCHITECTURE/` — System specs (`SPECS/`), diagrams (`DIAGRAMS/`), and AI workflows (`AI_PROMPTS/`).
- `HW/` — Schematics, PCB, EMC, power calculations, and `HW/.agents/` + `HW/TODOs.md`.
- `MECHANICAL/` — 3D CAD, enclosures, and `MECHANICAL/.agents/`.
- `SW/` — Embedded C++/CMake firmware, `Tasks/`, `Tests/`, `Tools/`, and `SW/AGENTS.md`.

## Steps

1. Read root `AGENTS.md`.
2. Identify which domain(s) the task touches (`HW/`, `MECHANICAL/`, `SW/`, `ARCHITECTURE/`).
3. Load that domain's own `AGENTS.md` or `.agents/` skills before proposing edits.
4. If the task spans two domains (e.g., pinout change or enclosure fit), check both domains and flag any conflicts explicitly.
