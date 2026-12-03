# my-skills

A collection of independently installable Agent Skills. Each folder under `skills/` contains a skill's instructions and supporting files. Host guides live in `docs/`, and evaluation material is organized by skill in `evals/`.

## Skills

| Skill | Purpose | Evaluation |
| --- | --- | --- |
| [kimchi-mode](skills/kimchi-mode/SKILL.md) | Engineering workflow for scoped changes, debugging, architecture and planning, review, and evidence-based verification | [Evaluation protocol and scenarios](evals/kimchi-mode/README.md) |

## Install a skill

Copy the complete `skills/<name>/` folder into the project or personal skill root for your host. Keep the folder name and its internal paths. Open the host from the target project and confirm that the intended copy is discoverable. Follow the target project's instructions and permissions.

| Host | Project root | Personal root | Explicit invocation |
| --- | --- | --- | --- |
| [Codex CLI](docs/codex.md) | `.agents/skills/` | `~/.agents/skills/` | `$kimchi-mode` |
| [Claude Code](docs/claude-code.md) | `.claude/skills/` | `~/.claude/skills/` | `/kimchi-mode` |

`kimchi-mode` uses explicit invocation on both hosts. Start with `$kimchi-mode` in Codex CLI or `/kimchi-mode` in Claude Code and add the task, such as “fix the cart count that resets after navigation.”

## Update an installation

Check for existing copies and preserve local adaptations when updating. When migrating a previous engineering workflow installation, install `kimchi-mode`, update the target's local invocation examples and references, and keep existing plans, task IDs, and verification evidence. Retire superseded copies once their references have been updated and their owner approves.

To add a skill to this repository, follow the [maintenance instructions](AGENTS.md) and bundle its runtime resources under its own skill folder.
