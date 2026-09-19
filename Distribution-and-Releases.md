# Distribution and Releases

Covers **both channels**: `vX.Y.Z-beta` → beta, plain `vX.Y.Z` → stable. Velopack versions must keep increasing — each beta bumps the patch.

## Branches

```
main          ← development (latest code, always work here)
├── beta      ← points to latest beta release commit
└── stable    ← points to latest stable release commit
```

Never commit directly to `beta`/`stable` — release process moves them. Channels ≠ git branches: channels are separate Velopack feeds; branches just track release commits.

## Release runbook (maintainer, after green main)

```powershell
# 1. Bump <Version>/<AssemblyVersion>/<FileVersion> in sync + <InformationalVersion>
#    beta carries -beta suffix (fresh installs default to beta channel), stable is plain
#    Helper: Scripts/bump-version.ps1 (csproj pair + CITATION + CHANGELOG stub; NuGet pkg stays independent)

# 2. Commit + push main, then tag (pick ONE channel):
git tag v0.0.27-beta
git push origin v0.0.27-beta
# OR
git tag v1.0.0
git push origin v1.0.0

# 3. CI (release.yml) builds, packs, publishes to GitHub Releases + releases.<channel>.json feed

# 4. Move the channel pointer:
git branch -f beta v0.0.27-beta
git push origin beta --force
# OR
git branch -f stable v1.0.0
git push origin stable --force

# 5. Template package (separate tag → templates-publish.yml → NuGet via OIDC):
git tag templates-v0.3.11
git push origin templates-v0.3.11
```

CI triggers: tag push `v*` or manual `workflow_dispatch`. Never push a tag to “test CI” — use the Workflow tier (`pwsh` parse + logic test). Delete old releases manually on GitHub (release → Delete).

## How updates behave (0.0.26-beta)

- App opens first, then asks — Velopack auto-apply off, all update work past first frame.
- Surfaces: in-app toast cards (`NotificationService` + `Controls/NotificationCard`) for checking/up-to-date/not-installed; native `ContentDialog`s (`UpdateDialogService` over `UpdateCenterViewModel`) for available/download-progress/ready-restart.
- Check button disables with “Checking…” for the whole check; every stage logs to `%LocalAppData%\DevTemWinUi3\Logs\applog-*.log` (dropped toasts + not-ready window included).
- Settings → Notifications → **Show test toast** proves cards render independent of updates.
- Settings “Install updates automatically” (default on): off = popup asks before downloading. “Later” stages the download, re-prompts next launch — never applies at startup.
- `BasicGithubUpdateService` (`--updates basic`): zero-dependency GitHub-releases checker behind the same `IUpdateService` seam.
- Unpackaged (`dotnet run`) short-circuits with “updates are only available for installed apps” + 30s feed timeout (no infinite checking).

## Local build-and-release script

`Scripts/build-and-release.ps1` is the **single source of truth**: `vpk` packs, `Scripts/Invoke-GithubParallelUpload.ps1` uploads (`gh`, one job per asset, 3× retry). Serial `vpk upload github` crawls (~2–3 Mbps, ~270 MB → ~1h, timeouts); parallel lands ~11 min. `Portable.zip` is packed locally but no longer uploaded unless `-IncludePortableZip` (~340 MB/28 min → ~230 MB/~18 min).

## Code signing (before distributing)

Unsigned installers trip SmartScreen. Velopack signs every PE it packs when you pass signtool args:

```powershell
vpk pack ... --signParams "/fd SHA256 /td SHA256 /f C:\certs\app.pfx /tr http://timestamp.digicert.com"
```

- Absolute paths; get signing working on one binary with signtool first; secrets in env (`VPK_*`, e.g. `VPK_SIGN_PARAMS`), PFX base64 in a GitHub secret for CI; `--signTemplate "<cmd> {{file}}"` for custom signers; `--azureTrustedSignFile` for Azure Trusted Signing.
- Test self-signed (`New-SelfSignedCertificate` → Trusted People). Reputation ≠ validity: new certs still warn until trust builds; EV skips the queue, OV waits it out.
- `build-and-release.ps1` does not sign today — extend its `vpk pack` call once you hold a cert.

## MSIX (sideload or Store)

Replaces the Velopack installer, not the app: packaged runs report “not installed” by design (Store/AppInstaller owns updates); registry autostart N/A — manifest registers a disabled `StartupTask`; app disables its autostart toggle when `AppInfo.IsPackaged`.

```powershell
powershell -File Scripts/build-msix.ps1 -DryRun     # validate without SDK
powershell -File Scripts/build-msix.ps1 -Validate   # pre-flight
powershell -File Scripts/build-msix.ps1 -Publisher "CN=Acme" -CertificatePath C:\certs\app.pfx -CertificatePassword "secret"
# + -AppInstaller (native .appinstaller feed, schema 2021) / -StoreUpload (.msixupload) / publish-store.ps1 / submit-store.ps1
```

- `Publisher` MUST match cert subject. Unsigned packages validate but can’t install — sign even self-signed for testing.
- Store preset: `--distribution msix --updates store --setup false`. Dual-track: one `portable + velopack` binary serves GitHub + Store; every tag packs the Store upload when `DEVTEM_MSIX_PUBLISHER` is set (`docs/distribution-dual.md`).
- CI proves the pipeline with an ephemeral self-signed cert. PowerShell 7 note: `Compress-Archive` rejects non-`.zip` destinations — zip to temp name then move over `.msixupload` (fixed in-repo, CI-proved by `msix` leg).
- Packaged proof on a kit machine (WACK) is still manual.
