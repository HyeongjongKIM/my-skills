# Project development

1. Trace requirements from user entry points to system boundaries. Identify which requirements change core data, public contracts, or deployment compatibility. Gather evidence with [Investigation](../references/investigation.md) when current behavior is uncertain. Apply [Design](../references/design.md) for material design choices. Use the [Prototype playbook](prototype.md) for a small probe that can settle a high-impact unknown before ordering dependent work.
2. Apply [Planning](../references/planning.md) when work has dependencies or persistent tracking. Locate prerequisite decisions, shared contracts, baseline fixtures, and independently checkable slices. Review requirement coverage, feasibility, dependencies, and failure recovery. If planning is the requested deliverable, finish with those reviewed decisions and intended checks.
3. For authorized implementation, perform eligible slices in dependency order. Check each slice before starting work that relies on it. For a migration, check existing data, coexistence, interrupted execution, and recovery before removing a compatibility path. Reconcile checkpoint and evidence on resume.
4. Apply [Review](../references/review.md) and [Verification](../references/verification.md) as triggered by the integrated change. Confirm the full path across real consumers and the original acceptance criteria. Check cutover and rollback readiness where either is part of scope.

Deliver the reviewed plan or implementation evidence, with consequential decisions, prerequisite failures, and open checks visible.
