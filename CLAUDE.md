# Life at the Frontier: website

The launch website for **Life at the Frontier** (LATF), a podcast hosted by Mehdi Nayebi.

**Status:** built and live at https://www.lifeatthefrontier.com since 24 Nov 2026. Every push to `main` deploys to production on Vercel within a minute. `PROJECT-SUMMARY.md` records everything that was done and every live service.

The design is approved. Do not redesign it, restyle it or rewrite its copy unless Mehdi asks.

## Sources of truth, in order

1. Mehdi's later decisions, recorded under "Owner decisions" below and in `docs/change-hero-crossing.md`.
2. `docs/rulebook.md`: the design rulebook (colour, type scale, spacing, desktop and mobile layout, components, motion, writing). Every change follows it.
3. `reference/index.html`: the original single-file build (look and motion).
4. `docs/design-spec.md`, `docs/motion-spec.md`, `docs/copy.md` (every word), `docs/open-items.md` (what is still missing).
5. `reference/screenshots/`.

Never invent facts, links or copy. Ask Mehdi when something is unclear.

## Rules that must not be broken

From the owner. They apply to every page, file, email and description, including `llms.txt` and structured data.

1. Do not mention Spotlight, Spotlight Capital or any other venture of the host.
2. Do not promise a publishing rhythm. No "weekly", "every week", "monthly" or similar.
3. Do not describe what the show will become. Nothing about future films, funds, events or a roadmap.
4. Do not show an essay, an episode or the Frontier Test tool as already published until it really is.
5. Do not name the companies the host founded. The bio in `docs/copy.md` (replaced by Mehdi on 2 Dec 2026) is final.
6. Do not draw or redraw platform logos (YouTube, Spotify, Apple Podcasts, X, LinkedIn, Instagram). Use the labelled text pills.
7. No em dashes anywhere in the copy. Use commas, colons or full stops.
8. Text in `[square brackets]` is a placeholder. Never replace one with an invented value.
9. Do not add sections, stock photos, icons, emoji, gradients, particles, parallax or any effect that is not in the design.

## Owner decisions that changed the original brief

| Decision | Where |
|---|---|
| Hero crossing: the world swallows the hero text and reveals "What we cover" inside it | `docs/change-hero-crossing.md`, `Hero.astro`, `hero.css`, `motion.js` |
| Host portrait 144×180 (corner 72 px), tight crop on the face | `host.css`, `public/host/` |
| Host section on the newsletter's two-column grid; bio at Body size (17 to 21 px), max 640 px (2 Dec 2026) | `Host.astro`, `host.css` |
| Footer bottom padding 24 to 40 px | `footer.css` |
| No publisher line: footer reads "© {year} Life at the Frontier." | `Footer.astro` |
| Contact email `hello@lifeatthefrontier.com` | `site.ts` |
| Legal pages written in full (lawyer review still recommended) | `src/pages/privacy.astro`, `terms.astro`, `editorial-standards.astro` |
| AI crawlers and AI training allowed; synthetic voices and likenesses still banned | `public/robots.txt`, `terms.astro` |
| Main address is `www` (Vercel redirects the bare domain to it) | `site.ts` `url`, `astro.config.mjs` `site` |
| Favicon and app icons: ink symbol and tangerine dot on ivory | `public/favicon.*`, `public/icon-*`, `public/apple-touch-icon.png` |
| Newsletter on Kit; analytics with Vercel Web Analytics (cookieless) | `newsletter.js`, `Base.astro`, `privacy.astro` |
| Vercel project stays in the LifeShield AI team | Vercel |
| New host bio (2 Dec 2026): entrepreneur and former investment banker; no banks or companies named | `site.ts`, `docs/copy.md` |
| New footer line (2 Dec 2026): "Exploring the businesses turning scientific and technological breakthroughs into reality, and the lives of the people building them." Editorial standards intro matches | `site.ts`, `editorial-standards.astro`, `docs/copy.md` |
| Default kept for open item 8 ("The LATF lens") | `docs/open-items.md` |

## How the site is built

