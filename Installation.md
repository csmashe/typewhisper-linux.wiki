# Installation

TypeWhisper for Linux ships as four prebuilt release formats and can also be built from source or installed as a user-level desktop app. Pick the format that fits your distribution and root preference.

![The TypeWhisper application icon, installed under the system icon theme and shown by your application menu / dock](images/app-icon.png)

## Prebuilt releases

Tagged releases on [GitHub Releases](https://github.com/csmashe/typewhisper-linux/releases) ship four formats for `linux-x64`. All four bundle the self-contained .NET runtime and the Linux plugins.

| Format | Filename | Where it installs | Install command / notes |
| --- | --- | --- | --- |
| AppImage | `TypeWhisper-<version>-x86_64.AppImage` | Anywhere — run the file directly | Portable, no install step. `chmod +x` and double-click or run from a terminal. |
| Debian / Ubuntu `.deb` | `typewhisper_<version>_amd64.deb` | `/opt/typewhisper` with `/usr/bin/typewhisper` and `/usr/bin/typewhisper-cli` wrappers | `sudo apt install ./typewhisper_<version>_amd64.deb`. Recommends `libpulse0`, `pulseaudio-utils`, `playerctl`, `xdotool`. |
| Fedora / RHEL `.rpm` | `typewhisper-<version>-1.x86_64.rpm` | `/opt/typewhisper` with `/usr/bin/typewhisper` and `/usr/bin/typewhisper-cli` wrappers | `sudo dnf install ./typewhisper-<version>-1.x86_64.rpm`. Recommends `pulseaudio-libs`, `pulseaudio-utils`, `playerctl`, `xdotool`. |
| Tarball | `typewhisper-linux-x64-<version>.tar.gz` | User-local: `~/.local/share/TypeWhisper` + `~/.local/bin/typewhisper` symlink | No root required. Extract, then `./install.sh` (or `./install.sh --uninstall` to remove). |

### What each bundle includes

Every release format bundles the self-contained .NET runtime and the Linux plugins, so you do not need .NET installed to run TypeWhisper. The **.NET 10 SDK is only needed if you are building from source.**

Since v0.13.1 every format also bundles the **`typewhisper-cli`** API client. The `.deb` and `.rpm` put it on your `PATH`; in the AppImage and tarball it sits inside the app payload at `<install root>/Cli/typewhisper-cli`, and General settings can install a per-user launcher. See [[CLI]].

Since v0.20.0 the `.deb` and `.rpm` also install `typewhisper-cli` tab completion for bash, zsh and fish. AppImage and tarball users get bash and fish completion from the **Install** button in General settings. See [[CLI|CLI#tab-completion-v0200]].

Bundling the CLI would have added 70 MB of duplicated .NET runtime; trimming brings it to 17 MB. Measured across the v0.13.1 beta builds, that took the installed footprint from about 342 MB to 286 MB and the `.rpm` from 102 MB to 83 MB — a before/after within this release's own packaging work, not a comparison against v0.13.0, which bundled no CLI at all.

The `.deb` and `.rpm` now **declare** ALSA and JACK (`libasound2`, and `libjack-jackd2-0 | libjack0 | pipewire-jack` — the RPM matches by soname, so `pipewire-jack` or `jack-audio-connection-kit` both satisfy it). The bundled PortAudio links against both; a normal desktop already has them through PipeWire, but a minimal install did not, and the app aborted at startup instead of reporting the problem. Audio enumeration and playback now degrade with an explanation if the libraries really are missing.

Optional desktop helpers (`pactl`, `playerctl`, `wtype` / `ydotool` / `xdotool`, `wl-copy` / `xclip`, `pw-play` / `paplay` / `aplay`, `espeak-ng`) are not bundled — install them through your distribution. See [[Requirements]] for what each helper enables.

![TypeWhisper's main window on first launch — the Dashboard view](images/dashboard.png)

## Build from source

You need the .NET 10 SDK to build from source. See [[Requirements]] for the full list.

1. Clone the repository:
   ```bash
   git clone https://github.com/csmashe/typewhisper-linux.git
   cd typewhisper-linux
   ```

2. Build:
   ```bash
   dotnet build
   ```

3. Run from source:
   ```bash
   dotnet run --project src/TypeWhisper.Linux
   ```

## Install as a desktop app

To install a clickable launcher with an icon for the current user, run:

```bash
./scripts/install-linux-app.sh
```

This script:

- publishes `src/TypeWhisper.Linux` as a self-contained Linux app
- bundles Linux plugins into the published output
- installs the app into `~/.local/share/TypeWhisper`
- creates `~/.local/share/applications/typewhisper.desktop`
- registers the application icon under the user icon theme

To remove that user-level install:

```bash
./scripts/uninstall-linux-app.sh
```

### Uninstalling keeps your data

By default, uninstall removes only the app payload and **preserves your data** — `Audio/`, `Data/`, `PluginData/`, `Plugins/`, and your settings all survive. This means an in-place reinstall or update does not cost you your recordings, history, plugin API keys, or user-installed plugins.

To delete that data as well, pass `--purge` (or `--all`):

```bash
./scripts/uninstall-linux-app.sh --purge
```

The tarball installer behaves the same way — `./install.sh --uninstall` keeps your data, and `./install.sh --uninstall --purge` removes it too. See [[Data and file paths|Data-and-File-Paths]] for exactly what lives where.

## After installing

Regardless of which package format you choose, two pieces still need per-distro setup steps:

- The **Wayland typing backend** — `ydotool` on GNOME/KDE Wayland, `wtype` on wlroots compositors.
- **Wayland global hotkeys** — the keyboard `uaccess` udev rule for the evdev backend (one admin prompt, no logout; installed by the **Enable keyboard access** action).

On first launch, the **[[Setup Wizard|Setup-Wizard]]** opens automatically and can run those per-session setup steps for you.

See [[Wayland notes|Wayland-Notes]] for the per-distro steps, and [[Global hotkeys|Global-Hotkeys]] for hotkey setup. Once installed, head to the [[Quick Start|Quick-Start]] for a first-run walkthrough.

---

## Dependencies added in v0.19.0

The `.deb` and `.rpm` packages now depend on the system SQLite library (`libsqlite3-0`, `libsqlite3.so.0`) for the Wispr Flow dictionary import, and suggest a Noto CJK font for the Japanese and Chinese interface (`fonts-noto-cjk`, `google-noto-sans-cjk-fonts`). The AppImage and tarball use the system SQLite if present.

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added main-window screenshot. |
| 2026-06-17 | Added application-icon image. |
| 2026-06-17 | Linked the Setup Wizard page. |
| 2026-06-17 | Corrected sound-feedback helpers to `pw-play` / `paplay` / `aplay`. |
| 2026-06-23 | v0.10.0: Wayland global hotkeys now use the keyboard `uaccess` udev rule instead of `input`-group membership. |
| 2026-07-27 | v0.12.1: documented that uninstall and in-place reinstall preserve user data by default, with `--purge` to remove it. |
| 2026-09-07 | v0.13.1: `typewhisper-cli` now ships in every format (on `PATH` for `.deb`/`.rpm`); documented the ALSA/JACK package dependencies and the smaller installed footprint. |
| 2026-10-25 | v0.19.0: noted the SQLite dependency and the suggested CJK font. |
| 2026-12-09 | v0.20.0: the `.deb` and `.rpm` install CLI tab completion for bash, zsh and fish. |
