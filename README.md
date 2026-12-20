# keito-links · @kateoh.keito

A mobile-first Korean link-in-bio page for **@kateoh.keito**.
Every reel and product on the page is rendered from one list at the top of `index.html`.

- **Live:** https://themomentumkate-blip.github.io/keito-links/
- **Repo:** https://github.com/themomentumkate-blip/keito-links

## How to update (2 minutes)

Open `index.html` and find the `const REELS = [ ... ]` block near the top, inside the first `<script>` tag.

Each reel looks like this:

```js
{
  no: "01",                 // optional id (not shown on the page)
  isNew: true,              // shows the floating NEW pill on the featured cover (optional)
  cat: "skincare",          // "skincare" | "devices" | "amazon"  (filter pills)
  title: "…",               // short title
  desc: "…",                // optional one-line sub — only shown on the featured (first) card
  reelUrl: "https://…",     // link on "릴스 보기 ↗" / "릴스 ↗"
  thumb: "",                // optional cover image, e.g. "assets/reel-01.jpg"
  art: "art-01",            // fallback CSS cover when thumb is empty (art-01 / art-02 / art-03)
  products: [
    {
      name: "Product name",
      url: "https://…",     // link on "보러가기 ↗"
      badge: "최애템"        // optional small pill on the product bar (leave "" for none)
    }
  ]
}
```

### Common edits

- **Add a new reel:** copy one `{ … }` block, paste it at the end of `REELS`, and change `cat`, `title`, `reelUrl`, `art`, `products`. Only the first item shows `desc` and the big featured card layout.
- **Make a reel the featured hero:** the **first** item in `REELS` is the big featured card; everything after it renders as compact horizontal media cards. To feature another reel, move its block to the top.
- **Use a real reel cover photo:** drop the image into `assets/` (e.g. `assets/reel-01.jpg`) and set `thumb: "assets/reel-01.jpg"`. Leave `thumb: ""` to keep the built-in soft pink CSS cover.
- **Change the profile photo:** in the `<div class="avatar">` block, add `<img src="assets/avatar.jpg" alt="Kate">` right after `<span>K.</span>`.
- **Change the filter labels:** edit `FILTERS` near the top of `index.html` (keep the same `key` as the reel's `cat`).

### Publishing

Commit and push to `main` — GitHub Pages serves the repo root automatically.

```bash
git add -A && git commit -m "Update reels" && git push
```

## Design notes

- Palette (minimal, fresh muted pink + espresso accent): airy blush background `#FDF9FA → #F9F1F3`, crisp white cards `#FFFFFF`, soft tint bars `#FAF3F4`, deep espresso ink `#3A241E` used only for typography / active filter chip / the featured “릴스 보기” CTA, rose pills `#EEDCE0 / #F6E8EB`.
- Type: Plus Jakarta Sans (Latin & numbers) + Pretendard Variable (Korean) — no serif anywhere.
- Layout: centered header with `K.` monogram, two light quick-link pills, crisp filter pills, one featured lookbook card (16:9 CSS cover + title + one-line sub + `릴스 보기 ↗` + product bar), followed by compact horizontal media cards (thumbnail left, title + `릴스 ↗`, integrated product bar with `보러가기 ↗`).
- Pure static HTML/CSS/JS — no build step, no dependencies other than Google Fonts + Pretendard CDN.
