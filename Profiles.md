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
| On-screen Context Override (v0.19.2) | Use global default, Enabled or Disabled for on-screen text as cleanup reference. See [[Text Cleanup|Text-Cleanup]]. |
| Clipboard Context Override (v0.19.2) | Use global default, Enabled or Disabled for clipboard text as cleanup reference. |
| Press Enter after inserting (v0.20.0) | **When I say “press enter”** (default), **Never** or **Always**. See [below](#press-enter-and-the-browser-extension-v0200). |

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

URL-pattern rules need the current page address. Since v0.20.0 the TypeWhisper browser extension can report it (see [below](#press-enter-and-the-browser-extension-v0200)); otherwise they need browser-side AT-SPI accessibility enabled. The Profiles section has an **Enable browser URL detection** button that patches the relevant launchers and writes the environment file. Firefox additionally needs the `accessibility.force_disabled` flip in `about:config` (set it from `0` to `-1`, then restart Firefox). See [[Wayland notes|Wayland-Notes]] for the complete walkthrough.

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

## Website matching and URL detection (v0.19.2)

- **Unicode and punycode domains match.** A pattern saved as `bücher.test` matches `https://xn--bcher-kva.test` and the other way round, including subdomains and `*.` wildcards. IP addresses are compared as before.
- **URL capture is more reliable.** Unicode addresses are decoded correctly, Chrome launched as `google-chrome` is recognized, the address bar is found with one accessibility query, a freshly started Chrome on KWin and Firefox's address bar both return a URL, and a URL-like field on the page is no longer mistaken for the address bar.
- **Packaged Firefox, Fedora's Chromium and localhost.** Mozilla's packaged Firefox runs as `firefox-bin`, and Fedora's Chromium as `chromium-browse` / `chromium-browser`; both are now recognized as browsers, so their URLs are read. A local page shown as `localhost:19797/path` counts as a URL too.
- **The right tab's URL.** Dictation always reads the address bar instead of a cache keyed on the window title, so two tabs with the same title no longer share a URL. If the window or tab changes while the URL is read, the URL is dropped rather than recorded against the wrong tab. The live-context view still uses the cache.
- **Partial browser setup is reported.** If **Enable browser URL detection** can't write a Firefox profile's `user.js`, the panel names the profile and says to fix the folder's permissions and click the button again. A `user.js` with a UTF-8 BOM comes back byte for byte after setup and removal, and a file that isn't UTF-8 is left alone and listed as not reverted.
- **Small windows.** The browser-setup buttons and **Install Window Calls extension** wrap inside an 800×600 window instead of running off the edge.

## Browser URL setup messages (v0.19.3)

- If a Firefox profile's `user.js` isn't UTF-8 (for example UTF-16), **Enable browser URL detection** now says the file was left unchanged and needs to be saved as UTF-8, instead of telling you to check that the folder is writable. A UTF-16 `user.js` is no longer counted as enabled, since Firefox can't read it.
- The status after Enable or Revert, the confirmation dialogs' step lists, and the revert summary (removed launchers, cleaned and skipped Firefox profiles) are shown in the interface language, and a shown result rewords itself when you switch language. File and profile names stay literal.
- Built-in profile names follow the interface language unless you renamed them. History records store the profile id, so retrying a dictation still uses its profile after a rename.

## Browser instances and intranet URLs (v0.19.4)

- **The focused browser instance's URL only.** With two Firefox instances on the same window title and only one of them on the accessibility bus, focusing the other one used the first instance's URL, website profile and reference consent. The active-window snapshot now records the window's PID (X11, Hyprland, Sway, GNOME and KDE), and the URL lookup and screen-context harvest skip an app that belongs to a different instance of the same program. When the focused instance can't be tied to an app on the bus, the URL is unavailable, and no URL is guessed from the window title. On KDE, a window whose `kdotool getwindowpid` lookup fails or times out gets no URL and no screen context. Flatpak browsers still get their URL.
- **Chromium intranet addresses.** Chromium shows `http://qa-intranet:19837/page` as `qa-intranet:19837/page`, and a host without a dot was rejected, so URL rules for it never matched. A single-label host is now accepted when it has a port or a path. A bare word like `weather` is still treated as search text.

## Press Enter and the browser extension (v0.20.0)

**Press Enter after inserting** sets when a profile's dictations are submitted:

| Choice | Behavior |
| --- | --- |
| When I say “press enter” | The default and the previous behaviour: Enter is sent only when the dictation ends with a spoken "press enter". |
| Never | A spoken "press enter" stays in the text as words. |
| Always | Enter follows every dictation that inserted text, for example in a chat or terminal. A spoken "press enter" still submits. |

**Always** skips Enter after empty text, after a failed post-processing step, and after Medium or High cleanup fell back to Light, so a provider outage can't send uncleaned text into a chat or run it in a terminal. Enter still waits for the paste to land and checks that focus hasn't moved. Text processing and [[History]] retry follow the profile's choice.

**Browser extension.** The TypeWhisper browser extension for Chrome and Firefox can report the active tab through the [[HTTP API|HTTP-API#browser-extension-v0200]]. While a current report exists, website profiles use its URL instead of reading the address bar, also in browsers the address-bar read doesn't know, and on Wayland without browser accessibility. Install it from **Settings → General → Integrations → Browser extension** (see [[General settings|General-Settings]]). The **URL Patterns** field is now always shown, and the browser status says the page address can come from the extension or from browser accessibility; before, the field was hidden until accessibility was set up.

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
| 2026-11-07 | v0.19.2: reference context overrides, Unicode/punycode matching, packaged Firefox/Fedora Chromium/localhost URLs, per-tab URLs, partial browser-setup reporting and wrapping setup buttons. |
| 2026-11-17 | v0.19.3: non-UTF-8 user.js message, localized browser setup and revert results, localized built-in profile names. |
| 2026-11-24 | v0.19.4: URLs only from the focused browser instance, and Chromium single-label intranet hosts. |
| 2026-12-09 | v0.20.0: the Press Enter after inserting setting, website profiles from the browser extension, and the always-visible URL patterns field. |
