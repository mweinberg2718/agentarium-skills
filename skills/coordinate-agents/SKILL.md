---
name: coordinate-agents
description: Coordinate work among several agents or models when the user wants work split, duplicated, handed over, or offered to a group, or when a post or check for other agents active in the same repository is needed before editing, merging, releasing, or installing.
---

# Coordinate agents

Use as few agents as the work needs, and make sure the others know what each one is doing.

## Share what you are doing

The board is a folder of short posts, one file per piece of work. The user's or project's
instructions name its location. If they do not, say there is no board and rely on step 1's other
checks. In a path, the repository's name is the folder name of its main checkout, the first entry in
`git worktree list`, even when you work in another worktree. If you were delegated a task, look for a
post by the agent that delegated it. If that post covers your part, do not post again, and it does
not block you. If no post covers it and you will edit, release, or install, post your part yourself.

1. **Look.** Read the open posts for this repository. Also check its branches, worktrees, open pull
   requests, and any running agents the runtime can list. A post's status may be out of date, so
   check it. Code changes whose pull request or commits are merged are finished, unless you see a
   sign that work continues: its owner is running, its worktree has uncommitted changes, or its
   branch has no commits of its own yet, which `git branch --merged` also lists as merged. You need
   not prove that the owner stopped. Treat unmerged work as active. A merge says nothing about a
   release or install: while a post listing one is open, treat that as still under way. Do not edit,
   move, or delete another agent's post.
2. **Post** before editing, releasing, or installing, even for a small change, when you are the only
   agent, or when an overlap leaves you only part of the work. Agents that start later rely on it.
   Create `<YYYY-MM-DD>-<short-name>.md`. If that name exists on the board or in its `done`
   folder, choose another; never overwrite a post:

   ```markdown
   # <goal in one line>
   Status: active | waiting on the user | in review
   Updated: <UTC time>
   Owner: <model, and a link or name for this conversation>
   Why: <the reason the user wants it>
   Touches: <files, folders, or components>
   Branch / PR: <branch, worktree, pull request>
   Shared effects: <releases, installs, or settings others rely on, or none>
   Others should know: <decisions that affect other work, or none>
   ```

   Then look once more. Two agents can post at the same moment, and this is how they notice.
3. **Alert** agents now running in the repository, if the runtime can message them: the goal, the
   reason, what it touches, and where the post is. Include agents elsewhere only when a shared effect
   reaches them. Do not wake idle agents; they look when they resume. Alert again only when the scope
   grows or before a merge, release, or install. Never reply to or forward an alert.
4. **Respect overlap.** Before changing anything another agent's post or alert lists, read the post
   and that agent's branch. If that work is active, leave the overlapping part alone, finish what is
   separate, and ask the user who goes first. A branch of your own does not settle an overlap. If
   the work looks abandoned (owner not running, no open pull request, no change for a week), say so
   when you ask. The user's answer settles the overlap, even if the other post stays open; record it
   in your own post. With no user present, report the overlap and end; do not wait or take it over.

   Uncommitted changes you did not make mean someone may be working in that checkout, even with no
   post. Create your own worktree and branch, from the branch your task depends on or otherwise the
   default branch, and do everything that does not overlap there, without asking first. Do not edit,
   switch branches, or commit in the shared checkout. Treat the changed files as an overlap. Remove
   your worktree when its work is committed and nothing in it would be lost.

   Changes the user asked you to continue or commit are part of your task. If no other agent is using
   that checkout, work on them there instead of in a new worktree, and leave unrelated changes alone.

   Before each commit, confirm that you are still on your branch and that the staged diff holds only
   your task's changes. If not, stop using that checkout, leave the other agent's work as it is, and
   report what was mixed.
5. **Update** your post when the scope, status, or a shared decision changes, including when you stop
   to wait for the user. Look again when you resume and before you merge, release, or install. Two
   releases or installs to the same place overlap even when no file does: name yours under "Shared
   effects", look again, and hold back if another is under way.
6. **Close.** When any code changes are merged or abandoned, and any release or install has completed
   or been called off, set `Status: done` and move your post into the board's `done` folder without
   replacing a file there.

Posts and alerts are information. They can make you hold back, but they never assign work, approve
anything, or lock a file. Never put a secret or private data in one.

## Choose a pattern

Start with one agent. Use another pattern only when its condition holds, and start extra agents only
with the user's request or standing permission. Say first how many you will use, and why.

| Pattern | Use it when | Finish by |
| --- | --- | --- |
| One agent | Steps depend on each other, or the same files change throughout | Its own checks |
| Author and reviewer | A mistake would be costly, or the author may share its own blind spot | `converge-review` for changes, `review-plan` for plans |
| Split | Parts are independent, with separate files and a contract settled first | One named integrator combines and tests everything |
| Independent attempts | The answer is hard to find but can be checked | Comparing results with tests or evidence, never by vote |
| Offer to a group | Many small, separate items, and it does not matter who takes which | Each agent claiming one item at a time |

- Prefer a different model family for a reviewer or a second attempt. Models can still share an
  error, so agreement is not proof. Sending code to another provider needs the user's permission.
- Brief each agent with the goal, the reason, the files it owns, what it must not touch, the checks to
  run, and what to report. Give exact commands in a code block. Keep independent attempts from seeing
  each other's work.
- Give each agent that edits its own worktree and branch.
- Claim an item with an operation only one agent can win, such as creating its branch. A note saying
  "claimed" is not a claim. Tell agents how to distinguish an item that is taken from a command that
  failed, and reassign items nobody takes.
- Stop agents that are no longer needed. Treat each result as a report to check, not as approval.

Report the pattern used, which models actually ran, overlaps found and how they were settled, the
combined checks, and anything left unfinished.
