# Choose a Herdr placement

## Choose a split target

Use the same eligible Herdr endpoint for discovery, revalidation, and launch. Check `herdr status` if the endpoint or compatibility is uncertain. Pane IDs are scoped to that server.

Use `foreground_cwd` when available and `cwd` otherwise. Resolve the pane and task directories to canonical Git worktree roots with `git -C "$directory" rev-parse --show-toplevel` and compare the roots. Sibling worktrees of the same repository have different roots. For a non-Git task, require a usable directory within the known project directory, including the project directory itself.

1. **Explicit pane ID.** Query `herdr pane get "$target_pane_id"`. Require a live result for that ID with an eligible directory. If it is missing or in a different worktree, report the problem and ask for a valid target before proceeding with the requested placement.
2. **“In the current tab.”** Read `herdr api snapshot`. Get Herdr's active tab from `.result.snapshot.focused_tab_id`, then filter `.result.snapshot.panes` by that `tab_id` and the task worktree. Use the tab field only as the scope of the user's request. The focused pane and inherited IDs do not select a split target. If the active tab cannot be read or has no matching pane, report the issue and keep the requested placement pending. [Herdr session snapshot](https://herdr.dev/tui/docs/socket-api/)
3. **No placement specified.** Use the result of `herdr pane current --current` if the pane has an eligible directory. If the lookup fails or yields an unusable or different worktree, inspect all live panes on the same running server with `herdr pane list` and retain those in the task worktree. Do not restrict discovery to the inherited workspace. If the server is unavailable, use the skill's fallback rules.

When a search yields one eligible pane, use it as the split anchor. Codex thread IDs, process ownership, and TUI footer inspection are unnecessary for that placement. When more than one pane qualifies, show the candidates' tab and pane IDs and wait for the user's choice before opening a pane or sending work. Keep discovery and disambiguation read-only. If an unconstrained search finds no matching pane, use the skill's fallback rules. [Herdr pane discovery](https://herdr.dev/tui/docs/cli-reference/)

## Split beside the target

Record the expected tab ID when choosing the target. Immediately before splitting, run `herdr pane get "$target_pane_id"` and `herdr pane layout --pane "$target_pane_id"`. Require the same live pane in the expected tab with an eligible effective directory. For a current-tab request, refresh the snapshot and confirm that the expected tab is still active. If the target moved, vanished, or no longer qualifies, repeat selection in the requested scope before mutating anything.

```sh
herdr pane split --pane "$target_pane_id" --direction right --cwd "$task_dir" --no-focus
```

Read the new worker ID from `.result.pane.pane_id`. Verify its tab and effective directory before starting OpenCode in the new pane. If the split response is inconclusive, inspect the expected tab before retrying so a queued or successful split does not produce a duplicate. Leave the anchor pane and its occupant untouched. [Herdr split targeting and response](https://herdr.dev/tui/docs/cli-reference/)

## Open a task tab

When no split target qualifies and the skill permits this fallback, use a new tab only if the project, host, and installed `herdr --skill` allow it for the current request. Apply the installed wording to what the user authorized. For example, Herdr 0.9.5 requires an explicit request for the topology or location.

1. Use `herdr status` to verify the intended running local server, including endpoint compatibility and socket identity. Cross-check with trusted launch context or a user-identified session. If needed, use `herdr session list --json` to match the running session to its socket. An unexplained mismatch makes this path unavailable.
2. Identify a single destination workspace in that session from an explicit ID or verified project context. Check `herdr workspace list` and `herdr workspace get "$workspace_id"`. Use pane or tab listings if needed to confirm the association with the task worktree. Inherited or active workspace IDs alone do not establish this association.
3. Check `herdr tab create --help` and create the tab with the absolute task directory.

   ```sh
   herdr tab create --workspace "$workspace_id" --cwd "$task_dir" --no-focus
   ```

4. Take the tab ID and worker pane ID from `.result.tab.tab_id` and `.result.root_pane.pane_id`. Query that pane by ID and verify its tab, workspace, and directory before using the skill's launch procedure. If creation returns an ambiguous result, inspect the verified workspace before any retry. [Herdr tab creation and response fields](https://herdr.dev/tui/docs/cli-reference/#tabs)

## Run OpenCode directly

Use this path for delegation when Herdr placement is unavailable. Check `opencode run --help` for non-interactive execution and an explicit model selector. Use the verified task directory as the shell tool's working directory or pass the documented directory option. Confirm which local backend will execute tools and apply project settings. Use a supported private mode when needed and permitted.

Apply [Authorize a worker turn](../SKILL.md#authorize-a-worker-turn) to that backend. Use a scope that can finish with already permitted actions. Keep automatic approvals off. For a version that supports this syntax, start a fresh run from the task directory with the verified model and one quoted brief argument. [OpenCode CLI and background service](https://opencode.ai/docs/cli/) · [OpenCode permissions](https://opencode.ai/docs/permissions/)

```sh
opencode run --model "$free_model" "$brief"
```

Capture the exit status and bounded relevant output. Review the result as primary before using it. On a timeout or failure after submission, determine whether the worker is still running and could write before retrying or taking over. If launch, model, authentication, or permissions cannot be established, report the specific blocker and proceed with feasible primary work.

## Offer pane identification or resume when needed

When no automatic route can provide the requested pane, ask for a target pane ID if the user can identify one. At a shell prompt in that pane, they can run `herdr pane current --current` and copy the returned `pane_id`. They can also run `herdr pane list` in another shell in the same Herdr session and identify the pane by tab and layout.

If the user cannot identify the pane and needs the Herdr route, check `codex resume --help` for `--no-daemon`. When supported, ask the user to run `codex resume --no-daemon <session-id>` from their own Herdr-managed shell in the intended worktree. If the ID is unavailable, have them run `codex resume --no-daemon` and select this conversation in the picker. Other hosts use their supported resume procedure. In the resumed conversation, verify `HERDR_ENV=1` and rerun `herdr pane current --current` through the primary agent's shell before resuming delegation. Keep shared services and other agents' panes intact.
