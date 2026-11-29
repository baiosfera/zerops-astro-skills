---
name: kinetic
description: "Trigger: kinetic, animacion gsap, microinteracciones, motion design, 60fps, opciones animacion, view transitions. Genera 6 presets de motion 60fps GPU-only vinculados a partes reales SVG y transiciones Astro."
license: Apache-2.0
metadata:
  author: "gentleman-programming"
  version: "3.0"
---

# `kinetic` — 60fps GPU-Only Motion, 6 Presets & Living Loops (v3.0)

## Activation Contract
Activate when authoring, testing, or auditing brand motion systems (`60fps`) on `astro-web` via `kinetic-engine` (`v3.0`). Binds directly to real normalized SVG parts (`#symbol-part-1..N` from `symbol_manifest.json`), optionally reads Oráculo §5 cadence (`--brief astrobranding_*.md`), and generates **6 distinct GPU-only presets** combining crisp entrances with visible continuous living loops (`2.6s–3.6s`).

## Canonical CLI & Isolation
```bash
kinetic-engine --symbol <ws>/brand/symbol/symbol_manifest.json [--chroma <ws>/brand/chroma_manifest.json] [--brief <astrobranding_*.md>] --brand "<BRAND>" --output-dir <ws>/brand/kinetic
```
- **Self-Test:** `kinetic-engine --test`
- **Isolation:** Emits solely inside `--output-dir` (`kinetic_manifest.json`, `kinetic_motion.css`, `kinetic_preview.html`).

## Affirmative Operational Standards
1. **Real Selector Binding + Unique Preview Classes:** Binds production CSS to `#symbol-mark` / `#symbol-part-1..N` and preview CSS to `.k-mark` / `.k-part-1..N` (`_prepare_card_svg`), ensuring unique SVG IDs per card across `kinetic_preview.html`.
2. **GPU-Composited Properties Only (`RAIL < 16ms`):** Animates strictly `transform`, `opacity`, and wrapper `clip-path` using smooth editorial easing (`cubic-bezier(0.22, 1, 0.36, 1)`).
3. **6 Authored Presets (`0 KB` CSS Core + Visible Loop):**
   - `editorial_reveal`: masked wrapper entrance + visible `scale(1 -> 1.06)` breath (`3.2s` loop).
   - `staggered_precision`: sequential part rise + out-of-phase `-4px` vertical pulse (`2.8s` loop).
   - `orbital_float`: vertical levitation + gentle `±2.8deg` pendulum sway (`3.6s` loop).
   - `magnetic_pulse`: double focal pulse + expanding GPU radial ring (`2.6s` loop).
   - `counter_assemble`: opposing left/right part entry (`±14px`) + architectural breathing tension (`3.2s` loop).
   - `jewel_shimmer`: emergence + diagonal specular sheen sweep (`3.0s` loop).
4. **Instant Loop Toggle & Reduced Motion:** Clicking `Loop: ON/OFF` toggles `body.no-loop` and immediately calls `replayAll()`, while `@media (prefers-reduced-motion: reduce)` halts all animations cleanly.
5. **Astro View Transitions & Verification:** Emits lazy `requestIdleCallback` `IntersectionObserver` wiring (`astro:before-swap` / `astro:page-load`) and passes `kinetic-engine --test` (including headless Chrome animation + `Loop: OFF` checks).

## References
- [`references/usage.md`](file:///var/www/zerops-astro-skills/kinetic/references/usage.md) · [`references/infra.md`](file:///var/www/zerops-astro-skills/kinetic/references/infra.md)
- [`assets/schemas/kinetic_manifest.schema.json`](file:///var/www/zerops-astro-skills/kinetic/assets/schemas/kinetic_manifest.schema.json)
