---
name: herdr-delegation
description: Open an OpenCode pane or reduce primary-agent token use by delegating bounded, low-risk work to a verified free model. Use when explicitly invoked for Herdr delegation. Use non-interactive OpenCode for delegation when Herdr placement is unavailable.
disable-model-invocation: true
---

# Herdr Delegation

## Scope and local setup

The invoking agent remains the primary orchestrator, whether it is Codex, Claude Code, or another host agent. Keep complex analysis, architecture, planning, critical logic, final review, and acceptance verification in the primary session. Autonomously execute worthwhile delegation once this mode is requested; do not stop at suggesting it. Run trivial shell commands directly and handle small tasks directly when handoff and review would cost more than doing them.

This is an optional personal skill. Install the complete folder in the host's personal skill directory. For Codex CLI, use `~/.agents/skills/herdr-delegation/` and invoke `$herdr-delegation`; for Claude Code, use `~/.claude/skills/herdr-delegation/` and invoke `/herdr-delegation`. For other hosts, use their documented skill discovery and explicit invocation mechanism and confirm that the skill loaded. These host examples do not restrict which agent may orchestrate. It requires no kimchi-mode integration or repository-local configuration. Creating this source does not install or activate it. Keep machine paths, provider credentials, and preferred model configuration in the user's existing local OpenCode setup, outside the distributed skill.

Follow the adopting project's instructions and permissions. Invoking `$herdr-delegation` authorizes opening a sibling pane in an existing tab when the placement checks below pass. It also authorizes delegating the assigned work within the user's scope when work has been requested. New tabs retain the applicable project, host, and Herdr approval rules. Creating a workspace, branch, or worktree requires explicit authorization. Installation, global configuration changes, permission bypass, paid use, Git delivery operations, and unrelated external actions require their own authority.

## Choose placement

