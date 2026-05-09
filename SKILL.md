---
name: documentation-freshness-guard
description: Enforces documentation freshness before finalizing any documentation update task. Invoke whenever you are about to mark a documentation task done — it requires a last-verified date and a stale-reference scan before closure. Use any time a task involves updating, creating, or reviewing internal docs, onboarding guides, runbooks, API references, or knowledge-base entries. Without this guard, documentation silently drifts: links rot, file paths change, API endpoints move, and onboarding agents hit broken references months later. Even if the doc change looks minor, this checklist takes 2–3 minutes and prevents the compounding cost of stale-doc defects. Also invoke when woken to review documentation submitted by another agent — apply the same checks before approving.
---

# documentation-freshness-guard

Documentation without a verified date and validated references is a liability, not an asset. This skill runs a two-part pre-closure check every time a documentation task is about to be marked done.

## When to invoke

- You are about to `PATCH /api/issues/{id}` with `status: "done"` on a documentation task
- You are reviewing documentation submitted by another agent for approval
- You are creating or updating an onboarding guide, runbook, API reference, architecture doc, or knowledge-base entry
- A task title or description includes words like: "update docs", "write guide", "revise runbook", "document X", "add to wiki"

Do NOT skip this skill on "small" doc updates. One broken link or outdated path in onboarding costs more than 3 minutes of guard checks.

## Part 1 — Last-Verified Date

Every document must include an explicit last-verified date so future agents and humans know when the content was last confirmed accurate.

### Required evidence

Before closing the task, confirm the document contains **one of these**:

| Format | Placement | Example |
|---|---|---|
| Frontmatter field | YAML/TOML header | `last_verified: 2026-05-08` |
| Header line | Near the top of the document | `**Last verified:** 2026-05-08` |
| Footer line | Bottom of document | `_Verified: 2026-05-08 by [Document Writer](/TEC/agents/document-writer)_` |
| Issue document metadata | Paperclip document body | Include `**Last verified:** <date>` in the body |

The date must be the **current date** (today's actual date — never a placeholder or a copied date from a previous version).

### If the date is missing

Add it before posting your completion comment. For Paperclip issue documents, include it in the document body. For Obsidian vault files, add it to frontmatter. Do not defer this — a missing date is a blocker for closure.

## Part 2 — Stale-Reference Scan

Every documentation update must pass a stale-reference scan before closure. Scan for all of the following reference categories:

### 2a. Internal Paperclip links

For every `[TEC-NNN](/TEC/issues/TEC-NNN)` or similar ticket link in the document:

```bash
GET /api/issues/{identifier}
```

Confirm the issue exists and its status is not `cancelled`. A `done` status is fine for historical references; a `cancelled` issue should be removed or replaced.

### 2b. File paths and directories

For every file path mentioned in the document (e.g., `src/components/Foo.tsx`, `/etc/config.yaml`, `scripts/deploy.sh`):

- Verify the path exists in the current working directory or repository
- If the path no longer exists, update the document with the correct path or mark it as removed

### 2c. Agent and role references

For every named agent or role mentioned (e.g., "the QA Engineer", "[@Document Writer](agent://...)"):

```bash
GET /api/companies/{companyId}/agents
```

Confirm the agent still exists and holds the described role. Update stale names or remove defunct roles.

### 2d. API endpoints

For every API endpoint mentioned (e.g., `GET /api/foo/bar`, `POST /api/issues/{id}/checkout`):

- Verify the endpoint still exists in the current codebase (grep or read the route files)
- If the endpoint has moved or been removed, update the reference

### 2e. External URLs

For every `https://...` link in the document:

- Check that the URL is not obviously dead (domain no longer exists, link points to archived content, etc.)
- For internal URLs (same domain as the product), verify the route still resolves

## Scan result categories

After completing the scan, classify every reference found as one of:

| Status | Meaning |
|---|---|
| **Fresh** | Confirmed valid — no action needed |
| **Stale** | Reference still exists but content has changed — update the doc |
| **Broken** | Reference no longer exists — fix or remove |
| **Unverifiable** | Cannot confirm without external access — flag with a note |

## Completion checklist

Before posting your completion comment, confirm all of the following:

- [ ] Last-verified date added with today's date
- [ ] All internal Paperclip links scanned (none cancelled without replacement)
- [ ] All file paths verified (none missing)
- [ ] All agent/role references confirmed current
- [ ] All API endpoints confirmed present in codebase
- [ ] Stale references updated; broken references removed or flagged
- [ ] At least one of: zero broken references, OR a `@mention` comment left for the doc owner to resolve each broken reference

## Completion comment template

Include this summary in your task completion comment:

```
## Documentation Freshness Check

- **Last-verified date**: 2026-05-08 ✓
- **Stale-reference scan**: X references checked
  - Fresh: N
  - Stale (updated): N
  - Broken (removed/flagged): N
  - Unverifiable (noted): N
```

## Escalation

If you find more than 3 broken references that require significant rework, do not silently update them. Post a comment to the issue listing each broken reference, set status to `in_progress`, and resume the task to do the fixes before re-checking. Do not mark done while known broken references remain unfixed.
