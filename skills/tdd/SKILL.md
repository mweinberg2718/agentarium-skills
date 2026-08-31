---
name: tdd
description: Use test-driven development for behavioral code changes when a focused failing test can express the requirement and provide useful design feedback.
---

# Test-driven development

Use a short red-green-refactor loop in vertical behavioral slices.

1. Identify the smallest externally meaningful behavior to change.
2. Add or adapt a focused test that fails for the intended reason. Confirm the failure before
   implementation.
3. Make the smallest coherent implementation that satisfies the behavior.
4. Run the focused test, then the relevant surrounding suite.
5. Refactor only while tests remain green, preserving the behavior under test.
6. Repeat for the next slice.

Prefer observable behavior over tests coupled to private implementation details. Use test doubles
at real boundaries, not to simulate the entire system.

TDD is not mandatory when a useful automated test cannot reasonably exist, when the change is
purely mechanical, or when a diagnostic experiment must first discover the expected behavior.
State the exception and choose proportionate verification instead of creating a meaningless test.
