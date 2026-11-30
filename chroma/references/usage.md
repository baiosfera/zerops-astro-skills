# Chroma: Art-Direction-First Spec, Modos CLI y Auditoría (v9.0)

Este manual documenta el flujo en dos etapas de `chroma_engine.py v9.0` bajo Playbook 19, Radix Colors Step-9, 8D Oráculo Morphology (`oraculo_morphology.py`) y CSS Color Level 5 para `orchesbrand v5.0`, `brandfont` y `astro-web`.

---

## 1. Arquitectura en Dos Etapas (Dirección de Arte -> Compilador OKLCH)

En cada proyecto —incluidos contenedores ZCP aislados— la dirección de arte concibe entre 3 y 6 mundos cromáticos originales en `chroma_spec.json` cubriendo todo el círculo OKLCH (`0°–360°`), y el motor los compila determinísticamente:

```json
{
  "selected_ecosystem_id": "eco_1_obsidian_amber",
  "vertical_archetype": "editorial_brand",
  "surface_geometry": {
    "radius_card": "10px",
    "radius_control": "6px",
    "elevation_style": "layered_depth"
  },
  "ecosystems": [
    {
      "id": "eco_1_obsidian_amber",
      "name": "Obsidiana & Ámbar Bruñido",
      "recommended_mode": "dark",
      "color_strategy": "Committed",
      "concept": "Obsidiana cálida con ámbar bruñido Step-9 y acento champán mineral.",
      "dark": {
        "background": "#12100d", "surface": "#1b1812", "primary": "#c97b18",
        "accent": "#e7c89a", "secondary": "#9a8f7e", "text_primary": "#f3efe8", "text_muted": "#aea494"
      },
      "light": {
        "background": "#faf7f0", "surface": "#efe9dc", "primary": "#9a5a08",
        "accent": "#1e2a38", "secondary": "#5c5346", "text_primary": "#16130e", "text_muted": "#564e42"
      }
    }
  ]
}
```

Cuando se define solo `"light"` o solo `"dark"`, `_synthesize_opposite_mode` deriva la polaridad complementaria manteniendo saturación **Step-9** en botones oscuros o contraste monocromo platino.

---

## 2. Prioridad de Entradas y Opt-In Explícito de Oráculo

1. **`--spec chroma_spec.json`** (o `chroma_spec.json` detectado en `--output-dir` con `--mode auto`): **ruta primaria**.
2. **`--palette-json <palettes.json>`**: lista de hasta 6 paletas curadas.
3. **`--seed-hex "#HEX"`** (opcional `--bg-hex`, `--accent-hex`): expansión armónica anclada en color semilla.
4. **`--mode brief --brief <astrobranding_*.md>`**: **opt-in explícito** de lectura Oráculo (tabla §3 o ejes elementales con 5 mundos en espectro completo).
5. **Fallback PB19 multi-espectro**: síntesis de 5 mundos con matices diferenciados entre sí y neutros tintados.

---

## 3. Reglas de Contraste, Gamut y Profundidad PB19

- **Gamut Mapping CSS Color 4 (`gamut_map_oklch`):** búsqueda binaria sobre croma `C` preservando Luminancia (`L`) y Tono (`H`) antes de cuantizar sRGB y emitir `color(display-p3 ...)`.
- **Stepping Oscuro Step-9:** `_harden_mode_tokens` conserva pigmentos profundos (`WCAG >= 3.0:1` contra fondo oscuro, `on_primary >= 4.5:1`) y calibra el texto para lectura sostenida.
- **Profundidad PB19 (`layered_depth`):** emite gradientes interpolados `in oklch`, halo radial sutil, realce especular superior (`--brand-surface-highlight`) y sombra tintada (`--brand-shadow-card`).
- **Auditoría Dual + Acromática (`C = 0`):** cuerpo `>= 7.0:1` (`|Lc| >= 75`), UI/Controles `>= 4.5:1`, delta acromático `>= 0.55` y monotonicidad `Z0 < Z1 <= Z2 <= Z3`.

---

## 4. Verificación Real y Captura Headless

```bash
chroma-engine --brand <BRAND> --spec <ws>/brand/chroma_spec.json --output-dir <ws>/brand
chroma-engine --test
google-chrome --headless=new --no-sandbox --disable-gpu --window-size=1440,1100 \
  --virtual-time-budget=2500 --screenshot=/tmp/chroma_check.png \
  "file://<ws>/brand/preview.html"
```
