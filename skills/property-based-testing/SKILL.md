---
name: property-based-testing
description: Design, run, and interpret bounded property-based tests when the user explicitly requests generated-input testing, invariants, or a property-testing campaign.
---

# Property-based testing

## Workflow

1. Identify the requested behavior, input domain, permitted edits, and execution scope. A request to
   design tests is not permission to run a campaign. Use ordinary `tdd` for example-based changes and
   `review-test-quality` for general test review; do not silently introduce generated-input testing.
2. Inspect contracts, callers, existing tests, and the project's locked framework. State a falsifiable
   property before coding: semantic round-trip, conservation, ordering, idempotence, metamorphic
   relation, reference-oracle agreement, or a state-machine invariant. Explain its preconditions and
   what a failure would mean. Check the oracle is independent of the implementation; two functions
   can share a bug. A round-trip alone needs contract examples or another independent check. Do not
   demand byte identity from intentionally lossy transformations or universal algebraic laws from
   floating-point operations. If no useful property is justified, say so and propose example tests.
3. Build shrinkable generators for the actual domain, including relevant boundaries, empty values,
   malformed inputs with specified rejection behavior, and operation sequences. Prefer direct valid
   construction over heavy filtering. Check accepted/rejected inputs and generator health where
   available; silence is not evidence that difficult cases ran. Isolate state, time, randomness, and
   I/O so a failure can replay. Bound input size as well as the number of cases.
4. Use the existing compatible framework and verify its local API/version. A new dependency needs
   approval before installation or manifest/lock changes; never select an unpinned global tool or
   require WSL. For an authorized local run, state modest example, size, and wall-time bounds before
   starting and honor any user budget. Use a supported runner timeout for the whole process;
   per-example deadlines alone do not bound generation or shrinking. Inspect test hooks before
   execution. No production targets, privileged operations, secret reads, or external services are
   implied. If tooling is unavailable, provide the design and name the unperformed checks.
5. When a property fails, distinguish product defect, false property, invalid generator, and flaky
   environment. Shrink and replay within the remaining budget; record a counterexample even if
   minimization is incomplete. Preserve the explicit input/operation sequence, revision, dependency
   versions, settings, and available seed or replay blob. Seeds and opaque blobs may be
   version-dependent. With edit authority, turn confirmed failures into durable regression examples
   rather than relying only on a framework cache. Report product defects; fixing them requires
   authority beyond a report-only test campaign.
6. Report properties exercised, actual scope, command/settings, completed work, counterexamples,
   replay evidence, generator limitations, and skipped checks. Distinguish authored tests from
   executed tests. Passing finite samples do not prove the whole domain correct; a weak oracle or
   unvisited subdomain remains a limitation.
