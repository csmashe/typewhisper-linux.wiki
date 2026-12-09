# Wayland Notes

Wayland locks down the synthetic input and window introspection that desktop dictation relies on, so TypeWhisper uses compositor-native paths and a few one-click setup helpers. This page consolidates the Wayland-specific guidance for hotkeys, typing, window detection, browser URL detection, and tray icons.

## Global hotkeys

On Wayland the global dictation shortcut uses an **evdev backend** that reads `/dev/input/event*` directly, so the configured shortcut fires regardless of which window has focus.

- It is **enabled by default**.
- It **needs read access to keyboard event nodes**. The first-run setup's **Enable keyboard access** action installs a keyboard-scoped `uaccess` udev rule (`/etc/udev/rules.d/61-typewhisper-input.rules`) that grants your active session that access immediately — one admin prompt, no logout or reboot. The rule is narrower than the `input` group (keyboards only, session-scoped). On init systems without systemd-logind, it falls back to adding you to the `input` group, which needs a re-login.
- If the evdev path is unavailable, TypeWhisper falls back to the XDG portal, then to focused-only SharpHook.
- You can turn it off in Settings → Shortcuts to keep focused-only behavior.

See [[Global hotkeys|Global-Hotkeys]] for the activation modes and shortcut details.

## Keyboard input / typing backends

TypeWhisper selects a typing/paste backend per session:

| Session | Backend tried first | Notes |
| --- | --- | --- |
| wlroots (Hyprland, Sway) | `wtype` | Native virtual-keyboard protocol. `ydotool` is the fallback. |
| GNOME / KDE Wayland | `ydotool` | These compositors omit the wtype virtual-keyboard protocol, so `wtype` is the fallback. |
| X11 session | `xdotool` | The only backend on X11. |

> **`xdotool` is no longer part of the Wayland *typing* chain** — not even for XWayland apps. It drives XTEST, which reaches XWayland surfaces only, and nothing in the app can tell whether the focused surface is XWayland or native. Because `xdotool` exits `0` either way, keeping it in the chain meant TypeWhisper could report a successful insertion while the target received nothing. It was removed from the Wayland typing chain in v0.13.1. XWayland apps are covered by `wtype` / `ydotool` like any other window, since those inject at the compositor. This applies to typing and paste only — `xdotool` is still available as the last-resort *active-window* provider (see below).

`ydotool` requires its daemon to be running and your user to be in the `input` group. The [[Text insertion|Text-Insertion]] panel surfaces the current backend chain and offers a one-click setup flow for the `ydotool` daemon and `input`-group membership when needed.

## Active-window detection

Profile matching by process name (for example `firefox`, `code`, `soffice.bin`) needs TypeWhisper to know which window has focus. It picks a compositor-native provider per session:

| Session | Window provider |
| --- | --- |
| Hyprland | `hyprctl` |
| Sway | `swaymsg` |
| KDE Plasma | `kdotool` |
| GNOME Wayland | Window Calls extension |
| X11 session | `xdotool` |

`xdotool` is tried last on any session where it is installed, including Wayland. There it can only see XWayland windows, so on a native-Wayland surface it is a fallback rather than a real answer. It stays in the chain because a missing answer is worse than a partial one — but note that the detected process feeds more than [[Profiles]] matching: it also decides whether the target is treated as a terminal, how multi-line text is delivered, and whether paste goes out as `Ctrl+V` or `Ctrl+Shift+V`. On GNOME Wayland, installing the Window Calls extension is what actually fixes this.

On GNOME Wayland there is no built-in way for an unprivileged app to ask "what's the active window." Install the user-level **Window Calls** GNOME Shell extension from <https://extensions.gnome.org/extension/4724/window-calls/> (the [[Profiles]] section has an **Install Window Calls extension** button that opens this page when the extension is missing), then restart TypeWhisper — no logout required. Before v0.19.2 the button opened Window Calls Extended (4974) instead. Both give active-window detection, but only Window Calls has the window geometry the learned-correction toast uses to appear on the monitor you corrected in.

Without the extension, GNOME Wayland users can still use URL-only profile rules and any global (no-match) profile, but app-name matching will not fire.

## Browser URL detection for profile rules

