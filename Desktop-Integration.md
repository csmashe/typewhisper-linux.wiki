# Desktop Integration

TypeWhisper integrates with your Linux desktop through a tray icon, XDG autostart, single-instance enforcement, and a user-level desktop launcher. This page describes those integration points and the environment variables that affect them.

## Tray icon and close-to-tray

TypeWhisper provides a tray icon where the current desktop environment exposes a compatible system tray. The "close to tray" setting is gated on whether a real system tray is actually registered — detected via a D-Bus probe at startup — so the app can't hide itself with no way back to the UI.

Since v0.18.0 the tray menu has **Paste Last Transcription** and **Copy Last Transcription**. Paste waits for the menu to close and pastes only into an identified app. If the window behind the menu is a panel, the shell, TypeWhisper itself or unknown, the text is copied to the clipboard instead.

On GNOME Wayland, tray icons need the AppIndicator extension. See [[Wayland notes|Wayland-Notes]] for the install steps.

The tray icon is separate from the launcher/dock icon. When running from source with `dotnet run`, GNOME may not match the process to a registered desktop entry, so the dock or app switcher can show a generic icon. The desktop installer registers the `.desktop` file and icon theme entry for that case.

## Autostart

TypeWhisper integrates with XDG autostart through `~/.config/autostart/typewhisper.desktop`, so it can start with your session.

Since v0.13.1 the toggle checks that it owns that file before touching it. If an entry of that name is already there and is not one TypeWhisper wrote — you hand-edited it, or another tool created it — TypeWhisper leaves it alone and tells you (*"left the foreign or customized autostart entry … untouched"*) rather than overwriting it on enable or deleting it on disable. The KDE shortcut integration applies the same ownership check to its own target.

## Single-instance enforcement

TypeWhisper enforces a single instance using a Unix control socket under `XDG_RUNTIME_DIR` (since v0.13.1, falling back to a `0700` `Runtime/` directory under the app's base path when `XDG_RUNTIME_DIR` is unavailable — the fallback used to be `/tmp/typewhisper-$UID`). A second launch hands its CLI command off to the already-running instance over a JSON control protocol, instead of starting a new window. See [[CLI]] for the commands a second launch can pass along.

When the local API is enabled it places a second socket, `api.sock`, in the same directory — that is the route `typewhisper-cli` uses. See [[HTTP API|HTTP-API]].

## Environment variables

| Variable | Effect |
| --- | --- |
| `TYPEWHISPER_DISABLE_IME=1` | Disables Avalonia X11 IME integration when debugging input-method issues. |
| `TYPEWHISPER_TRANSCRIPTION_WORKER=0` | Runs whisper.cpp and Sherpa-ONNX inside the app process instead of the recoverable worker process (v0.18.0). For diagnosis only: a native crash then closes the app. See [[Transcription Engines|Transcription-Engines#local-engines-run-in-a-worker-process-v0180]]. |

## Desktop install script

The desktop install script publishes the app, installs it under the user profile, and creates a launcher icon. See [[Installation]] for the full install and uninstall steps.

## Opening a settings page (v0.19.0)

`typewhisper --page <page>` opens a settings page, starting the app if needed: dashboard, dictation, shortcuts, text-insertion, file-transcription, recorder, history, dictionary, snippets, profiles, prompts, plugins, general, appearance, advanced or about. `--page plugin:<id>` opens one plugin ([[Plugins]]). An unknown page is refused with `unknown settings page '<name>'`.

## Close to tray after the tray goes away (v0.19.2)

The tray check used to run only at startup. If the tray host went away later (a panel restart, or the StatusNotifier watcher exiting), closing the window still hid it, leaving no tray icon and no taskbar entry. The tray is now checked again when you close the window: with a tray, the window hides as before; without one, the app quits. The tray hint on [[General Settings|General-Settings]] follows the change too.

## Openbox workspaces and SIGTERM (v0.19.3)

- On Openbox and other X11 window managers without `_NET_WM_STATE_STICKY`, the recording overlay, live text window and learned-correction toast stayed on the first workspace. They now also ask for all desktops through `_NET_WM_DESKTOP`.
- Stopping TypeWhisper with SIGTERM (`kill`, logout) in Automatic microphone mode left a `pactl subscribe` process behind each time. A SIGTERM handler now stops it.

## SIGTERM quits like tray Exit (v0.19.4)

- The first SIGTERM (logout, `kill`) runs the same quit as tray **Exit**, so paused media and ducked volumes are restored (see [[Dictation]]). The app exits with status 0 when the quit finishes.
- If the quit hasn't finished after 15 seconds, the app restores audio and media itself and exits with status 143 (128 + SIGTERM). A second SIGTERM still ends it right away. SIGINT and SIGHUP are unchanged.
- An idle SIGTERM no longer leaves the Automatic microphone watcher's `pactl subscribe` behind.

## Related pages

- [[Installation]] — install formats and the desktop install script.
- [[CLI]] — the control commands handed to a running instance.
- [[Wayland notes|Wayland-Notes]] — GNOME tray icon setup and other Wayland specifics.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-09-07 | v0.13.1: autostart (and the KDE integration) now refuse to overwrite or delete an entry TypeWhisper does not own; noted the API socket beside the control socket and the socket fallback moving from `/tmp` to `Runtime/` under the base path. |
| 2026-10-19 | v0.18.0: tray Paste/Copy Last Transcription, and the `TYPEWHISPER_TRANSCRIPTION_WORKER` variable. |
| 2026-10-25 | v0.19.0: added typewhisper --page. |
| 2026-11-07 | v0.19.2: close to tray quits when the tray host has gone away. |
| 2026-11-17 | v0.19.3: overlay windows on every Openbox workspace; no leftover pactl after SIGTERM. |
| 2026-11-24 | v0.19.4: SIGTERM runs the tray Exit quit, with a 15-second fallback and exit codes 0/143. |
