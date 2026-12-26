# Changelog

This changelog tracks verified production releases of **Driftscape** ([https://driftscape.music](https://driftscape.music)).

For upcoming work currently in development or planned for future releases, see [ROADMAP.md](./ROADMAP.md).

---

## [v0.3] — 2026-12-26 — Interchangeable Faceplates

Introduced seven interchangeable hardware-inspired faceplates built on the approved `v0.2.5` reference instrument layout, allowing instant visual customization without interrupting audio playback or altering musical state.

### Highlights
- **Compact Header Faceplate Switcher**: Added a palette switcher in the top utility bar (displaying the active theme name on desktop and a compact icon on mobile) with miniature material/color previews, keyboard navigation, and local persistence across sessions (defaulting to **Graphite**).
- **Seven Hardware-Inspired Faceplates**:
  - **Graphite** *(Default)* — Dark machined graphite enclosure with dynamic genre-responsive accent lighting.
  - **Analog Studio** — Textured charcoal metal, warm ivory labels, matte knobs with crisp white indicators, cream fader caps, vintage step-key colors, amber activity meters, and warm amber display.
  - **Outrun** — Midnight navy and violet chassis, smoked-glass display, magenta/cyan/violet/sunset-orange accents, illuminated rotary dial rings, and selectively illuminated faders and pads.
  - **Silver Signal** — Light satin anodized aluminum chassis, dark engraved typography, brushed metallic knobs with dark scale markings, muted olive-gray LCD display, and restrained vermilion indicators.
  - **Midnight FM** — Matte black vintage automotive fascia, dark rubberized knobs, and monochrome emerald-green VFD fluorescent display and indicators.
  - **Color Lab** — Light warm off-white molded chassis, individually color-coded expression knobs (orange, cobalt, ochre, mint), clean geometric display, and softly rounded controls.
  - **Vintage Hi-Fi** — Subtle walnut side trim, brushed champagne aluminum control surfaces, machined metallic knobs, warm cream typography on dark glass, and blue/amber receiver display.
- **Seamless Visual Switching**: Adapts display styling, contrast, typography, and audio-reactive visualizer palettes per faceplate without recreating the audio engine, regenerating buffers, or marking musical environments as unsaved.

---

## [v0.2.5] — 2026-12-26 — Hardware Faceplate

Approved the unified hardware-inspired faceplate as Driftscape's reference instrument layout and established the presentation token architecture for interchangeable visual themes.

### Highlights
- **Consolidated Transport Column**: Paired an upper-left illuminated Power switch (`44×44px` accessible touch target) above an independently centered oversized Master Volume rotary knob.
- **Continuous Panoramic Display**: Expanded the audio-reactive visualizer horizontally with borderless, left-aligned environment typography (genre, channel number, large unclipped environment title, BPM, key, scale, and live chord symbol) integrated directly into the display.
- **Horizontal Radio Tuner Bar**: Scrollable clickable channel rail (`01–22` plus custom environments), Previous/Next stepping controls, genre-grouped environment dropdown, and Favorites toggle.
- **Expression, Harmony & Perform Deck**: Six enlarged rotary Expression knobs (**Warmth**, **Density**, **Motion**, **Space**, **Tension**, **Evolution**) with legible numeric readouts alongside compact Harmony controls (Key, Scale, BPM) and tactile Perform pads (**Bloom**, **Ebb**, **Freeze**, **Wander**, **Reimagine**, **Restore**).
- **Refined Console Channel Strips**: Illuminated Enable toggles, unobtrusive numbered layer labels, Solo toggles, 10-segment note-activity LED meters, calibrated vertical faders, two-line sound-swap buttons with tooltips, and a single consolidated **+ Add Instrument** workflow.

---

## [v0.2.4] — 2026-12-26 — Hardware Controls, Radio Tuning & Musical Expression

- Replaced separate Play/Stop buttons with an illuminated round Power switch reflecting live engine state (`Off`, `Preparing`, `On`, `Error`) and replaced the horizontal volume slider with a smooth rotary Master Volume knob where `0%` produces complete silence without buffer regeneration.
- Removed redundant Master Mute and Silence buttons from the primary faceplate while preserving safe power-off cancellation of playback and previews.
- Added **Global Harmony** controls: chromatic 12-key transposition, Scale/Mode selection, live chord readout, and stepped global BPM adjustment with coalesced, phrase-aligned musical transitions.
- Expanded per-instrument detail drawers with individual **Octave** (`-2` to `+2`), **Transpose** (`-12` to `+12` semitones), and **Detune** (`-50` to `+50` cents) integrated directly into synthesis rendering, persisted in custom environments and Undo/Redo history.
- Introduced radio-style environment tuning with coalesced settling and synchronized direct selection.

---

## [v0.2.3] — 2026-12-26 — Virtual Instrument Interface

- Redesigned Driftscape from a conventional web layout into a unified dark graphite virtual musical instrument featuring a dedicated top visualizer strip, accessible SVG rotary knobs, tactile performance buttons, and a vertical console-style mixer with expandable per-channel detail drawers.
- Streamlined environment browsing, instrument library selection, and custom environment saving into compact overlays while retaining full preset management (rename, duplicate, delete, import, and export).
- Separated developer diagnostic tools onto a standalone route so the main interface remains clean and focused on music.

---

## [v0.2.2] — 2026-12-25 — Intuitive Control & Exploration

- Completed a full usability and accessibility pass across desktop, tablet, and mobile: larger controls, `>= 44×44px` touch targets, keyboard navigation, visible focus states, and zero unintended horizontal overflow.
- Added bounded **Undo / Redo** with coalesced slider gestures, **Reset Expression**, **Reset Mix**, **Restore Environment**, **Favorites**, and **Recently Played** history persistence.
- Refined playback status indicators (`Playing`, `Preparing`, `Applying Changes`, `Transitioning`, `Stopped`) tied directly to buffered audio engine state.

---

## [v0.2.1] — 2026-12-25 — Sonic Depth & Musicality

- Conducted a comprehensive sound-design audit and expanded the native instrument library to **63 synthesized instruments**, adding a dedicated soft percussion collection (rounded/muted kicks, brushed snare sweeps and taps, dusty snares, rim clicks, shakers, frame drums, mallets, and low cinematic drums) and layered multi-component voices.
- Introduced configurable layer persistence modes (`continuous`, `sustained`, `recurring`, `occasional`) and improved harmonic voice leading, overlapping releases, phrasing, and multi-minute arrangement arcs.
- Added the **Lo-Fi Ambient** genre with four original environments (*Rainy Café*, *After Hours*, *Sunday Morning*, *Window Seat*) and rebuilt all 18 existing factory environments (**22 factory environments across 9 genres**).
- Upgraded instrument previews with role-appropriate audition phrases that run alongside active playback without disrupting the buffered engine.

---

## [v0.2] — 2026-12-25 — Unified Adaptive Buffered Audio Baseline

- Established Driftscape's **Unified Adaptive Buffered Audio Engine**, dynamic multi-instrument rack, seven synthesis families, 18 factory environments across eight genres, local custom environment persistence, and audio-reactive visualization.

---

*Copyright © 2026 Clock Tower 6 ([https://clocktower6.com/](https://clocktower6.com/)). All rights reserved. See [COPYRIGHT.md](./COPYRIGHT.md).*
