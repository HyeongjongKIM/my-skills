# Maintain my-skills

## Repository scope

`my-skills` is a general-purpose repository for developing, maintaining, and distributing Agent Skills. This file guides agents maintaining the repository. The repository overview, skill catalog, and installation and usage guides start in [README.md](README.md).

Treat each `skills/<name>/` directory as an independent installation and distribution unit. Keep its runtime policies, local safeguards, and required supporting files inside that directory. Resolve runtime file references within the installed directory so the skill can run without repository-root files or other skills. Follow the adopting project's instructions and permissions when working in that project.

## Source maintenance

- Before editing, read the README, affected `SKILL.md` files, and relevant guides and references. Inspect staged and unstaged Git changes and preserve unrelated work.
- Keep English Markdown skill instructions, guides, document templates, and evaluation records. Git administration files and non-executable host invocation metadata are allowed. Keep invocation metadata in its skill directory and record evaluation observations separately from runtime policy.
- Keep configuration examples fenced with the target filename, merge location, applicability and required packages. Keep executable config, hooks, manifests, lockfiles, installers, verification scripts and example apps in adopting projects.
- Use documented public APIs and current official sources for dependency, API, configuration or uncertain support claims.
- Use supported combinations and preserve verification strength. Stop unsupported dependent work, explain the constraint and feasible options, and continue independent authorized work.
- Keep documents current and coherent. Preserve meaningful evidence and conventional filenames, and keep source attribution where required. Avoid work diaries, reference-project provenance logs, substantial unlicensed copying and choosing a distribution license on the owner's behalf.
- Keep deployment, branches, workspace names, package managers and commit scopes as target decisions. Do not create worktrees, branches, commits, remotes, pushes, rebases, pull requests, or deployments without explicit authorization.

## Write and revise skills

Apply these standards to every new or revised skill.

- Give each skill a `SKILL.md` with a name matching its directory and a bounded description of what it does and when to use it. Translate principles into instructions an agent can act on. Where needed, state the triggering condition, the action to take, exceptions, and an observable completion criterion.
- For complex decisions, include realistic cases, feasible alternatives, the criteria for choosing, and the trade-offs. For example, when changing a stored format, compare a coordinated upgrade with a phased migration. If all readers can upgrade together, a coordinated upgrade may be simpler. If versions must coexist, a phased rollout reduces coordination at the cost of maintaining compatibility until older readers are retired. Specify the observations that would establish compatibility and recovery for the chosen approach.
- Scope mandatory steps to the dependency, risk, or completion criterion they address. State when a simpler path suffices. For example, require a mixed-version compatibility check when old readers can encounter new writes, including after a rollback. For a local change to an in-memory representation, check the affected invariant.
- When drawing on an external skill, retain the useful method's decision criteria, key steps, material edge cases, and checks. Adapt them to this skill's scope, use original wording, and preserve required attribution. Reduce repetition and unnecessary steps while keeping the domain knowledge and engineering reasoning an agent needs to make sound decisions.
- Use progressive disclosure. Keep scope, shared safeguards, the main workflow, and completion criteria in `SKILL.md`. Put detailed procedures, examples, and decision tables in bundled references when they apply only to some tasks. Link each reference from the instruction that needs it and say when to read it. [Agent Skills specification](https://agentskills.io/specification#progressive-disclosure).

## Review changes

After creating or revising a skill, read through representative requests from selection to completion. Include relevant exceptions or failure paths. Before finishing, check these properties in the source.

- **Feasibility.** Trace the actions in order. Confirm that inputs, prerequisites, supported tools and permissions are identified and that the instructions say how to proceed when a material prerequisite is missing.
- **Specificity.** Confirm that an agent can tell which rules apply, choose among feasible actions, and recognize exceptions without guessing at essential steps.
- **Independence.** Read as if only the skill directory were installed. Follow runtime links and confirm that required resources and safeguards are reachable inside it.
- **Verifiability.** Match each material completion criterion to an observable result and a check capable of detecting the relevant failure. Record what document review establishes and identify any host or application observations still needed.

Review repository documents through reading and searching. Do not install dependencies, create temporary projects or Git repositories, or run formatting, linting, type checking, tests, builds, hooks, or document verification scripts here. Run host and application verification in an authorized adopting project. Report the changed scope, exclusions, unresolved decisions, and applicable verification limits.
