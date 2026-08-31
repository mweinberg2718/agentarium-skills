---
name: debug-systematically
description: Diagnose reproducible bugs, failing tests, crashes, performance regressions, or inconsistent behavior by establishing evidence and root cause before implementing a fix.
---

# Debug systematically

Do not begin with a speculative fix.

1. Reproduce the symptom and record the exact environment, inputs, and observed failure.
2. Reduce the case when doing so preserves the failure. Separate correlated observations from the
   failing behavior itself.
3. Trace the relevant data and control path across component boundaries.
4. Form a falsifiable hypothesis and choose the cheapest observation that can distinguish it from
   alternatives.
5. Instrument or inspect; update the hypothesis from evidence. Change one meaningful variable at a
   time.
6. State the root cause as a causal mechanism, not merely the line where the error surfaced.
7. Add regression evidence, implement the narrow fix, and verify both the original symptom and the
   surrounding system.

If reproduction is impossible, report what was observed, what remains unknown, and the next
diagnostic evidence needed. Do not disguise uncertainty with a confident patch.
