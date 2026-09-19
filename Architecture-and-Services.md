# Architecture and Services — full reference

App entry: `Program.cs` (`LoggingService.Initialize()`, `VelopackApp.Build()`, global handlers) → `App.xaml(.cs)` (UI-thread logging, splash → window → protocol) → `MainWindow.xaml(.cs)` (composition root: routes, state, wiring).

MVVM: CommunityToolkit.Mvvm 8.4.2 (`[ObservableProperty]` / `[RelayCommand]`). DI: `Services/ServiceLocator.cs` (`<devtem:services>` marker). Tests: MSTest headless (`Tests/`) + FlaUI smoke (`UI/DevTemWinUi3.SmokeTests/`).

## Services

| Service | File | Purpose / notes |
| --- | --- | --- |
| WindowChromeService | `Services/WindowChromeService.cs` (+ `Native/` P/Invoke) | Mica, title bar, theme-aware colors/icon, native min size (720×540), entrance animation |
| WindowActivator | `Services/WindowActivator.cs` | Single show-and-activate path (tray, toast, second instance) |
| SystemTrayService | `Services/SystemTrayService.cs` (+ `Native/TrayNative.cs`) | Minimize-to-tray icon/window/menu; autostart in `AutoStartService` |
| NavigationService | `Services/NavigationService.cs` | `RegisterRoute` + `INavigationAware` (use instead of `OnNavigatedTo`) |
| UpdateService | `Services/UpdateService.cs` | Velopack `UpdateManager` behind `IUpdateService` (holds pending update; VMs/tests never touch Velopack types). `PendingRestartVersion`, auto-apply off |
| BasicGithubUpdateService | `Services/BasicGithubUpdateService.cs` | Zero-dep checker behind same `IUpdateService` (`--updates basic`) |
| BackgroundUpdateService | `Services/BackgroundUpdateService.cs` | Deferred DB init, check, periodic loop (auto-install vs ask, metered guard) |
| UpdateDialogService | `Services/UpdateDialogService.cs` | Toasts + native dialogs over `UpdateCenterViewModel` (UI-bound, never-throw, UI-thread marshalled) |
| FirstRunService / FirstRunDialogService | `Services/FirstRun*.cs` | Welcome / what’s-new; `ShouldShowSetupWizard()` retired to false — installer owns setup |
| SetupWizardService | `Services/SetupWizardService.cs` | Data dir, shortcuts, launch-at-login (never-throw) |
| SettingsService | `Services/SettingsService.cs` | Theme/channel/etc. via `LocalSettingsStore` (`settings.json`) |
| SettingsBackupService | `Services/SettingsBackupService.cs` | Reset-to-defaults + JSON export/import |
| LocalSettingsStore | `Services/LocalSettingsStore.cs` | JSON file store (debounced coalesced writes) |
| AppPaths | `Services/AppPaths.cs` | `%LocalAppData%\<Name>` portable vs package `LocalFolder` |
| AppFeatures | `Services/AppFeatures.cs` | Scaffold flags (distribution/setup/update mode); gates XAML-free UI. `Build/Features.Distribution.props` emits invalid-combo errors |
| AppInfo (+ Helpers/AppMetadata) | `Services/Helpers/AppInfo.cs` | Version accessors, `IsPackaged`, `IsExternallyManaged` (slim update surface when packaged) |
| ProductConfiguration | `Services/Configuration/ProductConfiguration.cs` | Secret-free defaults + `DEVTEM_*` env overrides |
| LoggingService / AppLog | `Services/LoggingService.cs`, `AppLog.cs` | Backends (Serilog/MEL/none); `Logs/applog-YYYYMMDD.log` on Serilog only; startup identity line (version+binary+packaged) |
| CrashReportingService | `Services/CrashReportingService.cs` (+ `SentryCrashReporter.cs`, `ICrashReporter`) | DSN-gated, off by default, `--crash false` drops; hooks in `Program.cs` + `App.xaml.cs` |
| LocalizationService | `Services/LocalizationService.cs` (+ `Localization/{En,Es,Fr}Strings.cs`) | Lookup + language state, INPC indexer |
| NotificationService | `Services/NotificationService.cs` | In-app toast cards (bottom-right host, bounded cancellable) |
| DesktopToastService | `Services/DesktopToastService.cs` | OS Action Center toasts; click reopens app |
| ToastPolicy | `Services/ToastPolicy.cs` | Toast drop/suppression rules (logged) |
| ThemeService | `Services/ThemeService.cs` | Persisted theme |
| DatabaseService / DatabaseInitializer | `Services/Database*.cs` | SQLite WAL + busy-timeout, retryable idempotent init, `schema_version` migrations, `IRepository<T>` |
| ApiService | `Services/ApiService.cs` | Typed HTTP client + retry handler + `ApiResult<T>` |
| DiagnosticsService | `Services/DiagnosticsService.cs` | Status snapshot, event ring buffer (O(1)), startup traces |
| FilePickerService | `Services/FilePickerService.cs` | WinRT save/open with window association (unpackaged) |
| ProtocolService | `Services/ProtocolService.cs` | `devtem://` parsing, `Scheme` property (tests use this, never hardcode) |
| WindowStateService | `Services/WindowStateService.cs` | Window state persistence |
| StartupBudgets / LaunchAnimations / ProgressThrottler | `Services/StartupBudgets.cs`, etc. | Startup-budget guardrails, completion-driven splash/chrome, throttled progress |
| Abstractions | `Services/Abstractions/` | `IUpdateService` / `UpdateCheckResult` / `IFilePickerService` seams for VM testability |

## ViewModels (all headless-tested)

`UpdateCenterViewModel` (update-flow state, null-tolerant), `SetupWizardViewModel` (step math + choices), `SettingsPageViewModel`, per-page VMs (transient). Pure logic covered headless; OS-touching code stays untested behind never-throw guards.

## Controls

- `Controls/UpdatePopup.xaml(.cs)` — legacy animated popup (kept wired but hidden; 0.0.12+ uses toasts + native dialogs)
- `Controls/NotificationCard.xaml(.cs)` — toast visuals (lifetime in `NotificationService`)
- `Controls/LocExtension.cs` — `{loc:Loc Key=…}` markup extension
- `Controls/WrapPanel.cs` + `WrapLayout.cs` — dependency-free wrap (unit-tested math)
- `Services/Helpers/ResponsiveLayout.cs` — breakpoints + DPI math

> Retired: `Pages/UpdatesPage.*` lives in `docs/archive/updates-legacy/` (reference only, never resurrect into `Pages/`).

## Key files / layout

```
Program.cs, App.xaml(.cs), MainWindow.xaml(.cs), SplashScreen.xaml(.cs)
Pages/ (Home, Settings, SetupWizard, Diagnostics, About)
Services/ (+ Native/, Abstractions/, Helpers/, Localization/, Configuration/)
Controls/ ViewModels/ Templates/Project/ Templates/Page/
Packaging/ (MSIX manifest, DevTem.Templates nuspec) Scripts/ .github/workflows/
Tests/ UI/DevTemWinUi3.SmokeTests/ docs/ Build/
```

Single sources of truth: `Scripts/build-and-release.ps1` (release), `docs/STATE.md` (current facts), `docs/WORKFLOW.md` (definition-of-done), `docs/DECISIONS.md` (why), `docs/template-contract.md` (template compatibility).
