# Investigation method

## Narrow the cause

1. Write the expected and observed behavior, entry point, affected version or cohort, fixture, and trigger. Compare a working and failing case under the same conditions. Take the smallest repeatable reproduction that still exhibits the symptom.
2. Trace backwards from the wrong result or effect. Record the state entering and leaving each likely boundary and narrow to the first point where actual state diverges from the contract. Check precedence, stale state, event ordering, and dependency behavior when they could explain the split. For a question about why a decision was made, read relevant project history or rationale and mark explanations absent from that record as inference.
3. For each live hypothesis, predict an observation that differs from at least one alternative. Pick the probe that rules out the most consequential possibilities with the least cost. For a long chain, probe a midpoint and narrow to the half that contains the divergence. Hold unrelated inputs fixed. Add targeted, authorized instrumentation when only runtime state can distinguish the cases.
4. When two repairs built on the same assumption fail the same check, state that assumption and probe it directly. Check that the probe reached the expected build and path and can register the failure. If the assumption is false, update the causal model before proposing another repair.
5. Decide whether the bad state is a legitimate input or an invariant violation. For a legitimate input, handle it at the owner of that contract. For an impossible state, trace who produced it. Verify that clamps, retries, fallback defaults, or swallowed errors are justified by the contract before using any of them. Seek other in-scope producers of the same failure.

## Read a capture or collect live evidence

Start from the existing capture when supplied. Identify its build, format, sample interval, window, and source mapping. Reduce large artifacts by filtering or querying the relevant time spans, stacks, and correlating IDs. For latency, follow the hot or waiting path and distinguish spend from wait. For retained memory, walk retaining references to an owner or root. For a hang, identify the blocked thread, resource or event, and who can release it.

For authorized live diagnosis, collect the matching signal under the failing conditions. Narrow a broad trace to the relevant input, state, and event order. Correlate the signal with source and confirm the mechanism with a controlled contrast, paired capture, or discriminating probe when possible. Protect live state and diagnostic data. Use a representative local instance when investigation would otherwise mutate a shared process. Remove temporary instrumentation from the deliverable unless a durable signal is in scope.

Return the strongest supported mechanism with source or artifact pointers, confidence, and the closest missing observation if causality is still uncertain. Scope any conclusion to the conditions actually examined.
