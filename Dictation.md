# Dictation

Dictation is the core TypeWhisper workflow: press your hotkey, talk, and have transcribed text land in whatever application you are using. This page covers the activation modes and the dictation settings exposed in the Linux UI.

![The Engine section of the Dictation page: model selection, engine, model status, and local model acceleration (NVIDIA CUDA)](images/dictation-engine.png)

## Activation modes

You choose how the main global dictation hotkey behaves:

| Mode | Behavior |
| --- | --- |
| Toggle | Press to start recording, press again to stop. |
| Push to talk | Hold the key to record; release to stop. |
| Hybrid | Starts on press. A short tap keeps recording (toggle-style); holding past ~600 ms stops on release (push-to-talk-style). |

> 📸 **Screenshot needed:** The activation-mode selector with Toggle, Push to talk, and Hybrid options visible.

See [[Global hotkeys|Global-Hotkeys]] for assigning and registering the dictation hotkey.

## Cancel in flight

Press `Escape` during recording, transcription, or post-processing to cancel the dictation in flight. This is only active while a dictation is running, so it does not shadow modal dialogs or editors when you are not dictating.

## Auto-paste

Turn on auto-paste to have transcribed text inserted automatically after transcription completes. How that text is delivered depends on your per-app strategy — see [[Text insertion|Text-Insertion]].

## The recording overlay

![The dictation overlay during an active recording: level-bar indicator, "Recording… press the hotkey again to stop" text, and the elapsed timer](images/overlay-recording.png)

While you dictate, TypeWhisper shows a live microphone preview and a recording overlay. When a streaming-capable transcription engine is active, live partial-transcript text appears in the overlay as you speak. LLM responses stream into the overlay and the prompt palette token by token.

> 📸 **Screenshot needed:** The overlay showing live partial-transcript text appearing during streaming transcription.

You can configure which overlay widgets show (Indicator, Waveform, Text) on the [[Appearance]] page. Streaming behavior depends on the engine — see [[Transcription engines|Transcription-Engines]].

## Dictation settings

The Linux UI exposes these dictation settings:

| Setting | What it does |
| --- | --- |
| Whisper mode | Optimizes for quiet/whispered speech. |
| Silence auto-stop | Automatically stops recording after detected silence. |
| Sound feedback | Plays a cue when recording starts/stops. |
| Audio ducking | Lowers other audio while you record. |
| Media pause | Pauses media playback during recording. |
| Aggressive short-clip transcription | Transcribes short, quiet utterances that would otherwise be discarded as silence. |
| Auto-learn approved history corrections | Saves clear phrase-level corrections from your [[History]] edits into the [[Dictionary]]. **Off by default** — turn it on if you want history edits to build dictionary corrections. |

![Dictation settings: auto-paste, per-app insertion strategies, auto-cleanup, Whisper Mode, Sound Feedback, short-clip handling, and silence auto-stop](images/dictation-settings.png)

![Streaming live-preview options and the System audio controls — reduce other audio while recording (ducking) and pause media playback](images/dictation-system-audio.png)

### Short-speech policy

A short-speech policy uses peak-level and duration thresholds so that accidental taps and silent clips are dropped before they reach the transcription engine. The aggressive short-clip transcription option works in the opposite direction, keeping short quiet utterances that would otherwise be discarded.

> 📸 **Screenshot needed:** A dictation setting in its disabled state with the inline explanation of a missing external tool (for example, sound feedback disabled because `canberra-gtk-play` is not installed).

## External-tool dependencies

Several dictation features depend on external desktop tools. When a tool is missing, the Linux UI disables the relevant control and explains why (including session-aware install hints).

| Feature | Tool required |
| --- | --- |
| Sound feedback | `canberra-gtk-play` |
| Audio ducking | `pactl` |
| Media pause | `playerctl` |

Clipboard-backed auto-paste and text delivery rely on additional tools — see [[Text insertion|Text-Insertion]] and [[Wayland notes|Wayland-Notes]].

## Related pages

- [[Global hotkeys|Global-Hotkeys]] — assign and register the dictation hotkey.
- [[Text insertion|Text-Insertion]] — how transcribed text reaches the target app.
- [[Text cleanup|Text-Cleanup]] — post-processing applied to dictation.
- [[Appearance]] — overlay widgets (Indicator, Waveform, Text).
- [[Transcription engines|Transcription-Engines]] — which engines support live streaming.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Engine, settings, and System audio screenshots. |
| 2026-06-17 | Added recording-overlay screenshot. |
| 2026-06-17 | Documented the Auto-learn approved history corrections setting. |
