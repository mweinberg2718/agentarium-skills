---
name: triage-work
description: Triage issue or work queues when incoming reports must be deduplicated, verified, classified, prioritized, and converted into durable ready-work briefs under explicit tracker authority.
---

# Triage work

Make the queue trustworthy without allowing the classifier to become the decision maker.

1. Resolve the tracker, project, queue scope, repository instructions, configured types and states,
   label mappings, ownership rules, and mutation authority. Begin read-only when any of these are unknown.
2. Inventory candidate items with stable identifiers and source links. Detect duplicates, related work,
   prior decisions, existing implementations, blocked dependencies, and conflicting state or labels.
3. Evaluate each item's problem, affected users, evidence, reproducibility, urgency, impact, scope, and
   fitness for agent or human work. Do not infer priority or validity from age, tone, or author identity.
4. Verify claims proportionately: reproduce bugs when safe, inspect relevant code and history, validate
   feature requests against current objectives, and record when evidence is insufficient or contradictory.
5. For ready items, create a durable brief with problem, evidence, acceptance criteria, non-goals,
   dependencies, risks, affected surfaces, and validation. Keep uncertain items in an information state.
6. Preview proposed type, state, priority, label, assignment, comment, merge, or closure changes with
   reasoning. Apply only mutations already authorized by the user or established workflow, then verify them.

Report a complete ledger of proposed and applied actions. Never invent tracker conventions, create
labels, contact reporters, assign people, close work, or reject requests without the required authority.
