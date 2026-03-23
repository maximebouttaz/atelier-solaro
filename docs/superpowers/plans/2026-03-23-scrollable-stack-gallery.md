# Scrollable Stack Gallery — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the single-photo gallery on both product pages with a vertical scrollable photo stack, sticky info panel, hybrid zoom (hover loupe + click lightbox), horizontal slide color transitions, and a mobile swipeable carousel.

**Architecture:** Each product page is a self-contained HTML file with inline `<style>` and `<script>`. The gallery CSS, HTML, and JS are replaced in-place. Two alternating `.gallery-stack` containers enable the slide animation on color switch. A lightbox overlay is appended before `</body>`. Mobile uses CSS scroll-snap for the carousel.

**Tech Stack:** Vanilla HTML/CSS/JS, CSS scroll-snap, IntersectionObserver API, CSS transitions.

**Spec:** `docs/superpowers/specs/2026-03-23-scrollable-stack-gallery-design.md`

---

## File Structure

| File | Changes |
|------|---------|
| `le-croisette.html` | CSS: replace lines 128–290 + 1296–1313. HTML: replace lines 1338–1392. JS: replace lines 1852–1903 + 1989–2003. Add lightbox HTML. |
| `le-cannes.html` | CSS: replace lines 128–266 + 1169–1186. HTML: replace lines 1316–1339. JS: replace lines 1782–1817 + 1875–1889. Add lightbox HTML. |

**No new files.** All changes stay inline in the existing single-file HTML pages.

---

## Parallelization

| Agent A | Agent B |
|---------|---------|
| Task 1 (Croisette CSS) | — |
| Task 2 (Croisette HTML+JS) | — |
| — | Task 3 (Cannes CSS) |
| — | Task 4 (Cannes HTML+JS) |

Tasks 1→2 are sequential (CSS must exist before HTML/JS references it). Tasks 3→4 are sequential. But Agent B can start Task 3 after Task 1 completes (CSS is nearly identical).

---

### Task 1: Le Croisette — Gallery CSS Rewrite

**Files:**
- Modify: `le-croisette.html:128-290` (gallery CSS section)
- Modify: `le-croisette.html:1296-1313` (zoom CSS section)

**Context:** The existing CSS handles a single-photo gallery with dot navigation, thumbnail strip, SVG fallback, and click-to-zoom. All of this is replaced with new CSS for the vertical photo stack, lightbox overlay, slide animations, and mobile carousel.

- [ ] **Step 1: Replace the gallery CSS block (lines 128–290)**

Delete everything from `/* ── GALERIE ── */` (line 128) through `.pdp-thumb-label` selector (ending at line 289, just before the blank line before `/* ── INFOS PRODUIT ── */` on line 291).

Replace with this CSS:

