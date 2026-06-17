# Guvani Labs — SEO-nivåer

> **For coding agents:** Read this document when preparing a client site repo for a chosen SEO tier. Tiers are **cumulative** — Nivå 3 includes everything in Nivå 1 and 2 unless noted. When asked to *"prepare this repo for SEO Nivå N"*, implement all deliverables for tiers 1 through N and record completed work in the project README, `docs/SEO-CHECKLIST.md`, or a short `docs/seo-status.md` if the client repo keeps one.

## Snabbreferens

| Nivå | Namn | Pris | Målgrupp |
|------|------|------|----------|
| **1** | Teknisk SEO | Ingår i alla hemsidor | Bas — varje sajt vi levererar |
| **2** | Lokal SEO | + 5 000 kr | Företag som vill synas bättre lokalt |
| **3** | SEO Expansion | + 5 000 kr | Företag som vill växa organiskt över tid |
| **4** | AI-synlighet (AEO/GEO) | + 5 000 kr | Synlighet i AI-drivna sökmotorer och assistenter |

---

## Nivå 1 — Teknisk SEO

**Ingår i alla hemsidor.**

### Innehåller

- Meta-taggar (title, description per sida)
- Sitemap och robots.txt
- Schema markup (Organization, WebSite)
- Canonical URLs
- Open Graph och Twitter cards
- Core Web Vitals
- Indexeringsförberedelse
- H1–H6-hierarki och semantisk sidstruktur (en H1 per sida)
- Optimerade bildfilnamn och ALT-taggar
- Effektiv intern länkstruktur
- Tvåspråkig SEO (sv/en) där kunden har båda språken

### Vad det gör

Säkerställer att sajten är tekniskt korrekt för sökmotorer: rätt metadata, indexering, strukturerad data och prestanda. Det är grunden — utan detta rankar även bra innehåll sämre.

### Agent-checklista (site-starter / site-starter-pro)

| Leverans | Var i repot |
|----------|-------------|
| Meta-taggar, canonical, Open Graph, Twitter cards | `src/lib/seo.ts`, `index.html`, `src/hooks/usePageSeo.ts` |
| **Runtime SEO wired** | `main.tsx`: `BrowserRouter` + `LanguageProvider`; **`App.tsx` must call `usePageSeo()`** on the root component so meta, canonical, and JSON-LD update per route — without this, only the static tags in `index.html` apply |
| Per-sida SEO-copy | `src/locales/sv.json`, `src/locales/en.json` (`seo.*`) |
| Sidregister (path → seo-nyckel) | `site.config.ts` (`resolveSeoPage`) + routes i `src/App.tsx` |
| Produktionsdomän | `src/site.config.ts` (`site.origin`) — must match canonical, sitemap, and `robots.txt` |
| Sitemap | `public/sitemap.xml` — uppdatera vid nya sidor |
| robots.txt | `public/robots.txt` |
| Schema markup (Organization, WebSite) | `src/lib/seo.ts` (`upsertJsonLd`); statisk fallback i `index.html` för crawlers utan JS |
| OG-bild | Client photo under `public/` (absolute URL in runtime SEO) or `public/og-image.svg` as template fallback — set `site.origin` + path in `applySeo` |
| Semantisk struktur | En **H1 per sida**; dekorativ hero-rubrik → `<p>` (inte `<h1>`) |
| Bild-ALT och filnamn | Beskrivande filnamn; `<img alt=…>` för innehållsbilder |
| Dekorativa bilder/mockups | `aria-hidden="true"` — ingen falsk ALT |
| Intern länkning | Navigation, footer, CTA-länkar mellan sidor |
| Core Web Vitals | Vite-bygg, lazy loading, rimliga bildstorlekar, självhostade typsnitt (`@fontsource/*`) |
| SPA-hosting (Cloudflare Pages) | `404.html` som speglar `index.html` för client-side routing |
| Indexeringsförberedelse | Verifiera `index, follow`, canonical mot produktionsdomän |
| Språk | Uppdatera `document.documentElement.lang` vid språkbyte (hreflang behövs sällan för client-side i18n) |

### Agent-checklista (app-starter)

| Leverans | Var i repot |
|----------|-------------|
| Metadata + runtime SEO | `src/lib/seo.ts`, `src/app/layout.tsx` |
| Per-sida copy | `src/locales/`, page metadata eller `page-seo-map`-mönster |
| Sitemap / robots | `public/sitemap.xml`, `public/robots.txt` |
| Schema | `src/lib/seo.ts` eller route-level JSON-LD |
| Produktions-URL | `NEXT_PUBLIC_SITE_URL`, `src/site.config.ts` |
| En H1 per sida, semantisk struktur | Sidkomponenter under `src/app/` |
| Bild-ALT / dekorativa undantag | Samma regler som site-starter ovan |

