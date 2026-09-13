# CLI

The Linux build exposes two command-line interfaces:

- **The control commands** built into the main app binary (`typewhisper`) — they drive the running instance over its Unix control socket (start/stop dictation, query state). See [[Desktop integration|Desktop-Integration]].
- **The API client** — a separate `typewhisper-cli` binary that talks to the local [[HTTP API|HTTP-API]] to check status, list models, and transcribe audio from scripts.

They are different programs with different names. Before v0.13.1 both were called `typewhisper`, which is why the API client was renamed.

## App control commands

Run from the main app's `typewhisper` entry point. With no instance running, the bare command launches the GUI; with one running it hands the command off over the control socket.

| Command | Description |
| --- | --- |
| `typewhisper` | Launch the GUI, or toggle dictation if the app is already running. |
| `typewhisper record start` | Start dictation (idempotent). |
| `typewhisper record stop` | Stop dictation and transcribe (idempotent). |
| `typewhisper record toggle` | Start if idle, stop otherwise. |
| `typewhisper record cancel` | Drop in-flight audio with no transcription. |
| `typewhisper status` | Print the control-socket state as JSON. |
| `typewhisper --minimized` | Launch the GUI minimized to the tray. |
| `typewhisper --help` | Show usage. |

These map cleanly to compositor key binds (Hyprland, Sway) — see [[Global hotkeys|Global-Hotkeys]] and [[Desktop integration|Desktop-Integration]].

## API client

The API client talks to the local API, so make sure the API is enabled on the [[General settings|General-Settings]] page first.

### Getting it

Since v0.13.1 the CLI ships in **every** release format.

| Package | Where it lands |
| --- | --- |
| `.deb` / `.rpm` | `/usr/bin/typewhisper-cli`, on your `PATH` after install. |
| Tarball / AppImage | Inside the app payload at `<install root>/Cli/typewhisper-cli`. |

You can also install a per-user launcher from the General settings page. That writes a small shell script to `~/.local/bin/typewhisper-cli` (the XDG per-user bin directory) which execs the binary payload copied to `~/.local/share/TypeWhisper/Cli/typewhisper-cli`. If `~/.local/bin` is not on your `PATH`, the status text says so. The installer **refuses to overwrite a launcher it does not own**, so an unrelated `typewhisper-cli` of your own is left alone and reported rather than replaced.

### How it connects

The client talks to the API over a **Unix domain socket only**. While the API is running, TypeWhisper publishes the socket path, the TCP port, and the bearer token to `~/.config/typewhisper/api-discovery.json` (mode `0600`), and the client reads all three from there — you normally pass nothing. The socket is `0600` and the server checks the peer's UID before parsing any HTTP; the client checks the *server's* UID before sending its first byte, so neither end talks to a process owned by another account.

> **`--port` was removed in v0.13.1.** The client no longer connects over TCP at all. Previously it trusted whichever process answered the discovered or default loopback port — if the app was not running, another local account could bind that port and collect your token and your audio. The bearer-authenticated TCP endpoint still exists for `curl` and other HTTP clients; see [[HTTP API|HTTP-API]].

### Commands

| Command | Description |
| --- | --- |
| `typewhisper-cli status` | Show app status and active model. |
| `typewhisper-cli models` | List available models. |
| `typewhisper-cli transcribe <file\|->` | Transcribe an audio file. Use `-` to read audio bytes from stdin. |

`status` and `models` run under a **10-second** request budget and report `The API did not respond within 10 seconds.` if it expires; `Ctrl+C` interrupts them cleanly. (Before v0.13.1 they could hang for five minutes and then crash on the timeout.)

Each command accepts only its own options. Passing a `transcribe` option to `status`, or any unrecognized flag, is an error rather than being silently ignored.

### Options for `transcribe`

| Option | Description |
| --- | --- |
| `--language <code>` | Force a transcription language. Must be `auto` or a supported BCP-47 subset — a two- or three-letter language with optional script, region, variants, and an `x-` private-use suffix. Extension singletons (`en-u-ca-gregory`, `en-t-…`) are well-formed BCP-47 but rejected, since no provider consumes them. Cannot be combined with `--language-hint`. |
| `--language-hint <code>` | Hint to bias language detection (repeatable). |
| `--task transcribe\|translate` | Transcribe in the source language, or translate. Any other value is rejected. |
| `--translate-to <code>` | Target language when translating. |
| `--response-format json\|verbose_json` | Response shape; `verbose_json` adds per-segment timing. Any other value is rejected. |
| `--prompt <text>` | Prompt/context passed to the engine. |
| `--engine <id>` | Override the transcription engine. |
| `--model <id>` | Override the model. |
| `--await-download` | Wait while the active engine restores or downloads its model before transcribing. |

A `transcribe` request times out after 5 minutes, or 15 minutes when `--await-download` is given.

**Local files are not uploaded.** The client passes the file's path to the API's local-file endpoint, so the 100 MB upload cap that applies to `POST /v1/transcribe` does not apply here and large recordings work. Stdin (`-`) is spooled to a private `0600` temporary file first, streamed until EOF, and deleted afterwards — available temporary storage is the only bound.

### Global options

| Option | Description |
| --- | --- |
| `--token <token>` | Bearer token (alias: `--api-token`). You can also set `TYPEWHISPER_API_TOKEN`. Auto-discovered when the app is running. |
| `--json` | Emit machine-readable JSON output. |
| `--version` | Print the client version. |
| `--help`, `-h` | Show usage. |
| `--` | Treat every remaining argument as a file operand. |

### Examples

```bash
typewhisper-cli status --token "$TYPEWHISPER_API_TOKEN"
typewhisper-cli transcribe recording.wav --language de --json
typewhisper-cli transcribe recording.wav --language-hint de --language-hint en
typewhisper-cli transcribe recording.wav --engine groq --model whisper-large-v3-turbo
typewhisper-cli transcribe - < audio.wav
```

## Provider CLIs versus this client (v0.15.1)

`typewhisper-cli` is TypeWhisper's bundled client for controlling the desktop app and its local API. The new **Authenticated CLIs** plugin serves a different purpose: it runs separately installed, signed-in `codex`, `claude`, and `opencode` executables as LLM providers for text processing. Configure those in **Plugins**, then select the provider for your prompt action. See [[LLM Providers|LLM-Providers]] for setup and privacy details.

## Related pages

- [[HTTP API|HTTP-API]] — the endpoints the API client calls and their request fields.
- [[General settings|General-Settings]] — enable the API and install the CLI launcher.
- [[Desktop integration|Desktop-Integration]] — how the app-control commands reach a running instance over the control socket.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added app control commands, --api-token alias, auto-discovery, transcribe limits, and launcher/binary path clarification. |
| 2026-07-27 | v0.13.0: noted that released packages don't bundle the CLI binary, so the Install button is hidden in those builds. |
| 2026-09-07 | v0.13.1: the API client is now `typewhisper-cli` and ships in every package; documented the Unix-socket-only connection and the removal of `--port`, the `status`/`models` 10 s budget, per-command option grammar and rejected `--task`/`--response-format`/`--language` values, path-based local-file transcription (no upload cap), stdin spooling, and the `--` operand separator. |
| 2026-09-13 | v0.15.1: distinguished the bundled API client from the new Authenticated CLIs provider plugin. |
