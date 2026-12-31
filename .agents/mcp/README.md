# MCP Policy & Setup Notes (`.agents/mcp/`)

This directory documents Model Context Protocol (MCP) usage for `SMART_PLUGS`.

## Rules

1. **Keep configs out of `.agents/`:** Store active workspace MCP server definitions in root `.mcp.json` (or `.github/mcp.json` / harness-specific config), not under `.agents/`.
2. **Task-scoped use:** Enable and invoke only the MCP servers needed for the active task.
3. **Review before enabling:** Verify each server's publisher, permissions, network access, and launch command before enabling it.
4. **No secrets in git:** Never commit API keys, tokens, or personal credentials in `.mcp.json` or `.agents/mcp/`.
