#!/usr/bin/env python3
"""Bemtevi Mixer - Lightweight GTK3 audio mixer for Linux.

Provides real-time control of PulseAudio/PipeWire output sinks and per-application
playback streams, custom SVG iconography, keyboard/scroll navigation, single-instance
handling via Unix socket, and an XFCE (X11) system tray icon with volume popup.

Dependencies:
    python3-gi, gir1.2-gtk-3.0, librsvg2-common, pulsectl (bundled in /usr/lib/bemtevi-mixer).
"""

import os
import socket
import sys

# Add bundled pulsectl to sys.path before any other third-party imports
sys.path.insert(0, '/usr/lib/bemtevi-mixer')

import gi
gi.require_version('Gtk', '3.0')
gi.require_version('GdkPixbuf', '2.0')
from gi.repository import Gtk, GLib, Gdk, GdkPixbuf
import pulsectl
import threading

APP_ID = "bemtevi-mixer"
ICON_ACTIVE = "audio-volume-high"
ICON_MUTED = "audio-volume-muted"

ICONS_DIR = "/usr/share/bemtevi-mixer/icons"
_PIXBUF_CACHE = {}


def load_icon_pixbuf(filename, size):
    """Load and cache an SVG icon from ICONS_DIR scaled to the requested size.

    Args:
        filename (str): SVG filename relative to ``ICONS_DIR``.
        size (int): Target width and height in pixels, preserving aspect ratio.

    Returns:
        GdkPixbuf.Pixbuf | None: The scaled pixbuf, or ``None`` if loading fails.
    """
    key = (filename, size)
    if key in _PIXBUF_CACHE:
        return _PIXBUF_CACHE[key]
    pb = None
    full = os.path.join(ICONS_DIR, filename)
    try:
        pb = GdkPixbuf.Pixbuf.new_from_file_at_scale(full, size, size, True)
    except Exception:
        pb = None
    _PIXBUF_CACHE[key] = pb
    return pb


def set_image_icon(img, filename, size, fallback_name="audio-x-generic"):
    """Update a Gtk.Image widget with a custom SVG icon or system fallback.

    Skips redundant pixbuf updates when the image already displays the same
    ``(filename, size)`` pair.

    Args:
        img (Gtk.Image): Target image widget to update.
        filename (str): SVG filename relative to ``ICONS_DIR``.
        size (int): Desired icon size in pixels.
        fallback_name (str): Freedesktop icon name used if the SVG cannot be loaded.
    """
    key = (filename, size)
    if getattr(img, "_current_icon", None) == key:
        return
    pb = load_icon_pixbuf(filename, size)
    if pb:
        img.set_from_pixbuf(pb)
        img._current_icon = key
    else:
        img.set_from_icon_name(fallback_name, Gtk.IconSize.SMALL_TOOLBAR)
        img._current_icon = ("fallback", fallback_name, size)


def make_image(filename, size, fallback_name="audio-x-generic"):
    """Create a Gtk.Image populated with a custom SVG icon or fallback icon.

    Args:
        filename (str): SVG filename relative to ``ICONS_DIR``.
        size (int): Desired icon size in pixels.
        fallback_name (str): Freedesktop icon name used if the SVG cannot be loaded.

    Returns:
        Gtk.Image: The newly created image widget.
    """
    img = Gtk.Image()
    set_image_icon(img, filename, size, fallback_name)
    return img


def volume_icon_file(vol, muted=False):
    """Select the SVG volume icon filename matching the volume level and mute state.

    Args:
        vol (int): Volume percentage (0-100).
        muted (bool): Whether the audio stream or sink is muted.

    Returns:
        str: SVG filename (``volume_mute.svg``, ``volume_none.svg``,
            ``volume_low.svg``, ``volume_medium.svg``, or ``volume_high.svg``).
    """
    if muted:
        return "volume_mute.svg"
    if vol <= 0:
        return "volume_none.svg"
    if vol < 33:
        return "volume_low.svg"
    if vol < 66:
        return "volume_medium.svg"
    return "volume_high.svg"

# System language detection (falls back to 'en')
lang_code = os.environ.get('LANG', 'en_US').split('_')[0].lower()

TRANSLATIONS = {
    'en': {
        'app_desc': 'Volume and device control',
        'outputs': 'AUDIO OUTPUTS',
        'applications': 'APPLICATIONS',
        'muted': 'Muted',
        'vol_at': 'Volume at {}%',
        'vol_tray': 'Volume: --',
        'open_mixer': 'Open mixer',
        'quit': 'Quit',
        'active': '● ACTIVE',
        'use': 'Use',
        'av_connector': 'AV Connector',
        'av_connector_stereo': 'AV Connector (Stereo)',
        'bluetooth': 'Bluetooth {}',
        'app_default': 'App {}'
    },
    'pt': {
        'app_desc': 'Controle de volume e dispositivos',
        'outputs': 'SAÍDAS DE ÁUDIO',
        'applications': 'APLICATIVOS',
        'muted': 'Mutado',
        'vol_at': 'Volume em {}%',
        'vol_tray': 'Volume: --',
        'open_mixer': 'Abrir mixer',
        'quit': 'Sair',
        'active': '● ATIVO',
        'use': 'Usar',
        'av_connector': 'Conector AV',
        'av_connector_stereo': 'Conector AV (Estéreo)',
        'bluetooth': 'Bluetooth {}',
        'app_default': 'App {}'
    }
}

def tr(key):
    """Look up a localized UI string for the detected system language.

    Args:
        key (str): Translation key defined in ``TRANSLATIONS``.

    Returns:
        str: Localized string, falling back to English or the raw key if missing.
    """
    lang = lang_code if lang_code in TRANSLATIONS else 'en'
    return TRANSLATIONS[lang].get(key, TRANSLATIONS['en'].get(key, key))


def apply_margins(widget, top, bottom, left, right):
    """Apply margins to a GTK widget while keeping compatibility with GTK < 3.12.

    Args:
        widget (Gtk.Widget): Target widget.
        top (int): Top margin in pixels.
        bottom (int): Bottom margin in pixels.
        left (int): Left/start margin in pixels.
        right (int): Right/end margin in pixels.
    """
    widget.set_margin_top(top)
    widget.set_margin_bottom(bottom)
    if Gtk.get_major_version() >= 3 and Gtk.get_minor_version() >= 12:
        widget.set_margin_start(left)
        widget.set_margin_end(right)
    else:
        widget.set_margin_left(left)
        widget.set_margin_right(right)