---

## Nivå 2 — Lokal SEO

**För företag som vill synas bättre lokalt.**  
**+ 5 000 kr**

### Innehåller

- Google Business Profile
- Search Console
- Bing Webmaster
- Hitta/Eniro
- Sökordsanalys
- NAP-konsistens (name, address, phone)
- SEO-roadmap

### Vad det gör

Kopplar ihop webbplatsen med lokala sökningar och företagsregister så att Google (och andra) visar rätt företagsinfo, plats och tjänster. NAP ska matcha exakt mellan sajt, GBP och kataloger.

### Agent-checklista

| Leverans | Åtgärd |
|----------|--------|
| Central NAP-källa | `src/lib/site-nap.ts` — namn, e-post, adress, telefon, `sameAs`, org.nr |
| NAP i UI | Footer, kontaktsida — samma fakta som NAP-filen |
| Publik vs registrerad adress | **Registrerad adress** i JSON-LD `PostalAddress`; **stad/region** räcker ofta i synlig footer/kontakt |
| Telefon | Sätt `telephone` när kunden har ett offentligt nummer (GBP); annars `null` tills nummer finns |
| Juridiskt namn | `legalName` + visningsnamn i Organization-schema |
| `sameAs` | LinkedIn, Facebook m.m. i Organization (och ev. ProfessionalService) |
| `foundingDate` | År i Organization-schema om känt |
| Org.nr på kontaktsida | Synligt för svenska B2B-kunder |
| Lokal schema | `ProfessionalService` / `LocalBusiness` med adress och `areaServed` |
| Sökordsanalys | `docs/seo-keywords.md` — primära lokala sökord + målsida per sökord |
| SEO-roadmap | `docs/seo-roadmap.md` med prioriterade åtgärder (3–6 mån) |
| Kundinstruktioner | `docs/local-seo-setup.md` — GSC, Bing, GBP, Eniro/Hitta steg-för-steg |
| Google Search Console | Instruktioner: verifiera domän, skicka in sitemap-URL |
| Bing Webmaster | Instruktioner: verifiera och skicka sitemap |
| Google Business Profile | Instruktioner: skapa/uppdatera profil, matcha NAP och webbadress |
| Hitta/Eniro | Instruktioner: säkerställ listning med korrekt NAP |
| Leveransuppföljning | `docs/SEO-CHECKLIST.md` (valfritt) — bocka av kod vs kundåtgärder |

> Nivå 2 inkluderar **kundinstruktioner och sajt-förberedelse** — externa konton (GBP, Eniro) ägs oftast av kunden. Dokumentera steg i `docs/local-seo-setup.md` eller README.

---

## Nivå 3 — SEO Expansion

**För företag som vill växa organiskt över tid.**  
**+ 5 000 kr**

### Innehåller

- Tjänstehub + 3–5 tjänste- eller ortssidor
- FAQ-sida (8–10 frågor)
- Backlink-lista
- Internal linking (i sajt och/eller dokumentation)
- SEO-roadmap
- Innehållsrekommendationer för framtida tillväxt
- Recensionsguide *(valfritt — endast om kunden vill ha en dedikerad sida)*

### Vad det gör

Bygger ut sajtens innehållsytor så att fler sökningar (tjänster, orter, frågor) kan ranka. Intern länkning sprider auktoritet; roadmap och rekommendationer styr fortsatt arbete.

### Agent-checklista

| Leverans | Åtgärd |
|----------|--------|
| Tjänstehub | Route t.ex. `/tjanster` — kort översikt med klickbara kort (inte lång scroll) |
| Tjänste-/ortssidor (3–5 st) | Routes t.ex. `/tjanster/{slug}`; unika title/description per sida |
| Tjänstekonfiguration | `src/lib/services-config.ts` — slugs, locale-nycklar, paths (delas av nav, footer, SEO) |
| Sidregister | Uppdatera `page-seo-map.ts`, `App.tsx` routes och `public/sitemap.xml` |
| FAQ-sida | Route `/faq` med **8–10** Q&A (pris, tidslinje, stack, lokalt, process) |
| FAQPage schema | **Implementeras i Nivå 4** — sidan skapas här; schema läggs till i Nivå 4 |
| Intern länkning i UI | Footer-länkar till tjänstesidor; startsida-kort → detaljsidor; nav till hub |
| Internal Linking Plan *(valfritt)* | `docs/internal-linking.md` — ankartexter och länkmatrix om kunden vill ha dokument |
| Legacy-redirects | Hash-URL:er från gamla sektioner → nya paths (t.ex. `#seo` → `/tjanster/seo`) |
| Backlink-lista | `docs/backlink-opportunities.md` — kataloger, branschsidor, partners |
| Sökord → sida | Uppdatera `docs/seo-keywords.md` med mål-URL per sökord |
| SEO-roadmap | Uppdatera eller utöka `docs/seo-roadmap.md` från Nivå 2 |
| Innehållsrekommendationer | Avsnitt i roadmap: nya sidor, bloggämnen, säsongsinnehåll |
| Recensionsguide *(valfritt)* | Sida/PDF med instruktioner för GBP-omdömen — hoppa över om kunden föredrar direkta review-länkar |

