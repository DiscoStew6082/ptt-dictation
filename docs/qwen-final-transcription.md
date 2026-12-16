# Qwen final transcription

Select **Qwen3-ASR 1.7B (CPU or CUDA)** under **Final recognition** and save Settings. Qwen runs after Stop, while Parakeet still provides live preview. Settings apply to the next recording. The Parakeet CPU/CUDA setting is independent.

When selected, the local Qwen worker preloads in the background and is reused. Parakeet-only startup does not download Qwen. Cancelling a Qwen request retires its worker; the next request may reload. Switching engines does not cancel an in-progress final transcription. On a Qwen error, the app reports the error and retains available preview text instead of claiming Qwen succeeded.

Keep the original textbox available through final recognition. If it is no longer safe to replace text, the completed transcript remains in Session History. See [project status](project-status.md) for the installed/source/release distinction and dated user acceptance.

## Local setup

Open **Settings**, select Qwen under **Final recognition**, and choose **Download Qwen**. The same action installs the standard backend and automatically adds native acceleration on supported hardware; no source checkout or registration script is needed. Setup reports progress and supports **Cancel**. Once ready, keep Qwen selected and save Settings to use it for final recognition; installation does not change the selected final engine by itself.

If Qwen is already installed, choose **Check Qwen setup** to check hardware and add native acceleration. It reuses verified assets and repairs a missing/broken runtime without modifying an existing user-owned Python environment. Automatic native setup requires Windows x64, NVIDIA CUDA device 0 with at least 8 GiB VRAM and compute capability 8.0 or newer, and a driver exposing CUDA API version 12.4 or newer. Unsupported hardware keeps the standard backend. If hardware detection temporarily fails or native warmup fails, setup displays the standard fallback and the reason; **Check Qwen setup** can retry later.

Automatic hardware detection requires `CUDA_VISIBLE_DEVICES` to be unset. If you use that environment override, clear it and restart the app before choosing **Check Qwen setup**, or retain the standard backend.

Setup reuses a verified model and compatible runtime, without replacing a user-owned Python environment. The standard check validates the runtime and offline processor; native activation additionally requires real model warmup.

