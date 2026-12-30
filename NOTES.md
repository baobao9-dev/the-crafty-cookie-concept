# The Crafty Cookie — design concept notes

**Unofficial design concept. Not affiliated with The Crafty Cookie.**

## What was submitted

- **Public link:** https://baobao9-dev.github.io/the-crafty-cookie-concept/ (no login, static, stays online as long as the GitHub repository exists; repo `baobao9-dev/the-crafty-cookie-concept`, public, GitHub Pages from `main` root).
- **Source ZIP:** `the-crafty-cookie-concept.zip` — contains `site/index.html` (the exact hosted file), the extracted `site/assets/` images, the build inputs (`build.py`, `template.html`, `catalog.json`, `reviews.json`, `flavors.json`), `README.md` and this `NOTES.md`.
- **These notes.**

---

## 1. Sources used (all public; accessed 2026-12-30 EST / 2026-12-31 CST)

### The Crafty Cookie's own Bakesy storefront — primary source
The storefront was opened in a normal browser session (JavaScript rendered; no browser check
was bypassed). Every product, price, photo, review quote, policy line, flavor and FAQ answer on
the site comes from these pages:

| Page | Used for |
|---|---|
| https://bakesy.shop/b/the-crafty-cookie | Announcement banner ("I will no longer be taking orders for decorated sugar cookies — Only printed ones"), About text, "Capabilities & Pricing", "Policies", "Did you know we have Layaway?", logo, 1860×686 hero banner photo, 5-stars / 245 ratings, "Order request" / "Availability" / "Contact" links, social links |
| /category/cakes | 24 cake items + prices + photos |
| /category/cupcakes | 10 cupcake items + prices + photos |
| /category/cookies | 2 cookie items + prices + photos |
| /category/cake-pops | 2 cake-pop items + prices + photos |
| /category/party-items | 3 party items + prices + photos, "Any of these can be purchased by the dozen or in a party box" |
| /category/gluten-free | 3 gluten-free items + prices + photos |
| /category/offerings | 3 featured items + photos; Icings (5), Cake Flavors (12), Cookie Flavors (1), "Christmas Presale" accordion |
| /category/fall-collection | Drop Cookies $24 + photo |
| /category/holliday-rolls | Cinnamon Rolls By Dozen $40 + photo |
| /gallery | 631 public gallery photos; 39 selected for the concept gallery |
| /reviews | "245 Ratings"; the quoted reviews (names, titles, texts, relative dates, Verified Order) |
| /faqs | "The crafty cookie Rules" answer |
| Product pages verified: `/products/12-in-cookie-cakes-1`, `/products/pepperoni-rolls-by-the-dozen`, `/products/xl-cupcake-cake-36`, `/products/biscoff-cookie-butter-cupcakes` | Confirmed live direct product links used on those cards |

