# About this fork

An unofficial fork of [yvgude/lean-ctx](https://github.com/yvgude/lean-ctx) 3.12.28
with all telemetry removed. It is not affiliated with or endorsed by the LeanCTX
authors. The code stays under Apache-2.0; see [LICENSE.md](LICENSE.md) and
[NOTICE](NOTICE).

## Removed

- **Product telemetry.** The daily usage batches to `api.leanctx.com`, the permanent
  installation ID, the counters and failure templates kept for them, the
  `lean-ctx telemetry` command, the first-run notice, and the Cockpit's telemetry
  and feedback endpoints.
- **Usage uploads to a connected Cloud workspace.** Hourly instance metrics, context
  receipts, task evidence and collaboration friction counts are never collected for,
  or sent to, a remote Cloud, whatever the workspace policy says. (A Cloud on this
  machine's loopback address still receives them; the tests use one.)
- **Upstream updates.** `lean-ctx update`, scheduled updates and the daily version
  check are off, because every upstream binary contains the telemetry.

An existing `[telemetry]` section in `config.toml` has no effect and is left as it
is, so a saved opt-out still holds if you go back to an upstream build.

## Kept

- **Local counters** behind `ctx_metrics`, `lean-ctx gain` and the Cockpit. They stay
  on your machine.
- **Exports you configure yourself**, such as Prometheus scraping or Datadog.
- **Actions you start**: `lean-ctx report`, model downloads, connected providers, and
  the Cloud if you sign in. Signing in and syncing send what those features need.

## Updating

```bash
git pull
cd rust && cargo install --path crates/lean-ctx --locked
```