```css
/* ── GALERIE ── */
.pdp-gallery {
  position: relative;
}

.gallery-stack-container {
  position: relative;
  overflow: hidden;
}

.gallery-stack {
  display: flex;
  flex-direction: column;
  gap: 2px;
  transition: transform 0.4s ease, opacity 0.4s ease;
}

.gallery-stack.hidden {
  position: absolute;
  inset: 0;
  opacity: 0;
  pointer-events: none;
}

.gallery-stack.sliding-out {
  transform: translateX(-100%);
  opacity: 0;
  will-change: transform, opacity;
}

.gallery-stack.sliding-in {
  position: absolute;
  inset: 0;
  transform: translateX(0);
  opacity: 1;
  will-change: transform, opacity;
}

.gallery-photo {
  position: relative;
  overflow: hidden;
  background: var(--creme);
  cursor: zoom-in;
}

.gallery-photo img {
  width: 100%;
  display: block;
  object-fit: cover;
  object-position: center top;
  transition: transform 0.3s ease;
  transform-origin: center center;
}

.gallery-photo:hover img {
  transform: scale(1.03);
}

.gallery-photo.img-error {
  min-height: 400px;
  background: linear-gradient(135deg, var(--marine) 0%, var(--marine-dk) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.gallery-badge {
  position: absolute;
  top: 1.5rem;
  left: 1.5rem;
  z-index: 3;
  font-size: 0.55rem;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  padding: 0.4rem 0.9rem;
  border: 1px solid rgba(201,169,110,0.4);
  color: var(--or);
  background: rgba(15,28,42,0.5);
  backdrop-filter: blur(8px);
  pointer-events: none;
}

/* ── LIGHTBOX ── */
.lightbox-overlay {
  position: fixed;
  inset: 0;
  z-index: 1000;
  background: rgba(0,0,0,0.92);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.3s ease;
  cursor: default;
}

.lightbox-overlay.active {
  opacity: 1;
  pointer-events: auto;
}

.lightbox-close {
  position: absolute;
  top: 1.5rem;
  right: 1.5rem;
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: rgba(245,240,232,0.6);
  font-size: 1.5rem;
  cursor: pointer;
  border: 1px solid rgba(245,240,232,0.15);
  background: none;
  transition: color 0.3s, border-color 0.3s;
  z-index: 1001;
}

.lightbox-close:hover {
  color: var(--blanc);
  border-color: rgba(245,240,232,0.4);
}

.lightbox-prev,
.lightbox-next {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: rgba(245,240,232,0.5);
  font-size: 1.3rem;
  cursor: pointer;
  border: 1px solid rgba(245,240,232,0.12);
  background: none;
  transition: color 0.3s, border-color 0.3s;
  z-index: 1001;
}

.lightbox-prev { left: 1.5rem; }
.lightbox-next { right: 1.5rem; }

.lightbox-prev:hover,
.lightbox-next:hover {
  color: var(--blanc);
  border-color: rgba(245,240,232,0.35);
}

.lightbox-img {
  max-width: 90vw;
  max-height: 90vh;
  object-fit: contain;
  transition: opacity 0.3s ease;
}

.lightbox-counter {
  position: absolute;
  bottom: 1.5rem;
  left: 50%;
  transform: translateX(-50%);
  font-family: var(--fu);
  font-size: 0.65rem;
  letter-spacing: 0.2em;
  color: rgba(245,240,232,0.35);
}

/* ── SLIDE ANIMATION SETUP ── */
.gallery-stack.slide-enter {
  transform: translateX(100%);
  opacity: 0;
}

/* ── MOBILE CAROUSEL ── */
.gallery-dots {
  display: none;
}

@media (max-width: 900px) {
  .gallery-stack-container {
    display: flex;
    overflow-x: auto;
    scroll-snap-type: x mandatory;
    -webkit-overflow-scrolling: touch;
    scrollbar-width: none;
  }

  .gallery-stack-container::-webkit-scrollbar {
    display: none;
  }

  .gallery-stack {
    flex-direction: row;
    gap: 0;
    flex-shrink: 0;
    min-width: 100%;
  }

  .gallery-photo {
    min-width: 100%;
    scroll-snap-align: center;
    flex-shrink: 0;
  }

  .gallery-dots {
    display: flex;
    justify-content: center;
    gap: 6px;
    padding: 0.8rem 0;
    background: var(--blanc);
  }

  .gallery-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: rgba(201,169,110,0.3);
    border: none;
    padding: 0;
    cursor: pointer;
    transition: background 0.3s;
  }

  .gallery-dot.active {
    background: var(--or);
  }

  .lightbox-prev,
  .lightbox-next {
    display: none;
  }
}
```

- [ ] **Step 2: Delete the old zoom CSS block (lines 1296–1313)**

Delete the entire block from `/* ── ZOOM PHOTO ── */` (line 1296) through the closing `}` of `.pdp-photo-wrap img` (line 1313). This includes 4 rules: `.pdp-gallery-main` cursor, `.pdp-gallery-main.zoomed` cursor, `.pdp-gallery-main.zoomed .pdp-photo-wrap img` transform, and `.pdp-photo-wrap img` transition/transform-origin. These are all replaced by the hover zoom logic in the new gallery CSS from Step 1 and the JS in Task 2.

Do NOT add any replacement CSS — the `transform-origin` is handled by inline JS styles in `buildStack()`.

- [ ] **Step 3: Add sticky positioning to .pdp-info**

In the existing `.pdp-info` rule (line 292), add `position: sticky; top: 56px; height: calc(100vh - 56px);` so the info panel sticks while the gallery scrolls.

Find:
```css
.pdp-info {
  padding: 3rem 3.5rem 4rem;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0;
}
```

Replace with:
```css
.pdp-info {
  position: sticky;
  top: 56px;
  height: calc(100vh - 56px);
  padding: 3rem 3.5rem 4rem;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0;
}
```

- [ ] **Step 4: Verify in browser**

Open `le-croisette.html` in a browser. The page will be partially broken (old HTML still references old classes) but the CSS should load without syntax errors. Check the browser console for CSS parse errors.

- [ ] **Step 5: Commit**

```bash
git add le-croisette.html
git commit -m "style(croisette): replace gallery CSS with scrollable stack, lightbox, mobile carousel"
```

---

### Task 2: Le Croisette — Gallery HTML + JS Rewrite

**Files:**
- Modify: `le-croisette.html:1338-1392` (gallery HTML)
- Modify: `le-croisette.html:1852-1903` (setColor, setMainPhoto, DOMContentLoaded init)
- Modify: `le-croisette.html:1989-2003` (zoom JS)
- Add: lightbox HTML before `</body>` tag

**Context:** The `colors` config object (lines 1820–1847) stays unchanged. The `setColor` function, `setMainPhoto` function, and zoom listeners are replaced. The gallery HTML is rewritten from single-photo-with-SVG to dual-stack-container. A lightbox overlay is appended to the body.

