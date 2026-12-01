# toile

Personal page about the digital restoration of Johannes Vermeer's *View of Delft*
(1658–1660, Mauritshuis, The Hague): the fragile yellow glazes over the vegetation
had faded, and were restored numerically to bring back the original green — the
painting as Vermeer may have intended it.

## Files

| Path | Description |
|---|---|
| `index.htm` | Modern page: HTML5, responsive, interactive before/after slider |
| `index-2004.htm` | Original 2004 page, preserved (re-encoded to UTF-8; the Latin-1 original is kept in git history) |
| `images/Vermeer_Delft_*` | Original scans, untouched (small/large, before/after) |
| `images/delft-*-1200.jpg` / `.webp` | Optimized derivatives used by the modern page (progressive JPEG + WebP) |

## Run locally

Any static file server works — there is no build step and no dependency:

```sh
py -m http.server 8137
# then open http://127.0.0.1:8137/
```

The slider is vanilla HTML/CSS/JS (a range input driving a `clip-path`), and the
images use `<picture>` so WebP is served where supported with a progressive-JPEG
fallback.

## History

- **2004** — the page was first published on Wanadoo
  (`http://perso.wanadoo.fr/wakaziva/toile/`), in HTML 4.01 with a side-by-side
  before/after comparison.
- The original page is preserved as-is in git history (commit `e14b3d3`) and as a
  viewable copy in `index-2004.htm`.
- It was then modernized (commit `a266421`): HTML5/UTF-8, responsive layout,
  before/after slider, dead analytics tracker removed, images optimized.

## Credits

- Painting: Johannes Vermeer, *View of Delft*, 1658–1660 — public domain.
- Photographs: Mauritshuis, The Hague.
- Text and restoration: A. C. (wakaziva), Paris, 13/01/2004.
