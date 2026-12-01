---
name: corrlo-pr-from-task
description: Draft a GitHub pull request title and body from a Corrlo task, its comments, and the current branch diff. Use when the user asks for a PR from a Corrlo task, ticket-linked PR description, or to open/summarize a PR tied to Corrlo work.
---

## Goal

Produce a **review-ready PR narrative** that links Corrlo work to the commits/diff in this Copilot session — not a raw task dump.

## Preconditions

1. Corrlo MCP available (else `corrlo-setup`, then return).
2. Active account set when the user has multiple memberships.
3. Prefer the branch that contains the work (ask if unclear).

## Workflow

### 1. Gather Corrlo context

- Resolve task (`corrlo_get_task` or search backlog → confirm).
- Load `corrlo_list_task_comments`.
- Note acceptance criteria, decisions, and open questions from description + comments.

### 2. Gather GitHub / git context (Copilot-side)

- `git status`, `git log` (vs base), and `git diff` against the default base branch (or the branch the user names).
- If `gh` is available: related open PRs for this branch; do not invent PR numbers.
- Map changed files to the task criteria; flag unrelated diffs.

### 3. Draft the PR

Use this structure (adapt tone to the repo’s recent PR style if visible):

```markdown
## Summary
- <1–3 bullets: what changed and why, tied to the Corrlo task>

## Corrlo
- Task: <title> (`<taskId>`)
- Workspace: <name/id if known>
- Criteria covered: <bullets>
- Criteria deferred / out of scope: <bullets or "none">

## Test plan
- [ ] <checks derived from criteria + changed areas>
```

**Title:** imperative, ≤ ~72 chars, optionally prefix with task id if the team does that.

### 4. Offer next actions

- Show the draft in chat for copy/paste, or
- If the user asks and `gh` works: `gh pr create` with that title/body (confirm base branch first).
- Suggest a one-line Corrlo comment: “PR opened: \<url\>” (draft only unless write tools exist).

## Quality bar

- Every Summary bullet must be supported by the diff or an explicit user statement.
- Do not claim tests were run unless evidence exists in the session.
- If the diff does not match the task, say so and ask whether to retarget the task or shrink the PR.

## Do not

- Paste the entire task description as the PR body.
- Invent reviewers, labels, or milestone fields.
- Open a PR without user confirmation when the branch is messy or mixed-purpose.
