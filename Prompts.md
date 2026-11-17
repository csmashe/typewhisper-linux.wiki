# Prompts & AI Actions

Prompt actions run your dictated or selected text through a configured LLM provider for AI-driven text processing. They power the cleanup workflow and can be bound to profiles or triggered from a palette.

![The Prompts page: the seeded prompt actions (Clean up email, Clean up text, Auto Clean Up Text), each with an enable toggle and Edit button](images/prompts.png)

## Prompt actions

A prompt action is an LLM-driven text-processing step. You define what the action should do, and TypeWhisper sends the relevant text to an LLM provider to produce the processed result.

In the Linux branch, prompt actions support:

- LLM-driven text processing
- Provider overrides — point an action at a specific [[LLM providers|LLM-Providers]] provider and model rather than the default
- Action plugin routing — send the result to an action plugin
- A per-action hotkey, and a manual-only flag

![The prompt editor: the name and system-prompt fields, plus the provider override, action-plugin routing, and hotkey options](images/prompts-editor.png)

## Seeded prompt actions

On a fresh install, TypeWhisper seeds these preset actions (all enabled):

| Action | What it does |
| --- | --- |
| Translate to English | Translate the text to English, returning only the translation. |
| Write Email | Rewrite the text as a polished, professional email body. |
| Format as List | Convert the text into a clean bullet-point list. |
| Action Items | Extract action items and tasks as a numbered list. |
| Reply | Write a concise, professional reply matching the original tone. |

A separate **Auto Clean Up Text** action is also seeded, but **disabled** — it drives the flagship cleanup workflow. See [[Text cleanup|Text-Cleanup]].

> The Prompts screenshot above shows the maintainer's own renamed prompts and differs from these shipped defaults.

## Per-action options

Each prompt action carries these options in the editor:

| Option | Effect |
| --- | --- |
| Provider override | Run the action against a specific [[LLM providers|LLM-Providers]] provider and model (a single `provider / model` selection) instead of the default. |
| Action plugin | Route the result to an action plugin instead of inserting it normally. See [[Other plugins|Other-Plugins]]. |
| Hotkey | A per-action hotkey that triggers the action directly. Assign it in the editor. Since v0.13.1 an unparseable chord or one that conflicts with another enabled shortcut is rejected as you enter it, instead of being saved and never firing. |
| Manual only | When on, the action runs only when invoked manually (from the palette or its hotkey); it is hidden from the profile prompt-action picker and is never auto-applied by a profile during dictation. |

## Provider overrides

By default a prompt action uses your configured LLM provider. You can override the provider per action so one action runs against a specific [[LLM providers|LLM-Providers]] while others use the default. LLM responses stream token by token into the dictation overlay and the prompt palette when the provider's **Stream responses** toggle is on.

## Action plugin routing

A prompt action can route its result to an action plugin. See [[Other plugins|Other-Plugins]] for the available action plugins.

If an action is routed to an action plugin that is no longer available — disabled, removed, or renamed — running it now fails with a message naming the plugin, rather than quietly falling back to inserting the text as ordinary dictation.

## Prompt palette hotkey

An optional prompt palette hotkey lets you trigger prompt actions on demand. Assign it on the shortcuts panel — see [[Global hotkeys|Global-Hotkeys]].

![The prompt palette: a search box holding the selected text, and the available prompt actions (Clean up email, Clean up text, Auto Clean Up Text) ready to run](images/prompt-palette.png)

## Spoken commands

Spoken command mode lets you **steer TypeWhisper by voice** instead of only
dictating text into apps. When it is on, every dictation is checked for a spoken
**keyphrase** at the start (default **"TypeWhisper"**). If the keyphrase is
present, the rest of what you said is treated as a *command* rather than text to
type: TypeWhisper decides whether you meant to **edit** your current selection or
**create** new text, then transforms the highlighted text or writes fresh text at
the cursor — streaming the result into the overlay.

Spoken commands ship **disabled**. Enable and configure them under **Settings →
Prompts**:

| Control | Effect |
| --- | --- |
| **Enable spoken commands** | Turns the keyphrase check on. Off by default. |
| **Keyphrase** | The word that marks a dictation as a command (default `TypeWhisper`). Matching is fuzzy and speech-to-text tolerant, so a slight mishearing still works — but it tightens as more words fold in, so ordinary dictation isn't swallowed as a command. |
| **Command model** | The LLM used to interpret and run commands. Leave on **Use default provider** to follow your default [[LLM providers|LLM-Providers]], or point commands at a specific provider/model. |

### Edit vs create

A lightweight classifier decides intent from your phrasing and routes the command
accordingly:

- **Edit / transform** — operates on your **highlighted selection** (for example
  "TypeWhisper, make this more formal"). If a saved prompt action fits the
  request, that action is used. If nothing is highlighted, the command tells you
  so rather than acting on stale clipboard contents.
