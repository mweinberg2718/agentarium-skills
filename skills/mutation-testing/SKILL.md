---
name: mutation-testing
description: Configure, run, or interpret mutation-testing campaigns when the user explicitly asks to measure whether tests detect deliberately introduced faults.
---

# Mutation testing

## Workflow

1. Resolve the requested task: campaign design, execution, or interpretation of an existing report.
   Record target revision including intended uncommitted changes, files, tests, and exclusions.
   General test-quality or coverage review does not authorize mutation testing. Interpreting a report
   does not authorize rerunning it or modifying tests.
2. Inspect the project's runner, mutation tool/version, configuration, and test/build hooks. Use a
   compatible locked tool; new dependencies, external services, privileged execution, or a different
   platform require separate authority. Native Windows is the baseline; do not silently require WSL.
   If the runner is unavailable, explain what can be designed or reviewed without measured results.
3. Before generating or executing mutants, establish a passing unmutated baseline using the selected
   command and environment. Investigate flaky or already-red tests first; they cannot substantiate
   mutation kills. Use a tool-managed sandbox or isolated snapshot that preserves the exact intended
   state, including user edits. A worktree at HEAD alone may omit those edits. Verify the isolation
   boundary; do not mutate the user's source tree in place or use destructive Git cleanup.
4. State the approved file/operator/test scope, worker count, per-mutant timeout, total wall-time
   budget, and stop conditions. Derive timeouts from baseline behavior and tool semantics, not a
   desired score. Start with a representative subset and inspect its raw results before expanding
   within the same budget. Do not launch an unbounded repository-wide campaign by default. Record
   commands, effective configuration, versions, snapshot identity, exclusions, and report paths.
5. Preserve the tool's raw statuses and metric definitions. Separate test-failure kills, survivors,
   uncovered mutants, timeouts, invalid compile/runtime failures, ignored, and unfinished work.
   Report numerator, denominator, total, and exclusions alongside percentages; if no valid mutants
   ran, the score is undefined, not 100%. Some tools count timeouts as detected; retain that reported
   metric while distinguishing it from assertion-based detection. Do not count runner crashes as
   useful kills or silently relabel statuses across tools.
6. Examine meaningful survivors for missing assertions, insufficient inputs, unreachable behavior,
   or actual semantic equivalence. Support equivalence with reasoning or evidence; survival alone
   proves neither equivalence nor a test defect. Prioritize plausible escaped behavior rather than
   maximizing the score. If test edits are authorized, add focused regressions, show they catch the
   relevant mutation, and rerun them against unmutated code within budget. Do not alter production
   semantics or suppress mutants simply to improve a metric.
7. Stop owned workers at completion or budget exhaustion. Retain evidence; remove only identified
   task-owned scratch artifacts when permitted. Verify original files and user edits are unchanged,
   or account for explicitly authorized test edits, and rerun the relevant unmutated tests. Report
   incomplete cleanup or checks. Summarize actual results, survivor dispositions, residual gaps, and
   comparisons only between compatible scopes and tool settings. Mutation scores are not correctness
   proofs, security certifications, or interchangeable with line coverage.
