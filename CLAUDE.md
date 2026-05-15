# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

A HyperFrames demo composition: a 103.6-second, 1920×1080 product trailer beat-synced to an action-trailer rock track. The product is fictional ("Product Name") — this is a sample showing how to drive a multi-scene composition off detected musical structure.

Source of truth for **brand/animation direction** is `index.html` itself. Source of truth for **beat timings** is `analysis.json`.

## Commands

```bash
npm run dev      # Studio preview (long-running, hot-reloads; run with run_in_background: true)
npm run check    # lint + validate + inspect (always run after editing index.html)
npm run render   # render to MP4
```

Studio URL after `npm run dev`: **http://localhost:3002/#project/product-test** (not bare `/`).

Re-run the beat analysis (only if the soundtrack changes):

```bash
.venv/bin/python scripts/analyze.py soundtrack.mp3 > analysis.json
```

The `.venv/` exists for this — it has `librosa` installed. Recreate with `python3 -m venv .venv && .venv/bin/pip install librosa` if missing.

## Skills to invoke first

Before touching `index.html`, GSAP, or audio: invoke `/hyperframes` (composition rules, timeline contract, layout-before-animation), `/gsap` (timeline + tween patterns), `/hyperframes-cli` (lint/inspect/render). The framework rules (`window.__timelines` registration, `class="clip"` on every timed element, no `Math.random()`/`Date.now()`, no `repeat: -1`) are non-negotiable — skipping the skill produces silently-broken compositions.

## Architecture

**Single-file composition.** All seven scenes live in `index.html` (~500 lines) — there is no `compositions/` subdirectory, sub-compositions, or registry blocks. The file-too-large lint warning is acknowledged; splitting was rejected as added complexity for an animated trailer.

Scene structure: each scene is a sibling `<div class="scene s{N}">` inside a `#shake` wrapper, absolutely positioned to fill the frame, starting at `opacity: 0`. The single GSAP timeline crossfades scene wrappers in/out (not individual elements) — that crossfade IS the inter-scene transition. Scenes do NOT use exit animations on their contents; only the final scene fades elements out. This matters: adding `gsap.to(..., {opacity: 0})` on a scene-1 element before the scene-2 crossfade will leave an empty frame between scenes.

**Scene timing is data-driven from the soundtrack.** Boundaries come from librosa's agglomerative segmentation in `analysis.json` (`segment_boundaries`):

| Scene | Time | Role |
|-------|------|------|
| s1    | 0 → 6.4s    | intro / anticipation |
| s2    | 6.4 → 16.7s | title drop (peak energy at 12.1s — color burst, shake, double flash) |
| s3    | 16.7 → 36.9s | Feature: Speed (gauge counter) |
| s4    | 36.9 → 59.1s | Feature: Scale (3 stat cards + bars) |
| s5    | 59.1 → 72.2s | Feature: Teams (testimonial + stars + logo wall) |
| s6    | 72.2 → 97.7s | Pricing (3 tiers + CTA) |
| s7    | 97.7 → 103.6s | Outro (gradient wordmark + fadeout) |

Within scenes, beat-synced punctuation tweens (scale pulses, flashes, shakes) target individual strong beats from `analysis.json.beat_energy`. If you re-time scene boundaries, also update the in-scene beat arrays — they are literal numeric arrays in the timeline script and don't auto-sync.

**Persistent layers.** `#bg-stage` (drifting mesh + grain + vignette + scanlines), `#hud` (REC dot, running time counter, corner brackets, URL), `#flash`, `#burst`, `#shake`, `#fadeout`, and `#music` all have `data-start="0" data-duration="103.6"` so they exist for the whole composition. Helper functions `flashAt(t, peak, dur)`, `burstAt(...)`, and `shakeAt(t, amp, count)` add tweens to the timeline at beat times — use these instead of writing raw flash/shake tweens.

**Animations have `overwrite: "auto"`** on repeating pulse tweens (title micro-pulses, gauge punches, CTA breathing). Without it, the lint flags overlapping tweens on the same property. Keep this when adding new repeating pulses.

## Asset conventions

**Audio file is `soundtrack.mp3`, not `music.mp3`.** It was renamed deliberately to bust the Studio's `cache-control: max-age=3600` on the preview endpoint — the browser had cached an earlier file at `/api/projects/product-test/preview/music.mp3`. If you replace the audio with a new file, give it a new filename and update the `<audio src="...">`. Query-string cache-busters are rejected by `hyperframes lint`.

**No background video file.** The "bg video" is a pure CSS animated mesh (`#bg-stage .mesh` — radial gradients on a slow GSAP drift). README.md documents the swap path for a real `.mp4`.

## Quality bars before declaring work done

- `npm run check` passes (lint errors must be zero; `composition_file_too_large` warning is expected and ignored).
- Contrast warnings flagged at timestamps where a scene is opacity-0 are false positives (validator samples invisible elements against other scenes' visible bg). Only fix warnings whose timestamp falls inside the named scene's active window.
- Inspect warnings on `#mesh` and `#scanline` are marked `data-layout-allow-overflow` — they're intentional drift bleed. Don't "fix" them by clipping.
