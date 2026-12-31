# Agent Workspace (Root — `SMART_PLUGS`)

This folder holds portable, tool-agnostic Agent Skills, custom agents, and MCP guidance for cross-domain work across `SMART_PLUGS`. `AGENTS.md` at the repository root is the always-on project policy.

```text
.agents/
  README.md
  answer-style.md
  orchestrator.agent.md
  agents/
    cross-domain-review.agent.md
  mcp/
    README.md
  skills/
    colab-blender-renders/
      SKILL.md
    colab-fast-reconnect/
      SKILL.md
    colab-fault-detection/
      SKILL.md
    colab-linux-ci-builds/
      SKILL.md
    colab-thermal-sweeps/
      SKILL.md
    colab-tinyml-load-signature/
      SKILL.md
    colab-workflows/
      SKILL.md
    project-navigation/
      SKILL.md
```

## How Different AI Harnesses Use This Folder

- **Always-on policy:** Read root `AGENTS.md` first.
- **Skills:** Stored in `.agents/skills/<skill-name>/SKILL.md` using the portable Agent Skills format. Harnesses that do not auto-discover `.agents/skills/` should read the relevant `SKILL.md` directly.
- **Domain overrides:** Domain-specific rules live in `HW/.agents/`, `MECHANICAL/.agents/`, and `SW/AGENTS.md`. Always load the domain folder's instructions when editing inside that domain.
- **MCP configuration:** Policy notes live in `.agents/mcp/`. Actual workspace MCP server definitions stay in root `.mcp.json` (or the active harness's documented config location), not inside `.agents/`.
