# Life at the Frontier: project summary

Everything done to take the Life at the Frontier website from the design pack to a live, connected site.
Last updated: 2 December 2026.

**Live site:** https://www.lifeatthefrontier.com
**Code:** https://github.com/mehdinayebi/lifeatthefrontier (branch `main`)

---

## 1. The website

Built from the approved design pack (`reference/index.html` and `docs/`) as an Astro static site with plain CSS and a small vanilla JavaScript motion script. No frameworks, no tracking cookies.

**Pages**

| Page | Address | Notes |
|---|---|---|
| Home | `/` | Hero, the frontiers, the LATF lens, the Frontier Test, the host, the newsletter, the footer |
| Privacy | `/privacy` | Full text written to match what the site really does |
| Terms | `/terms` | Full text, including "not financial, medical or legal advice" |
| Editorial standards | `/editorial-standards` | Independence, evidence, disclosure of interests, guests, AI use, corrections |
| You're confirmed | `/confirmed` | Where Kit sends new subscribers after they confirm (hidden from search) |
| Not found | any wrong address | "This page is beyond the frontier." (hidden from search) |

**Motion:** all six effects from the motion spec, with the hero "crossing" rebuilt to the later change request (`docs/change-hero-crossing.md`): the blue world swallows the hero text and reveals "What we cover" inside it. Everything stays complete and static with reduced motion or with JavaScript switched off.

**Quality, as tested**

- Lighthouse 100 in Performance, Accessibility, Best Practices and SEO, on mobile and desktop. Zero layout shift.
- axe accessibility check: no violations on any page, desktop or phone.
- Matched against the reference at 1440×900, 1920×1080, 1366×640, 820×1180, 390×844 and 320 wide; no sideways scrolling.
- About 8 KB of the site's own JavaScript (budget 15 KB), plus Vercel's 4.5 KB analytics script.
- Tested in Chrome only from the build environment; the owner checked it on iPhone.

---

## 2. Changes the owner asked for (after the original design)

- **Hero crossing:** the text is swallowed by the world and the next section rises inside it (change request, 25 Nov 2026).
- **Host portrait:** the owner's photo, tighter on the face, in a larger 144×180 frame (the design had 96×120).
- **Footer:** less space under the last line; the "Published by [Company name], [City]" line removed (no company to name).
- **Favicon and app icons:** the blue quarter circle and orange dot on ivory (was ivory on dark blue).
- **Legal pages:** written in full instead of placeholders. Recommended: a lawyer's review.
- **Terms:** no ban on AI training (for AI visibility); the ban on synthetic voices and likenesses stays.
- **Analytics:** Vercel Web Analytics, cookieless, disclosed in the privacy policy.

---

## 3. Hosting and domain

| Part | Where | Details |
|---|---|---|
| Code | GitHub | `mehdinayebi/lifeatthefrontier`, separate from LifeShield |
| Hosting | Vercel, project `lifeatthefrontier` | Kept in the LifeShield AI Vercel team by the owner's choice. Every push to `main` goes live in under a minute |
| Domain | GoDaddy | `lifeatthefrontier.com` |
| Main address | `https://www.lifeatthefrontier.com` | `lifeatthefrontier.com` redirects to it (308) |

**DNS records at GoDaddy (do not change without checking first)**

| Type | Name | Points to | Purpose |
|---|---|---|---|
| A | `@` | `216.150.1.1` | Website (Vercel) |
| CNAME | `www` | `c72b97bba79e82b6.vercel-dns-016.com` | Website (Vercel) |
| MX | `@` | `smtp.google.com` (priority 1) | Incoming email (Google Workspace) |
| TXT | `@` | `v=spf1 include:dc-bdaca08905._spfm.lifeatthefrontier.com ~all` | Who may send email (includes Google) |
| TXT | `dc-bdaca08905._spfm` | `v=spf1 include:_spf.google.com ~all` | GoDaddy-managed part of the line above |
| TXT | `google._domainkey` | Google's DKIM key | Signs email sent from Google Workspace |
| CNAME | `ckespa` | `spf.dm-ed5c35b1a3d8ff7c.sg4.convertkit.com` | Kit sending domain |
| CNAME | `cka._domainkey` | `dkim.dm-7ef20263e20e4209.sg4.convertkit.com` | Kit signature |
| CNAME | `cka2._domainkey` | `dkim2.dm-dfbe3d529644267c.sg4.convertkit.com` | Kit signature |
| TXT | `_dmarc` | `v=DMARC1; p=quarantine; …` | Anti-spoofing policy. Keep exactly one |
| TXT | `@` (×2) | `google-site-verification=…` | Search Console and Google Workspace ownership. Keep both |
| CNAME | `_domainconnect` | GoDaddy | GoDaddy's own |

