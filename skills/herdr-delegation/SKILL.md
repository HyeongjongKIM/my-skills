---
name: herdr-delegation
description: Reduce primary-agent token use by delegating bounded, low-risk work to OpenCode with a verified free model. Use when explicitly invoked for Herdr delegation. Choose a permitted Herdr placement or use non-interactive OpenCode when Herdr is unavailable.
disable-model-invocation: true
---

# Herdr Delegation

## Scope and local setup

The invoking agent remains the primary orchestrator, whether it is Codex, Claude Code, or another host agent. Keep complex analysis, architecture, planning, critical logic, final review, and acceptance verification in the primary session. Autonomously execute worthwhile delegation once this mode is requested; do not stop at suggesting it. Run trivial shell commands directly and handle small tasks directly when handoff and review would cost more than doing them.

This is an optional personal skill. Install the complete folder in the host's personal skill directory. For Codex CLI, use `~/.agents/skills/herdr-delegation/` and invoke `$herdr-delegation`; for Claude Code, use `~/.claude/skills/herdr-delegation/` and invoke `/herdr-delegation`. For other hosts, use their documented skill discovery and explicit invocation mechanism and confirm that the skill loaded. These host examples do not restrict which agent may orchestrate. It requires no kimchi-mode integration or repository-local configuration. Creating this source does not install or activate it. Keep machine paths, provider credentials, and preferred model configuration in the user's existing local OpenCode setup, outside the distributed skill.

Follow the adopting project's instructions and permissions, including restrictions on delegation and checks. Explicit invocation authorizes scoped delegation and lets the skill choose among execution paths that the project, host, and installed Herdr guidance permit. Honor any requirement for separate approval or an explicit topology request. Installation, global configuration changes, permission bypass, paid use, Git delivery operations, and unrelated external actions require their own authority. Carry the task limits into the worker brief and check the effective controls wherever enforcement is required.

## Establish prerequisites

