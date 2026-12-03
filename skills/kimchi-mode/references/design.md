# Design method

## Describe the change before coding

1. Trace a real input from the public entry point to its output and durable effects. Identify readers, writers, invalidations, external contracts, and the dominant access patterns. Include existing records and compatibility windows when they constrain the design.
2. Sketch the core types, function inputs and outputs, module boundaries, and the authority for each fact. For stateful work, write the initial and terminal states, legal events, allowed transitions, and the effects each transition owns. Ask what happens if an event is missing, duplicated, late, concurrent, or delivered after cancellation. For a local change inside a settled model, reuse its types and spell out only the affected invariant.
3. Parse raw input where it enters the trusted model. Convert transport or framework values into domain values there. Put validation at each real trust boundary, including reads from storage where old or malformed records are possible. Derive types from authoritative schemas where practical. In typed code, narrow external values before using them, check every variant, and strengthen a type when callers otherwise need unsupported assertions. Keep transport, persistence, and scheduling effects in adapters when a pure domain operation gives you a clear testable boundary.

| Signal | Candidate and trade-off |
| --- | --- |
| Several flags encode one phase or admit impossible combinations | Use an enum or discriminated union, with data attached to the variant that owns it. Use explicit transitions or a state machine when the legality or effect of an event depends on the current state. Keep independent facts independent. |
| Multiple locations choose behavior from the same stable key | Consider a table or registry with a defined fallback or exhaustive coverage. Keep a clear local conditional when ordering, precedence, or one exceptional case is the actual rule. |
| Multiple events update related fields that must change together | Centralize transitions in the owning operation or a reducer. Derive values that can be computed from authoritative state. Keep an explicit cache only with a need and an invalidation rule. |
| Callers can swap same-shaped values with different meanings | Use named parameters or distinct domain types. Add validated wrappers or brands when misuse can cross a boundary. Prefer a total type and exhaustive handling over assertions or unchecked casts. |
| The representation fights its common reads or writes | Consider a keyed index for lookups, a queue for ordered work, or an authoritative collection with derived views. Account for rebuild, update, and memory costs when adding an index. |

## Compare and choose

Start with removal, reuse, or extension. Sketch the design you would choose if the new requirement had always existed, then identify the smallest path from the current system. Compare at least two feasible shapes when the choice materially affects a contract, state ownership, or future migration. Compare who owns state, what callers must know, invalid states, failure recovery, migration cost, and how to check each option. Eliminate designs that violate a hard requirement. Capture the chosen shape, the decisive trade-off, and what evidence would change the choice. An established local pattern with a single viable shape needs only a brief rationale.

For a contested or unfamiliar design, isolate the uncertainty and use the [Prototype playbook](../playbooks/prototype.md) for comparable probes where source evidence cannot decide. Compare options against the same rubric and data. With authorized independent candidates, give them the same brief and independent output scopes. Choose one coherent base, integrate only compatible improvements, and verify the combined result.

## Design for interruption and compatibility

- Identify genuinely shared write targets. Split independent facts into separately owned records or outputs and combine them at the reader when possible. For a shared invariant, enforce ordering with an appropriate transaction, conditional write, lock, or single writer. A lock requires ownership and stale-lock recovery. Check the interleaving the mechanism prevents.
- For retriable operations, read current state and apply the remaining difference. Identify the interruption points between durable writes and external effects. Use a stable operation identity, atomic commit, or durable record and reconciliation where those effects require it. Check duplicate, stale, and interrupted attempts. When an external effect cannot safely be repeated, define how to resolve an ambiguous outcome before retrying.
- For an internal API with fully controlled callers, migrate them together and remove the obsolete path after checking direct and indirect usage. For supported external consumers or mixed deployed versions, design compatibility, migration order, and retirement evidence. Check old data, restart or replay, and rollback before the relevant release boundary.

Finish with scenarios for success, rejection or recovery, and preservation. Use the [Review method](review.md) for material risks that cross the changed modules.
