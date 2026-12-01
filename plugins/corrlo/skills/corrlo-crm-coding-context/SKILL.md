---
name: corrlo-crm-coding-context
description: Pull Corrlo CRM company, contact, lead, or opportunity context into a coding or PR session so customer-facing changes match real account constraints. Use when implementing features for a named customer/account, drafting customer-specific docs, or reviewing code against a deal or company in Corrlo.
---

## Goal

Ground **customer-facing engineering work** in live CRM facts (account, deal stage, contacts) while Copilot edits this repo — not a CRM browser substitute.

## Preconditions

1. Corrlo MCP available (else `corrlo-setup`).
2. Active account set when needed.
3. User named a company, contact, lead, opportunity, or customer keyword — or the branch/PR/task already names one.

## Workflow

### 1. Resolve CRM entities

Prefer the narrowest match:

| User cue | Tools |
|----------|--------|
| Company / account | `corrlo_crm_list_companies` → `corrlo_crm_get_companie` |
| Person | `corrlo_crm_list_contacts` → `corrlo_crm_get_contact` |
| Lead | `corrlo_crm_list_leads` → `corrlo_crm_get_lead` |
| Deal / opportunity | `corrlo_crm_list_opportunities` → `corrlo_crm_get_opportunitie` + `corrlo_crm_list_pipeline_stages` |
| Recent activity | `corrlo_crm_list_activities` / `corrlo_crm_get_activitie` |

Confirm when multiple hits. Use exact tool names (some CRM get tools keep pluralized OpenAPI suffixes).

### 2. Optional task link

If work is tracked in Corrlo tasks, also load the related task (`corrlo_get_task` + comments) so CRM stage and delivery criteria stay aligned.

### 3. Repo grounding

- Search the codebase for the company/product codenames, feature flags, tenant ids, or integration folders implied by the CRM record.
- Read the files the user is changing or that match the customer keyword.

### 4. Coding context card

Emit a compact card, then use it for the rest of the session:

1. **Account / deal** — names, ids, stage, amount/close date if present.
2. **People** — who matters for questions (contact roles/emails only if returned by tools).
3. **Constraints for this change** — derived implications (e.g. “deal in late stage → prefer backward-compatible API”; “activity notes mention SSO” → check auth paths). Mark inferences as assumptions.
4. **Repo touchpoints** — files/modules already found.
5. **Safe messaging** — what not to claim in UI copy or docs without product confirmation.

Then continue with the user’s coding/PR request under those constraints. Hand off to `corrlo-pr-from-task` or `corrlo-implement-task` when appropriate.

## Do not

- Dump full CRM payloads into the chat; summarize.
- Expose secrets if any field looks like a credential (redact and warn).
- Invent stage names — use `corrlo_crm_list_pipeline_stages` when labels matter.
- Turn the session into general CRM admin; stay tied to the engineering ask.
