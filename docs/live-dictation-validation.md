# Live textbox validation

See [project status](project-status.md) for installed, released, and source baselines. Validate a new build on its selected stable installation; test results, deployment hashes and real interaction are separate evidence.

## Current behavior

| Case | Expected behavior |
| --- | --- |
| Revisable previews and final | Revisions target the original textbox. Only one active inference and the newest pending snapshot are kept; old recordings cannot publish late results. The final replaces the owned range, or remains in Session History on insertion failure. |
| Focus loss or unavailable reference | Temporary focus loss pauses insertion; after Stop there is a five-second return grace period. An unavailable original element fails safely instead of adopting another editor. Finalization releases the workflow for another recording. |
| Trailing text after a pasted link | Locate the owned text from the document end. Check provider character movement, the full prefix/selection/suffix partition and selection acknowledgement before paste. |
| Slow provider | Ordinary recording has no floating transcript overlay. A qualifying ready-target operation blocked for five seconds can show nonactivating waiting status. The ordinary 15-second budget allows up to 30 seconds only for qualifying original-element focus/selection calls; cancellation and original-intent checks still apply. See [error tracing](error-diagnostics.md). |
| Clipboard and cancellation | Retry an unsent read only within its existing two-second deadline and with the same owned sequence and valid target. One verified selection authorizes one paste. Do not retry ambiguous delivery or restore unrelated data under a queued paste; exact readback permits restoration and a newer user copy wins. Fallback restoration uses 750 ms. Cancellation stops further insertion; it does not undo earlier text. |

## Validation and limits

Regression coverage includes revisions, delayed acknowledgements, placeholder disappearance, safe refusal, cancellation, history recovery and overlay suppression. Browser CI uses real isolated browsers with deterministic recognition; neither that nor a [deployment receipt](../CONTRIBUTING.md#local-deployment) proves a physical hotkey, microphone, or tray gesture.

Earlier installed desktop trials confirmed successive dictations and another immediately after cancellation. For a new build, reproduce the exact requested gesture on the normal stable app with consent. Verify live replacement in an appropriate textbox, final text on Stop, and no late text after cancellation. Follow the [real tray acceptance rules](../AGENTS.md#live-settings-acceptance-gate) for Settings.

## Historical September 10 evidence

[The dated validation record](https://github.com/DiscoStew6082/ptt-dictation/blob/ef52b21a42f52ce28c64dedb6cfd67c1c2769168/docs/live-dictation-validation.md#historical-september-10-evidence) separates controlled Notepad replay with an injected clipboard error from real Codex failures involving a pasted link and an unavailable or unfocused textbox. The controlled replay passed, but direct microphone/hotkey acceptance of the exact Codex pasted-link case was not recorded. Later ordinary dictation success does not prove it. Neither phone dictation nor Windows sign-in is covered.

Do not reuse past consent to record or retain audio. Keep private recordings, diagnostic traces and backups out of source control and releases; see the [security policy](../SECURITY.md).
