---
name: astro-web
description: "Trigger: astro-web, astro 5, astro ssr, server islands, content layer, astro actions, craft anti-slop, brandbook tokens. Astro 5 SSR on Bun with Decoupled Lego Backend & Brandbook Tokens in Zerops."
license: Apache-2.0
metadata:
  author: "gentleman-programming"
  version: "3.4"
---

# Astro 5 — High-Performance SSR & Disruptive Vibecoding Craft (v3.4)

## Activation Contract
Activate when architecting or optimizing Astro 5 SSR on Zerops: Server Islands (`server:defer`), Astro Actions, Content Layer API, `DESIGN.md` & `brandbook.json` tokens, Playbook 19 Craft Gates, GSAP/Lenis 60fps motion, SEO/AEO/GEO, or decoupled backends (`nats`, `valkey`, `postgresql`, `objectstorage`).

## Hard Rules & Positive Guidance
- **Host, Ports & Keys**: Bind `HOST: "0.0.0.0"` and `PORT: "4321"`. Prefix public vars `PUBLIC_`, isolate server secrets via `astro:env/server`, and share identical `ASTRO_KEY` across rolling replicas.
- **Runtime & Base Selection**: Run SSR on `ubuntu/bun@1.4` (`bun@1.3.9+` glibc parity); deploy `[.]` on ZCP containers and inject `NODE_OPTIONS="--max-old-space-size=1024"` in build envs when bundling React islands + variable fonts.
- **Craft Floor & Portable Workflow (`PB19` + `web_craft.wf`)**: Orchestrate multi-brand rollouts via [`web_craft.wf`](file:///var/www/zerops-astrobranding/workflows/web-craft/web_craft.wf) and enforce `PRODUCT.md` -> `DESIGN.md` (with explicit `refusals` and `1440×900` / `390×844` criteria). Keep each brand's visual world distinct from siblings using semantic `--brand-*` tokens, explicit CSS transitions (`transition-colors`/`transition-transform`, avoiding `transition-all`), single-mechanism elevation, symmetric privacy consent buttons, `aria-busy` on async forms, and zero decorative `01/02/03` labels, gradient text, or uppercase hero eyebrows.
- **Verified Self-Hosted Fonts & Envato SVG Wordmark**: Bundle real `@fontsource-variable/*` packages (or `public/fonts/*.woff2`) with CLS-0 fallback overrides (`0` overused AI faces). When waiting on `.woff2` downloads for an Envato display font, render `BrandWordmark.astro` via `envato_font_preview.py` sanitized inline `<svg>` (`fill="currentColor"` + `.sr-only`).
- **Hero Punch, SEO-AEO-GEO & Ads-First (`/[vertical]/lp/[slug].astro`)**: Deliver a `6–14`-word `H1`, `<= 26`-word subtitle, above-the-fold proof, `PB06` Direct-Answer below the fold, `<link rel="describedby" href="/llms.txt">`, `@graph` JSON-LD (`ImageObject`), `1200×630` `< 300 KB` `og:image`, 5-layer favicon suite, and isolated `noindex, follow` Ads-First routes with `__attr_session` (`90d`).
- **Lazy 60fps Motion & Zero-Token Physical Gate**: Animate at most 1 focal choreographed block (`data-motion-focal`) via `requestIdleCallback` with `astro:before-swap` cleanup and `prefers-reduced-motion`; validate with `pb19-craft-gate --strict`, `impeccable detect`, `anti-slop-linter`, and desktop/mobile captures.

## Decision Gates

| Objective | Strategy | Reference |
|---|---|---|
| Architecture Matrix & Actions | Astro 5 SSR, Server Islands, Actions, NATS | [`references/usage.md`](file:///var/www/.agents/skills/astro-web/references/usage.md) |
| Craft, PB19, Fonts & Motion | `PB19`, `pb19-craft-gate`, `@fontsource-variable`, SVG wordmark | [`references/usage.md#7-anti-slop`](file:///var/www/.agents/skills/astro-web/references/usage.md#7-anti-slop) |
| Admin & Mobile UX | Standalone CSS, `path: "/"`, prefetch guard | [`references/usage.md#11-admin-invariants`](file:///var/www/.agents/skills/astro-web/references/usage.md#11-admin-invariants) |
| Topology & Lifecycle | Bun, NATS 2.12, Valkey 7.2, Postgres 18 | [`references/infra.md`](file:///var/www/.agents/skills/astro-web/references/infra.md) |
