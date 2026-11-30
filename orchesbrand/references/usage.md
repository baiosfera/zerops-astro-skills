# Orchesbrand: Manual de Invocación 6×6×6×6×6 Dark-First, Live Envato & `--apply-selection` (v6.0)

Este documento describe la operativa técnica de `orchesbrand v6.0` sobre proyectos independientes (`ZCP` aislados o multimarca), integrando `chroma v10.0`, `fontgen v9.0`, `envato-font-preview v7.0`, `brand-preview v3.0`, `symbol v2.0` y `kinetic v3.0`.

---

## 1. Flujo en Dos Etapas (Dirección de Arte -> Estudio 6×6×6×6×6 -> `--apply-selection`)

1. **Dirección de Arte (`chroma_spec.json` + `font_spec.json`):** Concibe hasta 6 mundos cromáticos de espectro completo y hasta 6 ecosistemas tipográficos originales a partir de la categoría, audiencia y posicionamiento real de la marca.
2. **Compilación del Estudio Unificado (`preview.html`):**
```bash
orchesbrand --brand <BRAND> --vertical <slug> --brand-brief <brand_brief.json> \
  --chroma-spec <ws>/brand/chroma_spec.json --font-spec <ws>/brand/font_spec.json \
  --preview-texts "<MARCA>" --output-dir <ws>/brand --audit
symbol-engine --input <ws>/brand/icono.svg --brand <BRAND> --chroma <ws>/brand/chroma_manifest.json --output-dir <ws>/brand/symbol
kinetic-engine --symbol <ws>/brand/symbol/symbol_manifest.json --chroma <ws>/brand/chroma_manifest.json --brand <BRAND> --output-dir <ws>/brand/kinetic
```
3. **Opt-In de Oráculo:** Pasar `--brief <astrobranding_*.md>` y `--shards <15_shards.json>` explícitamente cuando la carta natal forme parte del briefing de marca.
4. **Previsualización 6×6×6×6×6, Envato en Vivo & Exportación:** Abre `preview.html` para probar en vivo los 6 Chroma, 6 Fontgen (4 roles: `display_web`, `body_web`, `logo_brand`, `monogram_icon`), 6 ADN Oráculo, 6 Symbol y 6 Kinetic; pega cualquier URL/UUID de Envato para previsualizarla y haz clic en **"Exportar selección JSON"** para descargar `brand_selection.json`.
5. **Aplicar Selección Definitiva a un Proyecto Nuevo o Existente (`astro-web`):**
```bash
orchesbrand --apply-selection brand_selection.json --output-dir <ws>/brand --astro-repo <ruta_astro_repo>
```
Sincroniza `src/styles/brandbook-theme.css`, `brand_selection.json` y `brandbook.json` sin tocar páginas, copy, rutas ni SEO existentes.

---

## 2. Auditoría Estructural e Inspección Visual

- **Auditoría Estructural (`--audit`):** Valida `>= 3` ecosistemas en `chroma_manifest.json` y `font_manifest.json`, cumplimiento `status_aaa`, presencia de `preview.html` unificado + `brandbook.json` + `brandbook-theme.css` y ausencia de previews divididos legados.
- **Inspección Visual en Chrome Headless (`1440x1100` y `390x844`):** Capturar y revisar `preview.html` (Landing Real, Mundos Chroma, Tipografía & Envato, ADN Oráculo & Tokens), `symbol/symbol_preview.html` y `kinetic/kinetic_preview.html` antes de aprobar la identidad.

---

## 3. Merge No Destructivo y Sincronía SSoT

- Preserva `brand_architecture`, `voice_tone_and_messaging`, `lexicon` y `target_audience` dentro de `brandbook.json`.
- Actualiza únicamente `design_system` (`colors`, `typography`, `dtcg_tokens`, `astro_web_ready`) y `brand_colors`, generando `brandbook-theme.css` con `OKLCH`, tokens de profundidad `PB19` y `CLS = 0`.
