# Proposed personal engineering harness

Adopt the harness per project. Use the target's active instructions as the default entry, retain the existing playbook directory as the dispatcher and procedure bundle, and keep the three skills independently installable. The primary agent owns the full task, from intent to completion evidence. A named orchestration skill can wait until evaluation shows a recurring need for explicit invocation that the target instructions cannot serve.

This is a design proposal. Existing files and current behavior are described in the [baseline analysis](baseline-analysis.md). The [workflow design decisions](workflow-design-decisions.md) explain the tradeoffs. Implementation requires design approval.

## Responsibilities and dependencies

| Layer | Proposed owner | Contract and dependencies |
| --- | --- | --- |
| Orchestrator | Primary agent following the target's active project instructions | Establish requested outcome, authorized actions, acceptance and relevant target constraints. Handle obvious Direct work in place. Open the dispatcher for other work, manage execution and reassess new evidence. Own the final verification and status. |
| Task Router and Adaptive Rigor | `playbooks/README.md`, copied or merged into an accessible target procedure location | Select primary route and rigor independently. Open one playbook and the relevant gate section when needed, or use the lightweight route in the index. Consume applicable instructions and actual project state. |
| Persistent rules | `skills/configure-agent-instructions/references/workflow.md` and its target `AGENTS.md` template | The guide is the source for working policy. The template carries actionable essentials and resolved procedure pointers. After adoption, the target active instructions own behavior. The target does not require the installed setup skill or its source guide to apply those rules. |
| Engineering principles | One conditional `playbooks/engineering-principles.md` | Decision guidance and examples. Open the relevant section when a tradeoff warrants it. Keep permissions and mandatory behavior in active rules and gate criteria. |
| Execution and verification | Selected playbook and `playbooks/gates.md` plus target commands and artifact owners | The playbook owns task-specific sequencing. Gates own common adequacy, evidence freshness and completion. The target's tooling document or README owns commands. Existing task records own results and history. |
| Model Router and hosts | Existing efficiency section, `references/model-routing.md`, `docs/harness/codex.md` and `docs/harness/claude-code.md` | The efficiency policy decides when model, effort or delegation is worth considering. The adapter documents controls and discovery. Retain the active configuration when unavailable or unauthorized. Host policy and actual tools govern execution. |
| Skills | Existing folders under `skills/` | Optional methods with their own entry and completion boundaries. Project instructions setup, project tooling setup, and implementation planning stay separate. Each method bundles required references and templates. An absent optional skill leaves the playbook's own bounded procedure available. |
| Learning and evaluation | Existing working rules for prevention, target checks and evidence, and the evaluation guide | Recurring failure evidence informs a proposal to change the owning layer. Evaluation measures behavior outside the active instruction path. [Migration and evaluation](migration-and-evaluation.md) |

Keep the root `AGENTS.md` dedicated to maintaining the source. The root README remains human-facing navigation and adoption. Preserve playbook filenames, skill-local references and templates, and the two adapter guides. Add a conditional principles reference, one shared investigation/review procedure, and evaluation material outside runtime discovery when implementing the design. A standalone `core/` tree would add dependency edges and places to resolve ownership. A global top-level `templates/` directory would make independent skill distribution harder. Arbitrary Markdown paths are read by explicit instruction. Native discovery is documented separately below.

## Entry and routing

Early in the request, identify the deliverable, scope and permission from the user's words and the actual target state. An analysis-only or planning-only request authorizes that outcome. Choose the route by the desired result and the rigor by its failure cost. Use the primary route for the current deliverable. If an authorized fix needs diagnosis, run diagnosis as part of the fix. When a read-only investigation uncovers a viable change, retain the findings and wait for implementation authorization. Keep distinct outcomes in coherent slices.

