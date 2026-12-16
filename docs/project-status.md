# Project status

## Installed, released, and validated baselines

These are dated records, not a report of what is running today.

| Baseline | What it establishes |
| --- | --- |
| Installed source `5397792`, confirmed October 27, 2026 | Ordinary desktop dictation worked after the native Qwen latency update. The stable path, package hashes and normal process launch were checked separately. See the [latency evaluation](research/qwen-latency-2026-10-26.md) for the matched-output comparison and the whole-recording fallback for audio over five minutes. |
| [Public v0.1.4](https://github.com/DiscoStew6082/ptt-dictation/releases/tag/v0.1.4), source `0a28cc2` | The public package's hashes, embedded revision, SBOM and signed build provenance were verified. It still requires [manual native registration](releases/v0.1.4.md); later source changes do not alter an already downloaded package. |
| [v0.1.5 automatic native setup](releases/v0.1.5.md) | Adds hardware detection, pinned downloads and native warmup from Settings. Fresh profiles still default to Parakeet; Qwen setup preserves engine selection and reports standard fallback when native setup cannot complete. The [fresh-install evaluation](research/qwen-automatic-setup-2026-10-27.md) reports an isolated RTX 3060 installation, repeat setup and corpus results, not daily-app tray acceptance. |

An earlier installed build passed two successive dictations and a third immediately after cancellation, without late or duplicate text. An earlier public [v0.1.3 release build](https://github.com/DiscoStew6082/ptt-dictation/actions/runs/40390730203) also has a separate downloaded-package verification record. See the [dated baseline and evidence index](https://github.com/DiscoStew6082/ptt-dictation/blob/ef52b21a42f52ce28c64dedb6cfd67c1c2769168/docs/project-status.md) for exact receipts and run links. Those passes do not establish every editor-specific [live scenario](live-dictation-validation.md), phone interaction, or sign-in. The root diagnostic log is historical, not a current runbook or authorization to replay an experiment.

For current operation, use [Contributing](../CONTRIBUTING.md#local-deployment) for staged update, rollback and receipt verification at the selected permanent path; use [browser cold-start CI](browser-cold-start-ci.md) for both isolated browser gates. Source checks, package verification and live user acceptance are separate. Browser checks skip only for docs-only pull requests, not default-branch pushes.

## Remaining work and priority

- **Android/S25:** PC-local authenticated transcription worked on the recorded baseline. Only if phone dictation is wanted, verify an actual recording and insertion in an Android text field; PC-local API success is not acceptance. See [LAN setup](qwen-lan.md).
- **Windows sign-in:** If automatic startup is needed, verify it at the next normal sign-in. Installer restart and a valid shortcut do not prove sign-in behavior.
- **Code signing:** The app and installer are unsigned. Consider signing for broad distribution; build provenance is not Windows code signing.

## Parked investigations

- **Empty Parakeet previews:** The [September investigation](research/parakeet-empty-preview-2026-09-23.md) found no reproducible cause. Reopen on new evidence; normal dictation success neither proves the cause was fixed nor authorizes extra audio retention.
- **Qwen live previews:** The [same-audio evaluation](research/qwen-chunking-evaluation-2026-09-23.md) supported keeping Parakeet previews and a whole-recording Qwen final pass. No preview rewrite is approved.
- **Historical defects:** Reproduce the specific scenario before reopening it. A dated failure or unverified trial is not automatically unfinished implementation.

Keep private audio, diagnostic traces, ignored experiment output and deployment backups out of source control and public packages. Backups are recovery artifacts, not alternate launch locations.
