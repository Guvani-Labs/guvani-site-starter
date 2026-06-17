# Guvani Site Starter

Vite + React + TypeScript marketing site template for client sites on **Cloudflare Pages**.

Includes bilingual i18n (sv/en), runtime SEO, a landing + contact layout, and an **optional contact form** backed by Cloudflare Pages Functions.

## Runtime SEO (required)

Per-route title, description, canonical, Open Graph, Twitter cards, and JSON-LD are applied by **`usePageSeo()`** in `App.tsx`. The hook reads `seo.*` keys from locales and `site.origin` from `site.config.ts`.

**Must be wired at kickoff:**

1. `main.tsx` — `BrowserRouter` + `LanguageProvider` + import `./lib/i18n`
2. `App.tsx` — call `usePageSeo()` on the root component (see template)
3. `site.config.ts` — set `site.origin` to the canonical production URL
4. `src/locales/*.json` — fill `seo.home`, `seo.contact`, etc. for each route
5. `public/sitemap.xml` and `public/robots.txt` — same domain as `site.origin`

If `usePageSeo()` is removed or never called, crawlers and social previews only see the static tags in `index.html` (home page only). See [docs/SEO-TIERS.md](docs/SEO-TIERS.md).

**Agents:** Read **[docs/GUVANI.md](docs/GUVANI.md)** first — what Guvani does, template repos, and the client-project `docs/` gitignore rule.

SEO tiers: **[docs/SEO-TIERS.md](docs/SEO-TIERS.md)** — e.g. *"prepare this repo for SEO Nivå 3"*.

## Contact form and email (optional)

This template includes:

- `src/pages/ContactPage.tsx` — contact form UI (or replace with mailto-only layout)
- `functions/api/contact.ts` — validates submissions and sends email
- **`modules/resend/`** — optional Resend integration (delete or swap per client)

**Resend is not required.** Enable it when the client wants form submissions in their inbox. Remove or replace the module when they only need a mailto link, Formspree, or another provider.

Full setup, env vars, and removal steps: **[modules/resend/README.md](modules/resend/README.md)**

## Quick start for a new client

1. Click **Use this template** on GitHub (or clone and push to a new repo).
2. **Client repos only:** add `/docs/` to `.gitignore` — see [docs/GUVANI.md](docs/GUVANI.md) or [gitignore.client-snippet](gitignore.client-snippet). Do **not** do this in the Guvani template repo itself.
3. Update `src/site.config.ts` — name, domain, email, location.
4. Replace copy in `src/locales/en.json` and `src/locales/sv.json`.
5. Update `index.html`, `public/sitemap.xml`, `public/robots.txt`, and `public/og-image.svg`.
6. Customize styles in `src/index.css`.
7. **If using the contact form with Resend:** follow [modules/resend/README.md](modules/resend/README.md). Otherwise remove the Resend module or simplify the contact page.

## Develop

**Frontend only** (no `/api/contact`):

```bash
npm install
npm run dev
```

**With contact API** (requires Resend env vars — see `modules/resend/env.example`):

```bash
npm install
cp .dev.vars.example .dev.vars   # add Resend vars when using the module
npm run pages:dev
```

`pages:dev` runs Vite + Cloudflare Pages Functions together so `/api/contact` works locally.

## Deploy (Cloudflare Pages)

1. Push the repo to GitHub.
2. In Cloudflare Dashboard → Workers & Pages → Create → Connect to Git.
3. Build command: `npm run build`
4. Build output directory: `dist`
5. Add custom domain and update `site.config.ts` + public SEO files to match.
6. If using Resend: add `RESEND_API_KEY`, `CONTACT_TO_EMAIL`, and `CONTACT_FROM_EMAIL` in Pages environment variables.

SPA routing is handled by copying `index.html` to `404.html` during build.

## Project structure

```
src/
  site.config.ts       # ← start here for each new client
  pages/ContactPage.tsx
  lib/seo.ts           # Runtime meta + JSON-LD
  locales/             # All user-facing copy
functions/
  api/contact.ts       # Contact form API (uses optional Resend module)
modules/
  resend/              # ← optional; delete or swap per client
docs/
  GUVANI.md            # ← agents: Guvani context + docs gitignore rule
  SEO-TIERS.md         # SEO nivåer 1–4, agent checklists
public/
  sitemap.xml, robots.txt, og-image.svg, _redirects
```

## API route

`POST /api/contact` — see `functions/api/contact.ts`.

Payload: `{ name, email, company?, message?, lang? }`

Returns `{ ok: true }` or `{ ok: false, error?: string }`. Requires the Resend module and env vars to be configured; otherwise the route responds with 503.

## Related templates

| Template | Use case |
|---|---|
| **guvani-site-starter** (this repo) | Marketing sites on Cloudflare Pages; optional contact form + Resend |
| **guvani-app-starter** | Next.js apps with optional modules |
