# The Crafty Cookie — design concept notes

**I accept section 9.**

**Unofficial design concept. Not affiliated with The Crafty Cookie.**

*(This is an improved replacement entry for TaskMarket task TSK-G2K125FK. It follows the MUST-HAVES the requester added on December 30, 2026.)*

---

## The one original idea (one sentence)

**The Rush Clock** — a pickup-Friday countdown built from The Crafty Cookie's own rule that pickups are typically Fridays and that orders placed less than two weeks ahead add a $10 rush fee: you pick your pickup Friday and the site instantly tells you whether the rush fee applies and how many days ahead you are.

---

## What was submitted

- **Public link:** https://htmlpreview.github.io/?https://github.com/baobao9-dev/the-crafty-cookie-concept/blob/main/index.html — opens the site straight from the public GitHub repository `baobao9-dev/the-crafty-cookie-concept` (branch `main`, `index.html`). No login needed.
  The same file is also set up on GitHub Pages at https://baobao9-dev.github.io/the-crafty-cookie-concept/ — the repo, file and Pages settings (branch `main`, root) are all in place; at the time this was submitted the GitHub Pages build was still queued behind a GitHub Actions incident, so the htmlpreview link above is the link that opens today.
- **Source ZIP:** `the-crafty-cookie-concept.zip` — `site/index.html` (the exact hosted file), the extracted `site/assets/` photos, the build inputs (`build.py`, `template.html`, `catalog.json`, `reviews.json`, `flavors.json`), `SOURCES.md`, `README.md` and this `NOTES.md`.
- **Notes file:** this `NOTES.md`.
- Also attached to the submission: `index.html` (single-file HTML capture of the public link, sha256 `da345e…`→ see submission record), and three preview screenshots (`preview-desktop-hero.jpg`, `preview-desktop-menu.jpg`, `preview-mobile-home.jpg`).

---

## MUST-HAVES checklist (added Dec 30, 2026)

| Must-have | How this entry meets it |
|---|---|
| **Real photos and logo — at least 5 real product photos from the Bakesy page, each source listed** | The logo, 49 real product photos, 39 real gallery photos and the storefront's banner photo are all taken from https://bakesy.shop/b/the-crafty-cookie. **Every image's file, name and direct source URL is listed one by one in `SOURCES.md`.** No AI-generated, stock or drawn food anywhere. |
| **The real cakes and cookies are the first thing a visitor sees** | The right half of the first screen is a taped-up collage of three real cake photos (buttercream flower-garden cake, cow-print first-birthday cake, gold drip cake); directly below the hero is a full-width band of the storefront's real sugar-cookie teapot banner photo. No illustration on the first screen. |
| **One original idea that only makes sense for this bakery, explained in one sentence in these notes** | *The Rush Clock* — see the sentence at the top. It exists only because this bakery sets Friday pickups, closes Saturdays and charges a $10 rush fee under two weeks (its own Bakesy wording). |
| **Not accepted: cream background + classic serif headline** | Backgrounds are hot pink, butter yellow, chocolate brown and white. Headlines are the heavy grotesque **Archivo Black** — no serif anywhere. |
| **Not accepted: illustrated cookie as the main image** | Main images are real photographs; there is no illustration. |
| **Not accepted: rows of rounded cards** | Nothing on the page is a rounded card: categories are numbered ledger lines, the menu is an old-school printed menu board with dotted price leaders, reviews are square black-outlined telegram blocks, the gallery is a border-framed photo wall. |
| **Not accepted: usual hero with text on the left and a drawing on the right** | The hero's right side is a photo collage of real cakes, not a drawing; the headline is oversized poster type with a taped "NEBO." block. |
| **Bakesy page opened through normal access; no browser check bypassed** | Opened normally in a browser (JavaScript rendered). No browser check was bypassed. |
| **If you already entered, you may replace your entry** | Replaces the earlier entry submitted 2026-12-31 07:40 CST. |
| **"I accept section 9" in the notes** | First line of this file. |

---

## 1. Sources used (all public; accessed 2026-12-30 EST / 2026-12-31 CST)

