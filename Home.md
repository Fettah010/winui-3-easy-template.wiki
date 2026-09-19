# DevTem WinUI 3 — Wiki Home

<p align="center">
  <img src="https://github.com/Fettah010/winui-3-easy-template/raw/main/Assets/Logo.png" alt="DevTem logo" width="120" />
</p>

<p align="center">
  <a href="https://github.com/Fettah010/winui-3-easy-template/stargazers"><img src="https://img.shields.io/github/stars/Fettah010/winui-3-easy-template?style=for-the-badge" alt="GitHub Repo stars" /></a>
  <a href="https://www.nuget.org/packages/DevTem.Templates"><img src="https://img.shields.io/nuget/v/DevTem.Templates?style=for-the-badge&label=NuGet" alt="NuGet package version" /></a>
  <a href="https://github.com/Fettah010/winui-3-easy-template/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-67ac09?style=for-the-badge" alt="MIT license" /></a>
</p>

Production-ready **WinUI 3 starter template** for Windows desktop apps: a real app shell with updates, settings, diagnostics, and release automation already wired up.

> Documented version: app **0.0.26-beta**, template package **0.3.11** (`DevTem.Templates` on NuGet). Covers **beta and stable channels**.

## Start here

| Who you are | Go to |
| --- | --- |
| First time scaffolding an app | [[Getting-Started]] |
| Choosing flags (`--tray`, `--updates`, `--distribution`…) | [[Template-Options-and-Profiles]] |
| Adding a page, re-branding, adding a setting | [[Guides-Add-Page]], [[Guides-Branding-and-Assets]], [[Guides-Settings-and-Localization]] |
| Shipping: version bump, tag, MSIX/Store | [[Distribution-and-Releases]] |
| Understanding services, MVVM, layout rules | [[Architecture-and-Services]] |
| Logging, diagnostics page, DB layer | [[Diagnostics-and-Logging]] |
| Stuck: “only available for installed apps”, silent checks | [[FAQ-and-Troubleshooting]] |
| Opening a PR, template parity | [[Contributing]] |

## What ships out of the box

- WinUI 3 / Windows App SDK on **.NET 10** (`net10.0-windows10.0.19041.0`), unpackaged by default
- Mica shell + native title bar, overlay nav (`LeftCompact`), responsive breakpoints
- System tray (minimize-to-tray, single-instance activation)
- Auto-updates: **Velopack 1.2.0** by default; `basic` checker / `none`; `appinstaller` / `store` for `--distribution msix`
- First-run welcome (installers own setup choices; wizard page available but never auto-opens)
- Settings persisted to `%LocalAppData%\<Name>\settings.json` (never `ApplicationData.LocalSettings`)
- Logging via `AppLog` facade (Serilog file+console / MEL / none), 3-language UI (en-US, es-ES, fr-FR), SQLite + typed HTTP client, Sentry crash veneer (off by default)
- MVVM with CommunityToolkit.Mvvm (`[ObservableProperty]` / `[RelayCommand]`)
- Release pipeline: `Scripts/build-and-release.ps1` + `.github/workflows/release.yml`, parallel `gh` uploads

Every bullet except MVVM/Mica is a **scaffold-time choice** — see [[Template-Options-and-Profiles]].

## Screenshots

![Home](https://github.com/Fettah010/winui-3-easy-template/raw/main/docs/screenshots/home.png)
![Settings](https://github.com/Fettah010/winui-3-easy-template/raw/main/docs/screenshots/settings.png)
![In-app toast](https://github.com/Fettah010/winui-3-easy-template/raw/main/docs/screenshots/toast.png)

## Links

- Source: https://github.com/Fettah010/winui-3-easy-template
- Issues: https://github.com/Fettah010/winui-3-easy-template/issues
- NuGet: https://www.nuget.org/packages/DevTem.Templates
- License: MIT (`LICENSE` in repo)
