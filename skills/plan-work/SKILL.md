---
name: plan-work
description: Produce an implementation-ready plan for substantial software work when scope, dependencies, risks, sequencing, or validation need to be coordinated before editing.
---

# Plan work

Plan the decisions and evidence that implementation must honor; do not predict line-by-line code.

1. Inspect the repository, current behavior, tests, and governing instructions.
2. State the outcome, non-goals, assumptions, and constraints.
3. Divide work into coherent units with dependencies and safe opportunities for parallel work.
4. For each unit, name affected surfaces, behavioral intent, risks, and the evidence that will show
   it is complete.
5. Include migration, compatibility, operational, or rollback considerations when the change
   creates them.
6. Resolve or explicitly flag decisions that would materially alter the approach.

The plan is authoritative for **what**, constraints, and acceptance evidence. The implementing
agent determines **how** from the source code it actually encounters.

Skip a separate plan for a small, well-bounded change whose implementation and verification are
already obvious.
