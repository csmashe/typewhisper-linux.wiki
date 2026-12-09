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
| `typewhisper --minimized` | Launch the GUI minimized to the tray, if one is available. Since v0.19.1, without a tray host the app waits up to 10 seconds for one, then puts the window back on the taskbar. |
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
| `typewhisper-cli models load --engine <id> [--model <id>]` | Load a model (v0.15.2). Add `--await-download` to download it first. Loading does not change the model selected in Settings. |
| `typewhisper-cli models unload [--engine <id>]` | Unload the active model (v0.15.2). |
| `typewhisper-cli models delete --engine <id> --model <id>` | Delete a model's downloaded files (v0.15.2). The selected and the loaded model are refused. |
| `typewhisper-cli history [search <query>]` | List history, newest first, as `timestamp  text` lines (v0.15.2). `--query`, `--limit` (0–200, default 50) and `--offset` refine it; `search <query>` and `--query` are alternatives, not both. |
| `typewhisper-cli history last` / `typewhisper-cli last` | Print only the latest transcription text (v0.15.2). |
| `typewhisper-cli dictation start` / `stop` / `status` | Control dictation (v0.15.2). `start` prints `started: <sessionId>`. |
| `typewhisper-cli dictation result <sessionId>` | Print a session's transcription, or its state (`in_progress`, `not_found`) while it is not ready (v0.15.2). A failed session exits with code 3. |
| `typewhisper-cli transcribe [file\|-]` | Transcribe an audio file. Use `-`, or omit the operand while piping, to read audio bytes from stdin. |
| `typewhisper-cli completions bash\|zsh\|fish` | Print a shell completion script (v0.20.0). Works without the app running. See [Tab completion](#tab-completion-v0200). |

Quick commands run under a **10-second** request budget and report `The API did not respond within 10 seconds.` if it expires; `models load` gets 15 minutes (the server may download and load the model) and `dictation stop` 5 minutes (it waits for the transcription), matching `transcribe`. `Ctrl+C` interrupts any command cleanly, including a stalled stdin pipe (v0.15.2: previously only `status` and `models`); a second `Ctrl+C` terminates immediately. (Before v0.13.1 they could hang for five minutes and then crash on the timeout.)

### Exit codes (v0.15.2)

| Code | Meaning |
| --- | --- |
| `0` | Success. |
| `1` | Usage error, unreadable local input, or `Ctrl+C`. |
| `2` | The app is not running, the API socket is missing, or the request timed out. |
| `3` | The API answered with an error status, a malformed response, or a failed dictation result. |

Earlier releases exited with `1` for every failure.

Each command accepts only its own options. Passing a `transcribe` option to `status`, or any unrecognized flag, is an error rather than being silently ignored.

### Options for `transcribe`

| Option | Description |
| --- | --- |
| `--language <code>` | Force a transcription language. Must be `auto` or a supported BCP-47 subset — a two- or three-letter language with optional script, region, variants, and an `x-` private-use suffix. Extension singletons (`en-u-ca-gregory`, `en-t-…`) are well-formed BCP-47 but rejected, since no provider consumes them. Cannot be combined with `--language-hint`. |
| `--language-hint <code>` | Hint to bias language detection (repeatable). |
| `--task transcribe\|translate` | Transcribe in the source language, or translate. Any other value is rejected. |
| `--translate-to <code>` | Target language when translating. |
| `--response-format json\|verbose_json\|text\|srt\|vtt` | Response shape; `verbose_json` adds per-segment timing. `text`, `srt` and `vtt` (v0.15.2) print the server's body unchanged and cannot be combined with `--json`. Any other value is rejected. |
| `--no-corrections` | Skip dictionary corrections on the transcript (v0.15.2). |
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
typewhisper-cli transcribe recording.wav --no-corrections --response-format srt > recording.srt
typewhisper-cli last
typewhisper-cli history search "meeting notes" --limit 20
typewhisper-cli dictation start
typewhisper-cli dictation result 7 --json
typewhisper-cli models load --engine whisper-cpp --model base --await-download
```

### Tab completion (v0.20.0)

`typewhisper-cli` completes commands, subcommands and options in bash, zsh and fish, offering each only where it is valid. `--task` and `--response-format` offer their values, audio file operands complete paths, and `--engine` and `--model` complete the IDs the running app reports. If the app doesn't answer within 1.5 seconds, those two complete nothing and the shell shows no error.

| Install | What sets it up |
| --- | --- |
| `.deb` / `.rpm` | The package installs scripts for all three shells: `/usr/share/bash-completion/completions/typewhisper-cli`, `/usr/share/fish/vendor_completions.d/typewhisper-cli.fish`, and `_typewhisper-cli` in `/usr/share/zsh/vendor-completions` (Debian) or `/usr/share/zsh/site-functions` (Fedora). Removing the package removes them. |
| Per-user **Install** (for AppImage and tarball users) | **Install** in [[General settings|General-Settings]] writes the bash script to `~/.local/share/bash-completion/completions/typewhisper-cli` and the fish script to `~/.config/fish/completions/typewhisper-cli.fish` (following `XDG_DATA_HOME`, `XDG_CONFIG_HOME` and `BASH_COMPLETION_USER_DIR`). For zsh, add `source <(typewhisper-cli completions zsh)` to `~/.zshrc` after `compinit`. |

To set up bash by hand:

```bash
mkdir -p ~/.local/share/bash-completion/completions
typewhisper-cli completions bash > ~/.local/share/bash-completion/completions/typewhisper-cli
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
| 2026-09-17 | v0.15.2 (upstream port batch B): exit codes 0/1/2/3, `Ctrl+C` on every command, `history`/`last`, `dictation` commands, `models load|unload|delete`, `--no-corrections`, `text`/`srt`/`vtt` response formats, implicit stdin. |
| 2026-10-04 | v0.16.0: `typewhisper-cli transcribe` with the Sherpa engine no longer fails on every file (API-side streaming WAV fix); a saved explicit language degrades to automatic detection on Parakeet instead of a 400. |
| 2026-10-30 | v0.19.1: `--minimized` falls back to the taskbar when no tray host appears. |
| 2026-12-09 | v0.20.0: `completions bash\|zsh\|fish` and tab completion, installed by the `.deb`/`.rpm` and by Install in General settings. |
