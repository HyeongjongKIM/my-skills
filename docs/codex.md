# Install and use a skill in Codex CLI

1. Copy a complete `skills/<name>/` folder to the target's `.agents/skills/<name>/` or your personal `~/.agents/skills/<name>/`. For example, copy `skills/kimchi-mode/` to `.agents/skills/kimchi-mode/` for a project.
2. Start Codex in the target working directory. In a repository, Codex scans `.agents/skills/` from that directory up to the Git root and has additional user, admin, and system scopes. Multiple same-name copies can appear. Confirm the intended path in `/skills`. Restart Codex if updates are missing. [Official discovery and installation](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills).
3. Mention `$kimchi-mode` followed by the task or select it via `/skills`. The bundled `agents/openai.yaml` sets `policy.allow_implicit_invocation: false`, so ordinary requests leave `kimchi-mode` inactive. Keep the metadata with the installed folder. [Official invocation guide](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills) · [Invocation policy](https://learn.chatgpt.com/docs/build-skills#optional-metadata).

A GitHub-accessible revision can also be installed with the official `$skill-installer`. Specify the repository, revision, selected `skills/<name>` path, and intended destination. Check collisions and preserve local adaptations. [Official installer instructions](https://github.com/openai/skills/blob/main/skills/.system/skill-installer/SKILL.md).

## Confirm loading

Install the `kimchi-mode` folder alone. When invoked, it opens the selected playbook and any applicable methods from that same folder through normal file reads. In an authorized target, observe the installed path, a playbook read, and a conditional reference read on a task that triggers one. Use a separate fresh session with the same task text and omit the mention to check that the skill stays inactive. [Agent Skills format and file references](https://agentskills.io/specification#file-references).

Codex loads the target's instruction chain separately. Check the actual working directory, `AGENTS.override.md`, configured fallbacks, and documented precedence if project guidance appears missing. Model settings, permissions, and subagents depend on documented capabilities of the running host. [Project instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [CLI commands](https://learn.chatgpt.com/docs/developer-commands), [subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents).

These steps cover local Codex CLI. Other clients or managed environments need their own observations.
