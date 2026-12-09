# Plugins

TypeWhisper for Linux uses the shared plugin model from the TypeWhisper codebase. Plugins add transcription engines, LLM providers, actions, post-processing, memory storage, and companion behavior to the app.

![The Plugins page listing installed extensions (32 installed, 4 enabled), grouped by category](images/plugins-installed.png)

## Plugin categories

This branch uses the following plugin categories:

| Category | What it does | Examples |
| --- | --- | --- |
| Transcription engines | Add local or cloud speech-to-text engines. | See [[Transcription engines|Transcription-Engines]] |
| LLM providers | Add an LLM for prompt processing, cleanup, and memory. | See [[LLM providers|LLM-Providers]] |
| Action plugins | Run custom actions from transcriptions or prompt results. | Linear, Obsidian |
| Post-processing plugins | Transform text after transcription. | Script, Filler Words |
| Memory storage plugins | Persist and recall extracted memory entries. | FileMemory, OpenAiVectorMemory |
| Companion plugins | Observe app/plugin events and react. | Webhook |
| TTS providers | Add spoken-feedback voices that read text back. | Supertonic TTS (local), OpenAI, xAI |

See [[Action, post-processing, memory & companion plugins|Other-Plugins]] for details on the action, post-processing, memory, companion, and TTS plugins.

A manifest declares its capabilities in a `categories` array (the older singular `category` string is still read). The supported values are `transcription`, `llm`, `tts`, `postProcessing`, `action`, `memory`, `integration`, and `utility` — so "Post-processing" and integrations *are* real manifest categories: the bundled Script plugin declares `postProcessing` and Webhook declares `integration`. "Companion" is a host UI grouping with no manifest category of its own. (`unknown` exists as a host fallback for an external plugin whose capability cannot be determined; bundled manifests must not declare it.)

### Where a plugin sends your data

Each plugin carries a badge saying whether it runs locally or talks to a service:

| Badge | Meaning |
| --- | --- |
| **Local** | Runs entirely on your machine. |
| **Cloud** | Sends data to a remote service. |
| **Mixed** | Does both, depending on what you ask of it. |
| **User controlled** | Where it sends data depends on the endpoint you configure (a self-hosted server, for example). |

Since v0.13.1 both this badge and the categories come from the plugin's own `manifest.json` (`networkAccess` and `categories`), which is the file the host can actually check. They used to be inferred by the host, which meant a plugin could end up displaying a privacy label that did not match what it does.

Since v0.13.2 seven bundled plugins — Claude, Gemma Local, Groq, OpenAI, OpenAI-Compatible, OpenRouter, and xAI — require host 0.13.2 or later; an older host lists a newer copy as incompatible rather than loading it. Since v0.17.0 **Supertonic TTS** and **Meta** require host 0.17.0, and since v0.16.1 **whisper.cpp** requires 0.16.1.

## Where plugins are loaded from

Plugins are loaded from the user plugin directory:

- `~/.local/share/TypeWhisper/Plugins/` on typical Linux setups

See [[Data and file paths|Data-and-File-Paths]] for the full set of TypeWhisper data locations.

## How bundled plugins are deployed

Bundled plugins live as source projects under `plugins/` and reach the user plugin directory like this:

- Release builds run `scripts/deploy-linux-plugins.sh` to publish and bundle the Linux-capable plugins.
- The install script also bundles plugins into the published app.
- On first run, bundled plugins are copied into the user plugin directory if they are missing.
- Since v0.19.1 there is no online plugin registry: the app never fetches a plugin catalog, and every plugin ships bundled with the release.
- Repair compares deployed plugins by **content**, not just presence, so a plugin whose binaries changed between versions is refreshed rather than left as a mix of old and new files.

## Per-plugin collection settings

Plugins that own user-editable collections — **Webhook** and **Script** — expose per-plugin collection settings under:

- `PluginData/<plugin-id>/`

Keeping the collections here means their entries survive plugin reinstalls, and the host can edit them through the settings UI without round-tripping a plugin process.

Plugin settings and stored secrets (API keys) are written atomically, and a save that fails now reports "Settings could not be saved" rather than appearing to succeed. A settings file that can't be read is left intact instead of being overwritten with an empty store on the next save, so a transient read error can't silently discard your API keys.

Since v0.13.1 the settings UI is steadier while you are editing:

- **Edits in progress survive a refresh.** A background refresh of plugin state (a plugin enabling, a capability changing) no longer wipes fields you have typed but not saved.
- **A dropdown shows what Save will send.** Previously a list could display one option while the value queued for saving was a stale one.
- **Multi-line secrets have a "Show values" toggle**, so a pasted key or credential block can be checked before saving.
- **A misbehaving plugin cannot take the page down.** Every third-party settings provider is called behind an isolated, time-bounded boundary, so one that throws or hangs is reported instead of breaking the settings UI or blocking shutdown.

### Settings actions (v0.17.0)

A plugin can add command buttons to its settings, such as Supertonic's **Download model files** and **Remove model files**. A button that changes data asks for confirmation inline first. While an action runs, the settings show its progress with a **Cancel** button; only one action runs per plugin at a time, it is not cut off by the validation time limit, and settings you edit meanwhile are kept. Disabling the plugin cancels its action.

## Known plugin gaps

- Marketplace/store browsing is intentionally not active in the Linux UI right now.
- Plugin update handling is limited compared with the intended full marketplace workflow.
- Some plugins may depend on external binaries, API keys, local model files, or services that must be configured separately.
- Plugins have been ported but are not all used day to day, so they are not guaranteed to all work 100%. If you find one with issues, open an issue or a pull request.

## Enabled and Disabled tabs (v0.14.1)

