---
name: build-code-context
description: Build an evidence-backed architectural dossier before a high-risk review, threat model, or refactor when the relevant codebase or subsystem is not yet understood.
---

# Build code context

Produce shared understanding without turning the context pass into a verdict.

1. Define the target subsystem and the downstream decision this dossier must support. Skip a deep
   pass when the relevant behavior and boundaries are already evidenced.
2. Discover entry points, manifests, configuration, deployment definitions, schemas, domain docs,
   decision records, and representative tests. Treat names and comments as hypotheses until code or
   executable evidence confirms them.
3. Trace calls, data, state, authority, and failure behavior across component boundaries. For each
   important unit, record its responsibility, inputs, outputs, side effects, assumptions,
   guarantees, and dependencies.
4. Identify system-wide invariants and the exact locations that establish or enforce them. Record
   unenforced assumptions, conflicting evidence, and unknowns explicitly instead of reconciling
   them by guesswork.
5. Produce a compact dossier containing the system map, critical flows, trust and persistence
   boundaries, invariants, high-change or high-complexity areas, evidence paths, and open questions.
6. State coverage limits and hand the dossier to the requested review or refactoring workflow.

Do not name defects, assign severity, propose fixes, or modify code during this pass. Context
building describes what exists and what remains unknown; later specialist reviews decide what is
wrong.
