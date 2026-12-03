# my-skills

`my-skills` is a general-purpose repository for developing, maintaining, and distributing Agent Skills. Each `skills/<name>/` directory is a standalone installation and distribution unit with its own instructions and supporting files. Host guides are in `docs/`, and evaluation material is organized by skill in `evals/`. Repository maintenance guidance is in [AGENTS.md](AGENTS.md).

## Skills

| Skill | Purpose | Evaluation |
| --- | --- | --- |
| [kimchi-mode](skills/kimchi-mode/SKILL.md) | Engineering workflow for scoped changes, debugging, architecture and planning, review, and evidence-based verification | [Evaluation protocol and scenarios](evals/kimchi-mode/README.md) |

## Install and use a skill

Copy the complete `skills/<name>/` directory into your host's project or personal skill directory. Preserve its name and internal paths. Open the host from the target project and use the host guide to confirm that the intended copy is discoverable. Follow the target project's instructions and permissions.

| Host guide | Project skill directory | Personal skill directory | Invoke `kimchi-mode` |
| --- | --- | --- | --- |
| [Codex CLI](docs/codex.md) | `.agents/skills/` | `~/.agents/skills/` | `$kimchi-mode` |
| [Claude Code](docs/claude-code.md) | `.claude/skills/` | `~/.claude/skills/` | `/kimchi-mode` |

`kimchi-mode` requires explicit invocation on both hosts. Start with the command above and add the task, such as “fix the cart count that resets after navigation.”

## Update an installation

Check for existing copies and preserve local adaptations when updating. When switching to a different skill, confirm the new copy loads, update the target's invocation examples and references, and preserve existing work and verification records, including plans and task IDs where applicable. Retire superseded copies once their references have been updated and their owner approves.