---

## 4. Email

- **Google Workspace** on `lifeatthefrontier.com`. Account: `mehdi@lifeatthefrontier.com`.
- **`hello@lifeatthefrontier.com`** is an alias of that account (the public contact address on the site).
- Sending is authenticated (SPF, DKIM, DMARC), so mail from the domain reaches inboxes.

---

## 5. Newsletter: The Frontier Brief (Kit)

- **Kit account**, business name "Life at the Frontier", on the free plan.
- **Form:** "Website", ID `10243326`. The site keeps its own design and sends addresses to Kit (`src/scripts/newsletter.js`).
- **Double opt-in:** subscribers get "Confirm your subscription to The Frontier Brief" with the logo, brand colours and the host's sign-off, then land on `/confirmed`.
- **Sender:** Life at the Frontier `<hello@lifeatthefrontier.com>`, the default. The personal Gmail sender was removed.
- **Sending domain** `lifeatthefrontier.com` verified in Kit (the three CNAME records above; the existing DMARC record kept).
- **Footer address:** the owner's own New York mailing address (replaces Kit's shared one).
- **Brand settings:** colours `#1C3D7A`, `#F26A1B`, `#FFF8EC`; email font Arial; favicon set.
- Tested end to end: sign-up on the site, email in the inbox (not spam), confirm, branded confirmation page.

---

## 6. Search and AI visibility

- One main address everywhere (www): canonical tags, Open Graph, sitemap, structured data.
- **Structured data** (schema.org) on every page: the website, the show (Organization: topics, logo, email, editorial standards, social profiles), the host (Person) and each page.
- **`/sitemap.xml`**, **`/robots.txt`** (all search engines and AI crawlers welcome) and **`/llms.txt`** (a plain-text briefing for AI assistants, generated from the site's own copy).
- Share previews: title, description and 1200×630 image for links on social media and messaging apps.
- **Google Search Console:** domain property verified, sitemap submitted, homepage indexed, indexing requested for Editorial standards. Bing Webmaster Tools skipped (owner's choice). Privacy, Terms and Editorial standards are expected to be indexed within a few weeks; the two "Page with redirect" entries (bare domain and `http://`) are correct and stay.

---

## 7. Social profiles

| Platform | Address |
|---|---|
| YouTube | https://www.youtube.com/@LifeattheFrontier |
| X | https://x.com/lifeatfrontier |
| LinkedIn | https://www.linkedin.com/company/lifeatthefrontier/ |
| Instagram | https://www.instagram.com/lifeatfrontier/ |

All four are in the footer ("Follow and listen") and in the structured data. Each profile links back to the website.

---

## 8. Analytics

**Vercel Web Analytics** (Vercel project → Analytics): visitors, page views, top pages, referrers, countries, devices. No cookies, no cross-site tracking, no banner needed. Disclosed in the privacy policy.

---

## 9. Brand files

- `public/logo/`: all logo versions as SVG (from the design pack).
- `brand-exports/kit-email-logo-1200.png`: wide logo for emails.
- `brand-exports/latf-avatar-512.png`: square logo for profile pictures and avatars.

---

## 10. Next steps (the only open items)

**When the first episode is published**

1. Send the **Spotify** and **Apple Podcasts** links and the **RSS feed** address: they go in the footer and mark the site as a podcast for Google (`PodcastSeries`).
2. **Episode pages:** one page per episode with transcript, guest, sources and chapters. This is the main source of search and AI traffic over time.
3. **First newsletter:** set up Kit's email template with the logo so every issue looks the same.

**Not tied to an episode**

4. **Lawyer review** of the privacy policy and terms.
5. **Trademark** search and registration for the name and logo. After registration, a logo certificate (VMC) can show the logo next to your emails in inboxes (BIMI); the domain's email settings are already strict enough for it.
