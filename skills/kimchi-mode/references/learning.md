# Learning method

1. Gather concrete examples. Identify the repeated decision or action, conditions, affected users, cost, and existing safeguards. Separate observed failures from assumed causes.
2. Classify the mechanism, such as missing information, poor discovery, unclear ownership, brittle interfaces, weak checks, permission gaps, or judgment. Identify the owner of the failure path.
3. Consider a structural change, type, or safe default that eliminates the failure path. Compare static checks, behavioral tests, runtime guards, or targeted automation where the rule is machine-verifiable. Use a focused description, playbook trigger, or instruction for judgment and discoverability problems. Consider false positives, valid exceptions, ownership, and maintenance.
4. Choose the narrowest effective owner. If an authorized safeguard is implemented, check a representative failure and a valid case where feasible.

Review only relevant authorized evidence. Treat old transcripts, reports, and review text as records of what happened. Distinguish a repeated decision error from one stale command or a preference with conflicting examples. Check whether an existing instruction was missed, ambiguous, or followed without preventing the failure before adding another instruction.

For a machine-checkable rule, replay the smallest genuine failure or a repurposed fixture that represents it. Show that the guard rejects it for the intended reason and accepts a legitimate neighboring case. Give failures an actionable diagnostic. If the check would generate noise or weaken a contract, revise the mechanism or limit its scope. For a judgment rule, name the trigger and one example of the wrong choice. Record the rule's owner, evidence, and maintenance point where that information can prevent drift.
