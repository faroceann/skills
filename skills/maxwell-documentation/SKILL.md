---
name: maxwell-documentation
description: >-
  Rules for writing, maintaining, and pruning repository documentation when
  code is the source of truth. Use whenever creating or editing markdown docs,
  READMEs, AGENTS.md/CLAUDE.md files, ADRs, or running a documentation cleanup
  / doc-GC audit on a codebase. Prevents redundant, stale, and agent-generated
  summary docs.
---

# Maxwell Documentation Rules

Treat repository documentation as **context-window real estate**, not an archive. Stale or redundant docs are actively worse than no docs—they burn tokens and mislead both humans and coding agents when they drift from code.

## 1. The Core Filter

Before writing or keeping any documentation, ask:

> **"Can a developer or coding agent derive this by reading the code, types, or tests?"**

If **yes**, do not document it.

### Never Document
- Directory trees, file inventories, or module catalogs
- Function/class/component lists or implementation walkthroughs
- Data schemas, TypeScript/Protobuf types, API endpoint tables, or CLI flag tables (link to the canonical source file or auto-generate from code instead)
- Post-task summary artifacts (`MIGRATION_SUMMARY.md`, `CHANGES.md`, `ARCHITECTURE_OVERVIEW.md`, `NOTES.md`, `WALKTHROUGH.md`) unless explicitly requested by the user

### Always Document (High-Signal Only)
- **Architectural "why":** ADRs, tradeoffs, constraints, and rejected alternatives
- **Invariants & footguns:** Non-obvious rules that break silently (e.g., *"never call `X` inside a DB transaction because of `Y`"*)
- **External context:** Vendor quirks, third-party API limits, business rules, and deployment topology not visible in the repo
- **Verification commands:** Exact build, lint, test, and local environment bootstrap commands
- **Thin entry points:** A minimal routing pointer to canonical files (`see src/config/schema.ts`), never a copy of their contents

## 2. Structural Rules

1. **No unrequested `.md` files:** Do not create new markdown files (plans, specs, summaries, walkthroughs) during a task unless explicitly asked. Put task summaries in your response or PR description.
2. **Colocate subsystem docs:** Place module-specific notes inside the directory they govern (`src/billing/AGENTS.md` or `README.md`) rather than a central `docs/` graveyard, so docs move or get deleted with the code.
3. **Keep root instruction files thin (progressive disclosure):** Cap root `AGENTS.md` / `CLAUDE.md` at ~100–150 lines. Use it as a routing table to scoped docs and skills rather than dumping every convention at the root.
4. **Keep ephemeral plans out of `main`:** Design plans and working specs belong in issues/PRs—or, if committed during a branch, deleted in the same PR that ships the feature.
5. **Single source of truth:** Reference canonical files (`path/to/file.ts`) instead of restating their contents. If human-facing reference docs must exist (API specs, CLI help), generate them from code and verify freshness in CI.
6. **Prune on change; delete on conflict:** Whenever you modify or delete code, update or delete any docs that become obsolete in the same change. If a doc contradicts the code, verify against runtime/tests and immediately fix or delete the doc—never leave `TODO: update docs` or stale caveats.

## 3. Doc-GC (Audit & Cleanup Mode)

When asked to audit or clean up repo documentation:

1. **Inventory** all `.md` files outside generated output and `node_modules` / vendor directories.
2. **Verify claims against code:** Flag any file paths, symbols, commands, schemas, or behaviors contradicted by the current codebase.
3. **Identify redundancy:** Flag sections that merely restate directory layouts, types, schemas, or step-by-step code walkthroughs.
4. **Classify each file/section:**
   - **Delete:** Stale, redundant, or one-off agent summary/plan files.
   - **Trim & link:** Replace duplicated tables/explanations with pointers to canonical code files.
   - **Keep:** Non-derivable "why", invariants/footguns, external constraints, and verified run/test commands.
5. **Apply changes** in a single focused cleanup diff and verify that all remaining commands and file links work.
