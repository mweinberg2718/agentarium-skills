---
name: review-code
description: Review a software change for correctness, regressions, security, maintainability, and missing evidence when the user asks for code review or a change needs an independent quality gate.
---

# Review code

Default to report-only review unless the user also asks for fixes.

1. Establish the intended behavior from the request, specification, issue, or surrounding code.
2. Inspect the complete relevant diff and enough context to understand affected invariants and
   call paths.
3. Select review perspectives proportional to the change: correctness and regression risk always;
   security, data, concurrency, performance, compatibility, or operations when relevant.
4. Look for concrete defects and missing evidence. Trace inputs, state changes, errors, boundaries,
   and downstream effects rather than judging style in isolation.
5. Validate each finding against the current code. Merge duplicates and discard speculation that
   cannot be supported.
6. Report actionable findings first, ordered by severity. Include a precise location, causal
   scenario, impact, and the smallest useful remediation direction.
7. If no actionable findings remain, say so and note any important test or context limitations.

Do not inflate a review with cosmetic preferences, restate the diff, or silently modify code during
a report-only request.
