# PTT Dictation

[![CI](https://github.com/DiscoStew6082/ptt-dictation/actions/workflows/ci.yml/badge.svg)](https://github.com/DiscoStew6082/ptt-dictation/actions/workflows/ci.yml)

PTT Dictation is a dark-mode-first Windows push-to-talk dictation app that runs speech recognition locally. Hold your selected hold-to-talk key, speak, and release: the app records a temporary 16 kHz mono WAV and inserts live transcription into the original textbox when its editor supports safe text replacement. The final recognition result replaces that recording's text in place. Other supported editable fields receive one final paste. The defaults are Right Ctrl for hold-to-talk and Right Shift for toggle-to-talk.

It is named for the workflow rather than a particular AI vendor or model. Parakeet through `parakeet.cpp` provides live preview. Optional Qwen3-ASR 1.7B provides the final transcript after Stop. **Download Qwen** automatically sets up native CUDA inference on supported NVIDIA hardware and the standard CPU backend otherwise. Existing Qwen users can choose **Check Qwen setup** to add native acceleration. Existing installations continue using Parakeet until Qwen is selected and Settings are saved. See [Qwen final transcription](docs/qwen-final-transcription.md) for hardware requirements, setup, and behavior. Optional [Android LAN dictation](docs/qwen-lan.md) shares the same Qwen worker with a phone voice keyboard.

See [project status](docs/project-status.md) for the verified application baseline, deployment and live acceptance, and the remaining work. Dated investigation notes describe their original checkpoints, not the current backlog.

## Features

- Configure separate hold-to-talk and toggle-to-talk keys. If a cold browser shows **Preparing textbox**, wait before speaking. Releasing hold-to-talk or toggling again cancels preparation without starting a delayed recording.
- Supported textboxes show revisable live text in place, not a floating transcript. Verified legacy-accessibility fields receive one final paste; unverified, password and read-only fields are rejected.
- Focus loss pauses insertion; return to the original textbox to resume. The app does not switch windows for you. Cancel any time, including while waiting for final recognition. Typing or clicking during a blocked provider operation can revoke insertion instead of letting a late paste through.
- Unverified capture stops recording. If insertion fails after a verified capture, look in **Session History** for the transcript. When every final word was already confirmed in the editor but the reference is lost, the app can keep the inserted wording and retain separately formatted final recognition in History. Unconfirmed writes, missing words and changed surrounding text are not success.

See [live textbox validation](docs/live-dictation-validation.md) for behavior and proof limits.

## How it works

![PTT Dictation workflow: hold the key and speak, transcribe locally, apply corrections, and paste into the original app.](docs/ptt-dictation-flow.svg)

The Windows tray app uses WASAPI and local engines behind the [transcriber interface](src/PttDictation.Core/Ports.cs). Runtime archives and built-in models are checked against pinned hashes; the app checks archive paths before extraction.

## Privacy

Desktop recordings and recognition stay on the PC. Temporary audio cleanup is best effort: an unsettled recognizer or failed deletion can leave a WAV. Separately authorized capture tools and older diagnostic recordings have different retention. Session History stays in memory for the current app session; local correction rules are saved in settings.

- The Windows clipboard can expose interim and final text to other local apps. PTT attempts to restore the clipboard after insertion; uncertain delivery can leave dictation text on it. Text and selection checks use transient editor snapshots. Cancel stops further insertion but does not undo text already inserted or saved by the destination app.
- Local traces under `%LOCALAPPDATA%\PttDictation\diagnostics\experimental` can contain dictated text, recognition stages, timing and errors. They rotate at 4 MiB per file and are not uploaded automatically. Target metadata excludes original clipboard content and surrounding textbox text; exception messages may still be sensitive. Keep raw traces and recordings local and out of source control and release packages.
- The low-level keyboard hook tracks configured hotkeys, not ordinary typing. Runtime/model downloads fetch third-party assets; recognition is local. The optional authenticated LAN service receives phone audio and returns text to the phone without adding it to desktop history. It is off by default and uses cleartext HTTP; read [LAN trust boundaries](docs/qwen-lan.md) before enabling it.

See the [security policy](SECURITY.md) and [error tracing guide](docs/error-diagnostics.md) for details.

## Requirements

- Windows 11, or Windows 10 installations still receiving security updates.
- A working audio input device.
- An internet connection for the first runtime/model download.

Supported releases target Windows 10/11 on x64. An NVIDIA GPU is optional. Without one, Settings offers CPU Parakeet and Qwen transcription and hides the CUDA preview-device choice.

## Install

The release installer uses Windows PowerShell 5.1 or newer, verifies the published package checksum, installs for the current user, creates a Start-menu shortcut, and starts the app:

```powershell
$installer = Join-Path $env:TEMP 'Install-PttDictation.ps1'
Invoke-WebRequest https://github.com/DiscoStew6082/ptt-dictation/releases/latest/download/Install-PttDictation.ps1 -OutFile $installer
powershell -NoProfile -ExecutionPolicy Bypass -File $installer
```

The default destination is `%LOCALAPPDATA%\Programs\PttDictation`. To install anywhere else on a local drive:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File $installer -InstallDirectory 'D:\Apps\PttDictation'
```

For an offline or manually downloaded install, download `PttDictation-win-x64.zip`, its `.sha256` file, and `Install-PttDictation.ps1` from the [latest GitHub release](https://github.com/DiscoStew6082/ptt-dictation/releases/latest), then run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Install-PttDictation.ps1 `
  -PackagePath .\PttDictation-win-x64.zip `
  -ChecksumPath .\PttDictation-win-x64.zip.sha256
```

Release builds are self-contained. The app and installer are unsigned; Windows SmartScreen may warn. Obtain the installer and assets from the official GitHub release and see [Release Verification](#release-verification) before using downloaded files.

The runtime preference and other user settings are stored separately in `%LOCALAPPDATA%\PttDictation\settings.json`. A new profile starts with Parakeet on CPU. Reinstalling or updating the program files does not rewrite that file, so a later CPU or CUDA preview choice remains selected. Qwen setup selects its inference backend independently. The development updater changes settings only when `-SettingsSource` is explicitly supplied.

## First Run

Launch `PttDictation.exe` and leave it running in the system tray. By default, hold Right Ctrl while speaking and release it to transcribe and paste; Right Shift starts or stops toggle dictation mode. Open Settings to choose separate keys for both actions.

On first use the app downloads assets under `%LOCALAPPDATA%\PttDictation`:

- `parakeet.cpp` `v0.4.0` Windows CPU runtime by default.
- The CUDA runtime plus its matching dependency archive only after CUDA is selected in Settings.
- Default `tdt_ctc-110m-f16.gguf` model from `mudler/parakeet-cpp-gguf`.

Expect first-run downloads to be hundreds of MB for the default model and runtime assets. The optional larger multilingual model is about 1.4 GB.

For Qwen finals, choose **Download Qwen** or **Check Qwen setup** in Settings, select Qwen under **Final recognition**, and save. This is a separate multi-GB download, not bundled in the app ZIP or started silently on launch. The [Qwen guide](docs/qwen-final-transcription.md) covers CUDA requirements, standard fallback and recordings over five minutes.

The tray icon is red while recording or processing, green when idle. Right-click the icon for **Open Settings**, **Cancel Current Dictation**, or **Session History**. Model downloads and correction preview are in Settings. For experimental low-latency preview, select a Parakeet Realtime EOU 120M model (Q8_0 or F16) and leave transcription mode on `Auto`. If the runtime lacks the resident server, the app uses its batch or CLI streaming path.

## Downloaded Assets

This repository is licensed under MIT. The runtime and model assets downloaded on first use are third-party artifacts from their upstream projects:

- `parakeet.cpp` runtime archives are downloaded from the `mudler/parakeet.cpp` GitHub release `v0.4.0`. Runtime archives are verified with pinned SHA-256 hashes before extraction.
- GGUF model files are downloaded from `mudler/parakeet-cpp-gguf` on Hugging Face. Built-in model downloads are checked for minimum expected size and pinned SHA-256 hashes; configure a local model path in settings only when you trust that local model file.
- Qwen setup downloads pinned Python packages and the Qwen3-ASR 1.7B HF model. On supported hardware it also downloads the pinned llama.cpp CUDA runtime and ggml-org BF16 model/projector files, verifies sizes and SHA-256 hashes, and checks native warmup before activation. The same 1.7B model and BF16 weights are retained; setup does not switch to a smaller or quantized model.

Review the upstream repositories for their own license terms before redistributing bundled runtime or model assets.

## Release Verification

Compare the ZIP against its published SHA-256:

```powershell
Get-FileHash .\PttDictation-win-x64.zip -Algorithm SHA256
```

Release builds publish an installer, ZIP, checksum and CycloneDX SBOM. Public tag builds also attest artifact provenance and publish the GitHub release. A matching checksum checks integrity, not who built the asset. Verify build provenance separately; it is not a Windows code signature.

## Current limitations

Windows 10/11 x64 only. Hotkey choices are left/right Ctrl, Shift, and Alt plus F1–F24. Use only trusted local runtime and model overrides. Not all editors expose a safe writable accessibility target.

## Build from Source

Use [Contributing](CONTRIBUTING.md#development-setup) for locked checks and the [staged build and update recipe](CONTRIBUTING.md#local-deployment). Keep the existing permanent installation path; don't publish directly over it.

## Validation

With consent, use the normally launched stable app in a supported textbox. Hold the configured push-to-talk key (default Right Ctrl), speak long enough to observe a live revision, release and check final text in the same textbox. Repeat in toggle mode (default Right Shift) and check that cancellation stops late insertion. This exercises the microphone and keys, not every editor or tray gesture. See [project status](docs/project-status.md) for dated acceptance, and the [prior validation notes](https://github.com/DiscoStew6082/ptt-dictation/blob/ef52b21a42f52ce28c64dedb6cfd67c1c2769168/README.md#validation) for historical CLI and synthetic audio checks.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup and pull request guidance.

## License

PTT Dictation is available under the [MIT License](LICENSE).
