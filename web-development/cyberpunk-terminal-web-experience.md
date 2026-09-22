---
name: cyberpunk-terminal-web-experience
description: Architect high-tech, futuristic Cyberpunk, Sci-Fi HUD, and Retro-Terminal web applications. Use this skill when building developer-focused tooling portals, security dashboards, Web3 experiences, hacker aesthetic portfolios, and tactile command-line interface (CLI) websites with scanlines, phosphor glows, telemetry data grids, and interactive terminal consoles.
---

# Cyberpunk & Terminal Web Experience Architect 📟

A specialized skill for engineering immersive Cyberpunk, Sci-Fi Telemetry, and Retro-Terminal web interfaces. Perfect for devtools, ethical hacking portals, low-level systems documentation, space/aerospace dashboards, and cybernetic digital portfolios.

---

## ⚡ Visual Mechanics & Aesthetics

Cyberpunk and terminal design is rooted in the functional aesthetics of military aviation HUDs, UNIX command prompts, CRT monitors, and dark-mode telemetry centers.

### 1. Color Foundations & Illumination
- **Void Canvas**: Absolute obsidian (`#08080C`), deep synthetic slate (`#0B0E14`), or deep tactical grey (`#0F141C`).
- **Phosphor Accent Luminescence**:
  - Matrix / Phosphor Green: `#00FF66` or `#39FF14`
  - Cyber Cyan / Neon Ice: `#00F0FF` or `#00E5FF`
  - Hazard Amber / Solar Flare: `#FFB300` or `#FF9100`
  - Glitch Magenta / Synth Pink: `#FF0055` or `#FA1E79`
- **Subtle Glow Effects**:
  ```css
  /* Controlled phosphor text bloom */
  text-shadow: 0 0 6px rgba(0, 240, 255, 0.6), 0 0 16px rgba(0, 240, 255, 0.2);
  /* Laser hairline border bloom */
  box-shadow: 0 0 10px rgba(0, 255, 102, 0.25), inset 0 0 10px rgba(0, 255, 102, 0.1);
  ```

### 2. Typography & Code Symbolism
- **Primary Typography**: Monospace code families engineered for precision:
  - `JetBrains Mono`, `Fira Code`, `Share Tech Mono`, `Space Mono`, `VT323` (for retro 80s terminal accents).
- **HUD Micro-Labels**:
  - `SYS.ONLINE // PORT: 8080`, `LATENCY: 14MS`, `MEMORY: 412/1024 MB`, `ENCRYPTION: AES-256-GCM`.
- **ASCII Art Headers & Framing**:
  - ASCII box-drawing borders (`┌─┐`, `└─┘`, `│`), diagnostic status bars (`[████████░░░] 78%`), and retro ASCII badges.

### 3. Tactical CRT & Glitch Micro-Effects
- **Scanlines**: Light CSS linear-gradient scanline overlay covering the canvas:
  ```css
  .scanline-overlay {
    background: linear-gradient(
      rgba(18, 16, 16, 0) 50%, 
      rgba(0, 0, 0, 0.35) 50%
    );
    background-size: 100% 4px;
    pointer-events: none;
  }
  ```
- **Flicker / Glitch on Hover**: Text splitting or slight chromatic aberration (`text-shadow: -1.5px 0 #FF0055, 1.5px 0 #00F0FF;`) triggered on interactive hover.

---

## 💻 Interactive Terminal & HUD Blueprint

### 1. Interactive CLI Terminal Component
```html
<div class="terminal-window">
  <div class="terminal-header">
    <div class="terminal-lights">
      <span class="light red"></span>
      <span class="light amber"></span>
      <span class="light green"></span>
    </div>
    <span class="terminal-title">root@orbit-relay: ~/telemetry</span>
    <span class="terminal-status">[SECURE_TLS]</span>
  </div>
  <div class="terminal-body" id="terminalOutput">
    <p class="line"><span class="prompt">$</span> systemctl status quantum-mesh.service</p>
    <p class="line success"><span class="bullet">●</span> quantum-mesh.service - High-Velocity Distributed Pipeline</p>
    <p class="line dim">   Loaded: loaded (/etc/systemd/system/quantum-mesh.service; enabled)</p>
    <p class="line dim">   Active: active (running) since Tue 2026-09-22 08:14:02 UTC; 41h ago</p>
    <p class="line"><span class="prompt">$</span> <span class="typing-cursor">_</span></p>
  </div>
</div>
```

### 2. Styling System for Sci-Fi HUD
```css
:root {
  --bg-dark: #07090E;
  --panel-bg: rgba(14, 19, 31, 0.85);
  --cyan-bright: #00F0FF;
  --cyan-dim: #0099AA;
  --green-glow: #00FF66;
  --amber-alert: #FFB000;
  --font-mono: 'JetBrains Mono', 'Fira Code', monospace;
  --border-hud: 1px solid rgba(0, 240, 255, 0.3);
}

.terminal-window {
  background: var(--panel-bg);
  border: var(--border-hud);
  backdrop-filter: blur(12px);
  border-radius: 4px;
  box-shadow: 0 0 25px rgba(0, 240, 255, 0.15);
  font-family: var(--font-mono);
  overflow: hidden;
}

.terminal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.6rem 1rem;
  background: rgba(0, 240, 255, 0.08);
  border-bottom: var(--border-hud);
  font-size: 0.75rem;
  color: var(--cyan-bright);
}

.typing-cursor {
  display: inline-block;
  color: var(--cyan-bright);
  animation: blink-cursor 1s steps(2, start) infinite;
}

@keyframes blink-cursor {
  to { visibility: hidden; }
}

/* Sci-fi Corner Brackets Pattern */
.hud-card {
  position: relative;
  background: var(--panel-bg);
  border: 1px solid rgba(255, 255, 255, 0.08);
  padding: 1.5rem;
}

.hud-card::before, .hud-card::after {
  content: '';
  position: absolute;
  width: 8px;
  height: 8px;
  border-color: var(--cyan-bright);
}

.hud-card::before {
  top: -1px; left: -1px;
  border-top: 2px solid; border-left: 2px solid;
}

.hud-card::after {
  bottom: -1px; right: -1px;
  border-bottom: 2px solid; border-right: 2px solid;
}
```

---

## 🚫 Cyberpunk Anti-Patterns

1. **Uncontrolled Glow**: Avoid blown-out CSS `box-shadow` that turns text into illegible bright fog. Glows must be razor-sharp with low opacity layers.
2. **Poor Contrast Ratio**: Never use medium-dark green text on dark-grey backgrounds. All text must pass WCAG AA standards (high luminescent green or ice cyan against pitch black).
3. **Overusing Broken Glitch Animations**: Endless jittery CSS glitch loops cause motion sickness and cognitive strain. Use glitch effects solely as crisp hover interactions or entrance micro-accents.
4. **Ignoring Mobile Users**: Sci-fi terminals must adapt gracefully to touchscreens with comfortable touch targets (`min-height: 48px`).

---

## 📋 Execution Checklist

- [ ] Dark obsidian canvas palette with high-visibility neon accent lines.
- [ ] Monospace typography paired with technical status metrics and diagnostics.
- [ ] Futuristic micro-accents (corner brackets, crosshair reticles, ASCII status dividers).
- [ ] Interactive terminal simulation or CLI trigger for quick power actions.
- [ ] Scanline or chromatic aberration accents tuned subtly to avoid visual fatigue.
