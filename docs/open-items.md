# Open items

Things the site needs that Mehdi has not supplied or confirmed. Build around them with visible placeholders. Do not invent any of them. List whatever is still open in your final report.

## Needed before launch

| # | Item | Where it appears | Until then |
|---|---|---|---|
| 1 | ~~Contact email address~~ Supplied: hello@lifeatthefrontier.com | Footer, "Partner with us" link, legal pages | Live. The domain still needs an inbox or forwarding to receive mail |
| 2 | ~~Publishing company name and city~~ Not needed (owner's decision) | Footer legal line | Line now reads "© year Life at the Frontier." |
| 3 | ~~Newsletter provider~~ Kit, form 10243326, sending domain verified | Newsletter form | Connected in `src/scripts/newsletter.js`; after confirming, Kit redirects to `/confirmed` |
| 4 | Addresses for each platform the show will really be on. **Supplied:** YouTube (youtube.com/@LifeattheFrontier), X (x.com/lifeatfrontier), Instagram (instagram.com/lifeatfrontier), LinkedIn (linkedin.com/company/lifeatthefrontier). Still open: Spotify, Apple Podcasts | Footer pills | Leave out any pill without a real address. Do not link to a platform home page |
| 5 | ~~Privacy policy, terms and editorial standards text~~ Drafted 25 Nov 2026 | Three legal pages | Name the newsletter provider in the privacy policy once chosen. A lawyer's review is recommended |
| 6 | ~~Portrait photograph of the host~~ Supplied | Host section | Now in `public/host/`, cropped to the 96×120 px frame |

## To confirm with Mehdi

| # | Question | Default in the build |
|---|---|---|
| 7 | Is "independent" the right word in the footer line? | Keep as written |
| 8 | Keep the label "The LATF lens", or use "The Frontier lens" so first-time visitors are not faced with an acronym? | Keep "The LATF lens" |
| 9 | The bio names Deutsche Bank and Bank of America. Is that acceptable to him? | Keep as written |
| 10 | ~~Analytics~~ Confirmed 2 Dec 2026: Vercel Web Analytics (cookieless, no banner) | Every page, production builds on Vercel only | Enable it in the Vercel project's Analytics tab |
| 11 | Hosting account and connection of the domain `lifeatthefrontier.com` | Build for any static host |
| 12 | Podcast feed address, once one exists. It enables podcast structured data (JSON-LD `PodcastSeries`) and "listen" links. | Leave out |

## Not done yet, outside the website

- A trademark search for the name and the logo has not been carried out.
- There are no licensed photographs. If photographs are added later (for example one per frontier), they must be licensed, and the design would need a new pass.
