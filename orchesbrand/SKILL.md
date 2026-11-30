---
name: orchesbrand
description: "Trigger: orchesbrand, orquestar branding, pipeline de marca, identidad visual, suite de branding, live sync. Orquesta el pipeline integral de marca desde Oraculo/Diagnostico hasta el Brandbook."
license: Apache-2.0
metadata:
  author: "gentleman-programming"
  version: "6.0"
---

# `orchesbrand` — Orquestador Visual 6×6×6×6×6 Dark-First, ADN Oráculo & PB19 (`v6.0`)

## Activation Contract
Activar para orquestar `chroma` (`v10.0`), `fontgen` (`v9.0`), `envato-font-preview` (`v7.0`), `brand-preview` (`v3.0`), `DESIGN.md` y `brandbook`, tanto para marcas **independientes** (`--chroma-spec` / `--font-spec` / `--brand-brief`) como **con Oráculo** (`--brief <astrobranding_*.md> --shards <15_shards.json>`). Compila un único **`preview.html`** dark-first con copy auténtico del brief/vertical, 6 mundos continuos `OKLCH 360°`, 66+ familias Google/Fontsource + búsqueda paralela Envato en vivo, 6 layouts desktop + 6 mobile con controles `Pad Y/X` y `Logo/Ícono px`, 6 fondos vivos animados y exportación `brand_selection.json` (`v2`) para `--apply-selection`.

## Input Routes
- **Art Direction First (Por Defecto):** `orchesbrand --brand <BRAND> --vertical <slug> --brand-brief <brand_brief.json> [--chroma-spec <ws>/brand/chroma_spec.json] [--font-spec <ws>/brand/font_spec.json] --output-dir <ws>/brand --audit`
- **Con Oráculo Explícito:** `orchesbrand --brand <Project> --vertical <slug> --project-dir <dev> --brief <astrobranding_*.md> --shards <15_shards.json> --preview-texts "<MARCA>" --audit`
- **Aplicar Selección Definitiva:** `orchesbrand --apply-selection <brand_selection.json> --output-dir <ws>/brand [--astro-repo <ruta_astro>]`

## Affirmative Operational Standards
1. **Estudio Unificado 6×6×6×6×6 Dark-First (`preview.html`):** Presenta 6 mundos `OKLCH` continuos de 6 ejes natales (`chroma v10.0`), 6 ecosistemas de 66+ familias Google/Fontsource + Envato en vivo paralelo (`fontgen v9.0`), 6 variantes ADN Oráculo derivadas de la carta, 6 layouts desktop + 6 mobile, 6 fondos vivos GPU (`Fondo Vivo: ON/OFF`), 6 `symbol` reactivos y 6 `kinetic` con recarga/delay/duración.
2. **Cargador Envato en Vivo & Tintado Chroma:** Pega cualquier URL/UUID de Envato y asígnala como Logo, Monograma o **Ambos** (`both`) con tintado `<feFlood>` reactivo al Chroma activo.
3. **Exportación `brand_selection.json` (`v2`) & `--apply-selection`:** Emite JSON definitivo con layout desktop/mobile, padding mobile, escala logo/ícono, fondo vivo, timing kinetic y `@fontsource-variable/*` requeridos; lo aplica sin destruir páginas, rutas ni copy en `--astro-repo`.
4. **Verificación:** Valida con `orchesbrand --test` y `brand-preview --test` (Chrome Headless E2E).

## References
- [`references/pipeline.md`](file:///var/www/zerops-astro-skills/orchesbrand/references/pipeline.md) · [`references/usage.md`](file:///var/www/zerops-astro-skills/orchesbrand/references/usage.md) · [`references/infra.md`](file:///var/www/zerops-astro-skills/orchesbrand/references/infra.md)
- [`assets/schemas/pipeline_state.schema.json`](file:///var/www/zerops-astro-skills/orchesbrand/assets/schemas/pipeline_state.schema.json) · [`assets/schemas/brandview_state.schema.json`](file:///var/www/zerops-astro-skills/orchesbrand/assets/schemas/brandview_state.schema.json)