| Task type | Route and typical outcome |
| --- | --- |
| Quick change | Direct path in the entry. Inspect relevant entry point and constraints, make the bounded change, run the smallest meaningful check, report. |
| Investigation | Investigation procedure. Trace evidence, distinguish hypotheses and limits, deliver an explanation and a discriminating next observation where needed. |
| Technical evaluation | Investigation procedure with criteria and constraints agreed or derived from the request. Compare credible options using official sources or a bounded experiment. State the recommendation and what could change it. |
| Code review | Investigation procedure with a read-only diff and contract review variant. Order findings by impact and cite locations and reproduction or reasoning. Report remaining coverage gaps and respect the review scope. |
| Feature development | Existing feature playbook. Deliver new behavior with relevant contract and regression evidence. |
| Bug fix | Existing bug playbook. Establish expected and actual behavior, investigate cause, fix within scope, and verify regression. |
| Refactoring | Existing refactoring playbook. Demonstrate preservation of observable behavior and a concrete structural improvement. Deliberate behavior changes need authorized scope and re-routing. |
| Performance optimization | Performance section of the closest change playbook, usually bug fix for a regression or refactoring for contract-preserving improvement. Require a comparable baseline and post-change measurement for improvement claims. Use investigation when the intended outcome is diagnosis or when the baseline is unavailable. |
| Prototype | A bounded experiment in the investigation/evaluation procedure. Define the decision and observable result first. Keep the experiment separate from production and confirm any promotion is within scope. |
| Project development | Existing project playbook. Plan and sequence verifiable work with explicit dependencies when the task warrants it. Planning-only requests stop at the reviewed plan. |

Setup requests can invoke the relevant existing skill directly. Routine implementation does not trigger setup. Skill selection follows the requested result and known constraints, with native invocation when available. Each loaded method must have a concrete question or action to resolve.

Reassess route and rigor if reproduction changes the expected behavior, the change reaches a new contract, an assumption fails, the requested outcome changes, or required evidence becomes unavailable. Preserve still-valid observations. Recompute only affected acceptance, approvals and verification. Use a scoped investigation and an observable next step when intent or cause is too uncertain to select a safe implementation. Ask only when the unresolved decision materially changes scope or risk.

## Adaptive Rigor

Assess scope, uncertainty, affected users and consumers, reversibility, security/data integrity, operational exposure and the ability to verify. A one-line permission change can be Rigorous. A mechanical rename with reliable caller coverage can be Structured. Rigor sets procedure depth and carries no permission to expand scope.

| Level | Entry criteria | Actions and completion evidence |
| --- | --- | --- |
| Direct | Clear, local, reversible change or bounded question with a reliable observation | Resolve scope and relevant constraints, check the diff or claim against the request, run one focused check when applicable plus any target-required check, report briefly. A working checklist can stay in the session. |
| Structured | Coupled or multi-step change, ordinary feature or meaningful uncertainty with manageable failure cost | Use the selected playbook. Define observable acceptance, affected contracts, a short plan and checks. Verify affected behavior and integration boundaries. Keep evidence in existing tracking when available. |
| Rigorous | High blast radius, security or data integrity impact, hard rollback, cross-boundary migration, substantial uncertainty or costly verification mistakes | Review design and failure modes, establish a baseline and relevant safeguards, define verifiable steps and recovery conditions, and review acceptance and evidence in a distinct pass. Use independent review only when the material risk and available authorization justify the extra work. |

Escalate before the next affected action when established assumptions change, evidence contradicts the plan, or risk increases. Reduce optional ceremony when investigation narrows the risk and target requirements are still satisfied. Use existing tasks and checkpoints for work that must survive a session. Preserve stable IDs, prerequisite outcomes and verified history. The same agent can perform a distinct evidence pass without claiming independent review.

Model routing starts from the current session's effective capabilities. Retain the current model for routine work when it can complete and verify the task reliably. Consider supported effort or model changes for sustained reasoning, specialist tool requirements or repeated failures after reassessing the premise. Weigh the cost of a switch against retries, lost context and integration. If switching or delegation is unavailable, narrow or sequence the work in the current session and state any real verification limit. A Rigorous task can still be a single-agent task with strong checks. [Existing efficiency policy](../../skills/configure-agent-instructions/references/workflow.md#agent-efficiency-and-model-routing)

