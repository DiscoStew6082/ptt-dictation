# Error tracing

The running app writes local diagnostics under `%LOCALAPPDATA%\PttDictation\diagnostics\experimental`.
The directory name is historical; the normal app configures it at startup.

- `events.jsonl` and `events.previous.jsonl` contain the detailed timeline.
- `errors.jsonl` and `errors.previous.jsonl` independently retain exceptions, rejected operations, timeouts, target conflicts, and reported warnings/errors. Routine cancellation exceptions are excluded. One incident can produce several entries as it propagates through the target, insertion, workflow, and notification layers.
- Each file is bounded to 4 MiB. Errors therefore survive ordinary preview-log rotation, but retention is not unlimited.

Use the recording ID, timestamp, process ID, build ID, and event sequence to connect an error to its timeline. New recordings include the captured foreground process ID and native window handles; process-name lookup runs separately from capture and can be unavailable if the process exits. Control type is recorded with the existing capability check. These diagnostics never adopt a different textbox or alter selection/paste decisions.

Tray warnings and errors are recorded even when notifications are disabled. Settings validation, save/load, model download, Qwen setup, UI action failures, and the existing unhandled-exception paths are traced. This is best-effort application diagnostics, not a guarantee against OS termination, power loss, unavailable disk, or queue exhaustion. `diagnostics.loss` reports observed queue/sink losses; logging failure must not block dictation.

For textbox incidents, inspect the first specific event rather than only the final generic message:

| Event/reason | Meaning |
| --- | --- |
| `target.surface_capabilities` / `inline.capture_result` | Whether Windows exposed a usable editable target at capture time. |
| `focus_guard.event` | During pending capture, records the native event kind, object/child IDs, occurrence timestamp, delivery tick, age, and whether it predates capture. No textbox text is read. |
| `target.legacy_capture_detail` | Explains MSAA fallback rejection: missing root/focus, cycle/depth limit, wrong process/role/state, changed identity/context, or provider exception type. |
| `target.unsupported_provider` / `target.unsupported_selection*` | For rejected Document/Window targets, records provider framework, focus, selection count and read-only state, and up to eight enclosing ancestors. Never authorizes insertion or logs text/name/value content. |
| `target.unavailable` | The captured UI Automation reference stopped working; this alone does not prove the visible textbox disappeared. |
| `target.provider_operation_failed` | Names the exact failing native operation, such as `focus.original_element`, `capture.text_pattern`, or `snapshot.selection`, with exception type and HRESULT only. |
| `target.provider_refresh_rejected` | Explains why refreshing the original element was refused, including lost focus or unavailable capabilities. |
| `target.selection_requery_requested` / `target.selection_requery_observed` | Compares the unchanged pre-selection snapshot with a read after re-querying the original element's text pattern. Only lengths, equality checks, and timing are recorded. |
| `selection_acknowledgement_timeout` | The requested selection was not observed before the deadline; compare `documentMatches`, `snapshotMatchesBeforeRequest`, and focus-generation metadata. |
| `document_partition_or_surroundings_changed` | The observed text no longer matched the range the app owned and its surroundings. |
| `clipboard.paste_failed` | Inspect stage/sequence metadata to distinguish an unsent read failure from an uncertain submitted paste. |

The existing detailed timeline can contain dictated text and exception messages. The error index does not copy ordinary preview/transcription events, but exception messages may contain sensitive information. Target metadata excludes window titles, textbox contents, and clipboard contents. Keep raw diagnostic files local; do not commit or include them in release packages. These traces do not retain audio. See the [security policy](../SECURITY.md) for temporary audio and separate capture-tool boundaries.

Recognition and insertion are separate: a `qwen.final_completed` event followed by a workflow failure can mean recognition succeeded but insertion failed. A saved transcript is not evidence that the textbox was updated.

`qwen.preload_started`, `qwen.preload_completed`, `qwen.preload_cancelled`, and `qwen.preload_failed` identify background startup loading and its elapsed time. Compare worker readiness with recording start and Stop to distinguish cold loading from final inference latency.

`recognition.preview_empty_warning` is also retained in the error index. It means at least two successful, non-cancelled preview responses were all empty or whitespace, no assembled preview contained text, and final recognition returned nonempty text. Failed previews, incomplete worker settlement, cancelled final recognition, empty final text, and insufficient preview samples do not trigger this comparison. The event contains counts, audio/processing durations, and final character count only. It changes no notifications, recognition, retries, insertion, or audio retention. It proves a preview/final discrepancy, not its acoustic or model cause.

