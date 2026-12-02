# Life at the Frontier: everything done so far

The complete, current record of the Life at the Frontier (LATF) website and everything set up around it: brand, accounts, website, email, newsletter, search, social and analytics.

**Last updated:** 2 December 2026
**Live site:** https://www.lifeatthefrontier.com
**Code:** https://github.com/mehdinayebi/lifeatthefrontier (branch `main`)

---

## 1. At a glance

| Area | Status |
|---|---|
| Website (home, legal pages, 404, confirmation page) | ✅ Live |
| Domain `lifeatthefrontier.com` connected, main address `www` | ✅ Live |
| Email `hello@lifeatthefrontier.com` (Google Workspace) | ✅ Sending and receiving, fully authenticated |
| Newsletter "The Frontier Brief" (Kit) | ✅ Live, tested end to end |
| Google Search Console | ✅ Verified, sitemap submitted, homepage indexed |
| Search and AI visibility (structured data, sitemap, `llms.txt`) | ✅ Live |
| Social profiles: YouTube, X, LinkedIn, Instagram | ✅ Linked both ways |
| Visitor analytics (Vercel, cookieless) | ✅ Live |
| Spotify, Apple Podcasts, RSS feed, episode pages | ⏳ Waiting for the first episode |
| First newsletter template | ⏳ With the first issue |
| Lawyer review, trademark | ⏳ Open |

---

## 2. The brand

| Item | Value |
|---|---|
| Name | Life at the Frontier (short: LATF). Always "at the" in lower case |
| Host | Mehdi Nayebi |
| Line | A podcast from the frontiers of science and technology, with the people who spend their lives there. |
| Newsletter | The Frontier Brief |
| Colours | Ink blue `#1C3D7A` · Tangerine `#F26A1B` · Ivory `#FFF8EC` |
| Fonts | Instrument Sans (all text), JetBrains Mono (labels). In emails: Arial |
| Logo | The "world" (a quarter disc) with the tangerine dot on its edge |
| Logo files | `public/logo/` (SVG, all versions) · `brand-exports/kit-email-logo-1200.png` (wide, for emails) · `brand-exports/latf-avatar-512.png` (square, for profile pictures) |
| Favicon | Ink world and tangerine dot on ivory |

**The six frontiers:** Intelligent machines · Energy · Human health · Materials and manufacturing · Beyond Earth · The information frontier.
**The Frontier Test:** What's possible? · What actually works? · What will change? · What does it mean for you?
**The LATF lens:** scientific breakthrough → technical validation → commercial adoption → real-world transformation.

**The owner's nine rules** (apply to everything published):
1. No mention of Spotlight, Spotlight Capital or any other venture of the host.
2. No publishing rhythm ("weekly", "monthly" and so on).
3. Nothing about what the show will become (films, funds, events, roadmap).
4. Nothing shown as published (episodes, essays, the Frontier Test tool) until it is.
5. The companies the host founded are not named; the bio is final.
6. No drawn platform logos; text buttons only.
7. No em dashes.
8. Placeholders in [square brackets] are never filled with invented values.
9. No extra sections, stock photos, icons, emoji, gradients or effects beyond the design.

---

## 3. Accounts and services