## Engineering principles

The proposed reference gives each principle a decision test and boundary. Treat the examples as patterns that depend on the actual project.

| Principle and purpose | When and how to apply | Good example | Poor example and limit |
| --- | --- | --- | --- |
| Evidence First. Reduce unsupported decisions. | For a material claim, identify the observation that would change the decision and use the strongest feasible evidence. | Reproduce duplicate submissions and inspect the stored result. | Assuming the cause from a familiar stack trace. Label remaining uncertainty when the environment is inaccessible. |
| Understand Before Change. Preserve contracts. | Before editing, trace the normal entry, ownership, callers and nearest existing checks. | Identify API consumers before changing an error type. | Editing the first matching function. Bound the investigation to relevant paths. |
| First Principles Thinking. Expose inherited assumptions. | When a design no longer fits, restate required invariants and compare plausible designs against them. | Compare ownership of retries at the worker and queue boundaries. | Redesigning an established contract for style. Preserve compatibility unless a contract change is authorized. |
| Simplicity First. Minimize maintenance. | Prefer the smallest coherent design that handles real inputs and failure paths. | Reuse the existing parser and add one explicit case. | Introduce a framework for a single stable call. A needed abstraction can earn its place through a demonstrated invariant or reduction in recurring complexity. |
| Data Before Logic. Make state and ownership explicit. | When state or branches multiply, identify canonical data, owner and transitions before writing control flow. | Represent pending and completed as distinct domain states. | Add several flags with contradictory combinations. A single stable predicate can stay plain. |
| Subtract Before Add. Reduce unnecessary behavior and paths. | Check whether removing dead work or obsolete indirection solves the problem first. | Remove obsolete duplicate reads after checking consumers. | Delete compatibility handling for an active client. Keep supported behavior and safe migration paths. |
| Root Cause Analysis. Correct the failure mechanism. | For ambiguous or recurring defects, design an observation that distinguishes candidate causes. | Trace retry state to the first duplicate write. | Catch every error and suppress it. A scoped mitigation can be useful when explicitly authorized and reported with the remaining risk. |
| Scope Discipline. Protect user intent and prior work. | Choose the smallest authorized deliverable and preserve unrelated edits. | Record an unrelated defect for separate work. | Expand a CSS fix to a style-system migration. Include necessary in-scope supporting changes. |
| Boundary Discipline. Keep responsibilities legible. | At external inputs, adapters and shared state boundaries, define validation, ownership and failure handling. | Parse external payloads before passing domain data downstream. | Repeat transport validation through every helper. Recheck at trust boundaries and where the threat model requires it. |
| Reader Load. Keep behavior easy to trace. | Review layering, hidden state, naming and duplicated policies. | Keep one owner for a rule and link to it from the procedure. | Split a single obvious operation across a stack of wrappers. Keep separation that genuinely protects a contract. |
| Behavioral Testing. Prove the user-visible contract. | For assertions, ask whether a behavioral regression fails and a purely internal reshape still passes. | Assert the final command result and written file. | Assert the order of private helper calls. Unit tests remain useful for exposed contracts and isolated invariants. |
| Proportional Rigor. Spend effort where risk warrants it. | Assess impact, uncertainty and evidence cost before escalating procedure. | Use one browser check for a local style fix and a recovery rehearsal for a data migration. | Create phases and review panels for a label change. Honor mandatory target verification at every level. |
| Structural Learning. Prevent the same failure. | On repeat evidence or a high-impact foreseeable recurrence, choose the lowest-maintenance reliable guard. | Enforce a single state owner and prove the previous invalid write fails. | Paste the same warning into every playbook. Keep guidance for decisions that resist reliable automation. |

## Execution rules

