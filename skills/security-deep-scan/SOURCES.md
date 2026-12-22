# Sources and provenance

- OpenAI `deep-security-scan`, inspected at commit
  `1e285826e604f66f7208f7ac4dba0fe8341d1f57`:
  <https://github.com/openai/plugins/blob/1e285826e604f66f7208f7ac4dba0fe8341d1f57/plugins/codex-security/skills/deep-security-scan/SKILL.md>
  - Research influence: repeated independent audits over one resolved scope, aggregation, and
    accountable completion. This revision uses plugin-owned full-scan workers, not the older
    discovery-only orchestration considered in the original design notes.
  - No applicable license was located in the repository root or this package during inspection.
    Reference only; no text, scripts, plugin protocol, defaults, or implementation is redistributed.
- Original design notes:
  - Defines the portable variant: independent discovery, candidate deduplication, a reconciled
    validation threat model, and centralized validation under explicit expensive invocation.

Original portable synthesis, not an implementation of the Codex Security plugin protocol. No
provider-specific tools, hidden workers, transmission grants, or upstream license permissions are
assumed. Security assurance comes from recorded evidence, not provenance alone.

Added 2026-11-14; concepts only, reworded:

- `sentry-security-model`, Apache-2.0: <https://github.com/getsentry/skills/commit/d04211a2452a81744530a5c302839a20254926d5>
  - Treating in-target exclusion policy as evidence to review rather than as scan scope.
- `trailofbits-explicit-scan-coverage`, CC-BY-SA-4.0; concepts referenced only: <https://github.com/trailofbits/skills/compare/9645e2f89b2d3195847df5c82ddf68b67e4de90f...196a9073ab10d35bacf111f945e02c00b2c6883a>
  - Control checks that a tool executed and a record of skipped or excluded targets.
