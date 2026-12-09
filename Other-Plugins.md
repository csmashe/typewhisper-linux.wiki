# Action, Post-processing, Memory & Companion Plugins

Beyond transcription engines and LLM providers, TypeWhisper for Linux bundles plugins that run actions, post-process text, store memory, provide companion behavior, and speak text back. This page covers those categories.

![The Actions and Memory categories on the Plugins page: Linear, Obsidian, Script Runner, Webhook, File Memory, and OpenAI Vector Memory](images/plugins-other.png)

## Action plugins

Action plugins run custom actions from transcriptions or prompt results.

| Plugin | Description |
| --- | --- |
| `Linear` | Creates a Linear issue from the transcription via a Linear API key, using a configured default team (and optional default project). See [Linear (v0.18.0)](#linear-v0180). |
| `Obsidian` | Saves the transcription as a note into a configured Obsidian vault path and subfolder (default `TypeWhisper`), either appending to a daily note or writing a new file from a filename template. Since v0.13.1 the subfolder and daily-note path are **contained to the vault** — a value that would escape it is rejected — and concurrent saves claim their target atomically, so two actions finishing together can no longer overwrite a whole note. Since v0.15.2 a new note is written to a temporary sibling, flushed, and published without replacing an existing name (hard link, `renameat2`, or an exclusive copy on filesystems such as exFAT, SMB or FUSE that support neither), so a crash or cancellation mid-write cannot leave a truncated note for Obsidian or a sync client. |

## Post-processing plugins

Post-processing plugins transform text after transcription.

| Plugin | Description |
| --- | --- |
| `Filler Words` | Removes configurable filler words locally using language-specific lists. |
| `Script` | Runs a user-editable list of scripts through a selectable shell (`bash`/`sh`/`pwsh`, default `bash`), feeding the text on stdin and using each script's stdout as the new text, with a 5-second per-script timeout. |

### Filler Words (v0.14.1)

Enable **Filler Words** from [[Plugins]] to apply a configurable local filler filter after transcription. Edit the word list in its settings and use Reset to restore the defaults. Language-scoped entries use lines such as `en: um, uh` and `de: äh, ähm`; unscoped entries apply across languages. The built-in lists cover English, German, Spanish, and Russian. This configuration is independent of provider-side filler cleanup, such as ElevenLabs' option.

### Filler Words: capitals, repeated words and language (v0.20.0)

- A removed filler that opens a sentence hands its capital to the next plain lower-case word: "Um, hello" becomes "Hello". Handles, addresses, mixed-case names and words on the next line keep their casing.
- **Collapse repeated words** (on by default) shortens a word said three or more times in a row, such as "I I I", to one, also when the repeats are comma-separated as Parakeet writes them. Spoken digits are left alone, so number normalization still sees "zero zero zero five".
- When a dictation reports no language, the filler list is picked for the language the text clearly shows, so Parakeet on **Auto** no longer removes nothing. A language the engine reports still wins over the guess.

### Parakeet CTC Vocabulary (v0.16.0)

`com.typewhisper.parakeet-ctc` is a utility plugin that gives the Dictionary its [[acoustic boosting|Dictionary#acoustic-dictionary-boosting-v0160]]: after a local Parakeet TDT transcription it scores misheard words against the audio with a small English CTC model and replaces them with a dictionary term only when the recording supports it. It is **disabled by default**; enabling it downloads the model (~126 MB, from GitHub and Hugging Face) once into its plugin data folder and verifies it by checksum. The model loads on first use and unloads after ten idle minutes. It does nothing unless the Parakeet TDT 0.6B engine is active and the Dictionary holds active terms, and it never sends audio or text anywhere.

Since v0.20.0 the 131 MB model is no longer hashed at every launch: once it has been verified, its size and modification time are recorded, and a model whose stamp still matches is not read again. If the model fails to load, the stamp is dropped so the next activation verifies and repairs it. The dictionary search also takes about half as long on large dictionaries.

## Memory storage plugins

Memory storage plugins persist and recall extracted memory entries. When one is enabled alongside a configured LLM provider, eligible transcriptions are mined for durable facts that future prompt actions can recall as context — see [[Memory]].

| Plugin | Description |
| --- | --- |
| `FileMemory` | Local JSON storage, with an editor and a **Remember in File Memory** action since v0.18.0. |
| `OpenAiVectorMemory` | Embedding-backed recall. |

## Companion plugins

Companion plugins observe app/plugin events and react.

| Plugin | Description |
| --- | --- |
| `Webhook` | POSTs (or PUTs) the transcription-completed event to one or more configured webhook URLs — each with its own custom headers and optional profile filter — and keeps a recent delivery log. Since v0.13.1 header **values are stored as host secrets** rather than plaintext settings, so an `Authorization` header is encrypted at rest and not echoed back into the UI. |

## TTS providers

TTS provider plugins add spoken-feedback voices that read text back. They implement `ITtsProviderPlugin` and expose a set of selectable voices.

| Plugin | Description |
| --- | --- |
| `Supertonic TTS` | Local, on-device synthesis with ONNX Runtime — no API key. Use **Download model files** in its settings to fetch the model (~401 MB) and **Remove model files** to delete it (since v0.17.0). |
| `OpenAI` | Cloud TTS via the OpenAI API (the same plugin that provides OpenAI transcription and ChatGPT prompts). |
| `xAI` | Cloud TTS via the xAI Grok APIs (the same plugin that provides xAI transcription and LLM prompts). |

### Supertonic TTS (v0.17.0)

Supertonic speech did not work in earlier Linux releases: every synthesis failed because the plugin could not find its ONNX Runtime library. It works since v0.17.0.

- **Download model files** fetches the 17 model files (~401 MB), with a progress bar and **Cancel**. Each file is pinned to a fixed revision with an exact size and SHA-256, resumes after a dropped connection, and is used only once it matches. Free disk space is checked first.
- **Remove model files** asks for confirmation, waits for speech in progress and deletes only the model's own files.
- **Validate** now only reports whether the model is ready; it no longer downloads.
- Files downloaded by an earlier version are checked once and kept.
- Generated speech is capped at two minutes per request.

## Per-plugin collection settings

The **Webhook** and **Script** plugins own user-editable collections and expose per-plugin collection settings under:

- `PluginData/<plugin-id>/`

This keeps their entries surviving plugin reinstalls and lets the host edit them through the settings UI. See [[Plugins]] for more on the plugin model and where plugin data lives.

## Webhook (v0.18.0)

- **Delivery budget:** all webhooks for one transcription share a 10-second budget and are sent in parallel. Before, one slow endpoint could hold the queue for minutes.
- **Retries:** a webhook is retried once, and only when the request certainly did not arrive (the connection was never made, or the server answered 429 or 503). Timeouts and other errors are not retried, because the endpoint may already have acted.
- **No redirects:** a redirect is logged as a failed delivery, so header secrets only ever reach the saved URL. A URL with a user name or password in it is refused.
- **Settings actions:** **Send test message to *name*** sends a sample payload to a saved webhook, even a disabled or filtered one. Nothing is saved, and unsaved edits are never sent. **Show recent deliveries** lists name, outcome and status code. The log never contains URLs, headers, payloads or error text.
- **Profile filter:** choose **All profiles and dictation without a profile** or **Only the listed profiles**. Listing a name that no profile has is refused. Existing webhooks keep their meaning: a non-empty list means "only the listed profiles".
- The plugin requires TypeWhisper 0.17.0 or later.

## Linear (v0.18.0)

- **Linear requests work now.** Before v0.18.0 the plugin sent personal API keys in a form Linear rejects, so loading teams and creating issues failed.
- **Validate** loads every team and project (Linear pages them) without creating anything. The **default project** is now a dropdown with **No project** first. If loading fails, the previous list is kept.
- The list belongs to the API key that loaded it: another key hides it, and switching back shows it again. Lists from earlier versions are ignored, so press **Validate** once after upgrading.
- An issue is never retried. If Linear does not confirm it (a timeout, a server error or a broken reply), you are told it may still have been created, so check Linear before trying again.
- The issue title is the first non-blank line of the text.

## File Memory editor (v0.18.0)

The File Memory card on the Plugins page lists every remembered fact, with a search box, and lets you add, edit and remove them. Empty and duplicate facts are refused. A fact stored while the editor was open (by automatic extraction, for example) is kept when you save.

Pick **Remember in File Memory** as a prompt action's target to save that action's output as a fact. Recall ranks facts by the words they share with your dictation. See [[Memory]].

## Script Runner templates (v0.19.0)

**Template** and **Add template** insert a ready-made bash script, added disabled and unsaved until **Save**. **Test script** runs the current draft against the test input without saving it (five-second limit, 1 MB output); `TYPEWHISPER_APP_NAME`, `TYPEWHISPER_LANGUAGE` and `TYPEWHISPER_PROFILE` are empty during a test.

## Smallest AI Lightning (v0.19.0)

The Smallest AI plugin (formerly Smallest AI Pulse) adds a voice for **Spoken feedback** on the [[Advanced Settings|Advanced-Settings]] page. Voices load after **Validate** or **Refresh voices** (the previous list is kept on failure). **Speech speed** goes from 0.5× to 2×. A request is limited to 8,000 characters, 12 MB of audio and two minutes.

## Related pages

- [[Memory]] — how memory storage plugins feed long-term recall.
- [[Plugins]] — plugin categories, deployment, and known gaps.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Actions / Memory plugins screenshot. |
| 2026-06-17 | Replaced one-line plugin descriptions with source-verified behavior (Linear, Obsidian, Script, Webhook); added TTS providers section. |
| 2026-09-07 | v0.13.1: noted Obsidian vault containment and race-safe note saves, and that Webhook header values are now stored as host secrets. |
| 2026-09-11 | v0.14.1: added the configurable local Filler Words post-processor. |
| 2026-09-17 | v0.15.2: noted atomic Obsidian new-note publication. |
| 2026-10-04 | v0.16.0: added the Parakeet CTC Vocabulary plugin (acoustic dictionary boosting; opt-in, English-only, lazy model load). |
| 2026-10-12 | v0.17.0: Supertonic works again and has Download / Remove model files buttons with verified, resumable downloads. |
| 2026-10-19 | v0.18.0: Webhook delivery budget, retries, test message and explicit profile filter; Linear authentication fix, full team/project discovery and duplicate-safe issue creation; the File Memory editor and action. |
| 2026-10-25 | v0.19.0: added Script Runner templates and test run, and Smallest AI Lightning text-to-speech. |
| 2026-12-09 | v0.20.0: Filler Words keeps a removed filler's capital, Collapse repeated words, and the language guess; Parakeet CTC Vocabulary skips the launch-time hash. |
