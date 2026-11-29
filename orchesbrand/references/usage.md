# Orchesbrand: Manual de Invocación Art-Direction-First & Control de Estado (v4.6)

Este documento describe la operativa técnica de `orchesbrand v4.6` sobre proyectos independientes (`ZCP` aislados o multimarca), integrando `chroma v8.1`, `fontgen v7.1`, `envato-font-preview v6.0`, `symbol v2.0` y `kinetic v3.0`.

---

## 1. Flujo en Dos Etapas (Dirección de Arte -> Compiladores)

1. **Dirección de Arte (`chroma_spec.json` + `font_spec.json`):** Concibe entre 3 y 6 mundos cromáticos de espectro completo y 3 ecosistemas tipográficos originales a partir de la categoría, audiencia y posicionamiento real de la marca.
2. **Compilación Determinística:**
```bash
orchesbrand --brand <BRAND> --vertical <slug> --brand-brief <brand_brief.json> \
  --chroma-spec <ws>/brand/chroma_spec.json --font-spec <ws>/brand/font_spec.json \
  --preview-texts "<MARCA>" --output-dir <ws>/brand --audit
symbol-engine --input <ws>/brand/icono.svg --brand <BRAND> --chroma <ws>/brand/chroma_manifest.json --output-dir <ws>/brand/symbol
kinetic-engine --symbol <ws>/brand/symbol/symbol_manifest.json --chroma <ws>/brand/chroma_manifest.json --brand <BRAND> --output-dir <ws>/brand/kinetic
```
3. **Opt-In de Oráculo:** Pasar `--brief <astrobranding_*.md>` y `--shards <15_shards.json>` explícitamente cuando la carta natal forme parte del briefing de marca.

---

## 2. Auditoría Estructural e Inspección Visual

- **Auditoría Estructural (`--audit`):** Valida `>= 3` ecosistemas en `chroma_manifest.json` y `font_manifest.json`, cumplimiento `status_aaa` y presencia de `brandbook.json` + `brandbook-theme.css`.
- **Inspección Visual en Chrome Headless (`1440x1100`):** Capturar y revisar `chroma_preview.html`, `previews/fontgen_preview.html`, `symbol/symbol_preview.html` y `kinetic/kinetic_preview.html` antes de aprobar la identidad.

---

## 3. Merge No Destructivo y Sincronía SSoT

- Preserva `brand_architecture`, `voice_tone_and_messaging`, `lexicon` y `target_audience` dentro de `brandbook.json`.
- Actualiza únicamente `design_system` (`colors`, `typography`, `dtcg_tokens`, `astro_web_ready`) y `brand_colors`, generando `brandbook-theme.css` con `OKLCH`, tokens de profundidad `PB19` y `CLS = 0`.
