---
name: prepare-pr
description: Push a committed branch and open a pull request with evidence when the user asks to publish work for review.
---

# Prepare a pull request

Publish a committed branch as a small, reviewable pull request.

1. Confirm the worktree is clean, the branch is appropriate, and required commit checks have run.
2. Inspect the commits and diff against the intended base branch.
3. Push the current branch without rewriting shared history.
4. Create a pull request whose summary explains intent and design, whose testing section reports
   actual evidence, and whose platform or operational notes expose meaningful risks.
5. Confirm required CI jobs start. When asked to merge, wait for all required jobs and verify the
   resulting merge state.

Creating a remote repository, changing branch protection, force-pushing, or merging is a separate
external action and requires the user's request. Do not claim CI passed from a local test run.
