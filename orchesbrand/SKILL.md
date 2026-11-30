---
name: orchesbrand
description: "Trigger: orchesbrand, orquestar branding, pipeline de marca, identidad visual, suite de branding, live sync. Orquesta el pipeline integral de marca desde Oraculo/Diagnostico hasta el Brandbook."
license: Apache-2.0
metadata:
  author: "gentleman-programming"
  version: "5.2"
---

# `orchesbrand` — Orquestador Visual 6×6×6×6×6 Dark-First, ADN Oráculo & PB19 (`v5.2`)

## Activation Contract
Activar para orquestar `chroma` (`v9.2`), `fontgen` (`v8.1`), `envato-font-preview` (`v7.0`), `brand-preview` (`v2.1`), `DESIGN.md` y `brandbook`, tanto para marcas **independientes** (`--chroma-spec` / `--font-spec` / `--brand-brief`) como **con Oráculo** (`--brief <astrobranding_*.md> --shards <15_shards.json>`). Compila un único **`preview.html`** dark-first con `Landing Real` (`1440px`/`390px`), 6 layouts independientes, tintado vivo SVG `<feFlood>` para Envato, cargador Envato (`logo`/`monogram`/`both`) y exportación `brand_selection.json` para `--apply-selection`.

## Input Routes
- **Art Direction First (Por Defecto):** `orchesbrand --brand <BRAND> --vertical <slug> --brand-brief <brand_brief.json> [--chroma-spec <ws>/brand/chroma_spec.json] [--font-spec <ws>/brand/font_spec.json] --output-dir <ws>/brand --audit`
- **Con Oráculo Explícito:** `orchesbrand --brand <Project> --vertical <slug> --project-dir <dev> --brief <astrobranding_*.md> --shards <15_shards.json> --preview-texts "<MARCA>" --audit`
- **Aplicar Selección Definitiva:** `orchesbrand --apply-selection <brand_selection.json> --output-dir <ws>/brand [--astro-repo <ruta_astro>]`

## Affirmative Operational Standards
1. **Estudio Unificado 6×6×6×6×6 Dark-First (`preview.html`):** Presenta 6 mundos `OKLCH` dark-first con gradientes multi-stop anti-banding (`chroma v9.2`), 6 ecosistemas tipográficos de 4 roles (`fontgen v8.1`), 6 variantes de morfología ADN Oráculo con esquinas suaves (`squircle`/`round`), 6 disposiciones de Landing, 6 marcos `symbol` reactivos al Chroma vivo y 6 presets `kinetic` con recarga, espera inicial y duración configurables.
2. **Cargador Envato en Vivo & Tintado Chroma:** Pega cualquier URL/UUID de Envato y asígnala como Logo, Monograma o **Ambos** (`both`) con tintado `<feFlood>` reactivo al Chroma activo.
3. **Exportación `brand_selection.json` & `--apply-selection`:** Emite un JSON definitivo (`orchesbrand-selection/v1`) con paquetes `@fontsource-variable/*`, layout y timing kinetic; lo aplica sin destruir `brand_architecture`, léxico, rutas ni copy en `--astro-repo`.
4. **Verificación:** Valida con `orchesbrand --test` y `brand-preview --test` (Chrome Headless E2E).

## References
- [`references/pipeline.md`](file:///var/www/zerops-astro-skills/orchesbrand/references/pipeline.md) · [`references/usage.md`](file:///var/www/zerops-astro-skills/orchesbrand/references/usage.md) · [`references/infra.md`](file:///var/www/zerops-astro-skills/orchesbrand/references/infra.md)
- [`assets/schemas/pipeline_state.schema.json`](file:///var/www/zerops-astro-skills/orchesbrand/assets/schemas/pipeline_state.schema.json) · [`assets/schemas/brandview_state.schema.json`](file:///var/www/zerops-astro-skills/orchesbrand/assets/schemas/brandview_state.schema.json)
