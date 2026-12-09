# HTTP API

TypeWhisper includes a local HTTP API for integrations and desktop automation. You enable and configure it on the [[General settings|General-Settings]] page, then drive it directly over HTTP or through the [[CLI]].

## Enabling and configuring

Configure the API on the General page:

| Setting | What it does |
| --- | --- |
| Enable local API | Turns the local HTTP API on or off. |
| Port | The port the TCP endpoint listens on. Defaults to `9876`. |
| Bearer token | The token every request must present. TypeWhisper generates a random one if you have not set your own. |

**Every API operation needs the bearer token.** A request without `Authorization: Bearer <token>` gets `401`, and so does every request if no token could be established at all — there is no unauthenticated mode. The one exception is a CORS preflight `OPTIONS`, which is answered `204` before authentication.

### Two endpoints

Since v0.13.1 the API is hosted by Kestrel and serves two listeners:

| Listener | Address | Who it is for |
| --- | --- | --- |
| TCP | `http://localhost:<port>/` — loopback only, never reachable from another machine | `curl`, scripts, and any HTTP client; authenticated by the bearer token |
| Unix socket | `api.sock` in the runtime directory, mode `0600`, alongside `control.sock` | The [[CLI]], which uses this route exclusively |

The Unix listener validates the connecting process's UID (`SO_PEERCRED`) in connection middleware — before HTTP headers or bodies are parsed — and aborts a peer owned by a different account. Startup is all-or-nothing: if either listener fails to bind, the host is torn down and no discovery file is published, so a client can never be pointed at a half-started API.

### Discovery

While the API is running, TypeWhisper writes `~/.config/typewhisper/api-discovery.json` (mode `0600`). Local clients — including the [[CLI]] — auto-discover from this file, so they usually need no token or address passed explicitly. The file is created at API start and deleted at stop.

The schema moved from **version 1 to version 2** in v0.13.1, adding `socket_path`:

| Field | Meaning |
| --- | --- |
| `version` | `2`. Scripts that check this value need updating. |
| `port` | The loopback TCP port. |
| `token` | The bearer token. |
| `socket_path` | Absolute path to **`api.sock`** — the HTTP API socket. |

> `socket_path` is *not* the control socket. The app's own control commands (`typewhisper record start`, …) speak a different protocol on `control.sock`; see [[Desktop integration|Desktop-Integration]] for that one.

If the bearer token cannot be protected on disk (see [[Backup & restore|Backup-and-Restore]] for how secrets are encrypted), the API does not start and the settings panel says *"The local API is disabled because its bearer token could not be protected."*

![The local API settings on the General page (Enable, Port 9876, Bearer token) with curl examples for the endpoints](images/general-api.png)

## Endpoints

