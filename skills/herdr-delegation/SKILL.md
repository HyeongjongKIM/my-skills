---
name: herdr-delegation
description: Reduce primary-agent token usage by delegating bounded, low-risk work to OpenCode with a verified free model through Herdr. Use when explicitly requested in a personal local development environment with Herdr and OpenCode available, regardless of which agent orchestrates the work.
disable-model-invocation: true
---

# Herdr Delegation

## Scope and local setup

The invoking agent remains the primary orchestrator, whether it is Codex, Claude Code, or another host agent. Keep complex analysis, architecture, planning, critical logic, final review, and acceptance verification in the primary session. Autonomously execute worthwhile delegation once this mode is requested; do not stop at suggesting it. Run trivial shell commands directly and handle small tasks directly when handoff and review would cost more than doing them.

This is an optional personal skill. Install the complete folder in the host's personal skill directory. For Codex CLI, use `~/.agents/skills/herdr-delegation/` and invoke `$herdr-delegation`; for Claude Code, use `~/.claude/skills/herdr-delegation/` and invoke `/herdr-delegation`. For other hosts, use their documented skill discovery and explicit invocation mechanism and confirm that the skill loaded. These host examples do not restrict which agent may orchestrate. It requires no kimchi-mode integration or repository-local configuration. Creating this source does not install or activate it. Keep machine paths, provider credentials, and preferred model configuration in the user's existing local OpenCode setup, outside the distributed skill.

Follow the adopting project's instructions and permissions, including restrictions on delegation and checks. Invocation permits scoped delegation, not installation, global configuration changes, permission bypass, paid use, Git delivery operations, or unrelated external actions. Workers inherit these limits through their task brief; do not assume the worker host enforces the primary host's permissions.

## Establish prerequisites

1. Confirm `HERDR_ENV=1` before controlling Herdr. If absent, stop Herdr operations; explain that delegation needs a Herdr-managed caller pane and continue feasible work directly. Do not attach to or control a focused session from outside Herdr.
2. Check executable availability and installed help for `herdr` and `opencode`. Read `herdr --skill` for current operational guidance if not already read in this session; it is CLI-provided documentation, not a separately installed skill dependency. If unavailable, stop delegation. Use `herdr status` when client/server compatibility matters. Never install, upgrade, or restart services as an automatic repair.
3. Resolve the intended task directory and inspect the caller with `herdr pane current --current`. Record the returned pane ID and its effective working directory (`foreground_cwd` when available, otherwise `cwd`). Normalize both paths and compare their Git worktree roots when working in a Git repository. Subdirectories of the same worktree are eligible. For non-Git tasks, require the pane directory to be within the intended project directory, including the project directory itself.
4. If the lookup fails, the path cannot be established, or the caller belongs to another project or worktree, stop before reusing a worker or splitting a pane. Report the intended task path, the observed pane ID and path when available, and how to resume. Run or resume the primary agent from a Herdr-managed pane in the intended project, confirm that `herdr pane current --current` resolves there, then invoke delegation again. Continue feasible direct work. Avoid selecting a replacement based on UI focus or a matching directory alone.
5. Establish the exact OpenCode model from the user's local selection and current provider pricing or explicit user confirmation that it is free for this use. A model listing establishes availability, not free pricing. Confirm the worker's effective selection before sending work. Inspect only relevant settings or status; do not print credentials or dump configuration. Use installed OpenCode help and official documentation to choose supported model/session controls rather than assuming a model flag exists.
6. If the model, free status, authentication, or supported launch path cannot be established, leave delegation inactive, report the missing prerequisite, and continue directly where possible. Never silently use a paid fallback. Do not create a parallel paid run to compensate for unavailable free capacity.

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

1. Inspect agents and panes in the caller's workspace. Reuse only an idle OpenCode worker belonging to this task whose directory, model, scope, and pending work are known. Do not take over another user's agent or shell. Inspect lifecycle state and foreground process where ambiguous.
2. Otherwise inspect the validated caller's layout and use `herdr pane split --pane "$caller_pane_id" --direction right --cwd "$task_dir" --no-focus`, using the pane ID and absolute task path established above. Choose `down` if geometry makes it more usable. Read the new pane ID from the JSON response. Keep the worker in the validated caller's tab. Obtain explicit authorization before creating workspaces, worktrees, or branches.
3. At an available shell prompt, launch with `herdr agent start <unique-name> --kind opencode --pane <returned-pane-id>`. Pass native arguments after `--` only when supported by the installed OpenCode CLI. Ensure the verified free selection applies to this worker. Do not add automatic approval flags.
4. Assign work using `herdr agent prompt <target> <brief>`. Use structured tool arguments or proper shell quoting for the brief; do not interpolate untrusted text into shell commands. A successful submission alone does not establish that a turn started.
5. Monitor with `herdr agent wait <target> --timeout 30000`, allowing useful independent work between waits. Retrieve a bounded response with `herdr agent read <target> --source recent-unwrapped --lines 80`. Read only relevant summaries and evidence, increasing the window narrowly if required. Inspect `agent get` and the recent response on a timeout, stalled submission, `blocked`, or `unknown` state before retrying. Never duplicate a prompt merely because a wait timed out; settled state alone does not prove task completion.
6. For a blocked approval or question, inspect it and request user input when required by the active Herdr guidance or permissions. Do not answer an approval dialog automatically. Repeated failure of the same handoff is a reason to stop delegation and proceed directly after establishing whether the worker is still writing. Do not edit its scope concurrently.

Preserve user focus. Do not close or interrupt panes or processes belonging to others. Retain known workers for reuse within the active task; do not leave an untracked worker editing after reporting completion.

## Primary review and completion

Inspect the initial staged and unstaged state before edits, and inspect the resulting relevant diff yourself. A worker summary is a pointer to evidence, not proof. Check scope, preservation of unrelated work, correctness, and the combined outcome. Run the adopting project's permitted checks appropriate to the change yourself; review-only tasks use source evidence and do not gain permission to execute tests.

Complete when the requested outcome is satisfied, worker activity affecting the result has settled, and applicable primary review and verification have current evidence. Report material changes, delegated scope, actual checks, and remaining limitations concisely. Claim token or cost savings only with comparable usage evidence including worker usage, handoff, retries, and review; otherwise describe the strategy without a measured saving.

Operational sources: [Herdr CLI skill](https://github.com/herdrdev/herdr/blob/master/skills/herdr/SKILL.md), [OpenCode CLI](https://opencode.ai/docs/cli/), and [OpenCode configuration](https://opencode.ai/docs/config/). Prefer installed help for version-specific commands.
