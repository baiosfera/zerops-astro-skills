# Astro 5 Developer Manual: SSR, Content Layer, Actions, Tailwind 4 & Container API (v3.0)

Astro 5 (`astro`) is the premier server-first web framework and Server-Side Rendering (SSR) engine for ultra-high-performance web applications. In Zerops, Astro serves as the sovereign frontend and client portal layer, leveraging Islands Architecture, Server Islands (`server:defer`), Content Layer APIs, type-safe Astro Actions (`astro:actions`), and sub-millisecond inter-service communication with decoupled backends (**NATS JetStream 2.12**, **Valkey 7.2**, **PostgreSQL 18**, and S3 **Object Storage**).

---

## 1. Matrix: 4D Comparative Architectural Matrix {#1-matrix}

| Dimension | Astro 5 SSR (Target) | Next.js 15 (App Router) | Remix / React Router v7 | Nuxt 3 (Vue) |
|---|---|---|---|---|
| **Rendering Architecture** | **Islands + Server Islands (`server:defer`)** | React Server Components (RSC) | Server Loaders / Actions | SSR / Vue Hydration |
| **Client JavaScript Sent** | **0 KB by default** (Selective islands) | 80–150 KB minimum (React runtime) | 60–120 KB minimum | 70–130 KB minimum |
| **Idle Memory in Zerops** | **~35–55 MB RAM** (with Bun 1.3) | ~180–350 MB RAM (Node.js) | ~120–250 MB RAM | ~110–220 MB RAM |
| **Cold Boot Latency** | **< 20 ms** (Bun) / ~150 ms (Node) | ~500–1200 ms | ~300–600 ms | ~300–700 ms |
| **Content Management** | **Universal Content Layer (Loaders)** | Custom fetch scripts | Manual route loaders | Nuxt Content |
| **Server Mutations** | **Astro Actions (`astro:actions` + Zod)** | Server Actions (`'use server'`) | Route Actions | Nitro Server Routes |
| **Secret Isolation** | **`astro:env/server` vs `astro:env/client`** | Prefijo `NEXT_PUBLIC_` | `ENV` context | `runtimeConfig` |
| **Zerops Execution** | **100% Native on `bun@1.3.9` or `nodejs@24`** | Node.js Runtime in Zerops | Node.js Runtime in Zerops | Node.js / Bun Runtime |

### Zerops Runtime Profile: `bun@1.3.9` vs `nodejs@24`

| Operating Characteristic | Astro 5 on `bun@1.3.9` (Recommended SSR SSoT) | Astro 5 on `nodejs@24` |
|---|---|---|
| **Cold Boot Time** | ⚡ **< 20 ms** (Instantaneous startup) | ⏱️ ~150–300 ms |
| **Idle Memory Footprint** | 💾 **~35–55 MB RAM** | 💾 ~90–140 MB RAM |
| **Autoscaling Floor (`minRam`)**| `0.25 GB` (Maximum tenant density & cost savings) | `0.50 GB` |
| **Native TypeScript Support** | Built-in native execution (Zero transpilation overhead) | Requires build-time bundling |
| **Start Command** | `bun ./dist/server/entry.mjs` | `node ./dist/server/entry.mjs` |
| **Zerops Suitability** | **Standard SSoT for 90% of Astro webapps** | Recommended if specific native C++ glibc addons are required |

---

## 2. Content Layer: Universal Content Loader API (`src/content.config.ts`) {#2-content-layer}

The Astro 5 Content Layer API allows fetching, validating, and caching content collections from any headless CMS, database, or API with incremental builds:

