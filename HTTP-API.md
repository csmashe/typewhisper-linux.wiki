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
| `/v1/models` | GET | List available models |
| `/v1/transcribe` | POST | Transcribe uploaded audio (see options below) |
| `/v1/transcribe/local-file` | POST | Transcribe a file already on disk by absolute path (see below) |
| `/v1/history` | GET | Search history |
| `/v1/history` | DELETE | Delete history entries |
| `/v1/profiles` | GET | List profiles |
| `/v1/profiles/toggle` | PUT | Toggle a profile on or off (can return `409`, see below) |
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

## Status

`GET /v1/status` returns the app and engine state:

| Field | Description |
| --- | --- |
| `status` | `ready` when an engine is loaded, otherwise `no_model`. |
| `engine` | Active engine provider id. |
| `model` | Active model id (engine-local). |
| `activeModel` | Fully qualified plugin model id. |
| `apiVersion` | API version string (`1.0`). |
| `supportsStreaming` | Whether the active engine streams. |
| `supportsTranslation` | Whether the active engine can translate. |
| `acceleration` | Acceleration object, or `null` when the engine reports no status (see below). |

The `acceleration` object reports the local-model backend (see [[GPU & CUDA|GPU-and-CUDA]]):

| Field | Description |
| --- | --- |
| `preference` | Configured preference (`auto` / `cpu` / `cuda`). |
| `activeBackend` | The backend actually loaded: `nvidia-cuda` or `cpu`. |
| `displayText` | Human-readable status (e.g. `Using NVIDIA CUDA`). |
| `detail` | Extra detail, when present. |
| `requiresRestart` | `true` when the preference differs from the loaded backend and an app restart is needed to switch. |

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
| `response_format` | `json` or `verbose_json` | Response shape (see below). |

> **Changed in v0.13.1:** `task` and `response_format` are validated. An unrecognized value now returns `400` naming the allowed values; earlier releases silently fell back to `transcribe` / `json`. Scripts that relied on that fallback need updating.

Append `?await_download=1` to wait while the active engine restores or downloads its model before transcribing.

### Response formats

The standard `json` response includes `text`, `language`, `duration`, `noSpeechProbability`, `engine`, and `model`.

When `response_format=verbose_json`, the response additionally includes per-segment timing (`start`, `end`, `text`) and, since v0.13.2, each segment's `noSpeechProbability` (`null` when the engine reports none), so callers can build SRT/VTT output themselves or apply their own silence filtering.

## Transcribing a local file

`POST /v1/transcribe/local-file` transcribes a file that is already on disk by its absolute path — there is no upload. The request body is JSON:

| Field | Description |
| --- | --- |
| `path` | Absolute path to the audio file (required). |
| `language` | Force a transcription language. |
| `languageHints` | Array of language hints to bias detection. |
| `task` | `transcribe` or `translate`. |
| `targetLanguage` | Target language when translating. |
| `responseFormat` | `json` or `verbose_json`. |
| `prompt` | Prompt/context passed to the engine. |
| `engine` | Override the transcription engine. |
| `model` | Override the model. |
| `awaitDownload` | Wait while the engine restores or downloads its model. |

The path must exist, be a **regular file**, and be a supported audio format:

| Condition | Response |
| --- | --- |
| Path missing, or a directory | `400` `File not found` |
| Exists but is not a regular file (FIFO, device node) — reading one could block the converter indefinitely | `400` `Not a regular file` |
| Extension is not a recognized audio format | `400` `unsupported_audio_format` |
| Format cannot be determined within the probe budget | `503` `audio_probe_timeout` |
| `ffmpeg` is not installed, for an otherwise recognized file | `503` `audio_importer_unavailable` — transcription converts through `ffmpeg`, so it is required even for a recognized file |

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
