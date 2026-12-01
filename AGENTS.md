# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

## Project Overview

format-quantity is a TypeScript library that formats a `number`, `bigint`, or numeric `string` the way it would be written in imperial measurements, e.g. `"1 1/2"` instead of `1.5`. It is the inverse of `numeric-quantity`.

## Commands

- **Build:** `bun run build` (tsdown → ESM, legacy ESM, CJS dev/prod, UMD)
- **Test:** `bun test` (Bun test runner; 100% coverage threshold)
- **Test watch:** `bun run watch`
- **Lint:** `bun run lint` (oxlint)
- **Format:** `bun run fmt` (oxfmt)
- **Type-check:** `bunx tsc` (library) and `bunx tsc -p ci` (preview app)
- **All checks:** `bun run check:all` (`lib-tools check`)
- **Docs:** `bun run docs` (TypeDoc; `bun run docs:plugins` rebuilds the committed `typedoc-plugin-katex.mjs`)
- **Demo:** `bun start` (`main.html`)

## Shared tooling (`lib-tools`)

CI workflows, base configs, check scripts, and the Renovate preset are shared with the sibling libraries (numeric-quantity, format-quantity, parse-ingredient) via `@jakeboone02/lib-tools`. It is installed from `github:jakeboone02/lib-tools` and is not on npm; the source usually lives at `../lib-tools`.

- `.github/workflows/*.yml` are thin callers of `lib-tools`'s reusable workflows. Change CI behavior in `lib-tools`, not here. Do not rename `publish.yml`: npm trusted publishing (OIDC) validates the caller's filename.
- `bun run check:all` runs `lib-tools check`: fmt, lint, `tsc -p` for each `lib-tools.tsc` entry in `package.json`, build, test, attw, publint, and docs. CI runs `lib-tools check --ci`, which checks formatting instead of fixing it and skips docs.
- `tsconfig.json`, `.oxlintrc.json`, and `oxfmt.config.mts` extend shared bases. Keep only repo-specific settings here (`target`/`lib`/`include`, `ignorePatterns`). `oxfmt.config.mts` must stay `.mts` because the package is CommonJS.
- TypeDoc's GA and README-H1 plugins come from `lib-tools`. The KaTeX plugin is specific to this repo.
- `@arethetypeswrong/cli`, `publint`, and `pkg-pr-new` are `lib-tools` deps. Don't re-add them here.
- Dependencies are updated by Renovate (`renovate.json` → `default.json` in `lib-tools`), not Dependabot.
- A change that belongs in all three repos should go into `lib-tools`, not be copied here.

## Architecture

All source lives in `src/`. `src/index.ts` re-exports `constants`, `formatQuantity`, and `types`, so anything exported from those is public API.

- `src/formatQuantity.ts`: the formatter.
- `src/constants.ts`, `src/types.ts`: public constants and types.
- `src/formatQuantityTests.ts`: shared test fixtures. `src/dev.ts` is a dev scratch file.

`ci/` is a separate Vite app used as the pkg.pr.new preview template.

## Testing

Tests use `bun:test`, and coverage must stay at 100%. Add cases to `src/formatQuantityTests.ts` rather than inline. `src/roundTrip.test.ts` checks output against `numeric-quantity`.

## Code Style

- 100-character print width, 2-space indent, single quotes, semicolons, ES5 trailing commas, arrow parens avoided
- oxfmt formats, oxlint lints (type-aware); do not hand-format around them
- Strict TypeScript with `isolatedDeclarations`, so exported values need explicit type annotations
