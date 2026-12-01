# Corrlo — GitHub Copilot / VS Code Agent Plugin

Agent Plugins 1.0 package for **GitHub Copilot**: Copilot-native workflows that combine live Corrlo Task & CRM data with the open repository, plus remote MCP.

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
| Skill | `skills/corrlo-implement-task/` | Task → repo plan → code |
| Skill | `skills/corrlo-pr-from-task/` | Task + branch diff → PR draft |
| Skill | `skills/corrlo-standup-brief/` | Backlog ↔ git/PR standup brief |
| Skill | `skills/corrlo-crm-coding-context/` | CRM facts → coding constraints |
| Skill | `skills/corrlo-workspace/` | Router + light lookups |
| Skill | `skills/corrlo-setup/` | Connect / OAuth (precondition only) |
| Agent | `com.github.copilot/agents/corrlo-workspace.agent.md` | Workflow-first Corrlo agent |
| Commands | `com.github.copilot/commands/*.prompt.md` | Slash entry points for each workflow |

## Copilot workflows (value beyond the connector)

1. **Implement from task** — load Corrlo task + comments, map to this repo, produce an implementation brief, then edit code.
2. **PR from task** — Corrlo acceptance criteria + `git`/`gh` diff → review-ready PR title/body with task linkage.
3. **Standup / focus** — correlate backlog with current branch, commits, and open PRs.
4. **CRM coding context** — company/deal stage and contacts constrain customer-facing changes in-session.

MCP supplies Corrlo facts; Copilot supplies repo intelligence and artifacts (plans, diffs, PR text).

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
2. Try the **Corrlo Workspace** agent, or: “Implement Corrlo task \<id\> in this repo” / “Draft a PR from my Corrlo task” / “Standup brief from Corrlo and this branch.”
