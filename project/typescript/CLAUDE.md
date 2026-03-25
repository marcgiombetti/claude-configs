# TypeScript/Node Project Additions

Use this alongside the root `project/CLAUDE.md`.

## Package Manager

```bash
# Prefer pnpm > npm. Use whichever is already in the project (check for lock file).
pnpm install       # pnpm-lock.yaml present
npm install        # package-lock.json present
```

Never mix package managers in the same project.

## Testing

```bash
pnpm test                        # run all tests
pnpm test -- --watch             # watch mode
pnpm test -- path/to/file.test.ts
```

- Use `vitest` for new projects. Use whichever framework is already configured.
- Co-locate unit tests: `foo.ts` → `foo.test.ts`.
- Integration/e2e tests in `tests/` or `e2e/`.
- Use `describe` / `it` (not `test`) for consistency.

## Linting & Formatting

```bash
pnpm lint          # eslint
pnpm format        # prettier
pnpm typecheck     # tsc --noEmit
```

- Always run `typecheck` before marking a task done — ESLint alone won't catch type errors.
- Don't disable ESLint rules with `// eslint-disable` without a comment explaining why.
- Don't use `@ts-ignore` — use `@ts-expect-error` with a reason if suppression is truly needed.

## Code Conventions

- Strict TypeScript: `"strict": true` in `tsconfig.json`. Don't weaken it.
- No `any`. Use `unknown` and narrow it properly.
- Prefer `const` over `let`. Never use `var`.
- Use named exports over default exports (easier to refactor and grep).
- Async: use `async/await`. Avoid `.then()/.catch()` chains.
- Error handling: don't swallow errors silently. At minimum, log them.
- Use `zod` or similar for runtime validation at system boundaries (API input, env vars).

## Environment Variables

- Define and validate all env vars at startup using a schema (e.g. `zod`, `t3-env`).
- Never access `process.env.FOO` directly in business logic — go through a typed config module.

## Do Not

- Don't use `require()` in TypeScript source — use ES module `import`.
- Don't mutate function arguments.
- Don't use `==` — always `===`.
- Don't commit `dist/` or `build/` output unless the project explicitly requires it.
