# Feature

1. Define the observable user flow and failure states. Trace the normal entry point through the authoritative inputs, domain logic, storage or effects, and consumers. Decide which existing paths must still work and which new states the user actually needs.
2. Name the data, its owner, and the invariant before implementing. Open [Design](../references/design.md) for a new or changed state model, material interface, ownership, or persisted data. Try extending the existing model first. Compare alternatives when ownership or the contract is at stake. Open the [Prototype playbook](prototype.md) for a reversible probe that can settle an unresolved design choice.
3. If work has real dependencies, apply [Planning](../references/planning.md). Establish shared contracts and the verification fixture first when they block the rest. Separate independent scopes and shared writes. Implement the smallest complete slice from the entry point to the effect. Extend later slices only after the prerequisite check.
4. Apply [Review](../references/review.md) for material change risk. Check every materially changed entry point, a relevant failure, and preserved behavior at consumers. Open [Verification](../references/verification.md) when acceptance spans surfaces or risks. Read persistent results back where applicable.

Deliver the working behavior, the design decision that shapes it, and evidence at the impacted boundaries. Route coordinated rollout or dependent milestones to Project development.
