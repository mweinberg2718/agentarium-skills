# Sources and provenance

- Trail of Bits `second-opinion`, CC-BY-SA-4.0, inspected at commit
  `d1f1575cff97816e5cc08af66cd2506099c681d3`:
  <https://github.com/trailofbits/skills/blob/d1f1575cff97816e5cc08af66cd2506099c681d3/plugins/second-opinion/skills/second-opinion/SKILL.md>
  - Research influence: separate reviewer execution, explicit artifact scope, and comparison of
    findings. This skill deliberately omits fixed model names, auto-approval flags, installation
    recipes, and authentication-driven provider/model fallback.
- Original design notes:
  - Defines an independently contextualized critique, drawing conceptually on isolated-review and
    cross-model-review approaches without coupling the portable skill to a particular harness.

Original synthesis; no upstream text, CLI wrapper, schema, or dependency is vendored. Credentials
and external transmission authority remain environment/user concerns, never package defaults.
