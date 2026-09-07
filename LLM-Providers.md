# LLM Providers

LLM providers power prompt-based text processing, transcription cleanup, and memory extraction. TypeWhisper for Linux bundles several providers, and each one has its own per-provider **Stream responses** toggle (on by default) that streams LLM output token by token into the dictation overlay and prompt palette.

![The LLM Providers section of the Plugins page: Cerebras, Claude, Cohere, Fireworks, Gemma 4 (Local), Google Gemini, and more](images/plugins-llm-providers.png)

## Bundled providers

| Provider | Notes |
| --- | --- |
| `Claude` | Cloud provider. |
| `OpenAi` | Cloud provider. |
| `OpenAiCompatible` | Route for a local or LAN OpenAI-compatible server (for example Ollama). |
| `OpenRouter` | Cloud provider. |
| `Gemini` | Cloud provider. |
| `GemmaLocal` | Local option. |
| `Groq` | Cloud provider. |
| `Cerebras` | Cloud provider. |
| `Cohere` | Cloud provider. |
| `Fireworks` | Cloud provider. |
| `Xai` | Cloud provider. |

Each provider exposes a per-provider **Stream responses** toggle, on by default, controlling token-by-token streaming of responses into the dictation overlay and the prompt palette.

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

## Related pages

- [[Prompts]] — prompt actions, provider overrides, and the prompt palette that LLM providers drive.
- [[Text cleanup|Text-Cleanup]] — the Medium/High cleanup levels route through the configured LLM provider.
- [[Memory]] — long-term memory extraction depends on a configured LLM provider.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added LLM Providers and OpenAI Compatible screenshots. |
| 2026-09-07 | v0.13.1: added the streamed-reply reliability section (terminal-event validation extended to the Claude/xAI/ChatGPT readers and consolidated onto one SSE decoder; the shared OpenAI-compatible helper already had it) and the ChatGPT OAuth, Gemma Local, and OpenAI-Compatible profile fixes. |
