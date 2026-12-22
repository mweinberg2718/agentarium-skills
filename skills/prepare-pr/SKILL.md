---
name: prepare-pr
description: Push a committed branch and open a pull request with evidence when the user asks to publish work for review.
---

# Prepare a pull request

Publish a committed branch as a small, reviewable pull request.

1. Confirm the worktree is clean, the branch is appropriate, and required commit checks have run.
2. Inspect the commits and diff against the intended base branch.
3. Push the current branch without rewriting shared history.
4. Create the pull request as a draft. Its summary explains intent and design, its testing section
   reports actual evidence, and its platform or operational notes expose meaningful risks.
5. For a user-visible change, include before and after evidence of each affected surface, such as
   a screenshot or command output. Redact or retake anything that shows a secret or personal data;
   passing tests are not evidence of how the change looks.
6. Confirm required CI jobs start. When asked to merge, wait for all required jobs and verify the
   resulting merge state.
7. Opening the draft ends this workflow; do not start a review loop or promote it unasked. When
   the user asks to mark the draft ready, run `converge-review` first unless they waive it. That
   loop edits code and spends reviewer runs under its own limits. Promote only when it has
   converged or the user decides to promote anyway.

Creating a remote repository, changing branch protection, force-pushing, or merging is a separate
external action and requires the user's request. Do not claim CI passed from a local test run.