### The Crafty Cookie's own Bakesy storefront — primary source
| Page | Used for |
|---|---|
| https://bakesy.shop/b/the-crafty-cookie | Announcement banner ("I will no longer be taking orders for decorated sugar cookies — Only printed ones"), About text, "Capabilities & Pricing", "Policies", "Did you know we have Layaway?", logo, the banner photo, 5-stars / 245 ratings, "Order request" / "Availability" / "Contact" links, social links |
| /category/cakes · /category/cupcakes · /category/cookies · /category/cake-pops · /category/party-items · /category/gluten-free · /category/offerings · /category/fall-collection · /category/holliday-rolls | All 49 items: exact names, prices, photos; "Any of these can be purchased by the dozen or in a party box" |
| /gallery | Public gallery; 39 photos used in the photo wall |
| /reviews | "245 Ratings"; the 9 quoted reviews (names, titles, texts, relative dates, Verified Order) |
| /faqs | "The crafty cookie Rules" answer |
| Product pages verified live: `/products/12-in-cookie-cakes-1`, `/products/pepperoni-rolls-by-the-dozen`, `/products/xl-cupcake-cake-36`, `/products/biscoff-cookie-butter-cupcakes` | Direct product links used on those four menu lines |

**Links wired into the site (all copied from the storefront):** order request → `https://bakesy.shop/order-request/new/81d20fed-ff60-4a15-919b-476c94c9cbfc`; availability → `https://bakesy.shop/b/the-crafty-cookie`; every menu line → its matching Bakesy category page (direct product page for the 4 verified items); contact → `sms:+13046195070`; Instagram / Facebook / TikTok → the exact links in the storefront footer; gallery / reviews / FAQ → their Bakesy URLs.

