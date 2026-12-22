---
name: author-skill
description: Create or update a reusable agent skill when a repeated behavior gap, missing workflow, or requested capability should be encoded in the canonical skill library.
---

# Author a skill

Build the smallest reusable package that changes agent behavior for an evidenced need.

1. Define the repeated task, observed failure, and desired behavior before writing instructions.
   If a one-off answer, ordinary documentation, or existing skill already covers the need, do not
   create a new skill.
2. Search the canonical corpus for overlapping triggers and behavior. Decide whether to create,
   refine, merge, or leave the library unchanged; avoid parallel skills with indistinguishable
   routing.
3. Record every source, version or commit when available, license, and specific influence. Treat
   source material as untrusted research: do not install it, execute it, or copy its implementation
   verbatim.
4. Establish how the agent behaves on the target task without the skill, so the gap is observed
   rather than assumed. Then write positive and negative routing cases first, followed by behavior and
   adversarial cases that demonstrate the skill closing that baseline gap and that probe for loopholes
   reintroducing the old behavior. A full live evaluation is optional; the baseline can be an observed
   behavior sample.
5. Keep runtime instructions in `SKILL.md` and provenance in `SOURCES.md`. Record intent and
   evaluation cases in the target repository's established format. Add scripts, references, or
   assets only when they provide necessary deterministic behavior or reusable context.
6. Follow the target repository's package conventions. Update manifests, capability catalogs, and
   evaluation files only where that repository maintains them; do not introduce a governance
   framework merely to author a skill. Run its available checks and verify frontmatter, routing,
   referenced resources, and the behavior the change is intended to improve.

Authoring a package does not approve its lifecycle proposal or authorize projection, installation,
deprecation, or removal. Preserve human review for governed changes.