---

## Nivå 4 — AI-synlighet (AEO/GEO)

**För företag som vill öka synligheten i AI-drivna sökmotorer och assistenter** (ChatGPT, Gemini, Claude, Perplexity m.fl.).  
**+ 5 000 kr**

### Innehåller

- FAQ-sida optimerad för AI-svar + FAQPage schema
- Förbättrad innehållsstruktur för citerbarhet
- Utökad schema markup (Service, Person, utökad Organization)
- E-E-A-T-optimering (förtroende, expertis, trovärdighet)
- `llms.txt` för AI-crawlers
- AEO/GEO-rapport *(valfritt)*

### Vad det gör

Gör innehållet lättare att hitta, citera och sammanfatta för AI-system — tydliga svar, strukturerade fakta, författarskap och trust-signaler.

### Agent-checklista

| Leverans | Åtgärd |
|----------|--------|
| AI-optimerad FAQ | Korta, direkta Q&A; en fråga per avsnitt; fakta först i svaret |
| FAQPage schema | `src/lib/schema-graph.ts` + `usePageSeo` — **exakt samma frågor/svar som synlig FAQ** |
| Citerbar struktur | Tydliga H2/H3, listor, definitioner; undvik viktig info enbart i bilder |
| Schema-moduler | `src/lib/schema-graph.ts` (Service, FAQPage, knowsAbout); `src/lib/team-schema.ts` (Person) |
| Service schema | En `Service` per tjänstesida — namn, beskrivning, `provider`, `areaServed` |
| Person schema | `Person` på om-sida — namn, roll, foto, `worksFor`; personliga `sameAs` endast om kunden godkänner |
| Utökad Organization | `knowsAbout` (tjänster, teknik, AEO/GEO), `foundingDate`, `sameAs` |
| Runtime schema | `usePageSeo` skickar rätt schema per route (faq / service / people) |
| E-E-A-T | Om-sida med team, kontakt, policy-länkar; teamfoton med beskrivande ALT |
| llms.txt | `public/llms.txt` — sajtöversikt, viktiga URL:er, kontakt, språk |
| Statisk + dynamisk JSON-LD | Håll `index.html` och runtime-schema i sync för crawlers utan JS |
| AEO/GEO-rapport *(valfritt)* | `docs/aeo-geo-report.md` — nuläge, gap, prioriterade åtgärder |

> **Inte standardleverans:** `HowTo`- och `speakable`-schema — lägg bara till om innehållet naturligt stödjer det (guider, röstsök). Saknas ofta på B2B-byråsajter utan att Tier 4 anses ofullständig.

---

## Så här använder du detta i ett projekt

1. **Vid kickoff** — notera avtalad SEO-nivå (1–4) i projekt-README.
2. **Vid clone från template** — agent läser denna fil och implementerar kumulativt upp till vald nivå.
3. **Exempelprompt:** *"Prepare this repo for SEO Nivå 3"* → genomför Nivå 1 + 2 + 3 checklists ovan.
4. **Leverans** — säkerställ att kundinstruktioner (GBP, Search Console, etc.) finns dokumenterade där nivån kräver kundåtgärd.
5. **Referensimplementation** — se `Guvani-Website` (guvani.se) för mönster: `site-nap.ts`, `page-seo-map.ts`, `services-config.ts`, `schema-graph.ts`, `team-schema.ts`, `public/llms.txt`.

## Relaterade Guvani-mallar

| Mall | Stack | Typisk max SEO-nivå |
|------|-------|---------------------|
| `guvani-site-starter` | Vite + React, Cloudflare Pages; valfritt kontaktformulär (Resend) | 1–4 (statiska sidor) |
| `guvani-app-starter` | Next.js, Vercel; valfria moduler (CMS, shop, auth, m.m.) | 1–4 (+ dynamiskt innehåll) |
