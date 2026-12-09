# Advanced Settings

The Advanced page covers history retention, whether runs are saved, LLM prompt provenance capture, model memory behavior, long-term memory, spoken feedback, and optional Sentry crash and performance reporting.

![The Advanced page: Memory (Enable memory), Recording (Auto-unload model, Spoken feedback + provider + voice), and the start of the Data section](images/advanced-settings.png)

## History retention

You choose how long transcription history is kept from a single dropdown:

| Option | Behavior |
| --- | --- |
| 1 day | Keeps history for one day. |
| 7 days | Keeps history for seven days. |
| 30 days | Keeps history for thirty days. |
| 90 days | Keeps history for ninety days (default). |
| Forever | Keeps history indefinitely. |
| Until app closes | Discards history when the app exits. |

The first four options are Duration retention; the last two switch the retention mode.

![The Data section: Save transcriptions to history, and History retention set to 90 days](images/advanced-data.png)

### Save to history

Use the **Save to history** toggle to skip storing runs you do not want kept. With this off, transcriptions are still inserted into the active app as usual — they are simply not stored in history.

See [[History]] for searching and managing stored transcriptions.

### Capture LLM prompt provenance

The **Capture LLM prompt provenance** toggle records, for each entry, the exact
prompt, provider, injected memory context, and response sent to the LLM, so you
can review it later in the [[History]] **Inspect** panel. It is **off by default**
because capturing full prompts and injected context is more sensitive than storing
the plain transcript, and it **requires history saving** (the provenance is
attached to the stored entry). With it off, nothing extra is recorded and the
Inspect panel tells you the capture is off.

> **Privacy:** when capture is on, the stored history entry contains the full
> prompt text and any injected memory context — including anything sent to a cloud
> LLM provider. Treat that history like any other record of sensitive text.

## Model auto-unload

TypeWhisper can unload idle models after a period without use to free memory. **Auto-unload idle models** (called **Auto-unload model** before v0.17.0) is a dropdown of fixed choices — **Never**, **30 seconds**, **1 minute**, **5 minutes**, **15 minutes** (default **Never**, which keeps models loaded).

Since v0.17.0 the setting covers two kinds of model:

- **The active speech model.** It is unloaded and loads again for the next transcription.
- **The Gemma 4 (Local) text model.** It is released from memory but stays selected and ready, so prompts, translation and memory still offer it, and the next request loads it again (about 2 seconds for the E2B model when its file is in the disk cache). A release waits for a running request, model load or download, and tries again a few seconds later. Its plugin settings show "Model ready. It is not in memory now and loads on its next use." while it is released.

A changed choice applies within a minute, also to a model that is already idle. Other local text providers keep their model loaded.

_The **Auto-unload idle models** control is shown in the Recording section of the screenshot at the top of this page._

## Memory

The **Memory enable** toggle turns on optional long-term memory. It is gated: it only becomes available when you have both a memory storage plugin and an available LLM provider.

_The **Enable memory** toggle is shown in the Memory section of the screenshot at the top of this page._

When enabled, eligible transcriptions are sent to the LLM to extract durable facts that future prompt actions can recall as context. See [[Memory]] for details.

> **Privacy:** with a cloud LLM provider, your transcript text is uploaded off-device to that provider and stored as memory. Use a local provider to keep memory extraction on-device.

## Spoken feedback

You can have TypeWhisper speak feedback aloud.

| Control | What it does |
| --- | --- |
| Spoken feedback toggle | Turns spoken feedback on or off. |
| Provider | Selects the TTS provider. Defaults to the bundled Linux system TTS. |
| Voice | Selects the voice for the chosen provider. |

Spoken feedback requires a system TTS backend — **espeak-ng**, **espeak**, or **speech-dispatcher** installed. If none is present, the controls are disabled and a note tells you what to install.

_The **Spoken feedback** toggle, provider (Linux system voice), and voice selectors are shown in the Recording section of the screenshot at the top of this page._

## Optional Sentry reports (v0.15.1)

**Send anonymous crash and performance reports** is under **Advanced → Data** and is **off by default**. We would appreciate you turning it on, especially if you are having crashes, errors, or slow dictation, to help us diagnose problems across Linux setups.

When you enable it, TypeWhisper sends reports to the Excel on the Web Sentry project. They include app version and install kind, OS/runtime and hardware details, engine/model names, error types and stack traces, startup/dictation timings, audio duration, and transcript character count.

Reports exclude audio, transcript and prompt text, clipboard contents, window titles and URLs, API keys, exception message text, and persistent user/install identifiers. There is no offline report cache. Turning the switch off stops reporting immediately and discards queued reports.

