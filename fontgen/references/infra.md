# Fontgen: Infraestructura Astro 2026 Fonts API, WOFF2 Local y `CLS = 0` (`v8.0`)

Este documento define el suministro tipográfico en producción para `astro-web`, la sintaxis verificada de Astro 2026 y el contrato de `fontgen_engine.py v8.0` + `envato_font_preview.py v7.0` + `brand_preview.py v1.0`.

---

## 1. Astro 2026 Native Fonts API (`astro.config.mjs`)

En `astro-web`, las fuentes se descargan y empaquetan en **tiempo de build** como `WOFF2` locales auto-hospedados con *fallbacks* métricos automáticos (`optimizedFallbacks: true`):

```js
// astro.config.mjs — emitido en font_manifest.json -> astro_web_ready.astro_fonts_config
import { defineConfig, fontProviders } from "astro/config";

export default defineConfig({
  fonts: [
    {
      provider: fontProviders.fontsource(),
      name: "Source Serif 4",
      cssVariable: "--font-display",
      weights: ["300 800"],
      styles: ["normal", "italic"],
      optimizedFallbacks: true,
    },
    {
      provider: fontProviders.fontsource(),
      name: "Hanken Grotesk",
      cssVariable: "--font-body",
      weights: ["300 800"],
      styles: ["normal", "italic"],
      optimizedFallbacks: true,
    },
    // Opcional cuando existan archivos .woff2 licenciados en src/assets/fonts/:
    // { provider: fontProviders.local(), name: "CustomDisplay", cssVariable: "--font-display", options: { variants: [{ weight: "400 800", style: "normal", src: ["./src/assets/fonts/display.woff2"] }] } }
  ],
});
```

---

## 2. Prevención Dual de Layout Shift (`CLS = 0.00`)

`fontgen_engine.py` emite `@font-face` de respaldo calibrados tanto para **Display** como para **Body** (`size-adjust`, `ascent-override`, `descent-override`, `line-gap-override`), junto con `font-optical-sizing: auto` y `font-size-adjust: from-font` (respaldado por `@supports not (font-size-adjust: from-font)`).

---

## 3. Contratos de Persistencia y Paridad SSoT

- **Salida Aislada (`--output-dir`):** `font_manifest.json`, `fontgen_<vertical>.md`, `previews/manifest.json` y `preview.html` unificado.
- **Paridad Obligatoria:** `/var/www/zerops-astrobranding/scripts/fontgen_engine.py` debe mantenerse byte-idéntico a `/var/www/zerops-astro-skills/fontgen/scripts/fontgen_engine.py` (con `sys.dont_write_bytecode = True`).
- **Validación:** `fontgen-engine --test` + `envato-font-preview --test` + esquema `assets/schemas/font_manifest.schema.json`.
