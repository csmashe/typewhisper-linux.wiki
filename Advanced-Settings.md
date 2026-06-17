# Advanced Settings

The Advanced page covers history retention, whether runs are saved, model memory behavior, long-term memory, and spoken feedback.

![The Advanced page: Memory (Enable memory), Recording (Auto-unload model, Spoken feedback + provider + voice), and the start of the Data section](images/advanced-settings.png)

## History retention

You choose how long transcription history is kept:

| Mode | Behavior |
| --- | --- |
| Duration | Keeps history for a set period. Defaults to 90 days. |
| Forever | Keeps history indefinitely. |
| Until app closes | Discards history when the app exits. |

![The Data section: Save transcriptions to history, and History retention set to 90 days](images/advanced-data.png)

### Save to history

Use the **Save to history** toggle to skip storing runs you do not want kept.

See [[History]] for searching and managing stored transcriptions.

## Model auto-unload

TypeWhisper can unload the active model after a configurable idle timeout to free resources. Setting the timeout to `0` disables auto-unload, keeping the model loaded.

_The **Auto-unload model** control is shown in the Recording section of the screenshot at the top of this page._

## Memory

The **Memory enable** toggle turns on optional long-term memory. It is gated: it only becomes available when you have both a memory storage plugin and an available LLM provider.

_The **Enable memory** toggle is shown in the Memory section of the screenshot at the top of this page._

When enabled, eligible transcriptions are sent to the LLM to extract durable facts that future prompt actions can recall as context. See [[Memory]] for details.

## Spoken feedback

You can have TypeWhisper speak feedback aloud.

| Control | What it does |
| --- | --- |
| Spoken feedback toggle | Turns spoken feedback on or off. |
| Provider | Selects the TTS provider. Defaults to the bundled Linux system TTS. |
| Voice | Selects the voice for the chosen provider. |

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
