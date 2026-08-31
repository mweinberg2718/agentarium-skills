---
name: verify-before-completion
description: Require fresh, proportionate evidence before claiming software work is fixed, complete, passing, deployed, or otherwise successful.
---

# Verify before completion

Before making a success claim:

1. Translate the claim into an observable check. A test command, reproduced scenario, generated
   artifact, diff inspection, health signal, or target-system state must actually support it.
2. Run the check after the final relevant change, in the environment that matters.
3. Inspect the result, including exit status, failures, skips, warnings, and the scope exercised.
4. Check important acceptance criteria that the primary test does not cover.
5. Report the evidence and its limits. Distinguish verified facts from inference and remaining risk.

Use the smallest evidence set that justifies the claim. Do not rerun unrelated expensive checks for
a trivial edit, but do not substitute an old run, partial log, or plausible-looking diff for fresh
verification.

If verification cannot run, say that the work is unverified and explain the blocker. Do not use
language such as "done," "fixed," or "passes" without the evidence those words imply.