The active instructions make common safeguards binding. The dispatcher and selected playbook apply the triggered method, and the gates define adequate evidence. Recommendations can be skipped when their concrete benefit is absent. Any project-mandated check remains required.

| Level | Trigger | Action and exit condition |
| --- | --- | --- |
| Required | Complex bug with uncertain cause | Establish the symptom and a distinguishing observation before choosing a causal fix. Exit diagnosis with a supported mechanism or explicit uncertainty and a scoped blocker or mitigation decision. |
| Required | Change crosses multiple module boundaries or changes a contract | Review ownership, callers, failure and compatibility paths, and affected tests before editing that boundary. Exit with a clear contract and any material decision resolved. |
| Required | Performance improvement is the stated outcome | Capture pre-change and post-change measurements under comparable versions, workload and environment. Report variability and artifact or command. If comparison is infeasible, keep improvement unverified. |
| Required | Repeated failures share a premise | State the premise and test or replace it before attempting another fix derived from it. Exit with evidence that changes the next action or a specific test limitation. |
| Required | Dependency, tool/framework configuration, external API change or uncertain support | Consult current official version-appropriate sources, confirm applicable compatibility and security constraints, and stop unsupported dependent work with concrete alternatives. Use `configure-project-tooling` for authorized supported tooling adoption and retain its bundled policy. |
| Required | UI behavior or appearance changes | Use the actual browser or matching runtime where available and authorized. Drive the affected interaction or viewport and capture an observable result. Report any narrower fallback and its coverage limit. |
| Required | Implementation or other deliverable reaches handoff | Compare actual output with requested scope and acceptance. Run relevant and target-required checks, reconcile stale results, and assign status using the completion criteria. |
| Required | Repeated agent mistake with material impact | Identify the recurrence and its owner, evaluate a structural guard, and record the decision in the existing issue/task or handoff. Obtain approval for changes to global rules or skills. |
| Conditional method | Explicit phased planning or dependency-heavy work | Use `plan-implementation` when available for bounded, verifiable units. The output is a plan. Execution follows the selected playbook and the user's authorized scope. |
| Conditional method | Request changes persistent project instructions or tooling | Use `configure-agent-instructions` or `configure-project-tooling` for its declared purpose. Apply only in the target and only for authorized adoption. |
| Recommended | Consequential design choice, independent review need, or large tool output | First bound the alternatives or narrow tool reads. Use a cheap isolated experiment or authorized delegate when the separate result is worth the cost. Exit with a reviewed decision or reduced evidence. |

## Autonomy

Proceed with reading, bounded research, authorized local edits, ordinary implementation decisions, local checks and reversible experiments without routine approval. State material assumptions and act on a safe reversible default when one exists.

Ask before material scope expansion, architectural or stack changes beyond the agreed decision, breaking compatibility, costs, external writes or effects, and destructive or hard-to-reverse operations. Commit, push, PR creation, worktree creation and deployment each require explicit request or applicable standing authorization. Authorization for one does not imply the others. A routing decision, an unattended request, and an available tool grant no additional authority.

Stop the affected action for data loss risk, an overwrite of user changes, a security policy violation, evidence manipulation, or a missing mandatory prerequisite. Preserve the current state, explain the impact and feasible alternatives, and continue independent authorized work. Resolve the exact prerequisite or approval before resuming affected execution. Host restrictions and target instructions still apply.

## Response and evidence

Use the five labels for consequential technical claims when the evidence level affects a decision. Keep ordinary sentences natural. Attach a source, run or precise limitation to each material judgment.

| Label | Meaning | Example |
| --- | --- | --- |
| Observed | Directly read or inspected source, logs, documentation or a concrete artifact | The inspected handler calls the retry queue twice on the error branch. |
| Measured | A check, reproduction or measurement actually executed and yielded the stated result | The original reproduction produced two writes before the change and one after under the same setup. |
| Inferred | A conclusion drawn from named observations or measurements | The duplicate dispatch likely explains the stored duplicate because both traces use the same idempotency key. |
| Hypothesis | An explanation or prediction that still needs a discriminating check | A stale cache may explain the timing-dependent failure. |
| Unknown | Insufficient evidence to decide | Behavior in the inaccessible production configuration remains unknown. |

