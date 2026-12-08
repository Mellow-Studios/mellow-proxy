# MELLOW.md

`mellow-proxy` is the Mellow Studios fork of
[CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) and runs as the
studio's subscription proxy. It is one patch set carried on upstream release
tags. Nothing here is filed upstream.

- Version: `8.1.18-mellow.1`
- Upstream base: tag `v8.1.18`, commit `4b6f627d`
- Last sync: 2026-12-08
- Configuration, service and deploy: the MellowBox record, repository
  `Mellow-Studios/mellowbox`, directory `proxy/`; MellowOps project record
  `content/projects/mellowbox/`

## Branches

- `main` mirrors upstream. Never commit to it.
- `mellow` is the default branch. It carries the patch set on the upstream
  base tag.

## Patch admission

A change enters only when it cannot be configuration, stays small, carries a
test, and has a row below with its origin. Flipped defaults (session affinity,
cloaking, websockets) stay in the MellowBox config, never in this fork.

## Patch set

1. `soonest-reset` routing strategy. Origin: upstream PR #6277,
   https://github.com/router-for-me/CLIProxyAPI/pull/6277, closed 2026-10-02,
   ported unchanged. Within the highest ready priority tier, it picks the
   credential whose weekly quota resets soonest. Files:
   `sdk/cliproxy/auth/selector_soonest_reset.go`,
   `sdk/cliproxy/auth/selector_soonest_reset_test.go`,
   `sdk/cliproxy/auth/scheduler.go`, `sdk/cliproxy/auth/conductor_selection.go`,
   `sdk/cliproxy/service_config.go`, and comments in
   `internal/config/config_types.go` and `config.example.yaml`.
2. Management API accepts `soonest-reset`. Origin: this fork. PR #6277 did not
   update `normalizeRoutingStrategy`, so `PUT /v0/management/routing/strategy`
   rejected the strategy the config file accepts. Files:
   `internal/api/handlers/management/config_basic.go`, test in
   `internal/api/handlers/management/config_basic_weight_test.go`.

3. Codex weekly reset with no secondary window. Origin: this fork,
   2026-10-02, found on the home node with five Codex accounts. Codex reports
   an absent secondary window as resetting in 0 seconds; patch 1 took that
   as a known reset and never read the primary window, so every Codex
   credential tied at "unknown" and the lowest id served every session.
   A reset that is not in the future now counts as unknown before the
   primary window is read. Files: `sdk/cliproxy/auth/selector_soonest_reset.go`,
   test `TestWeeklyQuotaResetAt_CodexSecondaryWindowAbsent`.

4. Catalog refresh failures name the source and the error. Origin: this
   fork, 2026-10-23, found on the home node. Every three-hourly refresh of the
   model catalog had failed since at least 2026-10-22 behind upstream's
   one-line warning, so the proxy ran on the embedded catalog of its build,
   which predated `claude-haiku-5-5`, and every Haiku seat died on
   `unknown provider for model`. The fetcher now joins each source's error
   into the one it returns, and every refresh warning prints it, the
   on-demand refresh's among them. Files: `catalogFetcherWithSource`,
   `catalogUpdater.refresh` and `refreshOnDemandWithProxy` in
   `internal/registry/catalog_sources.go`, test
   `TestCatalogRefreshWarningNamesEachSource` in
   `internal/registry/catalog_sources_test.go`.

5. A failed catalog fetch at start retries until one succeeds. Origin: this
   fork, 2026-11-11, found on the home node. The Mac rebooted at 00:22:26,
   the proxy started at 00:22:49 before DNS answered, every catalog fetch
   failed with `no such host`, and the proxy served the embedded catalog of
   its build, which predates `claude-fable-5-2`, until the next
   three-hourly refresh. The start goroutine now retries a failed fetch with
   doubling delay from five seconds to two minutes until one publishes, logs
   how many attempts failed, and only then hands over to the ticker; a
   failure after a successful start still waits for the ticker, since the
   last valid catalog stands. Upstream's 30-second fetch timeout bounds each
   attempt. Files: `catalogUpdater.configureWithProxy` and
   `catalogUpdater.refresh` in `internal/registry/catalog_sources.go`, test
   `TestCatalogStartRetriesUntilAFetchSucceeds` in
   `internal/registry/catalog_sources_test.go`.

Fork files, no behaviour: this file, the first line of `AGENTS.md`, and
`runs/` in `.gitignore` for build and scratch output.

## Build

```bash
go build -ldflags "-s -w -X main.Version=8.1.18-mellow.1 -X main.Commit=$(git rev-parse --short HEAD) -X main.BuildDate=$(date -u +%Y-%m-%dT%H:%M:%SZ)" -o runs/scratch/cli-proxy-api ./cmd/server
```

Check: `runs/scratch/cli-proxy-api -h` prints
`CLIProxyAPI Version: 8.1.18-mellow.1, ...` on its first line and exits.

## Rebase onto a new upstream tag

No run owns this sync as the tree stands. `mellow-maintain` dropped its Proxy
forks area on 2026-11-26 (`mellow-ops@1c9961f1a`), and the sync of 2026-12-08
ran as a MellowBox Epic on Kenneth's ask. It runs when Kenneth asks for it,
until MellowOps task
`content/projects/mellow-ops/tasks/give-the-proxy-forks-upstream-sync-an-owner-again.md`
names an owner.

1. `git fetch --tags https://github.com/router-for-me/CLIProxyAPI.git`
2. `git rebase --onto <new tag> <old tag> mellow`
3. On a conflict, stop and report the file and the patch. Never resolve it
   silently.
4. `go test ./sdk/cliproxy/... ./internal/api/handlers/management/... ./internal/config/...`,
   then `go test ./...`.
5. Build with the version set to `<upstream>-mellow.N`. `N` starts at 1 on each
   upstream tag and rises with each patch-set change on that tag.
6. Update the version, upstream base and last sync lines in this file.
