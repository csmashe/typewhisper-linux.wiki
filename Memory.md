# Long-term Memory

Long-term memory is an optional feature that lets TypeWhisper remember durable facts from your dictation so future prompt actions can recall them as context.

## How it works

When an `IMemoryStoragePlugin` (for example `FileMemory` or `OpenAiVectorMemory`) is enabled alongside a configured LLM provider, eligible transcriptions are sent to the LLM to extract durable facts. Those facts are stored by the memory storage plugin, and future [[Prompts & AI actions|Prompts]] can recall them as context.

| Memory storage plugin | Storage |
| --- | --- |
| `FileMemory` | Local JSON. |
| `OpenAiVectorMemory` | Embedding-backed recall. |

See [[Other plugins|Other-Plugins]] for the memory storage plugins.

## Enabling memory

The [[Advanced settings|Advanced-Settings]] page has a memory enable toggle. The toggle is gated on having **both** a memory storage plugin and an available LLM provider — without both, the toggle is unavailable.

## Related pages

- [[Other plugins|Other-Plugins]] — the `FileMemory` and `OpenAiVectorMemory` storage plugins.
- [[Advanced settings|Advanced-Settings]] — the gated memory enable toggle.
- [[Prompts & AI actions|Prompts]] — prompt actions that recall stored facts as context.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
