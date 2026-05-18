# NorthexSoft — Brand System v1

> *Software, pointed north.*

## Concept

The mark is a hexagon that carries an `N` and is crowned by a north-star.
Four readings collapse into one shape:

- **North** — the star above the right pillar
- **Hex** — the silhouette
- **N** — the letterform inside
- **Soft** — the rounded stroke caps, the aurora gradient

The word lockup splits the same way: `Northex` in ink, `Soft` in gradient — the
gradient is where the warmth lives.

## Palette

| Token         | Hex       | Use                                    |
|---------------|-----------|----------------------------------------|
| Aurora Cyan   | `#06B6D4` | Gradient start, links, accents         |
| Vector Violet | `#8B5CF6` | Gradient midpoint, hovers              |
| Polar Pink    | `#F472B6` | Gradient end, the "soft" tail          |
| Deep Ink      | `#0B0F2D` | Headings, body on light, dark surfaces |
| Bone          | `#F8F5F0` | Light surfaces, paper, packaging       |

The primary gradient is `Aurora Cyan → Vector Violet → Polar Pink` at 8% → 50% → 92%,
running bottom-left to top-right (matches the diagonal of the `N`).

## Typography

- **Display & UI:** Inter (700 for wordmark, 500/600 for UI, tight tracking on display sizes)
- **Mono:** JetBrains Mono — for code surfaces only
- For the final wordmark asset convert text to outlines — `Inter` is a fallback in the SVG,
  not an embedded font.

## Construction

- Hexagon is pointy-top, vertex radius `R`, stroke `R/26`.
- `N` strokes are `R/4.7` wide with round caps; the diagonal runs top-left → bottom-right.
- North-star sits centred on the top of the right pillar, offset upward by `R/4`.
- Clear space around the mark is one hex-side-length on every edge.
- Minimum size: 24 px digital, 8 mm print. Below that, drop the star and the hex
  outline thins to keep the `N` legible.

## Files

| File                            | When to use                                 |
|---------------------------------|---------------------------------------------|
| `assets/logo-mark.svg`          | Avatar, app icon, favicon, social square    |
| `assets/logo-wordmark.svg`      | Header, business card, signature, slides    |
| `assets/logo-mono.svg`          | One-colour print, engraving, embroidery     |
| `assets/brand-preview.svg`      | Pitch deck cover, brand intro page          |

`logo-mono.svg` uses `currentColor`, so colour it from CSS or the parent context
(e.g. `color: #0B0F2D` for dark, `color: #F8F5F0` for knockout).

## Don't

- Don't recolour the gradient — if you need one colour, use `logo-mono.svg`.
- Don't squash the hex — uniform scale only.
- Don't drop the north-star in the primary mark; it's the load-bearing storytelling element.
- Don't put the full-colour mark on busy photography — use the mono knockout instead.
