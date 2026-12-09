# History

The History page keeps a searchable record of your recent transcriptions and the text TypeWhisper has produced. It also turns the edits you make into correction suggestions that can feed your dictionary.

![The History page: search box, app filter, Export / Clear all, the entry counter, and the timeline of recent transcriptions](images/history.png)

## Searchable history and recent transcriptions

History stores your transcriptions so you can search and review recent results. The search box matches against the final text, the original raw transcription, and the source app name. An **App** filter narrows the timeline to entries from a single application (the filter list is built from the apps that appear in your history).

![An expanded history entry showing its full text, metadata (date, word count, language), and per-entry actions: Edit, Copy, Add term, Play, and Delete](images/history-entry.png)

You can export the entries currently shown to **CSV**, **Markdown**, **JSON**, or **plain text**.

Entry timestamps are shown in **your local time zone**. Before v0.13.1, History, the [[Dashboard]], and the [[About]] page rendered stored UTC values as though they were local, so entries appeared at the wrong time by your UTC offset.

> **Audio availability:** **Play** and **Retry** require the entry's WAV to remain on disk. Since v0.15.1, dictation captures are retained for **30 days by default**; change this under **Dictation → Recovery**. Text can remain in History after its audio expires.

> **Note:** History can contain personal or sensitive transcribed text. Treat it like any other record of what you have dictated, and use the retention controls below if you do not want transcriptions stored indefinitely.

## Inspect panel — what was sent to the LLM

Each history entry has an **Inspect / view source** panel that shows exactly what
TypeWhisper produced and what it sent to any LLM for that entry. It has two parts:

- **Raw → final diff** — a word-level comparison of the raw transcript against the
  final inserted text, so you can see precisely what cleanup, translation, or a
  prompt action changed.
- **One card per LLM call** — for every LLM call behind the entry (a prompt
  action, cleanup, translation, or memory extraction), a card showing the stage,
  the provider and model, a **local-vs-cloud** badge (whether the text stayed on
  this machine or went to a cloud provider), the exact **system** and **user**
  prompts, any **injected memory context**, and the model's **response**.

This makes it auditable what left your machine for each dictation, rather than
having to trust that cleanup "just ran locally."

> **Opt-in.** Capturing the full prompt and injected memory context is more
> sensitive than storing the plain transcript, so it is **off by default**. Turn
> on **Capture LLM prompt provenance** on the [[Advanced settings|Advanced-Settings]]
> page to record it for new dictations. While it is off, the Inspect panel says so
> (and points you to Advanced) instead of looking as if no LLM was used. It also
> requires history saving to be on, since it attaches to the stored entry.

## Spoken commands in history

[[Spoken commands|Prompts]] (keyphrase mode) are recorded here like dictations,
tagged with a violet **"Command"** badge in the entry header so they're
recognizable at a glance. The entry preview shows the result; the raw → final diff
reads **source text → result** (the selected text for an edit, the command itself
for a create), and the command's LLM request/response appears in the Inspect panel
when provenance capture is on. Successful commands retain this presentation. Failed dictation runs can also have
recovery entries with failure status, as described below; cancellation does not
create a successful command result.

## Retention

History retention is configured on the Advanced page, with modes `Duration` (default 90 days), `Forever`, or `Until app closes`, plus a `Save to history` toggle for runs you do not want stored. See [[Advanced settings|Advanced-Settings]] for the full set of retention controls.

## Correction suggestions

TypeWhisper generates correction suggestions from the edits you make to entries in history. These suggestions can optionally be auto-learned into your dictionary, and they carry confidence scoring so you can judge how reliable a suggested correction is.

**To have corrections saved to your dictionary automatically, you must turn on _Auto-learn approved history corrections_ on the [[Dictation]] settings page** — it is **off by default**. With it on, clear phrase-level corrections from your history edits flow into the [[Dictionary]] as entries (tracked with a `CorrectionSuggestion` or `AutoLearned` source) so future transcriptions apply the correction automatically.

With it **off**, your edits still generate suggestions, but they are surfaced inline on the edited entry for review instead of being saved silently. Each suggested correction appears as a row with editable **Original** and **Replacement** fields, a checkbox to approve it, and a confidence label. Use **Save approved corrections** to write the checked rows into the [[Dictionary]], or **Dismiss** to discard them.

_Once a correction is learned, it appears in the [[Dictionary]] with a `CorrectionSuggestion` source (`Correction` is the entry type, not its source) — see the entry screenshot on the [[Dictionary]] page._

## History retention versus usage counts (v0.14.1)

The [[Dashboard]] now stores aggregate usage separately from transcript history. Deleting entries, shortening history retention, or disabling history saving does not erase or stop those counts. The separate `usage-statistics.json` store contains daily counts and app/language/model/hour breakdowns rather than transcript text. Recent activity and history-derived reliability/assist details still depend on the history you retain.

## Recovering a dictation (v0.15.1)

With **Save to history** enabled, failed transcription or processing runs appear in the timeline with a failure status and sanitized cause. They are excluded from successful-result exports, the local API's history listing, and the recent-transcriptions palette.

1. Fix the reported issue, such as an unavailable provider or missing login.
2. Find the entry in **History** and choose **Retry** while its recording is available.
3. Wait for transcription and post-processing. A successful retry replaces the entry and **copies the recovered text to the clipboard**; paste it where you want it.

Retry uses the entry's matching profile, recorded transcription task, and app context, together with current model/language settings. It is not an exact replay of every original setting. It cannot overlap a live dictation or another retry. A failed retry preserves text already in the entry; missing audio is reported explicitly.

