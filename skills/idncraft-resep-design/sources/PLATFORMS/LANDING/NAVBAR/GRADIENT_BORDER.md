# Navbar Pattern: Gradient Border

> **Category**: Navigation / Landing Page Chrome
> **Classification**: Floating Pill with Animated Gradient Border
> **Key Signature**: Floating rounded navbar with CSS mask-composite gradient border (blue → green), gradient active link backgrounds, and gradient CTA button.

---

## 1. Overview & When to Use

### When to Use

- Premium developer tools, AI platforms, versioned product launches.
- When the design calls for a colorful, eye-catching border accent without being gaudy.
- Products wanting to communicate duality/multi-capability through gradient language.

### When NOT to Use

- Monochrome or single-accent design systems.
- When the gradient clashes with content below (busy backgrounds).

---

## 2. Layout Wireframe

### Desktop Layout

```text
+----------------------------------------------------------------------------------+
|                                                                                  |
|      +----------------------------------------------------------------------+    |
|      | ╭─gradient border (blue→green)──────────────────────────────────╮    |    |
|      │ TRYLLE [v2.4]      Platform   Agents   Pricing   Docs  [Get Started] │   |
|      | ╰───────────────────────────────────────────────────────────────╯    |    |
|      +----------------------------------------------------------------------+    |
|                                                                                  |
|         ↑ fixed top-5, w-[94%], max-w-5xl, rounded-2xl, gradient border        |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse

- Nav links hidden → hamburger appears.
- Mobile menu drops inside rounded container.
- CTA moves inside mobile menu.

---

## 3. Visual Tokens

| Token | Value |
| ------- | ------- |
| **Navbar BG** | `rgba(26, 26, 28, 0.8)` → `rgba(20, 20, 22, 0.95)` on scroll |
| **Backdrop** | `blur(16px)` |
| **Gradient Border** | `linear-gradient(135deg, rgba(0,113,227,0.5), rgba(107,199,88,0.5))` via `::before` pseudo |
| **Border Technique** | CSS `mask-composite: exclude` — 1px padding with gradient fill |
| **Border (scrolled)** | Gradient intensifies to `0.8` opacity |
| **Radius** | `rounded-2xl` |
| **Nav Link Font** | Inter, 14px, weight 500 |
| **Nav Link Padding** | `6px 12px`, `rounded-[8px]` |
| **Hover State** | `bg rgba(255,255,255,0.05)` |
| **Active State** | `bg linear-gradient(135deg, rgba(0,113,227,0.2), rgba(107,199,88,0.2))` |
| **CTA Button** | `linear-gradient(135deg, #0071e3, ship-green)`, `rounded-lg` |
| **CTA Hover** | `opacity 0.9`, `translateY(-1px)`, `box-shadow 0 4px 12px rgba(0,113,227,0.3)` |
| **Badge** | `v2.4` — 10px, `font-mono`, `rounded-full`, `bg-white/5`, `border white/10` |
| **Logo** | `TRYLLE` — 18px, bold, tracking-tight |

---

## 4. Interaction Patterns

### Scroll Behavior

- `scrollY > 40` → `.scrolled` class → BG more opaque, gradient border intensifies.

### Active Link Tracking

- **Click**: Syncs active across desktop + mobile.
- **Scroll**: `IntersectionObserver` (threshold 0.5).

### Mobile Menu

- Hamburger → X animation.
- Menu: `max-height` 0 → 300px.

### CTA Button

- Hover: lift effect (`translateY(-1px)`) + blue glow shadow.
- Unique among all navbars — only one with gradient fill + hover lift.

---

## 5. Navigation Structure

| Label | Href | Notes |
| ------- | ------ | ------- |
| Platform | `#platform` | Default active |
| Agents | `#agents` | |
| Pricing | `#pricing` | |
| Docs | `#docs` | |

**CTA**: Get Started (gradient button, `rounded-lg`)

---

## 6. Key Differentiator

Only navbar using **CSS mask-composite gradient border** technique. The `::before` pseudo-element creates a 1px gradient border that intensifies on scroll. Active links and CTA button both use matching blue→green gradients for visual consistency.

### Gradient Border CSS Technique

```css
.gradient-nav::before {
  padding: 1px;
  background: linear-gradient(135deg, rgba(0,113,227,0.5), rgba(107,199,88,0.5));
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
}
```
