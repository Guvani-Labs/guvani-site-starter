# Guvani Labs — SEO-nivåer

> **For coding agents:** Read this document when preparing a client site repo for a chosen SEO tier. Tiers are **cumulative** — Nivå 3 includes everything in Nivå 1 and 2 unless noted. When asked to *"prepare this repo for SEO Nivå N"*, implement all deliverables for tiers 1 through N and record completed work in the project README or a short `docs/seo-status.md` if the client repo keeps one.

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

- Meta-taggar
- Sitemap
- robots.txt
- Schema markup
- Canonical URLs
- Open Graph
- Core Web Vitals
- Indexeringsförberedelse
- H1–H6-hierarki och semantisk sidstruktur
- Optimerade bildfilnamn och ALT-taggar
- Effektiv intern länkstruktur

### Vad det gör

Säkerställer att sajten är tekniskt korrekt för sökmotorer: rätt metadata, indexering, strukturerad data och prestanda. Det är grunden — utan detta rankar även bra innehåll sämre.

### Agent-checklista (site-starter)

| Leverans | Var i repot |
|----------|-------------|
| Meta-taggar, canonical, Open Graph, Twitter cards | `src/lib/seo.ts`, `index.html`, `src/hooks/usePageSeo.ts` |
| Sitemap | `public/sitemap.xml` — uppdatera vid nya sidor |
| robots.txt | `public/robots.txt` |
| Schema markup (Organization, WebSite, m.m.) | `src/lib/seo.ts` (`upsertJsonLd`) |
| Per-sida SEO-copy | `src/locales/sv.json`, `src/locales/en.json` (`seo.*`) |
| Sidregister | `src/site.config.ts` (`SEO_PAGES`, routes) |
| OG-bild | `public/og-image.svg` |
| Semantisk struktur (H1–H6, landmarks) | Sidkomponenter under `src/` |
| Bild-ALT och filnamn | `public/`, locale-strängar, `<img alt=…>` |
| Intern länkning | Navigation, footer, CTA-länkar mellan sidor |
| Core Web Vitals | Bygg optimering (Vite), lazy loading, rimliga bildstorlekar |
| Indexeringsförberedelse | Verifiera `index, follow`, canonical mot produktionsdomän i `site.config.ts` |

### Agent-checklista (app-starter)

| Leverans | Var i repot |
|----------|-------------|
| Metadata + runtime SEO | `src/lib/seo.ts`, `src/app/layout.tsx` |
| Sitemap / robots | `public/sitemap.xml`, `public/robots.txt` |
| Per-sida copy | `src/locales/`, page metadata |
| Schema | `src/lib/seo.ts` eller route-level JSON-LD |
| Produktions-URL | `NEXT_PUBLIC_SITE_URL`, `src/site.config.ts` |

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
| NAP-konsistens | Samma namn, adress, telefon i `site.config.ts`, footer, kontaktsida, JSON-LD `PostalAddress` |
| Lokal schema | Utöka JSON-LD med `LocalBusiness` / `ProfessionalService` där relevant |
| Sökordsanalys | Dokumentera primära lokala sökord i `docs/seo-keywords.md` (skapa vid behov) |
| SEO-roadmap | Skapa `docs/seo-roadmap.md` med prioriterade åtgärder (3–6 mån) |
| Google Search Console | Instruktioner till kund: verifiera domän, skicka in sitemap-URL |
| Bing Webmaster | Instruktioner till kund: verifiera och skicka sitemap |
| Google Business Profile | Instruktioner till kund: skapa/uppdatera profil, matcha NAP och webbadress |
| Hitta/Eniro | Instruktioner till kund: säkerställ listning med korrekt NAP |

> Nivå 2 inkluderar **kundinstruktioner och sajt-förberedelse** — externa konton (GBP, Eniro) ägs oftast av kunden. Dokumentera steg i README eller `docs/seo-roadmap.md`.

---

## Nivå 3 — SEO Expansion

**För företag som vill växa organiskt över tid.**  
**+ 5 000 kr**

