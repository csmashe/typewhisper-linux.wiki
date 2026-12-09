# Troubleshooting & FAQ

Common symptoms and what to check, drawn from TypeWhisper's documented Linux behavior. If a control is disabled, the UI usually shows the reason and an install hint — read that first.

## A control is disabled and shows a reason

Linux-specific checks disable unavailable controls and explain the missing tool. Depending on the feature you may be prompted to install one of:

| Tool | Used for |
| --- | --- |
| `pactl` | Audio ducking |
| `playerctl` | Media pause during recording |
| `pw-play` / `paplay` / `aplay` | Sound feedback (PipeWire / PulseAudio / ALSA) |
| NVIDIA GPU + driver | The GPU backend — the CUDA 12 runtime libraries are downloaded on demand, so no toolkit install is needed |

Install the named tool through your distribution, then revisit the setting.

## The tray icon isn't showing on GNOME

GNOME Shell does not show AppIndicator/KStatusNotifier tray icons by default. Install and enable the AppIndicator extension:

```bash
sudo dnf install -y gnome-shell-extension-appindicator
gnome-extensions enable appindicatorsupport@rgcjonas.gmail.com
```

If the enable command says the extension does not exist right after install, log out and back in, then enable again. Restart TypeWhisper afterward. See [[Wayland notes|Wayland-Notes]].

## The global hotkey doesn't fire on Wayland

The evdev backend that makes the hotkey fire regardless of focus needs read access to keyboard event nodes. Use the **Enable keyboard access** action in Settings → Shortcuts (or the first-run setup) to install the keyboard `uaccess` udev rule — it applies to your active session immediately, no logout. On init systems without systemd-logind the rule falls back to `input`-group membership, which needs a re-login. Also confirm the backend is enabled in Settings → Shortcuts (it can be toggled off, which falls back to focused-only behavior). See [[Global hotkeys|Global-Hotkeys]] and [[Wayland notes|Wayland-Notes]].

## Correction learning isn't learning anything

**Learn corrections from other apps** ([[Dictation]]) reads the focused field over AT-SPI, so it only works where the app publishes an accessibility tree.

1. **Confirm the setting is on.** It ships **off by default**.
2. **Enable the accessibility bridge.** Chromium/Electron apps (VS Code, browsers) and Qt apps only build an accessibility tree when the session flag `org.a11y.Status.IsEnabled` is on, and most desktops — GNOME included — leave it off. When the flag reads as off, an **Enable accessibility bridge** button appears on the Dictation page.
3. **Restart the target app** after enabling the bridge. Chromium/Electron apps read that flag only at launch; Qt apps pick it up immediately.
4. **Check the app can expose text at all.** Terminals, TUIs, and anything without an AT-SPI text interface are skipped silently — there is nothing to observe. This is expected and is deliberately kept out of the Error Log.