**Important — existing `colors` config for reference (do NOT modify):**
```javascript
const colors = {
  marine: {
    name: 'Marine Profond',
    fill: '#1A2E42',
    ceinture: '#1A2E42',
    pince: 'rgba(201,169,110,0.2)',
    galleryClass: 'color-marine',
    photos: [
      { src: 'images/croisette-marine-terrasse.png', alt: 'Vue complète — Terrasse Riviera' },
      { src: 'images/croisette-marine-port.png', alt: 'Port — Golden hour' },
      { src: 'images/croisette-marine-detail-ceinture.png', alt: 'Détail ceinture taille haute' },
      { src: 'images/croisette-marine-detail-dos2.png', alt: 'Détail dos — poche et boucle' }
    ]
  },
  sable: {
    name: 'Sable Cannes',
    fill: '#EDE6D8',
    ceinture: '#EDE6D8',
    pince: 'rgba(26,46,66,0.15)',
    galleryClass: 'color-sable',
    photos: [
      { src: 'images/Croisette/Sable/croisette-sable-promenade.png', alt: 'Promenade de la Croisette' },
      { src: 'images/Croisette/Sable/croisette-sable-detail-ceinture.png', alt: 'Détail ceinture taille haute' },
      { src: 'images/Croisette/Sable/croisette-sable-detail-lateral.png', alt: 'Détail latéral — boucle et pinces' },
      { src: 'images/Croisette/Sable/croisette-sable-detail-jambes.png', alt: 'Détail tombée et revers' }
    ]
  }
};
```

- [ ] **Step 1: Replace gallery HTML**

Delete all lines from `  <!-- GALERIE -->` up to and including the closing `  </div>` of `.pdp-gallery` (the line just before `  <!-- INFOS -->`). This is the entire gallery block including the SVG illustration, photo-wrap, photo-nav, and thumbnails.

**How to find the boundaries:**
- Start marker: the line containing `<!-- GALERIE -->`
- End marker: the last `  </div>` before the line containing `<!-- INFOS -->`
- In the original file this spans lines 1338–1392 (55 lines), but line numbers may have shifted after Task 1 CSS edits.

Replace the deleted block with:
```html
  <!-- GALERIE -->
  <div class="pdp-gallery">
    <div class="gallery-stack-container" id="galleryStackContainer">
      <div class="gallery-stack" id="stackA"></div>
      <div class="gallery-stack hidden" id="stackB"></div>
    </div>
    <div class="gallery-dots" id="galleryDots"></div>
  </div>
```

- [ ] **Step 2: Add lightbox HTML before the closing `</body>` tag**

Just before `</body>` (but after the closing `</script>` tag), add:

```html
<!-- LIGHTBOX -->
<div class="lightbox-overlay" id="lightbox">
  <button class="lightbox-close" id="lightboxClose" aria-label="Fermer">&times;</button>
  <button class="lightbox-prev" id="lightboxPrev" aria-label="Photo précédente">&lsaquo;</button>
  <button class="lightbox-next" id="lightboxNext" aria-label="Photo suivante">&rsaquo;</button>
  <img class="lightbox-img" id="lightboxImg" src="" alt="">
  <span class="lightbox-counter" id="lightboxCounter"></span>
</div>
```

- [ ] **Step 3: Replace `setColor`, `setMainPhoto`, and DOMContentLoaded init (lines 1852–1902)**

Delete from `function setColor(color) {` (line 1852) through `document.addEventListener('DOMContentLoaded', () => setColor('marine'));` (line 1902).

Replace with:

