# Kinetic: Manual de Motion 60fps GPU-Only y 6 Presets Vivos (`v3.0`)

Este manual documenta cómo `kinetic_engine.py v3.0` traduce la doctrina de movimiento de `PB19` (Módulo 6.3) a 6 presets reutilizables de `0 KB` JS en CSS puro más un hook perezoso compatible con Astro View Transitions.

---

## 1. Los 6 Presets GPU-Only (Entrada + Loop Vivo Visible)

Cada preset combina una entrada legible (`950ms–1618ms`) con un bucle continuo (`2600ms–3600ms`) calibrado para percibirse con claridad sin deformar el trazo:

1. **`editorial_reveal` (`Revelado Editorial + Respiración`):** revelado en máscara vertical sobre `.mark-wrap` + respiración `scale(1 -> 1.06)` cada `3.2s`.
2. **`staggered_precision` (`Trazos Escalonados + Pulso Alterno`):** entrada escalonada sobre cada trazo real (`#symbol-part-1..N` / `.k-part-1..N`) seguida de pulso desfasado (`-4px`) cada `2.8s`.
3. **`orbital_float` (`Flotación Orbital + Péndulo Sutil`):** levitación continua (`-5px` / `-7px`) con oscilación pendular de `±2.8deg` cada `3.6s`.
4. **`magnetic_pulse` (`Pulso Magnético + Halo Radial`):** doble latido focal (`1.075` / `1.045`) acompañado de anillo radial GPU expansivo cada `2.6s`.
5. **`counter_assemble` (`Ensamble Contrapuesto`):** los trazos pares e impares convergen desde `-14px` y `+14px` hasta encajar en centro, manteniendo tensión arquitectónica sutil cada `3.2s`.
6. **`jewel_shimmer` (`Destello Metálico / Joyería`):** emergencia limpia con barrido diagonal de brillo especular (`translateX(-130% -> 170%) skewX(-22deg)`) cada `3.0s`.

---

## 2. Invariantes de Rendimiento y Accesibilidad

- **Solo propiedades compuestas GPU:** `opacity`, `transform` y `clip-path` sobre contenedor.
- **Sin IDs duplicados en el visor:** `_prepare_card_svg` asigna `id="svg-{card_id}"` y convierte `symbol-mark` / `symbol-part-N` en clases `.k-mark` / `.k-part-N` dentro de `kinetic_preview.html`, manteniendo `#symbol-mark` y `#symbol-part-N` intactos en producción (`BrandMark.astro`).
- **Degradación `prefers-reduced-motion`:** anula animaciones y capas decorativas (`.k-halo`, `.k-sheen`) dejando visibilidad inmediata (`opacity: 1`).
- **Ciclo de vida Astro:** `astro_lifecycle_ts` inicia el `IntersectionObserver` dentro de `requestIdleCallback`, limpia en `astro:before-swap` y re-inicializa en `astro:page-load`.

---

## 3. Visor Interactivo `kinetic_preview.html`

Incluye 4 controles directos: `Repetir todos`, `Loop: ON/OFF` (aplica `body.no-loop` en todas las reglas y dispara `replayAll()` al instante), `Claro / Oscuro` (sincronizado con `chroma_manifest.json`) y `Sin movimiento`.
