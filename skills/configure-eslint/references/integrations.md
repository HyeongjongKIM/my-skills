# ESLint integrations

Choose entries by runtime, module format, and parser. In mixed projects, lint source, tests, and tool configuration with the environments they actually run in. Reuse the existing framework and workspace integration when it supplies the needed checks. Treat a new integration as a compatibility decision for the installed project.

## Node.js and mixed workspaces

Node services and command-line tools can use the same shared correctness and filename rules as browser code. Scope globals by file group. Use the installed ESLint's supported `sourceType` settings and actual runtime and module format, including the package manifest's `type` and `.mjs` or `.cjs` file extensions. TypeScript files also need their applicable parser and tsconfig. Scope test globals to the actual runner's tests. [Language options](https://eslint.org/docs/latest/use/configure/language-options) · [Node.js modules](https://nodejs.org/api/packages.html) · [Node globals sets](https://github.com/sindresorhus/globals#different-globals-for-nodejs).

For example, a root config owns `services/api/src/` with Node ESM JavaScript, and `scripts/` with CommonJS tools. In the existing root `eslint.config.mjs` add the import and spread these objects into the config export after generic language defaults and before deliberate narrower overrides. This fragment requires local `globals` and a compatible ESLint Flat Config. It assumes existing lint presets already cover the matching files. `globals.nodeBuiltin` supplies Node globals without CommonJS wrapper variables. `globals.node` includes the CommonJS scope.

```js eslint.config.mjs
import globals from 'globals';

const nodeLanguageOptions = [
  {
    files: ['services/api/src/**/*.mjs'],
    languageOptions: { sourceType: 'module', globals: globals.nodeBuiltin },
  },
  {
    files: ['scripts/**/*.cjs'],
    languageOptions: { sourceType: 'commonjs', globals: globals.node },
  },
];
```

If a broad earlier config assigns browser globals to every file, narrow that group too. Adding Node globals in a later matching entry can leave browser globals active. Where `no-undef` is used, verify `process` in a Node module, `require` in a CommonJS script, and a browser-only identifier such as `window` in a Node-only file. Verify that the browser package keeps its intended scope. Check runtime availability separately for APIs introduced after the project's oldest Node release. The `globals` data describes a snapshot, so lint results alone do not establish runtime availability. Account for package-level configs and the installed ESLint version's config lookup when root and package scripts begin in different directories. [Config resolution and cascading](https://eslint.org/docs/latest/use/configure/configuration-files) · [Node globals data](https://github.com/sindresorhus/globals#different-globals-for-nodejs).

## React and other JSX projects

Keep JSX parsing in the group that checks components. Scope browser globals to code that runs in that environment. If the project uses React Hooks, preserve the installed preset's applicable diagnostics in `.jsx` and `.tsx` and in ordinary `.js` or `.ts` modules that implement hooks. Reuse framework-provided plugin instances when adding preferences. Keep JSX-specific or DOM accessibility rules aligned with the renderer. For Next.js, verify the installed release's lint entry point, preset exports, and app-root setting before applying changes. Verify one component and one plain hook module when those scopes change. [React Hooks lint rules](https://react.dev/reference/eslint-plugin-react-hooks) · [Next.js ESLint configuration](https://nextjs.org/docs/app/api-reference/config/eslint).

## Astro and other component-file parsers

Preserve the documented `.astro` parser or processor configuration and the scopes used by the project's lint command. Include the supported parser or processor alongside any new `.astro` file scope. For Astro with React, keep Astro parsing on templates and React rules on React files. Keep the ordinary typed TS group on covered TS files. Extend typed lint to component formats only where the installed parser and plugin support the combination. Check physical components with and without frontmatter if Astro coverage changes. For other formats, use their documented parser composition, such as the Vue parser with the project's supported script parser for `.vue`. Confirm the CLI checks real component files and distinguish template coverage from ordinary TS coverage. [Astro ESLint plugin](https://github.com/ota-meshi/eslint-plugin-astro) · [Vue ESLint guide](https://eslint.vuejs.org/user-guide/).

## Existing formatter compatibility

Keep the formatter's command and config separate. When a project already uses Prettier and ESLint rules conflict with it, preserve the selected `eslint-config-prettier` entry after the entries whose formatting rules it disables. Check its installed version's export and supported plugin names. Verify a representative file still triggers intended correctness diagnostics and the separate formatter check uses the project's own command. [eslint-config-prettier](https://github.com/prettier/eslint-config-prettier).
