# Life at the Frontier: design rulebook

The foundational rules for how Life at the Frontier looks, moves and reads, on desktop and on mobile. Every page, email, social profile and future feature follows them.

**Status:** current as of 2 December 2026. Values are measured from the live site.
**Desktop** values are at 1440 px wide; **mobile** at 390 px wide. Most sizes scale smoothly between the two (the formula is given).
**Authority:** Mehdi's decisions first, then this rulebook, then the original pack in `reference/` and `docs/`. Anything marked *(new, 2 Dec 2026)* was set when this rulebook was written.

---

## 1. Principles

1. **Two shapes make the whole brand:** the world (a quarter disc rising from the bottom-left corner) and the dot on its edge. Everything else (arcs, the lens curve, the pills) echoes them.
2. **Restraint:** three colours, two typefaces, no decoration that does not carry meaning.
3. **Evidence over hype:** the design is calm and legible so the ideas lead.
4. **Motion shows a frontier:** an edge that advances, a line that draws, a horizon that rises. Nothing moves for its own sake.
5. **Works for everyone:** complete without motion, without JavaScript, on any screen from 320 px wide, at WCAG 2.2 AA.

---

## 2. Logo

| Version | Use | Files (`public/logo/`) |
|---|---|---|
| Primary (stacked) | Large brand moments, documents | `latf-primary-*.svg` |
| One-line | Headers, footers, emails | `latf-one-line-*.svg` · `brand-exports/kit-email-logo-1200.png` |
| Symbol | Favicon, app icons, avatars | `latf-symbol-*.svg` · `brand-exports/latf-avatar-512.png` |

| Colourway | On |
|---|---|
| `colour` (ink world, tangerine dot) | Ivory or white |
| `colour-reversed` (ivory world, tangerine dot) | Ink |
| `ink` / `ivory` (one colour) | Where colour is not possible |