The Plugins page separates extensions into **Enabled** and **Disabled** tabs, each with a count and an empty state. Switching a plugin's activation keeps its settings and expansion state. The bundled **Filler Words** plugin is a configurable local post-processor; enable it here to use it.

The updated OpenAI plugin requires host **0.14.1 or later** because it references the new dictionary-budget SDK type. Upgrade TypeWhisper before installing that plugin independently.

## Added in v0.15.1

- **Microsoft AI** adds MAI Transcribe through Azure Speech.
- **Meta** adds Muse Voice transcription and Muse Spark LLM processing.
- **Google Gemini** now includes batch transcription and live dictation alongside its LLM role.
- **Authenticated CLIs** uses separately installed, signed-in Codex, Claude Code, and OpenCode tools as LLM providers. Its **User controlled** badge is not a promise of local processing: the selected tool may send text to its provider.

See [[Transcription Engines|Transcription-Engines]] and [[LLM Providers|LLM-Providers]] for setup. The app's optional Sentry reporting is controlled separately in [[Advanced Settings|Advanced-Settings]] and is off by default.

## Changed in v0.18.0

- **Transcription:** dictionary terms for OpenAI, Gemini, Gladia, Speechmatics and Cloudflare Turbo, and opt-in for ElevenLabs and AssemblyAI; AssemblyAI Universal-3.5 Pro and speaker labels; Speechmatics Standard, regions and automatic language; Cloudflare Whisper Large V3 Turbo; confirmed live completion for Gemini, Gladia, Soniox, Meta and xAI. See [[Transcription Engines|Transcription-Engines]].
- **LLM:** CLI profiles for Authenticated CLIs; account model discovery and temperature for Cerebras and Fireworks. See [[LLM Providers|LLM-Providers]].
- **Actions and companions:** Webhook test messages and delivery budget, Linear team/project discovery and its authentication fix, the File Memory editor. See [[Other Plugins|Other-Plugins]].
- **Searchable collections:** a plugin's collection settings can show a search box (File Memory does).
- Several bundled plugins now require TypeWhisper 0.18.0 or 0.17.0; see [[Plugin SDK|Plugin-SDK#additions-in-v0180]].

## Opening a plugin from the command line (v0.19.0)

`typewhisper --page plugin:<id>` opens this page at that plugin (for example `plugin:com.typewhisper.openai`) and expands its settings when it is enabled; a disabled plugin is shown on the **Disabled** tab. New bundled plugin: **GitHub Copilot** ([[LLM Providers|LLM-Providers]]).

## Validate in settings panels (v0.19.2)

After **Validate**, a settings panel no longer shows every control twice (for example two API-key boxes), and a failed validation keeps its error on screen instead of reverting to "Edit the values below and click Save.".

## Changed in v0.20.0

- New bundled plugin: **GigaAM**, a local Russian transcription engine. Like other local plugins it is enabled by default; its model downloads on first use. See [[Transcription Engines|Transcription-Engines#gigaam-v0200]].
- Plugins now load and activate off the UI thread at startup, so the window no longer freezes for about a third of a second while they load. Enabling a plugin in Settings during that pass shares the same activation.
- At shutdown, a plugin that hangs no longer stops later plugins from getting time to finish: each gets a short grace period.
- Plugin settings failures are recorded in the opt-in [[local diagnostic log|Advanced-Settings#plugin-settings-failures-in-the-diagnostic-log-v0200]].
- Drop-downs with ten or more choices, including plugin settings, can be searched by typing; see [[Dictation|Dictation#languages-searchable-lists-and-ducking-v0200]].

## Related pages

- [[Transcription engines|Transcription-Engines]] — the bundled local and cloud speech-to-text engines.
- [[LLM providers|LLM-Providers]] — the bundled LLM providers for prompts, cleanup, and memory.
- [[Action, post-processing, memory & companion plugins|Other-Plugins]] — Linear, Obsidian, Script, FileMemory, OpenAiVectorMemory, and Webhook.
- [[Plugin SDK|Plugin-SDK]] — building your own plugins.
- [[Data and file paths|Data-and-File-Paths]] — where plugins and plugin data are stored.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Plugins page screenshot. |
| 2026-06-17 | Added TTS provider category row; noted manifest category values vs. host UI groupings. |
| 2026-07-27 | v0.13.0: noted atomic plugin settings/secret persistence, the save-failure message, and that a failed load no longer wipes the store. |
| 2026-09-07 | v0.13.1: documented manifest-driven locality/category badges, the settings-UI behaviour (drafts survive refresh, dropdowns match Save, Show values, isolated providers), and content-verified bundled-plugin repair. |
| 2026-09-08 | v0.13.2: noted the seven bundled plugins that now declare a minimum host version. |
| 2026-09-11 | v0.14.1: documented activation tabs, Filler Words, and the OpenAI host minimum. |
| 2026-09-13 | v0.15.1: listed the new providers and separated CLI/provider data flows from optional Sentry diagnostics. |
| 2026-10-12 | v0.17.0: settings action buttons with progress and Cancel, and the Supertonic and Meta host minimums. |
| 2026-10-19 | v0.18.0: summary of the plugin changes. |
| 2026-10-25 | v0.19.0: added --page plugin:<id> and GitHub Copilot. |
| 2026-10-30 | v0.19.1: the online plugin registry is removed; plugins ship bundled only. |
| 2026-11-07 | v0.19.2: no duplicate controls after Validate; validation errors stay visible. |
| 2026-12-09 | v0.20.0: the GigaAM plugin, plugin loading off the UI thread, shutdown grace, settings-failure diagnostics, and searchable drop-downs. |
