# Recorder

The Recorder page is for capturing longer sessions to WAV and transcribing them after recording stops. It can write a transcript sidecar text file and pause media playback while you record.

![The Recorder page: the recording session control (Record button, elapsed timer, input-level meter) and the saved-recordings list](images/recorder.png)

## Recording and transcribing

Use the Recorder to save a longer WAV capture. When you stop recording, the capture is transcribed using the same selected transcription model that the rest of the app uses, so a recorded session goes through the same engine as your dictation and [[File transcription|File-Transcription]] workflows.

> 📸 **Screenshot needed:** The Recorder page after a recording has stopped, showing the resulting transcript text.

## Transcript sidecar files

You can optionally have the Recorder write a transcript sidecar text file alongside the captured WAV, so the recording and its text live together.

> 📸 **Screenshot needed:** The Recorder option that enables writing a transcript sidecar text file.

## Media pause during recording

The Recorder can pause currently playing media while you record, using `playerctl`. If `playerctl` is not installed, this control is disabled and the UI explains why. See [[Requirements]] for installing the optional desktop helpers.

## Audio cleanup

Session audio files are cleaned up on startup and shutdown, so history retention preserves the transcribed text without indefinitely keeping the WAV captures around. For where audio and other data live on disk, see [[Data and file paths|Data-and-File-Paths]].

## Related pages

- [[File transcription|File-Transcription]] — import existing audio files instead of recording new ones.
- [[Data and file paths|Data-and-File-Paths]] — locations of audio captures and other app data.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Recorder screenshot. |
