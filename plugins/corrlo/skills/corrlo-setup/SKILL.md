---
name: corrlo-setup
description: First-time Corrlo MCP connect in GitHub Copilot. Use only when corrlo_* tools are missing, OAuth fails, or the user asks to connect Corrlo — then return to the original workflow skill.
---

## When to use

Only as a **precondition**. After tools work, switch to a workflow skill (`corrlo-implement-task`, `corrlo-pr-from-task`, `corrlo-standup-brief`, `corrlo-crm-coding-context`) or `corrlo-workspace`.

## Connect

Server id: `corrlo` → `https://mcp.corrlo.com/mcp` (App Connect OAuth). Consent: `https://www.corrlo.com/oauth/app-connect/consent`.

**VS Code / Copilot Chat:** Command Palette → **MCP: List Servers** → `corrlo` → Start/Restart → Approve consent → confirm `corrlo_*` tools appear.

Then: `corrlo_whoami` → `corrlo_list_accounts` → if multiple, ask and `corrlo_set_account`.

## Do not

- Turn the whole session into setup docs.
- Ask for PATs when OAuth works.
- Guess `accountId`.
