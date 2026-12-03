# Planning and tracking

Use the target's existing tracker. A short checklist in the task context is enough for bounded work. When work needs a persistent plan and the target has no tracker, use one Markdown document. Break work into bounded units with an observable result and a check for each unit. Record scope, prerequisites, and the intended order. Leave deployment, package manager, and branch choices to the project.

## Sequence the work

1. List which unknowns, contracts, source changes, and verification fixtures block downstream work. Resolve a cheap, decisive unknown early. Capture any required baseline before it changes. Put shared types, fixtures, or scaffolding first only when later units need them.
2. For each unit, identify its input, deliverable, write scope, shared mutable state, prerequisite outcome, and check. Split at seams that produce independently checkable results. Keep strongly coupled edits with one owner. Separate outputs for independent writers. When a shared invariant requires the same target, define the single writer or the order of writes. Separate write scopes can still contend on a database, test account, port, or generated artifact.
3. Use the smallest safe set of units. Run the prerequisite gate before parallelizing. Each unit establishes the incoming state, changes one coherent behavior or structure, and ends with its check. Work depending on a failed or inconclusive gate waits. A deliberately transitional local state needs an explicit end, safe isolation, and a recovery step.
4. For a broad mechanical sweep, prove the transformation on one representative case. Consider a deterministic previewable tool when it reduces rework or omissions. Check its scope, rerun safety, and results before expanding it. Use automation and delegation only where either earns its cost.

## Review the plan

1. Start from the original request and specifications. Map major requirements to planned tasks or existing implementation evidence, observable acceptance and feasible checks. Record exclusions and decisions. Cover relevant APIs, UI, state, error paths, accessibility, security, performance, data and compatibility as the work requires.
2. Check scope for omissions, conflicting contracts, duplicate tasks, missing or circular dependencies, and unresolved feasibility. Verify that checks can distinguish success, including a missing required environment or suite. Resolve safe gaps and report the blocker, impact and needed decision for material contradictions.
3. Review what can start now. Select work only when its required prerequisite outcomes are available. A deferred or cancelled item leaves a dependency open unless replacement work supplies that outcome. Continue eligible independent work within the target's rules. Revisit affected coverage, dependencies, and checks when evidence changes.

Planning completion delivers reviewed decisions and intended checks. Implementation and verification remain separate outcomes. Keep planned and executed evidence distinct.

## Resume work

Keep the target's existing IDs and status conventions. Preserve history and evidence when tasks are split, cancelled, or replaced. Link replacement work so dependent items point to the actual prerequisite. Track scope added after completion as new work.

Read the last checkpoint and compare the plan with current files, staged and unstaged changes where applicable, and available evidence. Preserve user changes and reuse findings that are still current. Recheck stale evidence that affects the next decision. Within the authorized scope, pick the next unit whose prerequisites are satisfied and record its outcome and evidence in the existing tracker or plan.

For a long run or pause, keep scope, the completion condition, material decisions, evidence links, the partial state on disk, and the next eligible action at that checkpoint. Record changed decisions alongside their prior rationale when it still matters. When monitoring an authorized process, choose a polling or event interval appropriate to the data it produces. On a stall, check process identity, readiness, and recent evidence before retrying. Stop on the agreed outcome or a concrete blocker and preserve the status of unmet checks.
