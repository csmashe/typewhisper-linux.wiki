# About & Updates

The About page shows version information, lets you check for updates, and exposes the Error Log used for diagnosing issues.

![The About page: version (0.8.0), Check for Updates, the GPL-3.0 / copyright line, the Settings Backup card, and the Error Log](images/about.png)

## Version info

_The version, license, and copyright are shown at the top of the About page screenshot above._

The About page reports the installed version of TypeWhisper.

## Checking for updates

The app checks GitHub Releases for a newer version. There are two ways an update surfaces:

- The **Check for Updates** button on the About page.
- A once-per-day check at startup that surfaces a non-obtrusive banner when an update is available.

_The **Check for Updates** button is shown above (reporting "You're on the latest version"); the non-obtrusive banner appears only when a newer GitHub release is available._

> **Note:** Installing an update is still a manual download. In-place self-update (downloading and applying a new build automatically) is not implemented in this Linux branch. See [[Roadmap]] for what is planned.

## Error Log

The About page includes an **Error Log** section. Among other entries, it records a per-window AT-SPI walk diagnostic used for diagnosing Wayland URL-detection issues.

_The **Error Log** is shown at the bottom of the About page screenshot above (empty — "No errors recorded" — on a healthy system)._

Look for one-line entries such as:

```text
AT-SPI URL walk: process=firefox matched-app='Firefox' nodes-walked=N best-score=... result=...
```

In those entries, `matched-app=none` means the browser is not exposing AT-SPI, and `result=null` with a non-null `best-score` means the walker reached the address bar but did not recognize it. See [[Wayland notes|Wayland-Notes]] for enabling browser URL detection, and [[Troubleshooting]] for working through common problems.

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
