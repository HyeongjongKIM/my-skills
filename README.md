# my-skills

`my-skills` is a general-purpose repository for developing, maintaining, and distributing Agent Skills. Each `skills/<name>/` directory is a standalone installation and distribution unit with its own instructions and supporting files. Host guides are in `docs/`, and evaluation material is organized by skill in `evals/`. Repository maintenance guidance is in [AGENTS.md](AGENTS.md).

## Skills

| Skill | Purpose | Evaluation |
| --- | --- | --- |
| [kimchi-mode](skills/kimchi-mode/SKILL.md) | Engineering workflow for scoped changes, debugging, architecture and planning, review, and evidence-based verification | [Evaluation protocol and scenarios](evals/kimchi-mode/README.md) |
| [checkpoint-commits](skills/checkpoint-commits/SKILL.md) | Record verified local Git commits during explicitly authorized implementation, on its own or alongside an engineering skill | [Evaluation scenarios and document review](evals/checkpoint-commits/README.md) |
| [configure-eslint](skills/configure-eslint/SKILL.md) | Set up or revise ESLint for frontend, backend, and shared JavaScript or TypeScript packages | [Evaluation scenarios and document review](evals/configure-eslint/README.md) |

## Install and use a skill

Copy the complete `skills/<name>/` directory into your host's project or personal skill directory. Preserve its name and internal paths. Open the host from the target project and confirm that the intended copy is discoverable. Follow the target project's instructions and permissions.

| Host | Project skill directory | Personal skill directory | Invoke `kimchi-mode` | Invoke `configure-eslint` |
| --- | --- | --- | --- | --- |
| Codex CLI | `.agents/skills/` | `~/.agents/skills/` | `$kimchi-mode` | `$configure-eslint` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | `/kimchi-mode` | `/configure-eslint` |

`kimchi-mode` requires explicit invocation on both hosts. Start with the command above and add the task, such as “fix the cart count that resets after navigation.” See the `kimchi-mode` guides for [Codex CLI](docs/codex.md) and [Claude Code](docs/claude-code.md).

Install the complete `skills/checkpoint-commits/` folder in the appropriate skill directory above. It requires explicit invocation. In Codex CLI, pair `$kimchi-mode $checkpoint-commits` with a scoped implementation request, such as “implement the search rollout in this repository on the current branch.” In Claude Code, invoke `/checkpoint-commits` and ask it to wait for the named implementation request. Then invoke `/kimchi-mode` with that request in the same session. You can also invoke `checkpoint-commits` with an implementation request on its own. The invocation covers verified local commits for that scoped work while the agent is running. [Codex invocation](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills) · [Claude Code invocation control](https://code.claude.com/docs/en/skills#control-who-invokes-a-skill).

For ESLint setup or configuration changes, install `skills/configure-eslint/` and invoke it with a request such as “enable Promise checks for the API package and preserve tooling lint” or “add kebab-case filename checks while preserving framework routes.” [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) · [Claude Code skill discovery](https://code.claude.com/docs/en/skills#choose-where-skills-load).

## Update an installation

Check for existing copies and preserve local adaptations when updating. When switching to a different skill, confirm the new copy loads, update the target's invocation examples and references, and preserve existing work and verification records, including plans and task IDs where applicable. Retire superseded copies once their references have been updated and their owner approves.
