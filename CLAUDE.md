# veil-ql

veil-ql is a TypeScript library that parses filter and `SORT BY` query strings into a typed AST and validates the AST against a schema. It does not execute queries or make SQL. The npm package is `@hiddendevs/veil-ql`.

## Commands

Use Node.js 22.12 or later. Reason: CommonJS `require()` of the package uses the synchronous ESM loader of Node.js 22.12.

| Task | Command |
|---|---|
| Install | `npm ci` |
| Build into `dist/` | `npm run build` |
| Type check | `npm run typecheck` |
| Test | `npm test` |
| Lint | `npm run lint` |
| Format check | `npm run format:check` |

- `npm test` builds first. Reason: `tests/package-exports.test.ts` does a test of `import` and `require()` on the built files in `dist/`.
- Before you tell the user that a change is complete, run `npm run lint`, `npm run typecheck`, `npm run format:check` and `npm test`. CI runs lint, typecheck and test on Node.js 22, 24 and 26. CI does not run `format:check`.

## Conventions

- Do not add runtime dependencies. Reason: "zero runtime dependencies" is a feature that the README promises.
- Spans in the AST and in errors are half-open UTF-8 byte offsets, not JavaScript UTF-16 indices. Keep this in new code. Reason: the public API documents it.
- Write each error message so that an AI agent can read it and correct its query. Reason: applications return the messages to agents.
- When you change the query language, update `src/describe/language.ts` and `README.md` in the same change. Reason: `describe()` sends `LANGUAGE_REFERENCE` to AI agents, so it must match the parser.
- Export each new public symbol from `src/index.ts`. The package exports only this file.
- Do not run `npm publish`. Reason: `.github/workflows/publish.yml` publishes with provenance when a maintainer publishes a GitHub release.
