---
name: orchesbrand
description: "Trigger: orchesbrand, orquestar branding, pipeline de marca, identidad visual, suite de branding, live sync. Orquesta el pipeline integral de marca desde Oraculo/Diagnostico hasta el Brandbook."
license: Apache-2.0
metadata:
  author: "gentleman-programming"
  version: "5.0"
---

# `orchesbrand` — Orquestador Visual Art-Direction-First, 8D Oráculo & PB19 (`v5.0`)

## Activation Contract
Activar para orquestar `chroma` (`v9.0`), `fontgen` (`v8.0`), `envato-font-preview` (`v7.0`), `brand-preview` (`v1.0`), `DESIGN.md` y `brandbook`, tanto para marcas **independientes** (ruta por defecto mediante `--chroma-spec` / `--font-spec` / `--brand-brief`) como **con Oráculo** mediante opt-in explícito (`--brief <astrobranding_*.md> --shards <15_shards.json>`). Compila un único **`preview.html`** unificado con Landing Real, Mundos Chroma, Tipografía & Envato y ADN Oráculo 8D. Las fases vectoriales (`symbol v2.0`) y de movimiento (`kinetic v3.0`) operan desacopladas sobre los mismos tokens `OKLCH` y piezas SVG reales.

## Input Routes (Art-Direction First · Oráculo Opt-In)
- **Art Direction First (Por Defecto):** `orchesbrand --brand <BRAND> --vertical <slug> --brand-brief <brand_brief.json> [--chroma-spec <ws>/brand/chroma_spec.json] [--font-spec <ws>/brand/font_spec.json] --output-dir <ws>/brand --audit`
  *(Detecta automáticamente `chroma_spec.json` y `font_spec.json` dentro de `--output-dir` cuando existen).*
- **Con Oráculo Explícito:** `orchesbrand --brand <Project> --vertical <slug> --project-dir <dev> --brief <astrobranding_*.md> --shards <15_shards.json> --preview-texts "<MARCA>" --audit`

## Affirmative Operational Standards
1. **Color & Morfología 8D (`chroma v9.0` + `oraculo_morphology`):** Diseña entre 3 y 6 mundos cromáticos en `chroma_spec.json` (`OKLCH` `0°–360°`, Step-9 `on_primary >= 4.5:1`, `layered_depth`, WCAG 2.2 AAA, APCA `0.0.98G-4g`, auditoría `C=0`) y compila `design_dna` (`corner-shape` en `@supports`, `button_style`, luz/sombra, ángulo de gradiente, `layout_archetype` y cinética).
2. **Tipografía Curada & Preview Unificado (`fontgen v8.0` + `envato-font-preview v7.0` + `brand-preview v1.0`):** Compila `font_spec.json` sobre 26 familias variables auto-hospedables (`astro_web_ready`, `CLS = 0`, `typography_dna`), extrae SVGs Envato con `--no-html` y consolida un único `preview.html` interactivo (Landing Real en 1440px/390px, Mundos Chroma, Tipografía & Envato y ADN Oráculo).
3. **Merge No Destructivo, Symbol & Kinetic (`v2.0` / `v3.0`):** Actualiza `design_system` (`colors`, `typography`, `design_dna`, `dtcg_tokens`, `astro_web_ready`) y `brand_colors` en `brandbook.json` + `brandbook-theme.css` preservando `brand_architecture` y léxico; integra `symbol-engine` y `kinetic-engine` y valida con `orchesbrand --test`.

## References
- [`references/pipeline.md`](file:///var/www/zerops-astro-skills/orchesbrand/references/pipeline.md) · [`references/usage.md`](file:///var/www/zerops-astro-skills/orchesbrand/references/usage.md) · [`references/infra.md`](file:///var/www/zerops-astro-skills/orchesbrand/references/infra.md)
- [`assets/schemas/pipeline_state.schema.json`](file:///var/www/zerops-astro-skills/orchesbrand/assets/schemas/pipeline_state.schema.json) · [`assets/schemas/brandview_state.schema.json`](file:///var/www/zerops-astro-skills/orchesbrand/assets/schemas/brandview_state.schema.json)
