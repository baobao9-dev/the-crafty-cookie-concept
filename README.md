# The Crafty Cookie — unofficial website concept

**Unofficial design concept. Not affiliated with The Crafty Cookie.**

A single-file, static website concept for The Crafty Cookie — the home bakery in
Mount Nebo, West Virginia (https://bakesy.shop/b/the-crafty-cookie).
Ordering, deposits and availability stay on the bakery's own Bakesy storefront;
every order button on this site links straight to those existing Bakesy pages.

## Live demo

https://baobao9-dev.github.io/the-crafty-cookie-concept/

## Files in this ZIP

```
README.md                 this file
NOTES.md                  sources used, design decisions, assets needing permission, open questions
site/index.html           the complete site (exactly what is hosted) — open in any browser
site/assets/products/     product photos (WebP, already embedded in index.html)
site/assets/gallery/      gallery photos (WebP, already embedded in index.html)
site/assets/hero.webp     hero banner photo
site/assets/logo.webp     the bakery logo
build.py                  regenerates site/index.html from the files below (standard library only)
template.html             HTML markup + CSS + JavaScript for the site
catalog.json              all 49 menu items: category, name, price, image key
reviews.json              the review quotes shown on the site (from Bakesy's reviews page)
flavors.json              cake flavors / icings / cookie flavors (from Bakesy's Offerings page)
```

## How it is built

- Plain HTML + CSS + a little vanilla JavaScript. No frameworks, no build step needed to view.
- `site/index.html` is fully self-contained: every photograph is embedded as a WebP data URI,
  so the page opens with no external requests except optional Google Fonts
  (Fraunces, Manrope, Caveat — falls back to system stacks offline).
- Demo rules: `<meta name="robots" content="noindex, nofollow">`, a visible
  "Unofficial design concept. Not affiliated with The Crafty Cookie." note at the
  top and in the footer, no cookies, no analytics, no forms, no visitor data.
- Responsive: phone (390 px), tablet and desktop (1440 px).
- Accessible: semantic landmarks, keyboard-operable filter chips, native `<details>`
  FAQ, focus-visible rings, alt text, lightbox with Escape / arrow keys / close button,
  honors `prefers-reduced-motion`.

## Regenerating (optional)

```
python3 build.py     # writes site/index.html
```

## Disclaimer

This is an independent, unofficial design proposal for The Crafty Cookie
(Mount Nebo, WV). Not affiliated with or endorsed by the bakery. All product
photos, logo and brand content belong to The Crafty Cookie and are used here for
demonstration only. No visitor data is collected.
