# Orchesbrand: Especificación del Pipeline de Identidad Visual PB19 (v4.6)

Este documento especifica el flujo modular entre fases, las entradas desacopladas y las salidas verificables de `orchesbrand v4.6`.

---

## 1. Topología Modular y Modos de Entrada

1. **Modo Art-Direction-First (Por Defecto):** Toma `<ws>/brand/chroma_spec.json`, `<ws>/brand/font_spec.json` y `vertical.json` / `brand_brief.json` para compilar los manifiestos sin acoplamiento a archivos externos.
2. **Modo Oráculo Opt-In:** Cuando se pasan `--brief astrobranding_<marca>.md` y/o `--shards client_dumps_15_shards.json`, `chroma_engine.py v8.1` y `fontgen_engine.py` anclan los ejes elementales y `kinetic_engine.py v3.0` extrae la cadencia §5.

```
[chroma_spec.json / font_spec.json / vertical.json]
        │
        ├─▶ chroma_engine.py v8.1     -> chroma_manifest.json + chroma_preview.html
        ├─▶ fontgen_engine.py         -> font_manifest.json + fontgen_<vertical>.md
        ├─▶ envato_font_preview.py v6.0 -> previews/fontgen_preview.html + previews/manifest.json
        ├─▶ merge_brandbook_non_destructive -> brandbook.json + brandbook-theme.css
        ├─▶ symbol_engine.py v2.0     -> symbol/{symbol_manifest.json, symbol_mono.svg, BrandMark.astro, symbol_preview.html}
        └─▶ kinetic_engine.py v3.0    -> kinetic/{kinetic_manifest.json, kinetic_motion.css, kinetic_preview.html}
```

---

## 2. Contratos por Fase

| Fase | Motor | Entrada Principal | Salida Canónica (`<ws>/brand/`) |
|---|---|---|---|
| **Color** | `chroma-engine` (`v8.1`) | `chroma_spec.json` o `vertical.json` | `chroma_manifest.json`, `chroma_preview.html` |
| **Tipografía** | `fontgen-engine` | `font_spec.json` o `vertical.json` | `font_manifest.json`, `fontgen_<vertical>.md` |
| **Galería** | `envato-font-preview` (`v6.0`) | `font_manifest.json` + `chroma_manifest.json` | `previews/fontgen_preview.html`, `previews/manifest.json` |
| **Vector** | `symbol-engine` (`v2.0`) | `icono.svg` + `chroma_manifest.json` | `symbol/symbol_manifest.json`, `BrandMark.astro`, `symbol_preview.html` |
| **Motion** | `kinetic-engine` (`v3.0`) | `symbol_manifest.json` + `chroma_manifest.json` | `kinetic/kinetic_manifest.json`, `kinetic_motion.css`, `kinetic_preview.html` |
| **Consolidación** | `orchesbrand` (`v4.6`) | Manifiestos de color y tipografía | `brandbook.json`, `brandbook-theme.css` |

---

## 3. Verificación por Contrato

- **Color (`chroma`):** WCAG 2.2 AAA (`>= 7.0:1` cuerpo), `on_primary >= 4.5:1`, APCA `|Lc| >= 75`, delta acromático `>= 0.55` y validación contra `chroma_manifest.schema.json`.
- **Tipografía (`fontgen` + `envato-font-preview`):** `<= 2` familias web activas, métricas `CLS = 0`, SVGs con dimensiones explícitas y `fontgen_preview.html` validado en Chrome headless.
- **Motion (`kinetic`):** 6 presets GPU-only, cero IDs SVG duplicados en `kinetic_preview.html`, bucle continuo activo y detención total al activar `Loop: OFF` o `prefers-reduced-motion`, validado contra `kinetic_manifest.schema.json`.
