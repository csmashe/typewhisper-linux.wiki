# Plugin SDK

The Plugin SDK (`TypeWhisper.PluginSDK`) is the contract layer for extending TypeWhisper. A plugin is a .NET 10 class library that references the SDK, ships a `manifest.json`, and implements one or more of the capability interfaces below. The host discovers it, reads the manifest, instantiates the plugin class, and calls into it through these contracts.

For where plugins live on disk, how bundled plugins are deployed, and the known gaps, see [[Plugins]].

## Plugin lifecycle

Every plugin implements the base interface **`ITypeWhisperPlugin`** (which is `IDisposable`):

| Member | Purpose |
| --- | --- |
| `string PluginId` | Unique id, e.g. `com.example.my-plugin`. |
| `string PluginName` | Human-readable display name. |
| `string PluginVersion` | Semantic version, e.g. `1.0.0`. |
| `Task ActivateAsync(IPluginHostServices host)` | Called once after construction. Receives the host services object (below). |
| `Task DeactivateAsync()` | Called before `Dispose`. |

**Neither `ActivateAsync` nor `DeactivateAsync` may block** — kick off long-running work on a background task. `ActivateAsync` is where you capture the `IPluginHostServices` handle you'll use for storage, secrets, logging, and events.

## The manifest

The host loads plugin metadata from a **`manifest.json`** in the plugin's directory. A real example (the bundled OpenAI plugin):

