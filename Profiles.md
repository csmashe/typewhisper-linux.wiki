# Profiles

Profiles let TypeWhisper apply different settings automatically based on the active application or the URL pattern of the focused browser tab. When a profile's rules match the context you are dictating into, its overrides take effect for that dictation.

![The Profiles page: the profile list with enable toggles, and the selected profile's name and rule-matching fields (Apps and URL patterns), each with a Capture current button below](images/profiles.png)

## What profiles do

A profile is a set of matching rules plus a set of overrides. When you dictate, TypeWhisper looks at what application (and, where available, what URL) has focus, finds the highest-priority enabled profile whose rules match, and applies that profile's overrides for the dictation.

In the Linux branch, profiles support:

- Create, edit, enable/disable, save, and delete
- Process/app matching fields
- URL pattern fields
- Priority
- Overrides for language, task, translation, model, whisper mode, prompt action, style preset, cleanup level, and developer formatting
- A per-profile hotkey with a Start dictation / Process selected text behavior
- A live-context view for checking what app context TypeWhisper sees

![The profile override controls, each value under its label: Language, Task, Translation, Model, and Prompt Action](images/profiles-overrides.png)

## Matching rules

| Rule type | What it matches |
| --- | --- |
| Process / app | The process name of the focused window (for example `firefox`, `code`, `soffice.bin`). |
| URL pattern | The address of the focused browser tab (for example `mail.google.com`, `*.github.com`). |
| Priority | When more than one enabled profile matches, the higher priority wins. |

## Overrides

When a profile matches, it can override any of these for the dictation:

| Override | Effect |
| --- | --- |
| Language | Use global default, Auto detect, or a specific language, listed by its native name. |
| Task | Use global default, Transcribe, or Translate to English. |
| Translation | Target language for translation. |
| Model | Use a different transcription model for this app. |
| Whisper mode | Optimize for quiet/whispered speech in this context. |
| Prompt action | Run a specific [[Prompts & AI actions|Prompts]] action against the captured text. |
| Style preset | Pick a [[Text cleanup|Text-Cleanup]] style preset (Raw, Clean, Concise, Formal email, Casual message, Developer, Terminal-safe, Meeting notes) that bundles a cleanup level plus formatting choices for this context. |
| Cleanup override | Force a specific cleanup level (None / Light / Medium / High) for this profile, independent of the preset's level. Leave unset to use the preset's level. |
| Developer formatting override | Force developer-safe formatting on or off for this profile. Leave unset to use the preset's choice. |
| Memory Recall (v0.18.0) | Which memory source this profile's prompt actions use: the global setting, Off, or one specific source. |

![Additional per-profile controls: Developer Formatting Override, Priority, a per-profile Profile Hotkey, and the Activation toggle](images/profiles-advanced.png)

## Hotkey behavior

A profile can carry its own hotkey, and what that hotkey does is set by the profile's **Hotkey behavior**:

| Behavior | What the profile hotkey does |
| --- | --- |
| Start dictation | Starts dictation forced to this profile, overriding the usual window/URL context matching. |
| Process selected text | Runs the profile's linked [[Prompts & AI actions|Prompts]] action against the current selection, without dictating. |

Since v0.13.1 the editor validates a binding before saving it: a chord it cannot parse ("Try e.g. `Ctrl+Alt+E` or `Meta+F9`") and one that collides with another enabled shortcut are both reported at the point of entry, rather than being stored and silently never firing. A **Process selected text** hotkey also requires an enabled prompt action to route to. The Shortcuts panel additionally lists any profile or prompt-action hotkey that is currently inactive and why — a blank target, or a conflict with a higher-priority shortcut. If profiles cannot be written to disk, you get an explicit "Could not save your profiles" message instead of a silent loss.

## Live-context view

The Profiles page includes a live-context view that shows what app context TypeWhisper currently sees — the focused process and, where available, the detected URL. Use it to confirm that your matching rules will fire against the apps you care about before you rely on them.

![The Live Context dialog: the matched profile (or "No active match"), the Current App, the Current Domain / detected URL, and a "Use current app" button](images/profiles-live-context.png)

## Example uses

- Use a specific language for one editor or browser.
- Enable whisper mode for a quiet-room workflow.
- Use a different transcription model for one app.
- Run a specific prompt action for text captured in a matching context.

## Wayland prerequisites

On Wayland, profile matching needs extra setup because the compositor restricts what an unprivileged app can learn about the focused window and browser. See [[Wayland notes|Wayland-Notes]] for the full setup.

### App-name rules

App-name (process) rules need a compositor-native window provider so TypeWhisper can learn which window has focus:

| Compositor | Window provider |
| --- | --- |
| Hyprland | `hyprctl` (installed by default) |
| Sway | `swaymsg` (installed by default) |
| KDE Plasma | `kdotool` (install separately — without it, app-name matching is unavailable in that session) |
| GNOME | The user-installed **Window Calls** GNOME Shell extension |

On GNOME, the Profiles section has an **Install Window Calls extension** button that opens the extension page when the extension is missing. Without it, GNOME Wayland users can still use URL-only profile rules and any global (no-match) profile, but app-name matching will not fire.

### URL-pattern rules

URL-pattern rules need browser-side AT-SPI accessibility enabled. The Profiles section has an **Enable browser URL detection** button that patches the relevant launchers and writes the environment file. Firefox additionally needs the `accessibility.force_disabled` flip in `about:config` (set it from `0` to `-1`, then restart Firefox). See [[Wayland notes|Wayland-Notes]] for the complete walkthrough.

## Diagnostics

When window detection or URL detection fails repeatedly, the Profiles section shows live diagnostic banners explaining what is missing, with a one-click remediation button for the missing piece.

The Error Log on the [[About]] page records a per-state walk diagnostic that pinpoints exactly which step failed. For URL detection, look for entries like:

```text
AT-SPI URL walk: process=firefox matched-app='Firefox' nodes-walked=N best-score=... result=...
```

- `matched-app=none` means the browser is not exposing AT-SPI.
- `result=null` with a non-null `best-score` means the walker reached the address bar but did not recognise it.

## Matching mode and language hints (v0.14.1)

When a profile contains both app and website rules, choose **App and website** to require both, or **App or website** to accept either. Existing profiles preserve the former behavior. A profile with only one rule type continues to use that rule type.

The input-language override can carry an ordered list of language hints instead of a single code. Leave the override unset to inherit the global Dictation list. Provider capability still determines whether all hints can be sent natively; see [[Dictation]].

## Memory Recall (v0.18.0)

**Memory Recall** chooses where this profile's prompt actions get remembered facts from: **Use the global memory setting** (the default, so existing profiles behave as before), **Off**, or one specific memory source such as File Memory. A specific source is the only one asked, even when global memory is off. If it is unavailable or its search fails, the prompt action fails and the dictation is kept in [[History]]. The choice covers the profile's prompt actions, spoken commands and its "process selected text" hotkey. See [[Memory|Memory#memory-recall-per-profile-v0180]].

## Related pages

- [[Prompts & AI actions|Prompts]] — the prompt actions a profile can bind as an override.
- [[Wayland notes|Wayland-Notes]] — full setup for window providers and browser URL detection.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Profiles screenshots (list, overrides, advanced, live context). |
| 2026-06-17 | Removed unused screenshot placeholders. |
| 2026-06-17 | Documented per-profile Hotkey behavior (Start dictation / Process selected text) and folded Style preset, Cleanup override, and Developer formatting override into Overrides. |
| 2026-09-07 | v0.13.1: profile hotkeys are validated (unparseable chords, conflicts, missing prompt-action target) and inactive bindings are listed with a reason; save failures are surfaced. |
| 2026-09-11 | v0.14.1: added app-and/or-website matching and ordered input-language overrides. |
| 2026-10-19 | v0.18.0: documented the per-profile Memory Recall choice. |
| 2026-10-25 | v0.19.0: the editor stacks each setting's value under its label so it fits narrow windows and longer languages; new screenshots. |
| 2026-10-30 | v0.19.1: the Task and Language overrides show labels, Activation shows its state once, and Revert browser URL detection shows its result. |
