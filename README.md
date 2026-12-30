# The Crafty Cookie — unofficial website concept (sugar-poster edition)

**Unofficial design concept. Not affiliated with The Crafty Cookie.**

A single-file, static website concept for The Crafty Cookie — the home bakery in
Mount Nebo, West Virginia (https://bakesy.shop/b/the-crafty-cookie).
Ordering, deposits and availability stay on the bakery's own Bakesy storefront;
every order button on this site links straight to those existing Bakesy pages.

**Original idea:** *The Rush Clock* — a pickup-Friday countdown built from the shop's own
rule that pickups are Fridays and orders under 2 weeks out add a $10 rush fee.

## Live demo

- https://htmlpreview.github.io/?https://github.com/baobao9-dev/the-crafty-cookie-concept/blob/main/index.html
- https://baobao9-dev.github.io/the-crafty-cookie-concept/

## Files in this ZIP

```
README.md                 this file
NOTES.md                  sources, design decisions, MUST-HAVES checklist, permissions, open questions
SOURCES.md                every image's file name, product and direct source URL
site/index.html           the complete site (exactly what is hosted) — open in any browser
site/assets/logo.webp     the bakery's logo
site/assets/hero.webp     storefront banner photo
site/assets/products/     49 product photos (WebP, already embedded in index.html)
site/assets/gallery/      39 gallery photos (WebP, already embedded in index.html)
build.py                  regenerates site/index.html from the files below (stdlib only)
template.html             HTML markup + CSS + JavaScript for the site
catalog.json              all 49 menu items: category, name, price, image key
reviews.json              the review quotes shown on the site (from Bakesy's reviews page)
flavors.json              cake flavors / icings / cookie flavors (from Bakesy's Offerings page)
```

## How it is built

- Plain HTML + CSS + vanilla JavaScript. No frameworks, no build step needed to view.
- `site/index.html` is self-contained: every photo is embedded as a WebP data URI, so the
  page opens with no external requests except optional Google Fonts (Archivo Black,
  Space Grotesk, Caveat — falls back to system stacks offline).
- Demo rules: `<meta name="robots" content="noindex, nofollow">`, a visible
  "Unofficial design concept. Not affiliated with The Crafty Cookie." strip at the top and in
  the footer, no cookies, no analytics, no forms, no visitor data.
- Responsive: phone (390 px), tablet and desktop (1920 px).
- Accessible: semantic landmarks, keyboard-operable tabs and filter, native `<details>` FAQ,
  focus-visible rings, alt text, lightbox with Escape / arrows / close, `prefers-reduced-motion`.

## Regenerating (optional)

```
python3 build.py     # writes site/index.html
```

## Disclaimer

This is an independent, unofficial design proposal for The Crafty Cookie (Mount Nebo, WV).
Not affiliated with or endorsed by the bakery. All product photos, logo and brand content
belong to The Crafty Cookie and are used here for demonstration only. No visitor data is collected.