- **Astro** 7, static output, `build.format: 'file'`, all CSS inlined. No UI framework, no Tailwind, no animation library.
- **All copy and links** live in `src/content/site.ts`. Change words, links, social profiles, SEO topics and sitemap dates there.
- **Layout:** `src/layouts/Base.astro` holds the head (meta, Open Graph, fonts, favicons), the schema.org JSON-LD graph (WebSite, Organization, Person, WebPage), the skip link and the analytics script.
- **Sections:** `src/components/` (Hero, Frontiers, Lens, FrontierTest, Host, Newsletter, Footer, LegalPage). Styles: `src/styles/`, one file per section plus `tokens.css` and `base.css`.
- **Motion:** `src/scripts/motion.js` is inlined at the end of `<body>` (via `?raw` in `index.astro`) so hidden starting states and the pin decision are set before first paint. Nothing is hidden by CSS alone; a 1500 ms safety net reveals everything. Respect reduced motion.
- **Newsletter:** `src/scripts/newsletter.js` posts `email_address` (form-encoded) to Kit form `10243326`. `PUBLIC_NEWSLETTER_ENDPOINT` overrides it. It never reports success unless Kit returns `status: success`.
- **Generated files:** `src/pages/sitemap.xml.ts` and `src/pages/llms.txt.ts` read from `site.ts`. Add every new indexable page to `site.seo.pages`.
- **Analytics:** `/_vercel/insights/script.js`, included only in production builds on Vercel (`process.env.VERCEL`).
- **Vercel config:** `vercel.json` (clean URLs, no trailing slash, security headers, font caching).
- **Fonts:** self-hosted in `public/fonts/` (Instrument Sans 400 to 700, JetBrains Mono 500); 600 and 700 preloaded.
- `/confirmed` and the 404 page are `noindex` and stay out of the sitemap.

## Live services: do not break

- **DNS is at GoDaddy.** The full record list is in `PROJECT-SUMMARY.md`. Never change the `www` CNAME or the `@` A record (website), the MX, SPF or `google._domainkey` records (email), the three Kit CNAMEs, or either `google-site-verification` record.
- **Keep exactly one `_dmarc` record** (`p=quarantine`). Do not add Kit's suggested `p=none` record.
- **Kit:** never use Kit's "custom domain" feature for `www` or the root domain; it would take the site off Vercel. The Kit sending domain is `lifeatthefrontier.com`. After confirming, Kit redirects to `https://www.lifeatthefrontier.com/confirmed`.
- **Email:** Google Workspace user `mehdi@lifeatthefrontier.com`, with `hello@` as an alias.
- **Search Console:** domain property verified; sitemap `https://www.lifeatthefrontier.com/sitemap.xml` submitted.

## Making a change

1. Follow `docs/rulebook.md` (its checklist is in section 13). Edit, then `npm run build`. The build must finish with no errors.
2. Check with `npx astro preview`: the affected pages at desktop and phone width, reduced motion, and JavaScript off if motion or the hero changed.
3. Check the copy rules on the output: no em dashes, no rhythm words, no venture names, no invented placeholders.
4. After big changes, run Lighthouse (all four categories at 95 or more) and axe (no violations).
5. Commit with a clear message and push to `main`: that is the production deploy. Then confirm the change on the live site.

Commands: `npm install`, `npm run dev`, `npm run build`, `npx astro preview`.

**Cloud sessions:** the "Life at the Frontier" Claude environment allows these hosts: `www.lifeatthefrontier.com`, `lifeatthefrontier.com`, `dns.google` (checking DNS records), `app.kit.com`, `life-at-the-frontier.kit.com`, `api.vercel.com`, `vercel.com`. Kit's security blocks automated sign-ups, so Mehdi tests real sign-ups himself.

## Quality bar

- Matches the design at 1440×900, 1920×1080, 1366×640, 820×1180 and 390×844; no horizontal scrolling from 320 px.
- WCAG 2.2 AA: landmarks, one `h1`, skip link, visible focus, 44 px touch targets, the contrast rules in the design spec, decorative elements `aria-hidden`.
- Complete and readable with reduced motion and with JavaScript off.
- Lighthouse mobile 95 or more in every category (currently 100 in all four); site JavaScript under 15 KB; no layout shift.
- No cookies; the only tracking is the cookieless Vercel Web Analytics described in the privacy policy.

## When the first episode is published

- Add the Spotify and Apple Podcasts links to `site.footer.follow.platforms`.
- With the RSS feed address, add a `PodcastSeries` node to the JSON-LD in `Base.astro`.
- Build episode pages (transcript, guest, sources) and add each one to `site.seo.pages`. Rule 4 then allows showing episodes as published.
