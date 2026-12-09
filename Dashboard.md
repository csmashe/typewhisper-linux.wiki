# Dashboard

The Dashboard gives you an at-a-glance summary of your dictation activity. It combines the upstream usage tiles with Linux-specific additions that surface how reliably your text is landing and how your individual dictations break down.

![The Dashboard showing the Words, WPM, Apps, and Time-saved tiles](images/dashboard.png)

## Time range

A **Weekly / Month / All Time** selector at the top scopes every tile on the page. Weekly counts the last 7 days, Month the last 30, and All Time all available aggregate days. Your choice is remembered between sessions.

## Headline tiles

A row of four headline tiles sits below the selector:

| Tile | What it means |
| --- | --- |
| Words | Raw total word count across the selected period. |
| Ø WPM | Your dictation throughput — words produced per minute of speaking, over the period. |
| Apps | The number of distinct applications you dictated into. |
| Saved | Estimated time saved versus typing the same text by hand. |

**Time saved** is the estimated manual-typing time at 40 WPM minus the time you actually spent speaking, floored at 0.

![Insights, insertion reliability, top apps, and writing-assist counters](images/dashboard-stats.png)

## Insights

Below the headline tiles, the **Insights** panel breaks each dictation down further:

- **Avg words / dictation** — the mean word count per dictation.
- **Avg duration** — the mean length of a single dictation.

### Insertion reliability

Because Linux insertion depends on the active session and tooling (see [[Text insertion|Text-Insertion]] and [[Wayland notes|Wayland-Notes]]), this group helps you spot when text is failing to land. The headline **Inserted** percentage is the success rate:

> (pasted + typed) ÷ (pasted + typed + clipboard-fallback + failed) × 100

Four sub-metrics sit alongside it:

| Metric | What it means |
| --- | --- |
| Inserted | Success rate (above) as a percentage. |
| Clipboard fallback | Count of times text was left on the clipboard instead of inserted. |
| Pasted / typed | Breakdown of successful insertions by strategy. |
| Failed | Count of insertions that failed outright. |

### Writing assists

A set of counters tallies how often each post-processing feature ran in the period:

| Counter | Counts |
| --- | --- |
| Cleanups | Transcripts that had a cleanup pass applied. |
| Snippets | Transcripts where a snippet expanded. |
| Corrections | Transcripts where a dictionary correction applied. |
| Prompt actions | Transcripts where a prompt action ran. |
| Translations | Transcripts that were translated. |

### Top apps

The applications you dictate into most often, each with its dictation and word counts. Pairs well with [[Profiles]] and per-app [[Text insertion|Text-Insertion]] strategies.

## Activity

A list of your most recent transcriptions in the period, each showing a preview, the time, and the target app.

Since v0.20.0 each row is a button: clicking it opens the entry in [[History]], expanded and scrolled into view. Right-click a row for **Copy**, which copies the transcription and shows a short confirmation next to the **Activity** heading (announced to screen readers), and **Open in History**.

## Open Wizard

A card at the bottom re-runs the [[Setup Wizard|Setup-Wizard]] to reconfigure your model, microphone, and hotkeys.

## Aggregate statistics and history (v0.14.1)

Headline usage totals, streaks, activity days, languages, models, and hour-of-day counts now use a separate aggregate store. Available history is imported once when the store initializes; already-deleted history cannot be recovered. Calendar summaries refresh at local midnight, including daylight-saving transitions.

**History deletion, retention limits, and disabling history saving do not erase or stop aggregate counts.** Aggregates contain counts and breakdowns rather than transcript text and live in `usage-statistics.json` under the app data directory.

Recent activity, insertion reliability, and writing-assist details still depend on retained history. They can therefore cover less data than the headline totals. Language/model breakdowns and the activity/hour views help explore the aggregate data across the selected period.

## Related pages

- [[Dictation]] — the workflow that feeds these metrics.
- [[Text insertion|Text-Insertion]] — affects the insertion-reliability metric.
- [[History]] — retained transcripts and the source of recent-activity details.
- [[Profiles]] — per-app and per-URL behavior reflected in top apps.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Dashboard screenshots. |
| 2026-06-17 | Removed the Origin column from the tiles table. |
| 2026-06-17 | Corrected the insertion-reliability definition to the success-rate formula; documented the time-range selector, the Words headline tile, the four insertion sub-metrics, the writing-assist counters, the Activity list, the Open-Wizard card, and the 40-WPM time-saved calculation. |
| 2026-09-11 | v0.14.1: documented persistent aggregate totals, calendar views, and the distinction from retained-history details. |
| 2026-12-09 | v0.20.0: Activity rows open the entry in History, with a Copy / Open in History menu. |
