---
name: security-audit
description: "Performs a defensive, read-only security and dependency review (trust boundaries, injection, auth, secrets metadata, lockfiles). Use for security reviews. Don't use for exploitation, external scanning, secret extraction, or code modification."
---
# Security & Dependency Audit

Assess defensive security posture and dependency hygiene without modifying code or executing untrusted files.

## Workflow
1. **Map trust boundaries:** Identify entry points, external/untrusted inputs, authn/authz boundaries, persisted data, subprocess/shell calls, and privileged operations.
2. **Trace high-risk paths:** Review injection (SQL, shell, template, XSS), path traversal, unsafe deserialization, SSRF, CSRF, crypto/TLS/randomness, session handling, and error/log leakage.
3. **Check secrets safely:** Run `python3 scripts/check_audit_scope.py /path/to/project` and scan patterns statically. Report only file path, line, and credential type — never print secret values.
4. **Review manifests & lockfiles:** Check pinning, manifest/lockfile drift, risky lifecycle/install scripts, and licenses. Cite CVEs only when verified against an authorized current advisory source; otherwise mark advisory status `not_assessed`.
5. **Grade findings:** Separate `confirmed` vulnerabilities from `probable`/`potential` concerns with preconditions, impact, confidence, remediation direction, and regression test ideas.

## Constraints
Strictly read-only. No exploits, exfiltration, external scanning, package installs, or registry requests without approval. Never claim a codebase is "100% secure" or "malware-free."
