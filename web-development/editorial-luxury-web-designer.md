---
name: editorial-luxury-web-designer
description: Design ultra-refined, haute-couture editorial websites, luxury brand showcases, and art-directed digital monographs. Use this skill when building high-fashion, boutique, luxury architecture, fine fragrance, or editorial media websites requiring graceful typography, expansive whitespace, cinematic imagery, subtle kinetic reveals, and bespoke understated elegance.
---

# Editorial & Luxury Web Designer 🏛️

A skill for creating museum-grade, haute-couture, and high-end editorial digital experiences. This skill discards the noisy, template-driven conventions of commodity SaaS websites in favor of timeless editorial typography, architectural whitespace, bespoke layout pacing, and quiet digital sophistication.

---

## 💎 The Philosophy of Digital Luxury

True digital luxury is defined by **restraint, precision, proportion, and pacing**. It evokes the feeling of turning pages in an archival art monograph or exploring an exclusive Parisian gallery.

### 1. The 5 Tenets of Editorial Design
1. **Generous Asymmetry & Whitespace**: Luxury breathes. Do not pack every pixel with cards or banners. Give content wide margins (`8vw` to `15vw`), intentional asymmetrical alignments, and room to resonate.
2. **Editorial Typography Pairings**:
   - Primary Display (Serif/Architectural): `Cormorant Garamond`, `Playfair Display`, `Italiana`, `Cinzel`, `Bodoni Moda`, `Ogg`, or `Prata`.
   - Secondary / Body (Warm Sans or Humanist): `Plus Jakarta Sans` (300/400 light weights), `Inter` (tracking: 0.02em), `Jost`, or `Cinzel Decorative` for subtle monograms.
   - Micro-Meta / Numbers: High tracking uppercase subheadings (`font-size: 0.75rem; letter-spacing: 0.25em; text-transform: uppercase;`).
3. **Muted, Tactile Earth & Mineral Palettes**:
   - Palette Base: Alabaster (`#FBFBFA`), Pure Bone (`#F5F3EF`), Travertine (`#EAE6DF`), Soft Charcoal (`#1C1B1A`), Midnight Obsidian (`#0F0F10`), Warm Champagne (`#D7C4A8`), Smoked Sage (`#8A9A86`).
   - Strict rule: No primary synthetic colors (no fluorescent blues, electric purples, or harsh reds).
4. **Cinematic Aspect Ratios & Framing**:
   - Golden ratios (`1.618`), vertical portrait framing (`4:5`, `3:4`), ultra-wide panoramic ribbons (`21:9`).
   - Subtle duotone overlays or film-grain textures (`mix-blend-mode: multiply` or `overlay`).
5. **Slow, Fluid Motion Choreography**:
   - Easing curves: Cubic-bezier deceleration (`cubic-bezier(0.19, 1, 0.22, 1)` or `cubic-bezier(0.25, 1, 0.5, 1)`).
   - Smooth text-reveal masks (lines slide up from invisible overflow containers).
   - Gentle image zoom on hover (`transform: scale(1.04)` over `1.2s`).

---

## 📐 Structural Patterns & Layout Archetypes

### 1. The Monograph Hero Header
Unlike conventional SaaS headers with big center-aligned pill buttons, an editorial hero uses asymmetric, book-cover composition:
- Large oversized title split across lines with contrasting weights (e.g., italic serif paired with ultra-light sans).
- Volume / Issue number or geographic coordinates in micro-tracking uppercase (`01 / ARCHIVE COLLECTION • 2026`).
- Floating single image anchor breaking the grid margin.

### 2. Editorial Gallery Index (Split Column)
```html
<section class="editorial-showcase">
  <div class="editorial-sticky-meta">
    <span class="collection-tag">VOL. IV — CURATION</span>
    <h2 class="editorial-heading">Silent Proportions in Contemporary Concrete</h2>
    <p class="editorial-summary">An architectural study of light diffusion across raw Brutalist structures in Kyoto and Milan.</p>
    <a href="#catalogue" class="editorial-link">Request the Monograph &mdash;</a>
  </div>
  <div class="editorial-gallery-scroll">
    <article class="monograph-item">
      <div class="image-frame">
        <img src="path/to/curated-image-1.jpg" alt="Kyoto Pavilion Study" />
      </div>
      <div class="caption-row">
        <span class="index">Fig. 01</span>
        <span class="title">Pavilion at Morning Dusk</span>
      </div>
    </article>
  </div>
</section>
```

### 3. CSS Architecture for Editorial Elegance
```css
:root {
  --font-serif: 'Cormorant Garamond', Georgia, serif;
  --font-sans: 'Plus Jakarta Sans', -apple-system, sans-serif;
  --color-canvas: #F8F7F4;
  --color-ink: #181715;
  --color-muted: #7A7771;
  --color-accent: #B8976C;
  --transition-smooth: 1.2s cubic-bezier(0.19, 1, 0.22, 1);
}

body {
  background-color: var(--color-canvas);
  color: var(--color-ink);
  font-family: var(--font-sans);
  -webkit-font-smoothing: antialiased;
}

.editorial-heading {
  font-family: var(--font-serif);
  font-weight: 300;
  font-size: clamp(2.5rem, 6vw, 5.5rem);
  line-height: 1.05;
  letter-spacing: -0.02em;
}

.editorial-link {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  color: var(--color-ink);
  text-decoration: none;
  position: relative;
  padding-bottom: 4px;
}

.editorial-link::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 1px;
  background-color: var(--color-ink);
  transform: scaleX(0);
  transform-origin: right;
  transition: transform 0.6s cubic-bezier(0.19, 1, 0.22, 1);
}

.editorial-link:hover::after {
  transform: scaleX(1);
  transform-origin: left;
}
```

---

## 🚫 Luxury Anti-Patterns

1. **No Cluttered Sticky Toolbars**: Avoid sticky navigation bars packed with 8 links, avatar icons, search bars, and shiny glowing CTA pills. Keep navbars gossamer-thin, floating, or hidden behind an intentional minimalist drawer.
2. **No Emojis or Cartoon 3D Assets**: Emojis ruin high-end elegance instantly. Use delicate SVG hairline icons or no icons at all.
3. **No Heavy Dropshadows or High-Saturation Gradients**: Never use saturated blue/purple gradients or heavy card shadows. Define boundaries through hairline borders (`1px solid rgba(0,0,0,0.08)`) or whitespace contrast.
4. **Avoid Fast, Jerky Transitions**: All micro-interactions should glide smoothly (`0.6s` to `1.2s`).

---

## 📋 Quality Verification Checklist

- [ ] Typography uses a distinguished, high-contrast serif (`Cormorant`, `Bodoni`, or `Playfair`) paired with disciplined light sans-serif body text.
- [ ] Tracking on uppercase labels is generous (`0.15em` to `0.3em`).
- [ ] Whitespace between major sections is expansive (`120px` to `200px` on desktop).
- [ ] Image hover effects utilize slow, elegant scale transitions without frame overflow.
- [ ] Color scheme uses harmonious architectural tones (sand, bone, slate, linen, deep bronze).
- [ ] Line lengths for body copy never exceed 65 characters (`max-width: 60ch`) for supreme reading comfort.
