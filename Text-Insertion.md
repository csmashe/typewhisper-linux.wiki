# Text Insertion

Text insertion controls how transcribed text reaches the application you are dictating into. TypeWhisper lets you pick a strategy per application and includes a Smart Auto mode that adapts to browsers, terminals, and Wayland sessions.

![The Text insertion panel: session detection (GNOME / Wayland / wl-clipboard), the backend chain status (xdotool, wtype, ydotool), and the ydotool integration setup](images/text-insertion.png)

## Per-app strategies

You set an insertion strategy per application, keyed by process name:

| Strategy | Behavior |
| --- | --- |
| Auto | Smart per-target selection (see below). |
| Clipboard Paste | Copies the text and pastes it into the target. |
| Direct Typing | Types the text character by character. |
| Copy Only | Copies the text to the clipboard without inserting it. |

Auto-paste includes retry handling and clipboard preservation so your existing clipboard contents are restored after a paste.

### How a clipboard paste is sequenced

Clipboard paste on Wayland is asynchronous — the target reads the selection when it gets around to it, not when the keystroke arrives — so the paste path is ordered explicitly rather than by fixed delays:

1. **The clipboard is read back before `Ctrl+V` is sent**, confirming it actually serves the dictated text (and re-setting it once if not). This makes the target process the selection offer before the keystroke, and it also catches a silently-failed clipboard write, which would otherwise paste your *previous* clipboard contents into the document.
2. **Auto-enter waits for the paste to land before sending Enter.** Otherwise Enter can overtake an in-flight paste and submit an empty or stale field, with the dictated text arriving in the next message or being lost.
3. **Your previous clipboard is restored only after the paste is confirmed**, watched through an AT-SPI text-changed signal armed before `Ctrl+V` rather than after a fixed delay that could overwrite a transfer still in progress. An ownership check avoids clobbering a clipboard you changed yourself in the meantime.

When AT-SPI isn't running, steps 2 and 3 fall back to the previous floor delay. No extra delay is introduced by this ordering — the floor simply moves ahead of Enter.

Multi-line text going into a **terminal** is routed through clipboard paste rather than direct typing, so embedded newlines can't be delivered as a series of Enter keystrokes that execute each line. When the paste keystroke can't be sent, TypeWhisper says so — *"Copied to clipboard. Paste into the terminal with Ctrl+Shift+V."* — instead of leaving you to guess whether anything happened.

Two v0.13.1 corrections to this path:

- **Confirmation is specific to the paste.** Any text change in the same app used to count as proof the paste landed; an unrelated change (a chat message arriving, a timestamp updating) could confirm a paste that never happened.
- **Non-text clipboard contents are disclosed, not silently mangled.** If your clipboard held an image or another rich format, TypeWhisper cannot put it back as text, so it now tells you the clipboard could not be preserved rather than quietly restoring a lossy text copy.

Clipboard and injector helper processes also run under timeouts, so a wedged `wl-copy` or `ydotool` cannot hang insertion indefinitely.

_The per-app strategy editor (process name → Auto / Clipboard Paste / Direct Typing / Copy Only) lives in the **App insertion strategies** row on the [[Dictation]] settings page._

## Smart Auto behavior

When a target uses the **Auto** strategy, TypeWhisper picks per-target:

- Types **directly into supported browsers** — but falls back to clipboard paste when the window title looks like a webmail composer.
- Types **directly into terminals and the Codex CLI**, where a synthesized Ctrl+V is not interpreted as paste.
- On **Wayland sessions where the focused app can't be identified**, prefers **direct typing for ASCII** text and **clipboard paste for non-ASCII** text.
- Since v0.19.2 browsers, terminals and Codex windows are only typed into when the text is ASCII or the typing chain can type Unicode (`wtype`, `xdotool`). With `ydotool`, which drops non-ASCII characters and still reports success, non-ASCII text is pasted instead (Ctrl+Shift+V in terminals). On X11, `xdotool` can drop characters such as the é in "café" in Firefox and gnome-terminal, so Auto no longer trusts it with non-ASCII text either. xterm has no default paste shortcut, so for xterm such text stays on the clipboard and the notice says so.

## Backend chain and setup

_The resolved backend chain and the one-click `ydotool` / `input`-group setup are shown in the screenshot at the top of this page._

The Text-insertion settings panel surfaces the current backend chain for your session and offers a one-click setup flow for the `ydotool` daemon and `input`-group membership when those are needed. Since v0.19.1, when the ydotool test keystroke fails, the panel points at **Set up ydotool**, which grants only your session access to `/dev/uinput`, rather than at joining the `input` group.

The privileged part of `ydotool` setup **refuses to modify files it does not own**. Both of its targets — the `/dev/uinput` udev rule and the `uinput` module-load file — are checked inside the privileged script immediately before writing: a symlink, a non-regular file, or a regular file lacking TypeWhisper's ownership marker causes setup to abort with an explanation rather than truncate whatever was there. If an existing file already achieves the goal, it's left alone and setup reports success.

