# Kinetic: Infraestructura, Tokens W3C DTCG 2025.10 y Astro Lifecycle (`v3.0`)

- **Motor CLI:** `/var/www/zerops-astrobranding/scripts/kinetic_engine.py` (`kinetic-engine v3.0`, con `sys.dont_write_bytecode = True`).
- **Tokens DTCG (`dtcg_tokens`):** emite `motion.duration` (`part_stagger`, `entrance`, `living_loop` en `ms`) y `motion.easing.editorial_out` (`[0.22, 1, 0.36, 1]`).
- **Compatibilidad Dual Producción / Preview:** `kinetic_motion.css` apunta simultáneamente a selectores por ID (`#symbol-mark`, `#symbol-part-N`) para `BrandMark.astro` y por clase (`.k-mark`, `.k-part-N`) para el visor multi-tarjeta `kinetic_preview.html`, incluyendo reglas `body.no-loop` completas por clase e ID.
- **Validación:** `python3 -B -c "import ast; ast.parse(open('/var/www/zerops-astrobranding/scripts/kinetic_engine.py').read())"`, `kinetic-engine --test` (unit + headless Chrome `getAnimations()` / `Loop: OFF`), y esquema `assets/schemas/kinetic_manifest.schema.json`.
