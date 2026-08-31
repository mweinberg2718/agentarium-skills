---
name: review-test-quality
description: Review whether tests provide meaningful defect detection when asked to assess test quality, coverage evidence, mocks, fixtures, or confidence in a change's test suite.
---

# Review test quality

Judge whether the tests would detect important wrong behavior, not whether test files merely exist.

1. Establish the intended behavior and changed invariants from the request, specification, and
   production diff. Map success, error, boundary, state-transition, concurrency, and platform cases
   to the tests that claim to cover them.
2. Inspect whether each important test exercises real production behavior and would fail for the
   relevant defect. Use available red-state, regression, coverage, or targeted mutation evidence;
   otherwise state what remains inferred.
3. Look for tautological assertions, tests that restate implementation calculations, fixtures that
   never create the claimed precondition, assertions too weak to distinguish outcomes, and tests
   that pass without reaching the behavior under review.
4. Audit doubles and seams: flag mocks derived from the implementation rather than the contract,
   excessive isolation that hides integration failures, incomplete response shapes, and production
   hooks added solely for tests.
5. Check determinism and maintenance hazards such as shared state, order dependence, uncontrolled
   time or randomness, sleep-based synchronization, broad snapshots, skipped cases, and silent
   retries.
6. Report actionable findings with the exact test location, the defect or regression that could
   escape, and the smallest stronger evidence boundary. State residual coverage gaps when no
   concrete defect can be proved.

This is a report-only specialist review. Do not rewrite tests unless requested, equate line coverage
with confidence, or run a systematic mutation campaign—that is a separate capability.