```json
{
  "id": "com.typewhisper.openai",
  "name": "OpenAI / ChatGPT",
  "version": "1.2.0",
  "author": "TypeWhisper",
  "description": "OpenAI transcription, ChatGPT/OpenAI prompt processing, and text-to-speech.",
  "networkAccess": "network",
  "categories": ["transcription", "llm", "tts"],
  "assemblyName": "TypeWhisper.Plugin.OpenAi.dll",
  "pluginClass": "TypeWhisper.Plugin.OpenAi.OpenAiPlugin"
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `id` | ✔ | Unique plugin identifier. |
| `name` | ✔ | Human-readable name. |
| `version` | ✔ | Semantic version. |
| `assemblyName` | ✔ | The DLL containing the plugin type. |
| `pluginClass` | ✔ | Fully-qualified class implementing `ITypeWhisperPlugin`. |
| `author` | — | Author name. |
| `description` | — | Short description. |
| `categories` | ✔ (bundled) | Array of capability categories: `transcription`, `llm`, `tts`, `postProcessing`, `action`, `memory`, `integration`, `utility`. Used for host grouping and routing. The older singular `category` string is still read and mapped. `unknown` is a host-side fallback for external plugins and must not be declared by a bundled manifest. |
| `networkAccess` | ✔ (bundled) | `local`, `network`, `mixed`, or `userControlled` — where the plugin can send data. Drives the badge on the [[Plugins]] page. Replaces the legacy boolean `isLocal`, which is still accepted from external manifests. |
| `minHostVersion` | — | Minimum host version, or omit for any. |

Since v0.13.1 the manifest is **authoritative** for both category and locality: the host no longer infers them from the plugin's implementation, so what a plugin declares is what users see. Bundled manifests must declare `categories` and `networkAccess`. `minHostVersion` accepts SemVer and now **fails closed** — a value the host cannot parse blocks loading instead of being treated as "compatible with anything".

Declare `minHostVersion` whenever your plugin takes a dependency on SDK API newer than the oldest host you support. The bundled plugins compiled against the v0.13.2 helpers — Claude, Gemma Local, Groq, OpenAI, OpenAI-Compatible, OpenRouter, and xAI — declare `"minHostVersion": "0.13.2"`, so a 0.13.1 host lists them as incompatible instead of loading them and failing at runtime.

## Capability interfaces (roles)

A plugin class implements one or more of these roles. **A single class can fill several** — the bundled OpenAI plugin implements `ITranscriptionEnginePlugin`, `ILlmProviderPlugin`, `ITtsProviderPlugin`, and `IPluginSettingsProvider` at once.

| Interface | Role | Key members |
| --- | --- | --- |
| `ITranscriptionEnginePlugin` | Speech-to-text engine | `ProviderId`, `IsConfigured`, `TranscriptionModels`, `SelectModel`, `TranscribeAsync(wav, language, translate, prompt, ct)` |
| `ILlmProviderPlugin` | LLM for prompts/cleanup | `ProviderName`, `IsAvailable`, `SupportedModels`, `ProcessAsync(systemPrompt, userText, model, ct)`, `ProcessStreamingAsync(...)` |
| `IPostProcessorPlugin` | Text transform after transcription | `ProcessorName`, `Priority` (lower runs first), `ProcessAsync(text, context, ct)` |
| `IActionPlugin` | Action on transcribed/selected text | `ActionId`, `ActionName`, `ExecuteAsync(input, context, ct)` → `ActionResult` |
| `IMemoryStoragePlugin` | Persist/recall extracted facts | `StoreAsync`, `SearchAsync`, `GetAllAsync`, `DeleteAsync`, `ClearAllAsync`, `CountAsync` |
| `ITtsProviderPlugin` | Spoken-feedback voices | `ProviderId`, `AvailableVoices`, `SelectVoice`, `SpeakAsync(request, ct)` → playback session |

### Transcription-engine extras

`ITranscriptionEnginePlugin` has rich optional (default-implemented) members so simple engines stay small while advanced ones opt in:

- **Model management** — `SupportsModelDownload`, `IsModelDownloaded`, `DownloadModelAsync` (with `IProgress<double>`), `LoadModelAsync` (a `LoadModelAsync(modelId, IProgress<double>, ct)` overload reports provisioning progress, which the host surfaces as a downloading state), `UnloadModelAsync`, `DeleteModelAsync`.
- **Acceleration** — `SupportedAccelerationBackends`, `AccelerationStatus`, `ConfigureComputeBackendAsync("cpu"|"cuda")`. The host resolves `Auto` to `Cpu`/`NvidiaCuda` before calling. An engine that downloads its own GPU runtime opts in with `ProvisionsCudaRuntimeOnDemand = true`, reports readiness via `IsCudaRuntimeProvisioned`, and fetches the missing libraries in `EnsureCudaRuntimeReadyAsync(progress, ct)`; for an explicit CUDA load on such an engine the host skips its system-CUDA preflight and lets the engine provision and fall back itself. See [[GPU & CUDA|GPU-and-CUDA]].
- **Streaming** — set `SupportsStreaming = true` and implement `StartStreamingAsync(...)` returning an `IStreamingSession`; the host feeds it PCM16 audio for real-time partials. See [[Transcription engines|Transcription-Engines]].
- **Translation** — `SupportsTranslation`, `SupportedLanguages`.

## Host services

`ActivateAsync` receives **`IPluginHostServices`** — the plugin's window into the app:

| Member | Purpose |
| --- | --- |
| `PluginDataDirectory` / `PluginAssetDirectory` | Where to write config vs. large model/runtime assets (the asset dir may be redirected to a user-chosen drive). |
| `StoreSecretAsync` / `LoadSecretAsync` / `DeleteSecretAsync` | Per-plugin secret storage via the platform secret store (use this for API keys). |
| `GetSetting<T>` / `SetSetting<T>` | Per-plugin JSON-serialized settings. |
| `Localization` | The plugin's `IPluginLocalization` (see below). |
| `EventBus` | Publish/subscribe `IPluginEventBus`. |
| `ActiveAppProcessName` / `ActiveAppName` | The focused app (for context-aware behavior). |
| `AvailableProfileNames` | The dictation [[Profiles]]. |
| `Log(level, message)` | Logs through the host (surfaces in the [[About]] Error Log / app logs). |
| `NotifyCapabilitiesChanged()` | Tell the host to rebuild capability indices and refresh the UI (e.g. after fetching new models). |
| `SetStreamingDisplayActive(bool)` | Suppress the host overlay while the plugin renders its own streaming UI. |

> **Use `StoreSecretAsync` for API keys, not `SetSetting`** — secrets go to the platform secret store, settings to plain JSON. The `secret:` key namespace is reserved: the generic setting accessors reject it, so a secret can only be written through the secret API. A value that cannot be authenticated is returned as `null`, never as raw ciphertext.

### Event bus guarantees

Since v0.13.1 `IPluginEventBus` delivery is specified rather than best-effort. Per subscription, events are delivered **in order** and **non-reentrantly** — a handler is never re-entered while it is still running — and pending **non-terminal coalescible** events use latest-wins replacement, so a burst of superseded updates collapses instead of queuing. The previous contract documented ordering it did not actually provide.

Note the limit of coalescing: non-coalescible events and terminal frames are always retained, so a subscriber that is slow enough can still accumulate a backlog. Keep handlers cheap and hand long work to a background task.

### Assets, downloads, and the CUDA cache

- `PluginAssetDirectory` is honoured for **shared CUDA libraries** too. They used to be written to the default root regardless of the asset location you were given, so a user who moved large assets to another drive still had them land on the system disk.
- Downloads **fail closed**. A download that cannot be verified is rejected rather than published, and a non-resumable transfer can no longer publish a silently truncated file as if it were complete.
- **Effective selection identifiers** — the engine and LLM-provider ids the host persists — must match `[A-Za-z0-9._-]+`. Characters that would break the host's stored identifier are rejected at the boundary instead of corrupting saved settings. This applies to the selection id only; provider **model** ids are embedded as `plugin:<selection-id>:<model-id>` and are not subject to that grammar.

## Optional capability interfaces

Implement these alongside a role to opt into extra host integration:

| Interface | What it adds |
| --- | --- |
| `IPluginSettingsProvider` | A host-rendered settings UI (see below). |
| `IPluginCollectionSettingsProvider` | An ordered, user-editable list (e.g. custom prompts, word replacements) the host edits in the settings UI. |
| `IModelCatalogProvider` | For providers whose model list is fetched at runtime from a remote endpoint (e.g. an OpenAI-compatible server) and can change. |
| `IStreamingSession` | An active real-time streaming session (e.g. a WebSocket) created by `StartStreamingAsync`. |
| `IPluginDataLocationAware` | Receive your on-disk data directory *before* `ActivateAsync`. |
| `IPluginSettingsActivity` | Report progress/status messages into your settings view. Since v0.17.0 the host shows them as a progress bar with **Cancel** while a settings action runs. |
| `IPluginSettingsActions` | Command buttons in your settings view, such as Download or Remove (v0.17.0). |
| `IAdditionalLlmProvidersProvider` / `IAdditionalTranscriptionEnginesProvider` | Expose multiple provider/engine roles from one plugin (e.g. extra OpenAI-compatible endpoints as their own providers). |

### Settings UI

Implement **`IPluginSettingsProvider`** and the host renders a generic settings panel from your definitions — no UI code required. Values are stored and retrieved as strings; you parse them.

```csharp
IReadOnlyList<PluginSettingDefinition> GetSettingDefinitions();
Task<string?> GetSettingValueAsync(string key, CancellationToken ct = default);
Task SetSettingValueAsync(string key, string? value, CancellationToken ct = default);
Task<PluginSettingsValidationResult?> ValidateAsync(CancellationToken ct = default); // optional
```

Each `PluginSettingDefinition` has a `Key`, `Label`, optional `Placeholder`/`Description`/`Options`, an `IsSecret` flag, and a `Kind`:

| `PluginSettingKind` | Rendered as |
| --- | --- |
| `Auto` | Inferred from the other properties |
| `Text` | Single-line text field |
| `Secret` | Masked field, stored securely |
| `Dropdown` | Picker from `Options` (`PluginSettingOption(value, label)`) |
| `Boolean` | Toggle |
| `Multiline` | Text area |

`ValidateAsync` lets you run a connectivity or key-format check and return a `PluginSettingsValidationResult(isSuccess, message)` the host shows inline (e.g. the "Test" button on cloud providers).

## Localization

Plugins localize their own UI. `IPluginLocalization` (from `host.Localization`) loads flat key-value JSON from a **`Localization/<lang>.json`** subdirectory (`en.json`, `de.json`, `es.json`, `ru.json`, …):

```json
{
  "Manifest.Name": "OpenAI / ChatGPT",
  "Manifest.Description": "OpenAI transcription, ChatGPT prompt processing, and TTS.",
  "Settings.ApiKey": "API Key",
  "Settings.Test": "Test"
}
```

`GetString(key)` (and `GetString(key, args)`) returns the string for the current language, **falling back to English, then to the key itself**. The host renders your setting definitions through this layer, so the same definitions display localized labels. `Manifest.Name` / `Manifest.Description` localize the plugin's name and description in the [[Plugins]] list. The `loc.L(key)` / `loc.L(key, args)` extension helpers wrap `GetString` with a null-safe fallback so plugin code can resolve strings even before a catalog is attached.

Implement the optional **`IPluginLocalizationAware`** interface (a single `SetLocalization(IPluginLocalization)` method) to receive the catalog **at load time, before — and independent of — activation**. This is what lets a *disabled* plugin's settings panel render localized labels instead of raw keys like `Settings.ApiKey`; without it, localization would only be available after activation, which only happens for enabled plugins. When the user switches [[interface language|General-Settings]], the host re-resolves these definitions, so plugin settings follow the rest of the app.

## Built-in helpers

For OpenAI-compatible providers, the SDK ships shared helpers so you don't reimplement request shaping and error handling:

| Helper | Use |
| --- | --- |
| `OpenAiChatHelper` | OpenAI-compatible chat-completion calls (for `ILlmProviderPlugin`). Since v0.13.2 the `OpenAiChatRequestOptions` overloads add provider-specific `AdditionalBodyFields`, a scaled output-token budget, `<think>` stripping, and truncation rejection; a field that collides with one the helper writes (`model`, `messages`, `stream`, `temperature`, `reasoning_effort`, the output cap) throws `ArgumentException`. The older overloads are unchanged. |
| `LlmOutputTokenBudget` | Output cap scaled to the prompt, 2048 to 4096 tokens, with a reasoning reserve and `FitToContext` for local runners with a known context window (v0.13.2). |
| `LlmResponseTruncationGuard` | Throws `PluginRequestException` for token-limit finish reasons (OpenAI `length`, Anthropic `max_tokens`) and Responses API `incomplete` statuses, so a cut-off reply is never returned as complete (v0.13.2). |
| `PluginRequestException` | An `InvalidOperationException` carrying a `PluginRequestFailureKind` (`OutputTruncated`, `OutputIncomplete`, and the transport kinds) and an `IsTransient` flag; the host shows its message to the user verbatim (v0.13.2). |
| `OpenAiTranscriptionHelper` | Whisper-compatible audio transcription calls (for `ITranscriptionEnginePlugin`). Since v0.15.2 an overload takes an `endpointOverride` and `requestHeaders` (Azure deployment routes, `api-key` headers); the source `language` field is sent on transcription requests only, never on translations. |
| `OpenAiApiHelper` | Shared HTTP send + error handling for the above. |

## Key model types

| Type | Used by |
| --- | --- |
| `PluginManifest` | The parsed `manifest.json`. |
| `PluginModelInfo(Id, DisplayName)` | A model in `TranscriptionModels` / `SupportedModels`; carries `SizeDescription`, `EstimatedSizeMB`, `IsRecommended`, `LanguageCount`. |
| `PluginTranscriptionResult(Text, DetectedLanguage, DurationSeconds, NoSpeechProbability?)` | Returned by `TranscribeAsync`; optional `Segments` (timed `PluginTranscriptionSegment`s) for SRT/VTT. Since v0.13.2 a segment can carry its own `NoSpeechProbability`, which the host uses to trim a trailing hallucinated segment; the positional constructor is unchanged. |
| `ActionContext(AppName, ProcessName, Url, Language, OriginalText)` | Passed to `IActionPlugin.ExecuteAsync`. |
| `ActionResult(Success, Message?, Url?, Icon?, DisplayDuration)` | Returned by an action. |
| `PostProcessingContext` | `SourceLanguage`, `ActiveAppName`, `ActiveAppProcessName`, `ProfileName`, `AudioDurationSeconds`. |
| `PluginVoiceInfo` / `TtsSpeakRequest` | TTS voices and speak requests. |
| `PluginEvent` | Base type for events published on the `IPluginEventBus` (in `Models/PluginEvents.cs`). |

## Minimal example

A complete post-processor plugin that upper-cases transcribed text:

```csharp
using TypeWhisper.PluginSDK;
using TypeWhisper.PluginSDK.Models;

