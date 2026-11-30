# Chroma: Infraestructura OKLCH, W3C DTCG 2025.10 y CSS Color Level 5 (v9.0)

Este documento especifica el motor matemático `OKLCH`, los tokens de profundidad PB19, la morfología 8D y los contratos SSoT de `chroma_engine.py v9.0`.

---

## 1. Motor Matemático `OKLCH`, CSS Color 4 Gamut Mapping y Auditoría Dual

- **Conversión Exacta + Gamut Mapping:** `sRGB Hex <-> Linear sRGB <-> OKLab <-> OKLCH` con reducción binaria de croma `gamut_map_oklch` y proyección `Display P3` (`color(display-p3 r g b)`).
- **Auditoría Dual + Acromática:**
  - **WCAG 2.2:** `>= 7.0:1` cuerpo, `>= 4.5:1` `on_primary`/`on_accent`/muted, `>= 3.0:1` gráfico UI (`primary` vs `background`).
  - **APCA (`0.0.98G-4g`):** `|Lc| >= 75` cuerpo (`text_primary`), `>= 45` componentes UI (`on_primary` sobre `primary` Step-9).
  - **Acromático (`C = 0`):** delta de luminancia `>= 0.55` y monotonicidad Z en modo oscuro (`bg < surface <= surface_elevated <= border_subtle`).

---

## 2. Salida CSS Color Level 5 y Profundidad PB19 para `astro-web`

```css
:root,
[data-brand="marca"] {
  --brand-radius-card: 10px;
  --brand-radius-control: 6px;
  --elevation-card: var(--brand-shadow-card), var(--brand-surface-highlight);
  --card-border: 1px solid color-mix(in oklch, var(--brand-muted) 22%, transparent);
  color-scheme: dark;
  --brand-primary: oklch(0.648 0.145 64.9);
  --brand-primary-hover: oklch(from var(--brand-primary) calc(l + 0.07) c h);
  --brand-on-primary: oklch(0.105 0.008 64.9);
  --brand-bg: oklch(0.172 0.007 78.8);
  --brand-surface: oklch(0.211 0.011 76.2);
  --brand-surface-elevated: oklch(0.267 0.006 78.8);
  --brand-border: oklch(0.337 0.006 78.8);
  --brand-text: oklch(0.952 0.007 80.7);
  --brand-muted: oklch(0.719 0.017 75.5);
  --brand-gradient-hero: linear-gradient(145deg in oklch, color-mix(in oklch, var(--brand-primary) 15%, var(--brand-surface)), var(--brand-bg) 72%);
  --brand-gradient-cta: linear-gradient(135deg in oklch, var(--brand-primary), color-mix(in oklch, var(--brand-accent) 34%, var(--brand-primary)));
  --brand-glow-radial: radial-gradient(ellipse 85% 55% at 50% 0%, color-mix(in oklch, var(--brand-primary) 24%, transparent), transparent 72%);
  --brand-surface-highlight: inset 0 1px 0 color-mix(in oklch, var(--brand-text) 16%, transparent);
  --brand-shadow-card: 0 1px 2px color-mix(in oklch, #000000 48%, transparent), 0 18px 40px -16px color-mix(in oklch, var(--brand-primary) 24%, #000000);
}
```

---

## 3. Contratos de Persistencia y Validación SSoT

- **Salida Aislada (`--output-dir`):** `chroma_manifest.json` (incluyendo `design_dna`, `dtcg_tokens`, `brandfont_export` y `css_integration.depth_tokens`) y `preview.html` unificado con Landing Real, toggle Light/Dark y simulación acromática `C=0`.
- **Integración Downstream:** consumido por `orchesbrand v5.0` (`brandbook.json` + `brandbook-theme.css`), `brand-studio` (`DESIGN.md`), `brandfont` (`brandfont_export`) y `astro-web`.
- **Validación:** `python3 -B -c "import ast; ast.parse(open('/var/www/zerops-astrobranding/scripts/chroma_engine.py').read())"` y `chroma-engine --test`.
