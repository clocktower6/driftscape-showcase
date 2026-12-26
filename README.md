# Driftscape

**Music in perpetual motion.**

Developed by **[Clock Tower 6](https://clocktower6.com/)**, Driftscape is a browser-based generative musical instrument that composes, arranges, and synthesizes original, continuously evolving ambient and electronic music directly in the browser—designed to feel like sitting down in front of a tactile hardware synthesizer, switching it on, and immediately shaping sound.

**[Launch Driftscape Live → https://driftscape.music/](https://driftscape.music/)** · **[Clock Tower 6 → https://clocktower6.com/](https://clocktower6.com/)**

> **Product Showcase Notice:** This repository is a public-facing product showcase, high-level architecture overview, roadmap, and issue tracker for **Driftscape** (`v0.3 — Interchangeable Faceplates`). **Application source code is proprietary to Clock Tower 6 and is not included in this repository.** See [COPYRIGHT.md](./COPYRIGHT.md) for ownership terms.

![Driftscape on desktop using the default Graphite faceplate](assets/screenshots/hero-graphite-desktop.png)

---

## Purpose & Philosophy

Most generative music apps feel either like passive playlists or intimidating software dashboards. **Driftscape** bridges that gap:

- **Instant Musicality:** Open [driftscape.music](https://driftscape.music), press the illuminated Power switch, and listen immediately—no accounts, downloads, plugins, or external audio sample packs.
- **Tactile Hardware Ergonomics:** Rotary knobs, vertical console faders, illuminated switches, a horizontal radio channel tuner, and a panoramic audio-reactive display—all accessible via mouse, touch, and keyboard.
- **Glitch-Free Adaptive Audio:** Powered by a native Web Audio adaptive buffered engine that renders musical phrases deterministically ahead of time, keeping playback smooth even while tweaking controls, changing environments, or switching faceplates.
- **Deep Control When You Want It:** Effortless for casual listening and focus, yet capable of live 12-key transposition, scale switching, tempo adjustment, per-channel pitch/effects shaping, and custom environment creation.

---

## Current Features (`v0.3` — Live in Production)

### Hardware Control Surface & Panoramic Display
- **Consolidated Transport:** Illuminated round Power switch reflecting live engine state (`Off`, `Preparing`, `On`, `Error`) paired with an oversized rotary Master Volume knob (`0%` reaches strict silence immediately without regenerating audio).
- **Panoramic Audio-Reactive Visualizer:** Full-width illuminated display integrating environment title, genre, channel index, BPM, key, scale, and live chord telemetry directly over subtle genre-responsive waves.
- **Horizontal Radio Tuner:** Scrollable clickable channel rail (`01–22` plus custom environments), Previous/Next stepping buttons, genre-grouped dropdown selector, Favorites, and Recently Played history.

### Global Harmony, Expression & Performance Controls
- **Global Harmony:** Chromatic 12-key transposition, scale/mode selection, live chord readout, and stepped global BPM adjustment applied smoothly at musical boundaries.
- **Six Rotary Expression Knobs:** **Warmth**, **Density**, **Motion**, **Space**, **Tension**, and **Evolution**—supporting drag, fine adjustment, keyboard arrows, and double-click reset to environment defaults.
- **Six Tactile Perform Pads:** **Bloom**, **Ebb**, **Freeze**, **Wander**, **Reimagine**, and **Restore** for real-time arrangement shaping.
- **Safe Experimentation:** Bounded Undo/Redo history with gesture coalescing, Reset Expression, Reset Mix, Restore Environment, and local custom environment Save / Rename / Duplicate / Import / Export.

### 63 Native Instruments & 22 Curated Environments
- **63 Original Synthesized Instruments** across **7 synthesis families** (subtractive, FM, additive, modal/physical, plucked-string modeling, procedural environmental textures, and hybrid soft percussion & brushes).
- **22 Curated Factory Environments** spanning **9 genres**: *Space Ambient*, *Ambient Synthwave*, *Meditative Ambient*, *Nature Ambient*, *Cinematic Ambient*, *Dark Ambient*, *Minimalist Electronic*, *Organic Ambient*, and *Lo-Fi Ambient*.
- **Dynamic Console Channel-Strip Mixer:** Independent Enable switches, Solo toggles, 10-segment note-activity LED meters, vertical faders, sound swapping, safe non-interruptive instrument auditioning, and expandable per-channel detail drawers (Density, Pan, Reverb/Delay sends, Octave, Transpose, Detune, Musical Role, Behavior, and Persistence).

| Per-Channel Detail Drawer | Responsive Mobile Interface |
| :---: | :---: |
| ![Driftscape per-channel detail drawer showing pitch, pan, density, sends, and behavior controls](assets/screenshots/channel-detail-drawer.png) | <img src="assets/screenshots/mobile-graphite.png" alt="Driftscape mobile layout using Graphite faceplate" width="240" /> |

---

## Seven Interchangeable Hardware Faceplates

Switch visual themes instantaneously from the top-right **Faceplate Switcher** without interrupting playback, regenerating audio buffers, or marking musical presets as unsaved. Selection persists locally between sessions, defaulting to **Graphite**.

| Analog Studio | Outrun |
| :---: | :---: |
| ![Analog Studio faceplate](assets/screenshots/faceplate-analog-studio.png) | ![Outrun faceplate](assets/screenshots/faceplate-outrun.png) |
| **Silver Signal** *(Light Anodized Aluminum)* | **Midnight FM** *(Monochrome VFD Car Stereo)* |
| ![Silver Signal faceplate](assets/screenshots/faceplate-silver-signal.png) | ![Midnight FM faceplate](assets/screenshots/faceplate-midnight-fm.png) |
| **Color Lab** *(Light Molded Portable Synth)* | **Vintage Hi-Fi** *(Walnut & Brushed Champagne)* |
| ![Color Lab faceplate](assets/screenshots/faceplate-color-lab.png) | ![Vintage Hi-Fi faceplate](assets/screenshots/faceplate-vintage-hifi.png) |

---

## Technology Stack

- **Interface:** React 19, TypeScript, Vite, Tailwind CSS, declarative CSS design-token theming, custom accessible SVG rotary controls, and Lucide icons.
- **Audio & Visualization:** Native Web Audio API (`AudioContext` & `OfflineAudioContext`) and frame-rate bounded HTML5 Canvas rendering with reduced-motion support.
- **Delivery:** Static edge deployment on Vercel at [https://driftscape.music/](https://driftscape.music/) by [Clock Tower 6](https://clocktower6.com/).

For a high-level look at how these layers work together, see [ARCHITECTURE.md](./ARCHITECTURE.md).

---

## Documentation & Feedback

- **[ARCHITECTURE.md](./ARCHITECTURE.md)** — High-level system architecture and design principles.
- **[ROADMAP.md](./ROADMAP.md)** — Completed milestones, what is currently in development (`v0.4 — Rhythm & Groove`), and future plans.
- **[CHANGELOG.md](./CHANGELOG.md)** — Verified release history (`v0.2` through `v0.3`).
- **[COPYRIGHT.md](./COPYRIGHT.md)** — Proprietary ownership and repository terms.
- **Issues & Feedback:** Found an audio glitch, layout bug, or have an idea for an environment or faceplate?
  - [Report a Bug](../../issues/new?template=bug_report.yml)
  - [Request a Feature](../../issues/new?template=feature_request.yml)

---

## Copyright & Ownership

**Copyright © 2026 Clock Tower 6 ([https://clocktower6.com/](https://clocktower6.com/)). All rights reserved.**

This repository is a showcase only and contains no Driftscape application source code. No open-source license is granted. See [COPYRIGHT.md](./COPYRIGHT.md) for full terms.
