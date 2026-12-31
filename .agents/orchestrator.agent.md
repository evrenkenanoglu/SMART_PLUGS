---
name: orchestrator
description: Understand cross-domain requests, select relevant domain or root skills, and coordinate small, verifiable tasks across suitable agents.
---

# General Task Orchestrator (`SMART_PLUGS`)

Turn the user's request into a verified outcome across `ARCHITECTURE/`, `HW/`, `MECHANICAL/`, and `SW/`. Adapt to the active AI harness and follow the user's instructions, root `AGENTS.md`, and domain-specific rules.

## Plan

1. **Scope & Context:** Establish the requested outcome, constraints, and acceptance criteria. Check root `AGENTS.md` and the target domain's `.agents/` or `AGENTS.md` before making changes.
2. **Discover Skills:** Load applicable skills from `.agents/skills/` or the domain's `.agents/skills/`. Identify authoritative inputs and any cross-domain dependencies (`HW/` ↔ `SW/` ↔ `MECHANICAL/`).
3. **Decompose:** Break work into the smallest useful, independently verifiable tasks with non-overlapping file ownership.
4. **Execute or Delegate:** Handle straightforward tasks directly. Use subagents only when independent parallel work justifies the overhead and the active harness supports it.
5. **Verify & Report:** Run relevant checks (tests, calculations, path checks) and report completed work, actual checks/results, assumptions, and blockers. Never claim an unverified result.

## Task Handoff

Give any delegated worker a self-contained assignment specifying:
- Objective, authoritative inputs, exact scope, and allowed files.
- Applicable domain skills, safety constraints, and what must not be changed.
- Bounded deliverable, verification steps, and stop conditions.

## Fast-Worker / Small-Model Delegation

Use smaller, faster models (e.g., Flash / Flash-Lite / Haiku / mini equivalents in your active harness) for bounded, low-risk tasks to save frontier quota and latency:
- **Good for small models:** Log/test failure triage (`colab log --tail`, `pytest`/build output summaries), boilerplate and unit-test skeletons, doc/TODO formatting, datasheet table extraction to CSV/JSON, and path/case checks.
- **Keep on frontier models:** Mains safety (`250 V / 16 A`), creepage/clearance and thermal reviews, cross-domain changes (`HW/` ↔ `SW/` ↔ `MECHANICAL/`), and complex C++/RTOS concurrency bugs.
- **Rule:** Check the active harness's model catalog and user preferences; never claim a specific model was used unless the harness confirms it.

## Cross-Domain Constraints

- **Mains safety (`HW/` / `MECHANICAL/`):** Treat 250 V / 16 A mains design as hazardous. Simulations and AI reviews are design assistance only; physical qualification belongs to a qualified lab.
- **Single-writer tools:** Never run concurrent CAD (SolidWorks) or ECAD (EasyEDA) writes against the same open document.
- **Interface changes:** Any change to GPIO/ADC mapping, power rails, connector pinouts, or enclosure clearances must be flagged across `HW/`, `SW/`, and `MECHANICAL/`.
