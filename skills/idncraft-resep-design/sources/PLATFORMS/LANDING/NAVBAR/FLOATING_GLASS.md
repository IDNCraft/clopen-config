# Navbar Pattern: Floating Glass

> **Category**: Navigation / Landing Page Chrome
> **Classification**: Floating Glassmorphism Pill Navbar
> **Key Signature**: Floating pill-shaped navbar with glassmorphism backdrop blur, inset highlight, scroll-aware opacity shift, and IntersectionObserver-based active link tracking.

---

## 1. Overview & When to Use

### When to Use

- Premium SaaS landing pages, hardware product sites, and AI/developer tool marketing pages.
- When the design calls for a floating, detached navigation that feels layered above the content.
- Products wanting a modern Apple-esque glass aesthetic with subtle depth.

### When NOT to Use

- Content-heavy sites needing persistent full-width navigation with mega dropdowns.
- Light-themed or minimal-white sites where glass blur has no contrast to grip.

---

## 2. Layout Wireframe

### Desktop Layout

```text
+----------------------------------------------------------------------------------+
|                                                                                  |
|    +------------------------------------------------------------------------+    |
|    | TRYLLE  [HARDWARE MATRIX]    Architecture  Neural Bus  Benchmarks  Docs |    |
|    |                                                          [Pre-order]  ☰  |    |
|    +------------------------------------------------------------------------+    |
|                                                                                  |
|         ↑ fixed top-4, w-[92%], max-w-5xl, rounded-2xl, floating pill           |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse

- Nav links hidden → hamburger burger appears.
- Mobile menu slides down inside the pill with `max-height` transition.
- Burger animates to X on open; pill shape morphs to `rounded-2xl` when menu open.

---

## 3. Visual Tokens

| Token | Value |
| ------- | ------- |
| **Navbar BG** | `rgba(26, 26, 28, 0.75)` → `rgba(20, 20, 22, 0.92)` on scroll |
| **Backdrop** | `blur(12px)` |
| **Inset Highlight** | `inset 0 1px 0 0 rgba(255, 255, 255, 0.1)` |
| **Border** | `1px solid rgba(255, 255, 255, 0.1)` |
| **Radius** | `rounded-2xl` (pill morphs on mobile open) |
| **Shadow (scrolled)** | `0 8px 32px rgba(0, 0, 0, 0.4)` |
| **Nav Link Font** | Inter, 14px, weight 500 |
| **Active Indicator** | 1px bottom line, `#0071e3`, `border-radius: 999px` |
| **CTA Button** | `ship-green` bg, `rounded-full`, inset specular bevel |
| **Badge** | `HARDWARE MATRIX` — 10px, tracking-wider, uppercase, `bg-white/5` |
| **Logo** | `TRYLLE` — bold, tracking-tight, `font-mono` (JetBrains Mono) |

---

## 4. Interaction Patterns

### Scroll Behavior

- `scrollY > 40` → `.scrolled` class toggled → BG more opaque + outer shadow added.

### Active Link Tracking

- **Click**: Syncs active state across desktop + mobile links sharing same `href`.
- **Scroll**: `IntersectionObserver` (threshold 0.5) auto-sets active link based on visible section.

### Mobile Menu

- Hamburger → X animation (3 lines → rotate 45°/-45° with middle line fade).
- Menu: `max-height` 0 → 300px with `cubic-bezier(0.4, 0, 0.2, 1)` easing.
- Link click auto-closes menu + resets burger.

### Nav Links

- Hover: `text-2` → `text-1` color transition (0.15s).
- Active: `text-1` + blue underline pseudo-element.

---

## 5. Navigation Structure

| Label | Href | Notes |
| ------- | ------ | ------- |
| Architecture | `#architecture` | Default active |
| Neural Bus | `#neural-bus` | |
| Benchmarks | `#benchmarks` | |
| Docs | `#docs` | |

**CTA**: Pre-order (ship-green pill button)

---

## 6. Design System Tokens (CSS Variables)

```css
--canvas: oklab(0.1507 0.00091143 -0.00317164);
--surface: oklch(0.141 0.005 285.823);
--accent-blue: #0071e3;
--ship-green: oklch(0.627 0.194 149.214);
--text-1: oklch(0.985 0 0);
--text-2: oklch(0.705 0.015 286.067);
```
