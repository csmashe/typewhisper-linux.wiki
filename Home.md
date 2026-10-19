# TypeWhisper for Linux

Speech-to-text and AI text processing for the Linux desktop. Press a key, talk, and have clean, punctuated text land in whatever app you're in.

![The TypeWhisper Dashboard, showing usage tiles, insights, and top apps](images/dashboard.png)

TypeWhisper for Linux is a Linux desktop port forked from the [TypeWhisper](https://github.com/TypeWhisper) project (which ships macOS and Windows builds). It lets you dictate into other applications, transcribe audio files, record longer WAV sessions, apply dictionary and snippet post-processing, and run prompt-based AI text actions through plugins — tuned to feel as close to [Wispr Flow](https://wisprflow.ai/) as possible on Linux.

## New in 0.18.0

See [[Release 0.18.0|Release-0.18.0]]. The main window now **opens in under a second** (it took over 4 seconds). **whisper.cpp and Sherpa-ONNX now run in a recoverable worker process**, so a native crash or GPU driver abort is retried instead of closing the app ([[Transcription Engines|Transcription-Engines#local-engines-run-in-a-worker-process-v0180]]). **Dictionary terms reach more cloud engines whole**: OpenAI, Gemini, Gladia, Speechmatics and Cloudflare Turbo, and opt-in for ElevenLabs and AssemblyAI ([[Dictionary|Dictionary#whole-terms-for-more-cloud-engines-v0180]]). Live dictation with Gemini, Gladia, Soniox, Meta and xAI finishes only when the provider confirms the whole transcript. New in the app: a **microphone test** ([[Dictation|Dictation#microphone-test-v0180]]), a **Paste last transcription** shortcut and tray item ([[Global Hotkeys|Global-Hotkeys]]), **per-profile memory recall** and a File Memory editor ([[Memory]]), an opt-in **local diagnostic log** ([[Advanced Settings|Advanced-Settings#local-diagnostic-log-v0180]]), a content-free **support report** ([[About|About#support-report-v0180]]) and **Export All Data** ([[Backup & Restore|Backup-and-Restore#export-all-data-v0180]]). Providers: AssemblyAI Universal-3.5 Pro and speaker labels, Speechmatics Standard, regions and automatic language, Cloudflare Whisper Turbo, Cerebras and Fireworks account models, and CLI profiles for the Authenticated CLIs ([[LLM Providers|LLM-Providers]]). **Linear** and **Fireworks** work for the first time ([[Other Plugins|Other-Plugins#linear-v0180]]). Upgrade notes: AssemblyAI `universal-3-pro` selections move to Universal-3.5 Pro, and Linear users should press **Validate** once.

The previous release, [[Release 0.17.0|Release-0.17.0]], added Parakeet Ultra 0.6B, fixed Supertonic speech and the Gemma 4 (Local) prompt format, and made local model downloads check free space, resume and verify every file.


## New here? Start with these

- **[[Installation]]** — AppImage, `.deb`, `.rpm`, tarball, or build from source.
- **[[Quick Start|Quick-Start]]** — your first dictation in a few minutes.
- **[[Setup Wizard|Setup-Wizard]]** — the guided first-run setup; reopenable anytime.
- **[[Requirements]]** — system requirements and optional desktop helpers.
- **On Wayland?** Read **[[Wayland Notes|Wayland-Notes]]** — hotkeys, typing backends, window/URL detection.

## What it does

- **Global dictation** with Toggle, Push-to-talk, and Hybrid activation modes — see [[Dictation]] and [[Global Hotkeys|Global-Hotkeys]].
- **Local transcription** on CPU or optional NVIDIA GPU — CUDA acceleration (for the bundled whisper.cpp and sherpa-onnx engines) downloads its runtime on demand rather than bundling it. See [[Transcription Engines|Transcription-Engines]] and [[GPU & CUDA|GPU-and-CUDA]].
- **Per-app text insertion** with smart Auto, clipboard paste, and direct typing — see [[Text Insertion|Text-Insertion]].
- **AI text cleanup & formatting** in the Wispr-Flow style, driven by your own LLM — see [[Text Cleanup & Formatting|Text-Cleanup]] and [[Prompts & AI Actions|Prompts]].
- **Voice-native editing** — start a dictation with a keyphrase and the rest becomes a command that edits your highlighted text or writes new text at the cursor. Ships disabled; see [[Prompts & AI Actions|Prompts]].
- **File transcription** and a **recorder**, with batch queues, watch folders, and subtitle export — see [[File Transcription|File-Transcription]] and [[Recorder]].
- **Personalization** via [[History]], [[Dictionary]], [[Snippets]], and [[Profiles]].
- **Learns from your corrections** — type over a dictated word in the target app to fix it and TypeWhisper silently learns the correction, then applies it to future dictations. Off by default; see [[Dictation]].
- **Plugins** for transcription engines, LLM providers, actions, post-processing, memory, and notifications — see [[Plugins]].
- **Automation** through a local, authenticated [[HTTP API|HTTP-API]] and the [[CLI]] — `typewhisper-cli` ships in every package.
- **A localized interface** — English, German, Spanish, or Russian, switched live from [[General Settings|General-Settings]] (or Auto, to follow your system locale).

## Map of the wiki

| Section | Pages |
| --- | --- |
| Getting Started | [[Installation]] · [[Quick Start\|Quick-Start]] · [[Setup Wizard\|Setup-Wizard]] · [[Requirements]] |
| Using TypeWhisper | [[Dashboard]] · [[Dictation]] · [[Global Hotkeys\|Global-Hotkeys]] · [[Text Insertion\|Text-Insertion]] · [[File Transcription\|File-Transcription]] · [[Recorder]] · [[History]] · [[Dictionary]] · [[Snippets]] · [[Profiles]] · [[Prompts\|Prompts]] · [[Text Cleanup\|Text-Cleanup]] · [[Memory]] |
| Settings | [[General Settings\|General-Settings]] · [[Appearance]] · [[Advanced Settings\|Advanced-Settings]] · [[About]] · [[Backup & Restore\|Backup-and-Restore]] |
| Plugins | [[Plugins]] · [[Transcription Engines\|Transcription-Engines]] · [[LLM Providers\|LLM-Providers]] · [[Other Plugins\|Other-Plugins]] · [[Plugin SDK\|Plugin-SDK]] |
| Automation | [[HTTP API\|HTTP-API]] · [[CLI]] |
| Platform & Troubleshooting | [[Wayland Notes\|Wayland-Notes]] · [[GPU & CUDA\|GPU-and-CUDA]] · [[Desktop Integration\|Desktop-Integration]] · [[Tested Configurations\|Tested-Configurations]] · [[Troubleshooting]] |
| Project | [[Data & File Paths\|Data-and-File-Paths]] · [[Roadmap]] · [[Contributing]] · [[License]] |

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Dashboard hero screenshot. |
| 2026-06-17 | Linked the Setup Wizard page. |
| 2026-06-19 | Added the localized-interface highlight (v0.9.0). |
| 2026-06-23 | Added the local GPU-acceleration highlight (v0.10.0: on-demand CUDA for whisper.cpp and sherpa-onnx). |
| 2026-06-24 | v0.11.0: hardened the on-demand GPU runtime — corrupt-cache recovery (Clear GPU runtime), resumable downloads, and smarter CPU/GPU restart prompts. |
| 2026-07-08 | v0.12.0: added spoken command mode (voice-native editing via a keyphrase) and the History Inspect panel (opt-in LLM prompt/response transparency). |
| 2026-07-27 | v0.12.1: documented spoken-number normalization, the **Automatic (follow system default)** microphone, and data-preserving uninstall (`--purge` to opt out). |
| 2026-07-27 | v0.13.0: added the correction-learning highlight, plus session-lock, paste-ordering, restore-validation, and atomic-write behavior across the platform pages. |
| 2026-09-07 | v0.13.1: a hardening release — `typewhisper-cli` now ships in every package and the local API authenticates over an owner-only socket, secrets moved to a random per-user key, keyboard access became revocable, and Gladia/Voxtral/long Google Cloud STT recordings now work. Updated across the CLI, API, hotkey, Wayland, plugin, backup, and packaging pages. |
| 2026-09-08 | v0.13.2: a maintenance release porting the upstream v1.0.5–v1.0.9 fixes — truncated LLM replies are rejected, reasoning output is stripped with a new OpenAI-Compatible **Thinking Mode**, trailing Whisper hallucinations are trimmed, number normalization works without a reported language, and Soniox async transcription is faster. Updated across the LLM provider, transcription engine, text cleanup, dictation, API, plugin, and SDK pages. |
| 2026-09-11 | Documented v0.14.1: language hints, spoken formatting, aggregate statistics, focused-field paste, dictionary/profile controls, and provider updates. |
| 2026-09-13 | Documented v0.15.1: recovery, providers, Authenticated CLIs, and opt-in Sentry reporting. |
| 2026-09-17 | Documented v0.15.2: API and CLI parity, OpenAI Compatible Azure/Responses/realtime, ElevenLabs manual commits, and shared fixes. |
| 2026-10-04 | Documented v0.16.0: acoustic dictionary boosting, recorder pause/playback and API routes, read-aloud and multi-select in History, streaming detected language, and the Sherpa/auto-language/backup fixes. |
| 2026-10-07 | Documented v0.16.1: Claude model discovery and the retired default, per-model Whisper translation support, whole-word snippets, "new line" punctuation, and lenient OpenAI-compatible metadata. |
| 2026-10-12 | Documented v0.17.0: Parakeet Ultra, Supertonic fix and model controls, Gemma prompt format and idle release, long Sherpa recordings, and verified downloads with a free-space check. |
| 2026-10-19 | Documented v0.18.0: sub-second startup, local engines in a recoverable worker, dictionary terms for more cloud engines, confirmed live completion, microphone test, paste last transcription, per-profile memory recall, diagnostic log, support report, Export All Data, and the provider additions and fixes. |
