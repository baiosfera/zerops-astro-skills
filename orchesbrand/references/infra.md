# Orchesbrand: Infraestructura Modular, Aislamiento SSoT y Contrato PB19 (v4.6)

Este documento define la infraestructura de coordinación desacoplada y los contratos SSoT de `orchesbrand v4.6`.

---

## 1. Topología Desacoplada en Contenedores Aislados (`ZCP`)

`orchesbrand` opera en cualquier proyecto ZCP independiente o ecosistema multivertical:

```
  [Dirección de Arte: chroma_spec.json + font_spec.json] (+ Opt-in --brief / --shards)
                                       │
        ┌──────────────┬───────────────┼───────────────┬──────────────┐
        ▼              ▼               ▼               ▼              ▼
 [chroma v8.1]   [fontgen v7.1]  [envato v6.0]   [symbol v2.0]  [kinetic v3.0]
        │              │               │               │              │
        └──────────────┴───────────────┼───────────────┴──────────────┘
                                       ▼
                <ws>/brand/{brandbook.json, brandbook-theme.css}
```

---

## 2. Aislamiento por Workspace y Paridad Byte-a-Byte

- **Salida Local Única:** Todo artefacto se escribe dentro de `--output-dir` o `<project_dir>/workspaces/<vertical>/brand/`.
- **Higiene de Runtime:** Todos los motores declaran `ENGINE_VERSION` único, activan `sys.dont_write_bytecode = True` (cero residuos `__pycache__`) y reportan errores de lectura/parsing por `stderr`.
- **Paridad de Scripts:** `fontgen_engine.py` mantiene hash SHA-256 idéntico entre `/var/www/zerops-astrobranding/scripts/` y `/var/www/zerops-astro-skills/fontgen/scripts/`.
- **Validación:** `orchesbrand --test` ejecuta el pipeline multimarca + ruta independiente en directorio temporal aislado.
