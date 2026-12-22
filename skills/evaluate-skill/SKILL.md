---
name: evaluate-skill
description: Evaluate a specific skill version for routing, behavior, adversarial resistance, regressions, latency, or cost when the user explicitly requests a benchmark or formal assessment.
---

# Evaluate a skill

Produce reproducible comparative evidence without changing the skill under evaluation.

1. Record the decision question, exact skill version, harness version, agent surface, model, runtime,
   and allowed budget. Resolve or report any missing identity before testing.
2. Run static local checks first: package validation, positive and negative routing cases, behavior
   assertions, adversarial cases, portability, and expected tool or resource requirements.
3. Define a control without the skill and a treatment with it. Preregister success measures, failure
   thresholds, working cases, untouched holdout cases, repetitions, and cost or latency limits.
4. Use isolated temporary workspaces with equivalent inputs and environment. Preserve raw prompts,
   outputs, logs, versions, timing, usage, and exit state as evaluation artifacts. Run the arms being
   compared in the same batch: harnesses and hosted models drift, so an older result can show that a
   failure existed but is not a baseline.
5. Run external-model or paid trials only after the user authorizes the provider, transmission,
   model, and budget. Stop at the approved bound; never expose secrets or unrelated repository data.
6. Compare control and treatment, distinguish observations from interpretation, identify variance and
   limitations, and rerun every arm when a difference is close to run-to-run variance. Publish a
   versioned report with a pass, fail, or inconclusive recommendation.

Do not edit the evaluated skill, cherry-pick favorable trials, reuse holdouts as tuning cases, or
claim causality beyond the evidence. Evaluation recommends; repository governance decides and acts.
