# art-store-kit

Content-addressed binary asset store: a committed SHA-256 manifest, rsync-backed publish and pull, and a verified append-only archive. Extracted from towerpower's runtime-art scripts and jun's `masters.sh`; every repo, host and path arrives through `art-store.config.json`, with no defaults in code.

Install from a git tag: `npm install github:andrewpopov/art-store-kit#v<version>`.

## Entry points

- `@andrewpopov/art-store-kit` - Node: manifest build/serialize, store, materialize, verify, pull, rsync command builders, `archive`/`archivePull`, config loading, `main`.
- `@andrewpopov/art-store-kit/manifest` - browser-safe (no `node:` imports, enforced by `npm run verify:pack`): `parseArtManifest`, `artObjectName`, `isArtObjectName`, `isArtExtension`, `ART_HASH_HEX_LENGTH`, and the `ArtManifest` / `ArtLayout` types. Use it from web bundles.

## Config

`art-store.config.json` at the repo root (found from the cwd upward). Paths are relative to the file.

```json
{
  "publicRoot": "apps/web/public",
  "manifest": "apps/web/src/game/data/runtimeArtManifest.json",
  "hydratedRecord": ".art-hydrated.json",
  "trackedDir": "art",
  "extensions": ["webp", "png", "jpg", "jpeg", "gif", "svg"],
  "store": { "dir": ".art-store", "machineCache": "towerpower/art-store" },
  "publish": { "host": "user@example-host", "projectDir": "/srv/app" },
  "archive": {
    "remote": "example-host",
    "root": "/mnt/backup/art-archive/jun/design-src",
    "requireMount": "/mnt/backup",
    "snapshotPrefix": "masters",
    "sourceDir": "apps/web/design-src",
    "extensions": ["png"],
    "manifest": "apps/web/design-src/masters.sha256"
  }
}
```

