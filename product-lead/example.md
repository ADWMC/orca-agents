# Worked example with fictional paths and fixtures

The user wants to retry failed import rows after correcting them. A draft such as “fix the retry flow” leaves row selection, identity, storage, and conflict behavior open. Keep these decisions in the controller record.

P1. A selection containing a successful row and a failed row submits only the failed row. P2. Two submissions of the same revision produce at most one new customer. C1 fixes the local selection rule. C2 assigns atomic revision checking to the existing server write boundary. P2 requires separate evidence. A client filter alone cannot establish it.

## Dispatch A with Change

```text
ID         T7 / 1 / C1 v2
BASE       client-a at 83c1d07, clean fixture checkout
ACTION     Filter the selected rows in buildRetryPayload before existing serialization.
READ       ui/import/retry.ts#buildRetryPayload and ui/import/retry.test.ts
WRITE      ui/import/retry.ts#buildRetryPayload only
INPUT      Selected rows in order (7,failed,3), (4,succeeded,2), (2,failed,1). Fields are original row ID, status, revision.
OBSERVE    Keep exactly rows whose status equals failed. Serialized ID/revision pairs are [(7,3),(2,1)]. No eligible rows yields the existing empty array.
PRESERVE   Keep original order, payload shape and all retained fields. Leave input objects intact.
CHECK      Run bun test ui/import/retry.test.ts. Return the diff and the focused assertion output or its location.
STOP       Stop if status is absent on the supplied row type or the change requires editing a caller.
```

## Dispatch B with Measure on the integrated candidate

```text
ID         T9 / 1 / C1 v2
BASE       review-b at a10b5ef, isolated local import demo
ACTION     Capture the outgoing row identifiers on one Retry click.
READ       Demo fixture mixed-selection in the local import harness
WRITE      none, use the harness's in-memory request recorder
INPUT      Reset mixed-selection. Select rows 7, 4, 2 in order. Click Retry once.
OBSERVE    Record request count and ordered row ID/revision pairs for each captured request.
PRESERVE   Keep external networking disabled and use the bundled local fixture.
CHECK      Open the harness request log and copy the row fields and trace ID.
STOP       Stop if the fixture or recorder is unavailable.
```

The controller compares B with its recorded prediction of one request carrying [(7,3),(2,1)]. A report saying only “all good” leaves P1 unverified. If B records [(7,3),(2,1)] twice, preserve A's local result and request one lookup of the click-to-submit edge. Keep P2 pending until a separate server check observes the committed row count under concurrent submissions.
