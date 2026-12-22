# Sources and provenance

- `scaling-agent-systems`, Reference only, reviewed 2026-12-19: <https://arxiv.org/abs/2512.08296>
  - Across 260 configurations, multi-agent setups ranged from +80.8% on decomposable work to -70.0%
    on sequential planning. Systems without central verification spread more errors.
- `correlated-errors`, Reference only, reviewed 2026-12-19: <https://arxiv.org/abs/2506.07962>
  - On one dataset, models that were both wrong gave the same wrong answer 60% of the time.
- `claude-agent-teams`, Reference only, reviewed 2026-12-19:
  <https://code.claude.com/docs/en/agent-teams>
  - Separate file ownership, locked task claims, small teams, and status that can lag.
- Original design notes:
  - Defined live ground-truth coordination checks (running/waiting agents, worktrees, unmerged and
    uncommitted branches, open and recently merged pull requests, and live target checks for shared
    effects), alerts that restrain without instructing, isolated worktree rules for editing tasks,
    a no-worktree default for read-only reviews, and atomic claims that only one agent can win.
    Small local tests with models from several families and a 2026-12-22 multi-provider workflow
    audit shaped the wording; they are not evaluation evidence.

This skill is an original synthesis; no upstream examples, text, scripts, or implementation is
vendored.
