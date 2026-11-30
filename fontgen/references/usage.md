# Fontgen: Art-Direction-First Spec, Modos CLI y `preview.html` Unificado (v8.0)

Este manual detalla el flujo en dos etapas de `fontgen_engine.py v8.0`, `envato_font_preview.py v7.0` y `brand_preview.py v1.0` para generar tipografía distintiva en proyectos aislados o multimarca.

---

## 1. Stage 1 — `font_spec.json` a Medida del Posicionamiento

La dirección de arte redacta 3 ecosistemas tipográficos contrastantes (por ejemplo Editorial Serif + Humanista, Grotesca Expresiva, Didone de Autoridad) dentro de `<ws>/brand/font_spec.json`:

```json
{
  "ecosystems": [
    {
      "id": "eco-1",
      "name": "Editorial Serif + Humanista",
      "rationale": "Autoridad intelectual con lectura cálida y alta densidad conceptual.",
      "display_web": "Source Serif 4",
      "body_web": "Hanken Grotesk",
      "italic_web": "Source Serif 4",
      "scale_ratio": 1.333,
      "tracking_em": -0.020,
      "display_weight": 700,
      "envato_display_query": "editorial serif",
      "envato_accent_query": "grotesk sans"
    }
  ]
}
```

---

## 2. Stage 2 — Compilación, Opt-In Explícito y Calidad Envato

- **Opt-In Explícito de Oráculo:** `fontgen_engine.py` activa `has_oraculo=True` únicamente cuando se pasan `--shards` o `--brief` explícitos, manteniendo el aislamiento total por workspace.
- **Catálogo Variable Curado (`GOOGLE_FONTS_CATALOG`):** 26 familias variables auto-hospedables (`Source Serif 4`, `Literata`, `EB Garamond`, `Bodoni Moda`, `Bricolage Grotesque`, `Schibsted Grotesk`, `Hanken Grotesk`, `Albert Sans`, `Familjen Grotesk`, `Onest`, `Work Sans`, `Host Grotesk`, etc.) con rotación y exclusión entre verticales hermanas (`--sibling-workspaces-dir`, `--exclude-fonts`).
- **Scoring Envato (`_score_candidate`):** prioriza catálogo `popular` con SVG verificado y títulos concisos.
- **Preview Unificado `preview.html` (`envato_font_preview.py v7.0` + `brand_preview.py v1.0`):** renderiza 1 texto de marca por defecto, muestra los 3 pares web activos y tarjetas Envato con profundidad PB19 (gradientes OKLCH, sombras, `corner-shape` y Landing Real interactiva).

---

## 3. Verificación Real & Captura Visual

```bash
fontgen-engine --brand <BRAND> --spec <ws>/brand/font_spec.json --brand-brief <vertical.json> --output-dir <ws>/brand
envato-font-preview --from-manifest <ws>/brand/font_manifest.json --chroma <ws>/brand/chroma_manifest.json \
  --texts "MARCA" --out <ws>/brand/previews
fontgen-engine --test && envato-font-preview --test
google-chrome --headless --no-sandbox --disable-gpu --window-size=1440,1100 \
  --virtual-time-budget=2500 --screenshot=/tmp/font_preview.png \
  "file://<ws>/brand/preview.html"
```
