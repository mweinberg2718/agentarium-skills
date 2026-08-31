---
name: prototype-to-learn
description: Build a disposable, isolated experiment when a focused design or integration question can be answered more cheaply by evidence than by continued reasoning.
---

# Prototype to learn

Make the smallest experiment that can change the decision.

1. State one falsifiable question, why its answer matters, representative conditions, success or
   failure signals, and a stopping rule. Use ordinary implementation when the requirement is already
   settled or the proposed experiment cannot discriminate between choices.
2. Choose an isolation boundary appropriate to the environment: a temporary directory, scratch
   project, disposable worktree, or explicitly throwaway branch. Keep prototype changes out of the
   production diff and label the artifact as non-production.
3. Build only what is needed to expose the uncertain behavior. Prefer fake or disposable data,
   least-privileged credentials, reversible operations, and sandbox services; avoid persistence,
   polish, broad abstractions, and production hardening.
4. Exercise the cases that distinguish the alternatives. Record inputs, environment, versions,
   observations, failures, and any gap between the experiment and the real system.
5. Stop when the question is answered, the evidence is inconclusive, or the bound is exhausted.
   Do not keep expanding the prototype into an undocumented product implementation.
6. Capture the answer and design implication durably. Keep, archive, or remove the prototype only
   according to repository policy or explicit user direction; never merge it into production by default.

Any production change informed by the experiment requires its own implementation, tests, review,
and verification. A prototype provides learning, not a shortcut around delivery controls.
