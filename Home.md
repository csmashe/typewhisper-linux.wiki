# TypeWhisper for Linux

Speech-to-text and AI text processing for the Linux desktop. Press a key, talk, and have clean, punctuated text land in whatever app you're in.

![The TypeWhisper Dashboard, showing usage tiles, insights, and top apps](images/dashboard.png)

TypeWhisper for Linux is a Linux desktop port forked from the [TypeWhisper](https://github.com/TypeWhisper) project (which ships macOS and Windows builds). It lets you dictate into other applications, transcribe audio files, record longer WAV sessions, apply dictionary and snippet post-processing, and run prompt-based AI text actions through plugins — tuned to feel as close to [Wispr Flow](https://wisprflow.ai/) as possible on Linux.

## New in 0.20.0

See [[Release 0.20.0|Release-0.20.0]]. A local **GigaAM v3** engine for Russian, **Parakeet on Vulkan** for AMD, Intel and NVIDIA graphics cards, and **dictionary terms for local Whisper** ([[Transcription Engines|Transcription-Engines]], [[GPU & CUDA|GPU-and-CUDA]]). Cloud transcription **retries brief provider outages** and **splits uploads rejected as too large**. Dictations can **fit the text around the cursor**, **Preserve clipboard content** can leave dictated text on the clipboard, and **audio ducking** lowers apps that start mid-recording and recovers after a crash ([[Dictation]]); Wayland **restores rich clipboards** after a paste and wtype no longer deletes characters in Chromium ([[Text Insertion|Text-Insertion]]); a profile can **press Enter after every dictation**, and the browser extension can supply the page for website profiles ([[Profiles]]). Providers: **Soniox v6** (update before v5 retires on 2026-12-15), **Voxtral Transcribe 3** with Mistral reasoning, **AssemblyAI Sync**, **Reson8 Rumble-2-Flash**, **ElevenLabs Scribe** subtitles and new **Groq** defaults ([[Transcription Engines|Transcription-Engines]], [[LLM Providers|LLM-Providers]]). Also new: update notices with Later and Skip this version ([[General Settings|General-Settings]]), transcription and LLM times in [[History]], Dashboard rows that open in History ([[Dashboard]]), shell tab completion ([[CLI]]), `PUT /v1/browser/context` and clearer errors ([[HTTP API|HTTP-API]]), and new optional SDK members ([[Plugin SDK|Plugin-SDK]]).

## New in 0.19.4

See [[Release 0.19.4|Release-0.19.4]]. A fix release: SIGTERM during a dictation now restores paused media and ducked volumes ([[Dictation]], [[Desktop Integration|Desktop-Integration]]); history retention keeps recordings a kept entry still uses ([[Advanced settings|Advanced-Settings]]); Clipboard Paste and Auto keep text offered only as COMPOUND_TEXT, and on Sway GTK3 apps with only `wtype` get the clipboard instead of a false Pasted ([[Text Insertion|Text-Insertion]]); the focused Firefox no longer borrows another instance's URL and profile, and Chromium intranet hosts match URL rules ([[Profiles]]); reference flags reflect what cleanup actually sent ([[Text Cleanup|Text-Cleanup]]); and long paths wrap on the [[About]] page.

## New in 0.19.3

See [[Release 0.19.3|Release-0.19.3]]. A fix release: the global hotkey comes back after unlocking hyprlock ([[Global Hotkeys|Global-Hotkeys]]); a microphone unplugged mid-recording no longer freezes the app, the Automatic microphone preview stops reopening, and ducking ignores streams from a restarted audio server ([[Dictation]]); switching the interface language updates generated names, status messages and plugin settings ([[General Settings|General-Settings]]). On Hyprland, `wtype` is skipped for XWayland apps; Direct typing with only `ydotool` copies non-ASCII text instead of dropping it; Auto and Clipboard paste keep a rich clipboard on X11; and prompt hotkey results stay out of windows focus moved to ([[Text Insertion|Text-Insertion]]). Also fixed: Gemma 4 downloads ([[LLM Providers|LLM-Providers]]), AssemblyAI's selected model ([[Transcription Engines|Transcription-Engines]]), Transform Selection on `[BLANK_AUDIO]`, the overlay on Openbox workspaces ([[Desktop Integration|Desktop-Integration]]), correction learning ([[History]]), and clear API errors for translate requests and provider failures ([[HTTP API|HTTP-API]]).

## New in 0.19.2

See [[Release 0.19.2|Release-0.19.2]]. Medium and High cleanup can use **on-screen and clipboard text** as spelling reference for names and identifiers, opt-in under **Advanced → Reference context** with per-profile overrides ([[Text Cleanup|Text-Cleanup]]). Fixed: ydotool and xdotool dropping accented and CJK characters in browsers, terminals and streamed command results, and results landing in a window focus moved to ([[Text Insertion|Text-Insertion]]); the local API switch freezing the window ([[HTTP API|HTTP-API]]); the recording overlay ([[Dictation]]) and floating live text ([[Appearance]]) forgetting where you dragged them; Unicode and punycode website profiles and the wrong tab's URL ([[Profiles]]); the learned-correction toast's monitor on GNOME ([[Wayland Notes|Wayland-Notes]]); hotkey conflict messages and Ctrl+Alt+F1–F12 shortcuts that switched the virtual terminal ([[Global Hotkeys|Global-Hotkeys]]); URLs from packaged Firefox and Fedora's Chromium; a new default microphone during the preview; close to a tray that went away ([[Desktop Integration|Desktop-Integration]]); Memory extraction ignoring the Default LLM ([[Memory]]); reported audio lengths, and Gladia, Smallest AI, Qwen3 STT, OpenCode and GitHub Copilot ([[Transcription Engines|Transcription-Engines]], [[LLM Providers|LLM-Providers]]).

## New in 0.19.1

See [[Release 0.19.1|Release-0.19.1]]. A maintenance release: hidden overlay windows no longer swallow clicks in the top-right corner on GNOME, file drops from other apps work on X11 ([[File Transcription|File-Transcription]]), `--minimized` stays reachable without a tray ([[CLI]]), and the Codex, Claude Code and OpenCode providers in Authenticated CLIs work again, with Codex now needing 0.147 or later ([[LLM Providers|LLM-Providers]]). Also fixed: GitHub Copilot accounts for users signed into `gh`, AssemblyAI streaming, Transform Selection pasting into another field, media pause with two instances of one player, the profile Task and Language overrides ([[Profiles]]), the GTK clipboard restore on Wayland, the xAI no-credits message and subtitle timestamps. The unpublished online plugin registry is removed ([[Plugins]]).

## New in 0.19.0

See [[Release 0.19.0|Release-0.19.0]]. The interface is now available in **Japanese and Simplified Chinese**, and a language change reaches every status line and plugin setting without a restart ([[General Settings|General-Settings#japanese-and-simplified-chinese-v0190]]). New providers: **GitHub Copilot**, **Cohere Transcribe**, **Mistral** text on Voxtral, **Smallest AI** text-to-speech and a new **ChatGPT sign-in** ([[LLM Providers|LLM-Providers]]). New local models: **Qwen3-ASR 0.6B and 1.7B** and **Vulkan** for whisper.cpp ([[Transcription Engines|Transcription-Engines#qwen3-asr-06b-and-17b-v0190]], [[GPU & CUDA|GPU-and-CUDA#vulkan-for-whispercpp-v0190]]). New in the app: a **theme** and **floating live text** ([[Appearance]]), **local model cards**, **every language the engine supports** and opt-in **live cleanup** ([[Dictation]]), **Suggest aliases** and **Handy / Wispr Flow import** ([[Dictionary]]), **Script Runner templates** ([[Other Plugins|Other-Plugins]]), a **shortcut recorder** ([[Global Hotkeys|Global-Hotkeys]]), **Default LLM** ([[Prompts & AI Actions|Prompts]]), **Delete All Data** ([[About]]), `typewhisper --page` ([[Desktop Integration|Desktop-Integration]]) and `POST /v1/text/process` ([[HTTP API|HTTP-API]]). The [[Setup Wizard|Setup-Wizard]] defaults to Parakeet Ultra. Upgrade notes: packages now depend on SQLite and suggest a CJK font ([[Installation]]), ChatGPT users sign in again, and several plugins require 0.19.0.

The previous release, [[Release 0.18.0|Release-0.18.0]], opened the main window in under a second, moved local engines into a recoverable worker process and sent dictionary terms to more cloud engines.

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
| 2026-10-25 | Documented v0.19.0: Japanese and Simplified Chinese, GitHub Copilot, Qwen3-ASR, Vulkan, Cohere Transcribe, Mistral text, Smallest AI TTS, theme, floating live text, model cards, per-engine languages, live cleanup, alias suggestions, Handy/Wispr import, Script Runner templates, shortcut recorder, Default LLM, Delete All Data, --page and /v1/text/process. |
| 2026-10-30 | Documented v0.19.1: overlay click-through on GNOME, X11 file drops, --minimized without a tray, Authenticated CLIs (Codex 0.147+, Claude Code, OpenCode), Copilot accounts, AssemblyAI streaming, Transform Selection, media pause, profile overrides, and the registry removal. |
| 2026-11-07 | Documented v0.19.2: screen and clipboard reference context, Unicode-safe insertion with ydotool and xdotool, focus-moved checks, Ctrl+Alt+F-key shortcuts refused, local API freeze, overlay and live-text positions, IDN profiles and per-tab URLs, toast monitor, hotkey messages, Memory Default LLM, and provider fixes. |
| 2026-11-17 | Documented v0.19.3: hyprlock hotkey, mic-removal freeze, language switching, Hyprland XWayland typing, non-ASCII Direct typing, X11 rich clipboard, prompt hotkey focus check, Gemma downloads, AssemblyAI model, API error codes, and correction-learning fixes. |
| 2026-11-24 | Documented v0.19.4: SIGTERM audio restore, retention of shared recordings, COMPOUND_TEXT clipboards, the Sway GTK3 paste, focused-instance browser URLs, Chromium intranet hosts, reference flags, and About page paths. |