Exercise independent judgment. Check the user's premise against available evidence, distinguish a preference from a technical claim, explain the consequences of material disagreement, and revise the conclusion when the evidence changes. A supported local observation can justify a bounded conclusion. An unavailable run cannot justify confidence in runtime behavior.

At completion, report actual changes or findings, important decisions and evidence, checks run and their outcomes, material assumptions, remaining risks and any required checks that failed, were not run, or no longer apply to the final state. Short tasks can use a sentence or a few bullets. Use COMPLETED when requested acceptance and required checks have evidence, PARTIAL when some deliverable or evidence is missing, and BLOCKED when a material constraint prevents meaningful progress toward the requested outcome. Scope the status to the requested deliverable. A completed analysis has its own evidence and conveys no implementation status.

## Verification and feedback

Select the check that exercises the claim. Use existing required checks and the smallest useful additional evidence. Prefer the real path and distinguish passed, failed, not run and inconclusive results. Retain the command or interaction, relevant environment and revision or diff, outcome, and the artifact reference where it adds value.

| Claim | Suitable evidence |
| --- | --- |
| Consistency and statically enforced invariants | Applicable static analysis, type checks and narrowly scoped compiler results. |
| Local behavior or regression | A unit or regression test over the public behavior, preferably a failing-then-passing reproduction for a defect. |
| Contract across components or effects on state | Integration tests or a runtime check with representative inputs, actual outputs and relevant persisted effects. |
| UI behavior or layout | Matching browser or runtime with the meaningful viewport, state, interaction and visible result. Screenshots are supporting evidence and do not show interaction by themselves. |
| Performance | Before/after workload, environment, repetitions as needed for variability, and the metric with artifact or command. |
| High-risk change | Combine relevant checks, rehearse recovery where feasible and inspect the result against original acceptance. |

Reuse only evidence whose relevant code, dependencies, configuration and environment still apply. When a tool is unavailable, record the check, cause, feasible substitute and what remains unverified. A project can keep launch, readiness, representative journeys, evidence and cleanup in its existing README or tooling/runbook. Introduce a project-local verification skill later only for a repeated workflow whose documented recipe has been run against the real target. The first harness release needs no generic Runtime Verification skill.

On recurring failure, compare examples and identify the common mechanism. Prefer an existing safeguard or architecture/type rule, lint or static analysis, behavioral tests, runtime checks, or targeted automation where a structural guard fits. Adjust skill descriptions or playbook triggers when routing caused the issue. Use narrow project instructions for judgment that needs prose. Consider false positives, burden and upgrade cost. Prove the guard catches a representative failure and permits valid behavior in the authorized target. Keep scope and approval explicit, especially for persistent global instructions or skills.

## Host loading and installation

This baseline targets local Codex CLI and local Claude Code. Verify the actual client, permissions, provider and working directory at adoption. Treat IDE, desktop, cloud, managed and custom surfaces as separate support claims.