```typescript
import { defineCollection } from 'astro:content';
import { z } from 'astro/zod';

export function universalContentLoader({
  endpoint,
  collectionName,
  authToken
}: {
  endpoint: string;
  collectionName: string;
  authToken?: string;
}) {
  return {
    name: `universal-loader-${collectionName}`,
    load: async ({ store, logger, parseData }: any) => {
      logger.info(`Loading collection '${collectionName}' from ${endpoint}...`);
      const headers: Record<string, string> = { 'Accept': 'application/json' };
      if (authToken) headers['Authorization'] = `Bearer ${authToken}`;

      const res = await fetch(endpoint, { headers });
      if (!res.ok) throw new Error(`Fetch failed for ${collectionName}: ${res.statusText}`);

      const raw = await res.json();
      const items = Array.isArray(raw) ? raw : (raw.data || []);
      store.clear();

      for (const item of items) {
        const id = String(item.id || item.slug || crypto.randomUUID());
        const parsed = await parseData({ id, data: item });
        store.set({ id, data: parsed });
      }
      logger.info(`Loaded ${items.length} items for collection '${collectionName}'.`);
    }
  };
}

const articles = defineCollection({
  loader: universalContentLoader({
    endpoint: process.env.CMS_API_URL || 'http://localhost:8055/items/articles',
    collectionName: 'articles',
    authToken: process.env.CMS_API_KEY
  }),
  schema: z.object({
    id: z.string(),
    title: z.string(),
    slug: z.string(),
    content: z.string(),
    status: z.enum(['published', 'draft']).default('published'),
    published_at: z.string().nullable().optional()
  })
});

export const collections = { articles };
```

---

## 3. Server Islands: Server Islands (`server:defer`) & Clave `ASTRO_KEY` {#3-server-islands}

Server Islands defer dynamic server components on the page, streaming fallbacks instantly while decrypting encrypted props securely with `ASTRO_KEY`:

```astro
---
// src/pages/dashboard.astro
import UserProfile from '../components/UserProfile.astro';
import ProfileSkeleton from '../components/ProfileSkeleton.astro';
import LiveMetricsIsland from '../components/LiveMetricsIsland.astro';
import MetricsSkeleton from '../components/MetricsSkeleton.astro';
---

<main class="container mx-auto px-4 py-8">
  <h1 class="text-3xl font-bold mb-6">Portal de Clientes & Dashboard</h1>
  
  <!-- Server Island 1: User Profile -->
  <UserProfile server:defer userId={Astro.locals.userId}>
    <ProfileSkeleton slot="fallback" />
  </UserProfile>

  <!-- Server Island 2: Real-Time Dynamic Widget -->
  <div class="mt-8">
    <LiveMetricsIsland server:defer>
      <MetricsSkeleton slot="fallback" />
    </LiveMetricsIsland>
  </div>
</main>
```

---

## 4. OAuth: Universal OAuth Component (`OAuthButton.astro`) {#4-oauth}

Agnostic OAuth 2.0 / OIDC component configurable via environment variables without hardcoded provider coupling:

```astro
---
interface Props {
  provider?: "google" | "github" | "oidc";
  label?: string;
  redirectPath?: string;
}
const {
  provider = "google",
  label = "Continuar con Google",
  redirectPath = "/dashboard"
} = Astro.props;

const authBaseUrl = import.meta.env.PUBLIC_AUTH_URL || "https://auth.yourdomain.com";
const returnUrl = encodeURIComponent(`${Astro.url.origin}${redirectPath}`);
const loginUrl = `${authBaseUrl}/login/${provider}?redirect=${returnUrl}`;
---

<a
  href={loginUrl}
  class="flex items-center justify-center gap-3 w-full bg-white hover:bg-gray-50 text-gray-800 font-semibold border border-gray-300 rounded-lg px-6 py-3 shadow-sm transition-all"
>
  <svg class="w-5 h-5" viewBox="0 0 24 24">
    <path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/>
    <path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/>
    <path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.06H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.94l2.85-2.22.81-.63z"/>
    <path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.06l3.66 2.84c.87-2.6 3.3-4.52 6.16-4.52z"/>
  </svg>
  <span>{label}</span>
</a>
```

---

## 5. Actions: Astro Actions with NATS RPC & Valkey Rate Limit {#5-actions}

