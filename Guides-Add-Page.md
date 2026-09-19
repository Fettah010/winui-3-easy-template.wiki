# Guide: Add a Page

Two flows. **Flow A (one command) recommended.** Flow B = same pieces by hand.

## Flow A — one command

```powershell
.\Scripts\add-page.ps1 -Name Orders -Title "Order History" -Icon Shop
```

| Arg | Meaning | Default |
| --- | --- | --- |
| `-Name` | PascalCase, single word recommended | required |
| `-Title` | Page title + nav label | `-Name` |
| `-Icon` | WinUI `Symbol`: Home, Document, Shop, Mail, Calendar, People, Globe, Pictures, Video, Camera, Map, Phone | `Document` |

Script: scaffolds `devtem-page`, pastes EN + `TODO-translate` es/fr strings, registers VM, adds route + bound nav item, builds (0 warnings) + runs tests. Refuses dirty trees; rolls back on failure. Afterwards: grep `TODO-translate`, translate, run app, check nav.

Preview: `-WhatIf`.

## Flow B — manual (~5 min)

```powershell
dotnet new install .\Templates\Page
dotnet new devtem-page -n Orders --title "Order History" --icon Shop
```

Generates 5 files (`Sample` → `Orders`): `Pages/OrdersPage.xaml (+.xaml.cs)`, `ViewModels/OrdersPageViewModel.cs`, `Tests/.../OrdersPageViewModelTests.cs`, `OrdersPage.strings.md`. Then:

1. **Strings** — paste snippet into `Services/Localization/EnStrings.cs`, `EsStrings.cs`, `FrStrings.cs`; delete the `.strings.md` file (coverage test fails until all 3 have keys).
2. **DI** — in `ServiceLocator.Initialize()`: `services.AddTransient<OrdersPageViewModel>();`
3. **Route + nav** — in `MainWindow` (`<devtem:routes>` / `<devtem:nav-items>`): `RegisterRoute("orders", typeof(OrdersPage))` + `NavigationViewItem (Tag="orders", Content="{loc:Loc Key=NavOrders}", SymbolIcon Shop)`. Built-in Settings item still needs its explicit branch in `OnNavigated`.
4. **Verify** — `dotnet build -c Debug -p:Platform=x64` (0 warnings) + `dotnet test` (`Strings_AreTranslated` + `NavSymbol_MatchesChosenIcon` prove it).

Uninstall when done: `dotnet new uninstall .\Templates\Page`.

## The 6-step page contract (what the script enforces)

1. **XAML + code-behind** in `Pages/` following `HomePage`: root `Grid` → `ScrollViewer` (h-scrollbar `Disabled`) → viewport `Grid` → content `StackPanel` with `MaxWidth`.
2. **ViewModel** in `ViewModels/` (transient, `[ObservableProperty]`/`[RelayCommand]`), registered in `ServiceLocator`, resolved via `GetRequiredService<T>()` — never `new`.
3. **Navigation awareness**: implement `INavigationAware` (`Services/NavigationService.cs`), not `OnNavigatedTo` overrides.
4. **Strings**: `HomeTitle`-style keys in all 3 dictionaries, bound with `{loc:Loc Key=…}` (`Controls/LocExtension.cs`). State-driven text stays in code + refreshes on `LanguageChanged`.
5. **Route**: `RegisterRoute` + `NavigationViewItem` + selection-sync case.
6. **Responsive**: `ResponsiveLayout.ShouldUseNarrowPage(...)` in code-behind (`SizeChanged` → `e.NewSize.Width`; `Loaded`/`OnNavigatedTo` → `ActualWidth`); early-out when breakpoint unchanged; never `ColumnSpan` for stacking; button rows in `Controls/WrapPanel`.

Generated titles expose `AutomationProperties.AutomationId` (e.g. `OrdersTitleText`) for FlaUI.

## Removing sample content / whole pages

Sample blocks carry `devtem:optional:<id>` → `devtem:end:<id>` markers. Cut XAML range + companions named in the marker (code-behind lines, loc keys), run build + tests:

| Marker | What | Companions |
| --- | --- | --- |
| `home-features` | Home feature-cards grid | `FeatureCol1`/`FeatureCard2-4` in `HomePage.xaml.cs`, `HomeFeat*` keys |
| `about-tech` / `about-links` | About panels | `TechCol`/`LinksCol` lines in `AboutPage.xaml.cs`, `AboutCard*` keys |
| `settings-notify-test` | Settings test-toast card | `SendTestToastButton_Click`, `SettingsNotifyTest*` keys |
| `diagnostics-page` | Whole Diagnostics page | Route, nav item, page + VM + test files, `ServiceLocator` reg, `Diagnostics*` keys |

Whole-page removal = Diagnostics checklist: route, nav item (+ `OnNavigated` case), page files, VM (+ registration), VM tests, loc keys. See `docs/TEMPLATE-GUIDE.md` §2d.