```javascript
let activeStack = 'A';
let isAnimating = false;
let currentLightboxIndex = 0;

function buildStack(color, targetStack) {
  const c = colors[color];
  targetStack.innerHTML = '';

  c.photos.forEach((photo, i) => {
    const div = document.createElement('div');
    div.className = 'gallery-photo';

    // Badge on first photo only
    if (i === 0) {
      const badge = document.createElement('span');
      badge.className = 'gallery-badge';
      badge.textContent = 'Confectionné en France';
      div.appendChild(badge);
    }

    const img = document.createElement('img');
    img.src = photo.src;
    img.alt = 'Le Croisette — ' + photo.alt;
    if (i > 0) img.loading = 'lazy';

    // Error fallback
    img.onerror = function() {
      this.style.display = 'none';
      this.parentElement.classList.add('img-error');
    };

    // Hover zoom
    div.addEventListener('mouseenter', function() {
      img.style.transform = 'scale(1.5)';
    });
    div.addEventListener('mousemove', function(e) {
      const rect = div.getBoundingClientRect();
      const x = ((e.clientX - rect.left) / rect.width) * 100;
      const y = ((e.clientY - rect.top) / rect.height) * 100;
      img.style.transformOrigin = x + '% ' + y + '%';
    });
    div.addEventListener('mouseleave', function() {
      img.style.transform = 'scale(1)';
    });

    // Click to open lightbox
    div.addEventListener('click', function() {
      openLightbox(i);
    });

    div.appendChild(img);
    targetStack.appendChild(div);
  });

  // Update mobile dots
  updateDots(c.photos.length);
}

function updateDots(count) {
  const dotsContainer = document.getElementById('galleryDots');
  dotsContainer.innerHTML = '';
  for (let i = 0; i < count; i++) {
    const dot = document.createElement('button');
    dot.className = 'gallery-dot' + (i === 0 ? ' active' : '');
    dot.setAttribute('aria-label', 'Photo ' + (i + 1));
    dotsContainer.appendChild(dot);
  }
}

function setColor(color) {
  if (isAnimating) return;
  currentColor = color;
  const c = colors[color];

  const stackA = document.getElementById('stackA');
  const stackB = document.getElementById('stackB');
  const container = document.getElementById('galleryStackContainer');
  const currentStack = activeStack === 'A' ? stackA : stackB;
  const nextStack = activeStack === 'A' ? stackB : stackA;

  // Build new stack
  buildStack(color, nextStack);

  // If first load (no content in current stack), just show it
  if (currentStack.children.length === 0) {
    buildStack(color, currentStack);
    currentStack.classList.remove('hidden');
    // Setup mobile IntersectionObserver
    setupMobileObserver();
    // Update swatches
    document.querySelectorAll('.pdp-swatch').forEach(s => {
      s.classList.toggle('active', s.dataset.color === color);
    });
    document.getElementById('colorLabel').textContent = c.name;
    return;
  }

  // Animation
  isAnimating = true;
  const isMobile = window.innerWidth <= 900;

  if (isMobile) {
    // Mobile: crossfade (no horizontal slide — would conflict with scroll-snap)
    currentStack.style.transition = 'opacity 0.3s ease';
    currentStack.style.opacity = '0';
    setTimeout(() => {
      currentStack.classList.add('hidden');
      currentStack.style.transition = '';
      currentStack.style.opacity = '';
      currentStack.innerHTML = '';
      nextStack.classList.remove('hidden');
      activeStack = activeStack === 'A' ? 'B' : 'A';
      isAnimating = false;
      setupMobileObserver();
    }, 300);
  } else {
    // Desktop: horizontal slide
    nextStack.classList.remove('hidden');
    nextStack.classList.add('slide-enter');
    // Force reflow
    nextStack.offsetHeight;

    currentStack.classList.add('sliding-out');
    nextStack.classList.remove('slide-enter');
    nextStack.classList.add('sliding-in');

    // Reset scroll
    container.scrollTop = 0;

    // Cleanup after transition
    currentStack.addEventListener('transitionend', function handler() {
      currentStack.removeEventListener('transitionend', handler);
      currentStack.classList.remove('sliding-out');
      currentStack.classList.add('hidden');
      currentStack.innerHTML = '';
      nextStack.classList.remove('sliding-in');
      activeStack = activeStack === 'A' ? 'B' : 'A';
      isAnimating = false;
      setupMobileObserver();
    }, { once: true });
  }

  // Update UI
  document.querySelectorAll('.pdp-swatch').forEach(s => {
    s.classList.toggle('active', s.dataset.color === color);
  });
  document.getElementById('colorLabel').textContent = c.name;
}

// ── Lightbox ──
let previousFocus = null;

function openLightbox(index) {
  const c = colors[currentColor];
  currentLightboxIndex = index;
  const lightbox = document.getElementById('lightbox');
  const img = document.getElementById('lightboxImg');
  const counter = document.getElementById('lightboxCounter');

  img.src = c.photos[index].src;
  img.alt = c.photos[index].alt;
  counter.textContent = (index + 1) + ' / ' + c.photos.length;

  previousFocus = document.activeElement;
  lightbox.classList.add('active');
  document.body.style.overflow = 'hidden';
  document.getElementById('lightboxClose').focus();
}

function closeLightbox() {
  const lightbox = document.getElementById('lightbox');
  lightbox.classList.remove('active');
  document.body.style.overflow = '';
  if (previousFocus) previousFocus.focus();
}

function navigateLightbox(dir) {
  const c = colors[currentColor];
  currentLightboxIndex = (currentLightboxIndex + dir + c.photos.length) % c.photos.length;
  const img = document.getElementById('lightboxImg');
  const counter = document.getElementById('lightboxCounter');

  img.style.opacity = '0';
  setTimeout(() => {
    img.src = c.photos[currentLightboxIndex].src;
    img.alt = c.photos[currentLightboxIndex].alt;
    counter.textContent = (currentLightboxIndex + 1) + ' / ' + c.photos.length;
    img.style.opacity = '1';
  }, 150);
}

// Lightbox event listeners
document.getElementById('lightboxClose').addEventListener('click', closeLightbox);
document.getElementById('lightboxPrev').addEventListener('click', () => navigateLightbox(-1));
document.getElementById('lightboxNext').addEventListener('click', () => navigateLightbox(1));

document.getElementById('lightbox').addEventListener('click', function(e) {
  if (e.target === this) closeLightbox();
});

document.addEventListener('keydown', function(e) {
  const lightbox = document.getElementById('lightbox');
  if (!lightbox.classList.contains('active')) return;
  if (e.key === 'Escape') closeLightbox();
  if (e.key === 'ArrowLeft') navigateLightbox(-1);
  if (e.key === 'ArrowRight') navigateLightbox(1);
  // Focus trap
  if (e.key === 'Tab') {
    const focusable = lightbox.querySelectorAll('button');
    const first = focusable[0];
    const last = focusable[focusable.length - 1];
    if (e.shiftKey && document.activeElement === first) {
      e.preventDefault();
      last.focus();
    } else if (!e.shiftKey && document.activeElement === last) {
      e.preventDefault();
      first.focus();
    }
  }
});

// ── Mobile touch swipe in lightbox ──
(function() {
  let touchStartX = 0;
  const lightbox = document.getElementById('lightbox');

  lightbox.addEventListener('touchstart', function(e) {
    touchStartX = e.changedTouches[0].screenX;
  }, { passive: true });

  lightbox.addEventListener('touchend', function(e) {
    const diff = e.changedTouches[0].screenX - touchStartX;
    if (Math.abs(diff) > 50) {
      navigateLightbox(diff > 0 ? -1 : 1);
    }
  }, { passive: true });
})();

// ── Mobile IntersectionObserver for dots ──
let mobileObserver = null;

function setupMobileObserver() {
  if (mobileObserver) mobileObserver.disconnect();

  const container = document.getElementById('galleryStackContainer');
  const dots = document.querySelectorAll('.gallery-dot');
  if (dots.length === 0) return;

  mobileObserver = new IntersectionObserver((entries) => {
    let bestEntry = null;
    entries.forEach(entry => {
      if (!bestEntry || entry.intersectionRatio > bestEntry.intersectionRatio) {
        bestEntry = entry;
      }
    });
    if (bestEntry && bestEntry.intersectionRatio > 0.5) {
      const photos = container.querySelectorAll('.gallery-photo');
      const index = Array.from(photos).indexOf(bestEntry.target);
      dots.forEach((d, i) => d.classList.toggle('active', i === index));
    }
  }, {
    root: container,
    threshold: 0.5
  });

  const currentStack = activeStack === 'A'
    ? document.getElementById('stackA')
    : document.getElementById('stackB');
  currentStack.querySelectorAll('.gallery-photo').forEach(photo => {
    mobileObserver.observe(photo);
  });
}

// Init
document.addEventListener('DOMContentLoaded', () => setColor('marine'));
```

