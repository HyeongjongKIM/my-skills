# Install and use a skill in Claude Code

1. Copy a complete `skills/<name>/` folder to the target's `.claude/skills/<name>/` or your personal `~/.claude/skills/<name>/`. For example, copy `skills/kimchi-mode/` to `.claude/skills/kimchi-mode/` for a project. [Official skill locations](https://code.claude.com/docs/en/skills#choose-where-skills-load).
2. Start Claude Code in the target working directory. Inspect discoverable skills in the slash menu. If names collide, check the documented scope precedence and any qualified name the host exposes. [Name resolution](https://code.claude.com/docs/en/skills#resolve-skills-that-share-a-name).
3. Start the message with `/kimchi-mode` followed by the task. The `disable-model-invocation: true` frontmatter setting makes `kimchi-mode` a user-invoked skill. [Invocation control](https://code.claude.com/docs/en/skills#control-who-invokes-a-skill) · [Argument handling](https://code.claude.com/docs/en/skills#pass-arguments-to-skills).

## Confirm loading

Install the `kimchi-mode` folder alone. The skill explicitly opens the selected playbook and any applicable references inside its own directory. Use the actual installed path to confirm the files read. Use a separate fresh session with the same task text and omit the slash command to check that the skill stays inactive. [Supporting files](https://code.claude.com/docs/en/skills#add-supporting-files) · [Skill content lifecycle](https://code.claude.com/docs/en/skills#skill-content-lifecycle).

Target instructions load separately. Check the Project instructions setting and effective instruction chain. If a shared `AGENTS.md` needs an import, place the following line in the loaded target `CLAUDE.md` next to it, or use the actual relative path when they differ. Apply only where needed and authorized. Required packages are none. [Shared project instructions](https://code.claude.com/docs/en/memory#share-one-file-with-other-coding-tools).

```markdown CLAUDE.md
@AGENTS.md
```

The skill uses the main session by default. Host model, effort, and subagent controls depend on available capabilities and permissions. In an authorized target, observe the installed path, a playbook read, and a reference read for a triggered method. [Model settings](https://code.claude.com/docs/en/model-config), [subagents](https://code.claude.com/docs/en/sub-agents).

These steps cover local Claude Code terminal sessions. Hosted and managed environments need their own observations.
