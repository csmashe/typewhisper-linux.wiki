# LLM Providers

LLM providers power prompt-based text processing, transcription cleanup, and memory extraction. TypeWhisper for Linux bundles several providers. Those with streaming support expose a **Stream responses** toggle (on by default) for token-by-token output in the dictation overlay and prompt palette. Authenticated CLIs return a completed result.

![The LLM Providers section of the Plugins page: Cerebras, Claude, Cohere, Fireworks, Gemma 4 (Local), Google Gemini, and more](images/plugins-llm-providers.png)

## Bundled providers

| Provider | Notes |
| --- | --- |
| `Claude` | Cloud provider. **Validate** loads the models your account offers (v0.16.1). |
| `OpenAi` | Cloud provider. |
| `OpenAiCompatible` | Route for a local or LAN OpenAI-compatible server (for example Ollama). Since v0.13.2 each endpoint and additional profile has a **Thinking Mode** setting for reasoning models. |
| `OpenRouter` | Cloud provider. |
| `Gemini` | Cloud provider for Gemini/Gemma text processing; also supports transcription. |
| `Meta` | Muse Spark cloud LLMs with configurable reasoning effort. |
| `AuthenticatedCli` | Signed-in Codex, Claude Code, and OpenCode CLIs; see setup below. |
| `GemmaLocal` | Local option. |
| `Groq` | Cloud provider. Qwen models are asked to hide their reasoning (v0.13.2). Default model GPT-OSS 120B since v0.20.0. |
| `Cerebras` | Cloud provider. **Validate** loads your account's models (since v0.18.0). |
| `Cohere` | Cloud provider. |
| `Fireworks` | Cloud provider. **Validate** loads your account's chat models (since v0.18.0). |
| `Xai` | Cloud provider. |

The streaming toggle applies to providers that support streamed output. It does not turn a batch-only CLI invocation into a live response.

## Local and LAN options