URL-based profile rules (`mail.google.com`, `*.github.com`, etc.) need TypeWhisper to know the current page address. Since v0.20.0 the TypeWhisper browser extension can report it, with no accessibility setup (see [[Profiles|Profiles#press-enter-and-the-browser-extension-v0200]]). Without the extension, TypeWhisper reads the browser's address bar. On Wayland synthetic-input shortcuts are blocked by the compositor, so TypeWhisper walks the browser's AT-SPI accessibility tree — which only works if the browser is exposing it.

The [[Profiles]] section has an **Enable browser URL detection** button that:

- Writes `~/.config/environment.d/typewhisper-accessibility.conf` setting `MOZ_ENABLE_ACCESSIBILITY=1` and `GTK_MODULES=gail:atk-bridge` for Firefox-family browsers.
- Patches user-local `.desktop` launchers, setting `MOZ_ENABLE_ACCESSIBILITY=1` for Firefox-family browsers and `--force-renderer-accessibility` for Chromium-family browsers.
- Backs up any non-owned user `.desktop` files under `~/.local/share/typewhisper/launcher-backups/` so the integration can be removed cleanly without losing customizations.

**Firefox additionally needs the lazy-init gate flipped.** Modern Firefox refuses to register on AT-SPI until accessibility is forced on:

1. Open `about:config` and accept the warning.
2. Search for `accessibility.force_disabled`.
3. Change the value from `0` to `-1`.
4. Restart Firefox. Verify via `about:support` — the Accessibility section should say `Activated: Yes`.

### Diagnostics

The Error Log on the [[About]] page records a one-line AT-SPI walk diagnostic per unique state, for example:

```text
AT-SPI URL walk: process=firefox matched-app='Firefox' nodes-walked=N best-score=... result=...
```

`matched-app=none` means the browser isn't exposing AT-SPI; `result=null` with a non-null `best-score` means the walker reached the address bar but didn't recognize it.

## GNOME tray icons

GNOME Shell does not show AppIndicator/KStatusNotifier tray icons by default. Install and enable the AppIndicator extension if you want TypeWhisper's tray menu/icon in the top bar:

```bash
sudo dnf install -y gnome-shell-extension-appindicator
gnome-extensions enable appindicatorsupport@rgcjonas.gmail.com
```

If `gnome-extensions enable` reports that the extension does not exist right after installation, log out and back in so GNOME Shell reloads system extensions, then run the enable command again. Restart TypeWhisper after the extension is loaded. See [[Desktop integration|Desktop-Integration]] for more on the tray.

## Hyprland changes (v0.19.3)

- `wtype` is skipped for XWayland windows, detected with `hyprctl activewindow -j`, because XWayland ignores its keymap. See [[Text Insertion|Text-Insertion]].
- The global hotkey comes back after unlocking hyprlock, which never reports its lock state to logind. See [[Global Hotkeys|Global-Hotkeys]].

## Sway and clipboard changes (v0.19.4)

- On Sway, `wtype`'s paste shortcut is skipped for native GTK3 windows, which ignore its modifiers. Set up `ydotool` to get auto-paste there; without it the text is left on the clipboard. See [[Text Insertion|Text-Insertion]].
- On GNOME and Hyprland, a clipboard owned by an XWayland app that only offers COMPOUND_TEXT is read and restored after a paste.
- The active-window snapshot now carries the window's PID on Hyprland, Sway, GNOME and KDE, so a browser URL is only read from the focused instance. See [[Profiles]].

## Clipboard, wtype and focus changes (v0.20.0)

- **Rich clipboards are restored** after Auto and Clipboard paste on compositors with a data-control protocol (`ext_data_control_v1` or wlroots data-control): every format is read with `wl-paste` and served back by TypeWhisper until another app copies something. GNOME has no data-control, so there the restore is still skipped. See [[Text Insertion|Text-Insertion#clipboard-cursor-context-and-paste-lock-v0200]].
- **`wtype` in Chromium and Electron** no longer types punctuation on keycodes Chromium reads as Escape or Backspace, which could delete the letter before a period.
- **Paste lock to a window.** Wayland can't re-activate a window, so a dictation locked to the window it started in pastes only while that window still has focus; otherwise the text stays on the clipboard.
- **KDE with several monitors.** Closing the Recent Transcriptions palette on a monitor with no other window now gives focus back to the original window instead of leaving the pick on the clipboard.

## Related pages

- [[Global hotkeys|Global-Hotkeys]] — activation modes and the evdev backend.
- [[Text insertion|Text-Insertion]] — typing/paste backends and the one-click setup flow.
- [[Profiles]] — app-name and URL rules that depend on the providers above.
- [[Desktop integration|Desktop-Integration]] — tray, autostart, and single-instance behavior.
- [[Troubleshooting]] — symptom-based fixes for Wayland issues.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-23 | v0.10.0: global-hotkey keyboard access is now granted by a keyboard-scoped `uaccess` udev rule (immediate, no logout) instead of `input`-group membership. |
| 2026-09-07 | v0.13.1: `xdotool` is no longer part of the Wayland typing chain (XTEST reaches only XWayland and can report false success), and the X11-only rows are labelled as such. |
| 2026-11-07 | v0.19.2: the Window Calls link points at extension 4724; Window Calls Extended lacks the geometry the toast uses. |
| 2026-11-17 | v0.19.3: Hyprland XWayland typing and the hyprlock hotkey fix. |
| 2026-11-24 | v0.19.4: Sway GTK3 paste, COMPOUND_TEXT clipboards, and window PIDs for browser URLs. |
| 2026-12-09 | v0.20.0: rich clipboard restore over data-control, the wtype Chromium keycode fix, the window-only paste lock, the KDE multi-monitor palette fix, and the browser extension as a URL source. |
