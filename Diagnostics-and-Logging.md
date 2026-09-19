# Diagnostics and Logging

## Logging backends (`--logging`)

| Value | Behavior |
| --- | --- |
| `serilog` (default) | Debugger console + rolling file `Logs/applog-YYYYMMDD.log` (14 days, 256 MB dir quota, Release level `Information`) |
| `mel` | Debugger + Event Log, no files (`logging-mel.md` guide) |
| `none` | Dropped |

App code always logs via the backend-agnostic `AppLog` facade; diagnostics buffer is backend-neutral (`LogEntry`). Serilog `SelfLog` + startup identity line (version + binary path + packaged flag) disambiguate shared data-dir logs.

Every update stage logs (including dropped toasts / not-ready window) — a silent check is diagnosable. Toast faults log with exceptions (no silent fire-and-forget deaths).

## Diagnostics page (`--health`, `docs/diagnostics.md`)

Status: startup time, effective log level, log files (count + size), buffered events, packaged state, pending update, DB size; Serilog `SelfLog`; startup-crash dialog with log path.

UX: live tail (pause-on-scroll, glides to new arrivals while unpaused), source/exception/regex filters (debounced, off-thread capped tail reads), event detail flyout, save-view + bundle-zip export, virtualized list, Clear (truncates today’s file too; archives untouched).

Pipeline: in-memory O(1) ring buffer, enrichment (context/version/thread), runtime verbose toggle, optional JSON sidecar, Sentry breadcrumbs + status context, opt-in Event Log sink, explicit crash-report opt-in. Metrics + per-page nav timings + startup traces.

## Data layer

WAL + busy-timeout, retryable init (`DatabaseInitializer`, deferred past first frame, best-effort idempotent), `schema_version` migration runner, `IRepository<T>` sample. DB path fix + size in diagnostics.

## HTTP

In-repo retry handler + cancellation + typed `ApiResult<T>` (`ApiService`), modular DI (`AddData/AddUpdates/AddPresence/AddCore/AddHttp`).

## Publish weight

Baseline 268.2 MB (`Scripts/measure-publish-weight.ps1`, `docs/publish-weight-baseline.json`). Release diet: `Portable.zip` packed locally, not uploaded unless `-IncludePortableZip`.
