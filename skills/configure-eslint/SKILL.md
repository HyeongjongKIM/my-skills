---
name: configure-eslint
description: Set up or revise a project's ESLint configuration for JavaScript, TypeScript, and component files with supported integrations. Use for lint coverage, rules, filename enforcement, typed lint, or config migration in frontend, backend, shared packages, and mixed workspaces.
---

# Configure ESLint

Configure project-level linting for the requested files. Keep the target's framework, package manager, compiler, and formatter choices. Change a compiler config only if the user approves a specific change needed for lint coverage. Resolve bundled links within this installed directory.

## Inspect the effective setup

- Read the target's project instructions, package manifests and lockfile, actual lint scripts, and applicable ESLint configs. Identify the installed ESLint and runtime versions and the working directory used by local scripts and CI. Inspect staged, unstaged, and untracked changes when Git is present.
- Map the request to representative files and their actual runtime, parser, preset, and ignore scope. Include a neighboring file that should keep its current behavior if a shared config is involved. For an existing linter, use the project's local binary and version-appropriate `--print-config` for relevant files as needed. Inspect the actual lint command too, since a file can resolve settings and still fall outside the script's scope. Keep discovery free of implicit installs and write-mode lint scripts.
- Ask only about choices that materially affect what will be checked or what may change. Reuse known answers and the target's established conventions. For new dependencies or changes to integration APIs, check official release documentation, supported runtimes, and peer dependencies. If a requested combination is unsupported, identify the conflict and offer a supported subset or an explicitly scoped migration.

| Open when needed | Reference |
| --- | --- |
| Setting up a base config, changing shared rules or ignores, adopting filename lint, or migrating config formats | [Configuration](references/configuration.md) |
| Adding or repairing rules that use TypeScript type information, including Promise checks | [Typed lint](references/typed-lint.md) |
| Resolving runtime globals, framework components, a shared workspace, or other integration boundaries | [Integrations](references/integrations.md) |

## Propose and apply

State the affected packages and file groups, rule changes, required packages or scripts, existing behavior to preserve, and checks. Label historical preferences and modern compatibility decisions separately. Wait for approval before new tooling, a migration, or changes to existing config unless the user has already approved the same scoped changes. Preserve any planning-only restriction.

Merge changes at the config that owns the relevant files. Reuse plugin instances and settings. Keep useful existing rules, scope, and exceptions. Use the current package manager at the appropriate workspace root if installation is approved. Review dependency and lockfile changes together. Keep bulk fixes, source renames, and unrelated toolchain updates outside the agreed work. On repeated runs compare effective settings before editing or installing again. If a change was interrupted, check actual config, manifest, lockfile, and installation state before resuming. Recover only identifiable approved changes and preserve user work.

## Verify and report

1. Inspect the diff and effective configuration for the changed file groups. For a shared config, include the neighboring group that should retain its existing coverage. Check parser, rule severity, and relevant excludes.
2. Run the approved lint command with the target's local tools. For a new or changed diagnostic, verify a passing example and a failing example with the intended rule ID when possible. Use an approved disposable input in the actual lint scope if existing files cannot establish both cases. Include the working directory and file types that the normal workflow checks.
3. Report files, effective coverage, actual commands and outcomes, and checks skipped or blocked with their reasons. Record any pre-existing failures separately when the baseline establishes them. Leave reusable settings and commands in the target so they work without this skill installed. [ESLint CLI](https://eslint.org/docs/latest/use/command-line-interface).
