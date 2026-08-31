---
name: supply-chain-review
description: Review dependency resolution, install and build behavior, artifact provenance, release pipelines, and compromise surfaces when asked for software supply-chain assurance.
---

# Review the software supply chain

Trace how source and dependencies become the artifact a consumer actually runs.

1. Bound the reviewed product, artifact, release, and environments. Inventory manifests, lockfiles,
   registries, package sources, vendored code and binaries, install hooks, build files, containers,
   CI workflows, release jobs, signing, attestations, and deployment inputs.
2. Map the path from source and dependency selection through resolution, build, package, publish,
   retrieval, verification, and deployment. Identify the identities, credentials, permissions,
   trust boundaries, and mutable storage at every transition.
3. Verify pinning and integrity evidence: authoritative locks, immutable revisions or digests,
   checksums, registry identity, protected source references, reproducible or isolated builders,
   provenance attestations, signatures, and the consumer's verification policy.
4. Inspect executable supply-chain surfaces such as package lifecycle scripts, downloaded tools,
   dynamic evaluation, generated code, test discovery, container entrypoints, workflow actions,
   release automation, and privileged build plugins.
5. Model compromise paths including dependency confusion, typosquatting, mutable tags, maintainer or
   CI credential takeover, poisoned caches, source-to-artifact substitution, unreviewed generated
   output, secret exposure, and unverified release downloads.
6. Report findings with the affected stage, attacker prerequisite, integrity or confidentiality
   impact, exact evidence, severity, confidence, and the smallest useful hardening direction. State
   which stages and external services could not be verified.

This is a report-only integrity review. Known-version upgrades belong to dependency maintenance;
malware analysis and execution of untrusted installers require separate authorization and isolation.
