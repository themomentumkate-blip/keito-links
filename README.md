# keito-links · @kateoh.keito

A mobile-first Korean link-in-bio page for **@kateoh.keito**, laid out in an INPK Link (인포크링크) style:
top marquee → sticky profile header with a 3-tab bar → tab panels (*추천템* · *튜토리얼* · *WORK WITH ME*), built from 2-column card grids, wide link bars, tutorial rows, and 3-column card grids.

Tabs are URL-hash addressable: `#links` (default), `#tutorials`, `#work`.

- **Live:** https://themomentumkate-blip.github.io/keito-links/
- **Repo:** https://github.com/themomentumkate-blip/keito-links

## How to update (2 minutes)

Open `index.html` and find the `const SECTIONS = [ ... ]` block near the top, inside the first `<script>` tag.
Every block on the page lives in these lists:

| Tab | Hash | Content variable(s) |
| --- | --- | --- |
| 추천템 | `#links` | `SECTIONS` |
| 튜토리얼 | `#tutorials` | `TUTORIALS` |
| WORK WITH ME | `#work` | `WORK_SECTIONS` |

The dots (`· · ·`) between sections are added automatically.

### Block types

| `type` | What it renders | Item fields used |
| --- | --- | --- |
| `"grid2"` | 2-column cards — square art on top + white title bar | `title`, `url`, `art` / `img`, `badge` (optional) |
| `"grid3"` | 3-column cards — square art on top + title + 1-line muted sub | `title`, `sub`, `url`, `art` / `img`, `badge` (optional) |
| `"bars"` | Full-width rounded link rows — 48×48 thumb on the left + centered title | `title`, `url`, `art` / `img`, `icon` (optional) |
| `"guides"` | Tutorial rows — 48×48 art thumb (play disc) + title + muted sub + arrow | `title`, `sub`, `url`, `art` / `img`, `icon: "play"` (optional) |

```js
{
  type: "grid3",              // "grid2" | "grid3" | "bars"
  title: "자주 묻는 뷰티템",     // centered section title (leave "" for none)
  items: [
    {
      title: "구슬이 브론징 펄",   // card / bar label
      sub: "재구매 최애템",        // grid3 only — one short muted line
      badge: "NEW",             // optional small pill on the art (grid cards)
      img: "",                  // real photo, e.g. "assets/bronzing-pearls.jpg"
      art: "art-01",            // built-in CSS art used when img is empty (art-01 … art-12)
      url: "https://itskeito.com/products/bronzing-pearls"
    }
  ]
}
```

For `bars`, `icon` can be `"monogram"` (K. tile), `"mono"` (single-letter tile — set `mono: "S."` for the mark), `"play"` (reel play disc), `"bag"` (storefront bag), `"mail"` (email envelope), `"ig"` (Instagram glyph) or `"chat"` (inquiry bubble); leave it out for a plain art tile.

For `guides` (튜토리얼 tab), each item is a tutorial card with an art thumb (with a play disc), a `title`, a one-line `sub`, and a chevron — the number of rows grows automatically.

### Common edits

- **Add or remove a card:** copy one `{ … }` item inside the section's `items` list (or delete it). Grids wrap automatically.
- **Add a new section:** copy a whole `{ type, title, items }` block inside `SECTIONS` (or `TUTORIALS` / `WORK_SECTIONS`) and move it where you want.
- **Add or edit a tutorial:** add an item to the `TUTORIALS` list (with its link) — the guide rows render automatically.
- **Switch tabs / deep-link a tab:** the tabs update the URL hash (`#links`, `#tutorials`, `#work`); opening the page with a hash selects that tab, and back/forward or typing a hash switches it. The tab labels live in `<nav class="tabs-row">`.
- **Change the scrolling top banner:** edit `const MARQUEE = [ ... ]` near the top of `index.html` (phrases repeat automatically).
- **Use a real photo instead of the built-in CSS art:** drop the image into `assets/` and set `img: "assets/bronzing-pearls.jpg"`. Leave `img: ""` to keep the soft pink CSS art.
- **Change the section order:** reorder the blocks inside `SECTIONS` — the first block sits right under the profile header.
- **Change the profile photo:** in the `<div class="avatar">` block, add `<img src="assets/avatar.jpg" alt="Kate">` right after `<span>K.</span>`.
- **Profile name / bio / Instagram button:** edit the `.profile-inner` block in the HTML (near `<h1 class="handle">`).

### Publishing

Commit and push to `main` — GitHub Pages serves the repo root automatically.

```bash
git add -A && git commit -m "Update link page" && git push
```

## Design notes

- Palette (white base + dark charcoal gray + muted light pink accent): pure white `#FFFFFF` page & cards, whisper-light neutral tint `#FAFAFA` for hover, dark charcoal ink `#222222` / `#2A2A2C`, secondary gray `#6E6E73`, faint gray `#86868B`, muted blush accent `#EFE0E3` / `#F5EAEC` / `#E9D3D8` (active tab, icon badges, dot dividers, `NEW` pill, marquee), neutral hairline borders `#ECECEC` / `#F2F2F2` / `#E5E5E7`.
- Type: Freesentation / 프리젠테이션 300–600 (Korean + Latin, loaded from jsDelivr `projectnoonnu/2404@1.0` via `@font-face`) + Pretendard Variable as fallback — thin, airy weights only (`400`–`500` on the page, never bold).
- Layout: sticky top with a scrolling muted-pink marquee bar + compact profile row (K. avatar, handle, 1-line bio, Instagram round button) + 3-tab bar (equal-width pill tabs, active pill `#F5EAEC` with a `#E9D3D8` hairline ring), then centered section titles and `· · ·` dot dividers between blocks: 2-column cards (`grid2`), wide link bars (`bars`), tutorial rows (`guides`), and 3-column cards with a 1-line sub (`grid3`).
- Pure static HTML/CSS/JS — no build step, no dependencies other than jsDelivr (Freesentation + Pretendard CDN).