class VolumePopup:
    """Floating OSD popup displayed on the top-right corner when volume changes.

    Used only in XFCE (X11) sessions. The underlying GTK popup window is built
    lazily on first display and automatically hides after 5 seconds.
    """

    def __init__(self):
        """Initialize popup state without creating GTK widgets yet."""
        self._timeout_id = None
        self._win = None
        self._label = None
        self._icon = None
        self._built = False

    def _build(self):
        """Lazily construct the undecorated popup window and apply its dark CSS."""
        if self._built:
            return
        self._built = True

        self._win = Gtk.Window(type=Gtk.WindowType.POPUP)
        self._win.set_decorated(False)
        self._win.set_skip_taskbar_hint(True)
        self._win.set_skip_pager_hint(True)
        self._win.set_keep_above(True)
        self._win.stick()
        
        self._win.set_size_request(230, -1)

        css = b"""
        .popup-bg {
            background-color: #1a1a1a;
            background-image: none;
            border: 1px solid #333333;
        }
        .popup-label {
            color: #f0f0f0;
            font-size: 13px;
        }
        .popup-close {
            background-color: transparent;
            background-image: none;
            border: none;
            box-shadow: none;
            color: #888888;
            font-size: 12px;
            font-weight: bold;
            padding: 0px 4px;
            text-shadow: none;
        }
        .popup-close:hover, .popup-close:active {
            background-color: #444444;
            background-image: none;
            color: #ffffff;
        }
        """
        provider = Gtk.CssProvider()
        provider.load_from_data(css)
        self._win.get_style_context().add_provider(
            provider, Gtk.STYLE_PROVIDER_PRIORITY_USER)

        eb = Gtk.EventBox()
        eb.get_style_context().add_class("popup-bg")
        eb.get_style_context().add_provider(
            provider, Gtk.STYLE_PROVIDER_PRIORITY_USER)

        box = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=8)
        apply_margins(box, 8, 8, 12, 8)

        self._icon = make_image("volume_high.svg", 20, "multimedia-volume-control")
        box.pack_start(self._icon, False, False, 0)

        self._label = Gtk.Label(label="")
        self._label.set_xalign(0)
        self._label.set_hexpand(True)
        self._label.get_style_context().add_class("popup-label")
        self._label.get_style_context().add_provider(
            provider, Gtk.STYLE_PROVIDER_PRIORITY_USER)
        box.pack_start(self._label, False, False, 0)

        close_btn = Gtk.Button(label="✕")
        close_btn.get_style_context().add_class("popup-close")
        close_btn.get_style_context().add_provider(
            provider, Gtk.STYLE_PROVIDER_PRIORITY_USER)
        close_btn.connect("clicked", lambda _: self.hide())
        box.pack_start(close_btn, False, False, 0)

        eb.add(box)
        self._win.add(eb)

    def show(self, vol, muted=False):
        """Show or update the popup with the current volume and restart its auto-hide timer.

        Args:
            vol (int): Current volume percentage (0-100).
            muted (bool): Whether the default output is muted.

        Returns:
            bool: Always ``False`` so the method is safe to schedule via ``GLib.idle_add``.
        """
        self._build()
        
        if muted:
            msg = tr('muted')
        else:
            msg = tr('vol_at').format(vol)

        self._label.set_text(msg)
        set_image_icon(self._icon, volume_icon_file(vol, muted), 20,
                       "multimedia-volume-control")
        
        self._position()
        self._win.show_all()

        if self._timeout_id:
            GLib.source_remove(self._timeout_id)
        self._timeout_id = GLib.timeout_add(5000, self._auto_hide)
        return False

    def hide(self):
        """Hide the popup immediately and cancel any pending auto-hide timer."""
        if self._timeout_id:
            GLib.source_remove(self._timeout_id)
            self._timeout_id = None
        if self._win:
            self._win.hide()

    def _auto_hide(self):
        """Hide the popup when the inactivity timeout expires.

        Returns:
            bool: Always ``False`` to stop the GLib timeout source.
        """
        if self._win:
            self._win.hide()
        self._timeout_id = None
        return False

    def _position(self):
        """Position the popup near the top-right corner of the primary monitor."""
        try:
            screen = self._win.get_screen()
            monitor_n = 0
            geom = screen.get_monitor_geometry(monitor_n)
            
            w = 230
            margin = 12
            x = geom.x + geom.width - w - margin
            y = geom.y + margin + 30
            
            self._win.resize(w, 1)
            self._win.move(x, y)
        except Exception:
            pass

