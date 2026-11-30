# Website redesign concept — Bracken Mountain Bakery

A static, hand-built redesign concept for **Bracken Mountain Bakery**, 42 South Broad Street,
Brevard, NC 28712. No framework, no build step, no dependencies beyond one web font.

---

## 1. Where the information came from

Everything on the site comes from the two links provided, plus the pages those links lead to.

| Source | What was taken from it |
| --- | --- |
| `brackenmountainbakery.weebly.com` (home) | Business description, owners, address, phone, hours, the "call ahead" and special-orders policy, the "orders will not be seen via email" note, Est. 1995, the downtown Brevard / cyclists line |
| `…/breads.html` | The bread selection with descriptions, also-available items, daily bread specials, lunch items, "All Prices Include NC Sales Tax" |
| `…/pastries.html` | All pastry groups and their flavours, plus each group's daily-selection note |
| `…/coffee-house-menu.html` | The coffee house menu, the Brown Bean Coffee Roaster paragraph, cold drinks |
| `…/holiday-specials.html` | Stollen, pies, Hot Cross Buns and Irish Soda Bread with their seasons |
| `…/reservations.html` | Call-ahead policy, "all orders must be placed by phone", and the bread care / storage / freezing guidance |
| `share.google/3DUn0QCIfOMqfX3f7` | Linked as the Google listing ("Find us on Google"). The link resolves client-side in a browser, so no data was scraped from it. |

**Nothing was invented.** Where a detail was not published, it was left out rather than filled in:

- **No prices.** The live site lists no prices, only "All prices include NC sales tax". No prices appear here.
- **No closed days.** The bakery publishes "Wed–Sat 7am–4pm". The hours card lists those four days and does
  not assert that Sunday–Tuesday are closed.
- **No social links.** The live site says "Like us on Facebook and Instagram" but the markup contains no
  Facebook or Instagram URLs. Rather than guess a URL, that line is kept as text with no link.
- **No press quotes.** Southern Living and LUXlife mentions exist on third-party sites, not on the bakery's
  own site, so they were left out to avoid misquoting.
- **No online checkout.** There is no online ordering in the real business. See section 5.

---

## 2. What was built

Six pages, all sharing one stylesheet and one small script:

| File | Contents |
| --- | --- |
| `index.html` | Hero, quick facts, the three menu sections, call-ahead ordering, photo gallery, holiday callout, hours & contact, closing CTA |
| `breads.html` | All nine described loaves, also-available items, daily bread specials by weekday, lunch items, bread care |
| `pastries.html` | Croissants, danish, scones, chocolate scones, sweet rolls, savoury scones, turnovers, brioche, muffins, cookies |
| `coffee.html` | The Brown Bean bean story, hot drinks, iced & cold drinks |
| `holiday.html` | Holiday Stollen, pies, Hot Cross Buns, Irish Soda Bread, holiday gallery |
| `visit.html` | Address, phone, owners, hours, reservations & special orders, bread care and freezing |

```
index.html  breads.html  pastries.html  coffee.html  holiday.html  visit.html
assets/
  css/styles.css
  js/main.js
  favicon.svg
  img/            27 photographs
CHANGES.md
```

Open `index.html` directly in a browser, or serve the folder with any static host.

---

## 3. Design direction

The live site is a 2015-era Weebly template: centred text, a gallery of unrelated image sizes, and a menu
spread across five pages of dense paragraphs. The redesign keeps the bakery's warmth and drops the clutter.

- **Palette** — warm paper `#fcf8f0`, espresso ink `#211710`, baked-crust accent `#a9502a`, mountain sage
  `#4d5f48`. Read as a bakery, not a startup.
- **Type** — *Fraunces* (a soft, slightly quirky serif) for display; the system UI font for body copy, so body
  text costs no download. Italics are loaded for the hero accent.
- **Layout** — a split hero with two real photographs instead of a stretched full-bleed image, because the
  bakery's largest published photo is 960px wide and upscaling it would look soft.
- **Menus** — the long prose lists became scannable item grids (breads) and pill lists (pastries, drinks), so
  a customer can find "German Seeded Rye" or "Pimento Cheese" in seconds instead of reading paragraphs.
- **Daily specials** — the four weekday specials became a four-card weekday grid, the most useful thing on
  the bread page and previously buried in a wall of text.

---

## 4. Photography

- **27 real photographs**, all downloaded from the bakery's own site and saved into `assets/img/`.
  No stock images, no AI-generated images, nothing hotlinked.
- Re-encoded with `ffmpeg`: capped at 1100px wide, metadata stripped, quality balanced for the web.
  Total image payload for all 27 photos is **1.7 MB**; the homepage loads **≈940 KB** across 16 images, and
  every image below the fold is `loading="lazy"`.
- Files whose subject the bakery names are named for it — `holiday-stollen.jpg`,
  `holiday-irish-soda-bread.jpg`, `logo-source.jpg`. The rest are `bakery-01…23` because the source gallery
  publishes no captions and guessing at a photo's contents would have meant inventing detail.
- For the same reason, gallery photos use empty `alt=""` (treated as decorative by screen readers) rather
  than a description I cannot verify. The three photos whose subject is named on the source page carry real
  alt text.

---

## 5. Ordering and booking links

The real business takes **every order by phone** — the site repeats it three times, including
"orders will not be seen via email". The redesign does not add a cart, a form, or a fake checkout.

| Call to action | Destination |
| --- | --- |
| Every "Call to order" / "Call to reserve a loaf" button | `tel:+18288834034` — the real number |
| "Reservations & special orders" (footer, every page) | `https://brackenmountainbakery.weebly.com/reservations.html` — their real page |
| "Reservations page" button on `visit.html` | same real reservations page |
| "Find us on Google" | `https://share.google/3DUn0QCIfOMqfX3f7` — the Google listing link provided |
| Address links | Google Maps search for the real street address |
| Phone number in the header | `tel:+18288834034` |

The phone number is reachable from every page in three places: the header, a full-width band before the
footer, and the footer itself.

---

## 6. Performance and accessibility

- No framework, no bundler, no jQuery. **One 26 KB stylesheet and one 2.6 KB script.**
- No JavaScript is required to read or navigate the site: the mobile menu is a real link list, content is
  static HTML. JS only adds the sticky-header state, the menu toggle and a scroll reveal.
- Every image carries `width`/`height`, so nothing shifts as photos load.
- `prefers-reduced-motion` is respected; the reveal animation is skipped entirely.
- Semantic landmarks (`header`, `nav`, `main`, `footer`), one `h1` per page, a skip link, visible focus
  rings, `aria-expanded` on the menu toggle, `aria-current="page"` on the active nav item.
- `Bakery` structured data (JSON-LD) on the homepage with the real address, phone, hours and founding date.
- Breakpoints at 34em / 48em / 62em; the layout is mobile-first and tested down to 320px.

---

## 7. The concept footer

Every page carries a small dashed pill in the bottom bar:

> **Website redesign concept**

It sits beside the business name and address so that anyone landing on the page knows it is a proposal and
not the live site. It is deliberately small — a single line, not a banner.

---

## 8. Suggested next steps

1. Confirm with Nick and April that "Wed–Sat 7am–4pm" is current, and whether any seasonal hours apply.
2. Get the real Facebook and Instagram URLs so the social mentions can become links.
3. Decide whether to publish prices — the menu pages are structured to take them when they exist.
4. Replace `bakery-01…23.jpg` with descriptively named files and write alt text for each, once the photo
   subjects are confirmed.
5. If online ordering is ever added, swap the `tel:` targets on the primary buttons; nothing else needs to move.
