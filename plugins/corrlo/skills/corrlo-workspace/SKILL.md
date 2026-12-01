---
name: corrlo-workspace
description: Route Corrlo work in GitHub Copilot to the right workflow skill and MCP reads. Use when the user mentions Corrlo tasks, CRM, backlog, employees, or subscription but has not already named a specific workflow.
---

## Prefer workflow skills

| User intent | Skill |
|-------------|--------|
| Implement / start a Corrlo task in this repo | `corrlo-implement-task` |
| PR title/body from a Corrlo task + branch diff | `corrlo-pr-from-task` |
| Standup / daily focus across Corrlo + git/PRs | `corrlo-standup-brief` |
| Customer/deal context while coding | `corrlo-crm-coding-context` |
| MCP missing / auth | `corrlo-setup` |

This skill is the **router + light lookup** path when none of the above clearly match.

## Preconditions

1. `corrlo_*` tools present (else `corrlo-setup`).
2. Account selected when the user has multiple memberships.

## Lightweight lookups

Use MCP for facts, then answer in Copilot with ids/titles — do not stop at a tool catalog:

- Identity / plan: `corrlo_whoami`, `corrlo_get_subscription`, `corrlo_get_mcp_usage`
- People: `corrlo_list_employees`, `corrlo_search_employees`
- Work: `corrlo_list_workspaces`, `corrlo_search_backlog`, `corrlo_get_task`, `corrlo_list_task_comments`
- CRM: `corrlo_crm_list_*` / `corrlo_crm_get_*` (exact pluralized get names), `corrlo_crm_list_pipeline_stages`
- Cross-search: `corrlo_quick_search`

When the answer should change code or a PR, **hand off** to the matching workflow skill above.

## Writes

Default hosted MCP is read-oriented. Do not promise creates/updates unless write tools are actually listed in the session.
