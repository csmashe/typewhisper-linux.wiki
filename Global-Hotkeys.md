# Global Hotkeys

Global hotkeys let you trigger TypeWhisper from any application without bringing the app to the foreground. This page covers the available hotkeys, the Shortcuts settings panel, and how global hotkey detection works on Wayland.

![The Shortcuts panel: evdev backend status, the global-on-Wayland toggle, the main dictation hotkey, activation mode, and the prompt palette shortcut](images/global-hotkeys.png)

## Available hotkeys

| Hotkey | What it does |
| --- | --- |
| Main dictation hotkey | The one global hotkey that starts/stops dictation (behavior depends on your activation mode). |
| Prompt palette hotkey | Optional hotkey that opens the prompt palette. |
| Recent-transcriptions palette | Opens the palette of recent transcriptions. |
| Copy-last-transcription | Copies your most recent transcription. |
| Read-last-transcription (v0.16.0) | Reads your most recent transcription aloud through the speech feedback service. Press again to stop; presses never queue, and nothing is written to History or the clipboard. Unassigned by default; takes part in the shortcut collision checks like every other binding. |
| Paste-last-transcription (v0.18.0) | Inserts your most recent transcription again, using the per-app insertion rules. It fires when you release the whole chord, so the paste is not combined with keys you still hold. Terminals get Ctrl+Shift+V, and multiline text is never typed line by line; when no window information is available (Wayland without a window provider), multiline text is only copied. It adds no History entry and makes no LLM call, and is refused with a message while a dictation, transform or prompt action is running or the recorder holds the microphone. Unassigned by default. Also in the tray menu. |
| Transform-selection | Voice-edits the text currently selected in another application. |

See [[Dictation]] for how the main hotkey behaves in Toggle, Push to talk, and Hybrid activation modes.

![The recent-transcriptions palette, opened with its hotkey: a searchable list of your recent transcriptions](images/recent-palette.png)

## Status block

The top of the Shortcuts panel reports what the active hotkey backend can actually do, so you know whether your hotkey fires globally before you rely on it:

| Field | What it shows |
| --- | --- |
| Active | The active backend's display name. |
| Display server | Your session type (`wayland`, `x11`, …). |
| Capture scope | **Global (works in any focused window)** or **Focused only (TypeWhisper window)**. |
| Press/release support | Whether the backend can deliver key-release events (needed by Push to talk and Hybrid). |

### Keyboard-access banner

On Wayland, when TypeWhisper can't yet read keyboard event nodes, a banner explains that the evdev backend needs read access to `/dev/input/event*` and offers an **Enable keyboard access** action. Approving its single admin prompt installs a keyboard-scoped `uaccess` udev rule at `/etc/udev/rules.d/61-typewhisper-input.rules` that grants your **currently active session** read access to keyboard devices immediately — no logout, no reboot. The rule is narrower and more secure than joining the `input` group: it is scoped to keyboards (not mice/touchpads) and to your session.

On init systems without systemd-logind (Devuan, Alpine without elogind) `uaccess` has no effect, so the rule's `GROUP="input"` fallback applies and setup adds you to the `input` group instead — that grant only takes effect after you **log out and back in**, and TypeWhisper tells you when a re-login is needed. See [[Wayland notes|Wayland-Notes]].

The `input`-group fallback is used **only when no seat manager is present**. If systemd-logind or elogind *is* running and the keyboard-access check still fails afterwards, setup reports an actionable error rather than granting the much broader `input` group — that group would give read access to every input device, permanently, which is not something to fall back into by accident.

Setup also **refuses to touch a file it does not own**. If `/etc/udev/rules.d/61-typewhisper-input.rules` already exists as a symlink, as a non-regular file, or as a regular file without TypeWhisper's ownership marker on its first line, the privileged script aborts and explains why instead of overwriting it. Removal re-checks that marker before deleting, so a foreign file that merely mentions TypeWhisper somewhere in its body is left alone.

### Capability-mismatch warning

If the active backend can only deliver key presses (no releases) while your activation mode is **Push to talk** or **Hybrid** — both of which need release events — a warning appears suggesting you switch to **Toggle** or enable a backend that supports press+release.

## Shortcuts settings panel

![The GNOME auto-setup flow: the gsettings binding preview, the Set up automatically and Remove integration buttons, and the manual command to copy](images/global-hotkeys-autosetup.png)

### Auto-setup

The Shortcuts settings panel includes per-desktop shortcut writers with a one-click auto-setup flow. This registers your configured TypeWhisper hotkey with the active desktop environment so you do not have to hand-edit config files. A preview shows exactly which lines will be added — **your existing shortcuts are preserved** — and a **Remove integration** button undoes the binding. Auto-setup is offered only when a writer matches your detected desktop.

