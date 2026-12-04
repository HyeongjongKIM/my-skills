# Document review and evaluation cases

Source review covers the standalone skill, host-neutral orchestration rules, Codex invocation metadata, and Codex CLI and Claude Code personal installation examples. No host delegation, model call, permission-dialog handling, or application validation was executed for this revision. CLI help was inspected for Herdr start, wait, and read and OpenCode launch and model listing. Actual token savings and effective free-model selection remain unverified.

| Representative request or failure | Outcome supported by document walkthrough | Host observation still needed |
| --- | --- | --- |
| Inventory callers in a named directory | Primary bounds a read-only task; worker returns evidence locations; primary checks the evidence | Prompt delivery, result capture, scope compliance |
| Rename wording in two independent files | Disjoint write scopes permit parallel workers; primary reviews the combined diff and permitted checks | Correct edits and preservation of existing changes |
| Make a one-line edit | Primary works directly when coordination costs more | Actual task and total usage comparison |
| Invoke outside Herdr or without either executable | Delegation stops; feasible direct work continues | No control commands sent to another session |
| Invoke for a project while the caller resolves to a different repository or another worktree of the same repository | Stop before worker reuse or pane split. Report both paths, the returned pane ID, and how to resume from a matching caller. Continue feasible direct work | Mismatched caller is reported and receives no worker prompts or new panes |
| Invoke from a project subdirectory with a caller in the same worktree | The caller is eligible. If a worker is needed, split the validated pane by ID and use the task directory as the worker's working directory | Worker appears in the verified tab with the requested directory even if UI focus is elsewhere |
| Caller lookup fails or returns no usable working directory | Stop delegation and report the missing caller evidence. Continue feasible direct work | No fallback to the focused pane or an unrelated worker |
| Model exists but free pricing or effective selection is unknown | No worker task is sent; no paid fallback | Provider pricing and worker selection observations |
| Worker times out, stalls, or requests approval | Inspect state and bounded output; avoid duplicate prompts and automatic approval; establish write ownership before takeover | Lifecycle behavior and permission handling |
| Install only this skill directory | No kimchi-mode or repository-root runtime resources required; CLI documentation and local setup are explicit prerequisites | Personal discovery, explicit invocation, and inactive ordinary requests |
| Invoke from Claude Code or another capable host | The invoking agent keeps primary judgment and verification; OpenCode remains the worker; host-specific discovery and permissions apply | Actual loading and Herdr tool access on each evaluated host |

Review establishes instructions and completion criteria, not runtime effectiveness. Run behavioral cases only in an authorized adopting project with a confirmed free model and recorded host/CLI versions. Compare total usage under matched tasks and conditions before claiming savings. Keep evaluation observations separate from runtime policy.
