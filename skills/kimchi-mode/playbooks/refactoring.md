# Refactoring

1. Trace observable contracts at affected entry points. Before moving code, pin representative outputs, failures, and side effects with existing coverage or a targeted characterization check. Include ordering, defaults, and old data when callers depend on them. Open [Verification](../references/verification.md) for substantial or cross-surface comparisons.
2. Identify what makes code hard to follow. Trace a real decision across layers, duplicated branches, or hidden writes. Remove dead paths and pure forwarding wrappers, derive duplicate state, and shrink the writable surface where the evidence allows. Open [Design](../references/design.md) when a representation, ownership, or boundary changes materially. Keep a simple local shape when a new abstraction adds work for the reader without reducing risk or duplication.
3. Move in independently checkable slices. Open [Planning](../references/planning.md) for dependent slices. For a controlled internal API, migrate callers, search indirect references such as config or serialized names, then remove the old entry point. Respect external compatibility promises and mixed-version consumers.
4. Replay the baseline and check the real entry point. For a larger reshape, compare old and new outputs and effects on the same fixtures. Open [Review](../references/review.md) for material regression risk. If the work reveals an actual behavior change, check scope and route that change separately.

Deliver evidence of behavior preservation and name the decision, dependency, or mutation a maintainer can now follow more directly.
