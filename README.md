# marno

**Native LAN file & clipboard bridge for GNOME and Android.**

No cloud, no accounts, no terminal hacks. Marno discovers your devices on the local network and moves files and clipboard snippets directly between Linux (Wayland) and Android.

> 🚧 **Status:** Early development (`v0.1` in progress). Expect breaking changes until `v1.0`.

## Why Marno?

Existing tools either rely on X11-era workarounds, feel out of place on GNOME, or require juggling scripts. Marno is built from the ground up to be:

- **GNOME-native:** GTK4 + Libadwaita UI that respects Wayland.
- **Local-first & private:** Direct peer-to-peer LAN transfers with zero cloud hops.
- **Trust-based:** Short numeric pairing codes and pinned certificates so random devices on shared Wi-Fi can't push files to you.
- **Simple from terminal or GUI:** Use the desktop app, Nautilus right-click menu, or `marno send <file>`.

### Not a GSConnect replacement—a focused transfer engine
GSConnect shines at full phone integration (notifications, SMS, media controls), but tying transfer workflows to Shell extensions and legacy sync assumptions adds friction. Marno stays decoupled: a standalone GNOME app and daemon built purely for fast, verifiable LAN transfers.

### No Shell-extension blast radius
GNOME Shell extensions share the compositor's process, so conflicts or bugs can destabilize the session. Marno runs out-of-process as a standalone GTK4/Libadwaita app and user daemon.

## Project Structure

```text
marno/
├── daemon/       # Core LAN discovery (mDNS), TLS pairing, and file transfer
├── gnome-ui/     # GTK4 + Libadwaita desktop frontend
├── android/      # Kotlin/Compose companion app
└── docs/
    └── PROTOCOL.md
```

## Roadmap

- [ ] **v0.1 — Core Pipe:** CLI sender/receiver over LAN with SHA-256 verification
- [ ] **v0.2 — Trust & Android:** Pairing codes, pinned TLS keys, and minimal Android receiver
- [ ] **v0.3 — GNOME UX:** Libadwaita window, drag-and-drop, progress/speed, and Nautilus integration
- [ ] **v0.4 — Polish & Launch:** Flatpak packaging, `.part` cleanup on abort, and USB/ADB fallback

## Protocol

Marno broadcasts over mDNS/DNS-SD as `_marno._tcp.local.`. See [`docs/PROTOCOL.md`](docs/PROTOCOL.md) for the wire format, handshake, and chunked transfer rules.

## License

Licensed under the [GPL-3.0-or-later](LICENSE) license.