```typescript
// src/actions/index.ts
import { defineAction, ActionError } from 'astro:actions';
import { z } from 'astro/zod';
import { connect, JSONCodec } from 'nats';
import Redis from 'ioredis';

const jc = JSONCodec();
const valkey = new Redis(process.env.VALKEY_URL || 'redis://valkey:6379');

let natsConn: any = null;
async function getNats() {
  if (!natsConn || natsConn.isClosed()) {
    natsConn = await connect({ servers: process.env.NATS_URL || 'nats://nats:4222' });
  }
  return natsConn;
}

export const server = {
  submitInquiry: defineAction({
    accept: 'json',
    input: z.object({
      email: z.string().email(),
      name: z.string().min(2),
      message: z.string().min(10)
    }),
    handler: async (input, context) => {
      // 1. Sliding Window Rate Limiting in Valkey
      const clientIp = context.clientAddress || '127.0.0.1';
      const rateKey = `rate:inquiry:${clientIp}`;
      const hits = await valkey.incr(rateKey);
      if (hits === 1) await valkey.expire(rateKey, 60);
      if (hits > 10) {
        throw new ActionError({ code: 'TOO_MANY_REQUESTS', message: 'Rate limit exceeded. Please wait a minute.' });
      }

      // 2. Publish Domain Event via NATS JetStream
      const nc = await getNats();
      const eventPayload = {
        id: crypto.randomUUID(),
        timestamp: new Date().toISOString(),
        data: input
      };
      nc.publish('events.inquiry.created', jc.encode(eventPayload));

      return { success: true, eventId: eventPayload.id };
    }
  })
};
```

---

## 6. Container API: Container API Testing with Vitest {#6-container-api}

Astro 5 introduces the experimental Container API to render and test Astro components in unit testing environments:

```typescript
// src/test/container.test.ts
import { experimental_AstroContainer as AstroContainer } from 'astro/container';
import { expect, test } from 'vitest';
import OAuthButton from '../components/OAuthButton.astro';

test('OAuthButton renders with custom label', async () => {
  const container = await AstroContainer.create();
  const result = await container.renderToString(OAuthButton, {
    props: { label: 'Iniciar sesión empresarial' }
  });

  expect(result).toContain('Iniciar sesión empresarial');
  expect(result).toContain('svg');
});
```

---

## 7. Anti-Slop: Vibecoding Craft Floor, Hero Punch, Real Fonts & Lazy 60fps Motion {#7-anti-slop}

Before coding any Astro surface, read `19_web_design_systems_craft_and_vibecoding.md`, `{ws_dir}/brand/DESIGN.md`, and `impeccable/reference/craft-floor.md` to calibrate 3 dials (*Variance*, *Motion*, *Density*):

1. **Visual World & Surface Integrity (`PRODUCT.md` -> `DESIGN.md`)**:
   - Derive an original visual world per brand/vertical without cloning external reference layouts or collapsing into generic card grids; declare `refusals` and `1440×900` / `390×844` criteria in `DESIGN.md`.
   - Default radii stay `12–16px` on cards and `8–12px` / `999px` on controls; restrict `0px` exclusively to explicit editorial/brutalist specs. Declare elevation once per surface (subtle `1px` border OR soft directional offset shadow, never stacked heavy borders + `shadow-xl`/`shadow-2xl`, and zero `border-left` > 1px callout bars).
   - Use explicit transition utilities (`transition-colors`, `transition-transform`) instead of `transition-all`, avoid decorative `01/02/03` numbering, keep privacy consent buttons visually symmetric, expose `aria-busy` on async forms, theme browser surfaces (`::selection`, `caret-color`, `scrollbar-color`, `outline: 2px solid`, `text-decoration-thickness: 1.5px`, `tabular-nums`), and guarantee `>= 44x44px` mobile touch targets.
2. **Verified Self-Hosted Typography & Envato SVG Wordmark (Zero Phantom Fonts)**:
   - Import only physically bundled `@fontsource-variable/*` packages (`fontgen` `web_ready_bridge.fontsource_packages`) or real `.woff2` files present in `public/fonts/`. Never list uninstalled Envato family strings in `font-family` or fallback to `Plus Jakarta Sans`, `Space Grotesk`, `Inter`, `Fraunces`, `Instrument Serif`, `DM Sans`, `Outfit`, or `Syne`.
   - When an Envato display font lacks local `.woff2` files yet, extract its sanitized vector lockup via `envato_font_preview.py` (`fetch_svg_preview` + `sanitize_inline_svg`) into `BrandWordmark.astro` (`fill="currentColor"` + `<span class="sr-only">`).
