# Sources and provenance

- Trail of Bits `differential-review`, CC-BY-SA-4.0; concepts referenced only:
  <https://github.com/trailofbits/skills/blob/d1f1575cff97816e5cc08af66cd2506099c681d3/plugins/differential-review/skills/differential-review/SKILL.md>
  - Influenced risk-first differential scope, history analysis, blast radius, attacker scenarios,
    evidence, and explicit coverage limits.
- Every `ce-code-review`, MIT:
  <https://github.com/EveryInc/compound-engineering-plugin/blob/0e758b60b35cec165470443fde5acf60db8bdae9/skills/ce-code-review/SKILL.md>
  - Influenced report-only review, calibrated findings, deduplication, and separation of actionable
    defects from advisory gaps.
- Original design notes:
  - Defined the portable change-focused security capability and its boundary from deep scanning.

This skill is an original synthesis; no upstream text, report template, or implementation is vendored.

Added 2026-11-14; concepts only, reworded:

- `sentry-secret-serialization`, Apache-2.0: <https://github.com/getsentry/skills/tree/d18b7aa8ba878354e5c348310230e652f7690f9c/skills/secret-serialization>
  - Tracing both credential holder and sink when only one side is in the diff.
- `sentry-security-model`, Apache-2.0: <https://github.com/getsentry/skills/commit/d04211a2452a81744530a5c302839a20254926d5>
  - Resolving exclusion policy from the base revision so a change cannot suppress its own review.
