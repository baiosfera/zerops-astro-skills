---
name: chroma
description: "Trigger: chroma, paleta de color, oklch, wcag aaa, apca, psicologia del color, tokens de color, contraste de marca, ecosistemas cromáticos. Diseña y compila hasta 6 ecosistemas cromáticos en OKLCH con profundidad PB19 y ratios WCAG AAA/APCA."
license: Apache-2.0
metadata:
  author: "gentleman-programming"
  version: "9.1"
---

# `chroma` — Full-Spectrum OKLCH, 6× ADN Oráculo Morphology & DTCG Engine (v9.1)

## Activation Contract
Activate when conceiving, compiling, or auditing brand color and surface-morphology systems with `chroma-engine` (`v9.1`) aligned to Playbook 19, Radix Colors Step-9 saturation discipline, CSS Borders 4 (`corner-shape` with smooth `squircle`/`round`/`superellipse` defaults), and CSS Color Level 5 (`OKLCH` / `Display P3`), emitting `--brand-text-body` (`>= 12:1` AAA prose) and `@layer base` cascade protection. Separates **Creative Art Direction** (`chroma_spec.json`, authored fresh per brand across the complete 360° OKLCH wheel) from **Deterministic Engineering Compilation** (6 chromatic ecosystems always synthesized, 6 `design_dna_variants` selectable via `--dna-variant`, WCAG 2.2 AAA, APCA `0.0.98G-4g`, achromatic `C=0` Z-elevation monotonicity, `layered_depth` CSS tokens, and W3C DTCG 2025.10 composite tokens).

## Two-Stage Workflow & Explicit Opt-In Isolation
1. **Stage 1 — Bespoke Art Direction (`chroma_spec.json`):** Author 3 to 6 distinct chromatic worlds in `<ws>/brand/chroma_spec.json` grounded in the brand brief, audience mood, and full 360° OKLCH spectrum.
   - Anchor **Oráculo** explicitly via `--brief <astrobranding_*.md> --mode brief` or `--shards <15_shards.json>`.
2. **Stage 2 — Compile & Harden:**
   `chroma-engine --brand <BRAND> --spec <ws>/brand/chroma_spec.json --output-dir <ws>/brand`
   - Direct alternatives: `--palette-json <palettes.json>`, `--seed-hex "#HEX"`, `--mode brief --brief <astrobranding_*.md>`, or multi-hue editorial synthesis.
3. **Workspace Isolation:** Emits solely inside `--output-dir` (`chroma_manifest.json` and unified `preview.html` via `brand_preview.py`).

## Affirmative Operational Standards
1. **Full 360° OKLCH Fidelity & Step-9 Dark CTAs:** Preserves art-director pigments verbatim when accessible across all hues (amber, petrol, plum, terracotta, olive, indigo, crimson). In dark mode, renders rich **Step-9 saturated CTAs** (`L ~ 0.46–0.56` with crisp off-white `on_primary >= 4.5:1`) or warm bone monochrome (`#f2efe9`).
2. **PB19 Surface Depth & Tinted Neutrals:** Declares `color_strategy` (`Restrained`, `Committed`, `Full Palette`, `Drenched`), `60-30-10` proportion, tinted OKLCH neutrals (`C ~ 0.005–0.014`), and `elevation_style` (`layered_depth`, `soft_shadow`, or `border_1px`) emitting `--brand-gradient-hero`, `--brand-gradient-cta`, `--brand-glow-radial`, `--brand-surface-highlight`, and `--brand-shadow-card`.
3. **CSS Color 4 Gamut Mapping & Display P3:** Clamps `sRGB` via binary search in `OKLCH` chroma (`gamut_map_oklch`) preserving perceptual Lightness and Hue while emitting `color(display-p3 ...)`.
4. **Dark-Mode Z-Elevation & Achromatic Audit (`C = 0`):** Enforces progressive dark elevation (`Z0 < Z1 <= Z2 <= Z3`), luminance delta `>= 0.55`, and complete 3-layer DTCG 2025.10 tokens (`primitive -> semantic -> component`).
5. **Physical & Visual Verification:** Guarantees WCAG 2.2 AAA (`>= 7.0:1` UI headings, `--brand-text-body >= 12.0:1` prose distinct from `--brand-muted`), AA (`>= 4.5:1` controls/muted), APCA (`|Lc| >= 75` body), Tailwind v4 `@layer base` element wrapping, `@supports (corner-shape: round)` progressive enhancement, passes `chroma-engine --test`, and verifies unified `preview.html` in headless Chrome.

## References
- [`references/usage.md`](file:///var/www/zerops-astro-skills/chroma/references/usage.md) · [`references/infra.md`](file:///var/www/zerops-astro-skills/chroma/references/infra.md)
- [`assets/schemas/chroma_manifest.schema.json`](file:///var/www/zerops-astro-skills/chroma/assets/schemas/chroma_manifest.schema.json) · [`assets/templates/chroma_manifest_template.json`](file:///var/www/zerops-astro-skills/chroma/assets/templates/chroma_manifest_template.json)
