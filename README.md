# keito-links · @kateoh.keito

릴스 에디트 — a mobile-first Korean link-in-bio page for **@kateoh.keito**.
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
  date: "2026.12",          // month label
  cat: "skincare",          // "skincare" | "devices" | "amazon"  (filter pills)
  title: "…",               // reel / video title
  desc: "…",                // one-line description
  reelUrl: "https://…",     // link on "릴스 보기 ↗" / "릴스 ↗"
  thumb: "",                // optional cover image, e.g. "assets/reel-01.jpg"
  art: "art-01",            // fallback CSS cover when thumb is empty (art-01 / art-02 / art-03)
  products: [
    {
      name: "Product name",
      desc: "Short note",
      url: "https://…",     // link on "보러가기 ↗"
      badge: "재구매 100+",  // optional pill ("재구매 100+", "필수템", …)
      badgeTone: "ink"      // "ink" = espresso pill, "pink" = dusty rose pill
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

- Palette (grown-up “어른언니” editorial): warm oat-linen `#F8F4F0 → #F4EFEA`, ivory cards `#FFFFFF / #FCFBF9`, deep espresso ink & CTAs `#2B1E18 / #3B2A22`, restrained dusty rose `#EAD9D9 / #DFC9C9` accent, muted taupe `#76635B`.
- Type: Playfair Display (italic serif accents) + Pretendard (KR/EN body).
- Pure static HTML/CSS/JS — no build step, no dependencies other than Google Fonts + Pretendard CDN.
