# Navbar Pattern: Minimal Pill

> **Category**: Navigation / Landing Page Chrome
> **Classification**: Ultra-Minimal Floating Pill with Background Active State
> **Key Signature**: Fully rounded (stadium) floating pill navbar with subtle background-based active states (no underlines), glowing logo dot, and ghost-style CTA.

---

## 1. Overview & When to Use

### When to Use

- Minimal/clean product sites, utility tools, SaaS with strong brand clarity.
- When the design calls for maximum restraint — no underlines, no heavy borders.
- Products where the nav should feel almost invisible until interacted with.

### When NOT to Use

- Complex navigation with many items or dropdowns.
- Sites needing strong visual hierarchy in the nav itself.

---

## 2. Layout Wireframe

### Desktop Layout

```text
+----------------------------------------------------------------------------------+
|                                                                                  |
|      +----------------------------------------------------------------------+    |
|      |  ● MINIMAL        Features   Pricing   About   Contact   [Get Started]|   |
|      +----------------------------------------------------------------------+    |
|                                                                                  |
|         ↑ fixed top-6, w-[90%], max-w-4xl, rounded-full (stadium)              |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse

- Nav links hidden → hamburger appears.
- Mobile menu drops inside pill with vertical link stack.
- CTA button moves inside mobile menu.

---

## 3. Visual Tokens

| Token | Value |
| ------- | ------- |
| **Navbar BG** | `rgba(26, 26, 28, 0.75)` → `rgba(20, 20, 22, 0.92)` on scroll |
| **Backdrop** | `blur(12px)` |
| **Border** | `1px solid rgba(255, 255, 255, 0.1)` |
| **Inset Highlight** | `inset 0 1px 0 0 rgba(255, 255, 255, 0.1)` |
| **Radius** | `rounded-full` (stadium/pill shape) |
| **Shadow (scrolled)** | `inset 0 1px 0 0 rgba(255,255,255,0.08), 0 8px 32px rgba(0,0,0,0.4)` |
| **Nav Link Font** | Inter, 13px, weight 500, tracking `0.02em` |
| **Nav Link Padding** | `6px 12px`, `rounded-[6px]` |
| **Hover State** | `bg rgba(255,255,255,0.05)` + color shift |
| **Active State** | `bg rgba(0,113,227,0.15)` (blue tint background, NO underline) |
| **Logo Dot** | 8×8px circle, `ship-green` with `0 0 10px` glow |
| **Logo Text** | `MINIMAL` — 14px, semibold, tracking-wide |
| **CTA Button** | `ship-green`, `rounded-full`, inset specular bevel |

---

## 4. Interaction Patterns

### Scroll Behavior

- `scrollY > 40` → `.scrolled` class → BG more opaque + shadow added.

### Active Link Tracking

- **Click**: Syncs active across desktop + mobile links.
- **Scroll**: `IntersectionObserver` (threshold 0.5) auto-activates.

### Mobile Menu

- Hamburger → X animation.
- Menu: `max-height` 0 → 300px.
- Link click auto-closes.

### Nav Links

- Hover: subtle `rgba(255,255,255,0.05)` background tint.
- Active: `rgba(0,113,227,0.15)` blue-tinted background — no underline, no border.

---

## 5. Navigation Structure

| Label | Href | Notes |
| ------- | ------ | ------- |
| Features | `#features` | Default active |
| Pricing | `#pricing` | |
| About | `#about` | |
| Contact | `#contact` | |

**CTA**: Get Started (ship-green pill button)

---

## 6. Key Differentiator

Unlike FLOATING_GLASS (underline active) or NEON_UNDERLINE (2px neon line), MINIMAL_PILL uses **background tint only** for active state — the most restrained pattern in the system. The glowing logo dot replaces text-based branding.