**Links wired into the site (all copied from the storefront):**
- Order request → `https://bakesy.shop/order-request/new/81d20fed-ff60-4a15-919b-476c94c9cbfc`
- Availability → `https://bakesy.shop/b/the-crafty-cookie` (the storefront's own Availability button points here)
- Item cards → the matching Bakesy category page; direct product page for the 4 verified items above
- Contact → `sms:+13046195070` (the storefront's "Contact" SMS link; shown as (304) 619-5070)
- Instagram → `https://www.instagram.com/thecraftycokie72?igsh=NnluYjZmYnRjdGo%3D&utm_source=qr`
- Facebook → `https://www.facebook.com/thecraftycookie72?mibextid=LQQJ4d`
- TikTok → `https://www.tiktok.com/@the_crafty_cookie?_t=8p8PqKQAjs7&_r=1`
- Categories / gallery / reviews / FAQ → their Bakesy URLs

### Other public sources
- **WV Living — "Best of West Virginia 2025—Regional Winners"** (wvliving.com, 2025-12-16): under *Mountain Lakes → Bakery*: "THE CRAFTY COOKIE — Mount Nebo, @thecraftycookie72 on FB". Used for the "Best of West Virginia 2025 — Mountain Lakes, Bakery" badge/stat.
- **West Virginia Secretary of State business registry** (entity 531346, via opencorpdata.com/us-wv/531346): "THE CRAFTY COOKIE", formed 2022-03-01, principal address 435 Riviera Rd, Mount Nebo, WV 26679, owner Jennifer L Holcomb. Used for the 2022 "established" stat and the business street address. (The owner's personal address in that record was deliberately **not** used.)
- **Public business listings** (bakerias.com, MapQuest, Snapchat place page) — cross-checked the same street address and phone (304) 619-5070. Their opening-hours data conflicts between listings, so **hours were left out**.

The business was **not** contacted.

---

## 2. Main design decisions — and why they fit this bakery

**1. An editorial "lookbook" rather than a generic storefront template.**
The bakery's real work is highly personal, colourful, character-driven cake art (cow cakes,
monster-truck cupcakes, dumpling cake pops, buttercream flower gardens). A quiet ivory-paper
canvas with a deep espresso serif (Fraunces) lets those photographs carry the colour and
personality, like a small-batch bakery's recipe book. It is deliberately not the usual
pink-template Bakesy layout.

**2. Palette taken from the shop itself.**
Ivory/cream paper, espresso ink, the bakery's own rose-pink (from its pink Bakesy header and
pink logo — reused for ticker band, accents and underlines), butter-yellow (from the buttercream
piping photos — used for the primary buttons), and a little sage. The wave divider between hero
and ticker echoes the wavy pink band on the current Bakesy storefront.

**3. Typography with a handmade voice.**
Fraunces (soft, slightly quirky display serif) for headings, Manrope for clean readable body copy,
Caveat handwriting for the personal, hand-written touches ("fresh from Mount Nebo, WV ✎" and the
maker's own About quote). It feels written by the baker, not assembled by a template.

**4. Bakesy stays the engine — this site is the window.**
No checkout, no cart, no payments, no forms, no database, no admin. Every "Order request",
"Availability" and product link points to the exact existing Bakesy page for that action. The
"Ordering stays on Bakesy" card explains this openly, and also answers the brief's question of
what an independent site adds: one brand home for the story, 49 menu items, flavors, 39 photos
and 245 reviews, while Bakesy still manages every order, deposit and date.

**5. The menu is the real menu — nothing invented.**
All 49 items from the nine storefront categories are present with their exact names and
prices (including the shop's own spellings such as "Cake's" and "Holliday Rolls"). A category
rail lets visitors jump straight in, and a filter (All / Cake's / Cupcakes / … / Offerings)
filters the full grid in place. Cards use the bakery's real product photos and link to the
matching Bakesy page.

**6. Content built as a guided story, not a wall of text.**
Hero (real teapot-cake-pop banner photo) → ticker of real facts → browse-by-craving rail →
full menu → flavors & icings → maker story (with her own About quote and sourced 245 / 2022 /
2025 stats) → custom-order pricing & policies in plain cards → 39-photo gallery with an
accessible lightbox → reviews → FAQ → visit/contact → footer. Every section answers a question a
real customer would ask next.

**7. Policies and pricing put up front.**
Deposit timing, "pick up only — we do not deliver EVER", rush fee, credit-card 4%, order minimum
$40, 50% deposit and 1-day lead time are some of the most practical info on the storefront but sit
at the bottom of the Bakesy page. They get their own clear section (verbatim) and the FAQ repeats
the key answers.

**8. Demo-rule compliance built in.**
Visible "Unofficial design concept. Not affiliated with The Crafty Cookie." note at the very top
of every load (butter strip under the announcement) and again in the footer; `<meta name="robots"
content="noindex, nofollow">`; no cookies, no analytics, no forms, no third-party scripts besides
optional Google Fonts; fully responsive phone/desktop; honours `prefers-reduced-motion`; keyboard
operable (skip link, focus-visible rings, lightbox Escape/←/→, native `<details>` FAQ).

**9. One self-contained file.**
`index.html` embeds every image as a WebP data URI, so the link opens instantly anywhere with no
build, no CDN and no broken image paths. At ~2.1 MB it is lighter than a single hero JPEG on many
bakery sites.

---

## 3. Assets that need the bakery's permission before commercial publication

| Asset | Owner | Note |
|---|---|---|
| 49 product photographs + 39 gallery photographs + the 1860×686 hero banner | The Crafty Cookie (Bakesy storefront) | Used only for this demonstration concept; all rights remain with the bakery. |
| The Crafty Cookie logo (circular badge) | The Crafty Cookie | Same — demonstration only. |
| Business name, About text, pricing/policy wording, FAQ, flavor list, prices | The Crafty Cookie | Quoted from the public storefront. |
| Customer review text and reviewer first names / titles | The Crafty Cookie / the reviewers as published on Bakesy | Publicly posted on the storefront; reuse for commercial publication should be confirmed. |
| Fonts: Fraunces, Manrope, Caveat | Google Fonts — SIL Open Font License 1.1 | Free for commercial use; attribution recommended, no permission needed. |
| Layout, CSS, JavaScript, concept copy written for this proposal | Original work for this concept | — |

---

## 4. Things that could not be verified — and were left out (not invented)

- **Product descriptions.** Bakesy's listings for this shop expose only name, price and photos —
  no description text for any item. The concept shows exact names and prices only and invents
  no flavor notes, ingredients or serving descriptions.
- **Opening hours.** Public listings disagree (MapQuest vs. other directories) and the
  storefront lists none. Left out entirely; the site only states what the shop itself says:
  pickup is typically on Friday and the shop is not open on Saturday.
- **Instagram handle.** The storefront links `instagram.com/thecraftycokie72` (one "o" before 72)
  — the site uses exactly the shop's own link; the profile itself was not independently viewed.
- **Facebook / TikTok profiles.** Links copied from the storefront; the Facebook handle is also
  cited by WV Living. Profiles not signed into/verified beyond the link.
- **Street address.** From the WV Secretary of State registry and public listings; the Bakesy
  storefront itself only says "Mount Nebo, West Virginia" and "pick up at the crafty cookie".
- **Phone number.** It is the number behind the storefront's own "Contact" SMS link
  (`sms:+13046195070`); not called or texted.
- **5.0 rating figure.** Bakesy renders five filled stars and "245 Ratings" but shows no numeric
  average string; the badge pairs "5.0" with the five stars and "245 ratings on Bakesy".
- **Review dates** are the relative labels Bakesy displays ("20 days ago", "about 1 month ago"…)
  as seen on 2026-12-30 EST.
- **Owner name.** "Jennifer" appears in customer reviews on Bakesy and in the WV business
  registry (first name only is used).
- **Seasonal sections** ("Fall Collection", "Holliday Rolls", "Christmas Presale") are still live
  on the storefront even though the calendar is late December; their real names/prices were kept
  as-is rather than edited.

---

## 5. Verification performed

- Screenshots in headless Chrome at desktop (1440×900) and mobile (390×844) — layout, typography
  and interactions checked; see the preview screenshots delivered alongside the submission.
- Filter chips, category rail jump, mobile menu, FAQ accordion and lightbox (open, arrows,
  Escape, backdrop click) were exercised.
- Every external link on the page returns HTTP 200 or is the storefront's own link (checked with
  requests / opening in the browser): order form, availability/storefront, 9 category pages,
  4 product pages, gallery, reviews, FAQ, maps search URL.
- No console errors; no visitor data collection; `noindex` meta present; disclaimer visible.
