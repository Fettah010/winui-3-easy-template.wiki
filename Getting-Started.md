# Getting Started

For **new users**: install the template, scaffold an app, run it.

## Prerequisites

- Windows 10 19041+ / Windows 11, Visual Studio 2022 17.8+ with WinUI workload (or .NET 10 SDK + Windows App SDK)
- PowerShell 5.1+ (7 also works, see MSIX note in [[Distribution-and-Releases]])
- Build with explicit platform — XAML compiler fails without it

## 1. Install the template

```powershell
dotnet new install DevTem.Templates
```

Update later with:

```powershell
dotnet new update --check-only
dotnet new update
```

> VS caches templates: close VS → `dotnet new update` (or uninstall + reinstall) → reopen. `devtem-winui` appears in File → New → Project; `devtem-page` is CLI-only by engine design.

## 2. Scaffold a full app

```powershell
dotnet new devtem-winui -n AcmeDesk --displayName "Acme Desk" --company "Acme" --repo "acme/desk-app" --scheme "acme://"
```

| Param | Meaning | Example |
| --- | --- | --- |
| `-n` | Namespace, mutex/registry/folders | `AcmeDesk` |
| `--displayName` | Titles, toasts, installer | `Acme Desk` |
| `--company` | Pack author | `Acme` |
| `--repo` | GitHub `org/name` (feeds, links, CI) | `acme/desk-app` |
| `--scheme` | Deep-link scheme (`acme://`) | `acme://` |

See [[Template-Options-and-Profiles]] for all `--tray/--database/--http/--health/--crash/--localization/--tests/--updates/--logging/--distribution/--setup` flags.

## 3. Run the repo app locally

```powershell
dotnet build -c Debug -p:Platform=x64   # must be 0 warnings, 0 errors
dotnet run -c Debug -p:Platform=x64
```

- `dotnet run` = unpackaged → updates report “only available for installed apps” (correct, see [[FAQ-and-Troubleshooting]]).
- Installed build (Start menu / `setup.exe`) = real update checks.
- Dev loop: `Scripts\run-app.ps1` (target of the `DevTem-WinUI 3 (Dev)` desktop shortcut), or `Scripts\create-shortcut.ps1` to recreate shortcuts.

## 4. First re-brand (do this first in your scaffold)

```powershell
.\Scripts\init-template.ps1 -AppName "Acme Desk" -Company "Acme" -RepoUrl "https://github.com/acme/desk-app" -Scheme "acme://"
```

Then `Scripts\set-app-icon.ps1 -Source C:\art\logo.png` (square PNG, 1024 rec. / 512 min, transparent, ~80% safe margins). Full recipe: [[Guides-Branding-and-Assets]].

## 5. Add your first page

```powershell
.\Scripts\add-page.ps1 -Name Orders -Title "Order History" -Icon Shop
```

Full 6-step contract + manual flow: [[Guides-Add-Page]].

## Next

- [[Template-Options-and-Profiles]] — pick Minimal / Desktop / Production / Store / Dual
- [[Distribution-and-Releases]] — when you’re ready to ship a tag
- [[FAQ-and-Troubleshooting]] — if check-for-updates is silent
