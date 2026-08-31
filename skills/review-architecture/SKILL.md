---
name: review-architecture
description: Perform a report-only architecture review when asked to assess coupling, module boundaries, ownership, duplication, structural complexity, or refactoring opportunities across a system.
---

# Review architecture

Judge whether the structure the system actually executes supports its current responsibilities and
change patterns.

1. Establish current product needs, operational constraints, domain language, applicable decision
   records, and the evidence-backed system map. Build missing context before issuing structural
   findings.
2. Trace dependency direction, call and data flows, state and transaction ownership, configuration
   ownership, deployment boundaries, failure propagation, and test seams across the relevant
   subsystem.
3. Look for harmful coupling, cycles, duplicated policy, scattered invariants, cross-layer leakage,
   shallow pass-through modules, abstractions with only hypothetical variation, and changes that
   routinely require coordinated edits across unrelated owners.
4. Distinguish demonstrated structural friction from taste. Use change history, repeated defects,
   hard-to-test behavior, interface complexity, ownership confusion, or operational incidents as
   evidence; do not reward named patterns by default.
5. Apply deletion and change tests: ask where complexity would move if a module vanished, what
   callers must know, and whether a proposed seam localizes a real source of variation.
6. Report prioritized findings with affected responsibilities, evidence, present impact, the
   smallest viable deepening or consolidation direction, rejected alternatives, compatibility and
   migration risks, and open questions.

Remain report-only unless implementation is requested. Do not redesign for speculative scale,
ignore existing decisions without evidence, or confuse a current-state context dossier with an
architecture judgment.