- [ ] **Step 4: Remove old zoom JS**

**Note:** Line numbers have shifted after Step 3. Search by content, not line number.

Find and delete the entire zoom block. Search for the comment `// ── Zoom photo ──` and delete from that line through the closing `});` of the `mousemove` handler (15 lines total). The verbatim content to find and delete:

```javascript
// ── Zoom photo ──
const galleryMain = document.getElementById('galleryMain');
galleryMain.addEventListener('click', function(e) {
  this.classList.toggle('zoomed');
});
galleryMain.addEventListener('mousemove', function(e) {
  if (!this.classList.contains('zoomed')) return;
  const rect = this.getBoundingClientRect();
  const x = ((e.clientX - rect.left) / rect.width) * 100;
  const y = ((e.clientY - rect.top) / rect.height) * 100;
  const img = this.querySelector('.pdp-photo-wrap.active img');
  if (img) {
    img.style.transformOrigin = x + '% ' + y + '%';
  }
});
```

This functionality is now handled by the hover/lightbox listeners attached in `buildStack()`.

- [ ] **Step 5: Verify in browser**

Open `le-croisette.html` in a browser. Test:
1. Photos stack vertically in the left column
2. Info panel is sticky on the right while scrolling photos
3. Hover on a photo → slight zoom effect following cursor
4. Click a photo → lightbox opens with full-size image
5. Lightbox: arrows navigate, × closes, Escape closes, click outside closes
6. Click a different color swatch → stack slides left, new photos slide in from right
7. Resize to <900px → photos become horizontal carousel with dots

- [ ] **Step 6: Commit**

```bash
git add le-croisette.html
git commit -m "feat(croisette): scrollable stack gallery with lightbox and mobile carousel"
```

---

### Task 3: Le Cannes — Gallery CSS Rewrite

**Files:**
- Modify: `le-cannes.html:128-266` (gallery CSS section)
- Modify: `le-cannes.html:1169-1186` (zoom CSS section)

**Context:** Same CSS changes as Task 1, but for le-cannes.html. The CSS is identical — le-cannes had no SVG-specific CSS (`.pdp-svg-wrap`, `#pantalon-*` transitions) so that section is simply absent. The gallery CSS block to replace is shorter.

- [ ] **Step 1: Replace the gallery CSS block (lines 128–266)**

Delete everything from `/* ── GALERIE ── */` (line 128) through `.pdp-thumb-bleu  { background: #7A9BB0; }` (line 266). The next non-blank line is `/* ── INFOS PRODUIT ── */` (line 269).