- **`OpenAiCompatible`** is the route for a local or LAN OpenAI-compatible server, such as [Ollama](https://ollama.com/). This lets the cleanup and prompt pipeline run against a model you host yourself.
- **`GemmaLocal`** runs Google Gemma 4 locally on the CPU with llama.cpp, no server needed. See [[Gemma 4 (Local)|LLM-Providers#gemma-4-local-v0170]] below.

![The OpenAI Compatible provider settings: Base URL, optional API key, fetched transcription and LLM model dropdowns, and the Stream responses toggle](images/plugins-openai-compatible.png)

## Reliability of streamed replies (v0.13.1)

An LLM reply that arrives as a stream is only accepted when the provider actually says it finished. A stream that ends early — a dropped connection, a truncated response — is treated as a **failure** rather than being committed as if it were the complete answer, so a half-written cleanup or prompt result does not land in your document looking finished.

Providers going through the shared OpenAI-compatible chat helper already behaved this way in v0.13.0. What v0.13.1 adds is the same guarantee for the readers that had their own parsing — Claude, xAI, and ChatGPT — and one shared SSE decoder with per-provider terminal-event rules, so the rule is now uniform instead of per-implementation.

Related per-provider fixes in the same release:

- **ChatGPT** serializes OAuth token refresh, so two concurrent requests can no longer race each other into a failed re-authentication.
- **Gemma Local** uses the model the host asked for instead of whichever one it had loaded, and no longer forces its output back into the input language when you asked for a translation.
- **OpenAI-Compatible** normalizes saved model selections against each server's own catalog (a model from a previously configured server no longer sticks around as an invalid selection), persists repaired profile IDs, and lets you clear a profile's API key — previously an entered key could not be removed, only replaced.

## Catalogs and request settings (v0.14.1)

**OpenAI** discovers language and audio models in API-key mode and keeps saved/default selections when catalog refresh fails. ChatGPT login continues to load the models available to the account for prompt processing; transcription and TTS still require an API key.

**Gemini** key validation discovers compatible Gemini and Gemma chat models. Built-in Gemini aliases remain available as a fallback. Reasoning controls are sent only for models that support them.

**OpenAI-Compatible** endpoints expose an **LLM Request Timeout** setting. Configure it per endpoint to allow longer responses from slower servers; the settings editor displays and validates the supported range.

## Authenticated CLIs (v0.15.1)

The **Authenticated CLIs** plugin uses provider tools installed on your machine. It is separate from TypeWhisper's own `typewhisper-cli` API client.

1. Install and sign in to the provider CLI from a terminal using its own instructions.
2. Enable **Authenticated CLIs** in **Plugins** and run **Validate**.
3. If multiple installations are detected, select the one to use. Resolve any missing installation, unsupported capabilities, or signed-out status shown by the plugin.
4. Select **Codex CLI**, **Claude Code CLI**, or **OpenCode Zen** as the LLM provider for your prompt action or default text processing.

No API key is entered in TypeWhisper for these providers. The plugin checks the executable, supported controls, and login status before sending requests. Requests run non-interactively with tools disabled and return structured text; these CLIs are not bundled with TypeWhisper.

Since v0.19.1 the Codex provider needs **Codex 0.147 or later**; an older install shows the unsupported-version status. If a CLI rejects TypeWhisper's settings, the plugin says so and asks you to update TypeWhisper or use an older CLI release. OpenCode logins are recognized under both its current "OpenCode" name and the older "OpenCode Zen".

Codex and Claude Code use their provider-default model. OpenCode lists only models in its currently verified fully free Zen catalog and offers a preferred-model setting. Offers can change; a model that is no longer verified as free is refused. Some free models may allow training on prompts and replies, so check the selected model's terms before sending sensitive text. Running a CLI locally does **not** mean its LLM processing stays local.

## Meta (v0.15.1)

Enable **Meta**, enter its API key, and use **Validate** to refresh the model catalog. Choose a Muse Spark model and a **Reasoning Effort** setting for prompt processing. The same plugin also offers Muse Voice transcription; see [[Transcription Engines|Transcription-Engines]].

## Provider selection and retries (v0.15.1)

An explicitly selected provider is required. If it is missing, disabled, signed out, or unconfigured, TypeWhisper names the unavailable provider instead of choosing a different one. Correct the provider's settings or explicitly select another provider. Required prompt actions fail; optional Medium/High cleanup can still return the Light result.

Transient network, timeout, rate-limit, and server errors can be retried up to twice, with provider-suggested delays capped at five seconds (since v0.20.0: a `Retry-After` of up to 10 seconds is honoured, and a longer one reports the error at once). Once streamed output begins, it is not restarted. Before output begins, eligible stream failures can use a batch compatibility attempt; authentication, permission, configuration, and explicitly non-retryable server errors do not trigger that fallback.

## Claude model discovery (v0.16.1)

The Claude plugin's built-in model list started with `claude-sonnet-4-20250514`, which Anthropic has retired, and any request that did not name a model used it. The built-in list is now **Claude Sonnet 5**, **Opus 5**, **Sonnet 4.6** and **Haiku 4.5**, and requests without a model use Sonnet 5.

Press **Validate** in the Claude settings to load the models your account offers, with Anthropic's display names. Sonnet 5 goes first when the account has it; otherwise the account's order is kept. If the refresh fails part-way or the catalog looks wrong, nothing is replaced and the saved list stays as it was. Changing the API key clears the saved list. A rejected key says "Anthropic rejected this API key"; other failures say why and that the saved list is unchanged. A request for a model that has since been retired tells you to validate again and pick an available model.

Replies are read more strictly: thinking blocks are skipped, tool use, unfinished turns and replies with no visible text are reported as errors, and streamed replies that stop for a refusal, tool use or a pause are rejected.

## CLI profiles for authenticated CLIs (v0.18.0)

The **Authenticated CLIs** plugin has a **CLI profiles** list for further sessions of the same CLIs, for example a second account. Each profile has:

- a **name**, which is also the LLM provider's name;
- a **CLI** (Codex, Claude Code or OpenCode) and an **installation** (Automatic or one found on `PATH`);
- an optional **session directory**, one `NAME=VALUE` line: `CODEX_HOME` for Codex, `CLAUDE_CONFIG_DIR` for Claude Code, `XDG_DATA_HOME` for OpenCode. The value must be an existing absolute directory, and other variables are refused.

Each profile shows up as its own LLM provider with a stable ID, so renaming it keeps prompt actions working. Status, refresh and the OpenCode free-model list are kept per profile. Changing a profile's CLI, installation or session directory clears its status, and a request already running under the old settings is refused. If a profile's session directory goes missing, nothing is launched and the status says so. You can have up to 32 profiles. The built-in **Codex CLI**, **Claude Code CLI** and **OpenCode Zen** providers are unchanged. Codex and Claude profiles use the provider's default model, like the built-ins.

## Cerebras and Fireworks model discovery (v0.18.0)

**Validate** now loads the models your key can use and saves the list with that key, so another key sees the default list and switching back restores it. If loading fails, the saved list is kept and Validate says why. Both have a **Temperature** setting: the provider default, or a custom value from 0 to 2 (default 0.1, the value sent before).

- **Cerebras:** the default model `llama-4-scout-17b-16e-instruct` no longer exists. The defaults are now `gpt-oss-120b` and `qwen-3.8-27b`.
- **Fireworks:** requests used to go to Fireworks's control-plane URL, where every chat request failed and Validate always reported an invalid key. They now go to `/inference/v1/`. The defaults are `accounts/fireworks/models/gpt-oss-120b` and `glm-5p3-flash`, and only chat models are listed.

## GitHub Copilot (v0.19.0)

The **GitHub Copilot** plugin uses your Copilot subscription for prompts and cleanup. **Download Copilot runtime** fetches about 51 MB once (verified, kept in the plugin folder). Sign in with `npx -y @github/copilot` and `/login` (a `gh` login alone is not enough), then **Refresh accounts**. Since v0.19.1 the runtime cannot see your `gh` CLI login, which used to make the account list fail to load. Choose a default account and add profiles, each bound to one account with no fallback. **Remove runtime** keeps the sign-in.

Since v0.19.2 chat requests work with every model the account has enabled; before, they failed with "The model … is not available to this account". The session starts on the requested model, and the model is still checked against the bound account before any text is sent.

## ChatGPT sign-in (v0.19.0)

The OpenAI plugin's **Sign in with ChatGPT** uses OpenAI's token-sharing flow. Models are discovered and filtered by your ChatGPT plan, and plan limits or unsupported features get a clear message. Transcription and text-to-speech still need an API key. Sign in again after updating.

## Mistral text processing (v0.19.0)

The Voxtral plugin adds Mistral chat models for prompts and cleanup, with an account model catalog separate from the transcription models and the same API key.

## OpenRouter catalog refresh (v0.19.0)

**Refresh** loads OpenRouter's LLM and transcription models. Opening a settings panel no longer fetches catalogs or saves settings.

## Default LLM (v0.19.0)

See [[Prompts & AI Actions|Prompts]] for **Default LLM (cleanup and prompts)**. A local OpenAI-compatible server can also suggest [[Dictionary]] aliases.

## OpenCode without a credential (v0.19.2)

With no saved OpenCode credential, the OpenCode Zen provider said "Login status cannot be checked safely". It now says there is no saved OpenCode Zen credential and that keyless free use doesn't accept TypeWhisper's tool-free requests (OpenCode's free tier refuses requests that deny every tool, which TypeWhisper needs for isolation). Save a credential with `opencode auth login` to use it.

## Gemma 4 model download (v0.19.3)

Choosing a Gemma 4 model that wasn't downloaded yet and clicking **Save** failed with "Settings could not be saved": Save waited for the multi-gigabyte download, hit the host's 5-second limit for settings calls, and left a partial file. **Save** now only records the model you picked. Click **Download and load model** to download (or resume) the selected model, verify it and load it; it shows progress and can be cancelled, and a cancelled download resumes next time. A model that is already downloaded still loads on first use after Save.

## Groq default models (v0.20.0)

Groq retired Llama 3.3 70B, Llama 3.1 8B and Kimi K2 for free and developer accounts, but they were still the Groq fallback list, and Llama 3.3 70B was the default cleanup model. The fallback list is now **GPT-OSS 120B** (default), **GPT-OSS 20B** and **Qwen 3.8 27B**, and GPT-OSS 120B is put first in a fetched list. A saved model the current list no longer offers falls back to the default but stays saved, so it applies again once a list offers it. The fetched list reloads in the background once it is a day old (at activation, after a key change, and on LLM requests); **Validate** still refetches it. A refresh that returns no usable models keeps the current list.

## Mistral models and reasoning effort (v0.20.0)

The Voxtral plugin's Mistral text models start from the current lineup: **Mistral Small 4** (default), **Mistral Medium 3.5**, **Mistral Large 4** and **Ministral 3 14B**, **8B** and **3B**. Validating the key groups Mistral's aliases into one entry per model, leaves out code-completion, Labs, audio and speech models, and hides retired models whose successor is listed. Prompt actions and saved selections that name an alias or a retired model are sent to the listed model. Mistral error replies are reduced to their message.

The new **Reasoning effort** setting is **Fastest (recommended)**, each model's quickest level (low for Large 4, off for Small 4 and Medium 3.5), or **High**, which thinks longer. Models without documented levels get no reasoning parameter.

When a provider now lists a saved model under another ID, the saved **Default LLM**, spoken-command and prompt-action selections still resolve to it. The default and spoken-command selections are rewritten to the listed ID; the prompt editor shows a renamed override as its model without changing the saved action.

## Related pages

- [[Prompts]] — prompt actions, provider overrides, and the prompt palette that LLM providers drive.
- [[Text cleanup|Text-Cleanup]] — the Medium/High cleanup levels route through the configured LLM provider.
- [[Memory]] — long-term memory extraction depends on a configured LLM provider.


## Truncated replies and reasoning output (v0.13.2)

**A reply cut off at the provider's output limit is rejected.** Every request used a fixed 2048-token output cap and accepted whatever came back, so a long prompt action could paste a cut-off rewrite as though it were finished. The cap now scales with the prompt, from 2048 up to 4096 tokens, and a reply that stopped at the limit — an OpenAI-style `length` finish reason, an Anthropic `max_tokens` stop reason, or a Responses API `incomplete` status — is reported as an error. Cleanup falls back to Light cleanup as before; a prompt action or spoken command reports the failure instead of inserting a partial result. Two exceptions by design: **OpenAI-Compatible** keeps its fixed cap, because a self-hosted server's context window is unknown and a larger cap can push a valid request over it, and **xAI** and the **ChatGPT** login backend send no cap at all.

**Reasoning stays out of your text.** OpenAI-compatible replies that carry `<think>` blocks have them stripped on both the batch and the streaming path, even when a tag is split across frames, and a reply that contains only reasoning is treated as an error rather than inserted as blank text. Groq's Qwen models are sent `reasoning_format: hidden` so the reasoning is never returned in the first place.

**Thinking Mode** on the OpenAI-Compatible provider — one per endpoint, including each additional profile — has three settings:

| Setting | What is sent |
| --- | --- |
| **Provider default** | Nothing. Strict servers are never sent an unknown field. |
| **Off** | `thinking: {type: disabled}` and `chat_template_kwargs: {enable_thinking: false}`, so cloud endpoints, vLLM, and llama.cpp all honour it. |
| **On** | The same two fields with thinking enabled. |

A DeepInfra base URL gets `reasoning_effort` (`none` / `high`) instead, which is what that host reads. Turn thinking **Off** for cleanup and prompt actions on a reasoning model: the reply arrives faster and the output budget is spent on the answer.

---

## OpenAI Compatible endpoint options (v0.15.2)

Each OpenAI Compatible endpoint, the default one and every additional profile, now has its own request options. They appear in the plugin settings and in each profile's fields:

| Option | Values | Notes |
| --- | --- | --- |
| **Text API** | Chat Completions (default), Responses | Responses is for servers that implement OpenAI's newer API. Streaming on a Responses endpoint returns the reply in one piece. |
| **Reasoning effort** | Provider default, Low, Medium, High, X High, Max | Responses API only. An explicit effort omits the temperature, which reasoning models reject. |
| **Temperature** | Provider default (default), Custom | Provider default sends no `temperature` at all. Earlier releases always sent `0.1`; set Custom `0.1` to keep that behaviour. |
| **Temperature value** | 0 to 2, default `0.3` | Used only with the Custom mode. |
| **API version (optional)** | e.g. `2025-03-01-preview` | Appended as `?api-version=` to every request. Required in dated form for deployment-scoped transcription. Changing it clears the fetched model list. |
| **Transcription endpoint** | Standard v1 (default), Deployment-scoped | Deployment-scoped uses Azure's `/deployments/{model}/audio/transcriptions`. Versioned and deployment-scoped routes return plain `json`, so they carry no segment timestamps. |
| **Transcription mode** | Automatic (default), Batch, Realtime | Automatic uses the realtime WebSocket for the `gpt-live-transcribe` and `gpt-realtime-whisper` families and batch uploads for everything else; Realtime forces `/v1/realtime` for custom deployment aliases. Realtime endpoints cannot translate. |
| **Realtime protocol** | Automatic (default), Live Transcribe, Realtime Whisper | Automatic treats the Realtime Whisper family as whisper and any other model as Live Transcribe. |

Requests to Azure OpenAI hosts (`*.openai.azure.com`, `*.openai.azure.us`, `*.services.ai.azure.com`) send both `Authorization: Bearer` and `api-key`. When a Chat Completions server rejects `max_tokens` and names `max_completion_tokens`, the request is retried once with the other parameter; this applies to every provider that uses the shared OpenAI-style chat helper, which also now reads typed content arrays and reports a reply that contains only reasoning as an error instead of an empty answer. Translation requests through the shared transcription helper (OpenAI, OpenAI Compatible, Groq, Qwen3 STT) no longer send a source `language`, and Groq refuses translation on `whisper-large-v3-turbo` before uploading.

Other provider changes in the same batch: **OpenAI** routes GPT-6 Astra and fine-tuned o-series models through the Responses API and no longer lists live or instruct models as text models; **OpenRouter** returns segment timestamps for Groq, Together and OpenAI Whisper models and advertises the OpenAI transcription models' language set; **ElevenLabs** reports a Speech-to-Text-only key without the `user_read` permission as "saved but unverified" instead of invalid, reports an unreachable API as a connection problem rather than an invalid key, and its automatic mode uses the complete recording when audio events or a speaker count other than 1 are set.

## Gemma 4 (Local) (v0.17.0)

Choose **E2B** (~3 GB, recommended), **E4B** (~5 GB) or **26B A4B** (~17 GB) in the plugin's model dropdown; selecting one downloads it if needed and loads it. Downloads are pinned to a fixed Hugging Face revision with an exact size and SHA-256, resume after a dropped connection, check free disk space first, and are used only once they match. A model you downloaded with an earlier version is checked once (about 2 seconds for E2B) and kept; only earlier re-quantizations of the 26B model download again.

Changes in v0.17.0:

- **Correct prompt format.** Earlier versions sent Gemma 3's turn markers, which Gemma 4 does not recognise, so the model saw no turn structure. Gemma now uses the Gemma 4 template with thinking off, stops at the end of its turn and hides any reasoning block. Text you send that looks like a control marker stays literal.
- **Longer context and cancellation.** The context window is 8,192 tokens (was 4,096), a long prompt can be cancelled, and the loaded model is reused between requests.
- **Released when idle.** With **[[Advanced Settings|Advanced-Settings#model-auto-unload]] → Auto-unload idle models** set to a duration, the model is released after that idle time but stays selected and ready; the next request loads it again. Settings show "Model ready. It is not in memory now and loads on its next use." A model that then fails to load is reported unavailable until you select it again.
- A request that arrives before the model finished loading at startup now loads it instead of failing.

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added LLM Providers and OpenAI Compatible screenshots. |
| 2026-09-07 | v0.13.1: added the streamed-reply reliability section (terminal-event validation extended to the Claude/xAI/ChatGPT readers and consolidated onto one SSE decoder; the shared OpenAI-compatible helper already had it) and the ChatGPT OAuth, Gemma Local, and OpenAI-Compatible profile fixes. |
| 2026-09-08 | v0.13.2: added the truncated-reply rejection (scaled output budget, token-limit finish reasons treated as errors, the OpenAI-Compatible/xAI/ChatGPT exceptions), `<think>` stripping on batch and streamed replies, Groq's hidden Qwen reasoning, and the OpenAI-Compatible **Thinking Mode** table. |
| 2026-09-11 | v0.14.1: documented OpenAI/Gemini catalog discovery and per-endpoint LLM timeouts. |
| 2026-09-13 | v0.15.1: added Meta and Authenticated CLIs, clarified batch-only CLI output, and documented provider refusal and bounded retries. |
| 2026-09-17 | v0.15.2 (upstream port batch C): OpenAI Compatible per-endpoint Text API, reasoning effort, temperature mode, API version, deployment-scoped and realtime transcription; Azure dual auth; output-token retry and typed content in the shared chat helper; OpenAI, OpenRouter and ElevenLabs alignment notes. |
| 2026-10-07 | v0.16.1: Claude model discovery on Validate, the new default model list, and stricter Claude reply handling. |
| 2026-10-12 | v0.17.0: Gemma 4 (Local) section: models, verified resumable downloads, the corrected prompt format, 8K context, cancellation and idle release. |
| 2026-10-19 | v0.18.0: CLI profiles for the Authenticated CLIs plugin, and account model discovery and temperature for Cerebras and Fireworks (with the Fireworks endpoint fix). |
| 2026-10-25 | v0.19.0: added GitHub Copilot, the new ChatGPT sign-in, Mistral text, OpenRouter refresh and the Default LLM pointer. |
| 2026-10-30 | v0.19.1: Codex 0.147+ requirement and the settings-rejected message, current OpenCode login names, Copilot hiding the gh login. |
| 2026-11-07 | v0.19.2: GitHub Copilot accepts enabled models again; OpenCode explains a missing credential. |
| 2026-11-17 | v0.19.3: Gemma 4 downloads moved to a Download and load model button. |
| 2026-12-09 | v0.20.0: Groq's new default models and daily list refresh, the current Mistral lineup and Reasoning effort, saved models resolved across renames, and the 10-second Retry-After rule. |
