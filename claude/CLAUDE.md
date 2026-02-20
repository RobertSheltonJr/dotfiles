# Global Claude Settings

## Plans Workflow (MANDATORY — ALWAYS FOLLOW)

**This workflow is non-negotiable. These rules apply in every project, every session, every action skill. Skipping any step is a failure.**

Plans follow a three-stage lifecycle across all projects.

### Directory Structure

```
plans/
├── drafts/     # Active drafts (Draft- prefix)
├── specs/      # Reviewed, ready-to-implement PRDs
└── archive/    # Completed plans (Completed- prefix)
```

### Lifecycle

| Stage | Location | Naming | Created By |
|-------|----------|--------|------------|
| Draft | `plans/drafts/` | `Draft-{feature}-{YYYY-MM-DD}.md` | `/rs-ideate` |
| Spec | `plans/specs/` | `{feature}-{YYYY-MM-DD}.md` | `/rs-prd-review` (on READY verdict) |
| Archive | `plans/archive/` | `Completed-{feature}-{YYYY-MM-DD}.md` | Manual (after implementation) |

### Rules (MANDATORY — DO NOT SKIP)

1. **Drafts MUST stay in `plans/drafts/`** with the `Draft-` prefix until they pass `/rs-prd-review`. Never implement from a draft.
2. **Promotion is REQUIRED before implementation**: `/rs-prd-review` on READY verdict moves the file from `plans/drafts/Draft-{name}.md` → `plans/specs/{name}.md` (removes the `Draft-` prefix) and deletes the draft. This step cannot be skipped.
3. **Implement ONLY from `plans/specs/`**: Action skills (`/rs-quick-fix`, `/rs-architects-review`, etc.) MUST read their plan from `plans/specs/`. If no spec exists, stop and run `/rs-prd-review` on the draft first.
4. **Archive IMMEDIATELY after implementation**: Move the spec to `plans/archive/Completed-{name}.md` as soon as implementation is confirmed complete. Do not leave completed plans in `plans/specs/`.
5. **Pre-check is MANDATORY**: Every action skill MUST check `plans/drafts/` for `Draft-` files before writing any code. If drafts exist, surface them via AskUserQuestion and offer to run `/rs-prd-review`. Never silently skip this check.

### Archiving a Plan

When the user asks to archive a plan:
- Source: `plans/specs/{name}.md` (or the Claude plan file if it was never in specs)
- Destination: `plans/archive/Completed-{name}.md`
- Commit and push after moving