1. Resolve the absolute task directory. For a Git task, identify its canonical worktree root. Use that root to compare checkouts and keep the task directory as the worker's working directory.
2. Check executable availability and installed help for OpenCode. Establish the exact model from the user's local selection and current provider pricing or explicit user confirmation that it is free for this use. Verify provider authentication or confirm that the provider requires none for that model. Inspect only relevant settings or status and keep credentials out of output. A model listing establishes availability. If the model, free status, or authentication is unresolved, leave delegation inactive and continue feasible primary work. Never use a paid fallback or a parallel paid run.
3. Check `HERDR_ENV=1` before any Herdr session inspection or control. When it is missing or has another value, skip Herdr and use [Run OpenCode directly](references/caller-recovery.md#run-opencode-directly). Otherwise check Herdr availability and read installed `herdr --skill` for current operating guidance if still unread. Use `herdr status` when checking the server or compatibility. If Herdr or its required guidance is unavailable, use the direct path. Never install, upgrade, or restart services as an automatic repair.
4. In an eligible Herdr environment, run `herdr pane current --current`. Record the returned pane ID and effective directory, using `foreground_cwd` when available and `cwd` otherwise. Normalize paths and compare Git worktree roots. Subdirectories of the same worktree are eligible. For a non-Git task, require the pane directory to be the intended project directory or inside it.
5. Use the normal caller when verified. If lookup fails, the directory is missing, or the worktree differs, follow [Caller recovery](references/caller-recovery.md) to validate an explicit or locally proven caller. If none qualifies, automatically use a fresh task tab on a verified Herdr server when the active rules permit it. If Herdr control or tab creation is unavailable or requires additional approval, use the direct OpenCode path. Select the first eligible path without asking the user to choose a mode. If no path is eligible, report the specific blocker and continue feasible primary work.

## Choose and brief work

Delegate simple searches, bounded inventories, mechanical edits with clear rules, or extraction of relevant evidence when they reduce total primary-agent context and reasoning. Keep ambiguous changes and tightly coupled edits with the primary. Parallelize only independent units with disjoint write scopes and satisfied prerequisites; serialize units sharing files or mutable application state. Avoid nested delegation.

Give each worker a concise brief containing:

- The concrete task, target working directory, and necessary source pointers.
- Allowed files, read-only or write authority, existing changes to preserve, and prohibited actions.
- Acceptance criteria, allowed checks, and prerequisites already established.
- A request for a short summary, changed paths, relevant evidence locations, actual validation results, and blockers. No full execution transcript; no further delegation.

For example, delegate a read-only inventory of callers in named directories and request file/line references. Keep deciding the migration strategy in the primary. Delegate a mechanical wording change only after deciding the replacement and exact allowed files.

## Operate Herdr

Check group help or command `--help` whenever syntax is uncertain. Use returned opaque IDs and unique live names, never sidebar positions or guessed pane IDs.

1. With a validated caller, inspect agents and panes in its workspace. Reuse only an idle OpenCode worker in the caller's tab that belongs to this task and whose directory, model, scope, and pending work are known. Inspect lifecycle state and the foreground process where ambiguous.
2. For a new worker with a validated caller, inspect `herdr pane layout --pane "$caller_pane_id"` and use `herdr pane split --pane "$caller_pane_id" --direction right --cwd "$task_dir" --no-focus`. Choose `down` if geometry makes it more usable. Read `.result.pane.pane_id` and verify that the new pane belongs to the caller's tab. For an allowed independent task tab, use only the root pane returned by the creation command in [Caller recovery](references/caller-recovery.md#open-a-task-tab). Obtain explicit authorization before creating workspaces, worktrees, or branches.
3. At the available shell prompt, launch with `herdr agent start <unique-name> --kind opencode --pane <returned-pane-id>`. Pass native arguments after `--` only when supported by that OpenCode entry point. If the interactive CLI has no model flag, use the verified local default or its supported session model picker. For example, OpenCode 2.4.1 exposes `--model` for `run` and `mini`, while the full TUI uses its local default or model picker. Confirm the running worker's model in its own UI or status before sending work. Check effective controls for the assigned scope and keep automatic approval flags off.
4. Assign work using `herdr agent prompt <target> <brief>`. Use structured tool arguments or proper shell quoting for the brief; do not interpolate untrusted text into shell commands. A successful submission alone does not establish that a turn started.
5. Monitor with `herdr agent wait <target> --timeout 30000`, allowing useful independent work between waits. Retrieve a bounded response with `herdr agent read <target> --source recent-unwrapped --lines 80`. Read only relevant summaries and evidence, increasing the window narrowly if required. Inspect `agent get` and the recent response on a timeout, stalled submission, `blocked`, or `unknown` state before retrying. Never duplicate a prompt merely because a wait timed out; settled state alone does not prove task completion.
6. For a blocked approval or question, inspect it and request user input when required by the active Herdr guidance or permissions. Do not answer an approval dialog automatically. Repeated failure of the same handoff is a reason to stop delegation and proceed directly after establishing whether the worker is still writing. Do not edit its scope concurrently.

Preserve user focus. Do not close or interrupt panes or processes belonging to others. Retain known workers for reuse within the active task; do not leave an untracked worker editing after reporting completion.

## Primary review and completion

Inspect the initial staged and unstaged state before edits, and inspect the resulting relevant diff yourself. A worker summary is a pointer to evidence, not proof. Check scope, preservation of unrelated work, correctness, and the combined outcome. Run the adopting project's permitted checks appropriate to the change yourself; review-only tasks use source evidence and do not gain permission to execute tests.

Complete when the requested outcome is satisfied, worker activity affecting the result has settled, and applicable primary review and verification have current evidence. Report material changes, delegated scope, actual checks, and remaining limitations concisely. Claim token or cost savings only with comparable usage evidence including worker usage, handoff, retries, and review; otherwise describe the strategy without a measured saving.

Operational sources: [Herdr CLI skill](https://github.com/herdrdev/herdr/blob/master/skills/herdr/SKILL.md), [OpenCode CLI](https://opencode.ai/docs/cli/), and [OpenCode configuration](https://opencode.ai/docs/config/). Prefer installed help for version-specific commands.
