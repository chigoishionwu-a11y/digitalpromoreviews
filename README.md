# Digital Promo Reviews — digitalpromoreviews.com

Honest, evidence-based reviews of digital products, software and online tools.
Hosted free on **GitHub Pages** from this repository (`main` branch, root folder).

- Live site: https://digitalpromoreviews.com/
- Pages fallback: https://chigoishionwu-a11y.github.io/digitalpromoreviews/
- Repository: https://github.com/chigoishionwu-a11y/digitalpromoreviews

## Site structure

| File | Purpose |
| --- | --- |
| `index.html` | Homepage: categories, latest reviews, how we review, affiliate disclosure summary |
| `about.html` | About and review methodology, scoring criteria |
| `disclosure.html` | Affiliate disclosure |
| `privacy.html` | Privacy (no analytics/tracking at launch) |
| `review-template.html` | Template every review must follow — copy to `reviews/product-name.html` |
| `404.html` | Not-found page |
| `styles.css` | Site stylesheet |
| `sitemap.xml` | Sitemap (update when adding pages/reviews) |
| `robots.txt` | Crawler rules + sitemap location |
| `CNAME` | Custom domain for GitHub Pages (`digitalpromoreviews.com`) |

## Editorial rules

- **No fake reviews.** No invented ratings, testimonials, results or screenshots.
- Reviews are published only after genuine testing, or clearly labelled desk research with no test score.
- Every review states how it was tested, full pricing (including renewals/upsells), pros, cons, who should avoid it, and a last-checked date.
- Affiliate links are disclosed on the page before the first such link and use `rel="sponsored nofollow"`. See `disclosure.html`.
- At launch (21 December 2026) **no reviews have been published yet** — the homepage says so openly.

## Adding a review

1. Copy `review-template.html` to `reviews/product-name.html`.
2. Replace every `[BRACKETED]` placeholder with real findings; delete sections that do not apply.
3. Add the review to `index.html` (Latest reviews) and to `sitemap.xml` with the current date.
4. Commit to `main` — GitHub Pages redeploys automatically.

## DNS (Dynadot) for GitHub Pages

Domain: `digitalpromoreviews.com` (registered at Dynadot).

In Dynadot → My Domains → digitalpromoreviews.com → DNS settings, use **Dynadot DNS** and set:

| Type | Host | Value | TTL |
| --- | --- | --- | --- |
| A | (blank / @) | `185.199.108.153` | default |
| A | (blank / @) | `185.199.109.153` | default |
| A | (blank / @) | `185.199.110.153` | default |
| A | (blank / @) | `185.199.111.153` | default |
| CNAME | `www` | `chigoishionwu-a11y.github.io` | default |

Remove any conflicting A/AAAA/CNAME records for `@` and `www` (for example Dynadot parking/forwarding records). Do not remove MX/TXT records used for email, if any.

Then in GitHub → repository **Settings → Pages**: custom domain `digitalpromoreviews.com`, wait for the DNS check to pass, then tick **Enforce HTTPS** once the certificate is issued (can take up to 24 hours; usually much less).

## Notes

- Internal links use root-relative paths (`/about.html` etc.), which work on the custom domain. On the `github.io` project subpath the styling/links will not resolve — use the custom domain.
- No build step, no dependencies, no tracking scripts.

## Buyer guides (articles/)

- `articles/jvzoo-vs-warriorplus.html` — JVZoo vs WarriorPlus marketplaces compared
- `articles/how-to-spot-fake-digital-product-reviews.html` — spotting fake/thin affiliate reviews
- `articles/digital-product-upsells-and-refunds.html` — funnels, OTOs, subscriptions, guarantees
- `articles/before-you-buy-a-digital-product.html` — pre-purchase checklist for software/AI/courses

All four are original, general guides with no affiliate links, internal links between them, and disclosure notices.

## Template & cadence (adapted, original)

Homepage flow: disclosure bar → hero promise + category chips → latest reviews → category tabs → buyer guides → how we review → publishing rhythm → FAQ → disclosure footer.

Review flow (`review-template.html` v2): disclosure bar → title/meta → quick verdict box (score, best for, avoid if, front-end + full funnel price, guarantee, CTA) → contents → what it is → vendor → features vs claims → testing notes → who it suits/avoid → pros & cons → pricing & OTO table (consider/skip per upsell) → bonuses only if real → scoring → FAQ → alternatives → final verdict → updates log.

Cadence: launch watch (JVZoo/WarriorPlus calendars) → shortlist → testing window → publish review → re-check prices/terms and date updates; retire stale reviews. Quality over launch-day speed: no review before testing.

> Note: the `CNAME` file is created by GitHub when the custom domain is saved in Settings → Pages after DNS is in place; until then the site serves from the github.io address.