class BemteviMixer:
    """Main application controller managing the GTK3 window, tray icon, and PulseAudio sync.

    Connects to the PulseAudio/PipeWire daemon via ``pulsectl``, renders cards for
    output sinks and active playback streams, listens for server events on a background
    thread, and enables the system tray icon and OSD popup when running on XFCE (X11).
    """

    def __init__(self):
        """Initialize PulseAudio connection, detect desktop environment, and build the UI."""
        self.pulse = pulsectl.Pulse(APP_ID)
        self.window = None
        self.sink_rows = {}
        self.app_rows = {}
        self._sinks_cache = {}
        self._inputs_cache = {}
        self._refresh_timer_id = None
        self._building = False
        self._last_default_sink = None
        
        self._last_vol = None
        self._last_mute = None

        # Graphical environment detection: tray icon and OSD popup are enabled only on XFCE (X11)
        display = Gdk.Display.get_default()
        self._is_x11 = ("X11" in type(display).__name__)
        desktop_env = (
            os.environ.get("XDG_CURRENT_DESKTOP", "") + " " +
            os.environ.get("DESKTOP_SESSION", "")
        ).lower()
        self._is_xfce = ("xfce" in desktop_env)
        self._use_tray = self._is_x11 and self._is_xfce

        self.tray = None
        self._last_tray_icon = None
        self._popup = VolumePopup() if self._use_tray else None

        if self._use_tray:
            self._build_tray()
            
        self._build_window()
        self._refresh()
        self._start_event_thread()

    def _build_tray(self):
        """Create the XFCE system tray icon (Gtk.StatusIcon) and its right-click context menu."""
        self.tray = Gtk.StatusIcon()
        pb = load_icon_pixbuf("volume_high.svg", 22)
        if pb:
            self.tray.set_from_pixbuf(pb)
        else:
            self.tray.set_from_icon_name(ICON_ACTIVE)
        self.tray.set_tooltip_text("Bemtevi Mixer")
        self.tray.set_visible(True)

        self.menu = Gtk.Menu()
        self.menu.get_style_context().add_class("bemtevi-menu")

        self.menu_status = Gtk.MenuItem(label=tr('vol_tray'))
        self.menu_status.set_sensitive(False)
        self.menu.append(self.menu_status)
        self.menu.append(Gtk.SeparatorMenuItem())

        item_show = Gtk.MenuItem(label=tr('open_mixer'))
        item_show.connect("activate", self._on_show)
        self.menu.append(item_show)
        self.menu.append(Gtk.SeparatorMenuItem())

        item_quit = Gtk.MenuItem(label=tr('quit'))
        item_quit.connect("activate", Gtk.main_quit)
        self.menu.append(item_quit)
        self.menu.show_all()

        self.tray.connect("popup-menu", self._on_tray_popup)
        self.tray.connect("activate", self._on_show)
        self.tray.connect("scroll-event", self._on_tray_scroll)

    def _get_css(self):
        """Build the application dark CSS stylesheet compatible with GTK 3.18 and 3.20+.

        Returns:
            str: Combined CSS rules tailored to the runtime GTK minor version.
        """
        base_css = """
        .bemtevi-window, .bemtevi-window:backdrop {
            background-color: #1e1e1e;
            background-image: none;
            color: #f3f4f6;
        }
        .main-container, .main-container:backdrop {
            background-color: #242424;
            background-image: none;
        }
        .header-bar, .header-bar:backdrop {
            background-color: #1a1a1a;
            background-image: none;
            border-bottom: 1px solid #333333;
            box-shadow: none;
            color: #f3f4f6;
            padding: 6px 10px;
        }
        .header-title, .header-title:backdrop { color: #f3f4f6; font-size: 15px; font-weight: bold; }
        .header-sub, .header-sub:backdrop { color: #9ca3af; font-size: 12px; }
        .section-title, .section-title:backdrop { color: #6b7280; font-size: 12px; font-weight: bold; }
        .card, .card:backdrop { background-color: #2d2d2d; background-image: none; border-radius: 8px; border: 1px solid transparent; }
        .card-active, .card-active:backdrop { background-color: #2d2d2d; background-image: none; border-radius: 8px; border: 1px solid #1e3a8a; }
        .label-primary, .label-primary:backdrop { color: #f3f4f6; font-size: 13px; font-weight: bold; }
        .label-percent, .label-percent:backdrop { color: #9ca3af; font-size: 12px; }
        .box-ativo, .box-ativo:backdrop { background-color: rgba(30, 58, 138, 0.4); background-image: none; border: 1px solid #1e3a8a; border-radius: 4px; }
        .text-ativo, .text-ativo:backdrop { color: #60a5fa; font-size: 12px; font-weight: bold; }
        .bemtevi-scroll, .bemtevi-scroll viewport {
            background-color: #242424;
            background-image: none;
            border: none;
        }
        .bemtevi-menu {
            background-color: #1f1f1f;
            background-image: none;
            color: #f3f4f6;
            border: 1px solid #333333;
        }
        """
        
        if Gtk.get_major_version() == 3 and Gtk.get_minor_version() >= 20:
            version_css = """
            headerbar.header-bar button.titlebutton,
            headerbar.header-bar button.titlebutton:backdrop {
                background-color: transparent;
                background-image: none;
                border: 1px solid transparent;
                box-shadow: none;
                color: #d1d5db;
                min-width: 26px;
                min-height: 26px;
                padding: 2px;
                border-radius: 4px;
                text-shadow: none;
                -gtk-icon-shadow: none;
            }
            headerbar.header-bar button.titlebutton:hover {
                background-color: #3a3a3a;
                color: #ffffff;
            }
            headerbar.header-bar button.titlebutton:active {
                background-color: #4b5563;
                color: #ffffff;
            }
            headerbar.header-bar button.titlebutton.close:hover {
                background-color: #dc2626;
                color: #ffffff;
            }
            scrollbar {
                background-color: #242424;
                background-image: none;
                border: none;
            }
            scrollbar slider {
                background-color: #4b5563;
                background-image: none;
                border-radius: 4px;
                min-width: 6px;
            }
            scrollbar slider:hover { background-color: #6b7280; }
            .bemtevi-menu menuitem { color: #f3f4f6; background-color: transparent; background-image: none; }
            .bemtevi-menu menuitem:hover { background-color: #3a3a3a; color: #ffffff; }
            .bemtevi-menu menuitem:disabled { color: #9ca3af; }
            .bemtevi-menu separator { background-color: #333333; }
            scale { outline: none; outline-style: none; outline-width: 0px; outline-color: transparent; }
            scale trough { background-color: #3f3f46; background-image: none; border-radius: 4px; border: 2px solid transparent; }
            scale highlight { background-color: #ef4444; background-image: none; border-radius: 4px; }
            scale slider { min-width: 12px; min-height: 12px; background-image: none; background-color: #ffffff; border: 1px solid #d1d5db; border-radius: 50%; box-shadow: none; }
            scale:focus trough { background-color: #1a1a1a; border: 2px solid #60a5fa; }
            scale:focus highlight { background-color: #60a5fa; }
            scale:focus slider { background-color: #ffffff; border: 4px solid #3b82f6; }
            button.mute-btn, button.mute-btn:backdrop {
                background-image: none;
                background-color: transparent;
                border: 1px solid transparent;
                box-shadow: none;
                padding: 4px;
                border-radius: 4px;
                outline: none;
                color: #e5e7eb;
            }
            button.mute-btn:hover, button.mute-btn:active { background-color: #3a3a3a; background-image: none; }
            button.mute-btn:focus { background-color: #3a3a3a; background-image: none; border: 1px solid #60a5fa; }
            button.btn-usar, button.btn-usar:backdrop {
                background-image: none;
                background-color: #3a3a3a;
                color: #e5e7eb;
                border: 1px solid #444444;
                box-shadow: none;
                border-radius: 4px;
                padding: 4px 8px;
                font-size: 12px;
                font-weight: bold;
                outline: none;
                text-shadow: none;
            }
            button.btn-usar label, button.btn-usar:backdrop label { color: #e5e7eb; }
            button.btn-usar:hover { background-color: #4a4a4a; background-image: none; color: #ffffff; }
            button.btn-usar:active { background-color: #52525b; background-image: none; color: #ffffff; }
            button.btn-usar:focus { border: 1px solid #60a5fa; background-color: #4a4a4a; background-image: none; }
            """
        else:
            version_css = """
            GtkHeaderBar.header-bar GtkButton.titlebutton,
            GtkHeaderBar.header-bar GtkButton.titlebutton:backdrop {
                background-color: transparent;
                background-image: none;
                border: 1px solid transparent;
                box-shadow: none;
                color: #d1d5db;
                padding: 2px;
                border-radius: 4px;
                text-shadow: none;
                icon-shadow: none;
            }
            GtkHeaderBar.header-bar GtkButton.titlebutton:hover { background-color: #3a3a3a; color: #ffffff; }
            GtkHeaderBar.header-bar GtkButton.titlebutton.close:hover { background-color: #dc2626; color: #ffffff; }
            .bemtevi-menu GtkMenuItem { color: #f3f4f6; background-color: transparent; background-image: none; }
            .bemtevi-menu GtkMenuItem:hover { background-color: #3a3a3a; color: #ffffff; }
            scale { -GtkRange-slider-width: 12; -GtkRange-trough-border: 0; -GtkWidget-focus-line-width: 0; -GtkWidget-focus-padding: 0; outline: none; outline-style: none; outline-width: 0px; outline-color: transparent; }
            scale trough { background-color: #3f3f46; background-image: none; border-radius: 4px; border: 2px solid transparent; }
            scale highlight { background-color: #ef4444; background-image: none; border-radius: 4px; }
            scale slider { background-image: none; background-color: #ffffff; border: 1px solid #d1d5db; border-radius: 50%; }
            scale:focus trough { background-color: #1a1a1a; border: 2px solid #60a5fa; }
            scale:focus highlight { background-color: #60a5fa; }
            scale:focus slider { background-color: #ffffff; border: 4px solid #3b82f6; }
            GtkButton.mute-btn, GtkButton.mute-btn:backdrop { background-image: none; background-color: transparent; border: 1px solid transparent; box-shadow: none; padding: 4px; border-radius: 4px; outline: none; -GtkWidget-focus-line-width: 0; }
            GtkButton.mute-btn:hover, GtkButton.mute-btn:active { background-color: #3a3a3a; background-image: none; }
            GtkButton.mute-btn:focus { background-color: #3a3a3a; background-image: none; border: 1px solid #60a5fa; }
            GtkButton.btn-usar, GtkButton.btn-usar:backdrop { background-image: none; background-color: #3a3a3a; color: #e5e7eb; border: 1px solid #444444; box-shadow: none; border-radius: 4px; padding: 4px 8px; font-size: 12px; font-weight: bold; outline: none; text-shadow: none; -GtkWidget-focus-line-width: 0; }
            GtkButton.btn-usar:hover, GtkButton.btn-usar:active { background-color: #4a4a4a; background-image: none; color: #ffffff; }
            GtkButton.btn-usar:focus { border: 1px solid #60a5fa; background-color: #4a4a4a; background-image: none; }
            """
        return base_css + version_css

    def _build_window(self):
        """Build the main GTK3 window with a custom dark HeaderBar and scrollable card area."""
        GLib.set_prgname(APP_ID)
        settings = Gtk.Settings.get_default()
        if settings:
            settings.set_property("gtk-application-prefer-dark-theme", True)

        win_pb = load_icon_pixbuf("bemtevi_mixer.svg", 64)
        if win_pb:
            Gtk.Window.set_default_icon(win_pb)
        else:
            Gtk.Window.set_default_icon_name("multimedia-volume-control")
        
        self.window = Gtk.Window(title="Bemtevi Mixer")
        self.window.get_style_context().add_class("bemtevi-window")
        if win_pb:
            self.window.set_icon(win_pb)
        else:
            self.window.set_icon_name("multimedia-volume-control")
        self.window.set_default_size(480, 520)
        self.window.set_resizable(True)
        self.window.connect("delete-event", self._on_close)
        self.window.connect("key-press-event", self._on_window_key_press)

        css = self._get_css()
        provider = Gtk.CssProvider()
        provider.load_from_data(css.encode('utf-8'))
        
        Gtk.StyleContext.add_provider_for_screen(
            self.window.get_screen(),
            provider,
            Gtk.STYLE_PROVIDER_PRIORITY_USER
        )

        # Custom dark titlebar (HeaderBar) integrated with the app header
        header_bar = Gtk.HeaderBar()
        header_bar.set_show_close_button(True)
        header_bar.set_decoration_layout(":minimize,maximize,close")
        header_bar.get_style_context().add_class("header-bar")

        header_left = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=10)
        header_icon = make_image("bemtevi_mixer.svg", 28, "multimedia-volume-control")
        header_left.pack_start(header_icon, False, False, 0)

        header_text = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=1)
        title_lbl = Gtk.Label(label="Bemtevi Mixer")
        title_lbl.set_xalign(0)
        title_lbl.get_style_context().add_class("header-title")
        sub_lbl = Gtk.Label(label=tr('app_desc'))
        sub_lbl.set_xalign(0)
        sub_lbl.get_style_context().add_class("header-sub")
        header_text.pack_start(title_lbl, False, False, 0)
        header_text.pack_start(sub_lbl, False, False, 0)
        header_left.pack_start(header_text, False, False, 0)

        header_bar.pack_start(header_left)
        header_bar.set_custom_title(Gtk.Box())
        self.window.set_titlebar(header_bar)

        main_bg = Gtk.EventBox()
        main_bg.get_style_context().add_class("main-container")
        self.window.add(main_bg)

        self.main_box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=0)
        main_bg.add(self.main_box)

        scroll = Gtk.ScrolledWindow()
        scroll.get_style_context().add_class("bemtevi-scroll")
        scroll.set_can_focus(False)
        scroll.set_policy(Gtk.PolicyType.NEVER, Gtk.PolicyType.AUTOMATIC)
        self.content_box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=0)
        apply_margins(self.content_box, 12, 12, 12, 12)
        scroll.add(self.content_box)
        self.main_box.pack_start(scroll, True, True, 0)

    def _clear_content(self):
        """Remove all device and application cards from the content box and reset row maps."""
        for child in self.content_box.get_children():
            self.content_box.remove(child)
        self.sink_rows.clear()
        self.app_rows.clear()

    def _add_section_title(self, text):
        """Append a styled section header label to the main content list.

        Args:
            text (str): Localized section title (e.g. ``AUDIO OUTPUTS`` or ``APPLICATIONS``).
        """
        lbl = Gtk.Label(label=text)
        lbl.set_xalign(0)
        apply_margins(lbl, 0, 12, 4, 0)
        lbl.get_style_context().add_class("section-title")
        self.content_box.pack_start(lbl, False, False, 0)

    def _make_sink_row(self, sink, default_sink_name):
        """Build and append a UI card for a PulseAudio output device (sink).

        Includes the device icon, friendly name, mute button, volume slider,
        percentage label, and either an active badge or a button to switch default output.

        Args:
            sink (pulsectl.PulseSinkInfo): Sink descriptor returned by PulseAudio.
            default_sink_name (str): Name of the currently active default sink.
        """
        is_default = (sink.name == default_sink_name)

        card_eb = Gtk.EventBox()
        card_eb.get_style_context().add_class("card-active" if is_default else "card")

        inner = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=0)
        apply_margins(inner, 10, 10, 12, 12)

        top = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=8)
        apply_margins(top, 0, 8, 0, 0)
        dev_icon = make_image(self._sink_icon(sink), 20, "audio-card")
        top.pack_start(dev_icon, False, False, 0)

        name_lbl = Gtk.Label(label=self._friendly_name(sink))
        name_lbl.set_xalign(0)
        name_lbl.get_style_context().add_class("label-primary")
        top.pack_start(name_lbl, True, True, 0)
        inner.pack_start(top, False, False, 0)

        mid = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=8)
        apply_margins(mid, 0, 8, 0, 0)

        vol = self._sink_volume(sink)
        mute_img = make_image(volume_icon_file(vol, sink.mute), 18, ICON_MUTED if sink.mute else ICON_ACTIVE)
        mute_btn = Gtk.Button()
        mute_btn.set_image(mute_img)
        mute_btn.get_style_context().add_class("mute-btn")
        mute_btn.connect("clicked", self._on_sink_mute, sink.name, mute_img)
        mid.pack_start(mute_btn, False, False, 0)

        scale = Gtk.Scale.new_with_range(Gtk.Orientation.HORIZONTAL, 0, 100, 1)
        scale.set_increments(1, 5)
        scale.set_value(vol)
        scale.set_draw_value(False)
        scale.set_hexpand(True)
        scale.set_valign(Gtk.Align.CENTER)
        scale.add_events(Gdk.EventMask.SCROLL_MASK | Gdk.EventMask.SMOOTH_SCROLL_MASK)
        scale.connect("value-changed", self._on_sink_volume, sink.name)
        scale.connect("key-press-event", self._on_scale_key_press)
        scale.connect("scroll-event", self._on_scale_scroll)
        mid.pack_start(scale, True, True, 0)

        vol_lbl = Gtk.Label(label="{}%".format(vol))
        vol_lbl.set_width_chars(4)
        vol_lbl.set_xalign(1)
        vol_lbl.get_style_context().add_class("label-percent")
        mid.pack_start(vol_lbl, False, False, 0)
        inner.pack_start(mid, False, False, 0)

        if is_default:
            btn_box = Gtk.EventBox()
            btn_box.get_style_context().add_class("box-ativo")
            lbl_ativo = Gtk.Label(label=tr('active'))
            lbl_ativo.get_style_context().add_class("text-ativo")
            apply_margins(lbl_ativo, 4, 4, 0, 0)
            btn_box.add(lbl_ativo)
            inner.pack_start(btn_box, False, True, 0)
        else:
            btn = Gtk.Button(label=tr('use'))
            btn.get_style_context().add_class("btn-usar")
            btn.connect("clicked", self._on_set_default, sink.name)
            inner.pack_start(btn, False, True, 0)

        card_eb.add(inner)
        wrapper = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=0)
        apply_margins(wrapper, 0, 8, 0, 0)
        wrapper.pack_start(card_eb, False, False, 0)
        self.content_box.pack_start(wrapper, False, False, 0)
        self.sink_rows[sink.name] = (scale, mute_btn, mute_img, vol_lbl)

    def _make_app_row(self, si):
        """Build and append a UI card for an active application audio stream (sink-input).

        Resolves the application icon from its PulseAudio properties or binary name,
        falling back to ``device_generic.svg`` when unavailable in the icon theme.

        Args:
            si (pulsectl.PulseSinkInputInfo): Sink-input stream descriptor.
        """
        name = si.proplist.get("application.name", tr('app_default').format(si.index))
        vol = int(round(si.volume.value_flat * 100))

        card_eb = Gtk.EventBox()
        card_eb.get_style_context().add_class("card")

        inner = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=0)
        apply_margins(inner, 10, 10, 12, 12)

        top = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=8)
        apply_margins(top, 0, 8, 0, 0)
        
        app_icon = si.proplist.get("application.icon_name")
        if not app_icon:
            binary = si.proplist.get("application.process.binary", "").lower()
            if "brave" in binary: app_icon = "brave-browser"
            elif "chrome" in binary: app_icon = "google-chrome"
            elif "firefox" in binary: app_icon = "firefox"
            elif "spotify" in binary: app_icon = "spotify-client"

        theme = Gtk.IconTheme.get_default()
        if app_icon and theme.has_icon(app_icon):
            icon = Gtk.Image.new_from_icon_name(app_icon, Gtk.IconSize.SMALL_TOOLBAR)
        else:
            icon = make_image("device_generic.svg", 20, "audio-x-generic")
        top.pack_start(icon, False, False, 0)

        lbl = Gtk.Label(label=name)
        lbl.set_xalign(0)
        lbl.set_ellipsize(3)
        lbl.get_style_context().add_class("label-primary")
        top.pack_start(lbl, True, True, 0)
        inner.pack_start(top, False, False, 0)

        bottom = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=8)
        mute_img = make_image(volume_icon_file(vol, si.mute), 18, ICON_MUTED if si.mute else ICON_ACTIVE)
        mute_btn = Gtk.Button()
        mute_btn.set_image(mute_img)
        mute_btn.get_style_context().add_class("mute-btn")
        mute_btn.connect("clicked", self._on_app_mute, si.index, mute_img)
        bottom.pack_start(mute_btn, False, False, 0)

        scale = Gtk.Scale.new_with_range(Gtk.Orientation.HORIZONTAL, 0, 100, 1)
        scale.set_increments(1, 5)
        scale.set_value(vol)
        scale.set_draw_value(False)
        scale.set_hexpand(True)
        scale.set_valign(Gtk.Align.CENTER)
        scale.add_events(Gdk.EventMask.SCROLL_MASK | Gdk.EventMask.SMOOTH_SCROLL_MASK)
        scale.connect("value-changed", self._on_app_volume, si.index)
        scale.connect("key-press-event", self._on_scale_key_press)
        scale.connect("scroll-event", self._on_scale_scroll)
        bottom.pack_start(scale, True, True, 0)

        vol_lbl = Gtk.Label(label="{}%".format(vol))
        vol_lbl.set_width_chars(4)
        vol_lbl.set_xalign(1)
        vol_lbl.get_style_context().add_class("label-percent")
        bottom.pack_start(vol_lbl, False, False, 0)
        inner.pack_start(bottom, False, False, 0)

        card_eb.add(inner)
        wrapper = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=0)
        apply_margins(wrapper, 0, 8, 0, 0)
        wrapper.pack_start(card_eb, False, False, 0)
        self.content_box.pack_start(wrapper, False, False, 0)
        self.app_rows[si.index] = (scale, mute_btn, mute_img, vol_lbl)

    def _schedule_refresh(self, delay_ms=35):
        """Schedule a debounced UI refresh to coalesce rapid PulseAudio event bursts.

        Args:
            delay_ms (int): Debounce interval in milliseconds.

        Returns:
            bool: Always ``False`` so it can be called directly via ``GLib.idle_add``.
        """
        if self._refresh_timer_id is not None:
            GLib.source_remove(self._refresh_timer_id)
        self._refresh_timer_id = GLib.timeout_add(delay_ms, self._run_scheduled_refresh)
        return False

    def _run_scheduled_refresh(self):
        """Execute the debounced refresh callback and clear the active timer handle.

        Returns:
            bool: Always ``False`` to stop the one-shot GLib timeout.
        """
        self._refresh_timer_id = None
        self._refresh()
        return False

    def _refresh(self):
        """Safely synchronize UI state with PulseAudio while guarding against re-entrancy.

        Returns:
            bool | None: ``False`` when completed or on error, ``None`` if skipped.
        """
        if self._building: return
        try:
            return self._refresh_inner()
        except Exception:
            import traceback
            traceback.print_exc()
            self._building = False
            return False

    def _refresh_inner(self):
        """Query sinks and streams from PulseAudio and rebuild or update UI rows.

        Rebuilds the card list only when sinks, streams, or the default output change;
        otherwise updates existing sliders, labels, and icons in place.

        Returns:
            bool | None: ``False`` on completion, or ``None`` if the PulseAudio query fails.
        """
        self._building = True
        try:
            sinks = self.pulse.sink_list()
            default_sink = self.pulse.server_info().default_sink_name
            inputs = self.pulse.sink_input_list()
        except Exception:
            self._building = False
            return

        self._sinks_cache = {s.name: s for s in sinks}
        self._inputs_cache = {si.index: si for si in inputs}

        current_sink_names = set(s.name for s in sinks)
        current_app_ids = set(si.index for si in inputs)
        existing_sink_names = set(self.sink_rows.keys())
        existing_app_ids = set(self.app_rows.keys())

        if current_sink_names != existing_sink_names or current_app_ids != existing_app_ids or default_sink != self._last_default_sink:
            self._last_default_sink = default_sink
            self._clear_content()
            self._add_section_title(tr('outputs'))
            for s in sinks: self._make_sink_row(s, default_sink)
            if inputs:
                margin = Gtk.Box()
                apply_margins(margin, 12, 0, 0, 0)
                self.content_box.pack_start(margin, False, False, 0)
                self._add_section_title(tr('applications'))
                for si in inputs: self._make_app_row(si)
            self.content_box.show_all()
        else:
            for s in sinks:
                vol = self._sink_volume(s)
                if s.name in self.sink_rows:
                    scale, mute_btn, mute_img, vol_lbl = self.sink_rows[s.name]
                    if abs(scale.get_value() - vol) >= 1:
                        scale.set_value(vol)
                    vol_lbl.set_text("{}%".format(vol))
                    set_image_icon(mute_img, volume_icon_file(vol, s.mute), 18)
                
            for si in inputs:
                vol = int(round(si.volume.value_flat * 100))
                if si.index in self.app_rows:
                    scale, mute_btn, mute_img, vol_lbl = self.app_rows[si.index]
                    if abs(scale.get_value() - vol) >= 1:
                        scale.set_value(vol)
                    vol_lbl.set_text("{}%".format(vol))
                    set_image_icon(mute_img, volume_icon_file(vol, si.mute), 18)

        self._building = False
        self._update_tray_status()
        return False

    def _check_popup(self, vol, mute):
        """Show the OSD volume popup if the default sink volume or mute state changed.

        The first invocation records the baseline state without displaying the popup.

        Args:
            vol (int): Current default sink volume percentage (0-100).
            mute (bool): Current default sink mute state.

        Returns:
            bool: Always ``False`` for compatibility with ``GLib.idle_add``.
        """
        if not self._popup:
            return False

        if getattr(self, '_last_vol', None) is None:
            self._last_vol = vol
            self._last_mute = mute
            return False

        if self._last_vol != vol or self._last_mute != mute:
            self._last_vol = vol
            self._last_mute = mute
            self._popup.show(vol, mute)
        return False

    def _on_window_key_press(self, win, event):
        """Remap Up/Down arrow keys to linear Tab-order focus navigation across the window.

        Args:
            win (Gtk.Window): The main application window.
            event (Gdk.EventKey): Key press event.

        Returns:
            bool: ``True`` if the key event was handled, ``False`` otherwise.
        """
        kv = event.keyval
        if kv in (Gdk.KEY_Up, Gdk.KEY_KP_Up):
            win.child_focus(Gtk.DirectionType.TAB_BACKWARD)
            return True
        if kv in (Gdk.KEY_Down, Gdk.KEY_KP_Down):
            win.child_focus(Gtk.DirectionType.TAB_FORWARD)
            return True
        return False

    def _on_scale_key_press(self, scale, event):
        """Handle keyboard input on volume sliders.

        Up/Down move focus linearly like Shift+Tab/Tab; Left/Right adjust volume
        in 1% steps.

        Args:
            scale (Gtk.Scale): The focused volume slider.
            event (Gdk.EventKey): Key press event.

        Returns:
            bool: ``True`` if the key event was consumed, ``False`` otherwise.
        """
        kv = event.keyval
        if kv in (Gdk.KEY_Up, Gdk.KEY_KP_Up):
            self.window.child_focus(Gtk.DirectionType.TAB_BACKWARD)
            return True
        if kv in (Gdk.KEY_Down, Gdk.KEY_KP_Down):
            self.window.child_focus(Gtk.DirectionType.TAB_FORWARD)
            return True
        if kv in (Gdk.KEY_Right, Gdk.KEY_KP_Right):
            scale.set_value(min(100, round(scale.get_value()) + 1))
            return True
        if kv in (Gdk.KEY_Left, Gdk.KEY_KP_Left):
            scale.set_value(max(0, round(scale.get_value()) - 1))
            return True
        return False

    def _on_scale_scroll(self, scale, event):
        """Adjust a volume slider in 1% steps on mouse wheel or touchpad scroll.

        Args:
            scale (Gtk.Scale): Target volume slider.
            event (Gdk.EventScroll): Scroll event (discrete or smooth).

        Returns:
            bool: Always ``True`` to prevent GTK's default coarse step scroll.
        """
        delta = 0
        if event.direction == Gdk.ScrollDirection.UP:
            delta = 1
        elif event.direction == Gdk.ScrollDirection.DOWN:
            delta = -1
        elif event.direction == Gdk.ScrollDirection.SMOOTH:
            ok, dx, dy = event.get_scroll_deltas()
            if ok:
                acc = getattr(scale, "_scroll_acc", 0.0) + (-dy if abs(dy) >= abs(dx) else dx)
                if abs(acc) >= 0.5:
                    delta = 1 if acc > 0 else -1
                    acc = 0.0
                scale._scroll_acc = acc
        if delta != 0:
            scale.set_value(max(0, min(100, round(scale.get_value()) + delta)))
        return True

    def _on_sink_volume(self, scale, sink_name):
        """Apply a sink slider change to PulseAudio and update its row and tray icon.

        Uses the cached sink descriptor for low latency and falls back to a fresh
        PulseAudio lookup if the cached reference fails.

        Args:
            scale (Gtk.Scale): Slider widget that emitted ``value-changed``.
            sink_name (str): PulseAudio sink name associated with the slider.
        """
        if self._building: return
        vol_int = int(round(scale.get_value()))
        val = vol_int / 100.0
        if sink_name in self.sink_rows:
            self.sink_rows[sink_name][3].set_text("{}%".format(vol_int))
        try:
            sink = self._sinks_cache.get(sink_name) or self._get_sink(sink_name)
            if sink:
                try:
                    self.pulse.volume_set_all_chans(sink, val)
                except Exception:
                    sink = self._get_sink(sink_name)
                    if sink:
                        self._sinks_cache[sink_name] = sink
                        self.pulse.volume_set_all_chans(sink, val)
                if sink:
                    if sink_name in self.sink_rows:
                        set_image_icon(self.sink_rows[sink_name][2], volume_icon_file(vol_int, sink.mute), 18)
                    if sink_name == self._last_default_sink:
                        self._apply_tray_icon(vol_int, bool(sink.mute), self._friendly_name(sink))
        except Exception:
            pass

    def _on_app_volume(self, scale, index):
        """Apply an application slider change to PulseAudio and update its row icon.

        Uses the cached sink-input descriptor and falls back to re-querying
        ``sink_input_list()`` if the cached reference is stale.

        Args:
            scale (Gtk.Scale): Slider widget that emitted ``value-changed``.
            index (int): PulseAudio sink-input index.
        """
        if self._building: return
        vol_int = int(round(scale.get_value()))
        val = vol_int / 100.0
        if index in self.app_rows:
            self.app_rows[index][3].set_text("{}%".format(vol_int))
        try:
            si = self._inputs_cache.get(index)
            if si is None:
                for item in self.pulse.sink_input_list():
                    if item.index == index:
                        si = item
                        break
            if si is not None:
                try:
                    self.pulse.volume_set_all_chans(si, val)
                except Exception:
                    si = None
                    for item in self.pulse.sink_input_list():
                        if item.index == index:
                            si = item
                            self._inputs_cache[index] = si
                            self.pulse.volume_set_all_chans(si, val)
                            break
                if si is not None and index in self.app_rows:
                    set_image_icon(self.app_rows[index][2], volume_icon_file(vol_int, si.mute), 18)
        except Exception:
            pass

    def _on_sink_mute(self, btn, sink_name, img):
        """Toggle the mute state of an output sink and refresh its icon and tray state.

        Args:
            btn (Gtk.Button): Mute toggle button.
            sink_name (str): PulseAudio sink name.
            img (Gtk.Image): Icon widget inside the mute button.
        """
        try:
            sink = self._get_sink(sink_name)
            if sink:
                new_mute = not sink.mute
                self.pulse.mute(sink, new_mute)
                sink.mute = int(new_mute)
                self._sinks_cache[sink_name] = sink
                vol = self._sink_volume(sink)
                set_image_icon(img, volume_icon_file(vol, new_mute), 18)
                if sink_name == self._last_default_sink:
                    self._apply_tray_icon(vol, new_mute, self._friendly_name(sink))
        except Exception: pass

    def _on_app_mute(self, btn, index, img):
        """Toggle the mute state of an application playback stream and refresh its icon.

        Args:
            btn (Gtk.Button): Mute toggle button.
            index (int): PulseAudio sink-input index.
            img (Gtk.Image): Icon widget inside the mute button.
        """
        try:
            for si in self.pulse.sink_input_list():
                if si.index == index:
                    new_mute = not si.mute
                    self.pulse.mute(si, new_mute)
                    si.mute = int(new_mute)
                    self._inputs_cache[index] = si
                    vol = int(round(si.volume.value_flat * 100))
                    set_image_icon(img, volume_icon_file(vol, new_mute), 18)
                    break
        except Exception: pass

    def _on_set_default(self, btn, sink_name):
        """Set a sink as the system default output and move all active streams to it.

        Args:
            btn (Gtk.Button): The "Use" button that was clicked.
            sink_name (str): PulseAudio sink name to activate.
        """
        try:
            self.pulse.sink_default_set(sink_name)
            sink = self._get_sink(sink_name)
            if sink:
                for si in self.pulse.sink_input_list():
                    try: self.pulse.sink_input_move(si.index, sink.index)
                    except Exception: pass
            GLib.idle_add(self._refresh)
        except Exception: pass

    def _on_tray_popup(self, icon, button, time):
        """Display the tray context menu on right-click.

        Args:
            icon (Gtk.StatusIcon): Tray status icon.
            button (int): Mouse button index.
            time (int): Event timestamp.
        """
        self.menu.popup(None, None, Gtk.StatusIcon.position_menu, icon, button, time)

    def _on_tray_scroll(self, icon, event):
        """Adjust default sink volume in 1% steps when scrolling over the tray icon.

        Args:
            icon (Gtk.StatusIcon): Tray status icon.
            event (Gdk.EventScroll): Scroll event (discrete or smooth).
        """
        try:
            sink = self._get_default_sink()
            if not sink:
                return
            delta = 0
            if event.direction == Gdk.ScrollDirection.UP:
                delta = 1
            elif event.direction == Gdk.ScrollDirection.DOWN:
                delta = -1
            elif event.direction == Gdk.ScrollDirection.SMOOTH:
                ok, dx, dy = event.get_scroll_deltas()
                if ok:
                    acc = getattr(self, "_tray_scroll_acc", 0.0) + (-dy if abs(dy) >= abs(dx) else dx)
                    if abs(acc) >= 0.5:
                        delta = 1 if acc > 0 else -1
                        acc = 0.0
                    self._tray_scroll_acc = acc
            if delta == 0:
                return
            vol = self._sink_volume(sink)
            new_vol = max(0, min(100, vol + delta))
            self.pulse.volume_set_all_chans(sink, new_vol / 100.0)
            self._apply_tray_icon(new_vol, bool(sink.mute), self._friendly_name(sink))
            GLib.idle_add(self._schedule_refresh)
        except Exception:
            pass

    def _apply_tray_icon(self, vol, muted, friendly_name=None):
        """Update the tray icon image and menu status label for the current volume.

        Args:
            vol (int): Default sink volume percentage (0-100).
            muted (bool): Whether the default sink is muted.
            friendly_name (str | None): Optional display name for the menu status item.

        Returns:
            bool: Always ``False`` so it can be scheduled via ``GLib.idle_add``.
        """
        if not self.tray:
            return False

        if friendly_name is not None:
            self.menu_status.set_label("{} — {}%".format(friendly_name, vol))

        svg_file = volume_icon_file(vol, muted)
        if self._last_tray_icon == svg_file:
            return False
        self._last_tray_icon = svg_file

        pb = load_icon_pixbuf(svg_file, 22)
        if pb:
            self.tray.set_from_pixbuf(pb)
        elif muted or vol == 0:
            self.tray.set_from_icon_name(ICON_MUTED)
        elif vol < 33:
            self.tray.set_from_icon_name("audio-volume-low")
        elif vol < 66:
            self.tray.set_from_icon_name("audio-volume-medium")
        else:
            self.tray.set_from_icon_name(ICON_ACTIVE)
        return False

    def _update_tray_status(self):
        """Query the current default sink and synchronize the tray icon and label."""
        if not self.tray:
            return
            
        try:
            sink = self._get_default_sink()
            if sink:
                name = self._friendly_name(sink)
                vol = self._sink_volume(sink)
                self._apply_tray_icon(vol, bool(sink.mute), name)
        except Exception:
            pass

    def _get_default_sink(self):
        """Retrieve the PulseAudio sink currently configured as default.

        Returns:
            pulsectl.PulseSinkInfo | None: Default sink descriptor, or ``None`` on error.
        """
        try:
            default_name = self.pulse.server_info().default_sink_name
            return self._get_sink(default_name)
        except Exception:
            return None

    def _on_show(self, *_):
        """Show and focus the main mixer window.

        Returns:
            bool: Always ``False`` for safe scheduling via ``GLib.idle_add``.
        """
        self.window.show_all()
        self.window.present()
        return False

    def _on_close(self, *_):
        """Handle window close requests.

        Hides the window to the tray when the XFCE tray icon is active; otherwise
        quits the GTK main loop and exits the application.

        Returns:
            bool: ``True`` to prevent window destruction when hiding to tray,
                ``False`` when quitting.
        """
        if self.tray:
            self.window.hide()
            return True
        Gtk.main_quit()
        return False

    def _start_event_thread(self):
        """Start a daemon thread subscribed to PulseAudio sink, stream, and server events.

        Automatically reconnects after 2 seconds if the PulseAudio connection drops.
        """
        def listen():
            while True:
                try:
                    pulse_ev = pulsectl.Pulse("{}-events".format(APP_ID))
                    pulse_ev.event_mask_set('sink', 'sink_input', 'server')

                    def cb(e):
                        raise pulsectl.PulseLoopStop

                    pulse_ev.event_callback_set(cb)
                    
                    while True:
                        try:
                            pulse_ev.event_listen(timeout=None)
                        except pulsectl.PulseLoopStop:
                            pass
                        except Exception:
                            pass
                        
                        try:
                            default_name = pulse_ev.server_info().default_sink_name
                            for s in pulse_ev.sink_list():
                                if s.name == default_name:
                                    vol = int(round(s.volume.value_flat * 100))
                                    GLib.idle_add(self._check_popup, vol, bool(s.mute))
                                    GLib.idle_add(self._apply_tray_icon, vol, bool(s.mute), self._friendly_name(s, pulse_ev))
                                    break
                        except Exception:
                            pass

                        GLib.idle_add(self._schedule_refresh)
                except Exception:
                    import time
                    time.sleep(2)
        threading.Thread(target=listen, daemon=True).start()

    def _sink_icon(self, sink):
        """Determine the SVG icon filename that best represents an output device.

        Inspects sink name, description, ``device.bus``, ``device.form_factor``,
        and active port in priority order (HDMI, S/PDIF, Bluetooth, USB, P2/AV,
        Headphone/Headset, generic soundbox fallback).

        Args:
            sink (pulsectl.PulseSinkInfo): Output sink descriptor.

        Returns:
            str: SVG filename inside ``ICONS_DIR``.
        """
        name = (sink.name or "").lower()
        desc = (sink.description or "").lower()
        text = name + " " + desc
        try:
            props = sink.proplist
            bus = (props.get("device.bus") or "").lower()
            form = (props.get("device.form_factor") or "").lower()
        except Exception:
            bus = form = ""
        try:
            port = (sink.port_active.name + " " + sink.port_active.description).lower()
        except Exception:
            port = ""

        if "hdmi" in text: return "device_hdmi.svg"
        if "spdif" in text: return "device_spdif.svg"
        if "bluez" in name: return "device_bluetooth.svg"
        if bus == "usb" or "usb" in name: return "device_usb.svg"
        if "audiocodec" in text or "conectorav" in text: return "device_p2.svg"
        if (form in ("headphone", "headset") or "headphone" in port
                or "headset" in port or "headphone" in desc or "headset" in desc):
            return "device_headphone.svg"
        return "device_soundbox.svg"

    def _get_sink(self, name):
        """Find a PulseAudio sink by its internal name.

        Args:
            name (str): Exact PulseAudio sink name.

        Returns:
            pulsectl.PulseSinkInfo | None: Matching sink descriptor, or ``None``.
        """
        for s in self.pulse.sink_list():
            if s.name == name: return s
        return None

    def _sink_volume(self, sink):
        """Compute the rounded percentage volume (0-100) of a sink.

        Args:
            sink (pulsectl.PulseSinkInfo): Sink descriptor.

        Returns:
            int: Rounded flat volume percentage.
        """
        return int(round(sink.volume.value_flat * 100))

    def _friendly_name(self, sink, pulse_ctx=None):
        """Derive a clean, human-readable label for an output sink.

        Maps known embedded/hardware identifiers to localized labels and resolves
        commercial Bluetooth device names from ``proplist``, falling back to a
        numbered Bluetooth label or the raw sink description.

        Args:
            sink (pulsectl.PulseSinkInfo): Sink descriptor.
            pulse_ctx (pulsectl.Pulse | None): Optional PulseAudio context to use
                when called from the background event thread.

        Returns:
            str: Display name for the UI.
        """
        p = pulse_ctx or self.pulse
        desc = sink.description
        name = sink.name.lower()

        mapping = {
            "sndhdmi": "HDMI", 
            "audiocodec": tr('av_connector'), 
            "sndspdif": "S/PDIF", 
            "conectorav": tr('av_connector_stereo')
        }
        
        d = desc.lower()
        for k, v in mapping.items():
            if k in d: return v
            
        if "bluez" in name:
            # 1. Try to obtain the real commercial device name from PulseAudio proplist
            real_name = sink.proplist.get("device.alias") or sink.proplist.get("device.description") or desc
            
            # Reject generic system names containing "bluez" or raw MAC addresses (multiple ':')
            if "bluez" not in real_name.lower() and real_name.count(":") < 4:
                return real_name
                
            # 2. Fall back to a sequential numbered Bluetooth label
            try:
                bluez_sinks = [s for s in p.sink_list() if "bluez" in s.name.lower()]
                bluez_sinks.sort(key=lambda x: x.index)
                for i, s in enumerate(bluez_sinks):
                    if s.index == sink.index:
                        return tr('bluetooth').format(i + 1)
            except Exception:
                pass
                
        # 3. Fall back to the raw description provided by PulseAudio
        return desc

