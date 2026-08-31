---
name: retune-skills
description: Retune one or more skills after a model, runtime, or agent-surface change when the user explicitly requests measured benchmark-driven adaptation.
---

# Retune skills

Change skill instructions only when controlled evidence shows a reproducible regression or
improvement opportunity.

1. Require reproducible selectors for the baseline and candidate model or runtime builds, plus a
   representative benchmark with preserved holdouts. If either is missing, stop and identify the
   prerequisite instead of rewriting instructions from intuition.
2. Run identical-build repetitions to estimate nondeterministic noise. Preregister the success bar,
   regression limits, cost budget, and stopping rule before comparing builds.
3. Mine real failures by capability, trigger, environment, and error pattern. Form a narrow causal
   hypothesis and select the smallest instruction or resource change that can test it.
4. Change one variable per pass. Evaluate the candidate against the original baseline and noise
   floor on working and untouched holdout cases under equivalent conditions.
5. Accept a candidate only when measured improvement exceeds noise and no protected capability,
   security property, portability target, latency, or cost threshold regresses. Revert failed
   experiments cleanly.
6. For a successful proposal, update version, provenance, and relevant eval cases, attach the full
   comparison report, and send the change through ordinary human review.

Do not mass-rewrite the corpus, train on the holdout set, auto-merge a winning trial, or broaden the
task from model adaptation into unrelated editorial cleanup.
