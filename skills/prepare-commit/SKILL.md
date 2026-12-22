---
name: prepare-commit
description: Stage, verify, and commit a focused software change when the user asks to prepare or create a commit.
---

# Prepare a commit

Create a reviewable commit without absorbing unrelated work.

1. Confirm the current branch is not the protected default branch unless the user explicitly chose it.
2. Read the repository's own contributor instructions and run its supported quality checks. For
   intermediate branch or review-round commits, fast static gates plus targeted tests covering
   touched modules and their callers are the default unless the repository explicitly requires the
   full suite on every commit, has no fast tier, or the change touches shared test infrastructure,
   fixtures, or dependencies (in which case run the full suite). Run the full suite once on the
   final head SHA before PR sign-off.
3. Inspect status, the complete diff, and `git diff --check` before staging.
4. Scan changed content for credentials, local absolute paths, generated environments, and large artifacts.
5. Stage explicit paths. Preserve unrelated user changes and avoid blanket staging in a dirty tree.
6. Review the staged diff and create an imperative subject no longer than 72 characters.
7. Verify the resulting commit and report any checks that could not run.

Do not force-push, discard changes, bypass a failing gate, or include secrets merely to finish the commit.