| Endpoint | Method | Description |
| --- | --- | --- |
| `/v1/status` | GET | App status, active model, and acceleration (see below) |
| `/v1/capabilities` | GET | Routes, response formats, and limits for feature detection (v0.15.2) |
| `/docs` | GET | Built-in HTML reference; the only route that needs no token (v0.15.2) |
| `/v1/models` | GET | List available models |
| `/v1/models/load` | POST | Load a model for an engine (see [Model control](#model-control), v0.15.2) |
| `/v1/models/unload` | POST | Unload the active model (v0.15.2) |
| `/v1/models` | DELETE | Delete a model's downloaded files (v0.15.2) |
| `/v1/transcribe` | POST | Transcribe uploaded audio (see options below) |
| `/v1/transcribe/local-file` | POST | Transcribe a file already on disk by absolute path (see below) |
| `/v1/history` | GET | Search history |
| `/v1/history` | DELETE | Delete history entries |
| `/v1/profiles` | GET | List profiles (also returned under `rules`) |
| `/v1/profiles/toggle` | PUT | Toggle a profile on or off (can return `409`, see below) |
| `/v1/rules` | GET | Alias of `/v1/profiles` (v0.15.2) |
| `/v1/rules/toggle` | PUT | Alias of `/v1/profiles/toggle` (v0.15.2) |
| `/v1/dictionary/terms` | GET | List dictionary terms |
| `/v1/dictionary/terms` | PUT | Add or update dictionary terms |
| `/v1/dictionary/terms` | DELETE | Delete dictionary terms |
| `/v1/dictionary/corrections` | GET | List find→replace corrections (see below) |
| `/v1/dictionary/corrections` | PUT | Add or update a correction |
| `/v1/dictionary/corrections` | DELETE | Delete a correction |
| `/v1/dictation/start` | POST | Start recording; returns a `sessionId` |
| `/v1/dictation/stop` | POST | Stop recording |
| `/v1/dictation/status` | GET | Check dictation state |
| `/v1/dictation/transcription` | GET | Poll the result of a dictation session (see below) |
| `/v1/browser/context` | PUT | Report the active browser tab for website profiles (see [Browser extension](#browser-extension-v0200), v0.20.0) |

Unknown paths return `404`. A known path with the wrong method returns `405` with an `Allow` header listing the supported methods (v0.15.2; earlier versions answered `404`). Every route except `GET /docs` requires the bearer token.

## Status

`GET /v1/status` returns the app and engine state:

| Field | Description |
| --- | --- |
| `status` | `ready` when an engine is loaded, otherwise `no_model`. |
| `engine` | Active engine provider id. |
| `model` | Active model id (engine-local). |
| `active_model` | Fully qualified plugin model id. |
| `api_version` | API version string (`1.0`). |
| `supports_streaming` | Whether the active engine streams. |
| `supports_translation` | Whether the active engine can translate. |
| `supports_browser_context` | `true` when `PUT /v1/browser/context` is available (v0.20.0; also in `/v1/capabilities`). |
| `acceleration` | Acceleration object, or `null` when the engine reports no status (see below). |

Response field names are `snake_case`; earlier versions of this table showed them in camelCase.

The `acceleration` object reports the local-model backend (see [[GPU & CUDA|GPU-and-CUDA]]):

| Field | Description |
| --- | --- |
| `preference` | Configured preference (`auto` / `cpu` / `nvidia-cuda` / `vulkan`). |
| `active_backend` | The backend actually loaded: `nvidia-cuda`, `vulkan` or `cpu`. |
| `display_text` | Human-readable status (e.g. `Using NVIDIA CUDA`). |
| `detail` | Extra detail, when present. |
| `requires_restart` | `true` when the preference differs from the loaded backend and an app restart is needed to switch. |

## Transcribing audio

`POST /v1/transcribe` transcribes uploaded audio. It accepts these optional form/query fields:

| Field | Values | Description |
| --- | --- | --- |
| `filename` | string | Name for the uploaded audio. |
| `language` | code | Force a transcription language. |
| `language_hint` | code (repeatable) | One or more hints to bias language detection. |
| `task` | `transcribe` or `translate` | Transcribe in the source language, or translate. |
| `target_language` | code | Target language when translating. |
| `model` | id | Override the model used. |
| `engine` | id | Override the transcription engine used. |
| `prompt` | string | Prompt/context passed to the engine. |
| `response_format` | `json`, `verbose_json`, `text`, `srt`, `vtt` | Response shape (see below). `text`, `srt` and `vtt` since v0.15.2. |
| `apply_corrections` | boolean | Apply dictionary corrections to the text (default `true`). Accepts `true`/`false`, `1`/`0`, `yes`/`no`, `on`/`off` as a form field or query parameter, or the `x-apply-corrections` header on a raw-body upload. Since v0.15.2. |

> **Changed in v0.13.1:** `task` and `response_format` are validated. An unrecognized value now returns `400` naming the allowed values; earlier releases silently fell back to `transcribe` / `json`. Scripts that relied on that fallback need updating.

Append `?await_download=1` to wait while the active engine restores or downloads its model before transcribing.

### Response formats

The standard `json` response includes `text`, `language`, `duration`, `noSpeechProbability`, `engine`, and `model`.

When `response_format=verbose_json`, the response additionally includes per-segment timing (`start`, `end`, `text`) and, since v0.13.2, each segment's `noSpeechProbability` (`null` when the engine reports none), so callers can apply their own silence filtering.

Since v0.15.2, three more formats are available:

| Format | Content type | Body |
| --- | --- | --- |
| `text` | `text/plain; charset=utf-8` | The final transcript only. |
| `srt` | `application/x-subrip; charset=utf-8` | SubRip subtitles built from the provider's segments. |
| `vtt` | `text/vtt; charset=utf-8` | WebVTT subtitles built from the provider's segments. |

Subtitle output needs real provider timestamps: at least one segment, finite non-negative times, an end after the start (at millisecond precision), and non-decreasing starts. Otherwise the request fails with `422` `Subtitle output requires valid segment timestamps.` Segment text is trimmed and, since v0.15.2, receives the same dictionary corrections as the joined `text` before any translation; `apply_corrections=false` skips both. Number normalization and variant respelling still apply to the joined `text` only.

When `target_language` is set, the segments of `verbose_json`, `srt` and `vtt` responses are translated as well (v0.15.2). With an LLM provider they are sent in batches of at most 32 segments and 8,000 characters as a JSON array, and the reply must keep every segment; a misaligned reply fails the request with `502` instead of returning source-language subtitles. Without an LLM provider each segment goes through the local translation model. Provider timings are never changed, and `language` then names the target language.

## Transcribing a local file

`POST /v1/transcribe/local-file` transcribes a file that is already on disk by its absolute path — there is no upload. The request body is JSON:

| Field | Description |
| --- | --- |
| `path` | Absolute path to the audio file (required). |
| `language` | Force a transcription language. |
| `language_hints` | Array of language hints to bias detection. |
| `task` | `transcribe` or `translate`. |
| `target_language` | Target language when translating. |
| `response_format` | `json`, `verbose_json`, `text`, `srt`, or `vtt`. |
| `prompt` | Prompt/context passed to the engine. |
| `engine` | Override the transcription engine. |
| `model` | Override the model. |
| `await_download` | Wait while the engine restores or downloads its model. |
| `apply_corrections` | JSON boolean, default `true`; a string such as `"false"` is rejected with `400`. Since v0.15.2. |

Field names are `snake_case`; earlier versions of this page showed them in camelCase, which the API does not accept.

The path must exist, be a **regular file**, and be a supported audio format:

| Condition | Response |
| --- | --- |
| Path missing, or a directory | `400` `File not found` |
| Exists but is not a regular file (FIFO, device node) — reading one could block the converter indefinitely | `400` `Not a regular file` |
| Extension is not a recognized audio format | `400` `unsupported_audio_format` |
| Format cannot be determined within the probe budget | `503` `audio_probe_timeout` |
| `ffmpeg` is not installed, for an otherwise recognized file | `503` `audio_importer_unavailable` — transcription converts through `ffmpeg`, so it is required even for a recognized file |
| `ffmpeg` cannot decode the file (for example a `.wav` whose bytes are not audio) | `400` `audio_decode_failed` (v0.20.0; was `500`). Also returned by `POST /v1/transcribe`. |

The response shape matches `/v1/transcribe`.

Unlike `POST /v1/transcribe`, this route has no upload size limit — nothing is uploaded — which is why the [[CLI]] uses it for local files.

## Dictation session results

`POST /v1/dictation/start` begins a recording and returns `{ "started": true, "sessionId": N }`. After stopping the recording (`POST /v1/dictation/stop`), poll the result with:

`GET /v1/dictation/transcription?sessionId=N`

The response carries a `state`:

- `in_progress` — the session is still recording or transcribing.
- `not_found` — no such session (or it expired).
- Otherwise the stored result, with `text`, `rawText`, `language`, `durationSeconds`, `engine`, and `model`.

A typical flow is: `start` → record → `stop` → poll `transcription` until `state` is no longer `in_progress`.

## Model control

Since v0.15.2. Engine and model ids are the ones `GET /v1/models` reports.

| Request | Effect |
| --- | --- |
| `POST /v1/models/load` with `{ "engine": "…", "model": "…" }` | Loads the model (the `model` is optional and defaults to the engine's selected or first model). Append `?await_download=1` to download it first. Loading activates the model for the running app but does not change the model selected in Settings. |
| `POST /v1/models/unload` with `{ "engine": "…" }` (body optional) | Unloads the active model and, for SherpaOnnx, actually frees the recognizer (earlier releases kept it resident). With nothing loaded the answer is `200` with `"model": null`. |
| `DELETE /v1/models?engine=…&model=…` | Deletes the model's downloaded files. |

Responses carry `engine`, `model` and a `status` of `ready`, `unloaded` or `deleted`. Errors: `400` for a malformed body or missing ids, `404` for an unknown engine or model or a delete of a model that is not downloaded, `409` when a transcription or another model operation is running, when the model is not downloaded (load without `await_download`), when a different engine holds the loaded model, for the model selected in Settings, for a loaded model (unload it first), or for a cloud engine that keeps no files, and `500` when the plugin left files behind after a delete.

## Enabling a profile

`PUT /v1/profiles/toggle` validates a profile before **enabling** it. Since v0.13.1 a saved profile whose hotkey or routing is no longer usable is refused with `409` rather than being enabled into a state where its hotkey silently never fires:

| Reason | Meaning |
| --- | --- |
| `hotkey-malformed` | The saved chord cannot be parsed. |
| `hotkey-collision` | The chord conflicts with another enabled shortcut. |
| `prompt-action-required` | A **Process selected text** profile has no enabled prompt action to route to. |

Fix the binding or the prompt action in the app, then retry. Disabling a profile is never refused.

## Dictionary corrections

Separate from `/v1/dictionary/terms`, the corrections endpoints manage find→replace rules:

| Method | Body | Description |
| --- | --- | --- |
| `GET /v1/dictionary/corrections` | — | List corrections (`original`, `replacement`, `caseSensitive`). |
| `PUT /v1/dictionary/corrections` | `{ "original", "replacement", "caseSensitive" }` | Add or update a correction (`original` and `replacement` required). |
| `DELETE /v1/dictionary/corrections` | `{ "original" }` | Delete the correction with that `original`. |

## Recorder (v0.16.0)

Token-protected like every other route; listed in `/docs` and `/v1/capabilities`.

| Route | Description |
| --- | --- |
| `POST /v1/recorder/start` | Starts a recorder session with the app's recorder settings and returns its id. Accepts no parameters; answers `409` while a recorder session is already active. |
| `POST /v1/recorder/stop` | Stops the active session, waits for the save, and returns the saved file path. Answers `409` when no session is active or when nothing was captured. Sessions started from the API are saved without automatic transcription. |
| `GET /v1/recorder/status` | The recorder `state` (`ready`, `recording`, `paused` or `saving`) and the active session, if any. |
| `GET /v1/recorder/session?id=…` | Details of one session by id; `400` without an id, `404` for an unknown one. |

## Sherpa engine file transcription (v0.16.0)

`POST /v1/audio/transcriptions` and `/v1/transcribe/local-file` with the Sherpa engine (Parakeet, Canary) failed with `500` for every input since v0.10.0: the app transcodes files through `ffmpeg` to a pipe, which writes streaming WAV headers that the Sherpa decoder rejected. Fixed. A saved explicit language also no longer makes Parakeet answer `400 language_selection_not_supported`; it degrades to automatic detection (see [[Dictation#auto-detect-only-models-and-a-saved-language-v0160|Dictation]]). With the Parakeet engine and the [[Parakeet CTC Vocabulary|Other-Plugins#parakeet-ctc-vocabulary-v0160]] plugin enabled, API transcriptions get [[acoustic dictionary boosting|Dictionary#acoustic-dictionary-boosting-v0160]] like dictation does.

## Translation support (v0.16.1)

`GET /v1/models` reports `supports_translation` for each model: `true` or `false` where the engine declares it per model (whisper.cpp does), `null` otherwise. `POST /v1/transcribe` and `/v1/transcribe/local-file` with `task=translate` on a model that declares `false` answer `400` with `"reason": "translation_unsupported"` before any download, decode or load. See [[Transcription Engines|Transcription-Engines#whispercpp-translation-support-v0161]] for the affected models.

## Limits

- Uploaded audio conversion uses the same `ffmpeg`-based importer as the [[File transcription|File-Transcription]] page.
- The TCP endpoint binds to `localhost` only.
- **Two concurrent requests, across the whole API.** A third is answered `429` `Too many concurrent requests` with `Retry-After: 1`; retry after the indicated delay. This limit is applied before authentication and before `OPTIONS` handling, so a preflight can be rejected too, and two long transcriptions will hold off a `status` poll until one finishes. Scripts that fan out parallel requests need to serialize or handle `429`.
- **Uploads to `POST /v1/transcribe` are capped at 100 MB.** Use `/v1/transcribe/local-file` for anything larger — it takes a path and uploads nothing.
- **JSON request bodies are capped at 1 MiB** (`413` `Request body too large` above it). This is new in v0.13.1 and is much lower than the previous allowance, so a bulk `PUT /v1/dictionary/terms` import that used to succeed may now need splitting across several requests.

## Ordered language hints (v0.14.1)

For multipart transcription, repeat `language_hint` in the desired order. JSON requests use a `languageHints` array. If `language` is supplied, it is the primary selection and is prepended when normalizing the hint list. Without explicit hints, the global Dictation hints are used. Without an explicit `language`, the primary selection still derives from the global settings even when a request provides its own hint list.

Native multi-hint support depends on the engine. Other engines use the primary-language path and may receive extra hints through a supported prompt. Hints do not bypass the engine's Auto/explicit-language restrictions. Profile responses also expose `inputLanguageHints`.

## Failed dictations and history (v0.15.1)

The API's history listing includes successful results; failed recovery entries are visible in the desktop [[History]] timeline instead. Use that page's **Retry** action while the saved recording remains available. Recovery copies its output to the clipboard rather than inserting it into the current application.

## Processing text (v0.19.0)

`POST /v1/text/process` runs transcript text through profile matching and the dictation pipeline without recording, inserting or adding to history, and without counting toward usage statistics. Enabled post-processing plugins still run, so a Script Runner script or similar plugin acts on the text as it would after a dictation. Send JSON `{"text": "...", "language": "en"}` (`language` optional, `auto` or a BCP-47 tag). To choose the profile, add `app_process` and `url` to match as if that app or site were focused, or `profile_id` to use one profile directly. The reply has `text` (final), `raw_text`, `language`, `profile_id`, `profile_name`, `cleanup_level`, `engine`, `model`, `steps` (each with `name`, `milliseconds`, `changed`, `succeeded`) and `llm_calls` (each with `stage`, `provider`, `model`, `ran_locally`, `succeeded`). A missing body gets `400` with `Missing JSON body`, malformed JSON `400` with `Invalid JSON body`, missing or blank `text` `400` with `Missing required field: text`, and an invalid language `400` with reason `invalid_language_selection`. Other failures carry a `reason`: `404 profile_not_found` (unknown `profile_id`), `409 processing_failed` (for example a disabled profile or an unavailable prompt action), `501 not_supported` and `502 provider_failed` (a provider request failed).

## Turning the API off (v0.19.2)

Switching **Enable local API** off used to freeze the window, with the switch stuck on On. Starting and stopping the API now runs in the background, one change at a time, so the window stays responsive even while a request is still running; changing the port works the same way. The `/docs` page now uses `typewhisper-cli` in its examples, points at **Settings → General → Services**, and explains how `language` and language hints combine for each request type.

## Translate refusals and provider failures (v0.19.3)

- `POST /v1/transcribe` and `/v1/transcribe/local-file` with `task=translate` on an engine that can't translate now return `400 {"reason":"translation_unsupported"}` before any audio is uploaded. Before, Smallest AI, Reson8, Cloudflare, Cohere and Gladia returned 500, and Deepgram, Speechmatics, AssemblyAI, ElevenLabs and Google STT quietly returned an untranslated transcription. A model's own `supports_translation` still takes priority.
- A transcription provider failure on those routes returns the provider's message with a `reason` instead of `500 Internal server error`:

| Provider failure | Response |
| --- | --- |
| Unreachable, timed out, provider 5xx | `503` `provider_unavailable` |
| Rate limited | `503` `provider_rate_limited` |
| Not configured | `503` `provider_not_configured` |
| 401 / 403 | `502` `provider_authentication_failed` |
| 400 / 413 | `502` `provider_rejected_request` |
| Anything else | `502` `provider_failed` |

- `GET /v1/recorder/status` reports `saving` as soon as a stop is accepted, with the duration frozen, instead of `recording` while the WAV is written. See [[Recorder]].

## Browser extension (v0.20.0)

The TypeWhisper browser extension for Chrome and Firefox uses this API to start and stop dictation and to tell website [[Profiles]] which page is open, also where TypeWhisper can't read the address bar. In the extension's settings, set the port to TypeWhisper's (the extension defaults to `8978`) and paste the bearer token. Requests from Chromium and Firefox extension origins (`chrome-extension://`, `moz-extension://`) are now allowed and still need the token; requests from web pages stay blocked.

`PUT /v1/browser/context` takes JSON:

| Field | Description |
| --- | --- |
| `client_id` | Required, 1 to 128 characters. |
| `focused` | Required boolean. `false` clears only that client's report. |
| `url` | Optional. Only `http`, `https` and `file` URLs count; new tabs and browser pages mean no website. |
| `title` | Optional tab title. |

Other or repeated fields, and malformed escapes, return `400`. A focused report belongs to the window in front when it arrives, and website profiles then use its URL instead of reading the address bar. Reports are kept in memory only and expire after three minutes, so the extension repeats them every minute. The response has `status` — `active`, `ignored` (TypeWhisper or no identifiable window in front) or `cleared` — with `process_name` and `url`. `GET /v1/status` and `GET /v1/capabilities` report `supports_browser_context`.

## Error responses and empty transcripts (v0.20.0)

- `POST /v1/transcribe` and `/v1/transcribe/local-file` answer `400 {"error":"Audio could not be decoded","reason":"audio_decode_failed"}` when `ffmpeg` rejects the input, instead of `500`. `ffmpeg`'s own message stays in the server log because it names a temporary file.
- A cloud engine without credentials (for example Cloudflare ASR with no API token) on the transcribe routes and `POST /v1/models/load` now answers `503` with reason `provider_not_configured`, naming the provider. Before, it was treated as a missing download: `503 Model is not downloaded`, then "No model loaded", or `500` with `await_download`.
- Local whisper.cpp no longer returns `[BLANK_AUDIO]` or other non-speech markers as the transcript: a result made only of markers is empty. Before, 5 seconds of silence came back as HTTP 200 with text `[BLANK_AUDIO]`.
- Cloud transcriptions are retried after brief provider outages and split when the provider rejects them as too large; see [[Transcription Engines|Transcription-Engines#cloud-retries-and-oversized-uploads-v0200]]. A provider that is still failing after that keeps the error codes listed above.

## Related pages

- [[General settings|General-Settings]] — enable the API, set the port, and configure the bearer token.
- [[CLI]] — the `typewhisper-cli` client that talks to this API.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added local API screenshot. |
| 2026-06-17 | Documented local-file transcribe, dictation result polling, dictionary corrections, full status fields, and discovery file. |
| 2026-09-07 | v0.13.1: documented Kestrel hosting with the owner-only `api.sock` (SO_PEERCRED-checked) beside the loopback TCP endpoint, all-or-nothing startup, discovery schema v2, the bearer token being mandatory and auto-generated, the disabled-when-unprotectable state, the local-file rejection responses, `400` for invalid `task` / `response_format`, the two-request concurrency limit and `429`, the 1 MiB JSON body cap, and `409` when enabling an invalid profile. |
| 2026-09-08 | v0.13.2: `verbose_json` segments carry `noSpeechProbability`. |
| 2026-09-11 | v0.14.1: clarified ordered hints, primary-language precedence, and profile inputLanguageHints. |
| 2026-09-13 | v0.15.1: clarified that failed recovery entries are excluded from API history listings. |
| 2026-09-17 | v0.15.2 (upstream port batch B): translated segments and `language` with `target_language`, `text`/`srt`/`vtt` formats, `apply_corrections`, `405` with `Allow`, `/v1/capabilities`, `/docs`, `/v1/rules` aliases, model load/unload/delete routes; corrected the local-file field names to `snake_case`. |
| 2026-10-04 | v0.16.0: documented the recorder routes, the Sherpa file-transcription fix, the auto-language fallback, and acoustic dictionary boosting on API transcriptions. |
| 2026-10-07 | v0.16.1: `supports_translation` on `/v1/models` and the `translation_unsupported` refusal. |
| 2026-10-25 | v0.19.0: added POST /v1/text/process. |
| 2026-11-07 | v0.19.2: turning the API off no longer freezes the window; /docs corrected. |
| 2026-11-17 | v0.19.3: translation_unsupported for engines that can't translate, provider failure codes, and the recorder saving state. |
| 2026-12-09 | v0.20.0: `PUT /v1/browser/context`, `supports_browser_context`, extension origins allowed, `400 audio_decode_failed`, `503 provider_not_configured` for unconfigured cloud engines, empty text for whisper.cpp non-speech markers; corrected the `/v1/status` field names to `snake_case` and added `vulkan`. |
