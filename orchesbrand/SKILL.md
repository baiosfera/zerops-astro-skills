---
name: orchesbrand
description: "Trigger: orchesbrand, orquestar branding, pipeline de marca, identidad visual, suite de branding, live sync. Orquesta el pipeline integral de marca desde Oraculo/Diagnostico hasta el Brandbook."
license: Apache-2.0
metadata:
  author: "gentleman-programming"
  version: "5.1"
---

# `orchesbrand` — Orquestador Visual 6×6×6×6×6, ADN Oráculo & PB19 (`v5.1`)

## Activation Contract
Activar para orquestar `chroma` (`v9.1`), `fontgen` (`v8.1`), `envato-font-preview` (`v7.0`), `brand-preview` (`v2.0`), `DESIGN.md` y `brandbook`, tanto para marcas **independientes** (`--chroma-spec` / `--font-spec` / `--brand-brief`) como **con Oráculo** (`--brief <astrobranding_*.md> --shards <15_shards.json>`). Compila un único **`preview.html`** interactivo 6×6×6×6×6 con `Landing Real` (`1440px`/`390px`), cargador Envato en vivo y exportación `brand_selection.json` para aplicación determinística en repos `astro-web` nuevos o existentes.

## Input Routes
- **Art Direction First (Por Defecto):** `orchesbrand --brand <BRAND> --vertical <slug> --brand-brief <brand_brief.json> [--chroma-spec <ws>/brand/chroma_spec.json] [--font-spec <ws>/brand/font_spec.json] --output-dir <ws>/brand --audit`
- **Con Oráculo Explícito:** `orchesbrand --brand <Project> --vertical <slug> --project-dir <dev> --brief <astrobranding_*.md> --shards <15_shards.json> --preview-texts "<MARCA>" --audit`
- **Aplicar Selección Definitiva:** `orchesbrand --apply-selection <brand_selection.json> --output-dir <ws>/brand [--astro-repo <ruta_astro>]`

## Affirmative Operational Standards
1. **Estudio Unificado 6×6×6×6×6 (`preview.html`):** Presenta 6 mundos `OKLCH` (`chroma v9.1`), 6 ecosistemas tipográficos de 4 roles (`display_web`, `body_web`, `logo_brand`, `monogram_icon` en `fontgen v8.1`), 6 variantes de morfología ADN Oráculo con esquinas refinadas por defecto (`squircle`/`round`/`superellipse` vía `@supports`), 6 marcos `symbol` y 6 presets `kinetic` GPU-only reactivos al Chroma activo.
2. **Cargador Envato en Vivo & 4 Roles Tipográficos:** El título de marca en el Header usa `display_web` por defecto con toggle a SVG Envato; permite pegar URLs/UUIDs de Envato en vivo y asignarlas como Logo o Monograma.
3. **Exportación `brand_selection.json` & `--apply-selection`:** Emite un JSON definitivo (`orchesbrand-selection/v1`) y lo aplica sin destruir `brand_architecture`, léxico, rutas ni copy cuando sincroniza `src/styles/brandbook-theme.css` en `--astro-repo`.
4. **Verificación:** Valida con `orchesbrand --test` y `brand-preview --test` (Chrome Headless E2E).

## References
- [`references/pipeline.md`](file:///var/www/zerops-astro-skills/orchesbrand/references/pipeline.md) · [`references/usage.md`](file:///var/www/zerops-astro-skills/orchesbrand/references/usage.md) · [`references/infra.md`](file:///var/www/zerops-astro-skills/orchesbrand/references/infra.md)
- [`assets/schemas/pipeline_state.schema.json`](file:///var/www/zerops-astro-skills/orchesbrand/assets/schemas/pipeline_state.schema.json) · [`assets/schemas/brandview_state.schema.json`](file:///var/www/zerops-astro-skills/orchesbrand/assets/schemas/brandview_state.schema.json)
