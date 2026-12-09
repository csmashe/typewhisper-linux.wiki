# About & Updates

The About page shows version information, lets you check for updates, and exposes the Error Log used for diagnosing issues.

![The About page: version (0.8.0), Check for Updates, the GPL-3.0-or-later / copyright line, the Settings Backup card, and the Error Log](images/about.png)

## Version info

_The version, license, and copyright are shown at the top of the About page screenshot above._

The About page reports the installed version of TypeWhisper. The license is shown as **GPL-3.0-or-later**.

## Checking for updates

The app checks GitHub Releases for a newer version. There are two ways an update surfaces:

- The **Check for Updates** button on the About page.
- A daily background check that surfaces a non-obtrusive banner when an update is available (before v0.20.0 it ran only at startup; see [below](#update-reminders-v0200)).

_The **Check for Updates** button is shown above (reporting "You're on the latest version"); the non-obtrusive banner appears only when a newer GitHub release is available._

A check resolves to one of four states:

| State | What you see |
| --- | --- |
| On the latest version | "You're on the latest version." |
| Ahead of latest | A dev build newer than the latest published release is reported as such. |
| Update available | The message names the new version and a **Download** button appears, opening the release page. |
| Check failed | "Couldn't check for updates right now" when the check could not reach GitHub. |

> **Note:** Installing an update is still a manual download. In-place self-update (downloading and applying a new build automatically) is not implemented in this Linux branch. See [[Roadmap]] for what is planned.

## Error Log

The About page includes an **Error Log** section. Among other entries, it records a per-window AT-SPI walk diagnostic used for diagnosing Wayland URL-detection issues.

The Error Log header has two buttons: **Export Diagnostics** writes the error log out to a file you can attach to a bug report, and **Clear** (shown only when there are entries) empties the log.

_The **Error Log** is shown at the bottom of the About page screenshot above (empty — "No errors recorded" — on a healthy system)._

Look for one-line entries such as:

```text
AT-SPI URL walk: process=firefox matched-app='Firefox' nodes-walked=N best-score=... result=...
```

In those entries, `matched-app=none` means the browser is not exposing AT-SPI, and `result=null` with a non-null `best-score` means the walker reached the address bar but did not recognize it. See [[Wayland notes|Wayland-Notes]] for enabling browser URL detection, and [[Troubleshooting]] for working through common problems.

## Project links and install location (v0.14.1)

About provides project/support links and an **Open install location** action. Use the install-location action to find the application files associated with the running build; it is separate from the user data directory described in [[Data and file paths|Data-and-File-Paths]].

## Support Report (v0.18.0)

**Support Report → Export Report** saves a JSON file that describes the app's current state for a bug report:

- app and system versions, distribution, desktop session (Wayland or X11) and hotkey backend;
- microphones, numbered, with default and selected flags but no names;
- the engine, model, readiness, streaming and acceleration;
- plugin enabled and ready states, profile and prompt metadata, behaviour settings and data counts;
- the [[local diagnostic log|Advanced-Settings#local-diagnostic-log-v0180]] entries, if that log is on.

It never includes audio, transcripts, prompts, names, file paths, API keys or error messages. Model IDs from an OpenAI-compatible server, a script or a third-party plugin are left out. Collecting the report loads no model, activates no plugin and makes no network call, and nothing is sent anywhere. If part of the report cannot be collected, the rest is still saved and the failed part is listed. **Export Diagnostics** in the Error Log is unchanged; it includes error message text.

## Export All Data (v0.18.0)

The Settings Backup card has an **All Data** section with **Export All Data**. See [[Backup & Restore|Backup-and-Restore#export-all-data-v0180]].

## Delete All Data (v0.19.0)

**Delete All Data…** removes everything TypeWhisper stores on this computer after a confirmation; **Also delete downloaded models and GPU runtimes** extends it to those. Confirming stops dictation and other work, then restarts TypeWhisper, which deletes the data as it starts and opens setup like a new installation; a deletion that is interrupted finishes at the following start. Installed plugins, the command line tool, the autostart entry, shortcuts TypeWhisper set up, and a model folder you chose outside the data folder stay. Consider **Export All Data** first.

## Long paths wrap (v0.19.4)

A long data folder (for example a deep `XDG_DATA_HOME`) or AppImage path no longer runs past the edge of its box at the compact 960×640 window size. Both path rows wrap.

## Update reminders (v0.20.0)

The update check used to run once per launch, so an app left in the tray for days never heard about a newer release, and the banner could only be dismissed for good.

- The check now repeats daily for as long as TypeWhisper runs. It waits while you are recording, retries a failed check after an hour, and falls back to the last release it found when a refresh fails.
- The banner ("Update available — v…") has **Release notes**, **Later** (hides the reminder for a day) and **Skip this version** (no reminder until a newer version is out).
- Each new version also raises one desktop notification, "TypeWhisper … is available", for tray-only users. If the notification can't be shown, it is tried again on the next check.
- In a narrow window the banner's buttons wrap onto another line and the version stays visible.

Installing is still a manual download.

## Related pages

- [[Roadmap]] — planned work, including in-place self-update.
- [[Wayland notes|Wayland-Notes]] — Wayland URL detection and active-window setup.
- [[Troubleshooting]] — diagnosing common issues.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added About page screenshot. |
| 2026-06-17 | Corrected license to GPL-3.0-or-later; documented the four update states, the Export Diagnostics button, and the Clear error-log button. |
| 2026-09-11 | v0.14.1: documented project/support links and opening the install location. |
| 2026-10-19 | v0.18.0: documented the Support Report export and the Export All Data entry point. |
| 2026-10-25 | v0.19.0: added Delete All Data. |
| 2026-11-24 | v0.19.4: long install and data paths wrap. |
| 2026-12-09 | v0.20.0: daily update checks while running, the Release notes / Later / Skip this version banner, the desktop notification, and the wrapping banner. |
