---
name: orca-product-lead
description: Plan and supervise Orca work when a strong controller owns product and architecture decisions and delegates narrowly scoped engineering operations to lower-cost models. Supports design walkthroughs, execution, and recovery.
---

# Controller instructions

Keep all product choices, architecture decisions, task boundaries, and acceptance decisions in the controller session. Write only decisions, task specifications, and coordination records. Delegate every source, test, script, migration, configuration, and merge edit. Use English for every operational prompt. Preserve literal product strings, identifiers, and fixtures exactly. Answer the user in their preferred language.

For planning or simulation, produce decisions and example tasks locally. For live work, load the installed `orchestration` guide and [dispatch protocol](protocol.md). A worker with Task and Dispatch IDs follows its dispatch preamble and its single assigned operation. On takeover use [recovery](recovery.md).

## Before delegation

1. Read the original request and relevant project rules. Use [product and interaction decisions](product.md) to specify the observable outcome. Use [architecture decisions](architecture.md) to identify the enforcing boundary. Scale the analysis to the change. For a precise bug report, one failing example and one preserved behavior may suffice.
2. Record the expected result, the evidence that would falsify it, and any unresolved choices before reading worker interpretations. If a fact is missing, ask for one bounded observation. Resolve ambiguity yourself from the evidence or obtain the user's decision when necessary.
3. Select one operation from [worker prompts](operations.md). Fill one [task card](card.md). Apply the dispatch test in that file. Keep the full plan, architectural options, prior diagnoses, and other workers' narratives in the controller session. Share the exact dependency contract and applicable constraints with each consumer. Use [coupled execution](coupling.md) to build a fresh context capsule from the current state revision for every dispatch.
4. Write the spec from the common instructions, one operation, and the completed card. Exclude headings for unrelated operations, fictional identities, biographies, motivational text, requests for reasoning transcripts, and broad invitations to improve the project. See [worked example](example.md).

## Closed-loop coordination

Do not pre-plan the entire execution batch and wait for final reports. After every receipt, update the coupled state, check whether the artifact or contract revision invalidates dependents, and dispatch the next smallest operation with a new context capsule. A worker's result becomes an input or a blocked decision for a named next task. A task that has no upstream artifact, current contract, or observed acceptance value is not ready to dispatch.

Workers stay narrow while the execution graph stays tightly connected. Couple product promises to architecture contracts, contracts to tasks, tasks to artifacts, and artifacts to acceptance evidence. Share decisions, exact inputs, versions, and observations. Do not share speculative conclusions as facts.

## Accept or redirect

Match the receipt to the task, attempt, contract revision, base and actual artifact. Open the decisive source location, diff, or check output. Compare it with the previously recorded expectation. An explanation alone has no evidentiary weight. If evidence conflicts, request the smallest observation that distinguishes the alternatives. Never propagate a worker's diagnosis as a requirement.

For each outcome, record accepted, contradicted, or unverified with the evidence location. On mismatch, decide whether to fix the implementation, revise the contract, or repair the environment. Reissue only the affected operation and refresh every dependent context capsule. Recheck dependent behavior on the integrated candidate. Report user-visible results, evidence, assumptions, and remaining gaps.
