# Long-term Memory

Long-term memory is an optional feature that lets TypeWhisper remember durable facts from your dictation so future prompt actions can recall them as context.

## How it works

When an `IMemoryStoragePlugin` (for example `FileMemory` or `OpenAiVectorMemory`) is enabled alongside a configured LLM provider, eligible transcriptions are sent to the LLM to extract durable facts. Those facts are stored by the memory storage plugin, and future [[Prompts & AI actions|Prompts]] can recall them as context.

| Memory storage plugin | Storage |
| --- | --- |
| `FileMemory` | Local JSON. |
| `OpenAiVectorMemory` | Embedding-backed recall. |

See [[Other plugins|Other-Plugins]] for the memory storage plugins.

## Eligible transcriptions

Not every dictation triggers extraction. A transcription is **eligible** only when:

- It is at least 30 characters long — shorter dictations are skipped.
- At least 30 seconds have passed since the last extraction this session — a per-session cooldown so extraction does not fire on every short dictation.

## What gets extracted

Eligible transcriptions are sent to the LLM, which extracts lasting personal facts:

- Names, job titles, preferences, locations, relationships, projects, tools used, responsibilities, and recurring topics.

Temporary information such as meeting times and deadlines is explicitly excluded. If no lasting facts are found, nothing is stored.

## Automatic recall

Recall is automatic. When memory is enabled, every prompt action looks up the stored facts most relevant to the input and injects up to the **top 5 matches** (10 before v0.18.0), each cut to 1,600 characters, into that action's system prompt as remembered context before the LLM runs. The prompt marks them as reference data, not instructions.

Since v0.18.0 **File Memory** ranks facts by the words they share with your dictation, ignoring common short words, and puts a fact that contains the whole dictation first. Before, it returned a fact only when it contained the entire dictation, so prompt actions almost never received anything.

## Enabling memory

The [[Advanced settings|Advanced-Settings]] page has a memory enable toggle. The toggle is gated on having **both** a memory storage plugin and an available LLM provider — without both, the toggle is unavailable.

## Memory recall per profile (v0.18.0)

Each [[profile|Profiles#memory-recall-v0180]] can choose its own memory source under **Memory Recall**:

- **Use the global memory setting** (default): recall follows the toggle on [[Advanced Settings|Advanced-Settings]], as before.
- **Off:** no recall for this profile.
- **A specific source** (for example File Memory): only that source is asked, even when global memory is off. If it is unavailable or its search fails, the prompt action fails and the dictation is kept in [[History]]. A saved source that is no longer installed or enabled shows as "(unavailable)".

The profile's choice applies to its dictation prompt actions, spoken commands and its "process selected text" hotkey. The prompt palette and global action hotkeys always follow the global setting. Automatic fact extraction keeps its global setting.

## Editing File Memory (v0.18.0)

You can view, search, add, edit and remove File Memory facts on its plugin card, and save a prompt action's output as a fact with the **Remember in File Memory** action. See [[Other Plugins|Other-Plugins#file-memory-editor-v0180]].

## Extraction uses your Default LLM (v0.19.2)

Memory extraction used to send each dictation to the first available provider and model. It now uses the **Default LLM** you picked in [[Prompts & AI Actions|Prompts]]. If that default can't serve the request (signed out, removed, or the model left the catalog), extraction is skipped rather than sent to a provider you didn't pick. With no default set, it uses the first available provider as before.

## Related pages

- [[Other plugins|Other-Plugins]] — the `FileMemory` and `OpenAiVectorMemory` storage plugins.
- [[Advanced settings|Advanced-Settings]] — the gated memory enable toggle.
- [[Prompts & AI actions|Prompts]] — prompt actions that recall stored facts as context.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Documented eligibility (30-char minimum, 30-second cooldown), what is extracted/excluded, and automatic top-10 recall into prompt actions. |
| 2026-10-19 | v0.18.0: recall returns at most five facts and File Memory ranks by shared words; per-profile memory recall; the File Memory editor. |
| 2026-11-07 | v0.19.2: extraction uses the Default LLM. |
