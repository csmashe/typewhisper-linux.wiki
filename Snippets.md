# Snippets

Snippets let you expand short triggers into longer text, with placeholders that fill in dynamic values like the current date or your clipboard contents. They can be scoped per profile and triggered in different ways.

![The Snippets page: the placeholder reference, Import / Export / New, the tag filter, and a snippet entry with its trigger mode and usage count](images/snippets.png)

## Placeholders

Snippet bodies support placeholders that are replaced when the snippet expands:

| Placeholder | Expands to | Default format |
| --- | --- | --- |
| `{date}` | The current date. | `yyyy-MM-dd` |
| `{time}` | The current time. | `HH:mm` |
| `{datetime}` | The current date and time. | `yyyy-MM-dd HH:mm` |
| `{clipboard}` | The current clipboard contents. | — |
| `{day}` | The current day name. | — |
| `{year}` | The current year. | — |

`{date}`, `{time}`, and `{datetime}` accept an optional .NET format string as `{name:format}`. For example, `{date:dddd}` expands to the full weekday name, and `{time:hh:mm tt}` to a 12-hour clock time.

## Trigger modes

Each snippet uses one of two trigger modes:

| Mode | Behavior |
| --- | --- |
| Anywhere | The trigger fires when it appears anywhere in the dictated text as a complete word or phrase (since v0.16.1). |
| Exact Phrase | The trigger fires only when it is the whole utterance, optionally followed by `.`, `!` or `?`. |

### How triggers match (v0.16.1)

Before v0.16.1 a trigger also matched inside longer words — a `link` snippet turned "hyperlink links" into "hyperURL URLs" — and one snippet could fire on another's replacement (`alpha → beta` plus `beta → expanded` turned "alpha" into "expanded"). Now:

- Triggers match only as **complete words**, and are found in the original transcript, so replacement text is never matched again.
- Where two triggers overlap, the **longer one wins**; the shorter one still fires at its other occurrences.
- Word boundaries follow Unicode text elements, so accented letters, emoji and other combined characters are never split. Scripts written without spaces (Chinese, Japanese, Korean, Thai and similar) still match inside running text.
- Triggers that start or end with a symbol, such as `;sig`, `c++` or `[sig]`, work, and a trigger right after `.`, `!` or `?` is still found.
- Placeholders such as `{clipboard}` are expanded, and the usage count increased, only for a match that is actually applied.

![The snippet editor: trigger and replacement fields, the trigger-mode dropdown (Anywhere / Exact Phrase), the Profile IDs scope field, a Case-sensitive toggle, and a live preview](images/snippets-editor.png)

## Editor and snippet management

The editor offers a few additional aids and per-snippet controls:

- **Live preview** — shows the replacement with its placeholders expanded as you type.
- **Conflict warning** — if a snippet's trigger matches an enabled dictionary term or correction, the editor warns you so the two do not collide.
- **Enable toggle** — each snippet can be individually enabled or disabled; disabled snippets are not expanded.
- **Usage count** — each snippet tracks how many times it has been applied.

## Tags

Snippets can carry tags. The tag filter on the Snippets page lets you narrow the list to snippets that have a given tag.

## Importing and exporting

Snippets can be exported to and imported from JSON, so you can back them up or share them between machines (duplicate snippets are skipped on import).

## Per-profile scoping

Snippets can be scoped per profile by profile id, so a snippet only applies within the profile you assign it to. Leave a snippet unscoped to keep it available more broadly, or tie it to a specific profile to keep context-specific expansions separate. See [[Profiles]] for how profiles match the active application or URL.

_Per-profile scoping is the **Profile IDs** field in the snippet editor shown above — enter one or more profile ids to limit the snippet to those profiles._

## Import and export errors (v0.19.2)

Snippets import and export show an error dialog when the file can't be read or written, has been removed, or isn't valid snippets JSON, instead of closing the picker silently. A file whose snippets leave out `Tags` imports and lists correctly; before, the list broke with "Object reference not set…", even after a restart.

## Related pages

- [[Profiles]] — how profiles are matched and how snippet profile scoping ties in.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Snippets list and editor screenshots. |
| 2026-06-17 | Documented date/time/datetime format strings and defaults, tags and the tag filter, JSON import/export, the dictionary-conflict warning, and the per-snippet enable toggle, usage count, and live preview. |
| 2026-06-17 | Removed unused screenshot placeholders. |
| 2026-10-07 | v0.16.1: triggers match complete words only, longer overlapping triggers win, replacements are never re-matched, and placeholders expand only for applied matches. |
| 2026-11-07 | v0.19.2: import and export failures show an error dialog; imports without Tags work. |
