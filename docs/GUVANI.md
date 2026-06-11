# Guvani Labs — context for agents

> **For coding agents:** Read this when working in a Guvani template repo or a client project cloned from one. It explains who Guvani is, which repos exist, and how to treat documentation.

## What Guvani does

**Guvani Labs** builds websites and web apps for business clients — primarily in Sweden. Typical work includes:

- Marketing sites and landing pages
- Content-managed websites (CMS)
- E-commerce and webshops
- Web apps with auth, dashboards, and integrations

Projects are delivered with **SEO tiers** (Nivå 1–4), bilingual copy where needed (Swedish/English), and deployment on **Cloudflare Pages** (static/marketing) or **Vercel** (Next.js apps).

Internal references (SEO checklists, keywords, client notes) may live in separate repos such as `Guvani-Website` — the **template repos are not** the Guvani marketing site.

## Template repos

These GitHub templates are **starting points for client projects**. They are maintained by Guvani and copied (Use this template / clone) into per-client repositories.

| Repo | Stack | Deploy | Use when |
|------|-------|--------|----------|
| **[guvani-site-starter](https://github.com/Guvani-Labs/guvani-site-starter)** | Vite + React + TypeScript | Cloudflare Pages | Marketing / landing sites; optional contact form via Resend module |
| **[guvani-app-starter](https://github.com/Guvani-Labs/guvani-app-starter)** | Next.js + TypeScript | Vercel | Apps that may need CMS, auth, shop, Stripe, blog — optional modules under `modules/` |

**This repo:** `guvani-site-starter` — static site template. Optional email: `modules/resend/`. SEO agent doc: [SEO-TIERS.md](./SEO-TIERS.md).

**Not a client site.** Do not put client-specific production secrets or long-lived client docs in the template repo itself; those belong in the client’s own repo after cloning.

### guvani-app-starter (sibling template)

Next.js template with optional modules: `cms-storyblok`, `cms-sanity`, `shopify`, `auth`, `stripe`, `resend`, `blog`. Project-type guides: `landing-page.md`, `website-with-cms.md`, `webshop.md`, `webapp.md`. Backend/infra: `BACKEND.md`.

Pick **site-starter** vs **app-starter** at kickoff:

- Static marketing on Cloudflare, minimal JS app → **site-starter**
- CMS, login, shop, or Vercel/server features → **app-starter**

## Working in a **client** repo (cloned from a template)

When Guvani starts a **new client project** from a template:

1. Clone or generate a **new repository** — do not develop client work directly in the template repo.
2. Update `site.config.ts`, locales, branding, and SEO files for the client.
3. Delete unused **modules** the client does not need (app-starter) or Resend (site-starter).
4. Agree **SEO nivå** (1–4) and follow [SEO-TIERS.md](./SEO-TIERS.md).
5. **Exclude internal docs from the client repo and production deploy context** — see below.

### Gitignore `docs/` on client projects

Template repos **keep** `docs/` in git so agents and developers have guides (SEO tiers, backend paths, project types, this file).

For **client projects**, add `docs/` to `.gitignore` so internal Guvani documentation is **not committed or pushed** to the client’s remote or production pipeline. Copy from [gitignore.client-snippet](../gitignore.client-snippet) at the repo root:

```gitignore
# Guvani internal docs — not for client repo / production
/docs/
```

Optionally remove the `docs/` folder from the client tree after kickoff if everything needed is already applied in code and the client README.

**Do not add `/docs/` to `.gitignore` in the template repos themselves** (`guvani-site-starter`, `guvani-app-starter`) — those docs must stay versioned for future clones and agents.

### What stays in git on client repos

- Application source (`src/`, `public/`, config)
- Client-facing README (short deploy/setup notes)
- Env var names documented in README — never commit `.env` secrets

### What should not ship to client production

- Guvani agent guides under `docs/` (after gitignore, they stay local only)
- `.env.local`, API keys, `.dev.vars`
- Unused `modules/` folders (delete at kickoff rather than gitignore)

## Agent quick prompts

| Goal | Action |
|------|--------|
| SEO baseline | *"Prepare this repo for SEO Nivå N"* → [SEO-TIERS.md](./SEO-TIERS.md) |
| Contact email (this template) | [modules/resend/README.md](../modules/resend/README.md) |
| Full app features | Switch context to `guvani-app-starter` and its project guides |

## Related

- [README.md](../README.md) — quick start for this template
- [SEO-TIERS.md](./SEO-TIERS.md) — cumulative SEO deliverables
