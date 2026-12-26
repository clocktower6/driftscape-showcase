# Driftscape Roadmap

This roadmap summarizes what is **currently live in production**, what is **actively in development**, and what is **planned for future exploration**.

> **Status Note:** Driftscape's current verified production release at [https://driftscape.music](https://driftscape.music) is **`v0.3 — Interchangeable Faceplates`**. Items listed under *In Development* and *Planned* are not yet live in production and remain subject to listening review and iteration.

---

## Completed & Live in Production

- **`v0.2` — Unified Adaptive Buffered Audio Engine:** Stable offline-rendered buffered playback architecture, dynamic multi-instrument rack, 7 synthesis families, and 18 factory environments.
- **`v0.2.1` — Sonic Depth & Musicality:** Expanded library to 63 original synthesized instruments, soft percussion voices, persistent layer activity modes (`continuous`, `sustained`, `recurring`, `occasional`), Lo-Fi Ambient genre (4 environments), and rebuilt factory mixes (22 environments across 9 genres).
- **`v0.2.2` — Intuitive Control & Exploration:** Accessibility and mobile usability pass, Undo/Redo history with gesture coalescing, Favorites, Recently Played history, and clear engine transition status.
- **`v0.2.3` — Virtual Instrument Interface:** Hardware-inspired dark graphite virtual instrument redesign with horizontal visualizer strip, accessible rotary knobs, vertical mixer faders, per-channel detail drawers, and compact library/save overlays.
- **`v0.2.4` — Hardware Controls & Musical Expression:** Illuminated round Power switch, rotary Master Volume knob reaching strict silence at `0%`, Global Harmony controls (12-key transposition, scale/mode selection, stepped BPM), per-channel pitch controls (Octave, Transpose, Detune), and radio-style environment tuning.
- **`v0.2.5` — Hardware Faceplate:** Approved reference instrument geometry with expanded panoramic canvas display, left-aligned unclipped telemetry, horizontal radio channel rail, `70px` expression knobs, and decoupled faceplate design tokens.
- **`v0.3` — Interchangeable Faceplates:** Seven distinct hardware-inspired faceplates (**Graphite**, **Analog Studio**, **Outrun**, **Silver Signal**, **Midnight FM**, **Color Lab**, **Vintage Hi-Fi**) with instant, zero-interruption switching and local session persistence.

---

## In Development (Pre-Release Preview / UAT)

### `v0.4 — Rhythm & Groove` *(Active Development & Listening Review)*
Expanding Driftscape beyond predominantly ambient textures into evolving, beat-driven lo-fi hip-hop, jazz & chill, downtempo/trip-hop, organic polyrhythm, and electronic groove compositions while preserving the approved `v0.3` faceplate layout and adaptive buffered engine:

- **Shared-Clock Generative Rhythm Engine:** Coordinated multi-bar pattern families across beat-driven genres, separating consistent structural beats (kick, backbeat, primary timekeeping) from supporting, ghost, fill, and decorative percussion, locked to groove basslines across buffer boundaries.
- **Expanded Percussion & Melodic Palette:** Additional synthesized percussion voices (kicks, brushed snares, sweeps, claps, cymbals, shakers, organic hand drums, and experimental textures) paired with new lo-fi, jazz, and acoustic melodic instruments.
- **Coordinated Percussion Kits:** Ready-to-add multi-voice drum kits integrated into the existing Add Instrument workflow with live groove auditioning and explicit rack-capacity handling.
- **New Beat-Driven Factory Environments:** Curated additions spanning Lo-Fi Hip-Hop, Jazz & Chill, Downtempo / Trip-Hop, Organic / Meditative, and Ambient Synthwave, tuned for comfortable extended headphone listening.

---

## Planned & Exploring (Future Releases)

The following directions are documented for future evaluation after `v0.4` listening acceptance is complete. Timelines and scopes are intentionally flexible:

- **Expanded Performance Workspaces:** Dedicated performance-oriented views and deeper real-time macro/scene manipulation without cluttering the core faceplate.
- **Linked Multi-Instrument Modes (`Blend`, `Morph`, `Ensemble`):** Cross-environment blending, smooth morphing between musical worlds, and coordinated multi-layer scene recalls.
- **Web MIDI Integration:** External hardware controller mapping for rotary expression knobs, mixer faders, performance triggers, and harmony controls.
- **Additional & Custom Faceplate Packs:** Expanding the visual faceplate collection built on the existing presentation-token architecture.
- **Preset Sharing & Sync (Exploration):** Optional ways to share custom environments cleanly across devices while preserving Driftscape's zero-account, instant-play core experience.

---

Have a musical idea, faceplate suggestion, or workflow request? Open a [Feature Request](../../issues/new?template=feature_request.yml) to share feedback.

*Copyright © 2026 Clock Tower 6 ([https://clocktower6.com/](https://clocktower6.com/)). All rights reserved. See [COPYRIGHT.md](./COPYRIGHT.md).*