See the [Privacy Policy](https://github.com/csmashe/typewhisper-linux/blob/linux/docs/PRIVACY.md) for the full details. This switch controls Sentry diagnostics; cloud transcription and LLM providers still receive the inputs you choose to process through them.

Recovery audio retention is a separate local-data setting under **Dictation → Recovery**; see [[Dictation]] and [[History]].

## Local diagnostic log (v0.18.0)

**Advanced → Data → Keep a local diagnostic log** (off by default) records what each dictation did, step by step, to `~/.local/share/TypeWhisper/Logs/diagnostics.jsonl` (mode `0600`), so you can attach it to a support request without sending anything. It is independent of Sentry reporting: you can use either, both or neither.

- **What it records:** app start, window shown, exit and crashes; each dictation's steps (audio capture, model load, transcription, vocabulary rescoring, post-processing, insertion, streaming finalize) with timings and outcomes; engine and model names; error types and method names.
- **What it never records:** audio, transcripts, prompts, clipboard contents, window titles, file names, API keys or error messages. Every entry is checked against a fixed list of allowed fields when it is written, pruned and exported, and anything else is dropped.
- **Keep entries for:** 1, 3, 7 (default), 14 or 30 days. The file is also capped at 2 MB.
- **Export log…** saves a copy, and **Delete log** empties it. Turning the log off deletes it.
- It is never sent anywhere and is not part of settings backups. While it is on, the [[support report|About#support-report-v0180]] includes its entries.

## Smallest AI voice (v0.19.0)

**Spoken feedback provider** can use **Smallest AI** Lightning voices ([[Other Plugins|Other-Plugins]]). The Linux system voice and its default-voice entry are now translated.

## Reference context (v0.19.2)

**Use on-screen text** and **Use clipboard text** give Medium and High cleanup a short snippet of the focused field and nearby labels, or your clipboard text, as spelling reference for names and identifiers. Both are off by default; password fields are never read, and with a cloud provider the text is sent to it. Profiles can override each one. See [[Text Cleanup|Text-Cleanup]] for the limits and how the text is framed.

## Spoken feedback provider (v0.19.3)

With no system voice installed (espeak-ng, espeak or speech-dispatcher), the **Spoken feedback** provider picker was greyed out, so you couldn't switch to a working provider such as Supertonic. The picker is now enabled whenever there is more than one provider. The on/off switch and the voice picker still depend on the selected provider being usable, and they update as soon as you choose one.

## Retention keeps shared recordings (v0.19.4)

When an expired history record and a kept one pointed at the same recording, the startup retention purge deleted the file along with the expired record, and the kept entry lost its audio. Retention now uses the same reference check as **Delete** and **Clear all**: a recording is deleted only once no remaining record uses it. Recordings used only by expired records are still deleted.

## Plugin settings failures in the diagnostic log (v0.20.0)

The local diagnostic log, and Sentry when it is on, now also record plugin settings failures: building a plugin's settings card, reading or saving its settings, validation, model list refresh, settings actions, collection item tests and timeouts. Each entry holds only the plugin id, a fixed stage name, the action name and the outcome; messages and setting keys are never recorded. A failed plugin disable is recorded too, and error entries carry the innermost error code (on Linux, the `errno` when a plugin's helper program can't start).

## Related pages

- [[History]] — searching and managing stored transcriptions, and the Inspect panel the provenance capture feeds.
- [[Memory]] — how long-term memory extraction and recall work.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Advanced settings screenshots. |
| 2026-06-17 | Corrected auto-unload to a fixed dropdown and history retention to its real Duration options; added memory privacy caveat, spoken-feedback prerequisite, and save-to-history insertion note. |
| 2026-07-08 | v0.12.0: documented the opt-in Capture LLM prompt provenance setting (feeds the History Inspect panel, requires history saving) and its privacy caveat. |
| 2026-09-13 | v0.15.1: documented the default-off Sentry switch, diagnostic contents, immediate opt-out, and separate recovery retention. |
| 2026-10-12 | v0.17.0: the setting is now "Auto-unload idle models" and also releases the Gemma 4 (Local) text model, which stays ready and loads again on the next request. |
| 2026-10-19 | v0.18.0: documented the opt-in local diagnostic log. |
| 2026-10-25 | v0.19.0: noted the Smallest AI voice and translated system voice name. |
| 2026-11-07 | v0.19.2: added the Reference context switches. |
| 2026-11-17 | v0.19.3: the spoken feedback provider can be changed when the system voice is unavailable. |
| 2026-11-24 | v0.19.4: history retention no longer deletes a recording a kept entry still uses. |
| 2026-12-09 | v0.20.0: plugin settings failures are recorded in the diagnostic log and Sentry. |
