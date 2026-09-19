# Guide: Settings and Localization

## Add a setting (3 steps)

1. Key + property in `Services/SettingsService.cs` (backed by `LocalSettingsStore` → `%LocalAppData%\<Name>\settings.json`).
   > Never use `ApplicationData.LocalSettings` — it does not persist unpackaged (no `settings.dat` ever written).
2. `[ObservableProperty]` in the page ViewModel with a guarded change handler (see `SettingsPageViewModel`: load without side effects, ignore invalid values).
3. `SettingsCard` in `SettingsPage.xaml` with localized header/description.

Settings page today: theme selector, update channel, auto-check toggle, app info. Backup: reset-to-defaults + JSON export/import (theme, channel, tray, auto-check, language) via `SettingsBackupService` + `FilePickerService` (WinRT pickers with window association for unpackaged apps).

## Localization (en-US, es-ES, fr-FR; or English-only)

- Dictionaries: `Services/Localization/{En,Es,Fr}Strings.cs` (one file per language, no hardcoded versions).
- Lookup + language state: `Services/LocalizationService.cs` (INPC indexer for XAML binding, persisted choice).
- XAML binding: `{loc:Loc Key=…}` (`Controls/LocExtension.cs`) — one-way binding, live on language switch.
- State-driven text (busy states, composed status): stays in code, refreshes on `LanguageChanged` — see `SettingsPage`/`DiagnosticsPage`.
- `--localization false` = English-only UI (picker hides itself).
- New strings go in **all 3** dictionaries + `LocalizationCoverageTests`; unused keys are harmless at runtime but break coverage — remove them.

## Theme

`ThemeService` + `WindowChromeService` (Mica, title bar, theme-aware colors/icon). Tray + title-bar icons follow theme (`app-light/dark.ico`, `app.ico` fallback).

## Layout rules (learned the hard way)

- Content width must NEVER depend on content length (translations shift layout): viewport `Grid` → `Stretch` `StackPanel` with `MaxWidth`.
- Text always `TextWrapping="Wrap"`; rows either fit provably or use `Controls/WrapPanel` (+ `WrapLayout`, pure unit-tested math); `ScrollViewer` h-scrollbar `Disabled`.
- Breakpoints single-sourced in `Services/Helpers/ResponsiveLayout.cs` (unit-tested): min window 720×540, compact pane <860, narrow page <700.
- Nav pane is an **overlay** (`LeftCompact`) — toggles reflow nothing; breakpoints fire on window resizes only.
- Verify: switch EN ↔ ES at 900px and 1920px; card edges must be pixel-identical.
