# Recorder

The Recorder page is for capturing longer sessions to WAV and transcribing them after recording stops. It writes a transcript sidecar text file alongside each recording and keeps a list of your saved recordings.

![The Recorder page: the recording session control (Record button, elapsed timer, input-level meter) and the saved-recordings list](images/recorder.png)

## Recording and transcribing

Use the Recorder to save a longer WAV capture. While recording, the page shows a live elapsed timer and an input-level meter so you can confirm audio is coming through. When you stop recording, the capture is transcribed using the same selected transcription model that the rest of the app uses, so a recorded session goes through the same engine as your dictation and [[File transcription|File-Transcription]] workflows.

If no microphone is available when you press Record, the page reports "No microphone available" and nothing is captured.

## Transcript sidecar files

Whenever transcription returns text, the Recorder writes a transcript sidecar `.txt` file alongside the captured WAV, so the recording and its text live together. If no model is loaded the recording is still saved and the status reads "Saved (no model loaded)" — only the WAV is kept in that case. Since v0.13.1 the other two outcomes are distinguished as well: "Saved, but no transcript was produced." when the engine returned nothing, and "Saved, but transcription failed: …" with the reason when it errored.

Captures are written to collision-safe paths in an owner-only directory and committed atomically, so two recordings finishing close together can't overwrite each other and no other account on the machine can read them. If a save does fail, the status says so — "Could not save recording", or "Saved, but transcript could not be written" when only the sidecar failed — instead of reporting success.

## Saved recordings

The Recorder keeps a list of your saved recordings, reloaded each time the app launches. Each entry shows the file name, a preview of its transcript, and a timestamp, with **Copy** (enabled when a transcript exists) and **Delete** actions. Deleting a recording removes both its WAV and its `.txt` sidecar.

Unlike dictation captures (`dictation-*.wav`), which are deleted automatically on startup and shutdown, recordings (`recording-*.wav`) persist on disk until you delete them. For where audio and other data live on disk, see [[Data and file paths|Data-and-File-Paths]].

## Pause, resume and playback (v0.16.0)

A recording can be **paused** and **resumed**. Pause stops the microphone stream but keeps what was captured; paused time does not count toward the timer or the 60-minute active-audio limit, and dictation cannot open the microphone while the recorder is paused. Stop joins the segments into one WAV as before.

Saved recordings can be **played back inside the app** from the saved-recordings list. Playback stops when a new capture starts, before a recording is deleted, and on shutdown.

Recordings can also be started and stopped from the [[HTTP API|HTTP-API#recorder-v0160]]; sessions started that way are saved without automatic transcription.

## Media pause during recording

> Pausing media playback while you record is a **dictation** setting, not a Recorder control — see [[Dictation]].

## Status while saving (v0.19.3)

When a session stops (including at the one-hour cap) or pauses, the Recorder now reports `saving` (or `paused`) as soon as the stop is accepted, with the duration frozen, instead of `recording` for the 10–45 seconds it takes to write an hour of audio. The real length replaces the frozen value once the WAV is ready, and the Record button switches back at the same moment. A pause that fails to finalize now ends the session as failed and releases the microphone ("Could not save recording."), instead of later saving a "completed" recording with that segment missing.

## Related pages

- [[File transcription|File-Transcription]] — import existing audio files instead of recording new ones.
- [[Data and file paths|Data-and-File-Paths]] — locations of audio captures and other app data.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Recorder screenshot. |
| 2026-06-17 | Removed unused screenshot placeholders. |
| 2026-06-17 | Corrected sidecar (always written) and audio-cleanup (recordings persist) claims; moved media-pause note to Dictation; documented saved-recordings list, timer/level meter, and no-mic / no-model behaviors. |
| 2026-07-27 | v0.13.0: noted collision-safe atomic capture writes and the new save-failure statuses. |
| 2026-09-07 | v0.13.1: separated the "no transcript" and "transcription failed" statuses and noted the owner-only recordings directory. |
| 2026-10-04 | v0.16.0: documented pause/resume (paused time excluded from the timer and the 60-minute limit), in-app playback, and the recorder API routes. |
| 2026-11-17 | v0.19.3: saving and paused states reported as soon as a stop or pause is accepted; failed pauses end the session. |
