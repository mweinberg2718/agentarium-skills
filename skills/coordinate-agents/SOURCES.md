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
  - Defined the board of posts, alerts that inform without instructing, the handling of overlaps
    and shared checkouts, and claims that only one agent can win. Small local tests with models
    from several families shaped the wording; they are not evaluation evidence.

This skill is an original synthesis; no upstream examples, text, scripts, or implementation is
vendored.
