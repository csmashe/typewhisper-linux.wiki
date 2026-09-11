# About & Updates

The About page shows version information, lets you check for updates, and exposes the Error Log used for diagnosing issues.

![The About page: version (0.8.0), Check for Updates, the GPL-3.0-or-later / copyright line, the Settings Backup card, and the Error Log](images/about.png)

## Version info

_The version, license, and copyright are shown at the top of the About page screenshot above._

The About page reports the installed version of TypeWhisper. The license is shown as **GPL-3.0-or-later**.

## Checking for updates

The app checks GitHub Releases for a newer version. There are two ways an update surfaces:

- The **Check for Updates** button on the About page.
- A once-per-day check at startup that surfaces a non-obtrusive banner when an update is available.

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
