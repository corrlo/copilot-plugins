---
name: corrlo-standup-brief
description: Build a standup or focus brief from Corrlo backlog/tasks plus local git and PR activity in the current Copilot workspace. Use for standup, daily focus, what should I work on, or status across Corrlo and this repo.
---

## Goal

A **single brief** a developer can speak or paste: Corrlo priorities aligned with what is actually in flight in this repository.

## Preconditions

1. Corrlo MCP available (else short `corrlo-setup`).
2. Active Corrlo account resolved.
3. Prefer the user’s employee identity from `corrlo_whoami` / employees search when filtering “my” work.

## Workflow

### 1. Corrlo slice

1. `corrlo_list_workspaces` → pick workspace(s) (ask if several).
2. `corrlo_search_backlog` for in-progress / my items (use query/status filters the API supports; if assignee filter is unclear, search then filter client-side by assignee fields).
3. For the top 3–5 items: `corrlo_get_task` (+ comments when status is unclear).

### 2. Repo slice (Copilot-side)

In parallel with local tools:

- Current branch, uncommitted changes, recent commits (today / since yesterday).
- Open PRs for this repo/user via `gh` when available.
- Failures or TODOs visible in the session (CI mention, failing tests) — only if observed.

### 3. Correlate

Build a table (or tight bullets):

| Focus | Corrlo task | Repo signal | Suggested next step |
|-------|-------------|-------------|---------------------|
| … | title + id | branch / PR / none | … |

Rules:

- Prefer tasks that match open branches/PRs or recent commits.
- Call out **orphans**: Corrlo in-progress with no repo signal, and repo work with no matching Corrlo task.
- Keep the spoken standup ≤ ~8 lines unless the user asks for detail.

### 4. Output formats

Default to **standup**:

1. Done since last standup (repo evidence first).
2. Doing now (correlated task + branch).
3. Blockers (from comments or missing info).
4. Ask / next (one concrete pick if overloaded).

Offer a **focus plan** variant: one recommended task + why + first implementation step (hand off to `corrlo-implement-task` if they agree).

## Do not

- Fabricate completed work.
- List every backlog item — curate.
- Treat MCP usage/subscription as the brief unless the user asked about capacity.
