# Coupled execution

High coupling means that every worker is connected to the same live product and architecture state. It does not mean that workers receive broad roles or copy each other's conversations. The controller owns the state and creates a narrow context capsule for each operation.

## Coupled state

Maintain these records for the active Run.

```text
STATE_REVISION
PRODUCT_PROMISES  P identifiers, current wording, acceptance values, status
CONTRACTS         C identifiers, owners, revision, affected promises, status
TASKS             T identifiers, attempts, state, upstreams, consumers, workspace
ARTIFACTS         immutable IDs, source revision, producer, consumed fields
EVIDENCE          E identifiers, exact observation, environment, contract revision
QUESTIONS         one decision per item, asker, required evidence, answer
INVALIDATIONS     artifact or contract change, affected tasks and evidence
FRONTIER          operations whose upstreams and acceptance values are current
```

A product decision changes the current state revision. A contract change invalidates every task and evidence item that consumes that contract. A task result adds an immutable artifact and an exact observation. A validation failure creates a named question or a rework task. A completed task without a consumer is an explicit terminal result, not an untracked success.

## Context capsule

The controller builds this capsule immediately before every dispatch.

```text
STATE_REVISION    <current revision>
GOAL              <one sentence from the active product promise>
PROMISES          <only relevant P identifiers and exact acceptance values>
CONTRACT          <current C identifier, revision, inputs, outputs, errors>
UPSTREAM          <immutable artifact IDs and exact fields to consume>
BASE              <workspace and exact source revision>
ACTION            <one bounded operation>
READ              <exact starting locations>
WRITE             <exact owned files or none>
INPUT             <concrete values or fixed event sequence>
OBSERVE           <raw value or visible result to capture>
PRESERVE          <invariants and forbidden side effects>
CHECK             <command or steps and evidence location>
STOP              <one condition that returns control to the controller>
NEXT              <consumer or acceptance check unlocked by this result>
```

The capsule is the only project context a low-cost worker needs beyond the files it is allowed to read. The controller never sends an old capsule after a state revision. A worker may ask for one missing field, but it may not fill the gap with a product or architecture decision.

## Event loop

Run this loop after every worker receipt.

1. Match the receipt to the task, attempt, state revision and workspace.
2. Save the raw receipt and artifact before interpreting it.
3. Compare the literal observation with the controller's expected value.
4. Update the consumer and invalidation edges in the state graph.
5. Resolve a product or architecture question in the controller session.
6. Rebuild capsules for affected tasks.
7. Dispatch only the current frontier. Keep unrelated frontier items running.
8. Run acceptance against the integrated candidate after the required artifacts exist.

An artifact may be consumed by several tasks, but every consumer lists exact fields. A task with no current upstream is either a root task with an explicit base or a stale task that must be regenerated. A worker's prose never becomes an upstream artifact until the controller records the underlying evidence.

## Coupling patterns

Use a short chain when one behavior has a strict dependency.

```text
Locate edge → Change symbol → Measure output → Accept behavior
```

Use a fan-out when several operations consume the same frozen contract.

```text
Contract C4 → backend change
            → frontend change
            → regression case
```

Use a fan-in when the result must be checked as one integrated behavior.

```text
backend artifact + frontend artifact + regression artifact
    → integration candidate
    → independent boundary exercise
    → controller acceptance
```

When one branch revises C4, invalidate the fan-out artifacts that consume the changed clause. Preserve unrelated artifacts whose consumed fields remain valid. This is where high coupling saves reasoning cost and prevents stale parallel work from silently entering the final result.