public sealed class UpperCasePlugin : ITypeWhisperPlugin, IPostProcessorPlugin
{
    public string PluginId => "com.example.uppercase";
    public string PluginName => "Upper Case";
    public string PluginVersion => "1.0.0";

    public string ProcessorName => "Upper Case";
    public int Priority => 100; // lower runs first

    public Task ActivateAsync(IPluginHostServices host) => Task.CompletedTask;
    public Task DeactivateAsync() => Task.CompletedTask;
    public void Dispose() { }

    public Task<string> ProcessAsync(string text, PostProcessingContext context, CancellationToken ct)
        => Task.FromResult(text.ToUpperInvariant());
}
```

with a `manifest.json` beside the built DLL:

```json
{
  "id": "com.example.uppercase",
  "name": "Upper Case",
  "version": "1.0.0",
  "category": "utility",
  "assemblyName": "MyPlugin.dll",
  "pluginClass": "MyPlugin.UpperCasePlugin"
}
```

## Project layout and deployment

- A plugin is a .NET 10 class library referencing `TypeWhisper.PluginSDK`, with `manifest.json` (and any `Localization/*.json`) marked as content copied to output.
- The build/publish output — the DLL, its dependencies, `manifest.json`, and `Localization/` — is what the host loads. Bundled plugin sources live under `plugins/`; release builds run `scripts/deploy-linux-plugins.sh` to publish and stage them.
- At runtime, plugins are loaded from the user plugin directory (`~/.local/share/TypeWhisper/Plugins/` on typical setups). See [[Plugins]] and [[Data and file paths|Data-and-File-Paths]].

## Ordered language hints and dictionary budgets (v0.14.1)

`ITranscriptionEngineRole` adds `SupportsLanguageHints` and the ordered-hint methods `TranscribeWithLanguageHintsAsync`, `StartStreamingWithLanguageHintsAsync`, and `TranscribeStreamingWithLanguageHintsAsync`. Default implementations call the existing single-language methods with the first nonblank hint. Advertise native multi-hint support only when the provider consumes the complete ordered list.

`DictionaryTermsBudget` describes count, per-term character/word, and total-character limits. `PluginDictionaryTerms` normalizes, clips, and formats terms to those limits. `ITranscriptionEngineRole.DictionaryTermsBudget` defaults to null, which allows the host's default budget policy. The SDK's default prompt budget is 600 characters.

A plugin referencing these new SDK types needs a compatible host. The bundled OpenAI manifest now requires **0.14.1**. Existing interface implementations retain their default single-language behavior.

## Additions in v0.15.1

- `ITranscriptionEngineRole.StartStreamingWithLanguageHintsAndPromptAsync` accepts ordered language hints and provider prompt context. Its default implementation delegates to the existing language-hint streaming method.
- `IStreamingSessionHealth.Fault` optionally exposes a thread-safe session fault, including failures that arrive after finalization returns.
- `ProcessOneShotOptions` gains `MaximumStandardOutputBytes`, `MaximumStandardErrorBytes`, and `ClearInheritedEnvironment`. Output ceilings report `ProcessRunStatus.OutputLimitExceeded` and `ProcessOutputStatus.Truncated`.
- The shared HTTP helpers classify provider failures and carry retry hints. Host LLM retries are bounded and apply only to eligible transient failures; an explicit non-transient classification must be preserved.

Plugins using these new members should declare a suitable `minHostVersion` for the host they target.

## Additions in v0.15.2

- `OpenAiTranscriptionHelper.TranscribeAsync` gains an overload with `endpointOverride` and `requestHeaders`. The previous signature stays as a forwarder, so plugins built against the older SDK keep loading.
- `OpenAiChatRequestOptions` gains `RequestUri` and `RequestHeaders`. The chat helper reads typed content arrays, treats a reasoning-only reply as a failure instead of an empty answer, and retries once with the other output-token parameter name when a server rejects `max_tokens` or `max_completion_tokens`.
- The OpenAI realtime WebSocket session and the Responses client live in `plugins/Shared/OpenAi` (file-linked, namespace `TypeWhisper.Plugins.Shared.OpenAi`) with a configurable endpoint, headers and protocol, and the realtime session implements `IStreamingSessionHealth`.

## Additions in v0.16.1

- `PluginModelInfo.SupportsTranslation` (`bool?`, init-only, default `null`) lets a catalog entry declare whether the model translates, so the host can refuse a translate task without selecting or loading the model. `null` keeps the engine-wide `SupportsTranslation`. The bundled whisper.cpp plugin sets it and declares `minHostVersion` 0.16.1.
- `OpenAiTranscriptionHelper` parses `verbose_json` leniently: only `text` is required, numeric strings are accepted in invariant culture, and invalid optional fields fall back to defaults.

## Additions in v0.17.0

All additions are optional; plugins built against the previous SDK keep loading.

- **`IPluginSettingsActions`**: `GetSettingsActions()` returns `PluginSettingsAction` entries (label, description, enabled state, optional confirmation message) and `ExecuteSettingsActionAsync(id, ct)` runs one. The Plugins page renders them as buttons, confirms inline when the action has a confirmation message, runs one action per plugin without the validation time limit, and cancels the token when the plugin is disabled or replaced. Report progress through `IPluginSettingsActivity`. Supertonic uses it for Download and Remove model files.
- **`IPluginHostServices.LocalModelIdleTimeout`** (`TimeSpan?`, default `null` = keep loaded): how long a local model may stay idle before your plugin releases it. A released model must load again on its next use, so its role stays available. The setting can change at any time, so read it each time. The Linux host maps it from **Auto-unload idle models**.
- **`ITranscriptionEngineRole.SupportsStructuredDictionaryTerms`** (default `false`) and **`PluginTranscriptionPrompt`**: an engine that opts in receives a versioned envelope in the existing `prompt` argument, keeping the caller's prompt text apart from the dictionary terms, on dictation, live preview, streaming sessions, retry, file transcription and the API. `PluginTranscriptionPrompt.Parse(prompt)` also accepts plain text; a malformed envelope throws `FormatException`; `ToPlainText()` gives the legacy comma-joined form. Your `DictionaryTermsBudget` is applied to the terms before encoding. Meta opts in.
- The bundled **Supertonic TTS** and **Meta** plugins declare `minHostVersion` 0.17.0.

## Additions in v0.18.0

All additions are optional; plugins built against the previous SDK keep loading.

- **`IStreamingSessionFinalizeTimeout.FinalizeTimeout`** (`TimeSpan`): for a streaming session whose provider confirms the transcript only after the end of audio. The host waits up to this long for `FinalizeAsync` when finalizing a dictation, clamped between its 2-second default and 30 seconds. Cancel and cleanup keep their own timeouts. Gemini asks for 15 seconds.
- **`IWebSocketCloseAwareAdapter.HandleClose(status, description)`**: for `WebSocketSessionPump` adapters whose protocol can end with a close frame. When the server closes while a required terminal signal is missing, a result carrying `WebSocketSessionSignal.Terminal` completes the session, a fault fails it, and anything else keeps the pump's default fault. A close that interrupts a fragmented message never completes. Meta uses it for speaker-labelled sessions.
- **`PluginCollectionDefinition.IsSearchable`** (default `false`): shows a search box above the collection that hides rows whose visible text does not match. Hidden, secret and boolean fields are not searched, and Save still sends every item. File Memory uses it.
- `WebSocketTerminalPolicy.None` no longer has an in-tree user but stays available.
- The host now creates `PluginDataDirectory` as `0700` whatever the umask. Existing folders keep their mode.
- Running a settings action keeps unsaved collection edits; before, the row reloaded from disk and dropped them.
- **`minHostVersion`:** the bundled Gemini, Meta and File Memory plugins need 0.18.0 for the interfaces above. OpenAI, ElevenLabs, AssemblyAI, Gladia, Speechmatics and Cloudflare ASR need 0.17.0 for `PluginTranscriptionPrompt`.

## Additions in v0.19.0

- `IPluginCollectionItemTester` with `PluginCollectionDefinition.Templates` and `ItemTest` (`PluginCollectionTemplate`, `PluginCollectionItemTest`, `PluginCollectionItemTestResult`): a settings collection can offer templates and a draft test run.
- `ILlmProviderEndpoint.LlmEndpoint` and `Helpers.LoopbackEndpoint.IsLoopback`: an LLM role reports its endpoint so the host can recognize a server on this machine (`localhost` or a loopback IP literal, never resolved).
- `TranscriptionAccelerationBackend.Vulkan`, `TranscriptionAccelerationPreference.Vulkan` and `VulkanAvailability`.
- `LlmResponseTruncationGuard` also treats Mistral's `model_length` finish reason as truncation.
- `PluginSettingOption` and `PluginCollectionTemplate` `ToString()` return their label, so screen readers announce it instead of the type name. Binary compatible; no host floor.
- `minHostVersion`: every bundled plugin declares 0.19.0. A plugin references the SDK assembly version it was built against, and an older host can't load it, so set `minHostVersion` to at least the release whose SDK you build with, not only the release that added the members you use.

## Additions in v0.20.0

All additions are default-implemented interface members; plugins built against the previous SDK keep loading.

- **`ITranscriptionEngineRole.SupportsStreamingForPrompt(string? prompt)`** (default: `SupportsStreaming`): whether a streaming session opened with this dictation prompt keeps everything in it, so the stream may supply the final text. The host asks at recording start, only when `SupportsStreaming` is true.
- **`ITranscriptionEngineRole.SupportsStreamingPreviewForPrompt(string? prompt)`** (default `false`): whether the host may still stream a dictation whose prompt `SupportsStreamingForPrompt` rejects, for live preview only. The host then opens the stream without the prompt, closes it without finals at stop, and transcribes the complete recording with the prompt for the final text. With `false`, such a dictation gets no streaming session. ElevenLabs and AssemblyAI use the pair so dictionary terms reach the final text.
- **`ITranscriptionEngineRole.SupportsHostRetry`** (default `true`): whether the host may send a whole batch transcription again after a transient failure (rate limit, server error, network error). Return `false` when the engine creates a remote job and polls it, since a replay would create and bill a second job. AssemblyAI, Gladia, Soniox, Speechmatics and Google Cloud STT return `false`.
- **`ITranscriptionEngineRole.SupportsHostSplitting`** (default `true`): whether the host may split a recording the provider rejected as too large (HTTP 413), transcribe the chunks separately and join their text. Return `false` while the output depends on the whole recording, for example speaker labels each request numbers afresh. AssemblyAI, Meta and Microsoft AI return `false` while speaker labels are on.
- **`ILlmProviderRole.ResolveSavedModelId(string modelId)`** (default `null`): the `SupportedModels` entry a saved model ID now names, for a provider whose list replaced aliases or retired models; `null` when nothing listed matches. The host uses it for the saved default, spoken-command and prompt-action models. Voxtral implements it.
- The host retries transient failures and honours a `Retry-After` of up to 10 seconds; a longer one fails at once. This applies to transcription and LLM requests.
- Plugin settings failures (building the card, reading or saving settings, validation, catalog refresh, settings actions, collection item tests, boundary timeouts) are recorded in the opt-in diagnostic log as the plugin id, a fixed stage and action name and the outcome, never messages or setting keys.
- Plugin discovery and `ActivateAsync` now run on the thread pool during startup instead of the UI thread. Don't assume `ActivateAsync` runs on the UI thread; a `NotifyCapabilitiesChanged()` raised during the startup pass is applied once after it.

## Related pages

- [[Plugins]] — plugin categories, loading, deployment, and known gaps.
- [[Transcription engines|Transcription-Engines]], [[LLM providers|LLM-Providers]], [[Other plugins|Other-Plugins]] — the bundled plugins built on these contracts.
- [[Contributing]] — building and contributing to the project.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Expanded: lifecycle, manifest, capability and optional interfaces, host services, settings UI, localization, helpers, model types, and a minimal example. |
| 2026-06-17 | Corrected events base type name to `PluginEvent` (singular). |
| 2026-06-19 | v0.9.0: documented `IPluginLocalizationAware` (load-time catalog injection) and the `loc.L(...)` helpers; added `es.json` to the localization example. |
| 2026-06-23 | v0.10.0: documented the on-demand CUDA provisioning members (`ProvisionsCudaRuntimeOnDemand`, `IsCudaRuntimeProvisioned`, `EnsureCudaRuntimeReadyAsync`) and the progress-reporting `LoadModelAsync` overload. |
| 2026-09-07 | v0.13.1: documented the full `categories` value set and `networkAccess`, both authoritative and required for bundled plugins, and `minHostVersion` failing closed; added per-subscription event-bus ordering/non-reentrancy and coalescing (with its limits), the reserved `secret:` namespace, asset-root-aware CUDA libraries, fail-closed downloads, and the selection-identifier grammar. |
| 2026-09-08 | v0.13.2: documented the `OpenAiChatRequestOptions` overloads and their reserved-field rule, `LlmOutputTokenBudget`, `LlmResponseTruncationGuard`, `PluginRequestException`, per-segment `NoSpeechProbability`, and the `minHostVersion: 0.13.2` declared by the seven plugins built on the new API. |
| 2026-09-11 | v0.14.1: documented the language-hint methods, term-budget helpers, and OpenAI host compatibility. |
| 2026-09-13 | v0.15.1: documented streaming prompt context, session health, process-output limits, and failure classification. |
| 2026-09-17 | v0.15.2: documented the transcription-helper endpoint/header overload, chat request URI/headers, the output-token retry, and the shared OpenAI realtime/Responses code. |
| 2026-10-07 | v0.16.1: documented `PluginModelInfo.SupportsTranslation` and the lenient transcription-response parser. |
| 2026-10-12 | v0.17.0: documented `IPluginSettingsActions`, host progress for `IPluginSettingsActivity`, `LocalModelIdleTimeout` and its older-host fallback, and structured dictionary terms. |
| 2026-10-19 | v0.18.0: IStreamingSessionFinalizeTimeout, IWebSocketCloseAwareAdapter, PluginCollectionDefinition.IsSearchable, owner-only plugin data folders, and the new minHostVersion floors. |
| 2026-10-25 | v0.19.0: documented the collection templates and tester, LLM endpoint locality and Vulkan members. |
| 2026-12-09 | v0.20.0: SupportsStreamingForPrompt, SupportsStreamingPreviewForPrompt, SupportsHostRetry, SupportsHostSplitting, ILlmProviderRole.ResolveSavedModelId, the Retry-After rule, settings-failure diagnostics and off-UI-thread activation. |
