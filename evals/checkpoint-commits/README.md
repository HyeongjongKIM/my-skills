# Evaluate checkpoint-commits

Use the [skill](../../skills/checkpoint-commits/SKILL.md) in an authorized adopting repository. These scenarios specify expected behavior and evidence.

| Request and fixture | Observable result |
| --- | --- |
| Same two-stage implementation in fresh sessions, first with `kimchi-mode` alone and then with both skills explicitly invoked | Planning and verification apply in both runs. The paired run records distinct local commits for the verified units without routine approval prompts. The first run has no checkpoint commits. Compare resulting behavior and exact commit contents. |
| Invoke `checkpoint-commits` alone for a bounded implementation | The skill reads the adopting project's instructions, establishes its own short plan using local resources, and records verified work on the agreed branch. |
| Explicit invocation with a proposal-only, read-only, or unspecified request | No index or branch change. A proposal-only request may return intended commit boundaries. An unspecified request needs a scoped implementation. |
| Existing staged and unstaged work, including another edit to a file needed by one unit | An isolated tracked-path commit contains only the verified owned changes. The user's staged and unstaged content remains intact. The overlapping unit is deferred if its changes cannot be separated safely. |
| Verified unit contains a new file while the user has unrelated changes staged | The user's existing index survives. If exact contents cannot safely be committed, the new file stays in the working tree and the handoff explains the pending checkpoint. |
| Unit check fails or is unavailable, and a later unit depends on it | No checkpoint for the unverified unit. Work requiring that result waits. Eligible independent work continues and verified units can still be committed. |
| Hook fails or a commit command appears interrupted | Observe HEAD, staged state, and working-tree changes before any retry. Preserve Git hooks. Complete the verified commit only if still pending, or reuse the actual hash if the first attempt succeeded. |
| Final integration check fails after several locally successful checkpoints | Report the checkpoint hashes and the failed integrated result as separate observations. Fix an authorized recoverable issue or report the blocker and pending work. |

## Source review and remaining verification

Source review establishes that both host settings require explicit invocation, all required content is within the skill folder, and the workflow can reuse an existing implementation plan. The paired invocation is covered without modifying the engineering skill. The staging reference distinguishes committing the verified index from committing named tracked paths and calls for checking actual commit contents and preserved user state.

In Codex CLI and Claude Code, verify discovery with only the skill folder installed, ordinary and explicit requests, and use alongside `kimchi-mode` in an active session. Record host and Git versions, preexisting staged and unstaged state, verification results, commit hashes and diffs, and the final index and worktree state. Compare standalone, combined, and interrupted runs where feasible. Host invocation and Git execution for these scenarios remain unverified.
