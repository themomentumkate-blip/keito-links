# keito-links · @kateoh.keito

A mobile-first Korean link-in-bio page for **@kateoh.keito**, laid out in an INPK Link (인포크링크) style:
top marquee → sticky profile header → 2-column card grid → wide link bars → 3-column card grids.

- **Live:** https://themomentumkate-blip.github.io/keito-links/
- **Repo:** https://github.com/themomentumkate-blip/keito-links

## How to update (2 minutes)

Open `index.html` and find the `const SECTIONS = [ ... ]` block near the top, inside the first `<script>` tag.
Every block on the page — 2-column grid, link bars, 3-column grid — is rendered from this one list.
The dots (`· · ·`) between sections are added automatically.

### Block types

| `type` | What it renders | Item fields used |
| --- | --- | --- |
| `"grid2"` | 2-column cards — square art on top + white title bar | `title`, `url`, `art` / `img`, `badge` (optional) |
| `"grid3"` | 3-column cards — square art on top + title + 1-line muted sub | `title`, `sub`, `url`, `art` / `img`, `badge` (optional) |
| `"bars"` | Full-width rounded link rows — 48×48 thumb on the left + centered title | `title`, `url`, `art` / `img`, `icon` (optional) |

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

For `bars`, `icon` can be `"monogram"` (K. tile), `"mono"` (single-letter tile — set `mono: "S."` for the mark), `"play"` (reel play disc), `"bag"` (storefront bag) or `"chat"` (inquiry bubble); leave it out for a plain art tile.

### Common edits

- **Add or remove a card:** copy one `{ … }` item inside the section's `items` list (or delete it). Grids wrap automatically.
- **Add a new section:** copy a whole `{ type, title, items }` block inside `SECTIONS` and move it where you want.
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

- Palette (white base + darker espresso brown + muted light pink accent): pure white `#FFFFFF` page & cards, whisper-light warm tint `#FBF8F8` for bar thumb tiles, deep espresso ink `#1F110C` / `#261510`, secondary `#6B5852`, muted blush accent `#EFE0E3` / `#F5EAEC` / `#E9D3D8`, hairline borders `rgba(31,17,12,0.08)`.
- Type: Plus Jakarta Sans 300–600 (Latin & numbers) + Pretendard Variable (Korean) — thin, airy weights only (`400`–`500` on the page, never bold).
- Layout: sticky top with a scrolling muted-pink marquee bar + compact profile row (K. avatar, handle, 1-line bio, Instagram round button), then centered section titles and `· · ·` dot dividers between blocks: 2-column cards (`grid2`), wide link bars (`bars`), and 3-column cards with a 1-line sub (`grid3`).
- Pure static HTML/CSS/JS — no build step, no dependencies other than Google Fonts + Pretendard CDN.
