# Android dictation through the PC's Qwen model

The [recorded application baseline](project-status.md) passed PC-local authenticated transcription. Recording and insertion through the actual S25 voice keyboard remain unverified.

The optional LAN endpoint lets an Android voice keyboard send recordings to the Qwen3-ASR 1.7B model already used by PTT Dictation. Both callers share the same resident worker and serialization gate. Phone results return to Android; they never enter the desktop paste workflow or Session History. The tray app must be running, and the PC must be awake.

This is complete-recording English transcription, not live streaming. One phone request is accepted at a time; another receives HTTP 429. Desktop and phone recognition run sequentially. Cancelling a queued request does not cancel the active caller. Cancelling active Qwen inference retires its worker; the next request reloads it, as with desktop cancellation.

## Enable locally

The feature is off unless `%LOCALAPPDATA%\PttDictation\qwen-lan.json` exists. Keep this file private and out of Git; it contains the access key. Example structure (replace every placeholder):

```json
{
  "address": "192.168.1.20",
  "port": 8765,
  "apiKey": "REPLACE_WITH_AT_LEAST_32_RANDOM_URL_SAFE_CHARACTERS",
  "ffmpegPath": "C:\\Tools\\ffmpeg\\bin\\ffmpeg.exe"
}
```

Use the PC's explicit private IPv4 address. Wildcard and public bind addresses are rejected. Allow inbound TCP on that port only for the installed PTT executable, the intended network interface/local address, and the local subnet. The app does not create a firewall rule or change the Windows network profile. Restart PTT normally after changing configuration. Remove the configuration and restart to disable the endpoint; remove its firewall rule when no longer needed.

HTTP is unencrypted: use only a trusted home network, with no router port forwarding. The bearer key is required for every endpoint. This version does not provide TLS or remote-internet access. A DHCP address change requires updating the configuration, firewall scope, and phone URL.

FFmpeg must already be installed at the configured absolute local path. WAV, MP3, FLAC, AAC/M4A, Ogg/Opus, and WebM are decoded to PCM16 mono 16 kHz. Network protocols and playlist demuxers are disabled. Uploads are limited to 20 MiB including multipart overhead and five minutes of decoded audio; longer recordings are rejected, not silently truncated. The service attempts to delete temporary audio after each request; startup cleans recognized residue files after interrupted runs. Failed cleanup can leave local files. Phone transcript text is omitted from Qwen completion diagnostics.

## Android voice keyboard configuration

Use a voice keyboard that accepts a custom OpenAI-compatible transcription server and LAN HTTP. Choose a dark theme and a voice-only layout where available. Configure its custom provider with:

- Base URL: `http://PC_ADDRESS:8765/v1/`
- API key: the local configuration's `apiKey`
- Transcription model: `qwen3-asr-1.7b`
- Language: English
- Real-time streaming and optional AI rewording: off for this setup

Enable the chosen app as an Android keyboard, select it in a normal text field, record, and stop. Text should return to that Android field. The API format is OpenAI-compatible but audio goes to the specified PC, not OpenAI. A browser microphone page is not needed. Protocol compatibility alone is not evidence that a particular phone/keyboard combination has passed this test.

`GET /v1/models` and `GET /v1/audio/models` list the model. `POST /v1/audio/transcriptions` accepts multipart fields `file`, `model`, optional `language=en`, and `response_format=json` or `text`. Arbitrary language selection, streaming, timestamps, translation, and prompt-based rewriting are not implemented.

## Verification boundary

Tests exercise authentication, multipart and response formats, contention, cancellation and cleanup. The October 26 installed endpoint passed a PC-local public-fixture check; neither that nor package/process verification establishes phone acceptance. Verify actual Android recording and text insertion separately, only if phone dictation is wanted.

The [October 17 PC-local verification](https://github.com/DiscoStew6082/ptt-dictation/blob/ef52b21a42f52ce28c64dedb6cfd67c1c2769168/docs/qwen-lan.md#historical-local-verification-on-october-17-2026) is dated evidence, not current network state or approval to change the firewall. Confirm current network scope before setup.

## Optional existing Tailscale connection

Use direct LAN when the PC and phone are on the intended trusted local network. If a private Tailscale route is explicitly wanted and both devices already belong to that network, a TCP Serve proxy can carry the authenticated API over it. Check existing Serve configuration first so another service is not overwritten:

```powershell
tailscale serve status --json
tailscale serve --bg --tcp=8765 tcp://PC_LAN_IP:8765
```

Use `http://PC_TAILSCALE_IP:8765/v1/` in the Android app with the same API key and model. Enable Tailscale on the phone. The HTTP traffic travels inside Tailscale's encrypted tunnel; this is private Serve, not public Funnel. The underlying app listener still uses the configured LAN IP, so update that target if DHCP changes it. Stop only this proxy with `tailscale serve --tcp=8765 off` when no longer needed. No Tailscale access-control policy was changed.

Source: [Tailscale Serve CLI](https://tailscale.com/docs/reference/tailscale-cli/serve).
