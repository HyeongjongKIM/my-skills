# Code review

1. Specify the intended behavior, base, scope, and which changes belong to the review. Read the diff and apply [Review](../references/review.md).
2. Find the conditions that make the change safe through normal entry points and downstream contracts. Use [Investigation](../references/investigation.md) for a disputed mechanism and [Verification](../references/verification.md) when acceptance requires evidence beyond the diff. Keep review read-only unless remediation is authorized.
3. Report findings in impact order with a location, reproducible trigger or supported causal path, and consequence. Distinguish failures introduced or exposed by the change from existing issues. If asked to repair, route the implementation separately and recheck findings on the new artifact.

Deliver prioritized findings, what the review covered, and any material gap that could change the verdict.
