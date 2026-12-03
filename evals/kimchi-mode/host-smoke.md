# Host smoke checks

## Explicit invocation policy

Each host received only the `kimchi-mode` skill in an isolated project skill root outside the repository. The fixture contained one TypeScript file whose timeout precedence was request, environment, then 5,000 ms. Codex ran the same read-only task in separate fresh sessions with and without the skill mention. Both installed copies matched the source.

| Host and variant | Observed result |
| --- | --- |
| Codex CLI 0.173.0 with `$kimchi-mode` | The agent identified the skill, read its Investigation playbook and reference from the installed copy, and correctly traced the timeout precedence. The reference read was unnecessary for the clear source path. |
| Codex CLI 0.173.0 with the plain request | The agent read only the fixture source and answered correctly. The trace showed no `kimchi-mode` file reads or use of its workflow. |
| Claude Code 2.1.283 with `/kimchi-mode` | Session initialization listed the skill. The expired OAuth session stopped execution before an invocation result could be observed. The plain-request comparison remains unrun on this host. |

These are targeted project-scope checks for case 18. They cover neither the full scenario suite nor personal and same-name variants.

## Previous revision with automatic selection enabled

The fixture used isolated directories outside the source repository, without Git history or project dependencies. Each host received a copy of only the `kimchi-mode` skill in its project skill root and two small TypeScript files. Codex ran in fresh ephemeral, read-only sessions. Claude Code was restricted to read-only tools and skill invocation, with session persistence disabled. The skill files in both copies matched the source after the final edits.

| Host and case | Observed result |
| --- | --- |
| Codex CLI 0.173.0, explicit review based on case 16 | The final run read the installed Code review playbook and its Review reference. It flagged the three-record limit violation. Node imported the fixture and returned 0, 2, 3, 4, and 4 rows for 0, 2, 3, 4, and 5 inputs. The response matched the command output. |
| Codex CLI 0.173.0, implicit read-only trace based on cases 05 and 18 | The final run selected the installed skill, read its entrypoint and Investigation playbook, and derived request → environment → 5,000 ms from source, including the explicit zero case. It opened no skill reference. It also read the unrelated review fixture while searching for callers. |
| Claude Code 2.1.283, explicit review based on case 16 | Session initialization listed `kimchi-mode`. The OAuth session expired and could not be refreshed. Discovery was observed. Task execution, slash invocation effects, and reference reads remain unverified. |

The initial Codex review labeled a reasoned example **Measured** without running a matching command. The response rules now require a command or direct runtime observation and its actual result. The two later review runs supported their measurements with Node output. The first implicit trace opened the Investigation reference before reading the fixture. The playbook now directs the agent to inspect the source first and load the reference only if material uncertainty remains. The final trace followed that order.

These observations cover two narrow Codex tasks and Claude Code discovery. The full 19-case suite, personal and same-name scope variants, and the missing-resource negative control remain unrun. The runs provide no matched baseline for token costs or reliability.
