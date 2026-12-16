# Contributing

## Development Setup

Use Windows 10 or later and a .NET 10-capable editor. The SDK requirement is in [`global.json`](global.json). Run the local checks before opening a pull request:

```powershell
dotnet restore PttDictation.sln --locked-mode
dotnet test PttDictation.sln --configuration Release --no-restore
dotnet list PttDictation.sln package --vulnerable --include-transitive
dotnet restore tools/PttDictation.Capture/PttDictation.Capture.csproj --locked-mode
dotnet restore tools/PttDictation.Replay/PttDictation.Replay.csproj --locked-mode
python -B -m unittest discover -s tools/qwen-worker -p 'test_*.py' -v
python -B -m unittest discover -s tools/qwen-installer -p test_native_registration.py -v
python -B -m unittest discover -s tools/qwen-benchmark -p 'test_*.py' -v
```

When changing dependencies, run `dotnet restore --force-evaluate` on the solution and any affected standalone projects (Capture and Replay are outside the solution). Verify the resulting locks with the commands above. The model-free Python checks do not require model downloads, a GPU, or a microphone. See [browser cold-start CI](docs/browser-cold-start-ci.md) for the two browser gates and the docs-only PR exception.

## Visible test consent

Routine local tests run without showing windows. Intentionally visible Settings, tray, history, and overlay tests require opt-in, including tests that save through Settings: hotkey validation can show a message box even if the form began hidden. These tests skip without opt-in even if selected by name. Hidden construction, layout and other non-presenting tests still run.

Use the `VisibleUi` category and call `VisibleUiTestGate.RequireOptIn()` at the start of every new visible test, including tests using indirect helpers. Before showing a window for a screenshot, call `VisibleUiTestGate.ShouldCaptureScreenshot(path)`. A `PARAKEET_*_PREVIEW_PATH` or `PTT_*_PREVIEW_PATH` is a request, not permission; without opt-in, the requested capture skips the test before presentation.

Only on a separate desktop explicitly approved for visible tests, set the process-scoped `PTT_RUN_VISIBLE_UI_TESTS` to exactly `1`, run the selected tests, and remove it immediately afterward. Never persist it at user or machine scope. `true`, a generic `CI` variable, or a screenshot path is not opt-in. CI opts in on its disposable Windows runner. Leave opt-in unset for routine local verification.

Console test helpers use `UseShellExecute = false` and `CreateNoWindow = true` (PowerShell `Start-Process` helpers also use `-WindowStyle Hidden`). Do not launch the interactive application hidden or substitute scripted invocation for the [real tray gesture](AGENTS.md#live-settings-acceptance-gate).

## Local deployment

Test first, then publish to a separate staging directory and update only an authorized stable installation (PowerShell 7):

```powershell
dotnet publish src\PttDictation.App\PttDictation.App.csproj -c Release -r win-x64 --self-contained true -o publish\next-build
pwsh -File scripts\Update-LocalApp.ps1 -StagedPath publish\next-build
```

`Update-LocalApp.ps1` wraps the same engine used for online and offline public installs. The default destination is `%LOCALAPPDATA%\Programs\PttDictation`; pass the existing `-InstallDirectory` for a custom path. Never publish over the live directory, run a staged copy as the daily app, or relocate/delete an installation without explicit approval to relocate and migrate shortcuts. CI and other artifact builds publish separately without installing.

The installer rejects incomplete or linked packages, checks all installed SHA-256 hashes and verifies one normal process without arguments at the chosen path. It keeps a `.backup-*` and a `deployment-receipt.json`; on failure it attempts to restore and restart the prior package and reports recovery failures. Explorer's desktop automation broker launches the app independently of the updater's Windows job. If the broker is unavailable, deployment fails rather than falling back to an inherited launch.

Inspect without restarting or replacing files:

```powershell
pwsh -File scripts\Update-LocalApp.ps1 -VerifyOnly [-InstallDirectory <existing-install-directory>]
```

This reports process IDs (empty if stopped) and verifies receipt hashes when present. A missing receipt is not a verified deployment. Files and processes do not prove tray, hotkey, or Windows sign-in behavior.

## Installer and release verification

Run the regression scripts against disposable packages and simulated process boundaries, not the live installation:

```powershell
pwsh -File scripts\Test-LocalAppDeployment.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\Test-ReleaseInstaller.ps1
pwsh -File scripts\Test-QwenInstallation.ps1
```

The public installer suite runs in CI and release validation under Windows PowerShell 5.1, the minimum supported version. Separate release acceptance uses assets from the actual public latest-release URLs and verifies the checksum, build provenance and downloaded installer at the selected stable path. See [release verification](README.md#release-verification) for the ZIP checksum command, SBOM and attestation. Consider code signing for broad distribution.

## Pull Requests

- Keep changes focused; add behavior tests through public interfaces when behavior changes.
- Keep generated `publish\`, `bin\` and `obj\` output out of Git.
- Update [README.md](README.md) for changes to setup, behavior, downloads or releases, and [SECURITY.md](SECURITY.md) for changes to clipboard, retention, download or local override boundaries.
