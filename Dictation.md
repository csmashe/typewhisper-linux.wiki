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

See [[Global hotkeys|Global-Hotkeys]] for assigning and registering the dictation hotkey.

## Cancel in flight

Press `Escape` during recording, transcription, or post-processing to cancel the dictation in flight. This is only active while a dictation is running, so it does not shadow modal dialogs or editors when you are not dictating.

## Auto-paste

Turn on auto-paste to have transcribed text inserted automatically after transcription completes. How that text is delivered depends on your per-app strategy — see [[Text insertion|Text-Insertion]].

## The recording overlay

![The dictation overlay during an active recording: level-bar indicator, "Recording… press the hotkey again to stop" text, and the elapsed timer](images/overlay-recording.png)

While you dictate, TypeWhisper shows a live microphone preview and a recording overlay. When a streaming-capable transcription engine is active, live partial-transcript text appears in the overlay as you speak. LLM responses stream into the overlay and the prompt palette token by token.

You can configure which overlay widgets show (Indicator, Waveform, Text) on the [[Appearance]] page. Streaming behavior depends on the engine — see [[Transcription engines|Transcription-Engines]].

## Dictation settings

The Linux UI exposes these dictation settings:

| Setting | What it does |
| --- | --- |
| Whisper mode | Optimizes for quiet/whispered speech. |
| Silence auto-stop | Automatically stops recording after detected silence. |
| Sound feedback | Plays a cue when recording starts/stops. |
| Audio ducking | Lowers other audio while you record. |
| Media pause | Pauses media playback during recording. Since v0.19.1 each player instance is paused and resumed separately, so a player that was already paused stays paused. |
| Aggressive short-clip transcription | Transcribes short, quiet utterances that would otherwise be discarded as silence. |
| Normalize spoken numbers to digits | Converts spoken numbers into digits before insertion and export — "twenty three" → `23`, "dreiundzwanzig" → `23`, "veintitrés" → `23`. **On by default**; English, German, and Spanish only, with English assumed when the engine reports no language (v0.13.2). See [[Text cleanup|Text-Cleanup]]. |
| Auto-learn approved history corrections | Saves clear phrase-level corrections from your [[History]] edits into the [[Dictionary]]. **Off by default** — turn it on if you want history edits to build dictionary corrections. |
| Learn corrections from other apps | Silently learns a correction when you type over a dictated word in the app you dictated into. **Off by default** — see [Learning corrections from other apps](#learning-corrections-from-other-apps) below. |

### Input device

The **Input device** picker selects the microphone used for dictation. Alongside your specific devices it offers **Automatic (follow system default)**, which uses whatever your desktop's current default input device is and **migrates live** when that default changes — plugging in a headset or switching devices in your sound settings moves dictation over without restarting TypeWhisper.

The migration is in-flight-safe: it never tears down an active capture stream, so a switch that happens mid-recording is deferred until the current recording finishes. Default-device changes are detected through a debounced `pactl subscribe` watcher; without `pactl` installed, Automatic still resolves the default at the start of each recording, it just can't migrate a stream already in flight.

![Dictation settings: auto-paste, per-app insertion strategies, auto-cleanup, Whisper Mode, Sound Feedback, short-clip handling, and silence auto-stop](images/dictation-settings.png)

![Streaming live-preview options and the System audio controls — reduce other audio while recording (ducking) and pause media playback](images/dictation-system-audio.png)

### Short-speech policy

A short-speech policy uses peak-level and duration thresholds so that accidental taps and silent clips are dropped before they reach the transcription engine. The aggressive short-clip transcription option works in the opposite direction, keeping short quiet utterances that would otherwise be discarded.

## Learning corrections from other apps

Turn on **Learn corrections from other apps** and TypeWhisper watches for the edits you make to fix a dictation. Dictate a word, then type over it in the target app to correct it, and the correction is learned silently and applied to every dictation that follows — no dialog, no approval step.

**This is off by default**, because it reads the text of the focused field in other applications. Turn it on only if you want that.

### How it works

After a dictation is inserted, TypeWhisper anchors a baseline read of the focused text field and opens a bounded tracking window. When the edit commits — you move focus out of the app, or stop typing for a moment — it compares the baseline against the final text and saves high-confidence recognition fixes to the [[Dictionary]].

The observation is event-driven over AT-SPI: TypeWhisper subscribes to focus and text-changed signals on one persistent connection. There is no polling, no keyboard hook, and no keylogging — it only ever reads the field it just dictated into, during a short window after that dictation.

### What it will and won't learn

| Guard | Behavior |
| --- | --- |
| Password fields | Excluded, and **fails closed** — if the field's AT-SPI role is `PASSWORD_TEXT` **or can't be determined**, nothing is learned. |
| Similarity gate | Rejects change-of-intent rewrites ("call mom" → "email dad") while keeping single-word spelling fixes. |
| Widening guard | Stops an idle commit from growing a learned replacement as you keep typing past the correction. |
| Line breaks | An edit that would introduce a newline is rejected outright. |

Learning logs are redacted, so your dictated and corrected text never reaches the trace log.

### Reviewing what was learned

Each time something is learned you get a brief toast — `Learned "teh" → "the"`, or `Learned 3 corrections` for a batch — with an **Undo** action that removes that whole batch from the dictionary again. On tiling window managers, where a positioned toast doesn't fit the session, it falls back to a desktop notification. If the undo itself cannot be saved, the toast now says so ("Couldn't undo — try again.") instead of appearing to have worked. Since v0.19.2 the toast never takes keyboard focus, so typing keeps going to your app after you click **Undo** (on KDE it used to go nowhere). On GNOME Wayland with the Window Calls extension, the toast appears under the window you corrected in, on that window's monitor, including scaled monitors; without it, it uses the bottom-center position on the primary monitor.

Learned entries land in the [[Dictionary]] as ordinary corrections, so you can review, disable, or delete them there at any time.

### The accessibility bridge

GTK apps expose their text regardless, but **Chromium/Electron apps (VS Code, browsers) and Qt apps only build an accessibility tree when the session flag `org.a11y.Status.IsEnabled` is on** — and most desktops, GNOME included, leave it off by default. Without it, correction learning silently reads nothing from those apps.

When correction learning is on and that flag reads as off, the Dictation page shows an **Enable accessibility bridge** button. After enabling:

- **Restart any Chromium/Electron app** you want to learn from — they only pick the flag up at launch. Qt apps apply it immediately.
- A **Remove accessibility bridge** button appears so you can turn it back off if you stop using correction learning. Enabling the bridge activates accessibility for all apps in the session, which carries a small overhead.

Removal is only ever offered for a flag TypeWhisper itself set, and is refused while a screen reader appears to be active.

### Apps it can't learn from

Terminals, TUIs, and anything else that doesn't implement the AT-SPI text interface are skipped silently. Dictation into them works normally — there is simply nothing to observe. These skips are expected and are **not** recorded in the Error Log.

## External-tool dependencies

Several dictation features depend on external desktop tools. When a tool is missing, the Linux UI disables the relevant control and explains why (including session-aware install hints).

| Feature | Tool required |
| --- | --- |
| Sound feedback | `canberra-gtk-play` |
| Audio ducking | `pactl` |
| Media pause | `playerctl` |

Clipboard-backed auto-paste and text delivery rely on additional tools — see [[Text insertion|Text-Insertion]] and [[Wayland notes|Wayland-Notes]].

## Additional languages and formatting (v0.14.1)

The **Additional languages** list supplies ordered hints after the main spoken language. Engines with native multi-language support receive the full list; other engines use the primary language, with extra prompt hints where supported. Existing single-language selections migrate automatically. [[Profiles]] can override the ordered list.

**Spoken formatting** offers Automatic, Native only, and Fallback only for microphone dictation. Automatic is the default. The verification panel lets you test punctuation and layout commands and save a choice for the current engine, model, and language. Local rules cover English, German, Spanish, and Russian; see [[Text cleanup|Text-Cleanup]].

You can also choose US/UK English or Swiss German spelling and turn off **Keep punctuation in short utterances** to remove model-added greeting commas and final punctuation from one- or two-word utterances. Defaults preserve the transcribed spelling and keep punctuation.

**Lock paste to the initial text field** is off by default. It restores the field focused when dictation began before pasting; if restoration fails, the text remains on the clipboard. It needs the running accessibility listener provided by **Learn corrections from other apps**. Turning on that prerequisite also enables correction learning. Since v0.20.0 an app that exposes no text field is locked to the window dictation started in instead. See [[Text insertion|Text-Insertion#clipboard-cursor-context-and-paste-lock-v0200]].

## Auto-detect-only models and a saved language (v0.16.0)

Parakeet TDT and Cloudflare ASR detect the language themselves and cannot be told one. Before 0.16.0, switching to such a model with a language still saved from another engine failed every dictation, file transcription and API call with "does not support explicit language selection" until you picked **Auto**. The saved language now simply degrades to automatic detection on those models (and is kept out of the language hints that translation and number formatting use); the Dictation page shows a note saying the saved language is not used. Models with no language detection at all still report the error. Since v0.20.0 such models offer every language as the spoken language; see below.

## Recovery recordings (v0.15.1)

Under **Recovery → Keep dictation recordings for recovery (days)**, choose how long TypeWhisper retains the captured WAV files: **30 days by default**, configurable from 1 to 365 days. Set `-1` to delete captures when the app closes. Expired recordings and recordings without a history entry are cleaned up at startup and shutdown.

With history saving enabled, a failed transcription or processing run can be retried from [[History]] while the recording remains available. Recovery copies its result to the clipboard and cannot run alongside live dictation. History text retention is configured separately under [[Advanced Settings|Advanced-Settings]].

Recordings stay in the local `Audio/` directory. Choosing a cloud transcription engine sends audio to that provider; optional Sentry diagnostics never include the recording.

## Microphone test (v0.18.0)

**Dictation → Microphone → Microphone test** checks the selected microphone without recording anything. Press **Test microphone**, speak normally, and read the result:

| Result | Meaning |
| --- | --- |
| Waiting for microphone input… | The test has started. |
| No audio received | No audio arrived for a second. Check that the microphone is connected. |
| The microphone sends only silence | Audio arrives but every sample is zero, which usually means it is muted. Check the mute switch and the input volume. |
| Only background noise so far | The microphone works, but nothing as loud as speech has arrived. Speak normally, or raise the input volume. |
| Audio signal received | Speech-level sound is reaching TypeWhisper. |

The test names the device it is testing (the Automatic entry when you follow the system default). It stops after 15 seconds, or when you press **Stop test**, leave the page, change the input device, the system default device switches, or a dictation starts. You cannot start it while dictating. Each test reopens the microphone, so one that was unplugged and plugged back in is found again. It reads level frames only: no audio is saved, and nothing is sent to a provider.

Choosing another microphone now also moves the level meter to it right away. Before, the meter kept showing the old device until you reopened the page.

## A recording that cannot be saved (v0.18.0)

If the recovery WAV for a dictation cannot be written (a full disk, for example), the dictation is now transcribed from memory and inserted anyway. Its [[History]] entry has no audio, so it cannot be retried.

## Local models (v0.19.0)

**Local models** lists a card for each whisper.cpp and Sherpa-ONNX model with its size, engine and a status badge: **Active**, **Downloaded**, **Recommended**, **Not downloaded**, **Downloading**, **Loading** or **Failed**. From a card you can **Download** a model without switching to it (dictation keeps working), **Cancel** a download, **Use model** (or **Try again** after a failure) and **Remove** it. Download progress survives leaving the page. Downloaded, selected, busy and recommended models are listed; **Show all N models** lists the rest. **Model storage → Change…** is disabled while any model downloads or loads.

## Every language the engine supports (v0.19.0)

**Spoken language** and **Additional languages** list every language the active engine declares, by native name (for example *Українська* or *English (United States)*), sorted, with **Auto detect** first when the engine supports it. whisper.cpp offers Whisper's 99 languages (Large V3 and Large V3 Turbo also Cantonese); its English-only `.en` models keep accepting any saved choice. Engines that declare no list, and the page before a model is active, offer 18 common languages, and the saved language always stays selectable. See [[Transcription Engines|Transcription-Engines]].

## Live cleanup while you speak (v0.19.0)

**Auto cleanup → Clean drafts while recording** (off by default) sends revisable drafts to your AI provider during pauses in speech and reuses a matching result when you stop, so Medium and High cleanup finish sooner. It needs **Live transcription preview** and **Medium** or **High** cleanup. Cloud providers can charge per draft. Translated dictation and profile prompt actions use final processing, and text is inserted once, after you stop. It is unavailable while a text processor that runs before cleanup is enabled (for example **Filler Words**); the page names it, and your preference is kept.

## Overlay position, microphones and failed stops (v0.19.2)

- **Dragging the overlay on KDE.** The overlay moved while you held the mouse but snapped back afterwards, because the window manager took over the drag before TypeWhisper saw any movement. The drop position is now saved once the overlay settles, a pause mid-drag no longer ends the drag, and the overlay reopens where you left it after a restart.
- **A new default microphone.** With the microphone following the system default, a new default input is picked up while the level-meter preview or a microphone test runs; before, recording stayed on the old input until the preview restarted. A change during a recording applies to the next one, a running microphone test ends with "device changed", and picking a microphone from the list stays correct after the device list is renumbered.
- **Audio ducking.** A ducked stream that ends during dictation no longer logs three restore errors with pactl 16 on PipeWire.
- **A failed capture stop.** If stopping the microphone capture failed, the session never finished, the [[HTTP API|HTTP-API]] reported `in_progress` forever and History recovery stayed blocked. The dictation now ends as failed with the usual failure feedback, and the next one works.

## Microphone and audio fixes (v0.19.3)

- **Microphone removed mid-recording.** Unplugging a USB mic, a Bluetooth headset dropping, or a setup with `node.dont-fallback` left TypeWhisper stuck in Recording with the window and CLI unresponsive. The capture stream is now aborted instead of stopped, which returns immediately and keeps the partial recording.
- **Automatic microphone preview.** With **Automatic (follow system default)**, the live preview kept closing and reopening its own stream several times a second, because its own stream changes triggered the default-device watcher. Only default-source changes and devices being added or removed reopen it now.
- **Reduce other audio while recording.** After a PulseAudio or PipeWire restart during dictation, a new stream from another app could get a ducked stream's id and receive its old volume. Ducking now records the audio server's cookie and drops saved volumes that belong to an earlier server.
- **Transform Selection with no speech.** whisper.cpp could hear quiet or very short command audio as `[BLANK_AUDIO]` or `[Music]`, and that marker was sent to the LLM as the command. A command made only of bracketed non-speech markers is now treated as empty: you get "The transform command returned no text." and the selection is unchanged.

## Audio restored after SIGTERM (v0.19.4)

If TypeWhisper got SIGTERM (logout, `kill`) while you were dictating, the media it had paused stayed paused and the apps it had turned down stayed quiet. The first SIGTERM now quits the app the same way tray Exit does, which resumes the players it paused and puts the ducked volumes back. A duck or pause command that is still running when the quit starts is waited for (up to 2.5 s), so the restore always comes after the last change. See [[Desktop Integration|Desktop-Integration]] for the exit codes.

## Languages, searchable lists and ducking (v0.20.0)

- **Spoken language for models that detect it themselves.** Parakeet and Cloudflare ASR's base Whisper model detect the language and list none, so **Spoken language** offered only Auto and a saved language was dropped before post-processing; localized spoken commands and number words never ran. Such a model now offers every language, with the note "Used for spoken commands and formatting; the model still detects the language itself." The engine still never receives the choice. A model that lists languages but can't take one keeps the old behaviour.
- **Searchable drop-downs.** A drop-down with ten or more choices, such as **Spoken language**, opens with a search field. Matching ignores case and accents, and language lists also match the language code and its English or interface-language name, so "ger" finds Deutsch. Enter takes the best match, the arrow keys move between the field and the list, and typing on a list row continues the search. Shorter lists keep type-ahead.
- **Reduce other audio while recording** is more reliable. Every lowered volume is first written to `Data/audio-ducking.json` (nothing is lowered if that write fails). If a ducked app's stream ended during the recording, or TypeWhisper crashed, the app's next stream at the ducked level gets its original volume back, at the next start or as soon as the stream appears; before, PipeWire and PulseAudio remembered the ducked level for good. Apps that start playing during a recording are lowered too (TypeWhisper's own sounds are left alone), a volume you change while ducked is kept at restore, and a restore that fails is retried a few seconds later.
- **Microphone start-up timing.** Each recording writes one log line with the time from the start request until the input stream was ready and until the first audio arrived, and how much silent (all-zero) audio led the recording. A Bluetooth headset that clips your first word can be diagnosed from these numbers.
- **Clipboard and cursor-context settings.** **Preserve clipboard content**, **Fit dictation to the text around the cursor** and **Strip final period from standalone values** are new under **Settings**; see [[Text insertion|Text-Insertion#clipboard-cursor-context-and-paste-lock-v0200]].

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
| 2026-06-17 | Removed unused screenshot placeholders. |
| 2026-07-27 | v0.12.1: documented the **Automatic (follow system default)** input device and the **Normalize spoken numbers to digits** setting. |
| 2026-07-27 | v0.13.0: documented **Learn corrections from other apps** — how it observes edits, its password/similarity/widening guards, the learned-correction toast with Undo, and the accessibility-bridge setup. |
| 2026-09-07 | v0.13.1: a learned-correction **Undo** that fails to persist now reports the failure instead of silently doing nothing. |
| 2026-09-08 | v0.13.2: number normalization assumes English when no language is reported; the aggressive short-clip option also bypasses the new trailing-hallucination trim (see [[Transcription engines|Transcription-Engines]]). |
| 2026-09-11 | v0.14.1: documented ordered language hints, spoken formatting, output variants, and optional focused-field paste. |
| 2026-09-13 | v0.15.1: documented recovery recording retention and History retry. |
| 2026-10-04 | v0.16.0: documented the automatic-detection fallback for auto-detect-only models with a saved language. |
| 2026-10-19 | v0.18.0: the microphone test, the level meter following a newly chosen microphone, and dictation surviving a recording that cannot be saved. |
| 2026-10-25 | v0.19.0: added local model cards, the full per-engine language list, and live cleanup while recording. |
| 2026-10-30 | v0.19.1: media pause works per player instance. |
| 2026-11-07 | v0.19.2: the KDE overlay drag is saved, the learned-correction toast keeps focus away and follows your monitor on GNOME, a new default microphone is picked up during the preview, ducking restore errors, and a failed capture stop ends the session. |
| 2026-11-17 | v0.19.3: microphone removal no longer freezes the recorder, the Automatic preview stops reopening, ducking ignores streams from a restarted audio server, and Transform Selection ignores [BLANK_AUDIO]. |
| 2026-11-24 | v0.19.4: paused media and ducked volumes are restored when SIGTERM ends a dictation. |
| 2026-12-09 | v0.20.0: every spoken language for auto-detect-only models, searchable drop-downs, the ducking journal and crash recovery, microphone start-up timing, and pointers to the new clipboard and cursor-context settings. |
