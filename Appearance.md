# Appearance & Overlay

The Appearance page controls how TypeWhisper looks and how the dictation overlay is laid out while you record.

![The Appearance page: overlay layout controls (Position, Left content, Right content, Auto-hide delay, Window position) and a live Preview of the recording overlay bubble](images/appearance.png)

## Theme and appearance

_The current Linux build's Appearance page centers on the dictation-overlay layout shown above (Position and the Left/Right content widget selectors), plus the live Preview._

Choose the theme and appearance options for the TypeWhisper UI here.

## Dictation overlay

The dictation overlay is configurable. You select which widgets appear while you dictate:

| Widget | What it shows |
| --- | --- |
| Indicator | A recording indicator while dictation is active. |
| Waveform | A live audio-level waveform visualization driven by your microphone input. |
| Text | Transcribed text, including live partial-transcript text when a streaming-capable engine is active. |

![The dictation overlay during an active recording, showing the indicator level bars, status text, and timer](images/overlay-recording.png)

The live audio-level waveform reacts to your speech as you record, so you can confirm the microphone is picking you up.

For how these widgets behave during a recording — including live partial transcripts and token-by-token LLM streaming — see [[Dictation]].

## Related pages

- [[Dictation]] — activation modes, the recording overlay, and dictation settings.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Appearance / overlay screenshot. |
| 2026-06-17 | Added recording-overlay screenshot. |
