---
name: maintain-agent-instructions
description: Maintain AGENTS.md, CLAUDE.md, and other repository agent instructions when asked to create, audit, reorganize, or reduce instruction files.
---

# Maintain agent instructions

Keep the applicable instruction hierarchy short, accurate, and scoped to facts that change agent
behavior.

1. Discover every instruction file that applies to the target path, including ancestor and nested
   files. Record precedence before editing.
2. Verify repository facts from manifests, task runners, CI, policy documents, and established code
   patterns. Do not preserve commands or paths that cannot be confirmed.
3. Classify each instruction as a repository-specific rule, a pointer to a maintained source, or a
   mechanical constraint better enforced by tooling.
4. Put shared defaults at the highest valid scope. Keep nested files only for genuine subtree
   differences, and remove repetition already supplied by an ancestor.
5. Prefer exact commands, repository-relative paths, short bullets, and links to canonical docs.
   Do not copy whole setup, architecture, security, or release guides into agent instructions.
6. Re-read the resulting hierarchy from each affected subtree, check for contradictions, and run or
   otherwise validate changed commands and references.

A block between paired markers, such as `<!-- tool:start -->` and `<!-- tool:end -->`, belongs to
the tool or shared source that wrote it. Leave it exactly as it is, even where it repeats or could be
shortened, and write outside it. Change it only at its source or through its owner, and report a
conflict with the surrounding text instead of editing the block.

Preserve higher-priority user and system rules. Do not create divergent provider-specific copies
when one canonical file or a repository-supported link can serve them. Editing instructions does not
authorize changing the policies, tools, or workflows those instructions describe.