Replace with the **exact same CSS** from Task 1, Step 1 (the full block from `/* ── GALERIE ── */` through the closing `@media` for mobile). Copy it verbatim.

- [ ] **Step 2: Delete the old zoom CSS block (lines 1169–1186)**

Delete the entire block from `/* ── ZOOM PHOTO ── */` (line 1169) through the closing `}` of `.pdp-photo-wrap img` (line 1186, just before `/* ── SCROLL ANIMATIONS ── */` on line 1188). This includes 4 rules: `.pdp-gallery-main` cursor, `.pdp-gallery-main.zoomed` cursor, `.pdp-gallery-main.zoomed .pdp-photo-wrap img` transform, and `.pdp-photo-wrap img` transition/transform-origin.

Do NOT add any replacement CSS — handled by the new gallery CSS and JS inline styles.

- [ ] **Step 3: Add sticky positioning to .pdp-info**

In the existing `.pdp-info` rule (line 270), add `position: sticky; top: 56px; height: calc(100vh - 56px);`.

Find:
```css
.pdp-info {
  padding: 3rem 3.5rem 4rem;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0;
}
```

Replace with:
```css
.pdp-info {
  position: sticky;
  top: 56px;
  height: calc(100vh - 56px);
  padding: 3rem 3.5rem 4rem;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0;
}
```

- [ ] **Step 4: Verify no CSS parse errors**

Open `le-cannes.html` in a browser and check the console for CSS errors.

- [ ] **Step 5: Commit**

```bash
git add le-cannes.html
git commit -m "style(cannes): replace gallery CSS with scrollable stack, lightbox, mobile carousel"
```

---

### Task 4: Le Cannes — Gallery HTML + JS Rewrite

**Files:**
- Modify: `le-cannes.html:1316-1339` (gallery HTML)
- Modify: `le-cannes.html:1782-1817` (setColor, setMainPhoto, DOMContentLoaded init)
- Modify: `le-cannes.html:1875-1889` (zoom JS)
- Add: lightbox HTML before `</body>` tag

**Context:** Same HTML + JS changes as Task 2, but adapted for le-cannes. Key differences:
- Product name is "Le Cannes" (not "Le Croisette")
- Colors are `sauge` and `bleu` (not `marine` and `sable`)
- Initial color is `sauge` (not `marine`)
- le-cannes has NO SVG fallback (simpler setColor)
- le-cannes has NO `currentColor` variable declaration (add it)

**Existing `colors` config for reference (do NOT modify):**
```javascript
const colors = {
  sauge: {
    name: 'Gris Sauge',
    galleryClass: 'color-sauge',
    photos: [
      { src: 'images/cannes-sauge-full.webp', alt: 'Vue complète' },
      { src: 'images/cannes-sauge-detail-epaule.jpeg', alt: 'Détail épaule' },
      { src: 'images/cannes-sauge-detail-boutons.jpeg', alt: 'Détail boutons' }
    ]
  },
  bleu: {
    name: 'Bleu Clair',
    galleryClass: 'color-bleu',
    photos: [
      { src: 'images/cannes-bleu-full.webp', alt: 'Vue complète' },
      { src: 'images/cannes-bleu-detail-epaule.jpeg', alt: 'Détail épaule' },
      { src: 'images/cannes-bleu-detail-boutons.jpeg', alt: 'Détail boutons' }
    ]
  }
};
```

- [ ] **Step 1: Replace gallery HTML**

Delete all lines from `  <!-- GALERIE -->` up to and including the closing `  </div>` of `.pdp-gallery` (the line just before `  <!-- INFOS -->`). In the original file this spans lines 1316–1339, but line numbers may have shifted after Task 3 CSS edits.

Replace with:
```html
  <!-- GALERIE -->
  <div class="pdp-gallery">
    <div class="gallery-stack-container" id="galleryStackContainer">
      <div class="gallery-stack" id="stackA"></div>
      <div class="gallery-stack hidden" id="stackB"></div>
    </div>
    <div class="gallery-dots" id="galleryDots"></div>
  </div>
```

- [ ] **Step 2: Add lightbox HTML before `</body>`**

Just before `</body>` (but after the closing `</script>` tag), add:

```html
<!-- LIGHTBOX -->
<div class="lightbox-overlay" id="lightbox">
  <button class="lightbox-close" id="lightboxClose" aria-label="Fermer">&times;</button>
  <button class="lightbox-prev" id="lightboxPrev" aria-label="Photo précédente">&lsaquo;</button>
  <button class="lightbox-next" id="lightboxNext" aria-label="Photo suivante">&rsaquo;</button>
  <img class="lightbox-img" id="lightboxImg" src="" alt="">
  <span class="lightbox-counter" id="lightboxCounter"></span>
</div>
```

- [ ] **Step 3: Add `currentColor` variable and replace gallery JS**

Le-cannes has no `currentColor` variable. Find `let selectedSize = null;` (line 1780) and add `let currentColor = 'sauge';` before it.

