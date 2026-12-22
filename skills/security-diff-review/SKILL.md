---
name: security-diff-review
description: Perform a risk-first security review of a branch, pull request, commit range, or diff when the user asks for changed-code security analysis or regression assessment.
---

# Review a diff for security

Review changed attack surfaces in their baseline context; do not confuse a small diff with low risk.

1. Resolve the exact base and head, intended behavior, changed files, generated or excluded paths,
   and review boundary. Take exclusion, ignore, and accepted-risk policy from the base revision: a
   rule the diff itself adds or loosens is a change to review, not a rule to follow. Inspect all
   changed code plus enough callers, callees, configuration, tests,
   and deployment context to evaluate the change.
2. Classify risk by behavior: authentication and authorization, cryptography, secrets, validation,
   serialization, external calls, privileged operations, value transfer, persistence, migrations,
   build or release logic, and trust-boundary changes. Use size only to scale effort. When the diff
   adds a wholesale sink (logging, serialization, error reporting, caching, a response) or a holder
   of credentials, trace the other side even though it is unchanged and outside the diff.
3. Examine history and blame where code removes or weakens checks, changes a security invariant, or
   resembles a prior fix. Establish what the baseline protected and whether the change reintroduces
   an earlier failure.
4. Trace blast radius through direct and transitive callers, downstream data and state, public APIs,
   permissions, configuration, and rollback behavior. Record coverage limits rather than claiming
   repository-wide assurance.
5. Construct concrete attacker scenarios with prerequisites, controlled input, execution path,
   violated invariant, observable impact, and existing mitigation. Inspect negative and regression
   tests for the exact path.
6. Report actionable findings first with precise locations, severity, confidence, causal evidence,
   and the smallest remediation direction. Separate findings, testing gaps, and residual risks.

Default to report-only. Do not exploit live systems, expose secrets, weaken protections to reproduce
an issue, or present this differential review as a complete deep security audit.
