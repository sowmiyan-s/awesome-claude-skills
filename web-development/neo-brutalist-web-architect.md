---
name: neo-brutalist-web-architect
description: Craft high-energy, unapologetically bold Neo-Brutalist and Retro-Modern websites. Use this skill when building websites, landing pages, or web apps with tactile high-contrast aesthetics, thick borders, hard offset drop shadows, vibrant pop palettes, sticker elements, quirky marquees, and tactile interactive micro-animations.
---

# Neo-Brutalist Web Architect & Designer ⚡

A skill for designing and engineering high-impact, character-rich Neo-Brutalist web experiences (in the lineage of Gumroad, Figma's brand design, Retro-Computing, and contemporary indie creative studios). This skill transforms plain or generic UI into tactile, vibrant, and unforgettable digital experiences.

---

## 🎨 Aesthetic DNA of Neo-Brutalism

Neo-brutalism marries the raw, functional honesty of classical architectural brutalism with high-saturation pop art, modern micro-interactions, and accessible digital typography.

### 1. Visual Signatures
- **Hard Borders**: High-contrast, deliberate borders (typically `2px` to `4px` solid `#000000` or deep dark tones). No soft, blurry, washed-out borders.
- **Hard Drop Shadows (No Blur)**: Crisp geometric shadows offset diagonally with zero blur radius:
  ```css
  /* Canonical Neo-Brutalist Shadow */
  box-shadow: 4px 4px 0px #000000;
  /* Hover / Active states */
  transition: transform 0.15s cubic-bezier(0.2, 0, 0, 1), box-shadow 0.15s cubic-bezier(0.2, 0, 0, 1);
  ```
- **Physical "Tactile Press" Interaction**:
  ```css
  .neo-button:hover {
    transform: translate(-2px, -2px);
    box-shadow: 6px 6px 0px #000000;
  }
  .neo-button:active {
    transform: translate(2px, 2px);
    box-shadow: 2px 2px 0px #000000;
  }
  ```
- **Vibrant Unapologetic Palettes**:
  - Primary canvas: Cream / Paper white (`#FFFDF8` or `#F4F0EA`), Canary yellow (`#FFE600`), Electric lavender (`#C8ACD6` / `#B8A1E8`), Mint green (`#7DFFB3`), Bubblegum pink (`#FF90E8`), Safety hazard orange (`#FF6B00`), Sky blue (`#70CFFF`).
  - Dark mode variation: Deep charcoal canvas (`#121212`), high-voltage neon borders and fills (`#00FFA3`, `#FF3366`, `#FFE600`), high-contrast white shadows.

### 2. Typography & Hierarchy
- **Header Font Families**: Punchy, bold grotesques or geometric display fonts:
  - *Google Fonts*: `Syne` (800 weight), `Clash Display`, `Space Grotesk`, `Cabinet Grotesk`, `Archivo Black`, `Plus Jakarta Sans` (800).
- **Body & Data Font Families**: Monospace or clean readable grotesques:
  - `Space Mono`, `JetBrains Mono`, `DM Mono`, `Inter`.
- **Text Badges & Tags**: Caps, uppercase letter-spacing (`0.08em`), encased in pill or rectangular pill-tags with black outlines.

### 3. Decorative Elements
- **Stickers & Badges**: Rotated badges (`transform: rotate(-3deg);`), starbursts, asterisk symbols (`✱`, `★`, `✦`), smiley icons, and retro stamps.
- **Continuous Marquee Tickers**: Smooth infinite horizontal banners declaring key value props, news, or client lists with alternating background fills.
- **Exposed Grid Lines & Dividers**: Solid black grid lines separating sections rather than subtle background color shifts.

---

## 🛠️ Code Implementation Guidelines

### Base Tokens (CSS Variables)
```css
:root {
  --border-width: 3px;
  --border-color: #000000;
  --border-radius: 8px; /* Or 0px for ultra-raw brutalism */
  
  --shadow-sm: 2px 2px 0px var(--border-color);
  --shadow-md: 4px 4px 0px var(--border-color);
  --shadow-lg: 8px 8px 0px var(--border-color);

  --bg-primary: #FFFDF8;
  --color-accent-yellow: #FFE600;
  --color-accent-pink: #FF90E8;
  --color-accent-cyan: #63E6E2;
  --color-accent-green: #7DFFB3;
  --color-accent-orange: #FF6633;
}
```

### Component Patterns

#### 1. Neo-Brutalist Card
```html
<div class="neo-card">
  <div class="neo-badge">HOT FEATURE</div>
  <h3 class="neo-card-title">Zero-Lag Synthesis</h3>
  <p class="neo-card-body">Direct streaming pipelines with sub-50ms latency across edge regions.</p>
  <button class="neo-btn">Deploy Now ➔</button>
</div>
```
```css
.neo-card {
  background: #FFFFFF;
  border: var(--border-width) solid var(--border-color);
  border-radius: var(--border-radius);
  box-shadow: var(--shadow-md);
  padding: 1.75rem;
  position: relative;
  transition: all 0.2s cubic-bezier(0.16, 1, 0.3, 1);
}

.neo-card:hover {
  transform: translate(-3px, -3px);
  box-shadow: var(--shadow-lg);
}

.neo-badge {
  display: inline-block;
  background: var(--color-accent-yellow);
  border: 2px solid var(--border-color);
  padding: 0.25rem 0.65rem;
  font-family: 'Space Mono', monospace;
  font-weight: 700;
  font-size: 0.75rem;
  letter-spacing: 0.05em;
  margin-bottom: 1rem;
}
```

#### 2. Infinite Marquee
```css
.neo-marquee {
  display: flex;
  overflow: hidden;
  user-select: none;
  border-top: var(--border-width) solid var(--border-color);
  border-bottom: var(--border-width) solid var(--border-color);
  background: var(--color-accent-yellow);
  padding: 0.75rem 0;
}

.neo-marquee-track {
  display: flex;
  flex-shrink: 0;
  min-width: 100%;
  animation: scroll-marquee 20s linear infinite;
  gap: 2rem;
}

@keyframes scroll-marquee {
  from { transform: translateX(0); }
  to { transform: translateX(-100%); }
}
```

---

## 🚫 Common Pitfalls & Anti-Patterns

1. **Do Not Add Soft Gradients or Gaussian Blurs**: Neo-brutalism relies on crisp, distinct geometry. Avoid `backdrop-filter: blur()`, diffuse shadows (`box-shadow: 0 10px 25px rgba(0,0,0,0.1)`), or pastel gradients.
2. **Do Not Forget Accessibility**: Ensure text contrasts exceed WCAG AAA standards. Black text (`#000000`) on yellow, mint, cyan, or white cards delivers pristine legibility.
3. **Do Not Overcrowd Without Hierarchy**: High energy does not mean chaos. Maintain generous padding inside cards, strict grid alignment, and readable line heights (`1.5` - `1.65`).
4. **Avoid Generic Rounded "Puffy" UI**: Keep border-radius modest (`0px` for pure raw brutalism, `4px` - `12px` for modern neo-brutalism). Never use full circular `9999px` capsules for rectangular content containers.

---

## 📋 Execution Checklist

- [ ] Clear visual hierarchy with intentional accent color pairings (max 3 accents per view).
- [ ] Crisp non-blurred box shadows (`#000` with 0px blur radius).
- [ ] Tactile hover and active states on all buttons, links, and cards.
- [ ] Punchy display headers (`Syne`, `Clash Display`, or `Space Grotesk`) paired with mono accents.
- [ ] Interactive marquee or ticker with pause-on-hover accessibility.
- [ ] Mobile responsiveness with adjusted shadow offsets (`2px 2px` on small screens to prevent clipping).
