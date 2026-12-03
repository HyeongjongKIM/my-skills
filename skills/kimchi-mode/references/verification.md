# Verification method

## Define what would fail

1. Link each material criterion to an entry point, build, precondition, action, and observable outcome. Pick the smallest check that exercises the relevant boundary. For a bug, capture the original failure when feasible using an existing harness or a focused behavioral check. Confirm it fails for the intended reason before relying on a later pass.
2. Derive expected values from the user contract or fixture facts. Mentally substitute a wrong value, skipped write, or doubled effect. The assertion should fail. Then imagine an internal rewrite with the same outputs and external effects. The assertion should survive. Check what the consumer can observe, including error types or codes when callers depend on them.
3. Select cases from changed risks. Check success and use rejection, retry, interruption, old data, or simultaneous updates where they matter. For a negative assertion, confirm the path was exercised with a positive control when silent inactivity could yield a pass. For a refactor, record the pre-change output, errors, and externally visible effects, then replay the same inputs against the changed artifact.

## Exercise the matching surface

- Start the intended build through the project's supported path. Confirm it is ready for the actual action, using appropriate data and permissions. Drive the real browser control, CLI invocation, public API, or library export with the current artifact. Capture the action and outcome. For persistent effects, read the result through a second path, after reload or restart where relevant. Isolate disposable test data and clean up resources you own while retaining authorized evidence.
- For UI behavior, use stable control names or roles, confirm feedback and recovery, and inspect representative viewports or states. When parity is the requirement, capture the reference first and compare equivalent viewport, data, theme, fonts, and animation state. Keep the reference fixed. Inspect image differences and judge them against the requested tolerance. Screenshots alone do not establish interaction behavior.
- Keep evidence scoped. Static checks establish structural properties. Focused tests cover their fixture and boundary. A proxy does not establish a required observation on a missing surface. Classify setup failures and pre-existing failures using a comparable baseline if available. Check whether a failure is in the artifact, fixture, or observation method before changing the code or the check.

When a verification path recurs and the project needs a reusable recipe, put setup, readiness evidence, exact inputs, expected effects, and teardown in the existing harness or project instructions. Prove it on the intended build and retain a known failure case when practical. When it drifts, distinguish a broken harness, outdated expectation, and product regression by tracing the action and rerunning it at the correct entry point.

## Verify high-risk invariants when warranted

For a transition system with costly failure or interleavings ordinary examples cannot cover, consider enumerating a small state space with an existing harness or supported model checker. Tie each abstract transition and atomic step to the implementation. State the invariant, bounds, and assumptions, including omitted effects. Show a known broken transition produces a counterexample if practical. A proof or bounded model result covers the stated model and assumptions. Check real integration separately. When a verifier drifts, compare the covered code and intended contract before revising the model. Keep valid counterexamples visible.

Record the command or action, relevant artifact version and conditions, expected and actual outcome, and gaps. Reuse evidence only when it still describes the behavior under decision.
