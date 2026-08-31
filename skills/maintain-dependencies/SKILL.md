---
name: maintain-dependencies
description: Review and upgrade project dependencies deliberately when asked to update packages, address an advisory, or inspect outdated dependencies.
---

# Maintain dependencies

Discover the project's package managers, runtime pins, lockfiles, automation actions, and container
images before proposing updates.

- Prefer targeted patch or minor upgrades with authoritative lockfile updates.
- Handle majors and runtime changes separately; read primary release and migration documentation.
- For security work, prioritize actual reachability and upgrade to the smallest supported fixed version.
- Review GitHub Actions and container images for mutable or stale references.
- Run the repository's complete relevant checks after resolution changes.

Report what changed, what was held and why, lockfile effects, advisory disposition, and verification.
Do not perform blanket upgrades merely because newer versions exist, and never omit a changed lockfile.
