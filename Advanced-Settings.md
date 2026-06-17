# Advanced Settings

The Advanced page covers history retention, whether runs are saved, model memory behavior, long-term memory, and spoken feedback.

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

## Model auto-unload

TypeWhisper can unload the active model after an idle period to free resources. **Auto-unload model** is a dropdown of fixed choices — **Never**, **30 seconds**, **1 minute**, **5 minutes**, **15 minutes** (default **Never**, which keeps the model loaded).

_The **Auto-unload model** control is shown in the Recording section of the screenshot at the top of this page._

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

## Related pages

- [[History]] — searching and managing stored transcriptions.
- [[Memory]] — how long-term memory extraction and recall work.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Advanced settings screenshots. |
| 2026-06-17 | Corrected auto-unload to a fixed dropdown and history retention to its real Duration options; added memory privacy caveat, spoken-feedback prerequisite, and save-to-history insertion note. |
