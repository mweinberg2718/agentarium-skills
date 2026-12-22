# Agentarium Skills

37 skills for coding agents: 36 portable ones, and one that audits a macOS workstation. Each folder
contains readable Markdown instructions and source attribution. Use individual skills for focused
work, or make the collection available to an agent that supports loading skill folders.

This is a standalone edition. It is refreshed by hand, most recently in December 2026. It has no
dependency on another repository and no sync pipeline, installer, package manager, application
code, telemetry, or background automation. Future edits belong here and are distributed through
this repository's own Git history.

## Use the skills

Give your agent this repository's URL and a concrete request, for example:

> Read the README and `skills/review-code/SKILL.md` in this repository. Apply that skill to the
> current change, following my project's instructions and your existing permissions. Report
> findings without modifying files.

For local use, clone or download the repository, then read the relevant `skills/<name>/SKILL.md`.
If your agent supports installed skills, copy the entire selected skill folder into its documented
skill directory. Installation paths and automatic discovery depend on the agent; this repository
does not install or activate anything itself.

To update a clean clone, use `git pull --ff-only`, review the changes, and refresh any installed
copies manually. Pin a commit if you need repeatable instructions. There is no automatic update
mechanism for copied folders.

Skills guide behavior; they do not grant tool access, spending authority, permission to transmit
code, or authority to override user, project, or runtime instructions. Review them before use.
Provider-specific tools and paid workflows must already be available and authorized.

## Contents and maintenance

- `skills/<name>/SKILL.md`: runtime instructions with `name` and `description` frontmatter.
- `skills/<name>/SOURCES.md`: research influences and attribution; references are not dependencies.
- `skills/<name>/references/`: documents a skill reads while it works. Only `macos-setup-audit` has
  them.
- [AGENTS.md](AGENTS.md): contributor instructions for keeping this repository small and portable.

The edition excludes personal workflows, private design documents, inventory records, original Git
history, generated integrations, evaluation infrastructure, and build tooling. It has one
platform-specific skill, `macos-setup-audit`, which is Markdown only: instructions and four
reference documents, with no script. Private source links have been removed while third-party
attribution is retained. The authoring skill follows the destination repository's conventions
without requiring an external framework.

Edit the files directly and keep the index below current. Check frontmatter, relative links,
attribution, and privacy before committing. No build or dependency installation is required.
The collection has not been behaviorally benchmarked across every agent or platform; formal
evaluation records are not included. These workflows are not security or correctness guarantees.

## License

This collection is released under the [MIT License](LICENSE).

The skills are original syntheses. `SOURCES.md` files preserve research attribution and describe
referenced material under its own terms; this license does not relicense those external works.

## Skill index

| Skill | Purpose |
| --- | --- |
| [clarify-and-model](skills/clarify-and-model/SKILL.md) | Resolve material ambiguity and establish a compact domain model. |
| [research-primary-sources](skills/research-primary-sources/SKILL.md) | Research technical questions from authoritative primary sources with citations. |
| [read-research-paper](skills/read-research-paper/SKILL.md) | Map a research paper's claims to their evidence and check one key result. |
| [prototype-to-learn](skills/prototype-to-learn/SKILL.md) | Use disposable experiments when evidence is cheaper than continued reasoning. |
| [plan-work](skills/plan-work/SKILL.md) | Plan decisions, dependencies, risks, and acceptance evidence without predicting code. |
| [review-plan](skills/review-plan/SKILL.md) | Pressure-test a plan for product, architecture, security, and scope risks. |
| [execute-plan](skills/execute-plan/SKILL.md) | Execute an authoritative plan with bounded concurrency and integration evidence. |
| [tdd](skills/tdd/SKILL.md) | Develop behavioral changes through focused red-green-refactor vertical slices. |
| [debug-systematically](skills/debug-systematically/SKILL.md) | Diagnose reproducible failures from evidence and root cause before fixing. |
| [verify-before-completion](skills/verify-before-completion/SKILL.md) | Require fresh proportionate evidence before declaring work successful. |
| [simplify-code](skills/simplify-code/SKILL.md) | Simplify code without changing behavior after correctness is established. |
| [review-code](skills/review-code/SKILL.md) | Review changes independently and report deduplicated, high-signal findings. |
| [review-test-quality](skills/review-test-quality/SKILL.md) | Detect tautological tests, weak invariants, and confidence based only on mocks. |
| [review-api-sharp-edges](skills/review-api-sharp-edges/SKILL.md) | Identify APIs and configuration whose easiest path is unsafe or incorrect. |
| [build-code-context](skills/build-code-context/SKILL.md) | Build architectural context before high-risk review or refactoring. |
| [review-architecture](skills/review-architecture/SKILL.md) | Find harmful coupling, duplication, shallow modules, and missing abstractions. |
| [independent-second-opinion](skills/independent-second-opinion/SKILL.md) | Obtain an independently contextualized critique without hardcoding a model. |
| [property-based-testing](skills/property-based-testing/SKILL.md) | Derive invariants and exercise adversarial input spaces automatically. |
| [mutation-testing](skills/mutation-testing/SKILL.md) | Measure whether the test suite detects deliberately introduced faults. |
| [security-diff-review](skills/security-diff-review/SKILL.md) | Perform risk-first security review of a branch or differential change. |
| [security-deep-scan](skills/security-deep-scan/SKILL.md) | Run an expensive independent-pass repository security audit. |
| [supply-chain-review](skills/supply-chain-review/SKILL.md) | Review dependencies, installers, builds, provenance, and compromise surfaces. |
| [prepare-pr](skills/prepare-pr/SKILL.md) | Publish a reviewable pull request with evidence and confirm required CI starts. |
| [converge-review](skills/converge-review/SKILL.md) | Cycle an independent reviewer and the author until a round raises nothing worth changing. |
| [resolve-review-feedback](skills/resolve-review-feedback/SKILL.md) | Classify, resolve, decline, document, and verify review feedback. |
| [triage-work](skills/triage-work/SKILL.md) | Triage issue queues without coupling the library to one tracker. |
| [coordinate-agents](skills/coordinate-agents/SKILL.md) | Coordinate active work from live repository state and alerts, respect overlaps, and choose a fitting multi-agent pattern. |
| [maintain-agent-instructions](skills/maintain-agent-instructions/SKILL.md) | Keep agent instructions concise, hierarchical, and nonduplicative. |
| [author-skill](skills/author-skill/SKILL.md) | Author skills from observed needs and baseline behavioral evidence. |
| [scan-skill-security](skills/scan-skill-security/SKILL.md) | Inspect skills for executable, dependency, injection, and exfiltration risks. |
| [evaluate-skill](skills/evaluate-skill/SKILL.md) | Evaluate routing, behavior, adversarial resistance, and operating cost. |
| [retune-skills](skills/retune-skills/SKILL.md) | Retune skills only through benchmarked model or runtime comparisons. |
| [curate-skill-library](skills/curate-skill-library/SKILL.md) | Compare candidates with the corpus and propose governed lifecycle actions. |
| [prepare-commit](skills/prepare-commit/SKILL.md) | Stage and commit a focused change only after project checks and hygiene review. |
| [monitor-ci](skills/monitor-ci/SKILL.md) | Monitor GitHub Actions and triage failures by platform and evidence. |
| [maintain-dependencies](skills/maintain-dependencies/SKILL.md) | Upgrade project dependencies deliberately while preserving authoritative locks. |
| [macos-setup-audit](skills/macos-setup-audit/SKILL.md) | Audit a Mac read-only against a parity checklist and rank what would close the differences. |