Then delete from `function setColor(color) {` (line 1782) through `document.addEventListener('DOMContentLoaded', () => setColor('sauge'));` (line 1817).

Replace with the following complete JS block:

```javascript
let activeStack = 'A';
let isAnimating = false;
let currentLightboxIndex = 0;

function buildStack(color, targetStack) {
  const c = colors[color];
  targetStack.innerHTML = '';

  c.photos.forEach((photo, i) => {
    const div = document.createElement('div');
    div.className = 'gallery-photo';

    if (i === 0) {
      const badge = document.createElement('span');
      badge.className = 'gallery-badge';
      badge.textContent = 'Confectionné en France';
      div.appendChild(badge);
    }

    const img = document.createElement('img');
    img.src = photo.src;
    img.alt = 'Le Cannes — ' + photo.alt;
    if (i > 0) img.loading = 'lazy';

    img.onerror = function() {
      this.style.display = 'none';
      this.parentElement.classList.add('img-error');
    };

    div.addEventListener('mouseenter', function() {
      img.style.transform = 'scale(1.5)';
    });
    div.addEventListener('mousemove', function(e) {
      const rect = div.getBoundingClientRect();
      const x = ((e.clientX - rect.left) / rect.width) * 100;
      const y = ((e.clientY - rect.top) / rect.height) * 100;
      img.style.transformOrigin = x + '% ' + y + '%';
    });
    div.addEventListener('mouseleave', function() {
      img.style.transform = 'scale(1)';
    });

    div.addEventListener('click', function() {
      openLightbox(i);
    });

    div.appendChild(img);
    targetStack.appendChild(div);
  });

  updateDots(c.photos.length);
}

function updateDots(count) {
  const dotsContainer = document.getElementById('galleryDots');
  dotsContainer.innerHTML = '';
  for (let i = 0; i < count; i++) {
    const dot = document.createElement('button');
    dot.className = 'gallery-dot' + (i === 0 ? ' active' : '');
    dot.setAttribute('aria-label', 'Photo ' + (i + 1));
    dotsContainer.appendChild(dot);
  }
}

function setColor(color) {
  if (isAnimating) return;
  currentColor = color;
  const c = colors[color];

  const stackA = document.getElementById('stackA');
  const stackB = document.getElementById('stackB');
  const container = document.getElementById('galleryStackContainer');
  const currentStack = activeStack === 'A' ? stackA : stackB;
  const nextStack = activeStack === 'A' ? stackB : stackA;

  buildStack(color, nextStack);

  if (currentStack.children.length === 0) {
    buildStack(color, currentStack);
    currentStack.classList.remove('hidden');
    setupMobileObserver();
    document.querySelectorAll('.pdp-swatch').forEach(s => {
      s.classList.toggle('active', s.dataset.color === color);
    });
    document.getElementById('colorLabel').textContent = c.name;
    return;
  }

  isAnimating = true;
  const isMobile = window.innerWidth <= 900;

  if (isMobile) {
    currentStack.style.transition = 'opacity 0.3s ease';
    currentStack.style.opacity = '0';
    setTimeout(() => {
      currentStack.classList.add('hidden');
      currentStack.style.transition = '';
      currentStack.style.opacity = '';
      currentStack.innerHTML = '';
      nextStack.classList.remove('hidden');
      activeStack = activeStack === 'A' ? 'B' : 'A';
      isAnimating = false;
      setupMobileObserver();
    }, 300);
  } else {
    nextStack.classList.remove('hidden');
    nextStack.classList.add('slide-enter');
    nextStack.offsetHeight;

    currentStack.classList.add('sliding-out');
    nextStack.classList.remove('slide-enter');
    nextStack.classList.add('sliding-in');

    container.scrollTop = 0;

    currentStack.addEventListener('transitionend', function handler() {
      currentStack.removeEventListener('transitionend', handler);
      currentStack.classList.remove('sliding-out');
      currentStack.classList.add('hidden');
      currentStack.innerHTML = '';
      nextStack.classList.remove('sliding-in');
      activeStack = activeStack === 'A' ? 'B' : 'A';
      isAnimating = false;
      setupMobileObserver();
    }, { once: true });
  }

  document.querySelectorAll('.pdp-swatch').forEach(s => {
    s.classList.toggle('active', s.dataset.color === color);
  });
  document.getElementById('colorLabel').textContent = c.name;
}

// ── Lightbox ──
let previousFocus = null;

function openLightbox(index) {
  const c = colors[currentColor];
  currentLightboxIndex = index;
  const lightbox = document.getElementById('lightbox');
  const img = document.getElementById('lightboxImg');
  const counter = document.getElementById('lightboxCounter');

  img.src = c.photos[index].src;
  img.alt = c.photos[index].alt;
  counter.textContent = (index + 1) + ' / ' + c.photos.length;

  previousFocus = document.activeElement;
  lightbox.classList.add('active');
  document.body.style.overflow = 'hidden';
  document.getElementById('lightboxClose').focus();
}

function closeLightbox() {
  const lightbox = document.getElementById('lightbox');
  lightbox.classList.remove('active');
  document.body.style.overflow = '';
  if (previousFocus) previousFocus.focus();
}

function navigateLightbox(dir) {
  const c = colors[currentColor];
  currentLightboxIndex = (currentLightboxIndex + dir + c.photos.length) % c.photos.length;
  const img = document.getElementById('lightboxImg');
  const counter = document.getElementById('lightboxCounter');

  img.style.opacity = '0';
  setTimeout(() => {
    img.src = c.photos[currentLightboxIndex].src;
    img.alt = c.photos[currentLightboxIndex].alt;
    counter.textContent = (currentLightboxIndex + 1) + ' / ' + c.photos.length;
    img.style.opacity = '1';
  }, 150);
}

document.getElementById('lightboxClose').addEventListener('click', closeLightbox);
document.getElementById('lightboxPrev').addEventListener('click', () => navigateLightbox(-1));
document.getElementById('lightboxNext').addEventListener('click', () => navigateLightbox(1));

document.getElementById('lightbox').addEventListener('click', function(e) {
  if (e.target === this) closeLightbox();
});

document.addEventListener('keydown', function(e) {
  const lightbox = document.getElementById('lightbox');
  if (!lightbox.classList.contains('active')) return;
  if (e.key === 'Escape') closeLightbox();
  if (e.key === 'ArrowLeft') navigateLightbox(-1);
  if (e.key === 'ArrowRight') navigateLightbox(1);
  if (e.key === 'Tab') {
    const focusable = lightbox.querySelectorAll('button');
    const first = focusable[0];
    const last = focusable[focusable.length - 1];
    if (e.shiftKey && document.activeElement === first) {
      e.preventDefault();
      last.focus();
    } else if (!e.shiftKey && document.activeElement === last) {
      e.preventDefault();
      first.focus();
    }
  }
});

(function() {
  let touchStartX = 0;
  const lightbox = document.getElementById('lightbox');

  lightbox.addEventListener('touchstart', function(e) {
    touchStartX = e.changedTouches[0].screenX;
  }, { passive: true });

  lightbox.addEventListener('touchend', function(e) {
    const diff = e.changedTouches[0].screenX - touchStartX;
    if (Math.abs(diff) > 50) {
      navigateLightbox(diff > 0 ? -1 : 1);
    }
  }, { passive: true });
})();

let mobileObserver = null;

function setupMobileObserver() {
  if (mobileObserver) mobileObserver.disconnect();

  const container = document.getElementById('galleryStackContainer');
  const dots = document.querySelectorAll('.gallery-dot');
  if (dots.length === 0) return;

  mobileObserver = new IntersectionObserver((entries) => {
    let bestEntry = null;
    entries.forEach(entry => {
      if (!bestEntry || entry.intersectionRatio > bestEntry.intersectionRatio) {
        bestEntry = entry;
      }
    });
    if (bestEntry && bestEntry.intersectionRatio > 0.5) {
      const photos = container.querySelectorAll('.gallery-photo');
      const index = Array.from(photos).indexOf(bestEntry.target);
      dots.forEach((d, i) => d.classList.toggle('active', i === index));
    }
  }, {
    root: container,
    threshold: 0.5
  });

  const currentStack = activeStack === 'A'
    ? document.getElementById('stackA')
    : document.getElementById('stackB');
  currentStack.querySelectorAll('.gallery-photo').forEach(photo => {
    mobileObserver.observe(photo);
  });
}

document.addEventListener('DOMContentLoaded', () => setColor('sauge'));
```

