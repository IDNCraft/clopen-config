# Hero Pattern: Minimal Statement

> **Category**: Developer Productivity / Stealth Launches / Clean Utilities
> **Classification**: Zero-Distraction Focused Hero
> **Key Signature**: Single clear value proposition, ultra-clean negative space, centered hierarchy, and one unmistakable primary conversion trigger.

---

## 1. Overview & Ideal Use Case

### When to Use

- Single-purpose utilities, private beta signups, waitlists, or tools with absolute product clarity.
- When unnecessary graphics or complex UI previews would dilute the core call to action.

---

## 2. Layout & Wireframe Architecture

### Centered Layout (1024px Max Width)

```text
+----------------------------------------------------------------------------------+
|                                                                                  |
|                      Git for agents.                                             |
|                      Ship code while you sleep.                                  |
|                                                                                  |
|      Connect your repository. Specify your issue. Let autonomous agents          |
|      deliver tested, production-ready pull requests directly to your CI.         |
|                                                                                  |
|                  +---------------------------------------+                       |
|                  | engineer@company.com  [Request Access]|                       |
|                  +---------------------------------------+                       |
|                                                                                  |
|                  Instant GitHub integration • No credit card required            |
|                                                                                  |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse Strategy

- Input and CTA stack vertically on screens under 640px (`flex-col sm:flex-row`).
- Input uses mono font with focus ring `#0071e3`.

---

## 3. Visual Tokens & Craft

- **Canvas**: Obsidian canvas `oklab(0.1507 0.00091143 -0.00317164)` with `matrix-rain` CSS class (`ASSETS/CSS/matrix-rain.css`). Selection color: `#00ff41` (green).
- **Input Field**: Background `oklch(0.217 0 0)`, border `1px solid rgba(255,255,255,0.1)`, radius `8px`, focus ring `#0071e3`, mono font, placeholder `white/40`.
- **CTA Button**: btn-ship green `oklch(0.627 0.194 149.214)` with specular bevel.
- **Micro Note**: `text-xs text-white/40 font-mono`.
