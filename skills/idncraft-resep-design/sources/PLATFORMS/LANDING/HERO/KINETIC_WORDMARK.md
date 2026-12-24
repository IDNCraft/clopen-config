# Hero Pattern: Kinetic Wordmark

> **Category**: Visionary Tech / Brand Launches / High-Impact Products
> **Classification**: Typographic Kinetic Statement Hero
> **Key Signature**: Oversized dynamic typography (64px - 96px) with high-contrast phrasing, subtle fluid text animations, and minimalist peripheral controls.

---

## 1. Overview & Ideal Use Case

### When to Use

- Breakthrough products with a single radical thesis (e.g., "Software that writes itself").
- Design-forward agencies, high-concept developer tools, or major version unveilings.
- Products where the tagline itself is memorable enough to drive immediate conversion.

---

## 2. Layout & Wireframe Architecture

### Desktop Layout (1280px Grid)

```text
+----------------------------------------------------------------------------------+
|                                                                                  |
|                                                                                  |
|                      BUILD ONCE.                                                 |
|                      AGENTS SHIP.                                                |
|                      (second line has white→white/40 gradient)                   |
|                                                                                  |
|      Eliminate the friction between code intent and production release.          |
|      Swarms of deterministic agents build, test, and ship your codebase 24/7.    |
|                                                                                  |
|      [Enter Workspace →]                  [Read the Manifesto]                   |
|                                                                                  |
| ──────────────────────────────────────────────────────────────────────────────── |
| 2.4M COMMITS SHIPPED • 99.98% COMPILE FIDELITY • ZERO FLAKY MERGES •            |
| 14MS DISPATCH LATENCY • CRYPTOGRAPHIC PROVENANCE                                 |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse Strategy

- H1 scales dynamically using Tailwind responsive classes (`text-5xl sm:text-7xl lg:text-8xl`).
- Ticker remains horizontal with responsive gap spacing.

---

## 3. Visual Tokens & Craft

- **Headline Typography**: `Inter`, size `text-5xl sm:text-7xl lg:text-8xl`, weight `font-extrabold`, tight tracking `-0.045em`, line-height `0.98`, uppercase.
- **Text Gradient**: Second line uses `text-transparent bg-clip-text bg-gradient-to-r from-white via-white/80 to-white/40`.
- **Ticker Ribbon**: Hairline top and bottom borders `1px solid rgba(255,255,255,0.1)`, mono text `text-xs tracking-widest uppercase`, "99.98% COMPILE FIDELITY" in white, "14MS DISPATCH LATENCY" in `text-emerald-400`.

---

## 4. Runnable HTML Demo Component

The actual HTML demo implements:

- Background: `plasma-orb` CSS class (`ASSETS/CSS/plasma-orb.css`)
- Empty div for top spacing balance
- Center section with H1 "BUILD ONCE." + gradient "AGENTS SHIP."
- No year tag or badge element
- Subhead about eliminating friction between code intent and production release
- Two CTAs: "Enter Workspace →" (btn-ship) and "Read the Manifesto" (btn-glass)
- Bottom ticker with 5 stats separated by bullet points
