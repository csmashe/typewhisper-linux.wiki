# Transcription Engines

Transcription engines are the speech-to-text plugins that turn your audio into text. TypeWhisper for Linux bundles both local engines that run on your machine and cloud engines that send audio to an external provider.

![The Transcription Engines section of the Plugins page, listing the bundled local and cloud engines with enable toggles](images/plugins-installed.png)

## Local engines

Local engines run on your own hardware and do not require an API key.

| Engine | Notes |
| --- | --- |
| `WhisperCpp` | Bundled whisper.cpp engine. Catalog includes the Large V3 models — `large-v3` (f16, ~3.1 GB) and `large-v3-q5_0` (~1.1 GB) — alongside the `large-v3-turbo` variants; the full models run the 32-layer decoder (more accurate, heavier) versus turbo's distilled 4-layer decoder, a good fit when you have GPU headroom. Has a configurable `noSpeechThreshold` for filtering silent segments to reduce hallucinated phrases. CUDA-capable. |
| `SherpaOnnx` | Local engine. Offers the Parakeet Ultra 0.6B (recommended, since v0.17.0), Parakeet TDT 0.6B and Canary 180M Flash models, and is CUDA-capable. The two Parakeet models report per-word timings, which [[acoustic dictionary boosting|Dictionary#acoustic-dictionary-boosting-v0160]] needs; they are the only models that can use the Parakeet CTC Vocabulary plugin. |
| `Qwen3Stt` | Local engine. |
| `Voxtral` | Local engine. Transcription only — it does not support translation. |

CUDA acceleration applies to the bundled whisper.cpp and sherpa-onnx engines; other bundled local engines stay on CPU. See [[GPU & CUDA|GPU-and-CUDA]] for setup and requirements.

## Cloud engines

Cloud engines send audio to an external provider and require an API key.

| Engine | Real-time websocket streaming |
| --- | --- |
| `OpenAi` | Yes (GPT Realtime) |
| `OpenAiCompatible` | No |
| `Groq` | No |
| `Deepgram` | Yes |
| `AssemblyAi` | Yes |
| `ElevenLabs` | Yes |
| `Speechmatics` | Yes |
| `Soniox` | Yes |
| `Reson8` | Yes |
| `SmallestAi` | Yes |
| `Xai` | Yes |
| `Gladia` | Yes |
| `CloudflareAsr` | No (Whisper and, since v0.18.0, Whisper Large V3 Turbo) |
| `GoogleCloudStt` | No |
| `MicrosoftAi` | No (Azure Speech fast transcription) |
| `Meta` | Yes (Muse Voice) |
| `Gemini` | Yes (Gemini Live) |

### Real-time streaming

The engines marked above with real-time websocket streaming stream audio to the provider over a websocket so partial text can appear in the overlay as you speak, instead of re-uploading the growing buffer on a poll. The full streaming set is:

`AssemblyAi`, `Deepgram`, `ElevenLabs`, `Gladia`, `OpenAi` (GPT Realtime), `Reson8`, `SmallestAi`, `Soniox`, `Speechmatics`, `Xai`, `Meta`, and `Gemini`.

Streaming is enabled per session from the dictation settings and falls back to the batch polling preview when the engine or setting does not support it. See [[Dictation]] for how this surfaces in the recording overlay.

If a streaming session can't be finalized in time, the utterance **fails over to batch transcription** rather than being lost.

A streaming session that fails mid-stream now **reports the failure** instead of handing back whatever text had arrived so far. Before v0.13.1, AssemblyAI, Deepgram, and ElevenLabs could turn a dropped connection into a plausible-looking partial transcript with no indication that anything was missing; OpenAI's realtime engine could likewise drop a final utterance after an earlier one had been committed, which watermark tracking now prevents.

### Per-engine limits

| Engine | Limit |
| --- | --- |
| `Gladia` | Streaming **and** batch. Batch transcription (file transcription, recorder) uses Gladia's v2 upload/initiate/poll protocol — implemented in v0.13.1, where before it failed immediately as unsupported. |
| `GoogleCloudStt` | Recordings longer than 60 seconds are **split automatically** into sequential chunks of at most 55 s and the transcripts are joined. Each cut is placed at the quietest short window found just before the 55 s mark, which reduces mid-word splits but does not guarantee one — continuous speech can still be cut inside a word. (Before v0.13.1 long recordings were rejected outright: 60 s is the synchronous API's own limit, and true long-running recognition needs a Google Cloud Storage bucket and OAuth that an API-key-only plugin cannot reach.) The per-request timeout covers uploading the audio as well as recognizing it. |
| `Voxtral` | Transcription only; no translation — Mistral documents no translations endpoint, and a translation request is now rejected outright rather than sent. |

### Language selection per engine (v0.13.1)

Engines now declare whether they accept **Auto** (automatic detection), an **explicit** language, or both — and a request the engine cannot honour is refused with an explanation instead of being quietly reinterpreted. Most engines accept both; these are the exceptions:

| Engine | Auto | Explicit language | Notes |
| --- | --- | --- | --- |
| `GoogleCloudStt` | ✗ | ✔ | Auto used to be silently transcribed as English. |
| `Speechmatics` | ✗ | ✔ | |
| `Sherpa` — Canary | ✗ | ✔ | |
| `Sherpa` — other models (Parakeet, …) | ✔ | ✗ | English-only models; an explicit language used to be ignored. |
| `CloudflareAsr` | ✔ | ✗ | An explicit language used to be ignored. |

> **Check your saved settings after upgrading.** A language choice that these engines previously ignored — Auto on Google Cloud STT or Speechmatics, or an explicit language on Parakeet or Cloudflare ASR — will now produce an error telling you what to choose instead. The same applies to `--language` in the [[CLI]] and `language` over the [[HTTP API|HTTP-API]].

## Provider settings in v0.14.1

- **ElevenLabs:** Automatic uses real-time transcription when enabled, with REST fallback; REST only uploads the complete recording. Real-time sessions commit segments themselves (v0.15.2): after 20 seconds of speech the next 200 ms pause closes a segment, and 32 seconds without any pause ends the live session so the complete recording is transcribed over REST instead of letting the provider cut a word. Keyterms are capped at the provider limits (1,000 entries, under 50 characters, at most 5 words each); when keyterms, audio-event tags or a speaker count are set, Automatic uses REST. Filler/stumble cleanup applies to real-time and REST requests. Audio-event tags and speaker count apply only to REST; zero speakers means automatic, and explicit counts are 1–32. Stopping within about 300 ms of a segment commit makes the provider throttle the final commit; that recording is then transcribed over REST with the same result, only later.
- **Soniox:** choose United States, European Union, Japan, or India under **Data region**. Testing the key can switch to the region accepted by its project. Ordered language hints are supported for batch and streaming requests.
- **OpenAI:** API-key validation discovers available language and audio models. Catalog failures preserve saved/default model choices. The selected model determines which language parameters, translation mode, and realtime behavior are supported. ChatGPT login remains for prompt processing; transcription requires an API key.

Additional languages are supplied as ordered hints; see [[Dictation]]. Engines without native multi-hint support retain the primary-language path. Gemini's v0.14.1 update added LLM model discovery; v0.15.1 adds transcription as described below.

## Language lists and regional tags (v0.15.2)

`Deepgram` now reports the documented language set of the selected model (Nova-2 or Nova-3) and `Groq` the Whisper list, alongside the engines that already did. An explicit language a provider does not list is refused **before upload** with a message naming up to twelve supported codes, for dictation, file transcription, the [[CLI]] and the [[HTTP API|HTTP-API]].

A regional tag such as `de-DE` (they can only arrive through the CLI, the API or a hand-edited settings file) is folded to its base language when the provider lists only base codes — Groq accepts `de-DE` as `de`. Providers whose lists contain regional entries, such as Deepgram, stay strict because there the region selects a different model. Extra language hints fold the same way.

`SherpaOnnx` now releases its Parakeet or Canary recognizer on unload. Before v0.15.2, idle auto-unload, shutdown and the API unload route reported success while the model stayed in memory.

## New providers in v0.15.1

| Plugin | Setup and controls |
| --- | --- |
| **Microsoft AI** | Enter an Azure Speech endpoint or resource name and API key, then **Validate**. Select a MAI Transcribe model, Clean or Verbatim style, and optional speaker diarization. MAI Transcribe 2 is the default; 1.5 remains a fallback. Validate refreshes the Foundry catalog and reports unsupported regions. |
| **Meta** | Enter a Meta API key and **Validate** to discover Muse Voice Transcribe and Muse Spark models. Choose the transcription model and optional speaker diarization. Batch and realtime paths support language hints and bounded dictionary keywords. |
| **Google Gemini** | Configure the existing Gemini plugin's API key and validate it to refresh models. Choose a transcription model and Smart or Verbatim mode. `gemini-3.5-transcribe` handles uploaded audio and its live counterpart handles dictation previews. Ordered language hints and dictionary vocabulary are supported. |

Microsoft AI is batch-only and does not support translation. It accepts WAV recordings shorter than two hours and smaller than 250 MB; supported regions and languages depend on the model and resource. The plugin validates these constraints and reports configuration errors.

Gemini batch transcription uses Google's Files API and attempts to delete the uploaded file after processing. All three plugins send audio to their provider; the optional Sentry switch does not control these uploads. See [[Advanced Settings|Advanced-Settings]] for diagnostic-reporting privacy.

Failed microphone dictations can be retried from [[History]] while their saved capture remains available.

## Detected language from streaming engines (v0.16.0)

Deepgram, ElevenLabs and Soniox report the language of each streamed segment. When every final segment of a dictation agreed on one language, the dictation result carries it, so [[History]] and the readback language follow the detected language rather than the configured one; a segment without a language (or disagreeing segments) leaves the transcript's language unknown and the configured language applies as before. ElevenLabs reports three-letter codes (`deu`, `eng`), which are folded to the two-letter codes the rest of the app uses. Gemini Live reports no language. Since v0.18.0 Reson8 and Gladia report it too, and Soniox actually does: before v0.18.0 it never asked Soniox for language identification, so no language arrived.

## Parakeet Ultra (v0.17.0)

**Parakeet Ultra 0.6B** (~670 MB, int8) is listed first in the SherpaOnnx catalog and marked recommended. It is Moondream's post-trained `parakeet-tdt-0.6b-v3`, with the same 25 languages as Parakeet TDT and lower reported word error rates (for example 11.62 → 9.55 % on FLEURS). It works exactly like Parakeet TDT: it detects the language itself, reports word timings for [[acoustic dictionary boosting|Dictionary#acoustic-dictionary-boosting-v0160]], and gets the German spoken-formatting hint. Your selected model does not change on upgrade; pick Ultra here to use it. Parakeet TDT and Canary keep their IDs, so saved selections and profiles are unaffected.

The model files are upstream TypeWhisper's int8 sherpa-onnx export, mirrored unchanged to this repository's `model-parakeet-ultra-int8-v1` prerelease. The Sherpa plugin's `THIRD-PARTY-NOTICES.md` gives the CC BY 4.0 attribution for Ultra, TDT and Canary.

## Long Sherpa recordings (v0.17.0)

Sherpa decodes recordings longer than 15 seconds in chunks. Before v0.17.0 the chunks were joined by deleting the longest run of words they shared, which also removed a word you really said twice across the cut ("that that"), and long recordings carried no word timings, so acoustic dictionary boosting skipped them. Now:

- Cuts fall at the quietest moment and the chunks are evenly sized, so no chunk is too short to decode.
- **Canary** joins non-overlapping chunks directly.
- **Parakeet** keeps half a second of shared audio at each cut and pairs the words both chunks heard, so each word is kept once. Word timings are carried across the whole recording.
- If a chunk's timings are unusable, the rest of the recording falls back to joining text without timings.

Parakeet's word durations were also wrong before v0.17.0, because the sherpa-onnx C# binding reads them from the wrong place in the native result; they are now read directly and used only when they match the decoded words.

## Verified model downloads (v0.17.0)

Whisper, Gemma, Sherpa, CTC dictionary and Supertonic models, the GPU runtimes and the CUDA wheels check free space on the disk that will hold them before downloading (see [[Troubleshooting|Troubleshooting#a-model-download-says-not-enough-disk-space]]). Sherpa model files are now pinned to a fixed revision with an exact size and SHA-256, resume after a dropped connection, and are used only once they match. Files you already downloaded are checked and kept. Cancelling a Sherpa download removes its partial files.

## Local engines run in a worker process (v0.18.0)

whisper.cpp and Sherpa-ONNX load models and transcribe in a separate process (`typewhisper --transcription-worker`), so a native crash, a GPU driver abort or an out-of-memory kill during transcription no longer closes the app. Model downloads, removal, settings and [[CUDA provisioning|GPU-and-CUDA]] stay in the app.

- A crashed request is retried in a new worker, up to three attempts. Cancelling is never retried.
- After two crashes in a row on the graphics card the engine switches to the CPU until you change the acceleration choice, and the engine status says so.
- After three crashes in a row it pauses for 30 seconds. Loading a model explicitly ends the pause.
- A worker that stops responding is ended after an inactivity window. That request is not retried, because you already waited out the timeout.
- Changing an engine setting (for example Whisper's no-speech threshold) starts a new worker, which loads the selected model again.
- A transcription that still fails goes to [[History]] with its recording and **Retry**, as before.

To keep the engines in the app process while diagnosing a problem, start TypeWhisper with `TYPEWHISPER_TRANSCRIPTION_WORKER=0` (see [[Desktop Integration|Desktop-Integration#environment-variables]]). CTC, text-to-speech and local LLM plugins still run in the app process.

## Quiet audio with Parakeet (v0.18.0)

Parakeet (Ultra and TDT) decodes some chunks of very quiet speech to nothing, and those chunks used to be dropped as silence, so long dictations from a quiet microphone came back cut short. Sherpa now raises each quiet chunk to a usable level before decoding (at most 20×, so near-silence is not turned into noise), and retries a non-silent chunk that still comes back empty once at a higher gain. Both cases are logged as warnings. Louder audio is untouched.

## Dictionary terms for cloud engines (v0.18.0)

More cloud engines now receive your [[Dictionary]] terms as a list on every path (dictation, live preview, streaming, retry, file transcription and the HTTP API), so a term like `Washington, D.C.` stays whole. See [[Dictionary|Dictionary#whole-terms-for-more-cloud-engines-v0180]] for the per-engine limits. **ElevenLabs** and **AssemblyAI** only send them when you turn on **Send dictionary terms as keyterms** in their settings, because both charge extra for keyterms.

## AssemblyAI (v0.18.0)

- **Models:** **Universal-3.5 Pro** (default, recommended) and **Universal-2**. AssemblyAI no longer lists `universal-3-pro`, so a saved selection moves to 3.5 Pro in the plugin and in the global, file and watch-folder model settings. A profile that still names the old model is sent to 3.5 Pro. Each model lists the languages it supports, so an unsupported language is refused before upload.
- **Live dictation** always names its model. With Universal-3.5 Pro it uses Universal-3.6 Pro streaming, with language detection. With Universal-2 it uses Universal-Streaming English or Multilingual, which support six languages. **Automatic** or another language falls back to transcribing the recording.
- **Label speakers** (off by default, extra cost): recordings come back as `Speaker A: …` lines. Turning it on turns off live text.
- **Send dictionary terms as keyterms** (off by default). AssemblyAI adds about $0.05/hour on recordings and $0.04/hour on Universal-Streaming English when keyterms are sent.

## Speechmatics (v0.18.0)

- **Models:** **Speechmatics Enhanced** and **Speechmatics Standard**.
- **Region:** EU (default), US or Australia. Recordings and live dictation both use the chosen region.
- **Automatic language** works for recordings, and the detected language is reported. A recording with no speech returns an empty transcript.
- **Live transcription language:** Speechmatics live dictation cannot detect the language, so this setting is used when dictation runs on **Automatic**. It can also be a bilingual pack such as `cmn_en`, which reports no detected language. If it is **None**, the recording is transcribed after you stop.
- Recordings used to come back without spaces between words (`hellothere.`). Words now use the language's word delimiter and punctuation attaches to the right word.

## Cloudflare Whisper Large V3 Turbo (v0.18.0)

The Cloudflare ASR plugin adds **Whisper Large V3 Turbo** (`@cf/openai/whisper-large-v3-turbo`) next to Whisper. Turbo takes an explicit spoken language and your dictionary terms; Whisper still only detects the language. Recordings over 74 MB (Turbo) or 100 MB (Whisper) are refused before upload. The account ID must be the 32-character hex ID from the Cloudflare dashboard. **Validate** now checks the account and token with a model listing that sends no audio.

## Live completion and provider fixes (v0.18.0)

Several live engines now finish a dictation only when the provider confirms the whole transcript. If it does not, the recording is transcribed instead, so no words are silently lost:

- **Gemini Live** uses manual activity detection and waits up to 15 seconds for Google to confirm the final transcript covering all the audio. Before, it waited a fixed 1.5 seconds and could drop a quiet ending.
- **Gladia** asks for its `end_session` event. Before, it never did, so every live dictation was also transcribed from the recording and billed twice. Gladia finals now carry the detected language.
- **Soniox** sends the API key in a header (key-in-message stops working on 15 January 2027), uses `stt-rt-v5`, and reports the detected language.
- **Meta** dictation with speaker labels completes on Meta's normal close. Before, it always fell back to the recording.
- **xAI** settles each utterance once, so words before a pause are no longer dropped or typed twice.
- **Reson8** reports the detected language, and streamed previews give up after a deadline instead of waiting forever. A failed custom-model refresh keeps your list and selection, and a list loaded for another base URL, auth header or key is hidden until you validate again.
- **Voxtral** with an explicit language no longer sends timestamp options Mistral rejects with it, so its result has no segments.

Live sessions get 2 seconds after you stop to finish (Gemini asks for 15). A provider that takes longer falls back to transcribing the recording.

## Qwen3-ASR 0.6B and 1.7B (v0.19.0)

The Sherpa-ONNX plugin adds **Qwen3-ASR 0.6B** (about 990 MB) and **Qwen3-ASR 1.7B** (about 2.4 GB), each file verified by size and SHA-256. Both accept any of 30 languages; 0.6B can also detect the language, 1.7B needs one set on the [[Dictation]] page. They don't translate or return token timings. Qwen always runs on the CPU, also when CUDA is selected. Measured on CPU: 0.6B about 2.5 GB RAM, 1.7B about 4.4 GB. The first CUDA use after updating downloads the new Sherpa-ONNX GPU runtime (sherpa-onnx 1.13.8).

## whisper.cpp languages and Vulkan (v0.19.0)

whisper.cpp models now declare their languages: multilingual models offer Whisper's 99, and **Large V3** and **Large V3 Turbo** also Cantonese (100). English-only `.en` models declare none, so a saved non-English language is not rejected. A language Whisper doesn't know is refused before transcription, and a regional tag such as `de-DE` is sent as `de`. whisper.cpp can also run on **Vulkan**; see [[GPU & CUDA|GPU-and-CUDA]]. whisper.cpp now marks only **Base** as recommended.

## Cohere Transcribe (v0.19.0)

The Cohere plugin adds cloud transcription (`cohere-transcribe-03-2026`) beside Command. Choose the language explicitly; Auto is not supported. It accepts 14 languages and files up to 25 MB.

## Dictionary terms for xAI and Reson8 (v0.19.0)

xAI receives [[Dictionary]] terms as `keyterm` values in batch and live dictation, and Reson8 as phrases, with ordered language hints.

## Provider fixes (v0.19.2)

- **Smallest AI Pulse** with the language on Automatic failed with "Language 'multi' has not been enabled in this region". It now sends `language=auto`, and History shows the detected language. Streaming is unchanged.
- **Qwen3 STT** with a chosen language put `<asr_text>` and leftover prompt text into the transcript (qwen3_asr_rs). Those are removed now, and the language you picked is reported.
- **Gladia** deletes the job after a cancel, a poll error or a timeout, not only after success. While Gladia still reports the job queued or processing, the delete is retried in the background for up to 30 minutes.
- **Cohere**, **Gemini** and **Cloudflare ASR**'s base Whisper model reported 0 seconds of audio for file transcriptions, **Google Cloud STT** reported billed time rounded up to whole seconds, and local **whisper.cpp** reported where the last speech ended. All of them now report the measured length of the audio.
- **Parakeet CTC Vocabulary** refuses to activate when a `ModelDirectory` override has no `model.int8.onnx`, instead of reporting ready and failing on the first request.

## AssemblyAI model after saving settings (v0.19.3)

Saving AssemblyAI's plugin settings could switch dictation to Universal-3.5 Pro while Settings, `/v1/status` and the Default model still said Universal-2, because the open settings panel kept the model from when it was opened. The Plugins page now re-reads the open plugin's settings when shown (unsaved edits are kept), and the next dictation reloads the active model if a plugin changed its selection. The local whisper.cpp and sherpa-onnx provider names and Speechmatics' language choices now follow the interface language.

## Related pages

- [[Dictation]] — choosing and using a transcription engine while dictating.
- [[GPU & CUDA|GPU-and-CUDA]] — CUDA acceleration for the bundled whisper.cpp and sherpa-onnx engines.
- [[Plugins]] — the plugin model these engines plug into.


## Trailing hallucination trimming (v0.13.2)

Whisper-family cloud engines — `Groq`, `OpenAi`, `OpenAiCompatible`, and `Qwen3Stt` — tend to append a stock phrase such as "Thank you." over the silence at the end of a recording. The whole-transcript silence filter cannot catch it because real speech precedes it. Since v0.13.2 these engines report each segment's silence probability, and the host drops a final segment that is only a stock phrase with a silence probability above 0.8 while keeping everything before it. It applies to dictation, file transcription, and the local API, and it is skipped when **aggressive short-clip transcription** is on, like the other silence gates (see [[Dictation]]). Engines that do not report per-segment silence probability are unaffected; the bundled `WhisperCpp` engine has its own `noSpeechThreshold`.

## Soniox (v0.13.2)

Batch transcription uses the `stt-async-v5` model, polls for the result with a delay that starts at 150 ms and backs off to 2 s instead of a fixed second, and deletes the uploaded audio and the transcription in the background after a successful transcript rather than before returning it. A failed transcription still cleans up before the error is reported, and disabling the plugin or quitting the app waits for pending deletions, so uploaded audio never outlives the session.

## whisper.cpp translation support (v0.16.1)

Not every Whisper model can translate. The English-only models (`tiny.en`, `base.en`, `small.en`, `medium.en`) and Large V3 Turbo (`large-v3-turbo`, `large-v3-turbo-q5_0`) were not trained for it: before v0.16.1 a translate task on them did nothing or returned source-language text, which was then labelled as an English translation. Each model now declares whether it translates, and a translate task on one that cannot is refused before the model loads, with a message naming the model:

- **Dictation** saves the recording as a failed [[History]] entry with the reason; **Retry** works once a model that can translate is selected. A profile hotkey that forces such a model is refused before the microphone opens.
- **Live preview** stops polling instead of failing on every poll.
- **File transcription** is refused before the audio is decoded.
- **The [[HTTP API|HTTP-API]] and [[CLI]]** answer `400` with `"reason": "translation_unsupported"`.

To translate with whisper.cpp, pick a multilingual non-Turbo model such as `small`, `medium` or `large-v3`. Other engines do not declare translation per model yet and behave as before.

## OpenAI-compatible response metadata (v0.16.1)

`OpenAiCompatible`, `Groq` and `Qwen3Stt` share one response parser. It lost a valid transcript when a server sent `duration` or segment times as strings (GPUStack sends `"duration":"2.49"`) or any optional field as `null` or the wrong type. Only `text` is required now: numbers sent as strings are read in any locale, and invalid values fall back to defaults. A spoken segment with an invalid silence probability no longer lets the "No speech detected" filter discard the whole transcript.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Transcription Engines screenshot. |
| 2026-06-23 | v0.10.0: noted the whisper.cpp Large V3 models and the sherpa-onnx Parakeet/Canary models; extended CUDA acceleration to sherpa-onnx. |
| 2026-07-27 | v0.13.0: added per-engine limits (Gladia streaming-only, Google Cloud STT 60 s cap, Voxtral no translation) and streaming finalize failover to batch. |
| 2026-09-07 | v0.13.1: Gladia batch transcription now works (v2 protocol) and Google Cloud STT segments recordings over 60 s instead of rejecting them; added the per-engine language-selection matrix (Google Cloud STT, Speechmatics and Sherpa Canary refuse Auto; Cloudflare ASR and non-Canary Sherpa models refuse an explicit language) with an upgrade warning. |
| 2026-09-08 | v0.13.2: added the trailing-hallucination trim for the Whisper-family cloud engines (per-segment silence probability, skipped under aggressive short-clip transcription) and the Soniox async changes (`stt-async-v5`, adaptive polling, background cleanup drained on deactivate). |
| 2026-09-11 | v0.14.1: documented ElevenLabs controls, Soniox regions, OpenAI discovery, and ordered hints. |
| 2026-09-13 | v0.15.1: added Microsoft AI, Meta, and Gemini transcription setup, realtime support, and provider data flows. |
| 2026-09-17 | v0.15.2: ElevenLabs manual segment commits, Deepgram and Groq language lists with the regional-tag fold, and the SherpaOnnx unload fix. |
| 2026-10-04 | v0.16.0: documented detected-language reporting for Deepgram, ElevenLabs and Soniox streams, and the Parakeet TDT link to acoustic dictionary boosting. |
| 2026-10-07 | v0.16.1: documented per-model whisper.cpp translation support and the lenient OpenAI-compatible metadata parser. |
| 2026-10-12 | v0.17.0: Parakeet Ultra 0.6B, long-recording chunking and word timings for Sherpa, and verified, resumable Sherpa downloads. |
| 2026-10-19 | v0.18.0: local engines in a recoverable worker process, quiet-audio recovery for Parakeet, dictionary terms for more cloud engines, AssemblyAI Universal-3.5 Pro and speaker labels, Speechmatics Standard/regions/automatic language, Cloudflare Whisper Turbo, and confirmed live completion for Gemini, Gladia, Soniox, Meta and xAI. |
| 2026-10-25 | v0.19.0: added Qwen3-ASR, whisper.cpp language lists and Vulkan, Cohere Transcribe, and dictionary terms for xAI and Reson8. |
| 2026-11-07 | v0.19.2: Smallest AI automatic language, Qwen3 STT markers, Gladia job cleanup, real durations for Cohere/Gemini/Cloudflare/Google Cloud STT/whisper.cpp, Parakeet CTC activation check. |
| 2026-11-17 | v0.19.3: AssemblyAI keeps the selected model after saving its settings; localized local provider names. |
