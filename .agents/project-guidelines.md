# art-store-kit project guidelines

Content-addressed binary asset store: a committed SHA-256 manifest, rsync-backed publish and pull, and a verified append-only archive, driven by the `art-store` CLI. Configured per repo by `art-store.config.json`; no fleet defaults in code.

## Commands and gates

Run everything through `lane run --repo art-store-kit --lane default -- <cmd>` (`~/proj/CLAUDE.md`, *Tests and lanes*); the pre-push hook below runs bare, as the fast kit packages do.

| Command | What it does |
|---|---|
| `npm ci` | install from the lockfile |
| `npm run hooks` | once per clone: `git config core.hooksPath .githooks` |
| `npm run typecheck` | `tsc --noEmit -p tsconfig.typecheck.json` |
| `npm test` | `vitest run` (one file: `npx vitest run src/__tests__/<name>.test.ts`) |
| `npm run compile` | `tsc` into the committed `dist/` |
| `npm run verify:dist-fresh` | fails when `dist/` is stale against `src/` |
| `npm run verify:pack` | packs the tarball, installs it in a throwaway project, checks CJS and ESM named exports |
| `npm run verify` | the typecheck, test, compile, `verify:dist-fresh` and `verify:pack` rows above in one chain; the gate before calling work done |

`.githooks/pre-push` runs `npm install --prefer-offline` (fails if the lockfile changes), `deploy-kit verify-pins`, then `npm run verify`. `git push --no-verify` is the only bypass; use it for a WIP or docs-only branch, never to get past a red check.

Release: a change touching `src/` ships a fragment (`npm run release:note -- --kind <kind> --slug <slug> --summary "..."`; `npm run release:hygiene -- --base origin/main` checks it); `npm run release:cut` bumps the version and `CHANGELOG.md`. Steps in `RELEASING.md`.

## Architecture rules

- The manifest file format and object naming (`<32 hex>.<ext>`) are a compatibility commitment: consumers keep committed manifests and remote stores that must keep working unchanged. Change them only with a migration.
- `src/manifest.ts` is the browser-safe `./manifest` entry and must never import a `node:` module; `npm run verify:pack` checks the packed subpath.
- No repo, host or path defaults in `src/`: every such value arrives through `art-store.config.json` or a function argument.
- Remote access goes through an injectable runner (`RsyncRunner`, `Exec`, `ArchiveRemote`), so logic is tested against a local fake remote.
- Runtime settings in the config are all-or-nothing; `archive` alone is valid, `publish` needs the runtime group.
- Archive objects are append-only: uploads use `--ignore-existing`, snapshots are no-clobber, and the committed manifest is replaced only after remote verification passes.
- Local edits are never overwritten by `pull` unless `--discard-local` is given.

## Conventions

- TypeScript, `src/` compiled to `dist/` with `tsc`; `dist/` is committed and `verify:dist-fresh` enforces it, so run `npm run compile` after any `src/` edit.
- Tests: `src/__tests__/*.test.ts` (vitest).
- Every export is a compatibility commitment: add it to `src/index.ts`, and to the README `## API` in the same change.
- The `art-store` binary is `dist/bin.js` (`package.json` `bin`); CLI behavior lives in `src/cli.ts`.

## Pointers

- Public API, defaults and errors: `README.md` `## API` (source: `src/index.ts`).
- `CONTRIBUTING.md`, `RELEASING.md`, `.changes/README.md`: contribution and release mechanics.
- Fleet boundaries and catalog entry: `packages-meta`; code standards: `agent_brain/knowledge/shared-package-standards.md`.
- Personal workflow standards load from `~/proj/CLAUDE.md`; this file does not restate them.