| Service | Account / place | Used for |
|---|---|---|
| GoDaddy | Owner's account | Domain registration and DNS for `lifeatthefrontier.com` |
| GitHub | `mehdinayebi/lifeatthefrontier` | The website's code, separate from LifeShield |
| Vercel | Project `lifeatthefrontier`, in the LifeShield AI team (owner's choice) | Hosting; every push to `main` goes live; Web Analytics |
| Google Workspace | `mehdi@lifeatthefrontier.com`, alias `hello@` | Email |
| Kit | Business "Life at the Frontier", free plan | Newsletter |
| Google Search Console | Domain property `lifeatthefrontier.com` | Google indexing and search data |
| YouTube | https://www.youtube.com/@LifeattheFrontier | Channel |
| X | https://x.com/lifeatfrontier | Profile |
| LinkedIn | https://www.linkedin.com/company/lifeatthefrontier/ | Company page |
| Instagram | https://www.instagram.com/lifeatfrontier/ | Profile |
| Claude Code | Cloud environment "Life at the Frontier" | Building and maintaining the site |

Bing Webmaster Tools: skipped (owner's choice).

---

## 4. Timeline

| Date | What happened |
|---|---|
| 24 Nov 2026 | Site built from the design pack; own GitHub repository created; deployed on Vercel; domain pointed from GoDaddy; Search Console verified; sitemap submitted |
| 25 Nov 2026 | Host portrait; legal pages written; hero crossing reworked; search and AI visibility; X and Instagram linked; Google Workspace email with DKIM; Kit newsletter connected, sending domain verified, confirmation email branded, `/confirmed` page; new favicon; YouTube linked |
| 26 Nov 2026 | LinkedIn linked |
| 2 Dec 2026 | New host bio, set at body size; new footer line; design rulebook written; Vercel Web Analytics added; Kit billing checked; social profiles link back to the site; Editorial standards submitted for indexing; iPhone check done; documentation brought up to date |

---

## 5. The website

### Pages

| Page | Address | Notes |
|---|---|---|
| Home | `/` | Hero, the frontiers, the LATF lens, the Frontier Test, the host, the newsletter, the footer |
| Privacy | `/privacy` | Matches what the site really does: no cookies, cookieless analytics, Kit, Google Workspace, Vercel |
| Terms | `/terms` | Not financial, medical or legal advice; guests speak for themselves; content use; no synthetic voices or likenesses |
| Editorial standards | `/editorial-standards` | Evidence first, independence, disclosure of interests, guests, AI use, corrections |
| You're confirmed | `/confirmed` | After confirming a newsletter subscription (hidden from search) |
| Not found | any wrong address | "This page is beyond the frontier." (hidden from search) |

### Footer

Logo and line · Explore (the four sections) · Contact (`hello@lifeatthefrontier.com`, "Partner with us" opens an email with the subject "Partnership") · Follow and listen (YouTube, X, LinkedIn, Instagram) · "© 2026 Life at the Frontier." · Privacy, Terms, Editorial standards.

### Motion

1. **Crossing the frontier:** scrolling, the blue world grows from the corner and swallows the hero text; "What we cover" rises inside it (reworked per `docs/change-hero-crossing.md`).
2. **The title lands** on load.
3. **The dot follows the cursor** along the world's edge (computers only).
4. **The list arrives:** each frontier's line draws in; orange line on hover.
5. **The lens draws itself**, stage by stage.
6. **Horizons** between sections rise on a shallow arc.

With reduced motion, or with JavaScript off, the page is complete and static.

### How it is built

- Astro (static site), plain CSS, one small vanilla JavaScript motion script. Fonts self-hosted.
- All words and links in one file: `src/content/site.ts`.
- Newsletter form sends addresses to Kit from the site's own design (`src/scripts/newsletter.js`).
- Security headers and clean addresses in `vercel.json`.

### Quality, as tested

- Lighthouse **100** in Performance, Accessibility, Best Practices and SEO, on mobile and desktop; zero layout shift.
- Accessibility check (axe): no issues on any page.
- Matches the design at 1440×900, 1920×1080, 1366×640, 820×1180 and 390×844; no sideways scrolling from 320 px wide.
- About 8 KB of the site's own JavaScript plus Vercel's 4.5 KB analytics script.
- Checked in Chrome and on iPhone.

### Owner decisions that changed the original design

- Hero crossing reworked (text swallowed, next section revealed).
- Host photo added, tighter on the face, frame enlarged to 144×180.
- Less space under the footer's last line; "Published by [Company name], [City]" removed.
- New favicon (ink on ivory).
- Legal pages written in full.
- Terms allow AI training (for AI visibility); synthetic voices and likenesses still banned.
- Main address is `www.lifeatthefrontier.com`.
- New host bio written by Mehdi (2 Dec 2026); no banks or companies named. Shown at the standard body size (21 px desktop, 17 px mobile), in the right-hand column aligned with the newsletter form.
- New footer line (2 Dec 2026): "Exploring the businesses turning scientific and technological breakthroughs into reality, and the lives of the people building them."
- Default kept: the label "The LATF lens".

---

## 6. Domain and DNS (GoDaddy)

`lifeatthefrontier.com` redirects (308) to `https://www.lifeatthefrontier.com`.

| Type | Name | Points to | Purpose |
|---|---|---|---|
| A | `@` | `216.150.1.1` | Website (Vercel) |
| CNAME | `www` | `c72b97bba79e82b6.vercel-dns-016.com` | Website (Vercel) |
| MX | `@` | `smtp.google.com` (priority 1) | Incoming email |
| TXT | `@` | `v=spf1 include:dc-bdaca08905._spfm.lifeatthefrontier.com ~all` | Who may send email (includes Google) |
| TXT | `dc-bdaca08905._spfm` | `v=spf1 include:_spf.google.com ~all` | GoDaddy-managed part of the line above |
| TXT | `google._domainkey` | Google DKIM key | Signs email from Google Workspace |
| CNAME | `ckespa` | `spf.dm-ed5c35b1a3d8ff7c.sg4.convertkit.com` | Kit sending domain |
| CNAME | `cka._domainkey` | `dkim.dm-7ef20263e20e4209.sg4.convertkit.com` | Kit signature |
| CNAME | `cka2._domainkey` | `dkim2.dm-dfbe3d529644267c.sg4.convertkit.com` | Kit signature |
| TXT | `_dmarc` | `v=DMARC1; p=quarantine; adkim=r; aspf=r; rua=…` | Anti-spoofing. **Keep exactly one** |
| TXT | `@` (two) | `google-site-verification=…` | Search Console and Workspace ownership. **Keep both** |
| CNAME | `_domainconnect` | GoDaddy | GoDaddy's own |

**Never:** change the `www` or `@` website records; add a second `_dmarc` record; use Kit's "custom domain" feature for the site's address.

---

## 7. Email (Google Workspace)

- User `mehdi@lifeatthefrontier.com`; **`hello@lifeatthefrontier.com`** is an alias of it and the public contact address.
- Replies can be sent as `hello@` (Gmail → Settings → Accounts → Send mail as).
- SPF, DKIM and DMARC in place, so mail from the domain reaches inboxes.

---

## 8. Newsletter: The Frontier Brief (Kit)

| Setting | Value |
|---|---|
| Form | "Website", ID `10243326` (the site keeps its own design) |
| Opt-in | Double opt-in: subscribers confirm by email |
| Sender | Life at the Frontier `<hello@lifeatthefrontier.com>` (default; personal Gmail removed) |
| Sending domain | `lifeatthefrontier.com`, verified |
| Confirmation email | Subject "Confirm your subscription to The Frontier Brief"; logo, blue text, orange button, signed "Mehdi Nayebi, Life at the Frontier" |
| After confirming | Redirect to `https://www.lifeatthefrontier.com/confirmed` |
| Email footer | Unsubscribe, update profile, the owner's New York mailing address |
| Brand settings | Colours `#1C3D7A`, `#F26A1B`, `#FFF8EC`; font Arial; favicon |
| Kit newsletter site | Not set up (nothing public on `life-at-the-frontier.kit.com`) |
| Plan | Free; trial checked so nothing is charged |

Tested end to end: sign-up on the site, "You're in. Check your inbox to confirm.", email in the inbox (not spam), confirm, branded confirmation page.

---

## 9. Search and AI visibility

- **One main address** (`www`) in canonical tags, share previews, sitemap and structured data.
- **Structured data** (schema.org) on every page: the website, the show (topics, logo, email, editorial standards, the four social profiles), the host and each page.
- **`/sitemap.xml`** with Home, Editorial standards, Privacy and Terms.
- **`/robots.txt`**: all search engines and AI assistants welcome.
- **`/llms.txt`**: a plain-text briefing for AI assistants, generated from the site's own words.
- **Share previews:** title, description and a 1200×630 image for links on social media and messaging apps.
- **Google Search Console:** verified; sitemap read; homepage indexed; Editorial standards submitted. Privacy, Terms and Editorial standards should be indexed within a few weeks. The two "Page with redirect" entries (the bare domain and `http://`) are correct.

---

## 10. Social profiles

YouTube, X, LinkedIn and Instagram are in the footer and the structured data, and each profile links back to `https://www.lifeatthefrontier.com` with the square logo. The YouTube channel lists the site, X, Instagram and LinkedIn, and `hello@` as contact.

---

## 11. Analytics

**Vercel Web Analytics** (Vercel → project → Analytics): visitors, page views, top pages, referrers, countries, devices. No cookies, no cross-site tracking, no cookie banner. Disclosed in the privacy policy.

---

## 12. Documents in the repository

| File | What it is |
|---|---|
| `PROJECT-SUMMARY.md` | This document |
| `docs/rulebook.md` | The design rulebook: logo, colour, type scale, spacing, desktop and mobile layout, components, motion, writing, email and social |
| `CLAUDE.md` | Working guide for future changes: rules, decisions, architecture, what not to break, how to ship |
| `docs/open-items.md` | What is still open, and what was supplied or decided |
| `docs/design-spec.md`, `docs/motion-spec.md`, `docs/copy.md` | The original approved design, motion and copy |
| `docs/change-hero-crossing.md` | The hero change request (supersedes motion effect 1) |
| `reference/` | The original working design page and screenshots |

**Making a change:** edit (words and links are in `src/content/site.ts`), build, check, push to `main`. Vercel publishes within a minute.

---

## 13. Still to do (the only open items)

**When the first episode is published**

1. **Spotify and Apple Podcasts links and the RSS feed address:** added to the footer, and the site marked as a podcast for Google.
2. **Episode pages:** one page per episode with transcript, guest, sources and chapters; the main driver of search and AI traffic over time.
3. **First newsletter:** set up Kit's email template with the logo and brand colours.

**Any time**

4. **Lawyer review** of the privacy policy and terms.
5. **Trademark search and registration** for the name and logo. Once registered, a logo certificate (VMC) can show the logo next to emails in inboxes (BIMI); the domain's email settings are already strict enough for it.
