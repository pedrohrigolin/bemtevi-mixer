# Bemtevi Mixer

> **Language / Idioma:** **[🟢 English]** | [Português](README.md)

I needed an audio mixer for XFCE because I didn't like the native options and couldn't find anything satisfactory. Since it's a straightforward application to build — something any AI can put together — I had it generated and I'm sharing it for anyone in the same situation.

> **Development note:** this project was built entirely with AI (**Claude** by Anthropic and **Gemini** by Google) — including all SVG icons, which were created by Gemini. I **did not review the code** and I have no experience developing this kind of application. However, it has been **extensively tested** across multiple scenarios, hardware platforms, architectures, and OS/desktop combinations (see [Tested Environments](#tested-environments)).

<p align="center">
  <img src="docs/preview_en.png" alt="Bemtevi Mixer interface preview" width="480">
</p>

## Table of Contents

- [What it does](#what-it-does)
- [Tested Environments](#tested-environments)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
  - [Main window](#main-window)
  - [Keyboard and mouse](#keyboard-and-mouse)
  - [Command line and single instance](#command-line-and-single-instance)
  - [System tray and volume popup (XFCE)](#system-tray-and-volume-popup-xfce)
- [Autostart (XFCE)](#autostart-xfce)
- [Language](#language)
- [How It Works Internally](#how-it-works-internally)
  - [Installed files](#installed-files)
  - [Custom SVG icons](#custom-svg-icons)
  - [Device detection and friendly names](#device-detection-and-friendly-names)
  - [GTK 3.18 and 3.20+ compatibility](#gtk-318-and-320-compatibility)
- [Uninstallation](#uninstallation)
- [License](#license)

---

## What it does

**Bemtevi Mixer** is a lightweight Python + GTK3 audio mixer for Linux systems running **PulseAudio** or **PipeWire** (via the `pipewire-pulse` compatibility layer).

- **Self-contained dark UI** — integrated dark titlebar (`Gtk.HeaderBar`) and fixed CSS colors, immune to light or dark system themes (preventing white button backgrounds or white titlebars).
- **Output device control** — lists every available audio output as an individual card with a volume slider, mute button, and one-click default device switching (automatically moving all active playback streams to the selected output).
- **Per-application control** — independent volume and mute controls for every application currently playing audio.
- **Custom SVG iconography** — 14 vector icons bundled directly in the package (no reliance on system icon themes), covering 5 volume states (`muted`, `0% unmuted`, `low`, `medium`, and `high`) plus device types (HDMI, S/PDIF, Bluetooth, USB, P2/AV, headphone/headset, and generic speaker).
- **Smooth keyboard and mouse navigation** — `↑`/`↓` arrows move focus linearly across controls (just like `Shift+Tab` / `Tab`), `←`/`→` arrows adjust volume in 1% steps, and mouse wheel / touchpad scroll also steps by 1%.
- **XFCE system tray and OSD popup** — on XFCE (X11) sessions, pins a dynamic tray icon with 1% scroll volume adjustment, a context menu, and a floating top-right OSD popup whenever the volume changes. On other desktop environments (such as KDE and GNOME), the tray icon is skipped and the app behaves as a regular window.
- **Real-time synchronization** — listens to audio server events on a background thread and immediately reflects volume changes made via media keys or other apps.
- **Single instance and `--minimized`** — uses a per-user Unix socket to ensure only one instance runs at a time, raising the existing window when launched again without `--minimized`.
- **English and Portuguese support** — language is automatically detected from the `LANG` environment variable.
- **Compatible with legacy and modern systems** — runs on anything from Python 3.5 + GTK 3.18 (such as Ubuntu Xenial 16.04) to modern distributions, with `pulsectl 24.12.0` bundled inside the `.deb` package.

---

## Tested Environments

Bemtevi Mixer has been tested across the following combinations (along with several others not listed here):

| Distribution | Kernel | Desktop Environment | Architecture |
|---|---|---|---|
| Ubuntu Xenial (16.04) | 3.4 | XFCE | ARM 32-bit |
| Debian Trixie (13) | 6.18 | KDE | x86 |
| Ubuntu Noble (24.04) | 6.17 | GNOME | x86 |
| Zorin OS | 6.18 | GNOME | x86 |
| Debian Trixie (13) | 6.18 | GNOME | ARM64 |
| Ubuntu Noble (24.04) | 6.18 | XFCE | ARM64 |

### General Compatibility

Although testing was performed on the environments above, since this is an `Architecture: all` package written in Python 3 + GTK3, it will **likely work** on any combination within the ranges below:

| Component | Expected Compatibility |
|---|---|
| **Distributions** | Ubuntu Xenial (16.04)+, Debian Stretch (9)+, and derivatives (Zorin OS, Linux Mint, Armbian, etc.) |
| **Desktop Environments** | XFCE, GNOME, KDE, and derivatives *(system tray icon and OSD popup are exclusive to XFCE on X11)* |
| **Kernel** | Linux 3.4+ |
| **Architectures** | Any architecture supported by Python 3 / GTK3 (`x86`, `x86_64`, `ARM 32-bit`, `ARM64`, etc.) |
| **Audio Server** | PulseAudio or PipeWire (with `pipewire-pulse`) |

---

## Requirements

- **Audio server:** PulseAudio or PipeWire with `pipewire-pulse`
- **System packages:**
  - `python3` (>= 3.5)
  - `python3-gi` (>= 3.18) or `python3-gobject`
  - `gir1.2-gtk-3.0`
  - `python3-gi-cairo` (or `python3-gi`)
  - `librsvg2-common` *(required so `GdkPixbuf` can decode `.svg` icons)*
- **`pulsectl`:** already bundled inside the `.deb` package (version `24.12.0`, installed under `/usr/lib/bemtevi-mixer`).

---

## Installation

Download [`bemtevi-mixer_1.0.0_all.deb`](https://github.com/pedrohrigolin/bemtevi-mixer/releases/download/v1.0.0/bemtevi-mixer_1.0.0_all.deb) and install it with `apt` (which automatically resolves dependencies, including `librsvg2-common`):

```bash
sudo apt install ./bemtevi-mixer_1.0.0_all.deb
```

If you prefer `dpkg` directly (or want to reinstall the same version over an existing installation):

```bash
sudo dpkg -i bemtevi-mixer_1.0.0_all.deb
sudo apt -f install
```

> **Integrity check:** the **SHA256** checksum for each release is available on the [Releases page](https://github.com/pedrohrigolin/bemtevi-mixer/releases) and can be verified with `sha256sum bemtevi-mixer_1.0.0_all.deb`.

---

## Usage

### Main window

Launch **Bemtevi Mixer** from the applications menu or from a terminal:

```bash
bemtevi-mixer
```

The window is split into two sections:

- **AUDIO OUTPUTS:** displays each available output device. The active output is highlighted with a blue border and a `● ACTIVE` badge. On other outputs, clicking **Use** sets that device as the system default and automatically moves all currently playing streams to it.
- **APPLICATIONS:** appears automatically whenever one or more apps are playing audio, offering independent volume and mute controls for each stream.

### Keyboard and mouse

- **`↑` / `↓` arrow keys:** navigate linearly across all focusable widgets (mute button → slider → Use button → next device), behaving consistently like `Shift+Tab` and `Tab`.
- **`←` / `→` arrow keys (when a slider is focused):** decrease or increase volume in **1% steps**.
- **Mouse wheel or touchpad scroll over a slider:** decreases or increases volume in **1% steps**.
- **Mute button (speaker icon):** toggles mute for that output or application.

### Command line and single instance

Bemtevi Mixer allows **only one running instance per user** (enforced via a Unix socket at `/tmp/bemtevi-mixer-<UID>.sock`):

- `bemtevi-mixer` — opens the main window. If an instance is already running (even if minimized), brings the existing window to the front.
- `bemtevi-mixer --minimized` — starts without showing the window (intended for XFCE autostart). If an instance is already running, exits silently without opening the window.

### System tray and volume popup (XFCE)

The tray icon and OSD popup are enabled **only on XFCE sessions running under X11**. On desktops like KDE and GNOME, they are intentionally skipped since those environments already ship integrated panel controls — on those desktops, closing the window (`X`) exits the application normally.

On **XFCE**:

- **Left-click on the tray icon:** shows or focuses the mixer window.
- **Right-click on the tray icon:** opens the context menu showing the active device and current volume, along with **Open mixer** and **Quit**.
- **Scroll over the tray icon:** adjusts the default output volume in **1% steps**.
- **Closing the window (`X`):** hides the window to the tray instead of exiting. To quit completely, choose **Quit** from the tray menu.
- **Volume popup:** whenever the default output volume or mute state changes, a compact dark popup appears in the top-right corner for 5 seconds (or until `✕` is clicked), dynamically updating its icon to match the volume level.

---

## Autostart (XFCE)

The package includes a dedicated autostart `.desktop` template at `/usr/share/bemtevi-mixer/bemtevi-mixer-autostart.desktop`, preconfigured with `--minimized` and `OnlyShowIn=XFCE;` (so it won't spawn a hidden background process if the machine also has other desktop environments installed).

**Enable for all users (system-wide):**

```bash
sudo cp /usr/share/bemtevi-mixer/bemtevi-mixer-autostart.desktop /etc/xdg/autostart/bemtevi-mixer.desktop
```

**Enable for the current user only:**

```bash
mkdir -p ~/.config/autostart
cp /usr/share/bemtevi-mixer/bemtevi-mixer-autostart.desktop ~/.config/autostart/bemtevi-mixer.desktop
```

**Disable autostart:**

```bash
sudo rm -f /etc/xdg/autostart/bemtevi-mixer.desktop
# or, if installed per-user:
rm -f ~/.config/autostart/bemtevi-mixer.desktop
```

---

## Language

The UI language is automatically detected from the `LANG` environment variable:

- Systems whose `LANG` starts with `pt` (e.g. `pt_BR.UTF-8`) display the interface in **Portuguese**.
- Any other value defaults to **English**.

To test or override the language from the terminal:

```bash
LANG=en_US.UTF-8 bemtevi-mixer
LANG=pt_BR.UTF-8 bemtevi-mixer
```

---

## How It Works Internally

### Installed files

The `.deb` package installs the following files:

| Path | Purpose |
|---|---|
| `/usr/local/bin/bemtevi-mixer` | Main Python 3 executable |
| `/usr/lib/bemtevi-mixer/pulsectl/` | Bundled `pulsectl 24.12.0` library |
| `/usr/share/bemtevi-mixer/icons/*.svg` | 14 custom SVG icons loaded via `GdkPixbuf` with in-memory caching |
| `/usr/share/bemtevi-mixer/bemtevi-mixer-autostart.desktop` | `.desktop` template for minimized XFCE autostart |
| `/usr/share/applications/bemtevi-mixer.desktop` | Applications menu entry |

### Custom SVG icons

Icons are loaded directly from `/usr/share/bemtevi-mixer/icons/` using `GdkPixbuf.Pixbuf.new_from_file_at_scale` and cached in memory by `(filename, size)` to avoid repeated disk reads. If any file is missing, the app falls back to system icon theme names automatically.

- **Application:** `bemtevi_mixer.svg` (window icon, `HeaderBar`, and `.desktop` entries)
- **Volume states (sliders, tray, and popup):**
  - `volume_mute.svg` — muted
  - `volume_none.svg` — `0%` (unmuted)
  - `volume_low.svg` — `1%` to `32%`
  - `volume_medium.svg` — `33%` to `65%`
  - `volume_high.svg` — `66%` to `100%`
- **Devices and applications:** `device_hdmi.svg`, `device_spdif.svg`, `device_bluetooth.svg`, `device_usb.svg`, `device_p2.svg`, `device_headphone.svg`, `device_soundbox.svg`, and `device_generic.svg`

### Device detection and friendly names

- **Output icon (`_sink_icon`):** inspects sink name, description, `device.bus`, `device.form_factor`, and active port in priority order: HDMI → S/PDIF → Bluetooth (`bluez`) → USB → AV/P2 connector (`audiocodec` / `conectorav`) → Headphone/Headset → `device_soundbox.svg` (fallback).
- **Friendly name (`_friendly_name`):** simplifies common low-level hardware names (HDMI, S/PDIF, AV Connector) and, for Bluetooth sinks, resolves the commercial device name from `device.alias` / `device.description` (rejecting raw MAC addresses and generic `bluez` strings, falling back to `Bluetooth 1`, `Bluetooth 2`, etc.).
- **Application icon:** uses `application.icon_name` or process binary name (Brave, Chrome, Firefox, Spotify) when available in the active icon theme; otherwise falls back to `device_generic.svg`.

### GTK 3.18 and 3.20+ compatibility

`_get_css()` checks the GTK minor version at runtime and selects CSS rules compatible with both **GTK 3.18** (`GtkButton`, `GtkHeaderBar`, `GtkMenuItem`, `-GtkWidget-*` properties) and **GTK 3.20+** (`button`, `headerbar`, `scrollbar`, `menuitem`), applied with `STYLE_PROVIDER_PRIORITY_USER` and `gtk-application-prefer-dark-theme = True`.

To keep sliders responsive during rapid adjustments, user input is sent immediately to PulseAudio using cached sink/stream descriptors (automatically re-querying if a cached reference goes stale), while incoming PulseAudio server events are debounced by `35 ms` before refreshing the UI.

---

## Uninstallation

To remove the `.deb` package:

```bash
sudo apt remove bemtevi-mixer
```

If you enabled autostart, also remove the corresponding `.desktop` file:

```bash
sudo rm -f /etc/xdg/autostart/bemtevi-mixer.desktop
# or, if installed per-user:
rm -f ~/.config/autostart/bemtevi-mixer.desktop
```

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details. The bundled `pulsectl` library included in the `.deb` package is also distributed under the MIT License (see `/usr/share/doc/bemtevi-mixer/copyright`).