- [ ] **Step 4: Remove old zoom JS**

**Note:** Line numbers have shifted after Step 3. Search by content.

Find and delete the entire zoom block. Search for `// ── Zoom photo ──` and delete from that line through the closing `});` of the `mousemove` handler. The verbatim content to find and delete:

```javascript
// ── Zoom photo ──
const galleryMain = document.getElementById('galleryMain');
galleryMain.addEventListener('click', function(e) {
  this.classList.toggle('zoomed');
});
galleryMain.addEventListener('mousemove', function(e) {
  if (!this.classList.contains('zoomed')) return;
  const rect = this.getBoundingClientRect();
  const x = ((e.clientX - rect.left) / rect.width) * 100;
  const y = ((e.clientY - rect.top) / rect.height) * 100;
  const img = this.querySelector('.pdp-photo-wrap.active img');
  if (img) {
    img.style.transformOrigin = x + '% ' + y + '%';
  }
});
```

- [ ] **Step 5: Verify in browser**

Open `le-cannes.html` in a browser. Run the same tests as Task 2 Step 5:
1. Photos stack vertically, info panel sticky
2. Hover zoom, click lightbox
3. Color switch slides
4. Mobile carousel with dots

- [ ] **Step 6: Commit**

```bash
git add le-cannes.html
git commit -m "feat(cannes): scrollable stack gallery with lightbox and mobile carousel"
```
