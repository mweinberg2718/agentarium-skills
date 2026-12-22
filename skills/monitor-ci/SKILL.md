---
name: monitor-ci
description: Monitor and triage GitHub Actions checks when the user asks about CI status, a red workflow, or a platform-specific failure.
---

# Monitor CI

Use repository and pull-request metadata to identify the exact workflow, run, job, and failing
matrix leg. Prefer compact status queries, then inspect failed logs only when needed.

- Failures on all platforms usually indicate a shared defect.
- Ubuntu-only failures often expose case, separator, permission, shell, or executable-bit issues.
- Windows-only failures often expose reserved names, path length, file locks, CRLF, or missing
  native prerequisites.

Before reporting status, confirm that the checks belong to the pull request's current head commit
and have reached a terminal state. Results attached to an earlier commit are stale, and queued or
running checks are pending; report either separately and never as passing.

Reproduce through the project's checked-in command surface rather than patching only workflow YAML.
Add a regression check when a platform defect can recur. Rerun failed jobs only after a relevant
change or when evidence supports infrastructure flakiness.

Do not weaken branch protection, delete runs, or skip a platform to make CI green.