3. **Hero Punch Budget, `seo-aeo-geo` & Above-the-Fold Proof**:
   - Keep `H1` concise (`6–14` words, optional focal contrast via *editorial italic* or weight—never gradient text, never uppercase eyebrows/kickers above H1/H2, zero acronym definitions in parentheses in H1). Keep subtitle `<= 26` words, pair CTA with real interactive proof or authentic human anchor above the fold, place SEO Direct-Answer blocks below the fold, and keep symmetric cookie consent compact without occluding interactive controls.
   - Include `<link rel="describedby" href="/llms.txt" type="text/plain" />`, Schema.org `@graph` with `ImageObject`, `1200×630` `< 300 KB` `og:image`, and 5-layer favicon suite (`favicon.svg`, `16x16`, `32x32`, `apple-touch-icon.png`, `site.webmanifest`).
   - Hide oversized sticky-header buttons below `sm` when the hero CTA already sits above the fold to guarantee `scrollWidth <= innerWidth` at `390px`.
4. **Lazy-Loaded GSAP + ScrollTrigger (+ Optional Lenis) Pattern**:
   - Defer motion setup via `requestIdleCallback` (fallback `150ms`) so `LCP < 1.0s` and `CLS = 0` stay intact; animate GPU-composited `transform`/`opacity` only, with smooth exponential easing (`cubic-bezier(0.16, 1, 0.3, 1)`), at most **one** authored focal choreographed moment (`data-motion-focal`) per `.astro` page, `prefers-reduced-motion` support, and Astro View Transitions cleanup (`ctx.revert()` on `astro:before-swap`). When pairing `Lenis` + `ScrollTrigger`, sync scroll via `gsap.ticker` with `lagSmoothing(0)`.
5. **Zero-Token Physical Craft Gate Before Completion**:
   - Run `pb19-craft-gate --root . --strict`, `.agents/skills/impeccable/scripts/impeccable detect src/pages/ src/components/ src/styles/`, `anti-slop-linter`, and a batched desktop (`1440x900`) + mobile (`390x844`) visual capture check.

---

## 8. Brand Tokens: `DESIGN.md` & `brandbook.json` Ingestion into Tailwind v4 {#8-brand-tokens}

When `brandbook.json` or `DESIGN.md` exists, transpile primitive -> semantic -> component tokens in `brand-tokens.css` under `@theme inline` (`oklch(...)` tinted neutrals, WCAG `>= 7.0:1` body text, `>= 4.5:1` `on-primary` buttons):

```css
@import "tailwindcss";

@theme inline {
  --color-brand-primary: var(--brand-primary);
  --color-brand-on-primary: var(--brand-on-primary);
  --color-brand-surface: var(--brand-surface);
  --color-brand-accent: var(--brand-accent);
  --font-display: var(--brand-font-display, system-ui, sans-serif);
  --font-body: var(--brand-font-body, system-ui, sans-serif);
  --radius-card: var(--brand-radius-card, 14px);
  --radius-control: var(--brand-radius-control, 10px);
  --ease-cinematic: cubic-bezier(0.16, 1, 0.3, 1);
}
```

Components consume semantic tokens exclusively without hardcoded hex values or manual dark/light overrides.

---

## 9. Three Invisible Flaws Shield

Every Astro 5 deployment must guard against the 3 invisible traps:

1. **SEO & Social Preview Head (`SeoHead.astro`)**:
   Mandatory `<head>` tags: OpenGraph (`og:image`, `og:title`, `og:description`), Twitter cards (`summary_large_image`), canonical URLs, and Schema.org JSON-LD.
2. **Sovereign RGPD/GDPR Cookie Script-Blocker (`CookieConsent.astro`)**:
   Analytics scripts are embedded with `<script type="text/plain" data-category="analytics">`. They execute strictly after explicit user acceptance.
