---
name: simplify-code
description: Simplify already-correct code without changing observable behavior when recently modified or explicitly scoped code has avoidable complexity, duplication, indirection, or unclear control flow.
---

# Simplify code

Reduce the effort required to understand the code while preserving what every caller can observe.

1. Bound the target to recently modified code or the user's explicit scope. Establish the behavioral
   baseline from tests, specifications, public contracts, callers, and current runtime evidence.
2. Identify accidental complexity: nested flow, duplicated policy, needless indirection, misleading
   names, scattered invariants, dead private code, and abstractions that cost more than they hide.
3. Choose the smallest edits that improve locality, clarity, and explicitness. Follow repository
   conventions; do not optimize for fewer lines, named patterns, or personal style.
4. Preserve public APIs, data shapes, errors, side effects, ordering, timing-sensitive behavior,
   compatibility, and supported extension points unless the user separately authorizes a behavior change.
   Never remove or weaken a safety check as a simplification — trust-boundary validation, authorization
   and security enforcement, data-loss protection, or accessibility affordances — even when it appears
   redundant; skip any change that would.
5. Simplify incrementally and inspect each diff. Remove code only when reachability and compatibility
   evidence support it; retain a seam when uncertainty makes deletion unsafe.
6. Run focused and surrounding checks after the final edit. Compare the result with the baseline and
   report the simplifications, evidence, and any equivalence that remains inferred.

Do not combine cleanup with new features, speculative rewrites, dependency upgrades, or broad
architecture changes. If correctness is not established, return to implementation or debugging first.
