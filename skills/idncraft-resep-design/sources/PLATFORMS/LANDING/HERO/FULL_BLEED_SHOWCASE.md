# Hero Pattern: Full-Bleed Showcase

> **Category**: Hardware / High-Fidelity Spatial Tech / Flagship Products
> **Classification**: Immersive Cinematic Canvas Hero
> **Key Signature**: Edge-to-edge canvas visual or 3D viewport with overlaid floating telemetry controls, translucent glass headers, and ambient dark backdrop.

---

## 1. Overview & Ideal Use Case

### When to Use

- Flagship products where high-resolution imagery, 3D hardware renders, or canvas interactions take center stage.
- Highly visual developer workstations, spatial audio/computing tools, or enterprise hardware appliances.

---

## 2. Layout & Wireframe Architecture

### Desktop Layout (Full Bleed Viewport)

```text
+----------------------------------------------------------------------------------+
|                                                                                  |
|                        [BACKGROUND: constellation.webp]                          |
|                   (Dark gradient overlay + ambient blurred                       |
|                    gradient orb + two rotated floating rectangles)               |
|                                                                                  |
|                                                                                  |
|                                                                                  |
|              H1: The hardware engine for autonomous agent swarms.                |
|                                                                                  |
|              Subhead: Milled aerospace aluminum. Dedicated neural                |
|              interconnect bus. 100Gbps air-gapped sandboxes engineered           |
|              specifically to run code agents locally.                            |
|                                                                                  |
|              [Reserve Unit Batch 01]      [Inspect Hardware Specs]               |
|                                                                                  |
|                                                                                  |
|        Ships Q4 2026 • Limited First Production Run of 500 Units                 |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse Strategy

- Background image simplifies or replaces heavy ambient effects with optimized render.
- Content anchors to vertical center with responsive padding.

---

## 3. Visual Tokens & Craft

- **Background**: `cosmic-dust` CSS class (`ASSETS/CSS/cosmic-dust.css`).
- **Ambient Backdrop**: Large blurred gradient orb (blue-600/30 → emerald-500/20, `blur-[120px]`, `opacity-40`) with two rotated bordered rectangles simulating floating cards (600×600 orb, 400×300 + 420×320 rectangles with `rotate-12` and `-rotate-6`).
- **Primary CTA (btn-ship)**: Background `oklch(0.627 0.194 149.214)`, `inset 0 1px 0 rgba(255,255,255,0.4)`, `0 2px 8px rgba(0,0,0,0.3)`, border `1px solid rgba(255,255,255,0.2)`.
- **Secondary CTA (btn-glass)**: Background `oklab(0.999994 0.0000455678 0.0000200868 / 0.15)`, `inset 0 1px 0 rgba(255,255,255,0.15)`, border `1px solid rgba(255,255,255,0.1)`.
- **Footer**: Centered mono text `text-white/40`, border-top `1px solid rgba(255,255,255,0.05)`.
