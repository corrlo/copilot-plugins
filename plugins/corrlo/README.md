# Corrlo — GitHub Copilot / VS Code Agent Plugin

Agent Plugins 1.0 package for **GitHub Copilot**: portable skills, a Corrlo-focused agent, and the remote Corrlo MCP server.

| | |
|---|---|
| **MCP** | `https://mcp.corrlo.com/mcp` (`com.corrlo/mcp`) |
| **Auth** | App Connect OAuth (DCR + PKCE) |
| **Consent** | https://www.corrlo.com/oauth/app-connect/consent |
| **Docs** | https://www.corrlo.com/mcp |
| **Version** | See `plugin.json` |

## What’s inside

| Component | Path | Purpose |
|-----------|------|---------|
| MCP | `mcp.json` | Hosted Streamable HTTP server |
| Skill | `skills/corrlo-setup/` | Connect / OAuth / account selection |
| Skill | `skills/corrlo-workspace/` | Tool map and task/CRM flows |
| Agent | `com.github.copilot/agents/corrlo-workspace.agent.md` | Corrlo-focused Copilot agent |
| Command | `com.github.copilot/commands/corrlo-accounts.prompt.md` | List / set Corrlo accounts |

## Requirements

- Corrlo account (https://www.corrlo.com)
- GitHub Copilot Chat with Agent mode
- Complete OAuth consent when the MCP server starts

Full tool list, scopes, and host configs: see the [repository README](../../README.md).

## Install

### Marketplace

```json
{
  "chat.plugins.enabled": true,
  "chat.plugins.marketplaces": ["corrlo/copilot-plugins"]
}
```

**Chat: Open Customizations** → Plugins → install **corrlo**.

### Manual MCP only

```json
{
  "servers": {
    "corrlo": {
      "type": "http",
      "url": "https://mcp.corrlo.com/mcp"
    }
  }
}
```

1. Copilot Chat → Agent mode → start/auth `corrlo` → Approve on Corrlo consent.
2. Try: “List my Corrlo accounts.” or use the **Corrlo Workspace** agent.