The binding it writes matches your **activation mode**, not just your key. Toggle mode gets a single bind; Push to talk and Hybrid need press *and* release binds, which not every desktop can express — where a writer cannot, the panel says so ("*can't install a native shortcut for Push to talk mode*") and points you at Toggle mode or TypeWhisper's own hotkey instead of installing a bind that behaves differently from what you configured. `Meta` is also written as `Meta`: the GNOME, Hyprland, and Sway writers used to convert it to `Alt`, so a `Meta`-based shortcut ended up bound to a different chord.

#### When the integration goes stale

Change your hotkey or activation mode after installing a desktop shortcut and the old bind is still the one the desktop knows about — and, being a desktop-level bind, it can stay authoritative over TypeWhisper's own. Since v0.13.1 the panel detects this and shows **⚠ Desktop dictation integration is out of date** together with a **Refresh desktop integration** action that rewrites the bind to match your current settings. If your new mode is one the writer cannot express, it says that instead, so you can switch modes or remove the integration.

Where the writer applies the binding immediately — GNOME, Hyprland, and Sway — the handover completes there and then. KDE's writer needs a session restart before the binding is live, and any writer can report a deferred result. In that case the panel says so: TypeWhisper keeps managing dictation until the new bind loads, and restarting only the app before the desktop has reloaded can briefly leave you with either no working shortcut or two handlers for it.

### Bind a custom shortcut manually

For desktops without auto-setup (or if you prefer), bind any key combination to the copyable command:

```
typewhisper
```

When TypeWhisper is already running, invoking this command toggles dictation in the existing instance rather than launching a second copy. The panel shows per-desktop instructions for **GNOME**, **KDE**, **Hyprland**, **Sway**, **XFCE**, **Cinnamon**, and **MATE** (falling back to generic guidance otherwise).

On **Hyprland** and **Sway**, which support separate press/release binds, the panel additionally offers a true push-to-talk pair (copyable individually or together):

```
# Hyprland
bind  = CTRL SHIFT, SPACE, exec, typewhisper record start
bindr = CTRL SHIFT, SPACE, exec, typewhisper record stop

# Sway
bindsym --no-repeat $mod+space exec typewhisper record start
bindsym --release   $mod+space exec typewhisper record stop
```

## Wayland global hotkey detection

On Wayland, TypeWhisper detects global hotkeys through an evdev backend that reads `/dev/input/event*` directly. Because it reads input devices directly, the configured shortcut fires regardless of which window has focus.

- **Enabled by default.**
- **Requires** read access to keyboard event nodes, granted by the keyboard-scoped `uaccess` udev rule the first-run setup installs (applied to the active session immediately — no logout — with `GROUP="input"` as the fallback on init systems without logind).
- **Fallback chain:** if the evdev path is unavailable, it falls back to the XDG portal, then to focused-only SharpHook.
- **Can be turned off** from Settings → Shortcuts to keep focused-only behavior.

### Behavior when the session locks

Because the evdev backend reads keyboard devices directly, it is explicitly stood down while your session is locked or inactive. TypeWhisper tracks your login session through logind and, on lock:

- **Closes the keyboard file descriptors immediately.** Revoking a device's udev ACL does not affect a descriptor that is already open, so they are closed rather than relied on being revoked. They are re-opened when you unlock.
- **Rejects starting a dictation**, including via the [[HTTP API|HTTP-API]] and the [[CLI]].
- **Aborts a recording that is already running**, and suppresses text insertion and spoken commands — on every backend, not just evdev, so this holds on X11/SharpHook sessions too.

On hosts without logind, there is no lock signal to act on and the previous always-active behavior applies.

### Giving the access back

Since v0.13.1 the grant is reversible from inside the app. When you turn **Read keyboard events globally on Wayland** off, the setup panel reports *"Focused-only shortcut active — raw keyboard reads are turned off in Shortcuts."* — and if the udev rule or the `input`-group membership TypeWhisper added is still in place, it says so and offers a **Revoke keyboard access** action instead of quietly leaving the privilege behind.

Revoking removes the TypeWhisper-owned udev rule and the `input`-group membership that TypeWhisper's own grant record accounts for. The rule takes effect immediately; group removal only leaves your current session after you log out and back in (or reboot), which the panel tells you. Membership you added yourself — or that an older TypeWhisper granted before it kept a record — cannot be attributed and so is left in place; remove it manually with `sudo gpasswd -d "$USER" input` if you want it gone. Revocation works from X11 too — the rule and the group grant are session-independent, so you can undo them wherever you are sitting.

Opting out is treated as a valid, finished configuration: setup no longer nags you for privileged keyboard access or blocks Finish because you chose focused-only shortcuts.

_The **Read keyboard events globally on Wayland** toggle is shown in the Shortcuts panel screenshot at the top of this page._

For more on Wayland-specific behavior and setup, see [[Wayland notes|Wayland-Notes]].