3. **Decoupled Form Processing (`ContactAction.ts`)**:
   Forms submit via Astro Actions (`defineAction`) with Zod validation, dispatching dynamically to PostgreSQL, NATS, or fallback HTTP webhooks.

---

## 10. Universal Multi-Path Stealth Admin Authentication {#10-admin-auth}

For administrative dashboards (e.g. `/adminn`):

1. **Multi-Path Redundancy (Zero Assumptions)**:
   - Provide simultaneous, independent authentication paths:
     - **Path 1: Username/Email & Password**: PBKDF2 (`pbkdf2Sync` with 100,000 iterations, SHA-512, random 16-byte salt, `timingSafeEqual`).
     - **Path 2: Telegram 1-Click Magic Link**: Deep link (`t.me/<bot>?start=login`) or `/login` command in Telegram. The bot writes a single-use 10-minute token to `admin_otps`. The user clicks the link (`https://<domain>/adminn?token=<token>`), the Astro frontmatter consumes the token, sets a secure 7-day session cookie, and issues an HTTP 302 redirect to the dashboard.
     - **Path 3: WhatsApp OTP**: 6-digit numeric OTP sent via Evolution API (`http://evolution:8085`).
2. **Drizzle ORM Null-Check Invariant**:
   - In Drizzle ORM, querying null columns using `eq(table.column, null)` emits SQL `column = NULL`, which PostgreSQL evaluates to `UNKNOWN` (false) for all rows.
   - Always import and use `isNull(table.column)` from `drizzle-orm`:
     ```typescript
     import { and, eq, gt, isNull } from "drizzle-orm";

     const [otp] = await db.select().from(adminOtps).where(
       and(
         eq(adminOtps.token, token),
         isNull(adminOtps.consumedAt),
         gt(adminOtps.expiresAt, new Date())
       )
     ).limit(1);
     ```
3. **PBKDF2 Salt Buffer Invariant**:
   - In Node.js/Bun, pass `Buffer.from(saltHex, "hex")` to `crypto.pbkdf2Sync`, never the hex string directly, to ensure cryptographic parity with raw binary salt hashes.



---

## 11. Sovereign Admin & UX Invariants (Standalone Pages, Mobile Gallery, Aspect Ratio & Prefetch Defense) {#11-admin-invariants}

When architecting administrative dashboards, standalone sub-cockpits, or customer portals in Astro 5 SSR on Zerops, enforce these 6 mandatory physical invariants:

### 1. Standalone Page Tailwind CSS Invariant
Any page that does not inherit from `BaseLayout.astro` (such as `/adminn/index.astro`, `/adminn/dashboard.astro`, `/checkout.astro`, or embeddable cockpits) MUST import `theme.css` globally:
```astro
<style is:global>
  @import "../../styles/theme.css";
</style>
```
*Never* link statically via `<link rel="stylesheet" href="/styles/theme.css">`. Static links bypass Vite's Tailwind 4 processor, cause 404 Not Found errors on production CDN/L7 balancers, and serve completely unstyled (naked) HTML.

### 2. Mobile Image Picker & Gallery Invariant
In file inputs (`<input type="file" accept="image/*">`), NEVER use `capture="environment"` or `capture="user"` unless the business requirement explicitly demands exclusive real-time camera capture.
The `capture` attribute intercepts the mobile operating system (iOS Safari, Android Chrome) and forcibly opens the camera, preventing users from selecting existing photos from their phone gallery, albums, or Google Photos / iCloud reels. Omit `capture` to provide the standard native OS chooser (Camera, Gallery, Files).

### 3. Canvas Aspect-Ratio Invariant (Zero-Distortion Image Resizing)
Client-side image compression on `<canvas>` must calculate an invariant scalar:
```javascript
const scale = Math.min(maxWidth / img.width, maxHeight / img.height, 1);
const width = Math.round(img.width * scale);
const height = Math.round(img.height * scale);
```
Never mutate `maxHeight = height` or `maxWidth = width` in condition branches (`else { width = Math.round(...); maxHeight = height; }`), as this creates mismatched canvas dimensions, distorting portrait and landscape photos.

