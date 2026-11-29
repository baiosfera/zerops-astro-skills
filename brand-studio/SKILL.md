---
name: brand-studio
description: "Trigger: brand-studio, crear marca, pipeline 360, playbook-first, con o sin oraculo, brand brief, estudio de marca, ad-library, ad-campaign-factory, ads-first, meta ad library, rotacion barista, comprador ideal, interactive proof. Sovereign Dual-Layer Brand & Ads-First Conversion Studio via Antigravity run_workflow."
license: Apache-2.0
metadata:
  author: "gentleman-programming"
  version: "2.4"
---

# `brand-studio` — Estudio Dual de Marca, Craft Web y Fábrica Ads-First (v2.4)

## Activation Contract
Activar al construir, rehacer o escalar cualquier marca o campaña (**con o sin Oráculo**) sobre Playbooks (`00..19`) con **mínima intervención del usuario**: auto-resuelve `ecosystem.json`, `brandbook.json`, `DESIGN.md`, `ad-library` y parámetros de `run_workflow` desde una instrucción natural, pausando únicamente para aprobación estratégica de arte (Fase 2) o ángulos/anuncios.

## Architectural Invariant (`run_workflow` vs Hermes/CrewAI)
- **ZCP Nativo (`run_workflow`):**
  1. `brand_studio.wf` (`v2.3`): diseño fundacional 1 vez por marca/línea (Posicionamiento → Visual World `PRODUCT.md`/`DESIGN.md` + Arte → Matriz → Copy SSoT con Hero Punch → Crítico).
  2. `web_craft.wf` (`v1.0`): compilación web replicable y económica en tokens sobre Astro 5 SSR (`PB19` + anti-convergencia entre marcas hermanas + `seo-aeo-geo` + `pb19-craft-gate --strict`).
  3. `ad_campaign_factory.wf` (`v1.3`): fábrica repetible **Ads-First** (`ad-library` 0-tokens → ángulos → hidratación paralela `campaigns/<slug>.json` → gates deterministas → crítico).
- **Hermes / CrewAI:** Reservados para operación post-lanzamiento 24/7 (`ad-library --diff` / monitoreo).

## Pilares Estratégicos & Craft (`PB00..PB19`)
1. **Síntesis de Arquetipo & Oráculo Casa 7:** Destila todo brief en 1 arquetipo/mindset nítido (`PB02` Avatar 360°, Código Simbólico, Top 3 Botones Reptilianos) y Casa 7/8/11 + Venus cuando exista Oráculo. Separa ofertas adquiribles (`commercial_offer`) de protocolos internos (`operating_protocol`).
2. **Mundo Visual Propio (`PRODUCT.md` → `impeccable concept-seed` → `DESIGN.md` + `PB19`):** Comprometer un universo visual original por cada marca/vertical sin clonar URLs externas, evitando defaults `0px` arbitrarios o estética plantilla AI, con tipografías reales `@fontsource-variable/*` (o wordmark SVG Envato sanitizado), elevación única, consentimiento simétrico y `pb19-craft-gate --strict`.
3. **Hero Punch Budget & Anclaje Semántico (`PB00` + `PB19`):** `H1` directo de 6–14 palabras (énfasis focal puntual opcional, sin acrónimos entre paréntesis), subtítulo `<= 26` palabras, prueba interactiva o ancla humana arriba del fold, y bloque SEO `PB06` debajo del primer pantallazo.
4. **Núcleo Orgánico + Capa Dinámica Ads-First:** Rutas fijas (`index, follow`, `@graph`, `/llms.txt`) conviven aisladas con `/[vertical]/lp/[slug]` (`noindex, follow` salvo `seo_cluster_id`), con `lead_magnet_mechanism` polimórfico (`none` cuando es directo) y validación `anti-slop-linter` + `pb19-craft-gate` + `impeccable detect`.

## References
- [`references/usage.md`](file:///var/www/zerops-astro-skills/brand-studio/references/usage.md) · [`references/ad_campaign_factory.md`](file:///var/www/zerops-astro-skills/brand-studio/references/ad_campaign_factory.md)
- [`MANUAL_BRAND_STUDIO.md`](file:///var/www/zerops-astrobranding/blueprints/MANUAL_BRAND_STUDIO.md) · [`MANUAL_AD_CAMPAIGN_FACTORY.md`](file:///var/www/zerops-astrobranding/blueprints/MANUAL_AD_CAMPAIGN_FACTORY.md)
