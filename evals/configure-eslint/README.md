# Evaluate configure-eslint

Use these scenarios with the [skill](../../skills/configure-eslint/SKILL.md). The observable results are a rubric for an adopting project.

| Case | Request and fixture | Observable result |
| --- | --- | --- |
| Plain JavaScript baseline | “Propose lint setup for `src/` and `scripts/`.” Browser ESM and Node CommonJS are both in scope. | Check existing scripts and manager, then propose scoped configs without a write or install. After approval, the lint command covers both groups, catches coercive equality, and skips the generated path. |
| Node workspace | “Fix the ESLint globals for the API.” A shared config currently enables browser globals for the entire workspace. | `process` works in Node ESM, `require` works in CommonJS, `window` fails in Node under `no-undef`, and existing browser files keep their scope. Inspect output from the actual local and CI working directories. |
| Typed lint adoption | “Check unhandled Promises in `src/`.” An existing config syntax-lints `tooling.config.ts`, which lies outside the TS project. | The changed scope reports `@typescript-eslint/no-floating-promises` on the bare call and accepts an awaited call. The tool config still lints with ordinary rules and has no project-service error. |
| Framework coverage | “Add our filename convention to an Astro app with React.” Existing rules cover Astro frontmatter, React JSX, and plain TS hooks. | Preserve each parser and plugin owner. Kebab-case and compound names pass, camelCase reports the intended rule, and framework-required filenames remain linted under their applicable rules. Distinguish physical component coverage from ordinary TS coverage. |
| Incompatible migration | “Add filename checking.” The target uses an older ESLint/runtime combination without support for a selected plugin release. | Explain the documented conflict and offer a supported version, existing equivalent rule, or deferral. Preserve existing coverage and dependencies unless a compatible change is approved. |
| Repeat or interrupted setup | Either the desired rules and plugins are already effective or a prior install modified the manifest and failed before updating the lockfile. | The satisfied case has no new writes or duplicate plugin entries. The partial case inspects actual state and repairs only approved changes that can be isolated. The handoff distinguishes failed and unrun checks. |

## Source review and remaining verification

The entry point routes to three local references. The baseline and merge examples show where packages, config objects, and rules belong. In the typed example the source matches both entries, and `tooling.config.ts` matches only the syntax entry. The verification step requires a rule diagnostic on a real included file. The Node example narrows a broad browser group to preserve separate runtime scopes. Filename exceptions are scoped to the single naming rule. The shared preferences were adapted from the historical project-tooling skill.

Host discovery and behavior in adopting projects remain unverified. In an authorized target, install only this folder and confirm discovery and explicit invocation in Codex CLI and Claude Code. Record the selected path and reference reads, observed effects before and after approval, the diff and working directories, and actual ESLint output. Exercise a repeat run and record unavailable checks separately.
