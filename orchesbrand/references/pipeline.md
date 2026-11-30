# Orchesbrand: Especificación del Pipeline de Identidad Visual PB19 (v5.0)

Este documento especifica el flujo modular entre fases, las entradas desacopladas y las salidas verificables de `orchesbrand v5.0`.

---

## 1. Topología Modular y Modos de Entrada

1. **Modo Art-Direction-First (Por Defecto):** Toma `<ws>/brand/chroma_spec.json`, `<ws>/brand/font_spec.json` y `vertical.json` / `brand_brief.json` para compilar los manifiestos sin acoplamiento a archivos externos.
2. **Modo Oráculo Opt-In:** Cuando se pasan `--brief astrobranding_<marca>.md` y/o `--shards client_dumps_15_shards.json`, `chroma_engine.py v9.0` y `fontgen_engine.py v8.0` compilan la morfología de 8 dominios (`oraculo_morphology.py`) y `kinetic_engine.py v3.0` extrae la cadencia §5.

```
[chroma_spec.json / font_spec.json / vertical.json]
        │
        ├─▶ chroma_engine.py v9.0        -> chroma_manifest.json (design_dna + DTCG 2025.10)
        ├─▶ fontgen_engine.py v8.0       -> font_manifest.json + fontgen_<vertical>.md
        ├─▶ envato_font_preview.py v7.0  -> previews/*.svg + previews/manifest.json (--no-html)
        ├─▶ merge_brandbook_non_destruct -> brandbook.json + brandbook-theme.css
        ├─▶ brand_preview.py v1.0        -> preview.html (Landing Real + Chroma + Fonts + ADN 8D)
        ├─▶ symbol_engine.py v2.0        -> symbol/{symbol_manifest.json, BrandMark.astro, symbol_preview.html}
        └─▶ kinetic_engine.py v3.0       -> kinetic/{kinetic_manifest.json, kinetic_motion.css, kinetic_preview.html}
```

---

## 2. Contratos por Fase

| Fase | Motor | Entrada Principal | Salida Canónica (`<ws>/brand/`) |
|---|---|---|---|
| **Color & ADN** | `chroma-engine` (`v9.0`) | `chroma_spec.json` o `vertical.json` | `chroma_manifest.json` |
| **Tipografía** | `fontgen-engine` (`v8.0`) | `font_spec.json` o `vertical.json` | `font_manifest.json`, `fontgen_<vertical>.md` |
| **Vectores Envato** | `envato-font-preview` (`v7.0`) | `font_manifest.json` (`--no-html`) | `previews/*.svg`, `previews/manifest.json` |
| **Consolidación** | `orchesbrand` (`v5.0`) | Manifiestos de color y tipografía | `brandbook.json`, `brandbook-theme.css` |
| **Preview Unificado** | `brand-preview` (`v1.0`) | `chroma` + `font` + `envato` + `brandbook` | `preview.html` |
| **Vector** | `symbol-engine` (`v2.0`) | `icono.svg` + `chroma_manifest.json` | `symbol/symbol_manifest.json`, `BrandMark.astro`, `symbol_preview.html` |
| **Motion** | `kinetic-engine` (`v3.0`) | `symbol_manifest.json` + `chroma_manifest.json` | `kinetic/kinetic_manifest.json`, `kinetic_motion.css`, `kinetic_preview.html` |

---

## 3. Verificación por Contrato

- **Color (`chroma`):** WCAG 2.2 AAA (`>= 7.0:1` cuerpo), `on_primary >= 4.5:1`, APCA `|Lc| >= 75`, delta acromático `>= 0.55` y validación contra `chroma_manifest.schema.json`.
- **Tipografía (`fontgen` + `envato-font-preview`):** `<= 2` familias web activas, métricas `CLS = 0`, SVGs con dimensiones explícitas y `preview.html` unificado validado en Chrome headless (`1440px` y `390px`).
- **Motion (`kinetic`):** 6 presets GPU-only, cero IDs SVG duplicados en `kinetic_preview.html`, bucle continuo activo y detención total al activar `Loop: OFF` o `prefers-reduced-motion`, validado contra `kinetic_manifest.schema.json`.
