# Sources and provenance

- `anthropic-harness-design`, Reference only, reviewed 2026-11-14:
  <https://www.anthropic.com/engineering/harness-design-long-running-apps>
  - A separate skeptical evaluator, a contract agreed before iterating, and non-monotonic
    iteration quality.
- `anthropic-code-review`, Reference only, reviewed 2026-11-14:
  <https://claude.com/blog/code-review>
  - Independent finders followed by a verification step that filters false positives.
- `openai-codex-plugin-cc`, Reference only, reviewed 2026-11-14:
  <https://github.com/openai/codex-plugin-cc>
  - Cross-model adversarial review and the warning that an unbounded review gate can loop.
- Original design notes:
  - Defined the ledger of findings, the termination rules, the rule that the author decides and
    gives reasons, and staged verification with one full-suite gate on the final head commit.
  - December 2026 refinements: skeptical triage that fixes Critical, High, and Medium defects by
    default and declines or defers Nit and non-material Low findings with stated reasons; lighter
    cross-family reviewers for confirmation rounds and for small or docs-only changes; and a
    repository-defined docs-only exemption from the full code test suite.

This skill is an original synthesis; no upstream examples, text, scripts, or implementation is
vendored.
