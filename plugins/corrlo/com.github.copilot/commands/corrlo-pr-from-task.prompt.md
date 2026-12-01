---
description: "Draft a GitHub PR title and body from a Corrlo task and the current branch diff"
---

Follow the `corrlo-pr-from-task` skill.

1. Load the Corrlo task + comments.
2. Inspect git status/log/diff (and `gh` if available) for this branch.
3. Draft Summary, Corrlo linkage, and Test plan — every summary bullet backed by the diff.
4. Show the draft; create the PR with `gh` only if I ask.
