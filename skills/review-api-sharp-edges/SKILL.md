---
name: review-api-sharp-edges
description: Review APIs, configuration, CLI options, schemas, or developer-facing interfaces for unsafe defaults, ambiguous choices, and misuse-prone design.
---

# Review API sharp edges

Ask whether the easiest plausible use is safe and correct for a hurried or confused caller.

1. Inventory every developer-controlled surface in scope: constructors, functions, types,
   configuration, environment variables, CLI flags, schemas, defaults, examples, errors, and
   migration paths. Separate interface design from unrelated implementation defects.
2. Identify choice points and invalid states. Probe zero, empty, null, negative, extreme, omitted,
   duplicate, reordered, and conflicting values; downgrade paths; silent fallback; fail-open
   behavior; and options whose interaction is not enforced.
3. Look for primitive values standing in for distinct semantic concepts, swappable parameters,
   boolean traps, security-critical mode selection, mutable global configuration, and error
   handling that hides unsafe outcomes.
4. Evaluate three realistic callers: one controlling input maliciously, one copying the shortest
   example under deadline, and one misunderstanding the contract. Trace the shortest misuse path
   each can take and validate its actual result when safe to do so.
5. Rank findings by reachability, likely misuse, impact, and detectability. Documentation may reduce
   surprise but does not remove a reachable footgun.
6. Recommend the smallest design direction that creates a safer path: secure defaults, semantic
   types, constrained states, validation, explicit naming, staged deprecation, or a compatible
   high-level wrapper. Include migration and compatibility risks.

Report only unless fixes are requested. Do not turn this into a general bug review, blame callers
for predictable misuse, or demand a breaking redesign without evidence and a migration path.