Under **Dictation → Recovery → Keep dictation recordings for recovery (days)**, choose 1–365 days (default **30**) or `-1` to delete captures when the app closes. Expired captures and orphans are pruned at startup and shutdown. Deleting an entry also deletes its audio. Recovery recordings are local files and are not sent to Sentry.

## Read aloud and multi-select (v0.16.0)

Each entry has a **Read aloud** action that speaks the transcription through the configured TTS provider; it turns into **Stop reading** while it plays. Collapsing, editing, deleting or clearing that entry stops only its own speech, never a newer readback started elsewhere or the automatic post-dictation readback. A global **read-last-transcription** shortcut does the same for the most recent entry (see [[Global Hotkeys|Global-Hotkeys]]).

A **selection mode** adds a checkbox per entry, **select all shown**, **export the selection** and a confirmed **bulk delete**. The selection is by entry id, so it survives refreshes and filter changes. Delete removes exactly the entries that were listed when the confirmation opened (entries added meanwhile are kept), keeps audio files still referenced by a remaining entry, stops a selected entry that is being read aloud first, and reports how many entries were deleted. Export fails before writing anything if a selected entry no longer exists.

## Fixes (v0.19.2)

- If History export can't write the file, an error dialog now names the problem. Before, the picker closed and nothing happened.
- A search or app filter that hides every entry says "No matching recordings." instead of "No recordings yet.".
- When the speech provider refuses **Read aloud**, the row says "Could not read aloud. Check the speech provider and voice in Advanced." with the provider's error, instead of silently going back to idle.

## Correction learning fixes (v0.19.3)

- A fix typed right after dictating in native-Wayland Firefox is learned even when the trailing space lands after TypeWhisper reads the field.
- Clicking **Undo** on the learned-correction toast no longer takes AT-SPI focus, so the next dictation still learns.
- The toast stays on its monitor after Undo, and for `GDK_SCALE=2` GTK apps on X11 it anchors to the window's real frame instead of GTK's scaled field position.
- Records store the profile id, so **Retry** finds the profile after it is renamed.

## Retention and reference flags (v0.19.4)

- A kept entry no longer loses its recording when retention purges an older entry that shared the same audio file. See [[Advanced settings|Advanced-Settings]].
- The screen and clipboard reference flags (`ScreenContextApplied`, `ClipboardContextApplied`) are set only when a cleanup request carrying them reached the provider. Before, turning off the LLM provider mid-recording made cleanup fall back to Light without a request, yet the entry still said the references were applied. See [[Text Cleanup|Text-Cleanup]].

## Processing times and opening from the Dashboard (v0.20.0)

An expanded entry now shows rows for **Engine** (engine and model), **Transcription time**, **LLM** (provider and model) and **LLM time**. Older entries leave out the rows they have no data for.

- **Transcription time** runs from the moment the microphone stopped until the transcript was ready, including a model load. A History **Retry** records its own time, measured from the start of the retry.
- **LLM** and **LLM time** appear when cleanup, a prompt action or translation ran an LLM. The time runs until the first non-empty reply, so a streamed reply leaves out the time spent typing it, and a failed or empty call names the LLM but records no time. A retry keeps the LLM details of a final text it keeps.
- These details are saved whenever history is; the prompts and replies themselves are still saved only with **Capture LLM prompt provenance** on.

Clicking a recent transcription on the [[Dashboard]] opens it here: a search or app filter is cleared only if it would hide the entry, more entries are loaded until it is listed, and it is expanded, scrolled into view and focused. An entry that is already open keeps its unsaved edit.

## Related pages

- [[Advanced settings|Advanced-Settings]] — history retention modes, the save-to-history toggle, and the LLM-provenance capture setting.
- [[Dictionary]] — where auto-learned corrections land and how dictionary entries are tracked.
- [[Prompts & AI Actions|Prompts]] — spoken commands, which are recorded here with a Command badge.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added History list and entry-detail screenshots. |
| 2026-06-17 | Documented the Auto-learn approved history corrections requirement. |
| 2026-06-17 | Fixed the learned-correction source (`CorrectionSuggestion`, not `Correction`); added the App filter, search scope, export formats, Play/session-WAV caveat, and the inline correction-review UI shown when auto-learn is off. |
| 2026-06-17 | Removed unused screenshot placeholders. |
| 2026-07-08 | v0.12.0: documented the Inspect / view-source panel (raw→final diff, per-call provenance with local-vs-cloud badge and response) and its opt-in capture setting, plus spoken commands appearing here with a Command badge. |
| 2026-09-07 | v0.13.1: History, Dashboard, and About now render timestamps in your local time zone (they were previously shown as UTC). |
| 2026-09-11 | v0.14.1: clarified that history retention does not clear or disable aggregate usage statistics. |
| 2026-09-13 | v0.15.1: documented failure entries, Retry, clipboard delivery, and the new 30-day recovery-audio default. |
| 2026-10-04 | v0.16.0: documented Read aloud / Stop reading, the read-last-transcription shortcut, and selection mode with select-all, export and bulk delete. |
| 2026-11-07 | v0.19.2: export failures show an error dialog, "No matching recordings." for empty searches, and Read aloud failures are explained. |
| 2026-11-17 | v0.19.3: correction learning after a late trailing space or Undo, toast placement, and retry by profile id. |
| 2026-11-24 | v0.19.4: shared recordings survive retention, and the reference flags reflect what cleanup actually sent. |
| 2026-12-09 | v0.20.0: Engine, Transcription time, LLM and LLM time rows, and opening an entry from the Dashboard. |