SOCKET_PATH = "/tmp/bemtevi-mixer-{}.sock".format(os.getuid())

def try_notify_existing(show_window=True):
    """Connect to an already running instance over the per-user Unix socket.

    Args:
        show_window (bool): If ``True``, sends ``b"show"`` to raise the window;
            if ``False``, sends ``b"ping"`` to leave the existing instance hidden.

    Returns:
        bool: ``True`` if another instance responded, ``False`` otherwise.
    """
    try:
        s = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
        s.settimeout(1.0)
        s.connect(SOCKET_PATH)
        s.sendall(b"show" if show_window else b"ping")
        s.close()
        return True
    except Exception:
        return False

def start_socket_server(mixer):
    """Start a background Unix socket server to enforce single-instance behavior.

    Listens on ``SOCKET_PATH`` and schedules ``mixer._on_show`` on the GTK main
    loop whenever a secondary launch sends ``b"show"``.

    Args:
        mixer (BemteviMixer): Active mixer instance to notify.
    """
    def listen():
        try:
            if os.path.exists(SOCKET_PATH):
                os.remove(SOCKET_PATH)
            server = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
            server.bind(SOCKET_PATH)
            server.listen(5)
            while True:
                conn, _ = server.accept()
                data = conn.recv(16)
                if data == b"show":
                    GLib.idle_add(mixer._on_show)
                conn.close()
        except Exception:
            pass
    threading.Thread(target=listen, daemon=True).start()

def main():
    """Application entry point.

    Enforces single-instance execution, respects the ``--minimized`` CLI flag,
    starts the IPC socket server, runs the GTK main loop, and cleans up the
    socket file on exit.
    """
    minimized = ('--minimized' in sys.argv)
    if try_notify_existing(show_window=not minimized):
        return
    mixer = BemteviMixer()
    start_socket_server(mixer)
    if not minimized:
        mixer.window.show_all()
    Gtk.main()
    if os.path.exists(SOCKET_PATH):
        os.remove(SOCKET_PATH)

if __name__ == "__main__":
    main()