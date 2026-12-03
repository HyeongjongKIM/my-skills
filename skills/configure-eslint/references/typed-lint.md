# Type-aware ESLint rules

## Decide where type information belongs

**Recorded preferences.** Use explicit type exports and selected checks for unhandled or misused Promises, invalid `await`s, and other type-driven mistakes. Use type-aware lint for the requested diagnostics where the parser has compatible TypeScript project information. Keep ordinary syntax lint independently useful for other files. Compiler diagnostics continue to belong to the project's own typecheck.

| Situation | Configuration decision |
| --- | --- |
| A working typed lint config covers the file group | Reuse its parser settings and plugin registration. Add the selected rules within that group. |
| Files belong to supported TS projects and typed lint is new | Use the installed parser's documented project service where it fits. Check the actual project that contains each file, including referenced projects. Scope the typed entry to those files. |
| A standalone config or test file lies outside the meant-to-be-typed project | Keep syntax lint for the file. If typed coverage is required, propose including it in a relevant TS project or using the supported `allowDefaultProject` option for only a small, explicit set of out-of-project files. |
| A framework template or processor emits embedded or virtual code | Confirm the exact framework parser, file extensions, and type-aware mode against official docs. Until this is established, preserve supported template lint and keep the normal TS typed entry on files that have real project coverage. |

Review the supported versions of ESLint, Node, TypeScript, and the parser together. Preserve a working explicit `project` setup when it already does the job. When intentionally switching a scope to project service, remove a competing `project` selector from that effective scope and confirm tsconfig resolution, particularly from other working directories. Check `tsconfigRootDir` if config discovery is ambiguous. Avoid broad default-project globs and separate test/config projects from application files when they have different type environments. [Typed linting](https://typescript-eslint.io/getting-started/typed-linting/) · [Parser project options](https://typescript-eslint.io/packages/parser/#projectservice) · [Monorepos](https://typescript-eslint.io/troubleshooting/typed-linting/monorepos/) · [Supported versions](https://typescript-eslint.io/users/dependency-versions/).

## Worked merge for a mixed project

Assume the project already uses `typescript-eslint` recommended syntax rules for `src/` and `tooling.config.ts`. Its TS project includes `src/`, and `tooling.config.ts` is intentionally outside that project. The requested change adds Promise checks to `src/` only. Both configurations below require compatible local `eslint`, `typescript`, and `typescript-eslint`. They use `defineConfig`, scoped `extends`, and, after the merge, project service from supported releases. In a real `eslint.config.mjs`, keep existing framework, ignore, and environment entries. Insert the typed rule object after the matching syntax/parser entries and before any final formatting compatibility entry.

Existing `eslint.config.mjs`:

```js eslint.config.mjs
import { defineConfig } from 'eslint/config';
import tseslint from 'typescript-eslint';

export default defineConfig([
  {
    files: ['src/**/*.{ts,tsx}', 'tooling.config.ts'],
    extends: [tseslint.configs.recommended],
  },
]);
```

Resulting `eslint.config.mjs`:

```js eslint.config.mjs
import { defineConfig } from 'eslint/config';
import tseslint from 'typescript-eslint';

export default defineConfig([
  {
    files: ['src/**/*.{ts,tsx}', 'tooling.config.ts'],
    extends: [tseslint.configs.recommended],
  },
  {
    files: ['src/**/*.{ts,tsx}'],
    languageOptions: { parserOptions: { projectService: true } },
    rules: {
      '@typescript-eslint/no-floating-promises': 'error',
      '@typescript-eslint/no-misused-promises': 'error',
      '@typescript-eslint/await-thenable': 'error',
    },
  },
]);
```

If the approved scope is smaller, narrow the new typed entry to those files. When broader typed rules already apply, trace their effective owner and keep the baseline there, or explicitly adjust that owner as part of an approved change. If moving type-aware rules away from a scope, preserve syntax coverage and use the documented `disableTypeChecked` override where needed. Check typed rules from other plugins separately. [Shared configs](https://typescript-eslint.io/users/configs/#disable-type-checked).

For an approved disposable check file, start with a passing case. The following belongs at `src/lint-probe.ts` only in a target whose TS project and ESLint group cover that path. It relies on the local config and packages above. Use an unused path and remove the probe after observation.

```ts src/lint-probe.ts
declare function loadStatus(): Promise<string>;

export async function refreshStatus(): Promise<void> {
  await loadStatus();
}
```

Use the project's local ESLint invocation for `eslint src/lint-probe.ts`. Then remove `await` for the failing case and rerun. Expect `@typescript-eslint/no-floating-promises` on the bare call. Lint `tooling.config.ts` separately and confirm syntax coverage without project-service errors. If the command reports a parser error or a missing-file warning, inspect effective severity, file scope, and project membership and rerun until the expected rule ID is observed or a concrete blocker is identified. [Promise rule](https://typescript-eslint.io/rules/no-floating-promises/) · [Typed lint troubleshooting](https://typescript-eslint.io/troubleshooting/typed-linting/).

Other historical checks to consider in an appropriate typed scope include `consistent-type-exports`, `only-throw-error`, `no-unnecessary-type-assertion`, and `switch-exhaustiveness-check` as errors, and `no-unnecessary-condition` and `no-deprecated` as warnings. Keep stricter project settings. Select the diagnostics that the proposal calls for and verify their current prerequisites and behavior. [Rule reference](https://typescript-eslint.io/rules/).