Managed setup uses a private directory under `%LOCALAPPDATA%\PttDictation\qwen`, including [Astral's portable Windows Python](https://github.com/astral-sh/python-build-standalone/releases/tag/20260901), without global Python or PATH changes. The HF model is about 4.1 GB plus runtime and wheels. Native adds about 5.4 GB of downloads and 5.9 GB installed; allow room for staging and caches. None of these assets are bundled in the app ZIP. See the pinned [standard assets](../tools/qwen-installer/assets.json), [wheels](../tools/qwen-installer/requirements-win-cpu.txt), and [native assets](../tools/qwen-installer/native-assets.json) for exact versions, sources and hashes. Setup uses hash-checked binary wheels without unpinned dependency resolution. It installs CPU PyTorch for standard and long-recording fallback, not for native CUDA inference.

Completed downloads are reused and partial model downloads can resume when supported. Cancellation stops only setup-owned processes; incomplete assets are not activated. A busy recognizer can defer a registration switch: finish recognition before retrying **Check Qwen setup**. Disabled native registration is retained for recovery.

Manual registration remains available for an already provisioned trusted local environment:

```powershell
pwsh -File scripts/Register-QwenInstallation.ps1 -PythonPath 'C:\Qwen\runtime\Scripts\python.exe' -ModelPath 'C:\Qwen\models\qwen3-asr-1.7b-hf'
```

This advanced route downloads nothing and does not change the active engine. `-ValidateOnly` checks the supplied installation without registering it.

Both transcription engines operate locally. The standard Hugging Face worker forces offline model loading and does not bind a network port. Its owned Windows job releases the worker even if the app exits abruptly. Worker failure, malformed responses, wrong response IDs, startup timeout, and request timeout do not yield a fabricated successful transcript. CPU-capable deadlines allow five minutes for startup and ten minutes for each final request; cancellation remains available and retires the worker. A later request can start a fresh worker.

## Native CUDA inference

On supported hardware, setup installs Qwen3-ASR 1.7B BF16 for a resident
llama.cpp server. Python remains a standard-library adapter for the existing
JSON-lines protocol; ordinary model inference runs in native code. Parakeet
preview, the selected final engine, hotkeys and insertion behavior remain the
same. See the [latency evaluation](research/qwen-latency-2026-10-26.md) for measured
results and the limits of the quality comparison.

The in-app setup validates native file sizes and SHA-256 hashes and verifies
real warmup before activation. The model remains Qwen3-ASR 1.7B BF16. Current
setup is automatic; the [v0.1.4 package](releases/v0.1.4.md) still needs manual
native registration. Follow the instructions for the installed release.

For advanced manual registration only, the application ZIP contains
the worker adapters, not the registration script or large native assets. Download
and extract the **Source code (zip)** for the same release tag, or check out that
tag, to obtain `scripts/Register-QwenNativeInstallation.ps1` together with its
matching `tools/qwen-installer/native-assets.json`. Keep their source-directory
layout. After obtaining the exact assets listed in that manifest, run from the
extracted source root:

```powershell
pwsh -File scripts/Register-QwenNativeInstallation.ps1 -SourceDirectory 'C:\Qwen\downloaded-native' -InstallDirectory 'C:\Qwen\native'
```

The source directory contains the two GGUF files and a `bin` directory containing
the listed runtime files. The script downloads nothing. It checks every pinned
file's size and SHA-256, stages into a temporary sibling, verifies the copy, then
moves it to the permanent asset directory. `-StageOnly` installs verified assets
without activating them; `-ValidateOnly` checks the source only. Do not register
assets inside a disposable checkout or benchmark directory.

Manual registration writes `qwen-native-installation.json` alongside the existing
`qwen-installation.json`, preserving the original model and runtime. Restart the
canonical app normally after manual registration. Without a native registration,
the standard CPU/CUDA worker remains in use. To restore that route manually,
rename the native manifest and restart normally; a later **Check Qwen setup** may
enable native acceleration again after successful validation.

The native server binds only to `127.0.0.1`, uses a random port and per-process
authentication key, disables its web interface and logs, and sends no audio to
external services. The adapter disables HTTP proxies and redirects. Before
loading any children, it identifies its actual interpreter process and waits
for the application to establish job ownership. Owned jobs also contain the
native server and any fallback process, including through cancellation or an
abrupt parent exit.

The native path has bounded context. Recordings over five minutes unload it and use the original whole-recording worker, preserving the full audio rather than cropping it. The managed fallback runs on CPU; an existing validated CUDA PyTorch environment retains its CUDA fallback. The next shorter recording can reload native inference. Long recordings do not receive the native speedup and may still exceed time, memory or token limits.

## Silence and long recordings

Workers accept complete PCM16 mono 16 kHz WAV. Exact or near-digital silence can return empty before inference; this is not a general voice-activity detector. Exhausting the output limit fails explicitly instead of returning a silently truncated transcript.

## Verification

Use [Contributing](../CONTRIBUTING.md#development-setup) for model-free .NET/Python checks and the [Qwen registration regression](../CONTRIBUTING.md#installer-and-release-verification). Those tests do not perform the separately chosen real downloads, model inference or tray interaction below.

To verify real setup from an empty, isolated app-data directory, build the replay
tool and run the explicit download probe:

```powershell
dotnet run --project tools/PttDictation.Replay -c Release -- --qwen-setup-probe C:\Probes\fresh-qwen C:\Probes\fresh-qwen-report
```

Both directories must be empty and separate from the daily app's data. This uses
the production installer, real hardware detection, downloads, package checks and
native model warmup without injected substitutes. It then repeats setup to check
asset/runtime reuse and writes a bounded report plus a benchmark command. Allow
the download space described above and avoid competing GPU workloads. This is
installer code-path evidence; it does not exercise the tray or Settings gestures.

A real local-model pipeline replay is also available:

```powershell
dotnet run --project tools/PttDictation.Replay -c Release -- --qwen-probe C:\Probes\configuration.json C:\Probes\results
```

The configuration contains `pythonPath`, `qwenModelPath`, `workerPath`, `parakeetRuntimePath`, `parakeetModelPath`, and `samples` (each with `id`, `path`, and optional `expectedFragment`). To probe native inference, set `workerPath` to `native_qwen.py` and supply `nativeConfigPath` pointing to its optional manifest. It opens no microphone or textbox, changes no app settings, and starts its own recognizer workers. It verifies actual Parakeet previews followed by Qwen finals, near-silence, cancelling real inference, and recovery after cancellation and malformed audio. Output includes private transcripts: keep it in an ignored local directory. This is production code-path evidence, not proof of the user's exact native hotkey/textbox interaction.

## Historical rollback snapshots from the local Qwen trial

For an engine-only rollback, select Parakeet in Settings and save. For package recovery, use the existing stable path and the [deployment receipt and updater backup](../CONTRIBUTING.md#local-deployment).

`Rollback-Qwen.cmd` and `Rollback-Settings-Changes.cmd` are machine-local historical launchers. Their snapshots replace both app files **and saved settings**, including later fixes and edits; do not run them as routine rollback. Verify a deliberately chosen snapshot first, and finish or cancel active dictation before restoring. Downloaded Qwen assets remain on disk.

```powershell
pwsh -File scripts/Restore-LocalAppSnapshot.ps1 -SnapshotPath <chosen-snapshot-directory> -VerifyOnly
```

`Update-LocalApp.ps1 -SettingsSource <file>` explicitly installs package and settings together. The updater validates settings before stopping the app and attempts to restore both package and settings if installation or startup fails; the supplied settings cannot redirect the permanent destination.

The [September settings and setup record](https://github.com/DiscoStew6082/ptt-dictation/blob/ef52b21a42f52ce28c64dedb6cfd67c1c2769168/docs/qwen-final-transcription.md#september-11-settings-and-setup-repair) and [CPU fallback measurements](https://github.com/DiscoStew6082/ptt-dictation/blob/ef52b21a42f52ce28c64dedb6cfd67c1c2769168/docs/qwen-final-transcription.md#september-17-cpu-fallback) preserve trial evidence, not current rollback instructions or universal performance claims. A successful form test does not prove the [exact tray gesture](../AGENTS.md#live-settings-acceptance-gate). See [error tracing](error-diagnostics.md) for original-element recovery limits.
