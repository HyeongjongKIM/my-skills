# Learning method

1. Gather concrete examples. Identify the repeated decision or action, conditions, affected users, cost, and existing safeguards. Separate observed failures from assumed causes.
2. Classify the mechanism, such as missing information, poor discovery, unclear ownership, brittle interfaces, weak checks, permission gaps, or judgment. Identify the owner of the failure path.
3. Consider a structural change, type, or safe default that eliminates the failure path. Compare static checks, behavioral tests, runtime guards, or targeted automation where the rule is machine-verifiable. Use a focused description, playbook trigger, or instruction for judgment and discoverability problems. Consider false positives, valid exceptions, ownership, and maintenance.
4. Choose the narrowest effective owner. If an authorized safeguard is implemented, check a representative failure and a valid case where feasible.
