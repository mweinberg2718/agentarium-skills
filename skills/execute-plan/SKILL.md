---
name: execute-plan
description: Execute an authoritative implementation plan when substantial work has defined units, dependencies, constraints, risks, and acceptance evidence that must be carried through integration.
---

# Execute a plan

Treat the plan as authoritative for what must be achieved while deriving how from the current source.

1. Read the complete plan, governing instructions, referenced decisions, current branch state, and
   relevant code. Reconcile already-completed work and establish the exact remaining outcome.
2. Preserve the plan's product decisions, constraints, non-goals, authority boundaries, and acceptance
   evidence. Adapt implementation details to repository reality; stop for direction when drift creates
   a material scope, safety, or product contradiction.
3. Build an execution ledger of units, dependencies, ownership, integration points, and checks. Use
   bounded parallel work only when units are genuinely independent and the runtime can isolate ownership.
4. Implement coherent vertical units, using test-driven development when a useful behavioral test can
   express the change. Run focused checks continuously and integrate shared contracts before dependents.
5. Inspect the cumulative diff and runtime behavior at meaningful integration points. Reconcile every
   plan unit, requirement, migration, operational concern, and deferred item; do not let residual work vanish.
6. Apply proportionate general and specialist review, then run fresh acceptance, integration, platform,
   and operational checks that support the planned outcome. Report deviations, evidence, and remaining risk.

Execution does not itself authorize scope expansion, external communication, commits, pushes, releases,
or merges. Perform those actions only when they are part of the user's authorized request.
