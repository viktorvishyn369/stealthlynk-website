# StealthLynk LLC Website

Company site for StealthLynk LLC — full software showcase at `/` plus the
**StealthLynk Sourcing** B2B trade branch at `/sourcing/`.

## Structure

```
├── index.html                     # Root — full software showcase (all products)
├── apps/index.html                # Same showcase under /apps/ (canonical → /)
├── blipp/                         # Blipp Solana dApp Store redirect (frozen — do not move)
├── legal/index.html               # Terms of Use · Privacy Notice · Trade Terms (#terms/#privacy/#trade)
├── images/                        # Site assets (background, product logos)
└── sourcing/
    ├── index.html                 # StealthLynk Sourcing landing (light B2B design)
    ├── assets/
    │   ├── sourcing.css           # Shared design system for all sourcing pages
    │   └── img/                   # Representative imagery + IMAGE-CREDITS.md
    ├── quote/index.html           # RFQ form — composes email via mailto today;
    │                              #   swap RFQ_EMAIL const or POST to a real
    │                              #   endpoint when a dedicated inbox/backend exists
    └── products/
        ├── index.html             # Catalog — add new product cards here
        ├── winter-car-detailing-kit/index.html
        └── pet-travel-cleanup-kit/index.html
```

## Adding a product

1. Copy a product directory, e.g. `sourcing/products/winter-car-detailing-kit/`,
   to `sourcing/products/<new-slug>/`.
2. Edit the copy, specs, tiers and component tiles.
3. Drop real supplier/sample photos into `sourcing/assets/img/` and swap the
   `.tile` icon blocks for `<img>` elements; update `IMAGE-CREDITS.md`.
4. Add a `.prod` card in `sourcing/products/index.html` and `sourcing/index.html`.

## SEO / crawlers

- `robots.txt` (allow all) + `sitemap.xml` (every public page, `lastmod` — bump when content changes)
- Every page: unique `<title>` + description, absolute `canonical` URL, Open Graph + Twitter card meta, `theme-color`
- JSON-LD structured data: Organization + WebSite (hub), Organization division (sourcing), Product (product pages), ItemList (catalog), BreadcrumbList (subpages)
- Canonical/og/sitemap URLs are absolute `https://stealthlynk.io/...` — if a branch moves to `sourcing.stealthlynk.io`, update its canonicals, og:urls and sitemap entries
- After deploy: submit `sitemap.xml` in Google Search Console + Bing Webmaster Tools — meta alone doesn't get a new site indexed fast. Bing's index also feeds DuckDuckGo/Yahoo/Ecosia/Brave
- China/other engines: `renderer` + `applicable-device` meta included; Baiduspider/YandexSlurp covered by `robots.txt` + `sitemap.xml`. Optional account-side: Baidu Ziyuan (ziyuan.baidu.com — needs verification, ranks mostly Chinese-language content), Yandex Webmaster, Naver Search Advisor — only worth it if targeting those markets
- Do NOT add fake prices, ratings or reviews to Product JSON-LD — spam-policy violation

## Legal pages

`/legal/` holds three dated, versioned documents (Terms of Use, Privacy Notice,
Trade Terms & Conditions). They are deliberately static — never source legal
text from a live remote feed. When regulations or the business change, edit the
clause, bump the version/date, and redeploy. Footer links site-wide point at
`https://stealthlynk.io/legal/#terms|#privacy|#trade`.

## Subdomain-ready

The `sourcing/` branch is a portable document root — all its internal links are
relative. To serve `sourcing.stealthlynk.io`, point the subdomain's docroot at
`sourcing/` and fix its canonical/og URLs.

## Backup — restore the hub layout

The previous design (minimal hub visit card at `/` with two routing cards,
software showcase at `/apps/`) is preserved as git tag **`hub-design`** in both
this repo and the `Server` repo (`server/public/`). To bring it back:

```bash
git checkout hub-design -- index.html
# then sync to Server/server/public/ and deploy as below
```

## Deployment

This website is served from the StealthCloud server at the root path (`/`).

Copy the contents to the server's `public` directory:

```bash
scp -r * user@server:/opt/photolynk/public/
```

## Design

- Hub + Apps: black/grey professional scheme, parallax background
- Sourcing: light slate/blue B2B scheme (`sourcing/assets/sourcing.css`)
- No logins, registrations, or data collection
- Mobile responsive

## Company

StealthLynk LLC  
Wyoming, USA
