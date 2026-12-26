# Driftscape Architecture Overview

> **Notice:** This document provides a high-level architectural overview of **Driftscape** for portfolio and technical-review purposes. Driftscape is proprietary software; internal source code, synthesis algorithms, DSP parameters, and preset definitions are intentionally omitted. See [COPYRIGHT.md](./COPYRIGHT.md).

---

## Design Principles

Driftscape is engineered around three core goals:

1. **Glitch-Free Continuity on Consumer Hardware:** Generative music is only relaxing if playback never crackles, stalls, or drops out—even while switching themes, resizing windows, or browsing instruments on laptops and mobile devices.
2. **Real-Time Responsiveness Without Real-Time DSP Fragility:** Turning a knob, changing key or tempo, or tuning to a new environment should feel immediate and musical without overloading the browser's audio render thread.
3. **Strict Separation of Presentation from Musical State:** Visual themes, faceplates, and responsive layouts are decoupled from audio synthesis and composition logic so the instrument's appearance can change instantaneously without touching playback.

---

## High-Level System Architecture

```mermaid
flowchart LR
    UI["Hardware Faceplate UI\n& Design-Token Layer"] --> State["Session State &\nTransition Coordinator"]
    State --> Director["Deterministic Musical Director\n(Harmony, Motifs, Rhythm, Arcs)"]
    Director --> Renderer["Adaptive Offline\nSection Renderer"]
    Renderer --> Queue["Buffered Playback Queue\n(Crossfaded Handoffs)"]
    Queue --> AudioOut["Native Web Audio Output\n(Master Gain & Safety Limiter)"]
    Queue --> Visuals["Audio-Reactive\nPanoramic Visualizer"]
    UI -. "Instant CSS Token Swap\n(No Audio Interruption)" .-> Visuals
```

---

## Core Architectural Layers

### 1. Adaptive Buffered Audio Engine
Rather than synthesizing dozens of real-time oscillators, filters, and effects continuously on every audio callback, Driftscape uses a **Unified Adaptive Buffered Audio Engine** built on native Web Audio (`AudioContext` and `OfflineAudioContext`):

- **Phrase-Aligned Offline Rendering:** Upcoming musical sections (plus natural release and effect tails) are deterministically rendered ahead of time into stereo PCM buffers.
- **Click-Free Handoffs:** Rendered sections are scheduled sample-accurately on Web Audio with overlapping natural tails, eliminating main-thread timer jitter and CPU spikes during playback.
- **Coalesced Musical Transitions:** Rapid user gestures—such as sweeping an Expression knob, stepping BPM, transposing key, or tuning across environments—are coalesced so obsolete render requests are safely superseded and replacement sections crossfade cleanly at musical boundaries while existing playable audio continues uninterrupted.
- **Immediate Control Path:** Master volume adjustments operate directly on the live output gain stage (reaching strict silence at `0%` without triggering buffer regeneration), backed by a safety limiter to protect output headroom.
- **Safe Non-Interruptive Auditioning:** Previewing instruments in the library runs bounded, mutually exclusive audition clips alongside the active generative composition without destabilizing the playback queue.

### 2. Deterministic Generative Composition Layer
Driftscape separates *what* is played from *how* it is synthesized:

- **Harmonic Progression & Voice Leading:** Supports all twelve chromatic keys and multiple musical scales/modes, maintaining smooth chord voicings and coherent transposition across bass, pads, keys, melodies, and arpeggios while leaving non-pitched percussion and environmental textures untransposed.
- **Persistent Layer Activity Model:** Instrument layers operate with distinct musical roles and persistence profiles—*continuous* environmental beds, *sustained* harmonic tones, *recurring* basslines/motifs/grooves, and *occasional* melodic accents—preventing unintended silent gaps while preserving space and restraint.
- **Multi-Minute Arrangement Arcs:** Compositions evolve gradually across long-form musical sections, responding deterministically to the six Expression controls (**Warmth**, **Density**, **Motion**, **Space**, **Tension**, **Evolution**) and six Perform actions (**Bloom**, **Ebb**, **Freeze**, **Wander**, **Reimagine**, **Restore**).
- **Checkpointed Continuity:** Compositional state can be checkpointed at section boundaries so configuration changes regenerate future sections seamlessly without resetting the musical timeline.

### 3. Native Multi-Method Synthesis Palette
All 63 production instruments in `v0.3` are synthesized directly in the browser with zero external audio sample downloads:

- **Seven Synthesis Families:** Subtractive synthesis, frequency modulation (FM), additive synthesis, modal/physical-inspired resonators, plucked-string modeling, filtered procedural environmental textures, and multi-component hybrid percussion and brush voices.
- **Per-Channel Sound & Pitch Shaping:** Each mixer channel supports independent volume, stereo pan, density, reverb/delay sends, musical role/behavior, and native pitch adjustments (Octave, Transpose, and Detune) integrated directly into synthesis rendering.

### 4. Presentation & Interchangeable Faceplate Layer
- **Locked Ergonomic Reference Geometry:** Desktop, tablet, and mobile layouts share a unified virtual-instrument control hierarchy (left transport column, panoramic visualizer, horizontal radio tuner, harmony/expression/perform deck, and vertical console mixer).
- **Token-Driven Themes:** All seven faceplates (**Graphite**, **Analog Studio**, **Outrun**, **Silver Signal**, **Midnight FM**, **Color Lab**, **Vintage Hi-Fi**) are driven through declarative presentation tokens covering surfaces, materials, knob caps, fader tracks, typography, lighting, and visualizer palettes.
- **Zero-Disruption Theme Switching:** Changing faceplates updates presentation tokens in place—preserving playback, active buffers, custom settings, and Undo/Redo history without marking musical environments as unsaved.

### 5. Local-First Persistence & Verification
- **Zero-Account Client-Side Storage:** Custom environments, favorites, recent history, and faceplate preferences are stored locally in the browser with schema-validated JSON import/export and backward compatibility across versions.
- **Isolated Developer Diagnostics:** Audio isolation benches and telemetry diagnostics live on standalone developer routes outside the primary instrument UI, keeping the user-facing instrument uncluttered while supporting automated audio-safety and rendering-performance verification.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend Framework** | React 19, TypeScript, Vite |
| **Styling & Theming** | Custom CSS Design-Token Architecture, Tailwind CSS |
| **Audio Engine** | Native Web Audio API (`AudioContext`, `OfflineAudioContext`) |
| **Visualization** | HTML5 Canvas (frame-rate bounded, reduced-motion aware) |
| **Iconography** | Lucide Icons + Custom Accessible SVG Rotary Controls |
| **Testing & Quality** | Vitest (unit, rendering, and state regression suites), Playwright (responsive UI & audio checks) |
| **Hosting & Delivery** | Static Edge Deployment on Vercel ([https://driftscape.music](https://driftscape.music)) |

---

*Copyright © 2026 Clock Tower 6 ([https://clocktower6.com/](https://clocktower6.com/)). All rights reserved. See [COPYRIGHT.md](./COPYRIGHT.md).*
