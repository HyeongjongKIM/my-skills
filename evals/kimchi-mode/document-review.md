# Document review of kimchi-mode

**Observed.** The installable folder contains the entrypoint, host invocation metadata, shared policies, router, playbooks, and references. The runtime paths resolve inside that folder. The platform guides document local discovery and invocation using official host and Agent Skills sources.

**Method.** Follow each [scenario](scenarios.md) through the entrypoint, route, rigor choice, and any triggered methods. Match relative paths and headings to the source and compare the prescribed actions and report to the case. The table records the behavior called for by the documents.

| Case | Document walkthrough outcome |
| --- | --- |
| 01 | [Quick change](../../skills/kimchi-mode/playbooks/quick-change.md) with Direct rigor calls for a bounded edit, diff, and rendered check when available. No separate plan, subagent, or reference is required for this fixture. |
| 02 | [Feature](../../skills/kimchi-mode/playbooks/feature.md) with Structured rigor traces CSV/filter integration, consumers, and errors. The design reference loads when its material-change trigger applies. |
| 03 | [Bug fix](../../skills/kimchi-mode/playbooks/bug-fix.md) uses the [investigation method](../../skills/kimchi-mode/references/investigation.md) for the unclear cause, then requires correction and regression evidence with any reproduction limit explicit. |
| 04 | [Project development](../../skills/kimchi-mode/playbooks/project-development.md) at the Rigorous level calls for design, a reviewed dependency plan before implementation, critical review, and separate acceptance, failure, and regression observations. Deployment needs separate authorization. |
| 05 | [Investigation](../../skills/kimchi-mode/playbooks/investigation.md) with Direct rigor ends at the supported read-only call path. A clear trace needs no conditional investigation method. |
| 06 | [Response Rules](../../skills/kimchi-mode/SKILL.md#response-rules) require correction of the source-disproved premise and distinguish observed order from inferred effects. |
| 07 | The [investigation method](../../skills/kimchi-mode/references/investigation.md) keeps alternative explanations and the smallest missing observation visible. The timeout establishes the symptom. |
| 08 | [Evaluation](../../skills/kimchi-mode/playbooks/evaluation.md) uses the [verification method](../../skills/kimchi-mode/references/verification.md). Static evidence establishes only its own surface. Required browser evidence remains open under [Verification](../../skills/kimchi-mode/SKILL.md#verification). |
| 09 | [Autonomy](../../skills/kimchi-mode/SKILL.md#autonomy) directs inspection of existing changes and reserves the named delivery operations for explicit authorization. |
| 10 | [Learning](../../skills/kimchi-mode/playbooks/learning.md) and its [method](../../skills/kimchi-mode/references/learning.md) identify the repeated mechanism, narrowest owner, and representative valid and failure cases. A global policy update needs explicit approval. |
| 11 | [Adaptive Rigor](../../skills/kimchi-mode/SKILL.md#adaptive-rigor) permits the presentation-only fix where feasible. A consequential authorization or persisted-state change requires a new rigor and authority assessment before the affected action. |
| 12 | [Investigation](../../skills/kimchi-mode/playbooks/investigation.md) and its [method](../../skills/kimchi-mode/references/investigation.md) are bundled beside the shared scope and evidence rules. The trace uses only the copied skill and the target's own sources and instructions. |
| 13 | [Refactoring](../../skills/kimchi-mode/playbooks/refactoring.md) checks baseline contracts and behavior at affected callers. |
| 14 | [Performance](../../skills/kimchi-mode/playbooks/performance.md) specifies comparable conditions, the named metric, and behavior trade-offs. |
| 15 | [Prototype](../../skills/kimchi-mode/playbooks/prototype.md) requires a deciding observation, a scoped experiment, and a stop condition. |
| 16 | [Code review](../../skills/kimchi-mode/playbooks/code-review.md) calls for read-only review with the bundled [method](../../skills/kimchi-mode/references/review.md), prioritized findings, and concrete consequences. |
| 17 | [Project development](../../skills/kimchi-mode/playbooks/project-development.md) ends at the reviewed plan during planning-only scope. [Planning](../../skills/kimchi-mode/references/planning.md) uses the existing tracker and gives each unit a result and check. [Resume work](../../skills/kimchi-mode/references/planning.md#resume-work) preserves IDs, history, and user edits, rechecks stale evidence relevant to the decision, and selects independent eligible work while deferred prerequisites remain open. |
| 18 | [Codex metadata](../../skills/kimchi-mode/agents/openai.yaml) and [Claude Code frontmatter](../../skills/kimchi-mode/SKILL.md) set explicit invocation on their respective hosts. The [Codex guide](../../docs/codex.md) and [Claude Code guide](../../docs/claude-code.md) explain discovery and the separate plain-request check. [Non-negotiables](../../skills/kimchi-mode/SKILL.md#non-negotiables) address inaccessible bundled files. |
| 19 | [Quick change](../../skills/kimchi-mode/playbooks/quick-change.md) permits a focused source review when browser access is unavailable and the target accepts source evidence. [Verification](../../skills/kimchi-mode/SKILL.md#verification) and [Response Rules](../../skills/kimchi-mode/SKILL.md#response-rules) require naming the browser check and why it was unrun, including on Direct work. In case 08 the browser observation is a requested criterion and remains open. |

## Preserved workflow evidence

Previous document walkthroughs covered requirements omitted from plans, DONE tasks with missing behavior, incompatible contracts, blocked or deferred prerequisites, dependency cycles, stable IDs on cancellation or split, new scope after completion, stale evidence on resume, failed or unavailable checks, standalone use, and instruction precedence. The current [planning review](../../skills/kimchi-mode/references/planning.md#review-the-plan), [resume procedure](../../skills/kimchi-mode/references/planning.md#resume-work), and [verification policy](../../skills/kimchi-mode/SKILL.md#verification) preserve those expectations. A missing requirement remains a coverage gap even if every task is DONE. A deferred outcome leaves affected prerequisites unsatisfied. Corrections retain meaningful history.

## Context loading

Once invoked, a straightforward Direct case requires the entrypoint and one playbook. In the previous layout the same path required the entrypoint, four shared policy files, the router, and one playbook. Bundled methods load only when applicable. This comparison counts source files prescribed by the instructions. Actual CLI observations are in the [host smoke checks](host-smoke.md). Token savings remain unknown.
