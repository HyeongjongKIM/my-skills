# Planning and tracking

Use the target's existing tracker. A short checklist in the task context is enough for bounded work. When work needs a persistent plan and the target has no tracker, use one Markdown document. Break work into bounded units with an observable result and a check for each unit. Record scope, prerequisites, and the intended order. Leave deployment, package manager, and branch choices to the project.

## Review the plan

1. Start from the original request and specifications. Map major requirements to planned tasks or existing implementation evidence, observable acceptance and feasible checks. Record exclusions and decisions. Cover relevant APIs, UI, state, error paths, accessibility, security, performance, data and compatibility as the work requires.
2. Check scope for omissions, conflicting contracts, duplicate tasks, missing or circular dependencies, and unresolved feasibility. Verify that checks can distinguish success, including a missing required environment or suite. Resolve safe gaps and report the blocker, impact and needed decision for material contradictions.
3. Review what can start now. Select work only when its required prerequisite outcomes are available. A deferred or cancelled item leaves a dependency open unless replacement work supplies that outcome. Continue eligible independent work within the target's rules. Revisit affected coverage, dependencies, and checks when evidence changes.

Planning completion delivers reviewed decisions and intended checks. Implementation and verification remain separate outcomes. Keep planned and executed evidence distinct.

## Resume work

Keep the target's existing IDs and status conventions. Preserve history and evidence when tasks are split, cancelled, or replaced. Link replacement work so dependent items point to the actual prerequisite. Track scope added after completion as new work.

Read the last checkpoint and compare the plan with current files, staged and unstaged changes where applicable, and available evidence. Preserve user changes and reuse findings that are still current. Recheck stale evidence that affects the next decision. Within the authorized scope, pick the next unit whose prerequisites are satisfied and record its outcome and evidence in the existing tracker or plan.
