# FAQ and Troubleshooting

## Why does Check for updates say “only available for installed apps”?

Correct when unpackaged (`dotnet run` / loose exe): Velopack can only update an installed app. Run the installed build (Start menu / `setup.exe`) for real checks. If an *installed* build says it, check `%LocalAppData%\DevTemWinUi3\Logs` — every stage is logged, including binary identity (dev vs installed share the data dir).

## Check-now does nothing / no toast?

1. Run Settings → Notifications → **Show test toast** — proves cards render independent of updates (root-caused once: card `Border Opacity="0"` × entrance animation = forever invisible; fixed + smoke-tested).
2. Button must disable with “Checking…” for the whole check; if it doesn’t, deferred init died — read `Logs/applog-*.log` (per-service guards + breadcrumbs name the cause).
3. Background-thread UI calls self-marshal; feed checks race a 30s timeout (no infinite “checking”).
4. Tray “check for updates” runs a single explicit check (cancellation classified before timeout — no bogus “check failed” from superseded losers).

## Updates stall / app doesn’t open on click?

Fixed behavior: auto-apply off, all work past first frame — app always opens first, then asks. A staged update surfaces as a visible restart prompt, never a silent stall. “Later” keeps it staged, re-prompts next launch.

## Is this better than the official blank WinUI app?

For a real app, yes. Blank = learning/minimal. DevTem = working foundation (updates, tray, settings, i18n, logging, release automation). Not competing with “hello world” — it’s the production starter for what blanks leave out on purpose.

## Common gotchas

- Always `-p:Platform=x64` (XAML compiler fails without it); build must be **0 warnings, 0 errors** (`MVVMTK0045` suppressed).
- Never `ApplicationData.LocalSettings` unpackaged — use `LocalSettingsStore` (`settings.json`).
- PowerShell array splats bind positionally — use `@{}` hashtables.
- `vpk` v1.x: `--icon` (not `--packIcon`); `-u/--packId`, `-v/--packVersion`.
- Velopack versions must keep increasing; same version → one channel only.
- Smoke tests need a quiet desktop (UIA reads occluded, clicks don’t); don’t overlap `dotnet test`/matrix with a running app (single-instance guard); version bumps trigger the what’s-new modal (harness dismisses it).
- Classic `.sln`, not `.slnx` (slnx can’t express x86/x64/ARM64 mapping → MSB4126).
- Retired code in `docs/archive/` is reference only.
- VS template cache: close VS → `dotnet new update` → reopen.

## Where to get help

- Issues: https://github.com/Fettah010/winui-3-easy-template/issues
- Logs: `%LocalAppData%\DevTemWinUi3\Logs\applog-*.log`
- Docs in repo: `docs/STATE.md` (facts), `docs/WORKFLOW.md` (done criteria), `docs/DECISIONS.md` (why), `docs/TEMPLATE-GUIDE.md` (§2d removal, §2c scaffolding, §5 releases)
