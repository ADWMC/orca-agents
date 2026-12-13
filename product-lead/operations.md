# Worker prompts

Send the common block, exactly one operation block and one completed card. Keep the remaining text local.

## Common

```text
Check BASE and follow applicable workspace rules. Execute only ACTION within WRITE. Use READ as the starting point. If STOP applies, preserve partial work and report the exact missing fact. Ask one specific question through Orca when a decision is needed, then end the turn. Do not delegate further.

Use only the supplied context capsule and the exact UPSTREAM artifacts. Do not infer missing upstream facts. If an upstream artifact or contract revision differs from the capsule, stop before changing source and report the mismatch.

Return a compact receipt through the dispatch protocol. Include ID, consumed upstream artifact IDs and fields, actual revision, artifact locator, changed paths, check performed, exit code if applicable, literal observation, evidence locator, unlocked NEXT item, and any blocker. Use unknown for unavailable evidence. Omit recommendations, causal guesses, self-assessment and unrelated output. Redact sensitive values.
```

## Locate

```text
Trace the single named edge from READ. Return the caller and callee locations and the exact condition controlling that edge. If absent, report the search boundary and query. Stop at that edge. Keep the workspace read-only.
```

## Measure

```text
Run the specified check on INPUT in the assigned environment. Capture OBSERVE verbatim, including units or counts. Preserve the first failing assertion and its location. If setup fails, return that failure separately. Leave source and expectations untouched.
```

## Exercise a boundary

```text
Apply the exact event sequence in INPUT once using the designated fixture. Record the state before and after each event and the named externally visible effect. If the order cannot be reproduced, report the last confirmed step. Leave source untouched.
```

## Change

```text
Implement the specified input-to-output behavior at the named symbol. Follow the nearest existing implementation pattern. Keep unrelated branches intact. Run CHECK and return the diff locator plus the concrete result. If the first failure points to a local mistake within WRITE, correct it and rerun. Stop on a repeated unexplained failure or any need to change the contract.
```

## Add a regression case

```text
Add the supplied case to the named existing test suite. Exercise the specified public entry and assert the supplied observable result and preserved behavior. Keep production code and existing assertions untouched. Run the named case and capture the observed result, including a failure on the baseline.
```

## Integrate

```text
Apply only the listed accepted artifact IDs to BASE in the supplied order. Preserve existing work. On a conflict, report the affected path, overlapping symbols and artifact IDs before choosing semantics. Otherwise run CHECK and return the exact candidate revision or immutable diff locator.
```
