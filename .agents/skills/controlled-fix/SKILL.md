---
name: controlled-fix
description: "Implements only explicitly approved audit finding IDs with minimal diffs, regression tests, and honest verification. Use after a user approves specific findings and scope. Don't use during read-only audits or without named finding IDs."
---
# Controlled Fix

Apply bounded, reversible patches strictly limited to explicitly approved audit findings.

## Precondition
Require explicit user approval naming exact finding IDs (e.g., `BUG-001`, `SEC-002`) and permitted file scope. If approval is absent or ambiguous (e.g., generic "clean it up"), **STOP and ask**.

## Workflow
1. Capture `git status`, current branch, and commit hash. Preserve pre-existing user changes; use an isolated branch/worktree when available.
2. Restate the approved finding IDs, files to edit, acceptance criteria, and planned verification commands.
3. Apply the smallest localized patch that fixes the root cause without changing unrelated code, formatting, interfaces, or dependencies.
4. Add a focused regression test covering each fixed finding when a safe local test runner exists.
5. Run relevant safe verification commands (prefer `.agents/rules/project-checks.md` if configured) and compare failures against the audit baseline.
6. Review `git diff` for unrelated changes, secrets, or weakened checks.
7. Report changed files, rationale, test results (passed/failed/skipped/blocked/not-run separately), residual risks, and rollback steps. Do not commit, push, deploy, or run migrations without separate approval.
