# Dashboard

The Dashboard gives you an at-a-glance summary of your dictation activity. It combines the upstream usage tiles with Linux-specific additions that surface how reliably your text is landing and how your individual dictations break down.

> 📸 **Screenshot needed:** The full Dashboard page showing all metric tiles populated with real data (words-per-minute, top apps, time-saved, insertion reliability, and per-dictation averages).

## Tiles

The Dashboard is built from the upstream tiles plus the Linux branch additions described in the project README.

| Tile | What it means | Origin |
| --- | --- | --- |
| Words per minute | Your dictation throughput — how many words you produce per minute of speaking. | Upstream |
| Top apps | The applications you dictate into most often. | Upstream |
| Time saved | An estimate of the time saved by dictating instead of typing. | Upstream |
| Insertion reliability | How reliably transcribed text was inserted into the target application. A Linux addition that reflects the per-app text-insertion strategy in use. | Linux branch |
| Average words | The average number of words per dictation. | Linux branch |
| Average duration | The average length of a single dictation. | Linux branch |

> 📸 **Screenshot needed:** Close-up of the Linux-specific tiles — insertion reliability and the per-dictation averages (average words and average duration) — so the additions are clearly visible.

## Upstream usage tiles

- **Words per minute** tracks how fast you dictate, measured across your transcriptions.
- **Top apps** highlights where your dictation actually goes, which pairs well with [[Profiles]] and per-app [[Text insertion|Text-Insertion]] strategies.
- **Time saved** estimates the productivity gain from speaking instead of typing.

## Linux additions

The Linux branch adds three tiles on top of the upstream set:

- **Insertion reliability** — a metric for how reliably your transcribed text reaches the target app. Because Linux insertion depends on the active session and tooling (see [[Text insertion|Text-Insertion]] and [[Wayland notes|Wayland-Notes]]), this tile helps you spot when text is failing to land.
- **Average words** — the mean word count per dictation.
- **Average duration** — the mean length of each dictation.

## Related pages

- [[Dictation]] — the workflow that feeds these metrics.
- [[Text insertion|Text-Insertion]] — affects the insertion-reliability metric.
- [[History]] — the underlying record of your transcriptions.
- [[Profiles]] — per-app and per-URL behavior reflected in top apps.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
