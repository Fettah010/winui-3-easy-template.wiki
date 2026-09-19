# Template Options and Profiles

One composable template. All flags default **on**; pass `false` / alternate values to drop.

## Project template

```powershell
dotnet new devtem-winui -n AcmeDesk --displayName "Acme Desk" --company "Acme" `
  --repo "acme/desk-app" --scheme "acme://" `
  --tray false --updates none --database false --http false --health false `
  --logging none --crash false --localization false --tests false --attribution false
```

| Flag | Values / meaning |
| --- | --- |
| `--tray/--database/--http/--health/--crash/--localization/--tests` | Feature on/off (`false` drops it) |
| `--updates` | `velopack` (default) · `basic` (zero-dep GitHub checker) · `none` · `appinstaller` / `store` (msix-only) |
| `--logging` | `serilog` (default: console + rolling file 14 days) · `mel` (debugger + Event Log) · `none`. App code always logs via `AppLog` facade |
| `--distribution` | `portable` (default, unpackaged) · `msix` (packaged, Store or sideload) |
| `--setup` | First-run wizard (`false` drops; portable-only, ignored for msix) |
| `--publisher` | MSIX Publisher ID (Partner Center ID or cert subject) |
| `--attribution` | Keep one-line DevTem source comment in `DevTemAttribution.cs` |

List at scaffold time: `dotnet new devtem-winui --help`. Per-scaffold record: `docs/FEATURES.md` + `template-features.json`.

## Stable starter profiles (docs presets, not separate symbols)

| Profile | Flags | Result |
| --- | --- | --- |
| Minimal | `--tray false --updates none --database false --http false --health false --logging none --crash false --localization false --tests false --attribution false` | Shell + settings, English UI |
| Desktop | `--updates none --database false --http false` | Minimal + tray + desktop notifications |
| Production | no overrides | All optional services + release tooling |
| Store | `--distribution msix --updates store --setup false` | Packaged MSIX for Store (tray valid packaged; autostart → `StartupTask`) |
| Dual | Production defaults + `--publisher "CN=Your-ID"` | One binary: GitHub (Velopack) + Store (same MSIX); see `distribution-dual.md` |

Individual flags always win over a preset.

## How flags work

- **Files**: excluded per flag via `sources.modifiers` in `template.json`
- **Code**: `#if (tray|setup|...)` + `#if (updates == 'velopack')` value comparisons (engine only evaluates markers in `.cs`)
- **Packages**: `Build/Features.*.props` imported with `Exists` guards — one static csproj serves every combo
- **UI**: no markers in `.xaml` (engine ignores them) → `Services/AppFeatures.cs` gates visibility; `HomePage` fills its card grid from visible cards
- **Docs**: `README`/`AGENTS` rows carry `(feature)` qualifiers

## Page item template

```powershell
dotnet new devtem-page -n Orders --title "Order History" --icon Shop
# -Route must be lowercase kebab-case, unique. One-command integration:
.\Scripts\add-page.ps1 -Name Orders -Route orders -Title "Order History" -Icon Shop
```

Emits Page + code-behind + transient VM + MSTest stub + 3-language strings snippet. Detail: [[Guides-Add-Page]].

## Releasing template updates

```powershell
git tag templates-v0.3.5
git tag templates-v0.3.11
git push origin templates-v0.3.11
# CI templates-publish.yml: dotnet pack -p:Version=0.3.11 → NuGet (OIDC trusted publishing, no API key)
```

Local dry run: `dotnet pack Packaging/DevTem.Templates -o nupkgs`, install the file, scaffold once. Every push touching `Templates/` runs the scaffold matrix (`Scripts/test-templates.ps1`, ~21 combos, 0 warnings).

## Why DevTem vs blanks

| Option | Best for | DevTem tradeoff |
| --- | --- | --- |
| Official `dotnet new` WinUI blank | Learning WinUI basics | Not a production starter — no shell/updates/tray/settings/diagnostics |
| Template Studio | Visual scaffolding | More wizard-driven, less code-first |
| DevTem | Real-world desktop starter | Curated defaults; composable at scaffold time |
