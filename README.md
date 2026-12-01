# Corrlo MCP (`com.corrlo/mcp`)

<!-- mcp-name: com.corrlo/mcp -->

**Corrlo** is a Task & CRM workspace for teams: accounts, employees, workspaces, tasks, projects, and sales CRM (companies, contacts, leads, opportunities, activities, pipelines).

This repository publishes:

1. The **hosted MCP server** metadata for the [GitHub MCP Registry](https://github.com/mcp) / official MCP Registry (`com.corrlo/mcp`)
2. A **GitHub Copilot / VS Code Agent Plugin** under `plugins/corrlo` (implement-from-task, PR-from-task, standup, CRM coding context + remote MCP)

| | |
|---|---|
| **MCP URL** | `https://mcp.corrlo.com/mcp` (Streamable HTTP) |
| **Registry name** | `com.corrlo/mcp` |
| **Auth** | OAuth 2.1 App Connect (DCR + PKCE) |
| **Consent** | https://www.corrlo.com/oauth/app-connect/consent |
| **Docs** | https://www.corrlo.com/mcp |
| **Website** | https://www.corrlo.com |
| **Support** | https://www.corrlo.com/support |
| **License** | MIT |

Official server card: [`server.json`](./server.json) (also published at https://www.corrlo.com/.well-known/mcp/server.json).

---

## Requirements

- A **Corrlo account** (sign up at https://www.corrlo.com). A trial or paid plan that includes MCP capacity is required to call tools against live data.
- An MCP-compatible host (GitHub Copilot / VS Code, Cursor, Claude, ChatGPT connectors, Slackbot MCP Client, etc.).
- Browser access to complete the one-time **Corrlo App Connect** OAuth consent.

### OAuth scopes (default = read)

Default production MCP requests these scopes:

```
openid profile email offline_access
account:employees:read account:subscription:read
task:workspaces:read task:tasks:read task:comments:read task:files:read
crm:companies:read crm:contacts:read crm:leads:read
crm:opportunities:read crm:activities:read crm:pipelines:read
```

Write tools (`corrlo_create_task`, CRM create, …) are **opt-in** on the server (`CORRLO_MCP_ALLOW_WRITE`) and require matching write scopes (`task:tasks:write`, `crm:*:write`, …). Public hosted MCP is read-focused by default.

---

## Configure the MCP server

### VS Code / GitHub Copilot

Add to `.vscode/mcp.json` (or user MCP settings):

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

1. Copilot Chat → **Agent** mode.
2. Start / authenticate the `corrlo` server.
3. Complete Corrlo sign-in and **Approve** on the consent screen.
4. Try: `List my Corrlo accounts.` or `Who am I in Corrlo?`

### Cursor / other HTTP MCP hosts

```json
{
  "mcpServers": {
    "corrlo": {
      "url": "https://mcp.corrlo.com/mcp"
    }
  }
}
```

Use OAuth when prompted. Redirect URIs are registered via Dynamic Client Registration against Corrlo Identity (`https://identity.corrlo.com/auth2`).

### Copilot Agent Plugin (this repo)

```json
{
  "chat.plugins.enabled": true,
  "chat.plugins.marketplaces": ["corrlo/copilot-plugins"]
}
```

Then: **Chat: Open Customizations** → Plugins → install **corrlo**.

### Copilot workflows in the plugin (beyond the MCP connector)

| Workflow | Skill / command | What Copilot produces |
|----------|-----------------|------------------------|
| Implement from task | `corrlo-implement-task` | Repo-grounded plan + code changes from a Corrlo task |
| PR from task | `corrlo-pr-from-task` | PR title/body from task criteria + branch diff |
| Standup / focus | `corrlo-standup-brief` | Standup script correlating backlog with git/PRs |
| CRM coding context | `corrlo-crm-coding-context` | Customer/deal constraints for in-repo changes |

Plugin package details: [`plugins/corrlo/README.md`](./plugins/corrlo/README.md).

---

## MCP tools and capabilities

After OAuth, the agent can call these tools (names as registered by the server).

### Identity & account

| Tool | What it does |
|------|----------------|
| `corrlo_whoami` | Current user (id, email, name) |
| `corrlo_list_accounts` | Memberships; pick an `accountId` |
| `corrlo_set_account` | Set active account for later tools |
| `corrlo_get_subscription` | Plan / limits |
| `corrlo_get_mcp_usage` | Daily MCP capacity usage |

### Workspaces, tasks, people, projects

| Tool | What it does |
|------|----------------|
| `corrlo_list_workspaces` / `corrlo_get_workspace` | List or fetch a workspace |
| `corrlo_search_backlog` | Search tasks in backlog |
| `corrlo_get_task` | Fetch one task |
| `corrlo_list_employees` / `corrlo_search_employees` | People in the account |
| `corrlo_list_projects` | Projects |
| `corrlo_quick_search` | Cross-entity quick search |

### CRM (read)

| Tool | What it does |
|------|----------------|
| `corrlo_crm_list_companies` / `corrlo_crm_get_companie` | Companies |
| `corrlo_crm_list_contacts` / `corrlo_crm_get_contact` | Contacts |
| `corrlo_crm_list_leads` / `corrlo_crm_get_lead` | Leads |
| `corrlo_crm_list_opportunities` / `corrlo_crm_get_opportunitie` | Opportunities |
| `corrlo_crm_list_activities` / `corrlo_crm_get_activitie` | CRM activities |
| `corrlo_crm_list_pipeline_stages` | Pipeline stages |

### Write (opt-in server flag)

| Tool | What it does |
|------|----------------|
| `corrlo_create_task` / `corrlo_update_task` | Create or update a task |
| `corrlo_crm_create_company` / `corrlo_crm_create_contact` / `corrlo_crm_create_lead` | Create CRM records |

### Example prompts

```text
List my Corrlo accounts.
Who am I in Corrlo?
Show workspaces in my active account.
Search the backlog for "onboarding".
List CRM companies, then get details for the first one.
```

**Multi-account tip:** call `corrlo_list_accounts`, then `corrlo_set_account` (or pass `accountId` on each tool).

---

## Repository layout

```
.
├── README.md                 # This file (MCP Registry + install docs)
├── server.json               # Official MCP Registry server card
├── LICENSE
├── .github/plugin/marketplace.json
└── plugins/corrlo/           # Copilot Agent Plugin package
    ├── plugin.json
    ├── mcp.json
    ├── README.md
    ├── skills/
    ├── com.github.copilot/
    └── assets/
```

---

## Privacy & support

- Privacy: https://www.corrlo.com/privacy  
- Terms: https://www.corrlo.com/terms  
- Support: https://www.corrlo.com/support  
- Product docs (MCP): https://www.corrlo.com/mcp  