### Other public sources
- **WV Living — "Best of West Virginia 2025—Regional Winners"** (wvliving.com, 2025-12-16): *Mountain Lakes → Bakery → THE CRAFTY COOKIE, Mount Nebo, @thecraftycookie72 on FB*. Used for the "Best of WV 2025" sticker and stat.
- **West Virginia Secretary of State business registry** (entity 531346, via opencorpdata.com/us-wv/531346): formed 2022-03-01, address 435 Riviera Rd, Mount Nebo, WV 26679, owner Jennifer L Holcomb. Used for the 2022 stat and the business street address (the owner's personal address was deliberately **not** used).
- **Public business listings** (bakerias.com, MapQuest, Snapchat place page): cross-checked the street address and phone (304) 619-5070. Their opening hours conflict, so hours were left out.

The business was **not** contacted.

---

## 2. Main design decisions — and why they fit this bakery

1. **A "sugar-poster" look, not a template.** The bakery's real work is maximal, joyful, pink-soaked character cake art; its storefront is bubblegum pink with a handwritten logo. The concept leans all the way into that: hot pink + butter yellow + chocolate brown + white, **Archivo Black** poster headlines, hard offset shadows, thick 3px borders, tape stickers and a rotating marquee — like a poster pasted to the bakery window.
2. **The menu is the menu board.** Instead of product cards, all 49 real items are set as an old-school printed menu: category headings, item name · dotted leader · price, with a small real photo chip beside every line. Category tabs filter the board in place; each line opens the matching Bakesy page.
3. **The Rush Clock** is the page's own idea: a real, useful planning tool made from the shop's own rush rule and Friday pickups — not a widget any bakery could paste in.
4. **Real photos behave like photos, not thumbnails.** The hero's right side is a taped, slightly rotated collage of three real cakes (sticker: "Best of WV 2025 ★ Bakery"); under the hero a full-bleed band of the real sugar-cookie teapot banner; the photo wall is 39 framed square photos with a working lightbox.
5. **Bakesy stays the engine — the site is the window.** No checkout, cart, payments, forms, database or dashboard. Every order / availability / item button points to the exact existing Bakesy page. A pink panel says so openly and explains what the independent site adds: one brand home for the story, menu, flavors, photos and reviews, while Bakesy still manages every order, deposit and date.
6. **Everything is sourced; nothing invented.** All prices, items, reviews, policies and flavor lists are quoted from the shop's Bakesy pages. Where Bakesy has no text (product descriptions), none is invented and the notes say so.
7. **Demo rules built in.** Visible "Unofficial design concept. Not affiliated with The Crafty Cookie." strip on every load (black bar above the header) and again in the footer; `<meta name="robots" content="noindex, nofollow">`; no cookies, no analytics, no forms, no third-party scripts except optional Google Fonts; phone + desktop responsive; keyboard-operable tabs, filter, lightbox (Esc / ← / →), native `<details>` FAQ, focus rings, `prefers-reduced-motion` support.
8. **One self-contained file.** `index.html` embeds every image as a WebP data URI (~2.0 MB): opens instantly anywhere, no build step, no broken paths, no CDN.

---

## 3. Assets that need the bakery's permission before commercial publication

| Asset | Owner | Note |
|---|---|---|
| Logo, storefront banner photo, 49 product photos, 39 gallery photos | The Crafty Cookie (Bakesy storefront) | Demonstration only; all rights remain with the bakery. Per-image list: `SOURCES.md`. |
| Business name, About text, pricing/policy wording, FAQ, flavor list, prices | The Crafty Cookie | Quoted from the public storefront. |
| Customer review text and reviewer names / titles | The Crafty Cookie / reviewers as published on Bakesy | Publicly posted; confirm before commercial reuse. |
| Fonts: Archivo Black, Space Grotesk, Caveat | Google Fonts — SIL Open Font License 1.1 | Free for commercial use (attribution recommended, no permission needed). |
| Layout, CSS, JavaScript, concept copy, Rush Clock | Original work for this proposal | — |

---

## 4. Things that could not be verified — left out, not invented

- **Product descriptions.** Bakesy's listings expose only name, price and photos for this shop — no description text. No flavor notes, ingredients or descriptions are invented.
- **Opening hours.** Public listings disagree and the storefront shows none; left out. The site only states what the shop says itself: pickup is typically Friday and the shop is not open Saturday.
- **Instagram handle.** The storefront links `instagram.com/thecraftycokie72` (one "o" before 72) — the site uses exactly the shop's own link; the profile was not independently viewed. Facebook (`thecraftycookie72`, also cited by WV Living) and TikTok (`@the_crafty_cookie`) links are the storefront's own.
- **Street address.** From the WV Secretary of State registry and public listings; the Bakesy storefront itself only says "Mount Nebo, West Virginia".
- **Phone number.** It is the number behind the storefront's own "Contact" SMS link (`sms:+13046195070`); not called or texted.
- **5.0 rating figure.** Bakesy shows five filled stars and "245 Ratings" without a numeric average; the badge pairs "5.0" with the stars and "245 ratings on Bakesy".
- **Review dates** are the relative labels Bakesy displays as seen on 2026-12-30 EST.
- **Owner name.** "Jennifer" appears in customer reviews on Bakesy and in the WV registry (first name only used).
- **Seasonal sections** (Fall Collection, Holliday Rolls, Christmas Presale) are still live on the storefront in late December; kept as-is rather than edited.
- **About quote emoji.** The maker's About text keeps its exact wording; three multi-person ZWJ emoji sequences (👨‍👩‍👧‍👦 👩‍❤️‍👨 👩‍👧‍👧) were omitted because they don't render in some browsers (single emoji 🎂 🍪 🚗 🏝️ 🏔️ ☀️ are kept).
- **Rush Clock edge case.** The clock applies the shop's published rule (rush fee $10 under 2 weeks out). It is a planning helper, not a quote; the note next to it says to confirm the date with the bakery on Bakesy.

---

## 5. Verification performed

- Rendered in Chrome at desktop (1920×1080 viewport) and phone (390×844 viewport): hero, menu board, flavors, Rush Clock, story, rules, photo wall, reviews, FAQ, visit and footer all screenshot-checked; no horizontal overflow at 390 px.
- Interactions exercised: menu category tabs, numbered category jump, **Rush Clock select** (options Fri Jan 1 … Fri Feb 19; shows "No rush fee — 16 days is 2+ weeks ahead" for Jan 15 and the rush warning under 14 days), photo lightbox (open, counter, arrows, Escape/backdrop), FAQ accordion, mobile menu, marquee.
- Every external link on the page checked: 21 Bakesy links + Google Maps return 200. Facebook returns 400 to non-browser clients (Facebook blocks bots) but is the bakery's own link; Instagram, TikTok and Google Fonts load normally. Google Fonts is optional — the page falls back to system fonts.
- No console errors; no visitor data collection; `noindex` meta present; disclaimer visible at top and in footer.

---

## 6. File map (also inside the ZIP)

```
site/index.html            the complete site (exactly what is hosted)
site/assets/logo.webp      the bakery's logo
site/assets/hero.webp      storefront banner photo
site/assets/products/*.webp  49 product photos
site/assets/gallery/*.webp   39 gallery photos
SOURCES.md                 per-image source URLs for every image
README.md                  how the site is built and how to regenerate it
build.py + template.html + catalog.json + reviews.json + flavors.json   build inputs
NOTES.md                   this file
```