## Recording a shortcut (v0.19.0)

**Record keys** captures a shortcut by pressing it. Press **Esc** or cancel to stop. Unsupported keys and a shortcut already bound to another action get a message.

## Hotkey messages and saved chords (v0.19.2)

- **Ctrl+Alt+F1–F12 are refused** everywhere a shortcut can be set (Shortcuts, Profiles, Prompts, the wizard and the HTTP API profile toggle), with or without extra modifiers, because they switch the Linux virtual terminal. The editor says "Ctrl+Alt+F1–F12 switch the Linux virtual terminal and can't be used as shortcuts." A saved main hotkey with one of them resets to Ctrl+Shift+Space at startup; a saved prompt, profile or secondary hotkey is skipped, and the desktop shortcut integration won't install one. Ctrl+Alt+F13 and up, Ctrl+F9, Alt+F9 and Meta+Alt+F9 still work.
- A valid chord that another shortcut already uses now says "'Ctrl+Alt+J' conflicts with another shortcut." in **Shortcuts** and in the [[Setup Wizard|Setup-Wizard]], instead of "Could not parse…". The Prompt Palette chord gets the same message. Text that really doesn't parse still gets the parse hint.
- A dictation hotkey saved as **Ctrl+Shift+F9** is kept at startup. Before, startup took it for the old upstream default and reset it to Ctrl+Shift+Space. A blank hotkey still gets Ctrl+Shift+Space.
- When the wizard changes the dictation hotkey, **Shortcuts** shows the new chord straight away, without overwriting a chord you typed but haven't applied.

## Hotkey after unlocking hyprlock (v0.19.3)

On Hyprland, locking with hyprlock and unlocking again left the global hotkey dead until TypeWhisper restarted. hyprlock never sets logind's `LockedHint` or calls `unlock-session`, so the lock signal blocked input for good. TypeWhisper still blocks input as soon as a lock is requested, then re-reads `LockedHint` about 3 seconds later. If the locker hasn't confirmed the lock, input comes back, which means the hotkey works again while the screen is still locked. Lockers that set `LockedHint` (GNOME, KDE) keep the hotkey blocked for the whole lock. Every block and re-enable is logged. On older builds, `on_unlock_cmd = loginctl unlock-session` in `hypridle.conf` works around it.

## Lone typing keys need a modifier (v0.20.0)

The hotkey backends listen passively, so a shortcut such as `Space` or `A` alone still typed into the focused app every time it fired. **Record keys** now refuses a lone letter, digit, editing or navigation key and says: "This key types or moves the cursor, so it needs a modifier such as Ctrl, Alt, Shift or Meta. Function keys and a single modifier work alone." Shortcuts saved before this keep loading.

## Related pages

- [[Dictation]] — activation modes for the main dictation hotkey.
- [[Wayland notes|Wayland-Notes]] — evdev backend, the keyboard `uaccess` rule, and portal fallbacks.
- [[Desktop integration|Desktop-Integration]] — autostart and tray behavior.
- [[Prompts]] — actions surfaced through the prompt palette.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Shortcuts panel and auto-setup screenshots. |
| 2026-06-17 | Added recent-transcriptions palette screenshot. |
| 2026-06-17 | Documented the Status block (backend/display server/scope/press-release), the input-group banner and command, the capability-mismatch warning, the manual custom-shortcut flow (incl. XFCE/Cinnamon/MATE and Hyprland/Sway push-to-talk binds), and the auto-setup preview and Remove-integration action. |
| 2026-06-23 | v0.10.0: replaced the input-group banner with the **Enable keyboard access** flow — a keyboard-scoped `uaccess` udev rule that applies to the active session immediately (no logout), with `input`-group fallback only on non-logind systems. |
| 2026-07-27 | v0.13.0: documented lock/inactive-session behavior (readers closed, dictation rejected, recording aborted), that the `input`-group fallback now requires proven seat-manager absence, and that setup refuses to overwrite a udev rule it does not own. |
| 2026-09-07 | v0.13.1: documented the **Revoke keyboard access** action (and the limits of what it can attribute), the focused-only opt-out state, mode-aware auto-setup binds (and `Meta` no longer becoming `Alt`), and the stale-integration warning with its **Refresh desktop integration** action. |
| 2026-10-04 | v0.16.0: added the read-last-transcription shortcut. |
| 2026-10-19 | v0.18.0: the Paste last transcription shortcut. |
| 2026-10-25 | v0.19.0: added the shortcut recorder. |
| 2026-11-07 | v0.19.2: Ctrl+Alt+F1–F12 refused, collision messages, Ctrl+Shift+F9 kept at startup, and Shortcuts follows the wizard. |
| 2026-11-17 | v0.19.3: the hotkey comes back after unlocking hyprlock. |
| 2026-12-09 | v0.20.0: the shortcut recorder refuses a lone typing key. |
