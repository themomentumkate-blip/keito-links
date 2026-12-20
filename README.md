# keito-links · @kateoh.keito

The Reel Edit — a mobile-first link-in-bio page for **@kateoh.keito**.
Every reel and product on the page is rendered from one list at the top of `index.html`.

- **Live:** https://themomentumkate-blip.github.io/keito-links/
- **Repo:** https://github.com/themomentumkate-blip/keito-links

## How to update (2 minutes)

Open `index.html` and find the `const REELS = [ ... ]` block near the top, inside the first `<script>` tag.

Each reel looks like this:

```js
{
  no: "01",                 // card number shown on the cover ("01", "02", …)
  isNew: true,              // shows the NEW pill (optional)
  date: "Dec 2026",         // month label
  cat: "skincare",          // "skincare" | "devices" | "amazon"  (filter pills)
  title: "…",               // reel / video title
  desc: "…",                // one-line description
  reelUrl: "https://…",     // link on "Watch the reel ↗" / "Watch ↗"
  thumb: "",                // optional cover image, e.g. "assets/reel-01.jpg"
  art: "art-01",            // fallback CSS cover when thumb is empty (art-01 / art-02 / art-03)
  products: [
    {
      name: "Product name",
      desc: "Short note",
      url: "https://…",     // link on "View ↗"
      badge: "100+/10",     // optional pill ("100+/10", "must-have", …)
      badgeTone: "ink"      // "ink" = deep brown pill, "pink" = muted pink pill
    }
  ]
}
```

### Common edits

- **Add a new reel:** copy one `{ … }` block, paste it at the end of `REELS` (keep the trailing comma rules), and change `no`, `date`, `title`, `desc`, `reelUrl`, `cat`, `products`.
- **Make a reel the featured hero:** the **first** item in `REELS` is the big featured card; everything after it renders in the editorial index list. To feature another reel, move its block to the top.
- **Use a real reel cover photo:** drop the image into `assets/` (e.g. `assets/reel-01.jpg`) and set `thumb: "assets/reel-01.jpg"`. Leave `thumb: ""` to keep the built-in soft CSS cover.
- **Change the profile photo:** in the `<div class="avatar">` block, add `<img src="assets/avatar.jpg" alt="Kate">` right after `<span>K</span>`.
- **Add a filter category:** add an entry to `FILTERS` and use the same key in the reel's `cat`.

### Publishing

Commit and push to `main` — GitHub Pages serves the repo root automatically.

```bash
git add -A && git commit -m "Update reels" && git push
```

## Design notes

- Palette: muted dusty blush `#F6ECEE → #FAF3F4`, crisp white cards, deep espresso brown `#3D2B24 / #4A342C` accents, taupe secondary `#7D6760`.
- Type: Playfair Display (italic serif accents) + Pretendard (KR/EN body).
- Pure static HTML/CSS/JS — no build step, no dependencies other than Google Fonts + Pretendard CDN.
