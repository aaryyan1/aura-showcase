<p align="center"><img src="assets/aura-banner.png" alt="Aura logo: a glowing gradient ring, with the tagline Music you can see" width="820"></p>

# Aura: Music You Can See

> **Showcase only.** This repository shows the project with screenshots and a description. It contains **no source code and no app downloads**. See [Source code and usage](#source-code-and-usage).

Aura is a desktop music companion I designed and built for **macOS** and **Windows**. Whatever you're playing (Spotify, Apple Music, YouTube Music, any media app, or your own files), it lights up your screen in the colours of the album art. You get a glowing screen edge, a GPU visualizer that reacts to every beat, and synced lyrics that move like water.

I first built it as a native Mac app in Swift and Metal, then ported it to Windows as a native C#/.NET app with Direct3D 11. The Windows version is not a wrapper or a web view.

![Now Playing](screenshots/01-now-playing.jpg)

## Highlights

- **Follows any player**: on Windows it reads the system media controls (Spotify, browsers, Apple Music, Tidal, VLC and more) and the YouTube Music desktop app's API. On Mac it uses Apple Music, Spotify and browser players. It also has its own player for local files, with drag and drop, shuffle and repeat.
- **Screen-edge glow**: a click-through, always-on-top glow around every monitor, in **12 styles** (Plasma, Neon, Spectrum, Aurora, Ember, Pulse, Starlight, Velvet, Lava, Halo, Comets, Smoke). On Windows it's drawn with DirectComposition, so it costs almost nothing when idle.
- **13 visualizer modes, all built from the album art**: Glass Orb 3D refracts the cover through a crystal sphere, Ripples puts it under water, Shards breaks it into glass, and Drift floats copies past with depth of field. There are also Infinite Zoom, Kaleidoscope, Galaxy, Nebula, Tunnel, Liquid, Warp and Hyperspace. Every mode is a hand-written pixel shader.
- **Stage lyrics**: synced lyrics over the visualizer in **6 styles** (Classic, Scatter, Pop, Depth 3D, Float, Wave) with karaoke fill, a choice of fonts, size and timing.
- **Lyrics panel**: lines move in a spring cascade, blur with distance, unblur on hover, and jump to that moment when clicked. They come from LRCLIB or local `.lrc` files. A floating, click-through lyric line can also sit over the desktop.
- **Album art**: a 3D cover that tilts toward the mouse with a moving sheen, a slow Ken Burns drift, a vinyl record that slides out and spins, a mirrored reflection, a 3D flip on track change, and 3D star dust that bursts sparks on every beat.
- **Audio reaction**: live FFT (64 log bands), bass, mid and treble, and beat detection from the system output (Core Audio tap on Mac, WASAPI loopback on Windows). It falls back to a gentle simulated pulse when there's no signal.
- **Keyboard-first**: Space, arrows with tap-or-hold seeking that speeds up the longer you hold, volume, and global shortcuts for full screen, glow and floating lyrics.

## Screenshots

### Full-screen visualizer: Glass Orb 3D with Depth 3D lyrics and the screen glow
![Full-screen visualizer](screenshots/02-fullscreen-visualizer.jpg)

### Visualizer page: mode gallery, lyric studio and speed controls
![Visualizer page](screenshots/03-visualizer-page.jpg)

### All 13 visualizer modes, rendered from the same cover
![Visualizer modes](screenshots/04-visualizer-modes.jpg)

### Glow & Colors: 12 glow styles, album or custom colours, live audio meter
![Glow and colours](screenshots/05-glow-and-colors.jpg)

### Sources & Lyrics: which players to follow, floating lyrics, timing
![Sources and lyrics](screenshots/06-sources-and-lyrics.jpg)

### Library: Aura's own player for local files
![Library](screenshots/07-library.jpg)

## Tech

| Area | Mac | Windows |
|---|---|---|
| Language and UI | Swift, SwiftUI, AppKit | C# on .NET 8, WPF (all UI written in code) |
| Graphics | Metal shaders | HLSL on Direct3D 11. Shown in WPF through a shared D3D9Ex surface (`D3DImage`), so lyrics and controls draw over the GPU output |
| Screen glow | Click-through `NSPanel`s per display | Layered, topmost windows per monitor, with DirectComposition premultiplied-alpha swap chains |
| Audio analysis | Core Audio process tap | WASAPI loopback. Radix-2 FFT, log bands, beat detection, spring and envelope smoothing |
| Now-playing | AppleScript and MediaRemote | Windows media controls (SMTC) and the YouTube Music desktop API, with artwork reconciliation and position interpolation |
| Playback and tags | AVAudioEngine | NAudio and TagLib |
| Packaging | Universal DMG | Self-contained single-file EXE with precompiled shader bytecode, so it opens in under a second |

About 14,000 lines in all: ~7,500 of Swift for the Mac app, and ~6,100 of C# plus ~700 of HLSL for the Windows port.

## Source code and usage

The source code and the installers are **not** part of this repository.

© 2026 Aaryyan Bahl. All rights reserved. No license is granted to copy, modify, distribute or use this project, its screenshots or its design. See [LICENSE](LICENSE).

If you're a recruiter or hiring manager and want a walkthrough or a live demo, contact me on [LinkedIn](https://www.linkedin.com/in/aaryyan-bahl) or through my GitHub profile.

*Not affiliated with or endorsed by Apple, Microsoft, Spotify or Google. Lyrics come from the community-run LRCLIB service. The album cover in the screenshots is an original abstract image made for the demo.*
