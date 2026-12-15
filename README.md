<p align="center">
 <img src="assets/cadence_banner.png" alt="Cadence music player" width="100%" />
</p>

# Cadence

<p>
![TypeScript](https://img.shields.io/badge/-TypeScript-1ED760?style=for-the-badge&logo=typescript&logoColor=0F172A&labelColor=0F172A)
![React](https://img.shields.io/badge/-React-1ED760?style=for-the-badge&logo=react&logoColor=0F172A&labelColor=0F172A)
![Vite](https://img.shields.io/badge/-Vite-1ED760?style=for-the-badge&logo=vite&logoColor=0F172A&labelColor=0F172A)
![Tailwind](https://img.shields.io/badge/-Tailwind-1ED760?style=for-the-badge&logo=tailwindcss&logoColor=0F172A&labelColor=0F172A)
</p>


Cadence plays your music on your Linux computer. Your songs stay on your own machine, the words follow along as the music plays, and you can change the sound to suit your ears.

## Features

* Play your own music files, including MP3, FLAC, WAV, and high-resolution audio files.
* Follow the lyrics as they are sung. The words stay easy to read, and you can search for a line.
* Choose a look you like, from the album cover to a spinning vinyl turntable or a CD view.
* Volume stays even when quiet and loud songs follow each other. You can also share what you are listening to and control playback from another device at home.

## Screenshots

| Turntable | Lyrics | Settings |
|---|---|---|
| <img src="docs/screenshots/screenshot-turntable.png" alt="Cadence turntable view" width="480"> | <img src="docs/screenshots/screenshot-lyrics.png" alt="Cadence synced lyrics view" width="480"> | <img src="docs/screenshots/screenshot-settings.png" alt="Cadence settings view" width="480"> |

## Installation & build

The desktop build uses GTK 3 and the WebKitGTK 4.1 engine.

### Dependencies

Artix Linux (Arch-based, non-systemd):
```bash
# Core build toolchain, GTK3, WebKitGTK, and audio codecs
sudo pacman -S --needed base-devel pkgconf gtk3 webkit2gtk-4.1 libsoup3 json-glib nodejs npm ffmpeg

# Audio pipeline and session management (runit / dinit / s6 / openrc)
# Ensure PipeWire and D-Bus session services are active:
sudo pacman -S pipewire pipewire-pulse pipewire-alsa wireplumber elogind dbus
```

Arch Linux:
```bash
sudo pacman -S --needed base-devel pkgconf gtk3 webkit2gtk-4.1 libsoup3 json-glib nodejs npm ffmpeg
```

### Build & run locally

```bash
npm ci
npm run install:local
cadence
```

The installed files reside in `~/.local/lib/cadence` with the launcher binary at `~/.local/bin/cadence`. On Artix systems without systemd user services, MPRIS2 media key handling communicates through the standard session D-Bus bus (`dbus-launch` or desktop compositor environment).

## Development

Run the server, Vite, and native window together:

```bash
npm run dev
```

Build the client, standalone Node server, and native shell:

```bash
npm run build
npm run dist
```

`npm run dist` creates a Linux tarball containing the prebuilt shell, UI, and server. Extract it and run `CADENCE_SKIP_BUILD=1 bash scripts/install-local.sh` to install without npm. Node.js and the GTK/WebKit packages remain system requirements. Older Electron release packages are historical; this native build does not produce Windows or macOS packages.

## CLI usage

Control the desktop player or bind hotkeys using `cadence-ctl`:

```bash
cadence-ctl play "Artist - Title"
cadence-ctl pause
cadence-ctl resume
cadence-ctl toggle
cadence-ctl status
```

## License

MIT
