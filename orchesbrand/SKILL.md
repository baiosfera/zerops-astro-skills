---
name: orchesbrand
description: "Trigger: orchesbrand, orquestar branding, pipeline de marca, identidad visual, suite de branding, live sync. Orquesta el pipeline integral de marca desde Oraculo/Diagnostico hasta el Brandbook."
license: Apache-2.0
metadata:
  author: "gentleman-programming"
  version: "4.6"
---

# `orchesbrand` — Orquestador Visual Art-Direction-First & PB19 (v4.6)

## Activation Contract
Activar para orquestar `chroma` (`v8.1`), `fontgen` (`v7.1`), `previews` (`envato-font-preview v6.0`), `DESIGN.md` y `brandbook`, tanto para marcas **independientes** (ruta por defecto mediante `--chroma-spec` / `--font-spec` / `--brand-brief`) como **con Oráculo** mediante opt-in explícito (`--brief <astrobranding_*.md> --shards <15_shards.json>`). Las fases vectoriales (`symbol v2.0`) y de movimiento (`kinetic v3.0`) operan desacopladas sobre los mismos tokens `OKLCH` y piezas SVG reales.

## Input Routes (Art-Direction First · Oráculo Opt-In)
- **Art Direction First (Por Defecto):** `orchesbrand --brand <BRAND> --vertical <slug> --brand-brief <brand_brief.json> [--chroma-spec <ws>/brand/chroma_spec.json] [--font-spec <ws>/brand/font_spec.json] --output-dir <ws>/brand --audit`
  *(Detecta automáticamente `chroma_spec.json` y `font_spec.json` dentro de `--output-dir` cuando existen).*
- **Con Oráculo Explícito:** `orchesbrand --brand <Project> --vertical <slug> --project-dir <dev> --brief <astrobranding_*.md> --shards <15_shards.json> --preview-texts "<MARCA>" --audit`

## Affirmative Operational Standards
1. **Separación Dirección de Arte vs Compilación (`chroma v8.1`):** Diseña entre 3 y 6 mundos cromáticos en `chroma_spec.json` cubriendo todo el espectro `OKLCH` (`0°–360°`), compila con gamut mapping CSS Color 4, Step-9 oscuro saturado (`on_primary >= 4.5:1`), `layered_depth` (`--brand-gradient-hero`, `--brand-gradient-cta`, `--brand-glow-radial`, `--brand-surface-highlight`, `--brand-shadow-card`), WCAG 2.2 AAA, APCA `0.0.98G-4g` y auditoría acromática `C=0`.
2. **Tipografía Curada & Galería Compacta (`fontgen v7.1` + `envato-font-preview v6.0`):** Compila `font_spec.json` sobre 26 familias variables auto-hospedables, filtra ruido en Envato, emite `astro_web_ready` (`CLS = 0`) y genera `previews/fontgen_preview.html` con 1 texto de marca por defecto.
3. **Merge No Destructivo, Symbol & Kinetic (`v2.0` / `v3.0`):** Actualiza `design_system` (`colors`, `typography`, `dtcg_tokens`, `astro_web_ready`) y `brand_colors` en `brandbook.json` + `brandbook-theme.css` preservando `brand_architecture` y léxico; integra `symbol-engine` y `kinetic-engine` (6 presets GPU-only con loop continuo y `Loop: ON/OFF` inmediato) y valida con `orchesbrand --test`.

## References
- [`references/pipeline.md`](file:///var/www/zerops-astro-skills/orchesbrand/references/pipeline.md) · [`references/usage.md`](file:///var/www/zerops-astro-skills/orchesbrand/references/usage.md) · [`references/infra.md`](file:///var/www/zerops-astro-skills/orchesbrand/references/infra.md)
- [`assets/schemas/pipeline_state.schema.json`](file:///var/www/zerops-astro-skills/orchesbrand/assets/schemas/pipeline_state.schema.json) · [`assets/schemas/brandview_state.schema.json`](file:///var/www/zerops-astro-skills/orchesbrand/assets/schemas/brandview_state.schema.json)
