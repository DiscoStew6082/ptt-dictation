# Firefox cold-start CI

Use [browser cold-start CI](browser-cold-start-ci.md) for the current Firefox and Chrome test contract, runner-only entry points, fixture boundaries and proof limits. The former Firefox lock investigation workflow is retired. The ordinary Firefox job still collects failure evidence; do not forge runner flags or use a personal browser profile.

## Transient runner processes: October 26, 2026

Firefox can wait up to 20 seconds for pre-existing processes to exit naturally before initialization and each trial, then rechecks immediately before launch. Each poll re-enumerates processes; a new PID never resets the deadline. Unknown or persistent processes block launch. Never terminate an unowned process or retry a failed dictation. Owned teardown verifies member exits and zero active job accounting; an empty owned job does not establish the identity or origin of another PID.

In the [October 26 attempt](https://github.com/DiscoStew6082/ptt-dictation/actions/runs/40384350978/attempts/1), the prior owned job was empty, but three unowned Firefox processes blocked the next launch and later disappeared. Their purpose and origin were not established. Passing reruns do not erase the failed precondition.

## Read a failed attempt

- Start with `firefox-cold-start-evidence-<attempt>` in the [CI workflow](../.github/workflows/ci.yml). Match the new TRX, DOM observations and `runner.json` (browser version, runner image, commit, run/attempt). Firefox tracks the runner image, not a fixed version. Missing, stale, failed or skipped cases are not evidence of a pass.
- A failure can retain the browser briefly for bounded wait-chain and minimal Firefox/testhost dumps. The failure analyzer uploads `firefox-native-stacks-<attempt>` when available. Keep raw dumps and partial analysis in scope if symbols fail; absence of a usable stack is not evidence of a particular wait. Evidence is retained for 14 days. Collection does not retry or excuse a trial.
- Distinguish initial readiness, final validation, selection, original-element focus read, and submitted paste. Preparation retains one exact target; warmup and capture share the serial MTA, with clipboard work on a separate STA. A completed selection acknowledgement cannot expire retroactively because a later focus read stalls. Only a qualifying original-element operation can enter the one fixed recovery window. [Error tracing](error-diagnostics.md#bounded-selection-recovery-and-remaining-evidence) covers the product deadlines and guards: no replacement identity, uncertain paste resend, or late write after changed intent.
- The 47-second replacement bound is a CI acceptance limit, not a product latency guarantee. State metadata is separate from window presentation. A fresh process/profile is not a reboot, empty OS cache, or proof about a user's real profile, signed-in site, tray, physical keyboard or microphone.

## What the historical stacks establish

- The [October 10 paired investigation](https://github.com/DiscoStew6082/ptt-dictation/actions/runs/38086883821) captured testhost UIA calls waiting while Firefox's main thread waited in `StartupCache::GetBuffer` and a background writer was in `StartupCache::WriteToDisk`. The [matching Firefox source](https://github.com/mozilla-firefox/firefox/blob/19a90052d7869f7b194ff27d316520366ad1d592/startupcache/StartupCache.cpp) supports the shared-lock inference; the dumps do not directly identify the mutex owner. The calls recovered: this was contention in those samples, not a permanent deadlock.
- A [separate slow focus read](https://github.com/DiscoStew6082/ptt-dictation/actions/runs/38083297753/attempts/1) lacked usable dumps; an unchanged retry passed but did not identify the cause. In the [instrumented repeat](https://github.com/DiscoStew6082/ptt-dictation/actions/runs/38087298611), a dump itself spanned a preparation deadline. Instrumented times are not baseline latency or grounds to extend deadlines.
- [Another ordinary CI attempt](https://github.com/DiscoStew6082/ptt-dictation/actions/runs/38088614286) failed preparation while instrumented samples passed. Reusing the warmed client addresses a code path; it does not establish the internal cause of that uncaptured stall.

The [dated investigation record](https://github.com/DiscoStew6082/ptt-dictation/blob/ef52b21a42f52ce28c64dedb6cfd67c1c2769168/docs/firefox-cold-start-ci.md) retains the paired-stack details, preparation deadline collision, and owned-job follow-up. Historical workflows and pass counts are not current instructions or acceptance.
