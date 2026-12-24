# Navbar Pattern: Neon Underline

> **Category**: Navigation / Landing Page Chrome
> **Classification**: Full-Width Dark Navbar with Neon Active Underline
> **Key Signature**: Edge-to-edge fixed navbar with 2px neon blue active indicator, scroll-triggered glow shadow, and clean minimal link styling.

---

## 1. Overview & When to Use

### When to Use

- Cyberpunk/neon-themed landing pages, developer tools, gaming platforms.
- When a full-width anchored navbar (not floating) fits the design language.
- Products wanting a clean dark nav with a single neon accent for active state.

### When NOT to Use

- Floating/pill navbar designs or glassmorphism-heavy layouts.
- Light-themed sites where neon accent lacks contrast.

---

## 2. Layout Wireframe

### Desktop Layout

```text
+----------------------------------------------------------------------------------+
|                                                                                  |
|==================================================================================| ← fixed top-0, full-width
| TRYLLE              Architecture   Neural Bus   Benchmarks   Docs    [Pre-order] |
|==================================================================================|
|                                                                                  |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse

- Nav links hidden at `md` breakpoint → hamburger appears.
- Mobile menu drops down inside full-width navbar.
- CTA button moves inside mobile menu.

---

## 3. Visual Tokens

| Token | Value |
| ------- | ------- |
| **Navbar BG** | `rgba(26, 26, 28, 0.75)` → `rgba(20, 20, 22, 0.92)` on scroll |
| **Backdrop** | `blur(12px)` |
| **Bottom Border** | `1px solid rgba(255, 255, 255, 0.08)` → `0.12` on scroll |
| **Shadow (scrolled)** | `0 8px 32px rgba(0, 0, 0, 0.4)` |
| **Nav Link Font** | Inter, 14px, weight 500 |
| **Active Indicator** | 2px bottom bar, `#0071e3`, `border-radius: 999px` |
| **CTA Button** | `ship-green` bg, `rounded-lg`, inset specular bevel |
| **Logo** | `TRYLLE` — 18px, bold |
| **Position** | `fixed top-0 left-0 right-0` — full-width, no float |

---

## 4. Interaction Patterns

### Scroll Behavior

- `scrollY > 40` → `.scrolled` class → BG more opaque, border brightens, drop shadow added.

### Active Link Tracking

- **Click**: Syncs active across desktop + mobile links with same `href`.
- **Scroll**: `IntersectionObserver` (threshold 0.5) auto-activates link for visible section.

### Mobile Menu

- Hamburger → X animation (translateY + rotate).
- Menu: `max-height` 0 → 300px with smooth easing.
- Link click auto-closes menu.

### Nav Links

- Hover: `text-2` → `text-1` (0.2s ease).
- Active: `text-1` + 2px neon blue underline via `::after` pseudo-element.

---

## 5. Navigation Structure

| Label | Href | Notes |
| ------- | ------ | ------- |
| Architecture | `#architecture` | Default active |
| Neural Bus | `#neural-bus` | |
| Benchmarks | `#benchmarks` | |
| Docs | `#docs` | |

**CTA**: Pre-order (ship-green, `rounded-lg`, hidden on small mobile, shown `sm:block`)

---

## 6. Key Differences from FLOATING_GLASS

| Aspect | FLOATING_GLASS | NEON_UNDERLINE |
| -------- | --------------- | ---------------- |
| Position | Floating pill (`top-4`, centered) | Full-width (`top-0`, edge-to-edge) |
| Shape | `rounded-2xl` with border | No radius, full bleed |
| Active Line | 1px | 2px (bolder neon) |
| Mobile Breakpoint | `sm` | `md` |
