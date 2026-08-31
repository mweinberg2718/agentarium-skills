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
