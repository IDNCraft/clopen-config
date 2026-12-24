# Navbar Pattern: Centered Logo

> **Category**: Navigation / Landing Page Chrome
> **Classification**: Symmetrical Navbar with Absolute-Centered Logo
> **Key Signature**: Logo absolutely positioned at horizontal center with nav links split evenly on left and right sides. Classic editorial/fashion-house layout.

---

## 1. Overview & When to Use

### When to Use

- Brand-forward landing pages, editorial/magazine sites, premium product launches.
- When brand symmetry and visual balance are paramount.
- Products wanting a fashion/luxury-inspired navigation layout.

### When NOT to Use

- Nav-heavy sites with many links (max 5 total across both sides).
- When logo needs to be clickable home link (logo is decorative here, not wrapped in `<a>`).

---

## 2. Layout Wireframe

### Desktop Layout

```text
+----------------------------------------------------------------------------------+
|                                                                                  |
|==================================================================================|
| Features  Integrations  Pricing     TRYLLE     Docs  Blog        [Get Started]  |
|==================================================================================|
|                                                                                  |
|         ↑ left links (flex-1)  |  center logo (absolute)  |  right links + CTA  |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse

- All links collapse into hamburger menu.
- Logo remains visible centered (or hidden depending on breakpoint).
- Mobile breakpoint: `md` (wider than others due to symmetrical layout needs).

---

## 3. Visual Tokens

| Token | Value |
| ------- | ------- |
| **Navbar BG** | `rgba(26, 26, 28, 0.8)` → `rgba(20, 20, 22, 0.95)` on scroll |
| **Backdrop** | `blur(16px)` |
| **Bottom Border** | `1px solid rgba(255, 255, 255, 0.08)` |
| **Shadow (scrolled)** | `0 4px 24px rgba(0, 0, 0, 0.3)` |
| **Nav Link Font** | Inter, 13px, weight 500 |
| **Nav Link Padding** | `6px 10px`, `rounded-[6px]` |
| **Active State** | `bg rgba(255,255,255,0.08)` — background highlight, no underline |
| **Logo** | `TRYLLE` — 18px, weight 700, tracking `-0.02em` |
| **Logo Position** | `absolute left-50% translateX(-50%)` on desktop; static on mobile |
| **CTA Button** | `ship-green`, `rounded-lg` — "Get Started" |
| **Position** | `fixed top-0 left-0 right-0` — full-width |

---

## 4. Interaction Patterns

### Scroll Behavior

- `scrollY > 40` → `.scrolled` class → BG more opaque + shadow.

### Active Link Tracking

- **Click**: Syncs active across desktop + mobile.
- **Scroll**: `IntersectionObserver` (threshold 0.5).

### Mobile Menu

- Hamburger → X animation.
- Menu: `max-height` 0 → 350px.
- All 5 links + CTA stack vertically.

### Nav Links

- Hover: color shift `text-2` → `text-1`.
- Active: subtle `rgba(255,255,255,0.08)` background pill.

---

## 5. Navigation Structure

| Side | Label | Href | Notes |
| ------ | ------- | ------ | ------- |
| Left | Features | `#features` | Default active |
| Left | Integrations | `#integrations` | |
| Left | Pricing | `#pricing` | |
| Right | Docs | `#docs` | |
| Right | Blog | `#blog` | |

**CTA**: Get Started (ship-green, placed after right links with `ml-2`)

---

## 6. Key Differentiator

Only navbar with **absolute-centered logo** creating perfect bilateral symmetry. Left side has 3 links, right side has 2 links + CTA. Uses `flex-1` on both sides to ensure equal space distribution around the centered logo.
