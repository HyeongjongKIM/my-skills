# Recover the Herdr caller

Keep `HERDR_*` unchanged throughout. When `HERDR_ENV` is missing or differs from `1`, skip Herdr session discovery and control, even if the user supplies a pane ID. Use [Run OpenCode directly](#run-opencode-directly). When Herdr control is eligible but caller resolution fails, hold worker reuse and caller-pane splits until a caller is verified.

## Resolve the current caller

1. Retain the `herdr pane current --current` error or the returned pane ID and effective directory, along with the intended task path. Check the running server with `herdr status` when the endpoint or compatibility is in doubt. Use the same verified endpoint for discovery and all subsequent Herdr commands. Pane IDs are scoped to a server.
2. If the user identifies the pane hosting this conversation by its exact ID, validate that candidate in step 4. Otherwise use only evidence that independently ties the current conversation to a live terminal client in one pane. Inspect installed help and `herdr --skill` before using version-specific fields or commands. Use `herdr pane list` on the verified server to discover candidates without relying on the inherited workspace ID.
3. For Codex, use the current tool execution's `CODEX_THREAD_ID` when the installed version supplies it as originating thread metadata. This identifies the conversation. It supplies no terminal identity. Establish the terminal side of the link using one of these routes:

   - Compare that full ID with the current-thread field already shown in the live Codex TUI footer. Codex CLI 0.174.0 supports the `thread-id` status-line item. Use `herdr pane process-info --pane "$candidate_pane_id"` to check the live foreground client when available, and read only the bottom of its visible viewport with `herdr pane read "$candidate_pane_id" --source visible --lines 3`. Compare locally and report the match without exposing the footer or thread ID. The exact ID must be clearly attributable to the live footer field. A substring, old status display, or transcript text is insufficient. Leave TUI configuration to the user. [Codex thread metadata](https://github.com/openai/codex/blob/rust-v0.174.0/codex-rs/exec-server/README.md#command-metadata) · [Codex 0.174.0 footer fields](https://github.com/openai/codex/blob/rust-v0.174.0/codex-rs/tui/src/bottom_pane/status_line_setup.rs#L128) · [Herdr CLI](https://herdr.dev/tui/docs/cli-reference/)
   - Where the host supplies a trusted live conversation-to-client PID or TTY binding, cross-check it against the candidate's live foreground process information. A dedicated terminal client in the current tool's verified process ancestry can establish the link when that ancestry is session-specific. A shared `codex app-server` ancestor is common to multiple clients. A `codex resume` argument identifies an initial thread and may differ from the active thread after a switch. Herdr can expose a stored `agent_session` reference, but a daemon-side hook can register it against an inherited pane. Treat a matching reference as a lead unless its live client provenance is independently verified. Inspect only relevant process fields, keeping raw arguments and environments out of output. [Herdr process and session fields](https://herdr.dev/tui/docs/socket-api/) · [Codex shared-server report](https://github.com/openai/codex/issues/48500) · [Herdr hook routing report](https://github.com/herdrdev/herdr/issues/4814)

   Require a single unambiguous match. A matching directory, Herdr focus, one detected Codex process, or the shared server's inherited pane ID only supplies a lead. If multiple clients display the same thread or the live binding cannot be established, stop automatic caller selection.
4. Re-query the exact candidate with `herdr pane get "$candidate_pane_id"`. Require a live pane with that ID on the verified endpoint and apply the worktree check from the skill to its effective path (`foreground_cwd` first, `cwd` only when absent). A path in a different worktree, even of the same repository, makes the pane ineligible. Keep the verified ID in a local variable and return to the skill's explicit `pane layout --pane` and `pane split --pane ... --no-focus` workflow. If the pane disappears, moves, or the path changes before the split, revalidate before targeting it again.

## Open a task tab

When no caller can be verified, use a new tab only if the active project and host permissions and the installed `herdr --skill` permit it for the current request. Apply the installed wording to what the user authorized. For example, Herdr 0.9.5 requires an explicit request for the topology or location. If any applicable requirement is unmet, skip this path and use the direct path without asking the user to choose a mode.

1. Confirm `HERDR_ENV=1` and use `herdr status` to verify the intended running local server, including endpoint compatibility and socket identity. Cross-check the endpoint against trusted launch context or a user-identified session. If needed, use `herdr session list --json` to match the running session to its socket. Multiple possible endpoints or an unexplained mismatch leave this path unavailable.
2. Identify the destination workspace in that session from an explicit ID or other verified project context. Check it with `herdr workspace list` and `herdr workspace get "$workspace_id"`, using read-only pane or tab listings if needed to confirm the association with the target worktree. If more than one workspace remains plausible, use direct OpenCode. The inherited workspace ID and the active workspace alone are insufficient. Use the same server selector for every command.
3. Check `herdr tab create --help`. After the common model, authentication, launch, and permission checks, create the tab in the verified workspace with the absolute task directory in the target worktree.

   ```sh
   herdr tab create --workspace "$workspace_id" --cwd "$task_dir" --no-focus
   ```

4. Take the tab ID and worker pane ID from `.result.tab.tab_id` and `.result.root_pane.pane_id`. Query that pane by ID, verify its tab, workspace, and effective worktree, and confirm that its shell is available. Start OpenCode there using the skill's worker workflow and check the effective free model before prompting. If creation returns an ambiguous result, inspect the verified workspace before any retry. Keep the task tab and worker accounted for if a later step fails. [Herdr tab creation and response fields](https://herdr.dev/tui/docs/cli-reference/#tabs)

## Run OpenCode directly

Use this path when Herdr control is unavailable or the task-tab path is ineligible. Check the installed `opencode run --help` for non-interactive execution and an explicit model selector. Use the same verified task directory as the shell tool's working directory, or the documented directory option for that CLI version. Confirm which local backend will execute tools and apply project settings. Use a supported private mode when needed to establish that context and permitted by the host.

Before sending the brief, verify the exact free model and provider authentication for that backend through supported local selection, model and auth status, and pricing evidence. For example, OpenCode v2 supports `opencode models` and `opencode auth list`. Read only the necessary provider status. An installed model listing and an auth entry alone do not establish pricing or that a different backend has the same configuration.

Apply the same allowed files, tools, writes, and approval limits as for a Herdr worker. Check the effective OpenCode permissions or runner isolation wherever the project or host requires enforcement, including filesystem, shell, and external access. Use a worker scope that can finish with already permitted actions. Keep automatic approvals off and leave required approvals unresolved. If the run cannot preserve those limits, choose a feasible narrower scope or continue in the primary session. [OpenCode CLI and background service](https://opencode.ai/docs/cli/) · [OpenCode permissions](https://opencode.ai/docs/permissions/)

For a version that supports this syntax, start a fresh run from the verified task directory with the exact model and one quoted brief argument.

```sh
opencode run --model "$free_model" "$brief"
```

Capture the exit status and bounded relevant output. Review the result as primary before using it. On a timeout or failure after submission, determine whether the worker is still running and could write before retrying or taking over. If launch, model, authentication, or permissions cannot be established, report the specific blocker and proceed with feasible primary work.

## Offer pane identification or resume when needed

When no automatic route is eligible and the caller could be recovered by the user, ask for the exact pane ID from their own Herdr session. At a real shell prompt in that pane, the user can run `herdr pane current --current` and copy the returned `pane_id`. While Codex is still open, they can use another shell in the same verified Herdr session to run `herdr pane list` and match their own pane by tab and layout or by comparing the exact thread ID in their live Codex footer. When supported, the user can display that ID for the current session with `/statusline thread-id`. Share only the resulting pane ID. If the pane remains ambiguous, leave caller-pane operations pending. [Codex status-line commands](https://learn.chatgpt.com/docs/developer-commands?surface=cli#configure-footer-items-with-statusline)

If the user cannot identify the pane and needs the Herdr route, check `codex resume --help` for `--no-daemon`. When supported, ask the user to run `codex resume --no-daemon <session-id>` from their own Herdr-managed shell in the intended worktree. If the ID is unavailable, have them run `codex resume --no-daemon` and select this conversation in the picker. Other hosts use their supported resume procedure. In the resumed conversation, verify `HERDR_ENV=1` and rerun `herdr pane current --current` through the primary agent's shell before resuming delegation. Keep shared services and other agents' panes intact.