**Rules**
- Use the supplied files. Never redraw, recolour, stretch, rotate, outline or add shadows.
- The dot always sits on the world's edge, with its knockout ring in the background colour.
- Smallest sizes: symbol 16 px (favicon); one-line logo no smaller than the footer version (28 px symbol, 19 px name).
- Avatars and favicons: ink world and tangerine dot on ivory (owner's choice, 25 Nov 2026).

---

## 3. Colour

| Token | Hex | Role |
|---|---|---|
| Ink | `#1C3D7A` | Dark ground, text on ivory, the world |
| Ivory | `#FFF8EC` | Light ground, text on ink |
| Tangerine | `#F26A1B` | The dot, heading full stops, buttons, numerals, the lens curve, label dots, hover lines, focus rings |

**Derived tints** (ivory over ink only): 24% hairlines · 50% question rules and pill borders · 78% field placeholder · 80% secondary text and footer labels · 90% question descriptions.

**Contrast rules**

| Pair | Ratio | Allowed for |
|---|---|---|
| Ink on ivory, ivory on ink | 9.96:1 | Any text |
| Ink on tangerine | 3.43:1 | Bold text 19 px or larger only (buttons, number discs) |
| Tangerine on ink | 3.43:1 | Graphics and bold text 19 px or larger only |
| Tangerine on ivory | 2.90:1 | Decoration only (full stops, the dot, the curve). Never text |

**Section sequence:** hero ivory → frontiers ink → lens ivory → Frontier Test ink → host ivory → newsletter and footer ink. The page background behind everything is ink.

**Never:** new colours, other shades of blue or orange, gradients, pure black text, white text on tangerine.

---

## 4. Typography

**Typefaces:** Instrument Sans (400, 500, 600, 700) for everything; JetBrains Mono 500 for labels only. Self-hosted. Fallbacks: Helvetica Neue, Arial. Emails use **Arial**.

### Type scale

| Style | Desktop | Mobile | Formula | Weight | Line height | Letter spacing |
|---|---|---|---|---|---|---|
| Hero title | 130 px | 62 px | 9u desktop, 16u mobile | 700 | 0.92 | -0.045em |
| Hero line | 33 px | 21 px | 2.3u desktop, clamp(20, 5.4u, 28) mobile | 600 | 1.2 | -0.02em |
| Section heading (h2) | 92 px | 40 px | clamp(40, 6.4vw, 92) | 700 | 0.96 | -0.04em |
| Lens heading | 64 px | 34 px | clamp(34, 4.6vw, 64) | 700 | 1.0 | -0.04em |
| Frontier name | 62 px | 28 px | clamp(28, 4.4vw, 62) | 600 | 1.02 | -0.03em |
| Host name | 40 px | 28 px | clamp(28, 3vw, 40) | 700 | 1.05 | -0.03em |
| Question (h3) | 34 px | 24 px | clamp(24, 2.4vw, 34) | 700 | 1.05 | -0.03em |
| **Body** (lead, bio, legal text) | **21 px** | **17 px** | clamp(17, 1.5vw, 21) | 400 | 1.5 | 0 |
| Newsletter paragraph | 20 px | 17 px | clamp(17, 1.4vw, 21) | 500 | 1.45 | 0 |
| Frontier description | 22 px | 18 px | clamp(18, 1.55vw, 22) | 400 | 1.35 | 0 |
| Question description | 19 px | 17 px | clamp(17, 1.35vw, 20) | 400 | 1.45 | 0 |
| Section label (mono, caps) | 18 px | 15 px | clamp(15, 1.25vw, 18) | 500 | 1.2 | 0.12em |
| Lens stage label | 18 px | 14 px | clamp(14, 1.3vw, 18) | 600 | 1.2 | -0.01em |
| Button | 19 px | 19 px | fixed | 700 | 1 | 0 |
| Frontier numeral | 20 px | 20 px | fixed, tabular figures | 700 | 1 | -0.01em |
| Email field | 17 px | 17 px | fixed | 400 | | 0 |
| Footer link, footer line | 16 px | 16 px | fixed | 400 | 1.5 | 0 |
| Social pill | 15 px | 15 px | fixed | 600 | | 0 |
| Form note, legal line | 14 px | 14 px | fixed | 400 | 1.45 | 0 |
| Footer column label (mono, caps) | 13 px | 13 px | fixed | 500 | | 0.12em |

`u` is the hero unit: `min(1vw, 1.7857vh, 24px)` on desktop, `min(1vw, 5.6px)` under 1000 px.

**Rules**
- **All running text uses Body** (17 to 21 px). Nothing a visitor reads as a paragraph goes below 17 px on any screen *(new, 2 Dec 2026: the host bio had been fixed at 17 px)*.
- 13 to 16 px is only for labels, notes, the footer and the legal line.
- Headings: sentence case, one `h1` per page, no skipped levels, `text-wrap: balance`. Section headings end with a **tangerine full stop**, set as its own span.
- Paragraphs: `text-wrap: pretty`. Line length: lead 640 px max, lens paragraph 520 px, host bio 640 px (roughly 60 to 75 characters).
- Section labels: JetBrains Mono, upper case, preceded by a tangerine dot (0.62em, 0.75em gap).
- No italics, no all-caps outside labels, no underlines except links on hover and links inside paragraphs.

---

## 5. Layout and spacing

### Spacing tokens

| Token | Desktop | Mobile | Formula | Use |
|---|---|---|---|---|
| `--pad` | 58 px | 20 px | clamp(20, 4vw, 64) | Left and right page margin |
| `--sp` | 130 px | 72 px | clamp(72, 9vw, 136) | Top and bottom section padding |
| `--arc` | 101 px | 36 px | clamp(36, 7vw, 112) | Height of the horizon arcs |

### Section rhythm

Label → 20 px → heading → 24 px → lead → 40 to 72 px (clamp(40, 5vw, 72)) → content. A section followed by an arc gets extra bottom padding of half an arc. The host section is compact: 40 to 72 px top, plus 0.9 arc at the bottom.

### Breakpoints

| Width | What changes |
|---|---|
| 1000 px and wider | Desktop hero: world and dot left, text right, fixed height; the hero pins and the crossing plays over one window of scroll |
| Under 1000 px | Mobile hero: text first, world in a band below; hero not pinned; the dot stays at 45° |
| Under 900 px | Frontier rows stack: numeral, then name with the description beneath |
| Any width | Lens, questions, newsletter and footer grids use `auto-fit` columns and fold on their own |

### Desktop and mobile, section by section

| Section | Desktop | Mobile |
|---|---|---|
| Hero | Pinned; text at 50u from the left; dot follows the cursor | Stacked; full-width text; world band below |
| Frontiers | Three columns: numeral 56 px · name · description up to 420 px | Two columns: numeral 44 px · name with description under it |
| Lens | Two columns (min 340 px each); curve box right-aligned, max 640 px, 16:11 | One column, curve under the text |
| Frontier Test | Four blocks in a row (min 250 px each) | Two, then one per row |
| Host | Two columns on the newsletter grid (min 360 px each): portrait and name left; bio right (max 640 px), starting where the sign-up form starts *(2 Dec 2026)* | Portrait, then name, then bio |
| Newsletter | Paragraph left, form right (min 360 px each) | Stacked |
| Footer | Four columns (min 220 px each) | One column |

**Never:** horizontal scrolling at any width from 320 px.

---

## 6. Shape, line and surface

- **Fully rounded** (999 px): buttons, inputs, pills.
- **Top-right corner only:** the host portrait (72 px on the 144 × 180 frame).
- **Nothing else is rounded**, apart from the logo shapes and the question number discs.
- **Horizon arcs:** a quarter ellipse, high on the left, falling to the right, in the next section's colour, between every colour change after the hero.
- **Hairlines:** 1 px at 24% ivory on ink. Question rules: 2 px at 50%.
- **No shadows**, except the dot's knockout ring and the lens points' 5 px ivory ring.
- **No gradients, textures, particles or parallax.**

---

## 7. Components

| Component | Rules |
|---|---|
| Primary button | 56 px tall, 28 px side padding (26 in the form), tangerine with ink text, 19 px bold, fully rounded. Hover: lifts 2 px over 180 ms |
| Text link | Inherits colour, no underline. Hover: 2 px tangerine underline, 5 px offset. Links inside paragraphs are always underlined |
| Focus | 2 px solid tangerine outline, 3 px offset, on every focusable element |
| Skip link | First focusable element; hidden until focused, then an ink pill with ivory text, top left |
| Frontier row | 1 px hairline above; on hover a 2 px tangerine line draws across and the name moves 12 px right |
| Question block | 2 px rule above, 40 px tangerine disc with the number in ink, `h3`, description |
| Lens curve | One SVG path, 5 px tangerine, round caps; four 22 px tangerine points with 5 px ivory rings; labels two lines each |
| Host portrait | 144 × 180, tight head-and-shoulders crop, 2× and 3× files |
| Email field | 56 px tall, 1.5 px border in the text colour, transparent, fully rounded, 17 px, placeholder at 78% |
| Social pill | Text plus a 14 px arrow, 44 px tall, 1.5 px border at 50%; hover fills ivory with ink text. Only for platforms with a real address |
| Page template (legal, confirmation, 404) | Ivory page: one-line logo linking home, heading with tangerine full stop, body text, then the standard footer |

**Newsletter form states:** Idle · Sending ("Subscribing...", button disabled, field read-only) · Success ("You're in. Check your inbox to confirm.", replaces the form row) · Invalid ("Please enter a valid email address.", tangerine border) · Error ("That didn't work. Please try again."). Never show success unless Kit confirms it.

---

## 8. Imagery and icons

- The only photograph is the host portrait. Any new photograph must be licensed, and needs a design pass first.
- No stock photos, illustrations, icons or emoji. The one icon is the small arrow in the social pills.
- Platform logos are never drawn: platforms appear as text pills.

---

## 9. Motion

| Effect | Trigger | Key timing |
|---|---|---|
| 1. Crossing the frontier | Scroll out of the hero | The world wipes the hero text away; next section revealed (desktop pinned over one window; mobile over 0.85 hero height) |
| 2. The title lands | Page load | Lines rise 950 ms; the full stop drops in last at 800 ms |
| 3. The dot follows the visitor | Mouse over the hero (desktop only) | Eases to the cursor angle, 14° to 76°; idle drift otherwise |
| 4. The list arrives | List enters view | Lines draw 900 ms, rows rise 800 ms, 90 ms apart |
| 5. The lens draws itself | Curve enters view | 1.7 s wipe; each point lights as the line reaches it |
| 6. Horizons | Arc enters view | Rises from 20% to full height over 1.3 s |

**Easing:** `--ease: cubic-bezier(.2, .7, .2, 1)`; `--spring: cubic-bezier(.3, 1.5, .5, 1)` for the dot and full stops.

**Rules**
- Arrive once, then rest. Only the hero ripples and the dot drift loop.
- Animate only `transform`, `opacity`, `clip-path` and mask.
- Hidden starting states are applied only by the script; a 1500 ms safety net reveals everything.
- `prefers-reduced-motion`: no movement at all, everything visible. JavaScript off: everything visible.
- Hover effects only on devices that can hover. No scroll hijacking, no smooth-scroll libraries.
- No new effects without Mehdi's approval.

---

## 10. Accessibility

- WCAG 2.2 AA on every page; axe shows no violations.
- Landmarks (`main`, `footer`, `nav`), one `h1`, headings in order, skip link to the content.
- Touch targets at least 44 × 44 px, with at least 10 px between them on mobile.
- Decorative elements carry `aria-hidden="true"`: the world, ripples, dot, arcs, numerals, number discs, the curve's SVG.
- Every form field has a label; errors are linked to the field and announced.
- External links open in a new tab with `rel="noopener"`.

---

## 11. Writing

**Names:** Life at the Frontier (LATF) · The Frontier Brief · The Frontier Test · The LATF lens · Mehdi Nayebi.
**Voice:** plain, precise and curious; evidence before promises; short sentences; no hype.
**Style:** sentence case; headings end with a full stop; straight apostrophes; British spelling, as in the approved docs (colour, recognise).

**The owner's nine rules** (everything published, including emails, `llms.txt` and structured data):
1. No mention of Spotlight, Spotlight Capital or any other venture of the host.
2. No publishing rhythm ("weekly", "monthly" and so on).
3. Nothing about what the show will become.
4. Nothing shown as published until it is.
5. The host's companies are not named; the bio is the one Mehdi wrote (2 Dec 2026).
6. No drawn platform logos.
7. No em dashes.
8. Placeholders in [square brackets] are never filled with invented values.
9. No sections, photos, icons, emoji, gradients or effects beyond the design.

---

## 12. Email and social

**Emails (Kit)**
- Arial; text in ink `#1C3D7A`; buttons tangerine `#F26A1B` with ink text, fully rounded.
- Wide logo at the top, 240 px, left-aligned, linking to the site.
- Signed "Mehdi Nayebi, Life at the Frontier". Sender: Life at the Frontier `<hello@lifeatthefrontier.com>`.

**Social profiles**
- Avatar: `latf-avatar-512.png`. Website link: `https://www.lifeatthefrontier.com`. Contact: `hello@lifeatthefrontier.com`.
- Description: "A podcast from the frontiers of science and technology, with the people who spend their lives there. Hosted by Mehdi Nayebi."

---

## 13. Checklist for any change or new page

- [ ] Uses only the three colours, the two typefaces and the type scale above.
- [ ] Two-column content uses the shared grid (`auto-fit`, min 360 px, 64 px gap), so right-hand columns line up from section to section.
- [ ] Running text is Body size (17 to 21 px); nothing a visitor reads as a paragraph is below 17 px.
- [ ] Checked at 1440, 1024, 390 and 320 px wide: no horizontal scroll, layout folds as in section 5.
- [ ] Headings end with a tangerine full stop; one `h1`.
- [ ] Complete with reduced motion and with JavaScript off.
- [ ] Copy passes the nine rules (search the output for em dashes and rhythm words).
- [ ] Lighthouse 95 or more in all four categories; axe shows no violations.
- [ ] New indexable pages added to `site.seo.pages` (sitemap and `llms.txt`).
