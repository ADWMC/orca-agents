# Decide the implementation boundary in the controller session

Trace one representative operation from public entry through validation, authoritative state, external effects and readback. Use exact source locations. For an unknown edge, dispatch a lookup for that edge only.

Map each product promise to an invariant and the boundary that enforces it. For shared writes, specify identity, scope, owner, ordering, commit point, duplicate semantics, and the result after a lost response. For parallel operations, test a specific interleaving against the proposed guarantee. When relevant, account for old callers, data migration, rollout and recovery after irreversible effects.

Compare reuse with the smallest alternative when the choice has material cost. Record the failure each design can tolerate, its main cost, and what evidence would reverse the decision. Resolve incompatible promises at the product level. Keep any remaining uncertainty explicit.

Freeze a versioned C identifier for each shared behavior. Define input, output, units, errors, a concrete example, and one behavior that must survive the change. Name the exact symbol or resource that owns it. Split by independently testable behavior. A private helper and its focused regression test can travel together. Separate decisions on persistence, API semantics and presentation before assigning their implementation.
