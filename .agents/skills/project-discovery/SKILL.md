---
name: project-discovery
description: "Builds a read-only inventory and architecture profile of an unfamiliar repository before auditing it. Use when onboarding onto or mapping a project. Don't use for editing code or executing unreviewed install/build scripts."
---
# Project Discovery

Map the target repository safely before running deeper audits or proposing changes.

## Workflow
1. Confirm target root, scope, and exclusions. Do not modify any files in the target repo.
2. Run the read-only preflight helpers (if Python 3 is available and target path is confirmed):
   ```bash
   python3 scripts/check_audit_scope.py /path/to/project
   python3 scripts/project_inventory.py /path/to/project --output reports/project-inventory.json
   ```
3. Inspect manifests, lockfiles, CI configs, entry points, existing `AGENTS.md`/`GEMINI.md`/`.agents/` instructions, tests, and docs statically.
4. Identify languages, frameworks, runtime constraints, data stores, external integrations, safe local check commands, and commands needing approval.
5. Check whether `.agents/rules/project-checks.md` needs populating with the discovered test/lint/build commands and invariants.

## Output
Fill out `reports/templates/project-profile.md`. Clearly separate observed facts from unknowns and state any checks not run.
