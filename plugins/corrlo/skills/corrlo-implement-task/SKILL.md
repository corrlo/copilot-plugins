---
name: corrlo-implement-task
description: Turn a Corrlo task into a concrete implementation plan and code changes in the open GitHub Copilot workspace. Use when the user wants to implement, start, or work on a Corrlo task, backlog item, or ticket against the current repository.
---

## Goal

Bridge **Corrlo task intent** with **this repository**: acceptance criteria, comments, and assignees become a scoped implementation plan, then optional code edits — not a tool dump.

## Preconditions

1. Corrlo MCP tools available; if not, follow `corrlo-setup` briefly then return here.
2. Active Corrlo account resolved (`corrlo_list_accounts` → `corrlo_set_account` when needed).
3. Working directory is the target repo (or the user named the repo/path).

## Workflow

### 1. Resolve the task

- If the user gave a task id → `corrlo_get_task`.
- Else ask for workspace (or `corrlo_list_workspaces`) → `corrlo_search_backlog` with their query → confirm the match → `corrlo_get_task`.
- Always load `corrlo_list_task_comments` (and `corrlo_list_task_attachments` metadata if useful). Do not invent requirements missing from task/comments.

### 2. Ground in the repo (Copilot-side)

Inspect the open workspace with normal Copilot tools (file search, read, git status/diff/log as needed):

- Map task keywords to likely packages/modules/services.
- Note existing patterns, tests, and AGENTS.md / module boundaries if present.
- Call out mismatches (e.g. task asks for mobile change but only BE is open).

### 3. Produce an implementation brief

Output a short brief **before** large edits:

1. **Task** — title, id, status, assignees, workspace.
2. **Acceptance criteria** — bullets extracted from description + comments (quote or paraphrase; mark assumptions).
3. **Touch map** — files/packages to change vs leave alone.
4. **Plan** — ordered steps (smallest coherent change first).
5. **Risks / open questions** — blockers that need the user.

Ask once to proceed if the change is large or ambiguous; then implement.

### 4. Implement

- Prefer the smallest diff that satisfies the extracted criteria.
- Match project conventions; do not expand scope into unrelated refactors.
- After edits, summarize what was done vs remaining criteria.
- Optionally draft a commit message that cites the Corrlo task id/title.

### 5. Hand back to Corrlo (optional)

If write tools exist and the user asks: add a progress comment via available write tools. Otherwise paste a comment draft the user can post in Corrlo. Never invent write success.

## Do not

- Start coding from a vague title alone without loading task + comments.
- Treat the MCP tool list as the deliverable — the deliverable is the plan/code in this repo.
- Promise status updates in Corrlo unless write tools are present.