### Innehåller

- 3–5 tjänste- eller ortssidor
- FAQ-sida
- Recensionsguide
- Backlink-lista
- Internal Linking Plan (tjänstesidor länkade till övriga sidor)
- SEO-roadmap
- Innehållsrekommendationer för framtida tillväxt

### Vad det gör

Bygger ut sajtens innehållsytor så att fler sökningar (tjänster, orter, frågor) kan ranka. Intern länkning sprider auktoritet; roadmap och rekommendationer styr fortsatt arbete.

### Agent-checklista

| Leverans | Åtgärd |
|----------|--------|
| Tjänste-/ortssidor (3–5 st) | Nya routes, sidor, locale-copy, unika title/description per sida |
| FAQ-sida | Ny route + `FAQPage` schema där lämpligt |
| Recensionsguide | Sida eller PDF-länk med instruktioner för att samla omdömen (GBP, etc.) |
| Backlink-lista | `docs/backlink-opportunities.md` — relevanta kataloger, branschsidor, partners |
| Internal Linking Plan | `docs/internal-linking.md` — vilka sidor länkar till vilka, ankartexter |
| SEO-roadmap | Uppdatera eller utöka `docs/seo-roadmap.md` från Nivå 2 |
| Innehållsrekommendationer | Avsnitt i roadmap: nya sidor, bloggämnen, säsongsinnehåll |
| Sitemap | Lägg till alla nya URL:er i `public/sitemap.xml` |
| `SEO_PAGES` / routing | Registrera sidor i `site.config.ts` (site-starter) eller App Router (app-starter) |

---

## Nivå 4 — AI-synlighet (AEO/GEO)

**För företag som vill öka synligheten i AI-drivna sökmotorer och assistenter** (ChatGPT, Gemini, Claude, Perplexity m.fl.).  
**+ 5 000 kr**

### Innehåller

- FAQ-sida optimerad för AI-svar
- Förbättrad innehållsstruktur för citerbarhet
- Utökad schema markup
- E-E-A-T-optimering (förtroende, expertis, trovärdighet)
- AEO/GEO-rapport med rekommendationer

### Vad det gör

Gör innehållet lättare att hitta, citera och sammanfatta för AI-system — tydliga svar, strukturerade fakta, författarskap och trust-signaler.

### Agent-checklista

| Leverans | Åtgärd |
|----------|--------|
| AI-optimerad FAQ | Korta, direkta Q&A; en fråga per avsnitt; fakta först i svaret |
| Citerbar struktur | Tydliga H2/H3, listor, definitioner; undvik viktig info enbart i bilder |
| Utökad schema | `FAQPage`, `HowTo`, `Service`, `Person`/`Organization` med `sameAs`, ev. `speakable` |
| E-E-A-T | Om-sida med team/credentials, kontakt, policy-länkar, uppdaterade datum där relevant |
| AEO/GEO-rapport | `docs/aeo-geo-report.md` — nuläge, gap, prioriterade åtgärder |
| llms.txt (valfritt) | `public/llms.txt` om kunden vill styra AI-crawlers explicit |

---

## Så här använder du detta i ett projekt

1. **Vid kickoff** — notera avtalad SEO-nivå (1–4) i projekt-README.
2. **Vid clone från template** — agent läser denna fil och implementerar kumulativt upp till vald nivå.
3. **Exempelprompt:** *"Prepare this repo for SEO Nivå 3"* → genomför Nivå 1 + 2 + 3 checklists ovan.
4. **Leverans** — säkerställ att kundinstruktioner (GBP, Search Console, etc.) finns dokumenterade där nivån kräver kundåtgärd.

## Relaterade Guvani-mallar

| Mall | Stack | Typisk max SEO-nivå |
|------|-------|---------------------|
| `guvani-site-starter` | Vite + React, Cloudflare Pages; valfritt kontaktformulär (Resend-modul) | 1–4 (statiska sidor) |
| `guvani-app-starter` | Next.js, Vercel | 1–4 (+ dynamiskt innehåll vid behov) |