Learning is also intentionally conservative and will decline to learn from a password field (or any field whose role it can't determine), from an edit that changes your meaning rather than fixing a word, and from an edit that adds a line break.

## Dictation stops working while the screen is locked

This is deliberate. While your login session is locked or inactive, TypeWhisper closes its keyboard readers, refuses to start a dictation (including through the [[HTTP API|HTTP-API]] and [[CLI]]), aborts any recording already in flight, and suppresses text insertion. Everything resumes when you unlock. See [[Global hotkeys|Global-Hotkeys]].

## App-name / active-window matching isn't working

Profile matching by process name needs a window provider for your session:

- **GNOME Wayland** — install the Window Calls extension, then restart TypeWhisper.
- **KDE Plasma** — install `kdotool`; without it, app-name matching is unavailable in that session.

See [[Wayland notes|Wayland-Notes]] and [[Profiles]].

## Browser URL profile rules aren't matching

URL rules read the browser's address bar, which on Wayland goes through AT-SPI:

1. Use the **Enable browser URL detection** button in the [[Profiles]] section.
2. For Firefox, also flip `accessibility.force_disabled` from `0` to `-1` in `about:config` and restart Firefox (verify via `about:support`).
3. Check the Error Log on the [[About]] page for the AT-SPI walk diagnostic. `matched-app=none` means the browser isn't exposing AT-SPI; `result=null` with a non-null `best-score` means the walker reached the address bar but didn't recognize it.

See [[Wayland notes|Wayland-Notes]].

## CUDA isn't loading

The GPU backend needs an NVIDIA GPU and driver. The CUDA 12 runtime libraries (`libcudart.so.12`, `libcublas.so.12`, …) are downloaded on demand: when a GPU is present but the runtime isn't cached, use the **Download CUDA runtime** button on the Dictation page, then restart TypeWhisper. The download is resumable, so an interrupted fetch picks up where it left off. If the libraries already exist on disk but aren't visible, use **Fix CUDA path** instead. CUDA applies to the bundled whisper.cpp and sherpa-onnx engines. See [[GPU & CUDA|GPU-and-CUDA]].

If CUDA was working and then stopped — the runtime fell back to CPU even though the libraries are cached — the cached runtime may be corrupt. A cached library is never re-verified once present, so use the **Clear GPU runtime** button on the Dictation page to delete it, then restart TypeWhisper to re-download a fresh copy. See [[GPU & CUDA|GPU-and-CUDA]].

## A model download says "Not enough disk space"

Since v0.17.0 local model and runtime downloads check the disk that will hold them before they start, keeping 256 MB free. The message names the model, the folder, how much must be free and how much is available, for example "Not enough disk space for the Tiny model: 331.0 MB must be free in …". Free up at least the missing amount, or move model storage to a larger drive, and try again; a partial download is kept and continues where it stopped. Nothing is deleted to make room. If two downloads start at the same time, the second can still run out of space part-way and reports it the same way.

## A downloaded model is downloaded again

Since v0.17.0 Gemma, Sherpa and Supertonic model files are checked against a fixed size and SHA-256 before use. A file that does not match (corrupt, truncated or changed) is removed and fetched again. Files that were complete when you upgraded are checked once and kept. Earlier re-quantizations of the Gemma 26B model are not accepted and download again.

## "Protected secrets unavailable" after updating

On first start after upgrading to v0.13.1, TypeWhisper re-encrypts your stored API keys and plugin secrets under a new random per-user key. You get a notice saying how many values it could not decrypt. What happens to those depends on what they are:

- **Plugin and provider secrets** are left unchanged rather than replaced with garbage. Re-enter the affected ones and the migration is retried at the next start.
- **The local API bearer token** is normally replaced with a fresh one, because an unreadable token would just disable the API. (A token still in the old pre-encryption plaintext form is re-protected as-is instead, so external clients holding it keep working.) Anything holding the old token — a script with a hard-coded value — must pick up the new one from General settings or the discovery file.
- **Two legacy root fields**, `groqApiKey` and `openAiApiKey`, are retired after three qualifying startup failures to decrypt them: the value is copied to a quarantine file and cleared from settings, so the failure stops repeating. Re-enter those keys in the plugin's own settings.

Two related messages you may see:

- *"The backup cannot be created because N protected secret(s) could not be decrypted."* — settings backup refuses to export while a known secret is unreadable, so you cannot produce an archive that silently loses credentials. Fix the secrets, then back up.
- *"The local API is disabled because its bearer token could not be protected."* — the API did not start because its token could not be written encrypted. This usually means the key file at `~/.local/share/TypeWhisper/secret-protection.key` is unreadable or the data directory is not writable.

See [[Backup & restore|Backup-and-Restore]] and [[Data and file paths|Data-and-File-Paths]].

## The CLI can't reach the app

Since v0.13.1 `typewhisper-cli` talks to the app over a Unix socket only, and finds it through `~/.config/typewhisper/api-discovery.json`. If commands fail to connect:

- Check the local API is **enabled** in General settings — the discovery file only exists while it is running.
- Check you are running as the same user as the app. Both ends verify the peer's UID and refuse a connection from another account.
- `--port` no longer exists. If a script passes it, drop it; scripts that talk to the TCP endpoint directly with `curl` and a bearer token still work unchanged.

See [[CLI]] and [[HTTP API|HTTP-API]].

## Short or quiet clips are being dropped

A short-speech policy with peak-level and duration thresholds drops accidental taps and silent clips before they reach the engine. For short, quiet utterances you still want transcribed, turn on the **aggressive short-clip transcription** option. See [[Dictation]]. The same option also disables the trailing-segment trim added in v0.13.2, which drops a final "Thank you."-style segment that Whisper-family cloud engines emit over trailing silence — turn it on if a genuine closing phrase is being cut from your dictations.

## Where the logs live

Logs are stored under `Logs/` in the user data directory (`~/.local/share/TypeWhisper` on typical setups). The opt-in local diagnostic log (v0.18.0) is `Logs/diagnostics.jsonl`. The Error Log on the [[About]] page also records per-state AT-SPI walk diagnostics for URL detection. See [[Data and file paths|Data-and-File-Paths]].

## Filing an issue

If you hit a setup-specific issue, please create an issue or pull request including your distribution, desktop environment, display server, reproduction steps, and any relevant logs (including the Error Log's AT-SPI walk diagnostics). Since v0.18.0 you can also attach a **support report** ([[About|About#support-report-v0180]] → **Export Report**) and, if you turned it on before reproducing the problem, the **local diagnostic log** ([[Advanced Settings|Advanced-Settings#local-diagnostic-log-v0180]] → **Export log…**). Neither contains audio, transcripts, prompts, names, paths, keys or error messages. See [[Contributing]].

## A dictation failed or the selected provider is unavailable

Check the failure entry in [[History]]. If its recording still exists, correct the reported provider or network issue and use **Retry**. Recovery copies the result to your clipboard. Audio is retained locally for 30 days by default; see [[Dictation]] for retention controls.

An explicitly selected LLM provider is no longer silently replaced when unavailable. Enable or configure that provider, sign in again if needed, or explicitly choose another. For **Authenticated CLIs**, run **Validate** in Plugins after installing or signing in, and resolve any installation or capability warning shown. See [[LLM Providers|LLM-Providers]].

## Help diagnose crashes and slow dictation

**Sentry reporting is off by default.** We would appreciate you enabling **Advanced → Data → Send anonymous crash and performance reports**, especially if you are experiencing issues, then reproducing the problem. This sends error types and stack traces, app/system and provider metadata, and timing data; it does not send recordings, transcript or prompt text, clipboard contents, or API keys.

You can disable it at any time; reporting stops immediately. See [[Advanced Settings|Advanced-Settings]] for the full details. Please still file an issue with reproduction steps and your Linux setup: anonymous reports do not include a persistent user/install identifier.

## Local transcription switched to the CPU or paused

Since v0.18.0 whisper.cpp and Sherpa-ONNX run in a separate worker process. If the worker crashes twice in a row on the graphics card, the engine switches to the CPU until you change the acceleration choice, and the engine status says so. After three crashes in a row it pauses for 30 seconds; loading a model explicitly ends the pause. Check the [[GPU & CUDA|GPU-and-CUDA]] page if the GPU keeps crashing. To rule the worker out, start the app with `TYPEWHISPER_TRANSCRIPTION_WORKER=0`, which runs the engines inside the app again (a native crash then closes the app). See [[Transcription Engines|Transcription-Engines#local-engines-run-in-a-worker-process-v0180]].

## Is my microphone working?

Use **Dictation → Microphone → Test microphone** (v0.18.0). It tells you whether no audio arrives, the microphone sends only silence (usually muted), only background noise arrives, or speech is heard. See [[Dictation|Dictation#microphone-test-v0180]].

## Authenticated CLIs show Ready but every request fails

Update to v0.19.1. Codex failed with "codex CLI exited without a valid result" and Claude Code with "no structured text result"; both are fixed. Codex needs 0.147 or later. A signed-in OpenCode 1.19 that showed "Login status cannot be checked safely" is also recognized now. See [[LLM Providers|LLM-Providers]].

## Authenticated CLIs fail with "not a private directory"

On systems whose default umask is `0002` (Ubuntu desktop users, for example), plugin data folders used to be created group-writable, and the Authenticated CLIs plugin then refused them when `XDG_RUNTIME_DIR` was unavailable. Since v0.18.0 new plugin data folders are created owner-only. A folder created by an earlier version keeps its mode: run `chmod 700 ~/.local/share/TypeWhisper/PluginData/<plugin-id>` for it.

## Accented, Greek or CJK characters go missing when typed

On GNOME and KDE Wayland, `ydotool` drops non-ASCII characters and still reports success, and on X11 `xdotool` can drop some too. Update to v0.19.2: Auto insertion and spoken commands paste such text instead of typing it. If you set an app to **Direct Typing**, switch it to Auto or Clipboard Paste. See [[Text Insertion|Text-Insertion]].

## The window freezes when turning off the local API

Update to v0.19.2. Switching **Enable local API** off deadlocked the window; the API now stops in the background. See [[HTTP API|HTTP-API]].

## A shortcut switched the screen to a text console

Ctrl+Alt+F1–F12 switch the Linux virtual terminal; press Ctrl+Alt+F1, F2 or F7 (depending on your distribution) to get back to the desktop. Since v0.19.2 TypeWhisper refuses these chords as shortcuts and stops binding saved ones. See [[Global Hotkeys|Global-Hotkeys]].

## The hotkey stops working after unlocking hyprlock

Update to v0.19.3: the hotkey comes back about 3 seconds after a hyprlock lock request. On older builds, add `on_unlock_cmd = loginctl unlock-session` to `hypridle.conf`. See [[Global Hotkeys|Global-Hotkeys]].

## TypeWhisper freezes after the microphone is unplugged

Update to v0.19.3. Removing the only microphone mid-recording left the app stuck in Recording; the partial recording is now kept and the app stays responsive. See [[Dictation]].

## Garbage or nothing appears in XWayland apps on Hyprland

`wtype` can't type into XWayland windows. Update to v0.19.3 and set up `ydotool`; TypeWhisper skips `wtype` for those windows. See [[Text Insertion|Text-Insertion]].

## Music stays paused or apps stay quiet after logging out mid-dictation

Update to v0.19.4. SIGTERM now quits the app like tray Exit, which resumes paused players and restores ducked volumes. See [[Dictation]].

## On Sway, History says Pasted but nothing appeared in a GTK3 app

`wtype`'s Ctrl+V doesn't reach GTK3 widgets. Update to v0.19.4 and set up `ydotool`; without it the text is left on the clipboard. See [[Text Insertion|Text-Insertion]].

## A dictation used another Firefox window's website profile

Update to v0.19.4. The URL is now read only from the focused browser instance. If that instance isn't on the accessibility bus, no URL is used; enable browser URL detection for that profile. See [[Profiles]].

## An app stayed quiet after TypeWhisper crashed mid-recording

PipeWire and PulseAudio remember an app's last stream volume, so an app ducked during a crash came back at the lowered level. Update to v0.20.0: TypeWhisper journals each lowered volume in `Data/audio-ducking.json` and restores it on the next start, or as soon as that app plays again. Volumes from before v0.20.0 were not journaled; raise them once by hand. See [[Dictation|Dictation#languages-searchable-lists-and-ducking-v0200]].

## A period deleted the letter before it in Chrome or an Electron app

With `wtype`, Chromium could read the keycode `wtype` used for punctuation as Backspace or Escape, while History still said Typed. Update to v0.20.0. See [[Text Insertion|Text-Insertion#clipboard-cursor-context-and-paste-lock-v0200]].

## A browser dictation was pasted into a field in another window

With **Lock paste to the initial text field** on, Chromium without renderer accessibility could lock the paste to a field you had last used in another window. Update to v0.20.0: a field is locked only when it reports holding focus; otherwise the paste is locked to the window you started in, and the result goes to the clipboard if you moved away. See [[Text Insertion|Text-Insertion#clipboard-cursor-context-and-paste-lock-v0200]].

## Related pages

- [[Wayland notes|Wayland-Notes]] — the Wayland-specific causes behind most of these symptoms.
- [[GPU & CUDA|GPU-and-CUDA]] — CUDA backend requirements.
- [[About]] — the Error Log and update checks.
- [[Data and file paths|Data-and-File-Paths]] — where logs and data live.
- [[Contributing]] — how to file an issue or PR.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Corrected the Sound feedback tool to pw-play / paplay / aplay (not canberra-gtk-play). |
| 2026-06-23 | v0.10.0: updated the hotkey FAQ for the keyboard `uaccess` rule and the CUDA FAQ for on-demand runtime download (Download CUDA runtime) plus sherpa-onnx support. |
| 2026-06-24 | v0.11.0: added corrupt-cache recovery (Clear GPU runtime) to the CUDA FAQ and noted that runtime downloads are resumable. |
| 2026-07-27 | v0.13.0: added FAQ entries for correction learning not learning (accessibility bridge, app coverage, the learning guards) and for dictation being stood down while the session is locked. |
| 2026-09-07 | v0.13.1: added the protected-secrets migration notice — including bearer-token replacement and retirement of the legacy `groqApiKey`/`openAiApiKey` fields — plus the backup/API messages that come with it, and a section for CLI connection problems after the move to Unix-socket-only. |
| 2026-09-08 | v0.13.2: noted that aggressive short-clip transcription also bypasses the trailing-hallucination trim. |
| 2026-09-13 | v0.15.1: added recovery/provider troubleshooting and encouraged optional Sentry reporting for issues. |
| 2026-10-12 | v0.17.0: added the "Not enough disk space" and re-download entries. |
| 2026-10-19 | v0.18.0: worker CPU fallback and pause, the microphone test, the umask fix for Authenticated CLIs, and the support report and diagnostic log for issues. |
| 2026-10-30 | v0.19.1: Authenticated CLIs showing Ready but failing every request. |
| 2026-11-07 | v0.19.2: missing non-ASCII characters with ydotool or xdotool, the local API switch freeze, and Ctrl+Alt+F-key shortcuts. |
| 2026-11-17 | v0.19.3: the hyprlock hotkey, the mic-removal freeze, and wtype in Hyprland XWayland apps. |
| 2026-11-24 | v0.19.4: audio after SIGTERM, the Sway GTK3 paste, and another Firefox instance's profile. |
| 2026-12-09 | v0.20.0: ducked apps after a crash, wtype punctuation in Chromium, and paste lock to another window's field. |