1. Decide whether the user wants OpenCode opened or wants work delegated. Resolve the absolute task directory, using the intended project directory for a launch-only request. For Git tasks, identify the canonical worktree root. Keep the task directory as the worker's working directory. Check availability and installed help for OpenCode.
2. Require `HERDR_ENV=1` before inspecting or controlling a Herdr session. In that environment, confirm Herdr is available and read its installed `herdr --skill` if unread. Keep `HERDR_*` intact. Never install, upgrade, or restart services as an automatic repair.
3. When Herdr is eligible, honor an explicit pane or current-tab request first. Otherwise begin with `herdr pane current --current`. Follow [Choose a split target](references/caller-recovery.md#choose-a-split-target) to validate the result or recover from a failed lookup such as `pane_not_found`. When multiple eligible panes remain, show their tab and pane IDs and ask which to use.
4. If no pane qualifies and there is no unresolved placement choice or explicit location constraint, use [Open a task tab](references/caller-recovery.md#open-a-task-tab) when permitted. If Herdr placement is unavailable, use [Run OpenCode directly](references/caller-recovery.md#run-opencode-directly) only when a non-interactive worker satisfies the delegation request. Otherwise report the blocker or follow the [manual recovery steps](references/caller-recovery.md#offer-pane-identification-or-resume-when-needed).

## Open OpenCode in Herdr

1. For a new worker, use the returned pane ID from [Split beside the target](references/caller-recovery.md#split-beside-the-target) or from the permitted task tab. For an ongoing delegation, reuse only an idle OpenCode worker in the selected tab that belongs to the same task and whose directory, model, scope, and pending work are known.
2. Confirm the new pane has an available shell prompt. On a slow shell startup or `agent_pane_busy`, use `herdr pane process-info --pane <returned-pane-id>` and bounded visible output to check that the interactive shell owns the foreground and has reached its prompt. Then launch in that same pane with `herdr agent start <unique-name> --kind opencode --pane <returned-pane-id>`. Pass arguments after `--` only when the installed OpenCode entry point supports them. Keep prompt arguments and automatic approval flags off. Confirm that OpenCode is interactive-ready and waiting for input. Use `herdr agent get` and bounded output if startup reports a timeout, a blocker, or uncertain readiness. Check the existing pane before retrying.
3. For a launch-only request, report the pane ID and input-ready state and finish. For a delegation request, authorize the worker turn before sending a brief.

## Authorize a worker turn

Before sending any task, establish the exact model from the user's local selection. Verify current provider pricing or obtain explicit confirmation that it is free for this use. Check provider authentication for the backend that will execute the task, or confirm that the provider requires none for the model. Inspect only relevant status and settings and keep credentials out of output. A model listing establishes availability. For example, installed OpenCode v2 versions may support `opencode models` and `opencode auth list`. Check installed help and current provider documentation.

Verify the model actually selected for the worker. Use a supported model flag, the verified local default, or the session model picker as appropriate. OpenCode 2.4.1 exposes `--model` for `run` and `mini`, while the full TUI uses its default or picker. Check the worker's effective permissions or runner isolation wherever the project or host requires enforcement, including filesystem, shell, and external access. If model selection, pricing, authentication, or permissions remain unresolved, keep work unsent, report the blocker, and continue feasible primary work. Never use a paid fallback or a parallel paid run.

## Choose and brief work

Delegate simple searches, bounded inventories, mechanical edits with clear rules, or extraction of relevant evidence when they reduce total primary-agent context and reasoning. Keep ambiguous changes and tightly coupled edits with the primary. Parallelize only independent units with disjoint write scopes and satisfied prerequisites; serialize units sharing files or mutable application state. Avoid nested delegation.

Give each worker a concise brief containing:

- The concrete task, target working directory, and necessary source pointers.
- Allowed files, read-only or write authority, existing changes to preserve, and prohibited actions.
- Acceptance criteria, allowed checks, and prerequisites already established.
- A request for a short summary, changed paths, relevant evidence locations, actual validation results, and blockers. No full execution transcript; no further delegation.

For example, delegate a read-only inventory of callers in named directories and request file/line references. Keep deciding the migration strategy in the primary. Delegate a mechanical wording change only after deciding the replacement and exact allowed files.

## Run the worker turn in Herdr

Check group help or command `--help` whenever syntax is uncertain. Use returned opaque IDs and unique live names, never sidebar positions or guessed pane IDs.

1. Assign the authorized brief with `herdr agent prompt <target> <brief>`. Use structured arguments or proper shell quoting. Verify that the turn starts.
2. Monitor with `herdr agent wait <target> --timeout 30000`, allowing useful independent work between waits. Retrieve a bounded response with `herdr agent read <target> --source recent-unwrapped --lines 80`. Read only relevant summaries and evidence, increasing the window narrowly if required. Confirm the requested result and check for errors even when Herdr reports `done`. If the pane view hides the result, use a supported OpenCode status or session read for this worker. On timeout or uncertain status, inspect `agent get` and the response before retrying. A free quota error is a failed turn. Try another verified free model only within the user's authorized model choices, or continue feasible primary work.
3. For a blocked approval or question, inspect it and request user input when required by the active Herdr guidance or permissions. Keep automatic approvals off. If the handoff fails repeatedly, establish whether the worker is still writing before taking over its scope.

Preserve user focus. Do not close or interrupt panes or processes belonging to others. Retain known workers for reuse within the active task; do not leave an untracked worker editing after reporting completion.

## Primary review and completion

Inspect the initial staged and unstaged state before edits, and inspect the resulting relevant diff yourself. A worker summary is a pointer to evidence, not proof. Check scope, preservation of unrelated work, correctness, and the combined outcome. Run the adopting project's permitted checks appropriate to the change yourself; review-only tasks use source evidence and do not gain permission to execute tests.

Complete when the requested outcome is satisfied, worker activity affecting the result has settled, and applicable primary review and verification have current evidence. Report material changes, delegated scope, actual checks, and remaining limitations concisely. Claim token or cost savings only with comparable usage evidence including worker usage, handoff, retries, and review; otherwise describe the strategy without a measured saving.

Operational sources: [Herdr CLI skill](https://github.com/herdrdev/herdr/blob/master/skills/herdr/SKILL.md), [OpenCode CLI](https://opencode.ai/docs/cli/), and [OpenCode configuration](https://opencode.ai/docs/config/). Prefer installed help for version-specific commands.
