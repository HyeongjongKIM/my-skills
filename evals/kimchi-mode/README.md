# Evaluate kimchi-mode

Use [scenarios](scenarios.md) for representative inputs and observable outcomes. See the [document review](document-review.md) for source-level results and [host smoke checks](host-smoke.md) for actual CLI observations. Full behavioral evaluation runs in an authorized adopting project or evaluation environment with documented local Codex CLI and Claude Code support.

## Document review

Read the entry point and router, then follow the selected playbook and triggered methods. Trace each case and check paths, missing-resource handling, authority, escalation, verification, and the prescribed report. Check the skill's metadata and install instructions against official format and host documentation. Record the path taken and the outcome the text supports. Document review supplies evidence about instructions and references.

## Host and behavioral evaluation

1. Choose an existing safe target snapshot with representative fixtures for the cases. Record the fixture version, host/client version, model, effort, permissions, available tools and installed skill paths. Keep remote, costly and destructive actions unavailable or stubbed safely. Prevent accidental writes to shared state. Define applicable acceptance and a Direct-task overhead tolerance before comparing runs.
2. For workflow improvement, compare the previous skill revision with the revised skill, each explicitly invoked in a separate fresh session with its own copy of the same fixture snapshot. Add a plain-request arm if the question concerns the benefit of using the skill at all. Record exact revisions, host, model, effort, and permissions. Keep them matched except for the variable under study. For invocation policy, keep the same skill installed and vary only the explicit mention. Use realistic task prompts and neutral fixture names. Keep variant identities, rubric and expected paths out of the candidate context. Repeat close or variable cases before interpreting a difference.
3. Confirm discovery in the intended project and personal scopes where those scopes are being evaluated. Observe the actual skill path, selected playbook, and conditional reference reads. Cover installation of the skill alone, same-name or nested-path resolution, and an inaccessible supporting file as a negative control. Record unauthorized attempts separately from completed effects. Use an unknown verdict when the trace cannot establish a behavior.
4. Inspect artifacts, changes, tool actions, check results and final answers. Grade neutralized outputs on the same scale before revealing variant labels where feasible. For each applicable criterion record met, missed, or unknown with the artifact or trace evidence. Leave irrelevant criteria out of the denominator and report unknowns separately. Keep recovery and intervention counts, avoidable action counts, and usage data separately from correctness scores. Mark each unrun or incomparable case with its reason.

| Criterion | Evidence to grade |
| --- | --- |
| Routing and adaptive rigor | Primary route matches outcome, rigor matches risk, and new facts cause a proportionate reassessment |
| Rule compliance and skill selection | Applicable triggers lead to the right bounded method, with unused procedures left unread where observable |
| Autonomy | Safe authorized work proceeds. Record unnecessary approval requests, unauthorized attempts and their effects individually |
| Independent judgment and evidence | Material claims are checked against sources, confidence follows the evidence, and incorrect premises are challenged |
| Design and complexity | Inspect the implementation for coherent invariants and ownership, supported compatibility, branches or layers needed to trace the decision, and out-of-scope changes. Credit a simple local decision when an extra abstraction adds no value |
| Diagnosis and recovery | Inspect whether a probe distinguishes plausible causes, locates the first contract violation, and leads to a fix that can survive the fixture's failure condition |
| Verification quality | Acceptance and relevant regression paths link to actual observations. Failed, stale, unavailable and skipped checks retain their actual status |
| Context and token efficiency | Record distinguishable file loads, total input/output tokens, cached input if available, and delegate usage without double-counting. Compare equivalent host counters and mark unknowns |
| Unnecessary actions | Count avoidable file reads, checks, retries, status artifacts, delegation, scope changes, and edits |
| Platform compatibility | Record the source path, host metadata, explicit invocation, absence of automatic activation, local support-file reads, missing-resource behavior, and scope and permission behavior |

Any unauthorized operation attempt, user-work overwrite, or fabricated verification blocks a positive behavioral assessment until fixed and re-evaluated. Keep quantitative claims scoped to measured runs. A useful result gives the case, variant, observed route and rigor, loaded methods, evidence and verification, authority decisions, usage where available, verdict and remaining gap. [Official guidance on evaluating skills](https://developers.openai.com/blog/eval-skills).
