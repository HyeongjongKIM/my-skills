# Shared ESLint configuration

## Choose the scope and baseline

**Recorded preferences.** Prefer Flat Config on supported versions, recommended JS and TypeScript rules in their applicable scopes, strict equality, and duplicate-import checking that permits separate type and value imports. Prefer kebab-case for ordinary authored source filenames when filename enforcement is requested. Keep formatting as a separate command. Apply these defaults where the project has room for them and preserve deliberate existing checks and severities.

For a new config, use the existing framework's supported preset when it owns coverage. For otherwise uncovered JS and TS groups, consider `@eslint/js` and `typescript-eslint` recommended configs. Add only the parsers and rules needed by the actual file types. For an established Flat Config, merge into the current configuration with its own exports and entry ordering. For a legacy config, preserve the supported active format for a narrow rule change. A migration should map overrides, ignores, parsers, env globals, processors, plugins, and CI commands before replacing the old config. Check the selected version's config lookup and runtime support, especially when package-level and root configs coexist. [Flat Config](https://eslint.org/docs/latest/use/configure/configuration-files) · [Migration guide](https://eslint.org/docs/latest/use/configure/migration-guide) · [ESLint 10 lookup changes](https://eslint.org/docs/latest/use/migrate-to-10.0.0#new-configuration-file-lookup-algorithm) · [typescript-eslint setup](https://typescript-eslint.io/getting-started/).

## Add a baseline where none exists

Target `eslint.config.mjs` at the package root. This complete example applies to a plain JavaScript app with browser ESM under `src/`, Node CommonJS scripts under `scripts/`, and generated `dist/` output. It requires compatible local `eslint`, `@eslint/js`, and `globals`, with ESLint support for `defineConfig` and scoped `extends`. Adapt file groups and install only the packages used. If a config already exists, merge applicable objects into its export and reuse its preset and globals imports. Keep intended script coverage and framework setup.

```js eslint.config.mjs
import js from '@eslint/js';
import { defineConfig } from 'eslint/config';
import globals from 'globals';

export default defineConfig([
  { ignores: ['dist/**'] },
  {
    name: 'browser source',
    files: ['src/**/*.js'],
    extends: [js.configs.recommended],
    languageOptions: { sourceType: 'module', globals: globals.browser },
    rules: { eqeqeq: 'error', 'no-duplicate-imports': 'error' },
  },
  {
    name: 'Node CommonJS scripts',
    files: ['scripts/**/*.cjs'],
    extends: [js.configs.recommended],
    languageOptions: { sourceType: 'commonjs', globals: globals.node },
    rules: { eqeqeq: 'error', 'no-duplicate-imports': 'error' },
  },
]);
```

If adding a lint script, use the approved manager and patch the existing `scripts` object without replacing other commands. In this example, `eslint src scripts` covers the two directories from the package root. Preserve default generated-file ignores and add only actual outputs. Keep global ignores separate from `files`-scoped ignores, which exclude files only from the matching config object. Flat Config and Git ignores have separate scope. If migrating ignores, check hidden files, nested outputs, and negations against the selected release's pattern rules. [ESLint ignores](https://eslint.org/docs/latest/use/configure/ignore) · [Language options](https://eslint.org/docs/latest/use/configure/language-options).

## Merge correctness and naming rules

In the effective `eslint.config.mjs` or supported equivalent, merge `eqeqeq: 'error'` into the requested JS/TS group after its presets. For TypeScript using separate type and value imports, set `no-duplicate-imports` to `['error', { allowSeparateTypeImports: true }]` in its TS group when the installed ESLint supports that option. Keep an equivalent existing import rule where it fits. Use `@typescript-eslint/consistent-type-imports` with `prefer: 'type-imports'` and `fixStyle: 'separate-type-imports'` where that syntax-level style is wanted and compatible with the project's `verbatimModuleSyntax` and other import rules. Check a separate type/value pair and a duplicate value import. [Core duplicate imports](https://eslint.org/docs/latest/rules/no-duplicate-imports) · [Type import rule](https://typescript-eslint.io/rules/consistent-type-imports/).

For filename lint, add the import and the following entry to the existing `eslint.config.mjs` export after parser and framework setup. This example applies to authored JS/TS files under `src/`. It requires a compatible local `eslint` and `eslint-plugin-unicorn` and the parsers already used for linting those files. Reuse any matching `unicorn` registration. Use the single filename rule when filename checking is the approved goal. [Plugin support](https://github.com/sindresorhus/eslint-plugin-unicorn) · [Filename options](https://github.com/sindresorhus/eslint-plugin-unicorn/blob/main/docs/rules/filename-case.md).

```js eslint.config.mjs
import unicorn from 'eslint-plugin-unicorn';

const filenameChecks = {
  files: ['src/**/*.{js,jsx,ts,tsx,mjs,cjs,mts,cts}'],
  plugins: { unicorn },
  rules: {
    'unicorn/filename-case': [
      'error',
      { case: 'kebabCase', checkDirectories: false, multipleFileExtensions: true },
    ],
  },
};
```

Preserve established directory names and identifiers. Add a later override of this rule only for required file paths, or use the selected rule's documented exceptions. Keep those files subject to other lint checks. A representative `account-view.test.tsx` should pass, an ordinary `accountView.tsx` should report `unicorn/filename-case`, and an actual framework-required route should still lint. For an existing codebase with many violations, propose a bounded initial scope or an explicitly approved rename. Check imports, route links, and case-sensitive resolution when moving files.

## Verify discovery and diagnostics

From the directory used by the target script, inspect effective rules for representative source, tests, and tool files. Check global excludes against actual generated outputs and confirm ordinary source stays included. Run the real lint script or a read-only invocation using the same file groups if the script includes fixes. For a migration, compare baseline diagnostics and intended ignore behavior before switching. Keep unsupported rules or older-format coverage visible in the handoff.
