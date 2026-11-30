---
name: fontgen
description: "Trigger: fontgen, tipografia, fuentes, matriz tipografica, design tokens de fuentes, emparejamiento tipografico, ecosistemas tipograficos. Genera direccion de arte y 3 ecosistemas tipograficos hibridos (Envato + Fontsource WOFF2) con 6 capas funcionales."
license: Apache-2.0
metadata:
  author: "gentleman-programming"
  version: "9.0"
---

# `fontgen` — Open 66+ WOFF2 Universe, Parallel Live Envato & CLS=0 Engine (v9.0)

## Activation Contract
Activate when conceiving, compiling, or auditing typographic systems with `fontgen-engine` (`v9.0`), `envato-font-preview` (`v7.0`), and `brand-preview` (`v3.0`) aligned to Playbook 19 and Astro 2026 Native Fonts API (`fontProviders.fontsource()` + `fontProviders.local()`). Compiles **6 distinct typographic ecosystems** (`eco-1`..`eco-6`) with an open-world `_resolve_web_font()`, **66+ curated Fontsource/Google families**, intrinsic chart + vertical copy scoring (zero cross-ZCP reliance), fast parallel live Envato discovery (`ThreadPoolExecutor`), 4-role mapping (`display_web`, `body_web`, `logo_brand`, `monogram_icon`), dual `CLS = 0` metric overrides, and unified `preview.html`.

## Two-Stage Workflow & Explicit Opt-In
1. **Stage 1 — Bespoke Art Direction (`font_spec.json`):** Author 3 distinct typographic directions in `<ws>/brand/font_spec.json` (Display Web, Body Web, scale ratio, tracking, and targeted Envato display/accent queries) tailored to brand positioning.
2. **Stage 2 — Compile & Render Specimens:**
   - **Art-Direction Spec (Default):** `fontgen-engine --brand <BRAND> --spec <ws>/brand/font_spec.json --brand-brief <vertical.json> --output-dir <ws>/brand`
   - **Oráculo Opt-In:** Pass `--shards <15_shards.json> --brief <astrobranding_*.md>` explicitly when astrological axes are part of the design brief.
   - **Web + SVG Preview:** `envato-font-preview --from-manifest <ws>/brand/font_manifest.json --chroma <ws>/brand/chroma_manifest.json --texts "MARCA" --out <ws>/brand/previews --output-html <ws>/brand/preview_<nombre>.html`
3. **Workspace Isolation:** Writes solely inside `--output-dir` (`font_manifest.json`, `fontgen_<vertical>.md`) and supports `--sibling-workspaces-dir` / `--exclude-fonts` for cross-vertical distinctness.

## Affirmative Operational Standards
1. **Curated Typographic Pool & <=2 Core Families:** Selects from 26 self-hosted Fontsource variable families (`Source Serif 4`, `Literata`, `EB Garamond`, `Bodoni Moda`, `Bricolage Grotesque`, `Schibsted Grotesk`, `Hanken Grotesk`, `Albert Sans`, `Onest`, `Work Sans`, etc.), keeping active families to `display` + `body` (+ conditional `mono`).
2. **Quality-Scored Envato Discovery:** Filters keyword-stuffed or noisy titles, prioritizes `popular` craft, and verifies live SVG rendering before locking candidates.
3. **Astro 2026 Native Fonts Config:** Generates Context7-compliant `astro.config.mjs` entries (`fontProviders.fontsource()` and `fontProviders.local({ options: { variants: [...] } })`) with self-hosted `WOFF2` bundles.
4. **Dual `CLS = 0` & Unified `preview.html`:** Emits `@font-face` metric overrides for Display and Body, `font-size-adjust: from-font`, `60ch–72ch` prose measure, and crisp `width`/`height`/`viewBox` SVG specimens rendered inside unified `preview.html`.
5. **Byte-Parity & Verification:** Keep `scripts/fontgen_engine.py` byte-identical between `zerops-astrobranding/scripts/` and `zerops-astro-skills/fontgen/scripts/`, pass `fontgen-engine --test` + `envato-font-preview --test` + `brand-preview --test`, and inspect `preview.html` in headless Chrome.

## References
- [`references/usage.md`](file:///var/www/zerops-astro-skills/fontgen/references/usage.md) · [`references/infra.md`](file:///var/www/zerops-astro-skills/fontgen/references/infra.md)
- [`assets/schemas/font_manifest.schema.json`](file:///var/www/zerops-astro-skills/fontgen/assets/schemas/font_manifest.schema.json)
