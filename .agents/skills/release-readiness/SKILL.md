---
name: release-readiness
description: "Evaluates whether a project is ready to release without tagging, publishing, or deploying. Use for go/no-go checks and pre-release reviews. Don't use to publish packages, push tags, or run production migrations."
---
# Release Readiness

Deliver an evidence-backed go/no-go assessment without performing release actions.

## Workflow
1. Review unresolved audit findings (`reports/findings.json` if present) and separate true release blockers from accepted or deferred risks.
2. Verify test, lint, typecheck, and build status from observed command output (compare against baseline; explicitly list checks not run).
3. Check dependency/lockfile consistency, backward compatibility, config/env defaults, migration/rollback notes, observability, and documentation accuracy (`README.md`, changelog, install steps).
4. Verify no stray secrets, debug flags, or uncommitted temp artifacts remain in the release scope.
5. State a clear `GO`, `GO WITH RISKS`, or `NO-GO` recommendation with concrete blockers, owners/next steps, and unassessed areas.

## Constraints
Read-only. Do not tag, commit, push, publish, deploy, or run migrations.