## Tools

Text insertion relies on session-appropriate desktop tools:

| Purpose | Tools |
| --- | --- |
| Clipboard (X11) | `xclip` |
| Clipboard (Wayland) | `wl-copy` / `wl-paste` |
| Typing / paste backend (Wayland) | `wtype`, `ydotool` |
| Typing / paste backend (X11) | `xdotool` |

The right typing backend is selected per session. Since v0.13.1 `xdotool` is **not** used for typing or paste in a Wayland session at all, including for XWayland apps: it drives XTEST, which cannot reach native Wayland surfaces, yet exits `0` either way — so keeping it in the chain meant an insertion could be reported as successful when nothing arrived. (It is still used as a last-resort active-window provider on Wayland, where it can only see XWayland windows. A wrong answer there is not harmless: the detected process also drives profile matching, whether the target is treated as a terminal, how multi-line text is delivered, and whether paste is sent as `Ctrl+V` or `Ctrl+Shift+V`.) See [[Wayland notes|Wayland-Notes]] for which backend is tried first on wlroots compositors versus GNOME / KDE Wayland, and for the `ydotool` daemon and `input`-group requirements.

## Lock paste to the initial text field (v0.14.1)

Enable **Lock paste to the initial text field** in [[Dictation]] to remember the focused field when recording starts and restore it before pasting. This is useful when focus changes while you dictate. If the field is no longer available or cannot be restored safely, the result stays on the clipboard instead of being pasted into the current field.

The option is off by default and needs a running AT-SPI listener. In this release that listener is enabled through **Learn corrections from other apps**, so that prerequisite also enables correction learning. The option is unavailable when the listener is not running. It depends on the target application's accessibility support and does not guarantee insertion into every application.

## One insertion at a time (v0.18.0)

Dictation, the prompt palette, prompt actions, transforms and paste-last used to be able to insert at the same moment and restore each other's clipboard. Insertions now run one at a time. A queued insertion checks again that the session is unlocked, and if it cannot re-activate its target window it only copies the text. Text inserted from the recent-transcriptions palette now follows the per-app strategy and terminal rules too.

## Unicode, focus changes and clipboard restore (v0.19.2)

- **Streamed command results.** A spoken command used to type its LLM answer chunk by chunk, so with `ydotool` accented letters, curly quotes and CJK text were lost. With `ydotool` or `xdotool` in the chain, commands now insert the finished result in one go: non-ASCII results are pasted, ASCII results are typed. You no longer see the answer appear chunk by chunk in browsers and Codex windows on GNOME and KDE Wayland or on X11. Setting the app to **Direct Typing** brings streaming back.
- **Focus moved before the result arrived.** The window focused when recording started is compared with the focused window right before auto-paste or auto-Enter. If they differ, the result goes to the clipboard instead. Spoken edits check the window before copying your selection, so another app's selection never reaches the AI provider, and cancel with "Edit canceled: focus moved to another window". With correction learning on, the focused field is checked too, so a result does not land in another field of the same window.
- **Recent Transcriptions on KDE.** After the palette closed, KWin focused TypeWhisper's main window and the pick was only copied. TypeWhisper now asks KWin to re-activate the window the palette was opened over, and falls back to the clipboard if that window can't be confirmed.
- **Clipboard restore.** Plain text copied from a native GTK app on KDE (which lists `SAVE_TARGETS`) or from an Xwayland app on GNOME (which lists `TARGETS`) is restored after a paste again. HTML, images and file lists still block the restore.

## Related pages

- [[Wayland notes|Wayland-Notes]] — typing backend selection and Wayland setup.
- [[Profiles]] — per-app and per-URL matching that pairs with insertion strategies.
- [[Dictation]] — where auto-paste fits in the dictation workflow.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Text insertion screenshot. |
| 2026-07-27 | v0.13.0: documented the clipboard-paste ordering (read-back before Ctrl+V, auto-enter gated on delivery, confirmed clipboard restore), terminal multi-line routing, and the fail-closed `ydotool` privileged setup. |
| 2026-09-07 | v0.13.1: `xdotool` dropped from the Wayland typing chain (still a last-resort active-window provider), paste confirmation narrowed to the actual paste, non-text clipboard contents disclosed instead of lossily restored, helper subprocesses time-bounded, and the terminal Ctrl+Shift+V fallback message documented. |
| 2026-09-11 | v0.14.1: documented opt-in focused-field paste and its accessibility/correction-learning prerequisite. |
| 2026-10-19 | v0.18.0: insertions are serialized, and the recent-transcriptions palette follows per-app rules. |
| 2026-10-30 | v0.19.1: the ydotool probe-failure advice points at setup, and GTK plain-text clipboards are restored after a Wayland paste. |
| 2026-11-07 | v0.19.2: Unicode-safe Auto typing and streamed commands with ydotool and xdotool, focus-moved checks, the KDE recent-palette focus return, and the SAVE_TARGETS/TARGETS clipboard restore. |