### 4. Astro Actions & Middleware Session Scope Invariant
Session cookies for administrative portals must be scoped to root (`path: "/"`), not `path: "/adminn"`.
`middleware.ts` must validate the admin session token globally across all request paths, including `/_actions/*`. Scoping middleware to `pathname.startsWith("/adminn")` leaves Astro Actions unauthenticated, returning 401 Unauthorized errors when the client invokes actions.

### 5. Crawler Prefetch & Bot Defense for 1-Click Magic Links
Messaging applications (Telegram, WhatsApp, Slack, iMessage) deploy automated crawler bots (e.g. `TelegramBot (like TwitterBot)`) that send HTTP GET requests within <700ms to generate link previews.
- In 1-click authentication flows, disable preview generation at the bot gateway: `link_preview_options: { is_disabled: true }`.
- Or enforce that the GET request renders an explicit confirmation button ("Iniciar Sesión") before consuming the single-use cryptographic token, preventing premature invalidation.

### 6. 360° Modular Administration Suite Contract
Every e-commerce, aesthetic, or service brand scaffolded on Zerops must include a unified multi-tab `/adminn/dashboard` covering:
1. **Catalog & Stock**: Pricing, descriptions, unit stock tracking, and dynamic category creation via `<datalist>`.
2. **Services & Atelier**: Base pricing, editorial price ranges, duration (minutes), deposit requirements, badges, and photo uploads.
3. **Bookings & Appointments**: Chronological booking tray, status transitions (`pending`, `confirmed`, `completed`, `cancelled`), and one-click WhatsApp client contact.
4. **Site Settings & Banners**: Dynamic Hero and Lookbook image configuration persisted in `site_settings`.

---

## 12. Dynamic Ads-First Route (`/[vertical]/lp/[slug].astro`) & Polymorphic Proof Engine

1. **Dynamic SSR Route (`src/pages/[vertical]/lp/[slug].astro`):**
   - Loads `CampaignLandingSpec` JSON via `loadCampaignLanding(vertical, slug)` (from `CAMPAIGNS_DATA_DIR` or `src/data/campaigns/`) and returns `404` for unknown slugs.
   - Sets `X-Robots-Tag` and `<meta name="robots">` from `campaign.robots` (`noindex, follow` by default unless `campaign.seo_cluster_id` justifies `index, follow`).
   - Passes `brandSlug={campaign.brand_slug}` onto `<html data-brand={brandSlug}>` so multi-theme CSS variables resolve automatically without theme bleed.
   - Emits `data-view-content-allowed={String(campaign.view_content_allowed)}` and forwards inbound UTMs + `?ref=` + `campaign_slug` onto primary CTAs.
2. **Optional Polymorphic Proof Component (`src/components/InteractiveProofCalculator.astro`):**
   - **Zero Forced Calculators:** Renders strictly when `spec.mechanism !== "none"`.
   - Builds inputs (`range`, `select`, `number`, `toggle`) and live monospace readouts (`font-mono tabular-nums`) from `InteractiveProofSpec` using `--brand-*` CSS variables and pure formula profiles (`freedom_leverage_v1`, `roi_cost_gap_v1`, `commission_tier_v1`, `diagnostic_score_v1`).

---

## Playbook Master Mapping (`INDEX.json`)
- **`05_web_cro_landings_and_ecommerce.md`** — High-converting Astro 5 SSR landing architecture, Server Islands (`server:defer`), zero-CLS skeletons.
- **`06_seo_aeo_geo_and_organic_content.md`** — Schema.org `@graph`, `llms.txt`, host-aware `robots.txt`, Core Web Vitals.
- **`07_ad_telemetry_ga4_gtm_and_metrics.md`** — Consent Mode v2 head injection, 1st-party `__attr_session`, SSR CAPI actions.
- **`17_applied_ai_agents_and_prompt_systems.md`** — Streaming AI diagnostic islands wired to Bifrost gateway.