- **Create** — generates **new text at the cursor** (for example "TypeWhisper,
  write a thank-you note"). A create command never triggers a copy, so it is safe
  to run in a terminal.

Plugin-backed prompt actions are excluded from spoken-command matching, because
their output is routed to a plugin rather than to the cursor.

> **Terminals:** an edit command copies your selection with `Ctrl+Shift+C` in
> terminal apps (plain `Ctrl+C` there is SIGINT, which would interrupt whatever is
> running). TUI editors such as **Neovim** keep the visual selection internal, so
> no OS-level copy can read it — an edit command in that case reports that it
> couldn't read the selection instead of guessing.

Spoken commands are recorded in [[History]] like dictations, tagged with a
**"Command"** badge, and their LLM request/response is visible in the History
**Inspect** panel when provenance capture is enabled.

## Relationship to the cleanup pipeline

Prompt actions are the LLM half of the dictation cleanup workflow. The deterministic cleanup levels and per-profile formatting choices live in the cleanup pipeline; the Medium and High cleanup levels route through your configured LLM provider — the same providers prompt actions use. The flagship setup binds the seeded **Auto Clean Up Text** prompt action to a profile so dictation flows straight through cleanup before insertion. For the formatting and cleanup specifics, see [[Text cleanup|Text-Cleanup]].

## Long-term memory

When a memory storage plugin is enabled alongside a configured LLM provider, durable facts extracted from eligible transcriptions can be recalled as context by future prompt actions. See [[Long-term memory|Memory]].

## Required provider selections (v0.15.1)

An explicitly selected default provider or per-action provider override must be available. Missing, disabled, unconfigured, or signed-out selections fail with an explanation naming the provider; TypeWhisper does not silently route the action to a different LLM. Fix its configuration or select another provider yourself.

Since v0.16.1, a selected model that the provider no longer offers is reported as such ("{provider} no longer offers the selected model {model}") instead of "The selected AI provider is no longer installed". Refresh the provider's models (for example **Validate** on the Claude plugin) or choose another model; the action is never switched to a different model for you.

**Authenticated CLIs** adds signed-in provider tools as prompt-processing choices. See [[LLM Providers|LLM-Providers]] for setup, model availability, and data handling. Eligible transient failures receive bounded retries; a stream is not restarted after output has begun.

## Default LLM (v0.19.0)

**Default LLM (cleanup and prompts)** chooses the provider and model for Medium and High cleanup, prompt actions and spoken commands that don't set their own. **Automatic** names the first available provider and model it will use. A provider that is temporarily unavailable stays visible in the picker that owns it.

## Provider fixes (v0.19.2)

Picking another provider for a prompt whose saved provider is gone (shown as "(unavailable)") no longer fails with "Operation failed: Index was out of range"; the new choice saves on the first try.

When a provider refuses a prompt action with HTTP 402 (credits used up) or an authentication or permission error, the app no longer retries the same request as a batch request; the error shows right away, and on GNOME the warning opens on top of the app you were in instead of behind it.

## Prompt hotkeys and language (v0.19.3)

- A result from a prompt hotkey is copied to the clipboard, with a warning, when focus moved to another window while the LLM worked, instead of being pasted there. See [[Text Insertion|Text-Insertion]].
- Built-in prompt names follow the interface language unless you renamed them, including the names spoken commands match.

## Related pages

- [[LLM providers|LLM-Providers]] — the providers prompt actions and cleanup run against.
- [[Long-term memory|Memory]] — durable facts that prompt actions can recall as context.
- [[Global hotkeys|Global-Hotkeys]] — assign the optional prompt palette hotkey.
- [[Text cleanup|Text-Cleanup]] — the cleanup and formatting pipeline that prompt actions drive.
- [[Profiles]] — bind a prompt action as a per-context override.
- [[History]] — where spoken commands are recorded, and the Inspect panel that shows what was sent to the LLM.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Prompts list and editor screenshots. |
| 2026-06-17 | Added prompt-palette screenshot. |
| 2026-06-17 | Documented the seeded preset actions and disabled Auto Clean Up Text, noted the screenshot shows renamed prompts, and added per-action provider/model override, hotkey, and manual-only options. |
| 2026-07-08 | v0.12.0: documented spoken command mode — the keyphrase, edit-vs-create routing, the command-model picker, terminal/Neovim behavior, and history recording. |
| 2026-09-07 | v0.13.1: prompt-action hotkeys are validated on entry, and an unavailable action plugin fails with an explanation instead of silently becoming plain text insertion. |
| 2026-09-13 | v0.15.1: documented required provider selections, Authenticated CLIs, and retry boundaries. |
| 2026-10-07 | v0.16.1: a selected model the provider no longer offers is reported by name. |
| 2026-10-25 | v0.19.0: added Default LLM. |
| 2026-11-07 | v0.19.2: replacing an unavailable provider no longer crashes; credit refusals are not sent twice. |
| 2026-11-17 | v0.19.3: prompt hotkey focus check and localized built-in prompt names. |