The [controlled empty-preview investigation](research/parakeet-empty-preview-2026-09-23.md) records the observed incident and the limits of replay evidence.

## Capture and preparation

Compare native event **occurrence** with the capture boundary, not just delivery time. Unambiguously older events do not invalidate capture; same-tick, later or ambiguous events can. Genuine focus or input changes still invalidate intent. An event naming PTT's exact nonactivating overlay is not a foreground change if the overlay never became foreground.

Browser warmup and capture share a serial, windowless UI Automation MTA client. Warmup coalesces requests and reads capabilities, not text or selection. The preparation lease prevents concurrent provider reads through capture confirmation; cleanup waits behind an uncancellable read. Readiness must identify a writable target within five seconds. Only timely readiness of that exact editor allows one five-second final validation phase, within ten seconds total. A warmed target is not reused. Releasing hold-to-talk, toggling again, timeout, or cancellation can end preparation without microphone startup or a late recording.

`accessibility.listening_started` confirms subscription, `accessibility.browser_warmed` records capability metadata, and `accessibility.warmup_failed` gives operation and exception type. `inline.preparation_ready` marks handoff; `focus_guard.preparation_rejected` distinguishes window, input-counter, and focus-generation changes. None establishes physical hotkey acceptance.

The [October capture investigation](https://github.com/DiscoStew6082/ptt-dictation/blob/ef52b21a42f52ce28c64dedb6cfd67c1c2769168/docs/error-diagnostics.md#october-9-initial-capture-investigation) separates a reproduced stale-event defect from a Firefox field that remained inaccessible. A successful retry, stale profile preference or simulated browser key cannot establish why the real attempt failed. See [Microsoft's UI Automation threading guidance](https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-threading) and [Firefox CI diagnosis](firefox-cold-start-ci.md).

## Bounded selection recovery and remaining evidence

- A re-query must use the original captured element, not a new focus target, reused runtime ID or matching window/text. An unavailable reference has at most one same-reference recovery per recording.
- If selection still matches the exact pre-request snapshot, re-query the original TextPattern. One resend after 200 ms requires a successful re-query, unchanged full partition and unchanged native input and focus generations. Missing intent telemetry disables resends. Active recovery remains within two seconds; passive acknowledgement has a separate 15-second budget. `target.selection_request_retried` reports the single resend, not its cause.
- The ordinary ready operation has a 15-second ceiling; after five seconds a qualifying wait can show nonactivating status. A qualifying focus read or selection request spanning the ordinary deadline may use up to 30 seconds from original operation start. This does not reset another phase or authorize a late result, replay a submitted paste, or permit writes after cancellation or intervening input.
- A verified range authorizes one paste. An unsent clipboard-read failure can retry within its two-second deadline only while clipboard ownership and the original range remain valid. Submitted or ambiguous input is never resent. Readback must acknowledge delivery before restoration; a newer user copy wins.

If microphone finalization also fails, keep the original textbox/insertion failure distinct from the secondary Stop error. The [September investigation](https://github.com/DiscoStew6082/ptt-dictation/blob/ef52b21a42f52ce28c64dedb6cfd67c1c2769168/docs/error-diagnostics.md#september-23-investigation) separates recorder startup state overwrite, lost reference, and selection timeout. A stalled provider read or missing diagnostic does not establish why a visible editor was inaccessible.

## Probe boundaries

- `PttDictation.Replay --capture-stop-probe <ignored-output-directory>` deliberately opens the real microphone on a bounded child-process deadline, deletes temporary WAVs and records lifecycle metadata. Use only with explicit consent and a private output directory. It does not exercise inference, clipboard insertion or the installed app.
- `NativeDictationPipelineTests` exercises workflow and native capture/selection with a controlled editor. Use `dotnet test tests/PttDictation.Tests -c Release --filter FullyQualifiedName~NativeDictationPipelineTests` only with the [separate desktop and visible-test opt-in/reset rules](../CONTRIBUTING.md#visible-test-consent). The fixture must own focus; a skip is not a pass. Synthetic hotkeys, recognition and write transport do not establish actual microphone, clipboard injection, tray or cold-browser acceptance.

Keep private traces and audio out of Git and release packages. Do not reuse a dated investigation's consent.
