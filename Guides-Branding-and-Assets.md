# Guide: Branding and Assets

## 1. Rename (do this first)

Identity lives in two layers. Code surfaces read `Services/Helpers/AppMetadata.cs`; text/XAML surfaces are replaced by `Scripts/init-template.ps1` (also verifies zero leftovers).

| Token | Meaning | Example |
| --- | --- | --- |
| `DevTemWinUi3` | Namespace, mutex/event, registry, settings folder | `AcmeDesk` |
| `DevTem-WinUI 3` | Display name (titles, toasts, installer) | `Acme Desk` |
| `Fettah010/winui-3-easy-template` | GitHub repo (feeds, links, CI) | `acme/desk-app` |
| `Fettah` | Pack author | `Acme` |
| `devtem://` (+ `Name="devtem"` in MSIX manifest) | Deep-link URI scheme | `acme://` |

```powershell
.\Scripts\init-template.ps1 -AppName "Acme Desk" -Company "Acme" -RepoUrl "https://github.com/acme/desk-app" -Scheme "acme://"
```

Frozen on purpose: `docs/archive/` and the guide itself. After moving the repo, re-run `Scripts/create-shortcut.ps1`.

Test files are scheme/identity-agnostic (use `ProtocolService.Scheme`, never hardcode `devtem://`) — matrix proves with `acme://`.

## 2. App icons (one command)

```powershell
.\Scripts\set-app-icon.ps1 -Source C:\art\logo.png
```

- Source: square PNG, 1024 rec. / 512 min, transparent, logo inside ~80% safe margins (tight art clips in circular hosts)
- Writes: `Assets/app.ico` (16–256, taskbar/title/installer/tray/shortcuts) + `app-light.ico`/`app-dark.ico` + `Assets/Logo.png` (256: splash/Home/About) + `Logo-64/48/32/16.png`; verifies by read-back; backups to `.icon-backup\<timestamp>\` (git-ignored)
- Preview: `-WhatIf`; dry-run dir: `-AssetsDir`; invalid path/ext/aspect/dims fail before writes
- MSIX tiles: rendered from `Assets/Logo.png` at pack time by `build-msix.ps1` — never hand-edit

| Source | Generated | Used by |
| --- | --- | --- |
| Square PNG | `Assets/app.ico` | Taskbar, title bar, installer, tray, shortcuts |
| | `app-light/dark.ico` | Theme-aware tray/title (`app.ico` fallback) |
| | `Logo.png` + `Logo-16/32/48/64` | Splash, Home hero, About, title bar (32), cards |
| `Logo.png` at pack time | MSIX tiles (StoreLogo, Square44/150, Wide310, SplashScreen) | `build-msix.ps1` |

`Assets/app.ico` is the single source for `vpk --icon`.

## 3. Configuration and extension seams

`Services/Configuration/ProductConfiguration.cs` (secret-free defaults + `DEVTEM_*` env overrides; env wins, empty falls back; never commit DSNs/tokens):

- `PrimaryColor` / `AccentColor` (`#RRGGBB`) — brand theme extension
- `SupportUrl`, `PrivacyUrl`, `UpdateFeedUrl` — deployment placeholders
- `SentryDsn`, `SentryEnvironment`, `SentryRelease` — optional crash reporting

Stable markers for safe extension (use these, don’t edit infra registration/nav lifecycle):

- `<devtem:services>` in `Services/ServiceLocator.cs`
- `<devtem:routes>` in `MainWindow.xaml.cs`
- `<devtem:nav-items>` in `MainWindow.xaml` (mode, items, selection)
- `Services/SettingsService.cs`, `Services/Localization/{En,Es,Fr}Strings.cs`

## 4. Deep links

End-to-end: `devtem://` parsing → per-user HKCU self-registration on first run → single-instance handoff → MSIX protocol extension. Manual: `Scripts/register-protocol.ps1` (supports `-WhatIf`).
