# SMART_PLUGS — Always-On AI Policy

This file is the repository-wide, tool-agnostic policy for any AI assistant or agent (Antigravity, Claude Code, Codex, Copilot CLI, Gemini CLI, Cursor, etc.) working in `SMART_PLUGS`.

## Workspace Map

| Folder | Domain | Domain AI Instructions |
| :--- | :--- | :--- |
| `ARCHITECTURE/` | System specs, diagrams, AI prompts | `ARCHITECTURE/AI_PROMPTS/` |
| `HW/` | Schematics, PCB, EMC, power & safety calcs | `HW/.agents/` |
| `MECHANICAL/` | Enclosures, 3D CAD, mechanical tolerances | `MECHANICAL/.agents/` |
| `SW/` | Embedded C++/CMake firmware, tasks, tests | `SW/AGENTS.md` |
| `.agents/` | Root cross-domain agents, skills, and MCP policy | `.agents/README.md` |
| `TODOs.md` | Project-wide AI & product tracking | `TODOs.md` |

## Core Rules (All AI Tools)

1. **Respect domain boundaries:** When working inside `HW/`, `MECHANICAL/`, or `SW/`, read that folder's own `AGENTS.md` / `.agents/` instructions first.
2. **Safety & compliance:** `SMART_PLUGS` is a mains-voltage (250 V / 16 A) product. Treat all mains, creepage/clearance, thermal, and protective-earth work as hazardous. AI analysis and simulations are design assistance only—not proof of safety or regulatory compliance.
3. **Cross-domain consistency:** Changes to pinouts, power rails, enclosure dimensions, or mechanical mounting affect multiple domains (`HW/` ↔ `SW/` ↔ `MECHANICAL/`). Flag cross-domain impacts explicitly instead of silently assuming.
4. **Verify before claiming:** Only report file paths, symbol names, calculations, and test/DRC results directly observed in tool output.
5. **Preserve user work:** Do not overwrite released artifacts, backups, or untracked user edits without explicit authorization.
6. **Answer style:** Always follow `.agents/answer-style.md` (direct answer, no filler, very short bullets, simple terms, no hallucination).
