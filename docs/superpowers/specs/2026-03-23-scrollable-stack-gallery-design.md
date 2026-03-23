# Scrollable Stack Gallery — Design Spec

## Goal

Replace the current single-photo gallery with a vertical scrollable stack of all product photos, sticky info panel, hybrid zoom (hover loupe + click lightbox), horizontal slide transitions on color switch, and a swipeable horizontal carousel on mobile.

## Applies to

- `le-croisette.html`
- `le-cannes.html`

## Current State

Both product pages use a `.pdp-main` grid (`55fr 45fr`). The left column (`.pdp-gallery`) shows a single photo at a time with dot navigation thumbnails at the bottom. The right column (`.pdp-info`) scrolls normally. Color switching replaces the single `mainPhoto.src` and regenerates dot navigation. Zoom is click-to-scale(2) inline with mouse-tracking `transform-origin`.

## Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Desktop layout | Vertical stack, sticky info | Bottega Veneta / The Row editorial feel |
| Zoom | Hybrid: hover loupe + click lightbox | Quick preview on hover, full immersion on click |
| Mobile (<900px) | Horizontal swipeable carousel with dots | Space-efficient, familiar UX |
| Color transition | Horizontal slide (left exit, right enter) | Dynamic lookbook feel |

---

## Architecture

### 1. Desktop Layout

**Grid**: `.pdp-main` keeps `grid-template-columns: 55fr 45fr`.

**Left column** (`.pdp-gallery`):
- Contains a `.gallery-stack-container` with `position: relative; overflow: hidden`.
- Inside, two alternating stack wrappers: `.gallery-stack.stack-a` and `.gallery-stack.stack-b`.
- Each `.gallery-stack` contains all photos for the active color, stacked vertically with `display: flex; flex-direction: column; gap: 2px`.
- Each photo is a `.gallery-photo` div containing an `<img>` element: `width: 100%; display: block; object-fit: cover`.
- No forced `aspect-ratio` — photos use their natural aspect ratio. Each `.gallery-photo` has `overflow: hidden` and a `background: var(--creme)` placeholder visible while the image loads.
- All images except the first use `loading="lazy"` to avoid loading 4+ high-res images at once.
- Each `<img>` has an `onerror` handler that hides the image and shows a CSS gradient fallback on the parent `.gallery-photo` (`min-height: 400px; background: linear-gradient(...)`).

**Right column** (`.pdp-info`):
- `position: sticky; top: 56px; height: calc(100vh - 56px); overflow-y: auto`.
- The `56px` offset accounts for the sticky nav bar (`.pdp-nav`, `height: 56px; position: sticky; top: 0; z-index: 200`).
- Content unchanged — product name, price, swatches, sizes, accordion, CTA.

**Badge**: "Confectionné en France" is a small label positioned absolutely above the first photo only: `position: absolute; top: 1.5rem; left: 1.5rem; z-index: 3`.

### 2. Zoom — Hybrid (Desktop)

**Hover loupe**:
- On `mouseenter` of a `.gallery-photo img`, apply `transform: scale(1.5)` with a smooth transition (0.3s ease).
- `mousemove` updates `transform-origin` to follow cursor position (percentage-based, same technique as current zoom).
- `mouseleave` resets `transform: scale(1)`.
- Each `.gallery-photo` has `overflow: hidden` to contain the scaled image.

**Click lightbox**:
- Clicking a `.gallery-photo` opens a lightbox overlay.
- Lightbox structure:
  ```
  .lightbox-overlay  (position: fixed; inset: 0; z-index: 1000; background: rgba(0,0,0,0.92))
    .lightbox-close   (× button, top-right)
    .lightbox-prev    (‹ arrow, left)
    .lightbox-next    (› arrow, right)
    .lightbox-img     (centered, max-width: 90vw; max-height: 90vh; object-fit: contain)
    .lightbox-counter (e.g. "2 / 4", bottom-center, subtle)
  ```
- Navigation: left/right arrows cycle through all photos of the current color.
- Close: click `×`, click outside image, or press `Escape`.
- Keyboard: `ArrowLeft` / `ArrowRight` for navigation, `Escape` to close.
- **Scroll lock**: On open, add `overflow: hidden` to `<body>` to prevent background scrolling. Remove on close.
- **No zoom inside lightbox** — the image is already displayed at near-full-viewport size. Pinch-to-zoom is not implemented.
- **Cursor**: `cursor: zoom-in` on gallery photos (signals lightbox), `cursor: default` inside lightbox.
- Transition between photos inside lightbox: simple crossfade (opacity, 0.3s).

### 3. Color Switch — Horizontal Slide

**Mechanism**: Two stack containers alternate (`.stack-a` and `.stack-b`). A variable `activeStack` tracks which is visible.

**On color change**:
1. Populate the inactive stack with the new color's photos.
2. Position inactive stack at `translateX(100%)` (off-screen right).
3. Animate active stack to `translateX(-100%)` + `opacity: 0` over 0.4s ease.
4. Simultaneously animate inactive stack to `translateX(0)` + `opacity: 1` over 0.4s ease.
5. Instantly reset scroll position (`container.scrollTop = 0` — no smooth scroll, to avoid competing with the slide animation).
6. Swap `activeStack` reference.
7. Update swatch active states.

