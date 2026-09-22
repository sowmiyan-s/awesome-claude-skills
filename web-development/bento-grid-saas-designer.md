---
name: bento-grid-saas-designer
description: Architect high-converting modern SaaS landing pages using Apple- and Linear-style Bento Grid layouts. Use this skill when creating technology landing pages, feature showcases, product matrixes, interactive feature playgrounds, and modern glassmorphic web dashboards with asymmetric card grids, dynamic spans, frosted glass layers, micro-interactions, and conversion-optimized visual hierarchy.
---

# Bento Grid & SaaS Landing Page Specialist 🍱

A specialized skill for designing and building state-of-the-art SaaS marketing pages and feature showcases utilizing **Bento Grid Architecture** (popularized by Apple keynote slides, Linear, Stripe, and Vercel). This skill organizes complex product features into harmonious, modular, and visually irresistible visual tiles.

---

## 💎 The Anatomy of an Elite Bento Grid

A Bento Grid is not just a standard 3-column card row. It is an asymmetric mosaic where different cards command visual weight according to their importance, featuring interactive micro-previews rather than static text.

### 1. Grid Sizing & Asymmetry Archetypes
```
┌──────────────────────────────────────┬───────────────────┐
│                                      │                   │
│   CARD A: Hero Showcase              │   CARD B: Stat    │
│   (col-span-2 / row-span-2)          │   (col-span-1)    │
│   Interactive dynamic preview /      ├───────────────────┤
│   Animated graph or workflow         │   CARD C: Metric  │
│                                      │   (col-span-1)    │
├───────────────────┬──────────────────┴───────────────────┤
│                   │                                      │
│   CARD D: Mini    │   CARD E: Deep Integration           │
│   (col-span-1)    │   (col-span-2)                       │
│   Icon + Speed    │   Code snippet or partner badges     │
│                   │                                      │
└───────────────────┴──────────────────────────────────────┘
```

### 2. The 4 Essential Card Archetypes
1. **The Hero Flagship Card** (`col-span-2` or `col-span-3`): Houses the centerpiece value proposition with an interactive UI simulation (e.g., interactive toggle, live search filter preview, real-time code snippet runner).
2. **The Metric / Velocity Card**: Showcases a single giant number (`99.999%`, `<12ms`, `10x`) with a live pulse indicator or miniature sparkline chart.
3. **The Workflow / Integration Card**: Shows animated node connections, tool logos floating seamlessly, or clean keyboard shortcuts.
4. **The Social Proof / Trust Card**: Micro-testimonials, live customer activity avatar stacks, or SOC-2 / ISO compliance badges.

---

## 🎨 Visual Aesthetics & Micro-Detailing

### 1. Glassmorphism & Radial Spotlight Gradients
Modern bento cards use subtle gradient borders and cursor-following spotlights:
```css
:root {
  --bento-bg: rgba(18, 22, 34, 0.7);
  --bento-border: rgba(255, 255, 255, 0.08);
  --bento-border-hover: rgba(255, 255, 255, 0.22);
  --accent-gradient: linear-gradient(135deg, #6366F1 0%, #A855F7 100%);
}

.bento-card {
  background: var(--bento-bg);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid var(--bento-border);
  border-radius: 20px;
  padding: 2rem;
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  transition: border-color 0.3s ease, transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

.bento-card:hover {
  border-color: var(--bento-border-hover);
  transform: translateY(-2px);
}

/* Subtle inner top-edge highlight for realistic glass depth */
.bento-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 10%;
  right: 10%;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
}
```

### 2. Responsive CSS Grid Blueprint
```css
.bento-grid {
  display: grid;
  grid-template-columns: repeat(1, 1fr);
  gap: 1.5rem;
  max-width: 1200px;
  margin: 0 auto;
}

@media (min-width: 768px) {
  .bento-grid {
    grid-template-columns: repeat(3, 1fr);
  }
  .bento-card.span-2 {
    grid-column: span 2;
  }
  .bento-card.span-3 {
    grid-column: span 3;
  }
  .bento-card.row-2 {
    grid-row: span 2;
  }
}
```

### 3. Typography & Hierarchy
- **Headline Font**: `Inter Display`, `Plus Jakarta Sans`, `Cabinet Grotesk`, or `Geist Sans`.
- **Card Subheadings**: `font-size: 1.15rem; font-weight: 600; letter-spacing: -0.02em;`
- **Body Copy**: High legibility, neutral grey (`#94A3B8`), `line-height: 1.6`. Keep text concise (2-3 sentences max per bento card).

---

## 🚫 Common SaaS Landing Page Mistakes

1. **Card Uniformity (The "Box Grid" Trap)**: Making every card the exact same square with an icon and a paragraph. Bento grids derive their beauty from intentional asymmetry and varied contents.
2. **Passive Text Dumps**: Relying purely on marketing adjectives ("Super fast, intuitive, powerful"). Replace passive descriptions with concrete interactive UI representations (e.g., actual sliders, toggle switches, or micro-charts).
3. **Low Contrast on Glass**: Frosted cards must have dark or light background contrast that ensures text readability (`rgba(255, 255, 255, 0.95)` on dark mode cards).
4. **Missing Conversion Flow**: Every bento section should seamlessly guide the eye toward the primary Call to Action (CTA button, free trial signup, or pricing table).

---

## 📋 Bento Grid Launch Checklist

- [ ] Grid uses asymmetric column and row spans (`span-2`, `span-3`) to emphasize primary product pillars.
- [ ] Cards include tangible UI artifacts (code blocks, animated toggle switches, miniature dashboard cards).
- [ ] Radial gradient spotlight effect or subtle hairline glass border highlights implemented.
- [ ] Seamless mobile collapse: grid breaks into intuitive single-column vertical flow on small viewports.
- [ ] Performance optimized: avoid heavy unoptimized videos inside cards; use lightweight SVG, CSS canvas, or Lottie animations.
