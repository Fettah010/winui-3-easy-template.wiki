# Contributing

1. Open an issue before substantial changes.
2. Keep app and `Templates/Project/` in sync **in the same commit** (verbatim where unconditioned; `#if (tray|updates|database)` + `DevTemWinUi3`-prefixed identifiers where flagged).
3. Run the relevant tier (`docs/WORKFLOW.md`): Fast (`build` 0/0 + `dotnet test`) every change; Matrix (`test-templates.ps1`, ~30 min) for any `Templates/**`; Pack (`build-msix -DryRun`) for manifest/csproj/Assets; Live UI (+ screenshot) for XAML/nav/theme/Settings; Workflow (`pwsh` parse + logic test) for `.github/workflows`. Then `Scripts/test-mirror-parity.ps1`.
4. Explain user-visible behavior in the PR. No secrets, generated artifacts, or unrelated cleanup.
5. New test files: scheme/identity-agnostic (`ProtocolService.Scheme`, never `devtem://`). New nav items get `AutomationId`s; new strings in all 3 dictionaries + coverage. Scripts that write outside the repo need `SupportsShouldProcess` (`set-app-icon.ps1` model). Analyzers are errors (see `Directory.Build.props`).
6. Update roadmap checkboxes in the same commit; refresh `docs/STATE.md` at session end. Agents: read `AGENTS.md` → `STATE.md` → `WORKFLOW.md` first; tree must be green before you; never commit/push/tag/PR without a direct user request.

See `AGENTS.md` + `docs/WORKFLOW.md` + `docs/template-contract.md` (authoritative template compatibility).
