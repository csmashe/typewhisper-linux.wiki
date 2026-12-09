# Data & File Paths

TypeWhisper for Linux keeps all of its state under your user-local application data directory. This page lists where each kind of data lives so you can find your settings, logs, plugins, and audio, and so you know what to copy when moving to a new machine.

## Base path

TypeWhisper stores its Linux data under the user-local application data directory exposed by .NET:

- Base path: `~/.local/share/TypeWhisper` on typical Linux setups

Everything below is relative to that base path unless otherwise noted.

## What lives where

| Path | Contents |
| --- | --- |
| `settings.json` | Your app settings (the JSON document edited through the settings UI). Since v0.20.0 keys this build doesn't know, for example ones a newer beta wrote, are kept when it saves, so going back to an older build and upgrading again keeps those settings. |
| `Data/audio-ducking.json` | Since v0.20.0, the volumes **Reduce other audio while recording** lowered, written before each change so they can be put back after a crash. See [[Dictation]]. |
| `history.json` | Retained transcription history. |
| `usage-statistics.json` | Daily aggregate usage counts and breakdowns (v0.14.1). History deletion or retention changes do not remove these aggregates. |
| `Logs/` | Application log files. Since v0.18.0 also `diagnostics.jsonl`, the opt-in [[local diagnostic log|Advanced-Settings#local-diagnostic-log-v0180]] (mode `0600`, not part of settings backups, deleted when you turn it off). |
| `Plugins/` | Installed and bundled plugins. See [[Plugins]]. |
| `Audio/` | Dictation recovery captures (`dictation-*.wav`), retained for 30 days by default since v0.15.1. Excluded from settings backups. |
| `Models/` | Downloaded local transcription models. Excluded from settings backup (re-downloadable). |
| `Runtimes/` | NVIDIA CUDA runtime libraries fetched on demand the first time you use CUDA. Absent until then; re-downloadable, so safe to exclude from backups. The **Clear GPU runtime** action on the Dictation page deletes this cache to recover from a corrupt runtime. See [[GPU & CUDA|GPU-and-CUDA]]. |
| `PluginData/` | Per-plugin editable collections, stored under `PluginData/<plugin-id>/`. Since v0.18.0 a new plugin folder is created `0700` whatever your umask. |
| `Cli/typewhisper-cli` | The API client, when you install the per-user copy from General settings. The launcher that execs it goes to `~/.local/bin/typewhisper-cli`. See [[CLI]]. |
| `secret-protection.key` | The random 32-byte key that encrypts your plugin secrets, API keys, and the local API bearer token. Mode `0600`, created atomically on first use. An existing key is never replaced — an invalid or unreadable one is reported, not overwritten — but if the file is **missing** a fresh key is generated, and it cannot decrypt anything protected by the lost key. Back it up if you care about your stored credentials. **Not included in settings backups** — see [[Backup & restore|Backup-and-Restore]]. |

Plugins are loaded from the user plugin directory at `~/.local/share/TypeWhisper/Plugins/` on typical Linux setups. Plugins that own user-editable collections (for example Webhook and Script) keep their entries under `PluginData/<plugin-id>/` so those entries survive plugin reinstalls.

## Directory permissions

The base path and `Audio/` are forced to mode `0700` (owner-only) at startup. `Directory.CreateDirectory` honors your umask, so a `0002` umask would otherwise leave the tree group-writable — and since write access to a *parent* is what governs renaming its children, that would let a peer account swap out a child directory. `Audio/` is clamped separately so recordings stay owner-only even if the base path is loosened later.

The recordings directory used by the [[Recorder]] is created owner-only for the same reason, and generated speech (TTS) files are written `0600` rather than inheriting your umask.

If either directory still grants group or other access after that tightening, **TypeWhisper refuses to start**, naming the path and the `chmod` that fixes it. The check reads the mode back rather than keying off whether `chmod` threw, because FAT and some CIFS mounts accept a `chmod` and silently ignore it.

## How data is written

Every user-data store — settings, dictionary, history, profiles, prompt actions, snippets, plugin settings and secrets, and File Memory — is written **atomically, with rollback on failure**, so a crash or a full disk part-way through a save cannot leave a truncated file behind.

A load that fails or is canceled is also never treated as "the store is empty": an unreadable file is left intact rather than being overwritten with empty contents on the next save.

Recorder captures and watch-folder exports are written to collision-safe paths and committed atomically; a watch-folder source file is deleted only after its export has committed.

## Other files outside the base path

A few integration files live under your XDG config and runtime directories rather than the app data directory:

| Path | Purpose |
| --- | --- |
| `~/.config/autostart/typewhisper.desktop` | XDG autostart entry that launches TypeWhisper on login. |
| Control socket at `$XDG_RUNTIME_DIR/typewhisper/control.sock` | Unix socket used for single-instance enforcement. A second launch hands its CLI command off to the already-running instance over this socket instead of starting a new window. **Changed in v0.13.1:** when `XDG_RUNTIME_DIR` is unavailable or unusable, the fallback is now `Runtime/` under the base path — it used to be `/tmp/typewhisper-$UID`. Update anything that hard-codes the old path. |
| `api.sock` (same directory as the control socket, same fallback) | Present while the local API is enabled. Mode `0600`, and the server checks the connecting process's UID before parsing any request. This is the only route `typewhisper-cli` uses. A companion `api.lock` serializes binding against stale-socket cleanup. Clients should read the path from the discovery file rather than assuming it. See [[HTTP API|HTTP-API]]. |
| `~/.config/typewhisper/api-discovery.json` | Written while the API runs (mode `0600`): the socket path, TCP port, and bearer token that local clients discover. Deleted when the API stops. |
| `~/.local/share/typewhisper/launcher-backups/` | Backups of any non-owned user `.desktop` launcher files that the browser URL-detection integration patches, so the integration can be removed cleanly without losing your customizations. |
| `~/.config/environment.d/typewhisper-accessibility.conf` | Written by the **Enable browser URL detection** flow on Wayland; sets `MOZ_ENABLE_ACCESSIBILITY=1` and `GTK_MODULES=gail:atk-bridge` for Firefox-family browsers. |
| `/etc/udev/rules.d/61-typewhisper-input.rules` | Installed (via `pkexec`) by the **Enable keyboard access** flow so the Wayland evdev global-hotkey backend can read keyboard event nodes. Carries an ownership marker; removed cleanly on teardown. See [[Global hotkeys|Global-Hotkeys]]. |

## Recovery audio cleanup

Since v0.15.1, dictation captures under `Audio/dictation-*.wav` are retained for **30 days by default**, enabling **Play** and **Retry** in [[History]] across app restarts. Configure **Dictation → Recovery → Keep dictation recordings for recovery (days)** for 1–365 days, or `-1` to delete on exit and at the next startup.

Expired captures and files without a history record are pruned at startup and shutdown. Cleanup preserves files when History cannot be read. Deleting a history entry also deletes its audio. To remove local dictation data, include these WAV files as well as the history store. For deliberate long-term recordings, use [[Recorder]].

## Optional Sentry reporting

Sentry crash and performance reporting is **off by default** and keeps no offline report cache on disk. Enabling it sends diagnostic metadata and timings, never audio or transcript text. Turning it off immediately discards queued reports. Local application logs and recovery recordings have their own storage rules above. See [[Advanced Settings|Advanced-Settings]] and the [Privacy Policy](https://github.com/csmashe/typewhisper-linux/blob/linux/docs/PRIVACY.md).

## Exporting everything (v0.18.0)

**Export All Data** on the [[About]] page writes this folder's user data to one archive, without credentials, models or runtimes. See [[Backup & Restore|Backup-and-Restore#export-all-data-v0180]] for what is included.

## Transcription worker sockets (v0.18.0)

The whisper.cpp and Sherpa-ONNX worker processes talk to the app over Unix sockets in the app's private runtime directory (under `XDG_RUNTIME_DIR`). If that path would be too long for a socket, a fresh owner-only temporary directory is used instead.

## Related pages

- [[Backup & restore|Backup-and-Restore]] — what to copy to preserve your setup
- [[Plugins]] — how plugins are deployed and where their data is stored
- [[Troubleshooting]] — where to look when something is not working

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added `Models/` row (backup-excluded); refined control-socket `/tmp` fallback to `/tmp/typewhisper-$UID`. |
| 2026-06-23 | v0.10.0: added the on-demand `Runtimes/` CUDA cache and the `61-typewhisper-input.rules` keyboard `uaccess` udev rule. |
| 2026-06-24 | v0.11.0: noted that the `Runtimes/` CUDA cache can be cleared in-app via Clear GPU runtime. |
| 2026-07-27 | v0.13.0: documented the enforced `0700` directory permissions (startup fails closed) and atomic, rollback-on-failure writes across every user-data store. |
| 2026-09-07 | v0.13.1: added `secret-protection.key` (and what happens if it goes missing), the API socket and discovery file, and the installed CLI payload; noted owner-only recordings and TTS output, and that the socket fallback moved from `/tmp/typewhisper-$UID` to `Runtime/` under the base path. |
| 2026-09-11 | v0.14.1: added the aggregate usage-statistics file and corrected the history storage path. |
| 2026-09-13 | v0.15.1: updated recovery audio retention and explained Sentry reporting has no offline cache. |
| 2026-10-19 | v0.18.0: the diagnostic log file, owner-only plugin folders, Export All Data, and the transcription worker sockets. |
| 2026-12-09 | v0.20.0: `settings.json` keeps keys from newer builds, and the `Data/audio-ducking.json` journal. |
