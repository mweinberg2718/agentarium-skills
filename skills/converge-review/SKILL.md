---
name: converge-review
description: Run a bounded loop in which a separate reviewer finds defects and the author fixes them, when a draft pull request is about to be marked ready for review or the user asks for a review loop that also repairs what it finds.
---

# Converge review

Cycle an independent reviewer and the authoring agent until a round produces nothing worth
changing. The reviewer finds; the author decides and must give reasons.

1. Fix the scope: base and head, intended behavior, and the project's checks. Start from a clean
   tree with fast static gates and targeted tests covering touched modules and their callers
   passing. Run the full suite early when shared test infrastructure, fixtures, or dependencies
   changed, when the repo explicitly requires it, or when there is no fast tier. Plan at most
   three rounds unless the user sets another limit, and state the rounds and reviewers you intend
   to use before the first one. This loop edits code; for findings only, use `review-code`.
2. Choose reviewers from the user's or project's instructions. Use a context separate from the
   author's, and a different model family when one is authorized. A second provider needs existing
   permission to receive the code. Keep a stronger cross-family reviewer tier for round one of
   substantive code changes; round two and later confirmation passes, small non-critical diffs,
   and docs-only changes may step down to a faster or lighter cross-family reviewer tier because
   later rounds check only targeted fixes and settled-finding regressions. If no separate reviewer
   is available, stop and say so. Run a self-review only if the user then asks for one, and label
   it; it is not an independent round.
3. Each round, give the reviewer the intent, the diff, and the ledger of earlier findings with
   their dispositions. Round one covers the whole change; later rounds cover what changed since,
   plus affected callers. Ask for concrete defects with a location, a failing scenario, and impact,
   following `review-code`. A settled finding may return only with new evidence.
4. As author, treat each new finding as a hypothesis to verify independently against the code,
   tests, and pull-request scope; do not accept speculative, stylistic, or scope-expanding
   suggestions merely because another model raised them. Default to accepting and fixing Critical,
   High, and Medium defects (behavioral, invariant, data-integrity, security, or contract issues).
   Default to declining or deferring Nit and non-material Low findings (`nit`, `follow-up`, or
   `not a defect`) with stated reasons rather than fixing every minor suggestion and triggering
   another confirmation round. Record one disposition for each finding:
   - accept: fix it in this change;
   - not a defect: cite the code path or test that shows why;
   - nit: no behavioral or maintenance consequence;
   - follow-up: valid, but the fix would restructure beyond this change; record it for later;
   - documented limitation: valid and left as is; state it in the pull request or docs.
   A decline without a stated reason is not a disposition.
5. Apply accepted fixes narrowly, add a regression test where behavior was wrong, and rerun
   proportionate checks: fast static gates plus targeted tests covering touched modules and
   callers on intermediate rounds, or the full suite if the fix touches shared test
   infrastructure, fixtures, or dependencies, if the repo explicitly requires it, or if there is
   no fast tier. Repair a fix that breaks checks once; otherwise revert it and report the finding
   as unresolved. Commit each round's fixes through the project's commit workflow. On a pull
   request you opened or were asked to update, push them, so the remote branch holds what the
   report describes; otherwise say that the fixes are local only.
6. Stop reviewing when a round raises no new finding, or when none of its findings is accepted,
   or after the last planned round. Before handing off for sign-off (whether stopped cleanly or
   at the round limit), run the project's full verification suite once on the final head SHA
   unless the user explicitly waived it or the repository's own instructions exempt docs-only
   changes from running a full code test suite (in either case, keep the independent review loop
   and record that the full suite did not run and why).
   If that run exposes a code failure, allow at most one narrow repair: if round budget remains,
   commit the repair (pushing only as step 5 allows), run a fresh independent confirmation pass
   (counting against the round limit), and if no new accepted finding arises rerun the full suite
   once; if no round budget remains for that confirmation pass, the confirmation pass raises a
   new accepted finding, or the suite fails again, stop and report paused. The loop has converged
   only if a round (including the last planned round) ended with zero new accepted findings, no
   accepted finding remains unresolved, all fixes are in the reviewed branch, AND either the full
   verification suite passed on that final head SHA or a repository-defined docs-only exemption
   applies with any required docs checks passing and the exemption recorded. A failed, unrunnable,
   or user-waived full suite, a reverted fix, a missing reviewer, or reaching the round limit with
   an accepted finding or an unverified repair means paused (or waived, when explicitly approved by
   the user), not converged. When paused, ask the user whether to continue.

Report the rounds run, the reviewers actually used, every finding with its disposition and reason,
the fixes and their evidence, follow-ups, limitations, and whether the loop converged (including
any repository-defined docs-only full-suite exemption), paused, or had its full-suite gate
explicitly waived by the user.
Convergence says no accepted findings remained under this process, not that the change is free
of defects. This skill does not approve, merge, or post to the pull request without authorization;
mark a draft ready only after convergence or on the user's decision.
