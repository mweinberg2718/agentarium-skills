---
name: review-plan
description: Pressure-test a requirements or implementation plan before expensive execution when product, scope, architecture, security, sequencing, operational, or validation risks need independent review.
---

# Review a plan

Find decisions and gaps that would make the planned outcome wrong, unsafe, or unverifiable.

1. Establish the plan's intended outcome, non-goals, assumptions, constraints, audience, and current
   decision state. Identify the repository and source evidence needed to test material claims.
2. Review the product contract: user value, terminology, actors, states, invariants, edge cases,
   compatibility, and explicit exclusions. Flag ambiguity that could produce materially different work.
3. Review technical and operational fitness: architecture and ownership, data lifecycle, security and
   privacy, external dependencies, migration and rollback, deployment, observability, and support.
4. Review execution quality: unit boundaries, dependency ordering, concurrency safety, irreversible
   steps, authority gates, affected surfaces, and whether acceptance evidence can actually prove the outcome.
5. Validate findings against the plan, repository, decisions, and authoritative sources. Deduplicate
   overlapping concerns and prioritize by impact, likelihood, reversibility, and cost of discovering the issue later.
6. Report blockers, decisions, questions, and advisory improvements separately, with evidence and the
   smallest plan-level correction. State coverage limits and whether the plan is ready for execution.
7. When plan review runs iteratively, stop after round one once no hard blockers remain (advisory
   improvements do not trigger a second pass), and hard-cap iterative plan review at two rounds
   before handing off to the user.

This is a report-only review unless revision is explicitly requested. Do not implement the plan,
silently change settled product choices, or mistake a code review for a plan review.
