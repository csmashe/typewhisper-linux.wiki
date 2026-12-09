# File Transcription

The File transcription page lets you import audio files, run them through the active transcription engine, queue many files at once, and have folders transcribed automatically. It can also export subtitles when the engine returns segment timing.

![The File transcription page: the import drop zone with supported formats, and the batch transcription queue](images/file-transcription.png)

## Importing and transcribing files

Bring an audio file into TypeWhisper by dragging and dropping it onto the File transcription page (from a file manager or another app; on X11 this needs v0.19.1 or later), then transcribe it with the active engine. By default the same transcription model selected on the [[Dictation]] page is used, but you can pick a different engine and model just for file transcription with the per-file engine/model overrides.

Every file is converted to mono 16 kHz WAV via `ffmpeg` before transcription (video files have their audio extracted), so `ffmpeg` is **required for all imports** — if it is not installed, importing is disabled entirely and the page reports `Unavailable: ffmpeg is not installed on this system.` Install `ffmpeg` through your distribution to enable file transcription.

Supported input formats: `wav`, `mp3`, `m4a`, `aac`, `ogg`, `flac`, `mp4`, `mkv`, `avi`, `mov`, and `webm`. Video files (`mp4`, `mkv`, `avi`, `mov`, `webm`) have their audio track extracted.

## Batch file transcription queue

You can queue multiple files for transcription at once. The batch queue tracks per-file status so you can see which files are pending, in progress, completed, or errored as the queue works through them. The engine/model override set for file transcription applies to every file in the queue, so you can run the queue on a different engine than your dictation model.

## Watch folders

Watch folders transcribe new audio automatically as files arrive. Each watch folder supports the following options.

| Option | Description |
| --- | --- |
| Export format | Output format for the transcription: `md`, `txt`, `srt`, or `vtt`. |
| Output folder | Optional separate folder for the exported transcripts. Defaults to "Same as watch folder". |
| Engine / model override | Optionally transcribe this folder with a different engine and model than dictation. |
| Language override | Optionally force a language for files in this folder instead of auto-detection. |
| Auto-start on launch | Begin watching this folder automatically when the app starts. Starting is deferred and guarded, so a stale or unreachable watch path can't hold up app startup; if it can't start, the page reports why. |
| Delete source after export | Optionally remove the original audio file once its transcription has been exported. The source is deleted only **after** the export has committed, so a failed write can't lose the original. |

Exported transcripts are written to collision-safe paths and committed atomically, so re-processing a file or two files completing at once can't clobber an existing transcript.

![A watch folder with its export format, optional output folder, language override, and the auto-start and delete-source-after-export toggles](images/file-transcription-watch.png)

### Processing history

Each watch folder keeps a processing history of roughly the last 100 entries, recording per-file success or error (with the error message on failure). Use **Clear** to empty the history.

## Subtitle export (SRT and WebVTT)

When the active engine returns segment timing, you can export subtitles to SRT and WebVTT directly from the File transcription page. If the engine does not provide segment timing, subtitle export is not available for that transcription. See [[Transcription engines|Transcription-Engines]] for which engines provide timing.

## Sherpa engine and acoustic boosting (v0.16.0)

File transcription with the Sherpa engine (Parakeet, Canary) failed for every file since v0.10.0 — the transcoded audio carried a streaming WAV header the Sherpa decoder rejected — and is fixed. With Parakeet TDT and the Parakeet CTC Vocabulary plugin enabled, file transcriptions also get [[acoustic dictionary boosting|Dictionary#acoustic-dictionary-boosting-v0160]].

## Translation on Whisper models (v0.16.1)

A file transcription with the translate task on a whisper.cpp model that cannot translate (the `*.en` models and Large V3 Turbo) is refused before the audio is decoded. See [[Transcription Engines|Transcription-Engines#whispercpp-translation-support-v0161]].

## Fixes (v0.19.2)

Picking `Case.wav` and `case.wav` together queues both files. SRT and VTT exports list cues in start-time order even when a provider returns segments out of order. Cohere, Gemini and Cloudflare's base Whisper model report the real audio length instead of 0.0 s, Google Cloud STT the measured length instead of billed whole seconds, and local whisper.cpp the file's length instead of where the last speech ended. Clearing **Folder to watch** while the watch folder runs now stops it; before, it kept transcribing new files in the old folder.

## Subtitles, dictionary terms and retries (v0.20.0)

- **ElevenLabs** files come back in sentence-sized segments instead of one segment per word, so SRT and VTT exports get readable cues of at most 30 seconds. **Reson8** recordings now return word timings as sentence segments, so they can be exported as subtitles too.
- Local **whisper.cpp** uses your [[Dictionary]] terms on files, and a file with only silence or noise comes back empty instead of `[BLANK_AUDIO]`.
- **AssemblyAI** files with Universal-3.5 Pro try its Sync API first, which usually answers in about a second. **Soniox** files report the spoken language.
- Cloud transcriptions are retried after a brief provider outage, and a file a provider rejects as too large is split and joined. See [[Transcription Engines|Transcription-Engines#cloud-retries-and-oversized-uploads-v0200]].

## Related pages

- [[Recorder]] — record longer WAV sessions and transcribe them after recording stops.
- [[Transcription engines|Transcription-Engines]] — the engines that power file transcription.
- [[HTTP API|HTTP-API]] — transcribe files programmatically, using the same `ffmpeg`-based importer.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added import and watch-folder screenshots. |
| 2026-06-17 | Removed unused screenshot placeholders. |
| 2026-06-17 | Corrected the ffmpeg requirement (required for all imports); added supported formats, per-file/per-watch engine-model overrides, watch-folder output folder, and processing history. |
| 2026-07-27 | v0.13.0: noted deferred/guarded watch-folder auto-start, atomic collision-safe transcript export, and delete-after-commit ordering for source files. |
| 2026-10-04 | v0.16.0: noted the Sherpa file-transcription fix and acoustic dictionary boosting. |
| 2026-10-07 | v0.16.1: noted the translation refusal for Whisper models that cannot translate. |
| 2026-10-30 | v0.19.1: drops from other apps work on X11; subtitle cues never start below zero or end before they start. |
| 2026-11-07 | v0.19.2: case-distinct files, subtitle cue order, real durations, watch folder stops when its path is cleared. |
| 2026-12-09 | v0.20.0: sentence segments for ElevenLabs and Reson8, whisper.cpp dictionary terms and empty silence, AssemblyAI Sync, Soniox language, cloud retries and splitting. |