`store.dir` is the local object store (in a worktree it resolves to the owning checkout's copy); in a lane-broker remote snapshot it is `$XDG_CACHE_HOME/<machineCache>` (default `~/.cache`). `ART_STORE_DIR` overrides both. The remote store lives at `<publish.projectDir>/<basename of store.dir>`. `publish` and `archive` are only needed by the commands that use them.

The runtime settings (`publicRoot`, `manifest`, `hydratedRecord`, `trackedDir`, `extensions`, `store`) are one all-or-nothing group. A repo that only uses `archive` / `archive-pull` can omit all six and give just `archive`; a config with neither the group nor `archive` is an error, a partial group is an error, and `manifest`, `pull`, `check-untracked`, `materialize`, `verify-store` and `publish` fail naming the missing runtime settings. `publish` also requires the group.

## Commands

`art-store <command>`, flags `--store`, `--manifest`, `--public-root`, `--hydrated-record` override the config.

- `manifest [--check] [--add paths] [--remove keys] [--take-local keys]` - rewrite the manifest from local edits, or check local files against it.
- `pull [--repair] [--discard-local] [--dry-run]` - hydrate files from the store, fetching missing objects over rsync. In a lane snapshot files are hardlinked from the store.
- `check-untracked` - fail if git tracks images under `<publicRoot>/<trackedDir>`.
- `materialize` / `verify-store` - copy manifested files into the store / re-hash the store.
- `publish [--repair] [--dry-run]` - rsync the store to the publish target and verify by checksum.
- `archive` / `archive-pull [prefix]` - see below.

## Archive

For large masters that are gitignored: objects land in `<root>/objects/<sha256>.<ext>`, every run also writes `<root>/manifests/<snapshotPrefix>-<UTC yyyymmddThhmmssZ>.sha256` (no-clobber), and the committed manifest is in `sha256sum` format (`<sha>  <path>`, bytewise-sorted). `archive` refuses unless `requireMount` is a mountpoint on the remote, uploads with `--ignore-existing`, re-hashes every object on the remote (`sha256sum -c`), and only then replaces the committed manifest. `archive-pull` fetches missing or mismatched files and re-verifies every selected path, exiting 1 and naming any that fail.

## API

Two entry points. `@andrewpopov/art-store-kit` (`src/index.ts`) re-exports every module below (Node only); `@andrewpopov/art-store-kit/manifest` (`src/manifest.ts`) exports only the manifest group and has no `node:` imports. The `art-store` binary (`dist/bin.js`) runs `main(process.argv.slice(2))`, prints the error message and exits `1` on a thrown error.

### Manifest (also at `/manifest`)

- `ART_HASH_HEX_LENGTH`: `32`; a manifest hash is the first 32 hex chars of the SHA-256.
- `isArtExtension(logicalPath: string, extensions: readonly string[]): boolean`: true when the final path segment has an allowed extension (case-insensitive).
- `artObjectName(logicalPath: string, hash: string, extensions: readonly string[]): string`: `<hash>.<ext>`. Throws `Art path has no allowed extension: <path>`.
- `isArtObjectName(name: string, extensions: readonly string[]): boolean`: `<32 hex>.<ext>` shape check.
- `parseArtManifest(json: unknown, layout: ArtLayout): ArtManifest`: validates `{ version: 1, hash: 'sha256-128', entries }`. Throws `Art manifest must be an object`, `Art manifest version must be 1, got <v>`, `Art manifest hash must be "sha256-128", got <h>`, `Art manifest entries must be an object`, `Art manifest key must start with "<trackedDir>/": <key>`, `Art manifest key must not contain "..": <key>`, `Art manifest key has a disallowed extension: <key>`, `Art manifest hash for <key> must be 32 lowercase hex chars`.
- Types: `ArtManifest` (`{ version: 1, hash: 'sha256-128', entries: Record<string, string> }`), `ArtLayout` (`{ trackedDir, extensions }`).

### Config

- `CONFIG_FILE_NAME`: `'art-store.config.json'`.
- `findConfigFile(startDir: string): string`: walks upward from `startDir`. Throws `art-store.config.json not found from <dir> upward`.
- `resolveConfig(raw: unknown, repoRoot: string): ResolvedConfig`: validates and resolves paths against `repoRoot`. Runtime settings (`publicRoot`, `manifest`, `hydratedRecord`, `trackedDir`, `extensions`, `store`) are all-or-nothing. Throws `art-store.config.json: runtime store settings are all-or-nothing, missing: <keys>`, `... needs the runtime store settings, an "archive" section, or both`, `... "publish" needs the runtime store settings`, and field errors (`<key> must be a non-empty string`, `... a non-empty array of lowercase extensions without dots`, `... a relative path inside the repo`).
- `loadConfig(startDir: string): ResolvedConfig`: `findConfigFile`, parse, `resolveConfig` with the file's directory as `repoRoot`.
- Types: `ArtStoreConfig` (raw config: optional runtime group, `publish?: { host, projectDir }`, `archive?`), `RuntimeStoreConfig`, `ArchiveConfig` (`remote`, `root`, `sourceDir`, `extensions`, `manifest`, `requireMount`, `snapshotPrefix`), `ResolvedRuntime` (`publicRoot`, `publicRootRelative`, `manifestPath`, `recordPath`, `layout`, `store`), `ResolvedConfig` (`repoRoot`, `runtime | null`, `publish | null`, `archive | null`).

### Store location

- `isLaneSnapshot(repoRoot: string, env = process.env): boolean`: true when `LANE_BROKER_EXECUTOR` is `remote` or `repoRoot` has no `.git`.
- `resolveArtStoreDir(repoRoot: string, location: StoreLocation, env = process.env, home = homedir): string`: `ART_STORE_DIR` wins; in a lane snapshot `$XDG_CACHE_HOME/<machineCache>` (else `~/.cache/<machineCache>`); otherwise `<owning checkout>/<dirName>`, resolving a git worktree to its main checkout.
- Type: `StoreLocation` (`{ dirName, machineCache }`).

### Store and rsync (core)

- `LISTING_CAP`: `20`, the default cap for `formatCapped`.
- `hashBytes(bytes: Uint8Array): string` and `hashFile(file: string): string`: 32-char SHA-256 prefix.
- `hashOfObjectName(name: string): string`: the hash part of an object name.
- `buildManifest(keys, readBytes, extensions): ArtManifest`: sorted entries for keys with an allowed extension.
- `serializeManifest(manifest: ArtManifest): string`: stable, sorted, two-space JSON with a trailing newline.
- `objectNames(manifest, extensions): Map<string, string>`: object name to first logical key.
- `storeObject(source, storeDir, name): 'created' | 'present' | 'changed' | 'repaired'`: copies via a temp file and hard-links into the store; `changed` when the source no longer matches `name`, `repaired` when a corrupt stored object was replaced.
- `materialize(manifest, publicRoot, storeDir, extensions): MaterializeResult`: copies manifested files into the store.
- `verifyStore(manifest, storeDir, extensions): StoreProblems & { checked: number }`: re-hashes each object.
- `listFilesUnder(publicRoot: string, startKey: string): string[]`: files under a directory or the single file; `[]` when absent.
- `formatCapped(label: string, items: readonly string[], cap = LISTING_CAP): string[]`: listing lines, then `<label> total: <n>`; `[]` for no items.
- `remoteStoreDir(target: RemoteStoreTarget): string`: `<projectDir without trailing slashes>/<storeName>`.
- `buildSendCommand(storeDir, target, names, repair = false): RsyncCommand`: `-rt` with `--ignore-existing` (`--checksum` when `repair`), `--chmod=F644,D755`, `--files-from=-`.
- `buildFetchCommand(storeDir, target, names, repair = false): RsyncCommand`: the reverse direction, `-r`.
- `buildVerifyCommand(storeDir, target, names): RsyncCommand`: `-rn --checksum --itemize-changes` dry run.
- `buildMkdirCommand(target: RemoteStoreTarget): string[]`: `[host, 'mkdir', '-p', remoteStoreDir]` for `ssh`.
- `parseItemizedNames(output: string): string[]`: file names from rsync itemized output.
- Types: `StoreProblems` (`{ missing, corrupt }`), `MaterializeResult` (`created`, `present`, `repaired`, `corrupt`, `missingSources`, `changedSources`), `PublishTarget` (`{ host, projectDir }`), `RemoteStoreTarget` (adds `storeName`), `RsyncCommand` (`{ args, stdin }`).

### Manifest editing

- `readHydratedRecord(file: string): HydratedRecord`: `{}` when the file is missing. `writeHydratedRecord(file, record): void`: sorted JSON.
- `hashLocalKeys(keys: Iterable<string>, publicRoot: string): LocalHashes`: hash, or `null` for a missing file.
- `classifyKey(entry, local, recorded): KeyState` and `classifyKeys(manifest, local, record): Map<string, KeyState>`: `absent`, `in-sync`, `stale-untouched` (local equals the hydrated record) or `local-edit`.
- `applyLocalEdits(manifest, local, record, takeLocal = []): LocalEditResult`: folds local edits into the manifest; edits that disagree with both manifest and record are `conflicts`. Throws `--take-local: not in manifest: <key>` and `--take-local: no local file: <key>`.
- `normalizeArtKey(arg: string, space: KeySpace): string`: logical key from a path argument. Throws `Not under <publicRoot>/<trackedDir>: <arg>`.
- `resolveAddKeys(args: readonly string[], space: KeySpace): string[]`: sorted keys of allowed files under each argument. Throws `No files found at <arg>`.
- `applyAddRemove(manifest, added: ReadonlyMap<string, string>, removeKeys): { manifest, added, removed }`: existing keys are not overwritten.
- `checkLocal(manifest, local): { missing, differs }`.
- `findTrackedImages(trackedFiles, extensions): string[]`: git-tracked files that are art.
- Types: `HydratedRecord` (key to hash), `LocalHashes` (key to hash or `null`), `KeyState`, `ManifestChanges` (`{ updated, added, removed }`), `KeySpace` (`ArtLayout` plus `publicRoot`, `publicRootRelative`), `LocalEditResult` (`{ manifest, record, updated, conflicts }`).

### Pull

- `pull(manifest: ArtManifest, options: PullOptions): PullResult`: adopts in-sync files, fetches missing objects through `options.runner`, hydrates absent and untouched-stale files atomically (hard links when `linkHydrated`, falling back to a copy on `EXDEV` or `EPERM`), keeps local edits unless `discardLocal`. `dryRun` writes nothing. `exitCode` is `1` with `problems` on a failed fetch, a missing object after fetch, or a corrupt object (fixable with `repair`).
- `needsHydration(state: KeyState, discardLocal: boolean): boolean`.
- `planFetch(manifest, states, discardLocal, available, extensions): string[]`: sorted object names still to fetch.
- `reportPull(result: PullResult, dryRun: boolean): string[]`: output lines; `error:` lines go to stderr in the CLI.
- Types: `PullOptions` (`publicRoot`, `storeDir`, `target`, `extensions`, `record`, `runner`, optional `repair`, `discardLocal`, `dryRun`, `linkHydrated`, `log`), `PullResult` (`exitCode`, `adopted`, `repaired`, `fetched`, `hydrated`, `localEditsKept`, `problems`, `record`), `RsyncRunner` (`(command: RsyncCommand) => void`).

### Archive

- `archive(settings: ArchiveSettings, remote: ArchiveRemote, deps: ArchiveDeps = {}): ArchiveResult`: scans `sourceDir`, refuses unless `requireMount` is a mountpoint, uploads with `--ignore-existing`, verifies objects with `sha256sum -c`, then writes the committed manifest and a no-clobber `<snapshotPrefix>-<stamp>.sha256`. Throws `no *.<ext> files found under <dir>`, `<label>:<mount> is not a mounted filesystem; refusing`, `verification on <label> failed; see FAILED lines below`.
- `archivePull(settings, remote, prefix = ''): ArchivePullResult`: downloads missing or mismatched files under `prefix` and re-verifies every selected file; `failed` lists mismatches. Throws `missing <manifestPath>` and `no manifest entries match prefix '<prefix>'`.
- `scanArchiveSource(sourceDir, extensions): ArchiveEntry[]`: bytewise-sorted `{ sha, path }`.
- `serializeArchiveManifest(entries): string` and `parseArchiveManifest(text): ArchiveEntry[]`: `sha256sum` format `<sha>  <path>`. Parse throws `malformed archive manifest line: <line>` and `unsafe archive manifest path: <path>`.
- `archiveObjectName(entry: ArchiveEntry): string`: `<sha><lowercased ext>`. `checksumLines(entries): string`: sorted unique `sha256sum` input. `sha256File(file): string`: full 64-char SHA-256. `snapshotStamp(now: Date): string`: `yyyymmddThhmmssZ`.
- Types: `ArchiveEntry` (`{ sha, path }`), `ArchiveSettings` (`root`, `requireMount`, `snapshotPrefix`, `sourceDir`, `manifestPath`, `extensions`), `ArchiveRemote` (`label`, `isMountpoint`, `ensureDirs`, `upload`, `verifyObjects`, `writeNoClobber`, `download`), `ArchiveDeps` (`now?`, `log?`), `ArchiveResult` (`{ count, snapshot }`), `ArchivePullResult` (`{ selected, fetched, failed }`).

### SSH archive remote

- `createSshArchiveRemote(host: string, options: { exec?: Exec; controlDir?: string } = {}): ArchiveRemote & { close(): void }`: ssh and rsync over a shared `ControlMaster` socket (`ControlPersist=120`). `close()` ends the master and removes the control directory.
- `shellQuote(value: string): string`: single-quote escaping.
- `defaultExec: Exec`: `execFileSync` with a 64 MiB buffer.
- Type: `Exec` (`(file, args, input?) => string`).

### CLI

- `main(argv: readonly string[], cwd = process.cwd()): number`: runs `manifest`, `pull`, `check-untracked`, `materialize`, `verify-store`, `publish`, `archive` or `archive-pull [prefix]` and returns the exit code (usage text and `1` for an unknown command). Throws `Unknown argument: <arg>`, `<flag> needs a value`, `art-store <command> needs the runtime store settings ... in art-store.config.json`, `art-store.config.json needs a "publish" section with host and projectDir`, `art-store.config.json needs an "archive" section`.

## Not included

towerpower's `archive-art.py` snapshot flow is not ported; it stays in towerpower for now. Consumers have not migrated yet.

## Development

`npm run verify` runs typecheck, tests, compile, dist-freshness and pack checks. `dist/` is committed.
