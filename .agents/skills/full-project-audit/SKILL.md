---
name: full-project-audit
description: "Runs a coordinated, read-only multi-specialist audit to find confirmed bugs, security risks, data-integrity defects, and prioritized improvements. Use when auditing a whole repository. Don't use for implementing fixes or routine feature development."
---
# Full Project Audit

Coordinate a thorough read-only audit with evidence-backed, deduplicated findings.

## Workflow
1. **Discover & baseline:** Run `project-discovery` first if a project profile does not exist. Inspect safe test/lint/typecheck commands before proposing or executing them; record baseline failures without fixing them.
2. **Delegate bounded reviews:** Use `invoke_subagent` (when available) with non-overlapping scopes:
   - `code-and-data-auditor`: logic bugs, edge cases, data precision/integrity, architecture, performance.
   - `security-auditor`: trust boundaries, injection, auth, secrets metadata, manifest/lockfile hygiene.
   - `qa-verifier`: test gaps, docs drift, CI checks, and release blockers.
3. **Validate & deduplicate:** Require exact `path:line`, symbol, and trace/output for every finding. Downgrade hypotheses lacking runtime confirmation to `probable` or `potential`. Identify chained risks across modules.
4. **Score & validate register:** Assign IDs (`BUG-001`, `SEC-002`, `DATA-003`, `PERF-004`, `ARCH-005`, `QA-006`, `DEP-007`, `DOC-008`), severity (impact), and confidence (evidence strength). If writing `reports/findings.json`, run:
   ```bash
   python3 scripts/validate_findings.py reports/findings.json
   ```
5. **Present & pause:** Deliver the report using `reports/templates/audit-report.md` plus a bounded remediation plan. Do not edit target files until the user explicitly approves named finding IDs.

## Constraints
Strictly read-only. Never fabricate output, line numbers, CVEs, or benchmarks.
