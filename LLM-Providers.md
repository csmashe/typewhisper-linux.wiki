# LLM Providers

LLM providers power prompt-based text processing, transcription cleanup, and memory extraction. TypeWhisper for Linux bundles several providers. Those with streaming support expose a **Stream responses** toggle (on by default) for token-by-token output in the dictation overlay and prompt palette. Authenticated CLIs return a completed result.

![The LLM Providers section of the Plugins page: Cerebras, Claude, Cohere, Fireworks, Gemma 4 (Local), Google Gemini, and more](images/plugins-llm-providers.png)

## Bundled providers

| Provider | Notes |
| --- | --- |
| `Claude` | Cloud provider. |
| `OpenAi` | Cloud provider. |
| `OpenAiCompatible` | Route for a local or LAN OpenAI-compatible server (for example Ollama). Since v0.13.2 each endpoint and additional profile has a **Thinking Mode** setting for reasoning models. |
| `OpenRouter` | Cloud provider. |
| `Gemini` | Cloud provider for Gemini/Gemma text processing; also supports transcription. |
| `Meta` | Muse Spark cloud LLMs with configurable reasoning effort. |
| `AuthenticatedCli` | Signed-in Codex, Claude Code, and OpenCode CLIs; see setup below. |
| `GemmaLocal` | Local option. |
| `Groq` | Cloud provider. Qwen models are asked to hide their reasoning (v0.13.2). |
| `Cerebras` | Cloud provider. |
| `Cohere` | Cloud provider. |
| `Fireworks` | Cloud provider. |
| `Xai` | Cloud provider. |

The streaming toggle applies to providers that support streamed output. It does not turn a batch-only CLI invocation into a live response.

## Local and LAN options

- **`OpenAiCompatible`** is the route for a local or LAN OpenAI-compatible server, such as [Ollama](https://ollama.com/). This lets the cleanup and prompt pipeline run against a model you host yourself.
- **`GemmaLocal`** is a local provider option.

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

Codex and Claude Code use their provider-default model. OpenCode lists only models in its currently verified fully free Zen catalog and offers a preferred-model setting. Offers can change; a model that is no longer verified as free is refused. Some free models may allow training on prompts and replies, so check the selected model's terms before sending sensitive text. Running a CLI locally does **not** mean its LLM processing stays local.

## Meta (v0.15.1)

Enable **Meta**, enter its API key, and use **Validate** to refresh the model catalog. Choose a Muse Spark model and a **Reasoning Effort** setting for prompt processing. The same plugin also offers Muse Voice transcription; see [[Transcription Engines|Transcription-Engines]].

## Provider selection and retries (v0.15.1)

An explicitly selected provider is required. If it is missing, disabled, signed out, or unconfigured, TypeWhisper names the unavailable provider instead of choosing a different one. Correct the provider's settings or explicitly select another provider. Required prompt actions fail; optional Medium/High cleanup can still return the Light result.

Transient network, timeout, rate-limit, and server errors can be retried up to twice, with provider-suggested delays capped at five seconds. Once streamed output begins, it is not restarted. Before output begins, eligible stream failures can use a batch compatibility attempt; authentication, permission, configuration, and explicitly non-retryable server errors do not trigger that fallback.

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

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added LLM Providers and OpenAI Compatible screenshots. |
| 2026-09-07 | v0.13.1: added the streamed-reply reliability section (terminal-event validation extended to the Claude/xAI/ChatGPT readers and consolidated onto one SSE decoder; the shared OpenAI-compatible helper already had it) and the ChatGPT OAuth, Gemma Local, and OpenAI-Compatible profile fixes. |
| 2026-09-08 | v0.13.2: added the truncated-reply rejection (scaled output budget, token-limit finish reasons treated as errors, the OpenAI-Compatible/xAI/ChatGPT exceptions), `<think>` stripping on batch and streamed replies, Groq's hidden Qwen reasoning, and the OpenAI-Compatible **Thinking Mode** table. |
| 2026-09-11 | v0.14.1: documented OpenAI/Gemini catalog discovery and per-endpoint LLM timeouts. |
| 2026-09-13 | v0.15.1: added Meta and Authenticated CLIs, clarified batch-only CLI output, and documented provider refusal and bounded retries. |