| Surface | Documented discovery and controls | Adoption behavior |
| --- | --- | --- |
| Codex | At startup Codex builds a chain from its global instruction file and from the project root down to the starting directory. It selects at most one file per directory, preferring `AGENTS.override.md` ahead of `AGENTS.md` and optional fallback names. The project instruction scan has a configurable byte limit. Repository skills use `.agents/skills/`, user skills use `~/.agents/skills/`, and `$skill-name` allows explicit selection. Skill metadata can guide selection before the full body loads. [Instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md) · [Skills](https://learn.chatgpt.com/docs/build-skills) | Merge the entry into the effective target instructions and preserve any override. Where an override masks shared rules, resolve an explicit read from the active file. Install selected complete skill folders at the intended scope. Reopen or refresh as documented and confirm discovery from the actual task directory. |
| Claude Code | The local project skill root is `.claude/skills/` and the local personal root is `~/.claude/skills/`. Use `/skill-name` for explicit invocation. Skill descriptions normally guide selection before the body is loaded. Current versions can load `AGENTS.md` directly under documented conditions. An applicable `CLAUDE.md`, `CLAUDE.local.md`, version or project-instruction setting can change that behavior. [Memory and imports](https://code.claude.com/docs/en/memory) · [Skills](https://code.claude.com/docs/en/skills) | Use a single shared rule owner. Use an explicit import in the active `CLAUDE.md` when direct loading is unavailable or masked and imports are supported. Preserve existing Claude-specific instructions. Confirm load via the host's context diagnostics and actual behavior. |
| Models and delegation | Both hosts offer documented model controls in supported surfaces. Account policy and available tool schemas determine model, effort, and delegation. Agent settings apply to that agent. [Codex configuration](https://learn.chatgpt.com/docs/config-file/config-reference) · [Codex subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) · [Claude model configuration](https://code.claude.com/docs/en/model-config) · [Claude subagents](https://code.claude.com/docs/en/sub-agents) | Keep current settings by default. Consider session controls where supported and authorized, and report a session capability gap when it matters. Keep one primary agent. Delegate a bounded read-only question or disjoint edit only when permission, tools and expected value are established. Give it paths, constraints and an evidence target. The primary agent reviews and verifies the result. Prose alone cannot enforce read-only access. |

For a standalone skill, copy one complete folder to the appropriate skill root, or use the documented Codex installer for an accessible revision. Invoke that skill explicitly. For the integrated harness, merge the short entry and essential rules into the active target instruction chain, copy the procedure bundle with relative links intact or merge it into an existing procedure owner, and resolve actual local paths. Install additional methods selectively. Link the active instructions, available skills, procedures and real verification commands from the target README. Check name collisions and preserve local adaptations during updates. Keep the integration usable after setup skills are removed. [Existing install and update policy](../../README.md#use-from-another-project) · [Official Codex skill installer](https://github.com/openai/skills/blob/main/skills/.system/skill-installer/SKILL.md)

For Claude Code sessions that need an import, merge the following line into the loaded target `CLAUDE.md` next to the shared target `AGENTS.md`. Use the actual relative path if they differ. Keep existing project and Claude-specific rules. This applies where the installed client supports project imports. Required packages: none. [Import documentation](https://code.claude.com/docs/en/memory#share-one-file-with-other-coding-tools)

```markdown
@AGENTS.md
```

## Context flow

```mermaid
flowchart TD
    A[Host loads active project instructions and skill metadata] --> B[Primary agent identifies outcome and authority]
    B --> C{Clear local task with low risk}
    C -->|Yes| D[Direct path]
    C -->|Other work| E[Read router and choose rigor]
    E --> F[Read selected procedure and relevant gate section]
    F --> G[Load only necessary methods and target evidence]
    D --> H[Execute within scope and verify]
    G --> H
    H --> I{New scope, risk, or evidence}
    I -->|Reassess affected work| E
    I -->|Acceptance assessed| J[Report evidence and status]
```

Read the project context needed for the route, starting from relevant documents and entry points. Playbooks, principles and linked references require an explicit read. The Claude import above eagerly loads shared instructions, so it should point only to the short owner. Avoid importing the procedure bundle through host instruction files. Open a selected gate section and one relevant method only when the task needs them. Keep verification output bounded and inspect more when a summary cannot support the claim.

On interruption or compaction, carry forward scope, authorization, the current route and rigor, decisions, changed state, evidence and the next eligible action. Recover from the existing checkpoint and Git changes when applicable. Avoid reloading unrelated files or repeating checks whose evidence still applies. If the dispatcher path is unavailable, handle work that target rules and available evidence support. Report the gap and stop dependent actions when a required procedure or prerequisite cannot be recovered.