**CSS transitions**: Applied via `.gallery-stack.sliding-out` and `.gallery-stack.sliding-in` classes, removed after `transitionend`.

**GPU acceleration**: `.gallery-stack` elements use `will-change: transform, opacity` during animation (added with the sliding classes, removed after `transitionend` to free GPU memory).

### 4. Mobile — Horizontal Carousel (<900px)

**Layout change**:
- `.gallery-stack-container` becomes: `display: flex; overflow-x: auto; scroll-snap-type: x mandatory; -webkit-overflow-scrolling: touch`.
- Each `.gallery-photo` becomes: `min-width: 100%; scroll-snap-align: center; flex-shrink: 0`.
- Photos scroll horizontally with native CSS snap.

**Dots indicator**:
- `.gallery-dots` container below the carousel: `display: flex; justify-content: center; gap: 6px; padding: 0.8rem 0`.
- Each dot: `width: 8px; height: 8px; border-radius: 50%; background: rgba(201,169,110,0.3)`.
- Active dot: `background: var(--or)`.
- Dots update via `IntersectionObserver` on each `.gallery-photo`:
  - `root`: the `.gallery-stack-container` element (not the viewport).
  - `threshold: 0.5` — a photo is "active" when at least 50% visible.
  - When multiple photos intersect, pick the one with the highest `intersectionRatio`.
  - Observer is created once and re-used; entries are processed in the callback to update dot active states.

**Color switch on mobile**: Crossfade transition (0.3s opacity). The horizontal slide used on desktop would be visually confusing inside a horizontal carousel.

**Lightbox on mobile**: Tap opens the same lightbox. Swipe left/right within lightbox for navigation (via `touchstart`/`touchmove`/`touchend`).

### 5. Thumbnails (`.pdp-thumbs`)

**Removed.** The bottom color thumbnails strip (`.pdp-thumbs`) is no longer needed — color selection is handled exclusively by the swatches (`.pdp-swatch`) in the info panel. This simplifies the layout and removes redundancy.

### 6. SVG Fallback (le-croisette only)

The SVG pantalon illustration (`#svgWrap`) is removed. Both colors now have real photos. If a color has no photos, show a gradient placeholder (same pattern as le-cannes fallback).

### 7. Photo Navigation Dots (`.pdp-photo-nav`)

**Removed on desktop.** All photos are visible in the stack — no need for dot navigation. Dots only appear on mobile carousel.

---

## JS Functions — Summary of Changes

| Function | Current | New |
|----------|---------|-----|
| `setColor(color)` | Swaps single `mainPhoto.src`, generates dots | Builds full photo stack, triggers slide animation |
| `setMainPhoto(src, dot)` | Changes main photo on dot click | **Removed** |
| Zoom listeners | Click toggle scale(2) + mousemove origin | Hover scale(1.5) + mousemove origin + click opens lightbox |
| — | — | `openLightbox(index)` — new |
| — | — | `closeLightbox()` — new |
| — | — | `navigateLightbox(dir)` — new |
| — | — | `buildStack(color, targetStack)` — new (see details below) |

### `buildStack(color, targetStack)` — Detailed Responsibilities

1. Clear `targetStack.innerHTML`.
2. Loop through `colors[color].photos` and create a `.gallery-photo` div + `<img>` for each.
3. First image: no `loading` attribute (loads immediately). Subsequent images: `loading="lazy"`.
4. Attach `onerror` fallback handler to each `<img>`.
5. Position the "Confectionné en France" badge absolutely inside the first `.gallery-photo` only.
6. Attach hover zoom listeners (`mouseenter`, `mousemove`, `mouseleave`) to each `.gallery-photo`.
7. Attach click listener to each `.gallery-photo` to call `openLightbox(index)`.
8. On mobile: regenerate `.gallery-dots` (create/update dot elements matching the photo count).

## CSS Custom Properties Used

Existing variables unchanged: `--blanc`, `--creme`, `--or`, `--or-pale`, `--marine`, `--marine-dk`, `--terra`, `--fd`, `--fu`.

## Animations & Transitions

| Element | Trigger | Animation |
|---------|---------|-----------|
| Gallery stack slide | Color switch | `translateX` + `opacity`, 0.4s ease |
| Hover loupe | Mouse enter/move/leave | `transform: scale(1.5)`, 0.3s ease |
| Lightbox open | Click photo | `opacity: 0→1`, 0.3s ease |
| Lightbox photo nav | Arrow click/key | Crossfade `opacity`, 0.3s |
| Mobile carousel | Swipe | Native CSS scroll-snap |
| Mobile dots | Scroll | Instant (class toggle) |

## Accessibility

- Lightbox traps focus while open.
- `Escape` closes lightbox.
- Arrow keys navigate lightbox.
- `alt` attributes preserved on all `<img>` tags from `colors` config.
- Carousel is natively scrollable (no JS-only interaction).

## Files Modified

- `le-croisette.html`: CSS (gallery section rewrite), HTML (gallery markup), JS (all gallery functions)
- `le-cannes.html`: Same changes, adapted for its color config

No new files created — everything stays inline in the single-file HTML pages.
