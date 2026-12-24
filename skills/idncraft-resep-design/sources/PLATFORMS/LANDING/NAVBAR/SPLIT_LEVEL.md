# Navbar Pattern: Split Level

> **Category**: Navigation / Landing Page Chrome
> **Classification**: Two-Row Split Navbar with Status Bar
> **Key Signature**: Dual-row navbar — top row for branding + live system status, bottom row for navigation + dual CTAs. Active indicator is a centered green pip below link.

---

## 1. Overview & When to Use

### When to Use

- Infrastructure/DevOps platforms, agent orchestration tools, mission-critical SaaS.
- When the product needs to communicate real-time system status alongside navigation.
- Products with dual CTAs (e.g., Sign In + primary action).

### When NOT to Use

- Simple marketing sites with minimal nav needs.
- When vertical space is at a premium (two rows consume more height).

---

## 2. Layout Wireframe

### Desktop Layout

```text
+----------------------------------------------------------------------------------+
|                                                                                  |
|==================================================================================|
| TRYLLE [AGENTIC GIT]                    ● All systems operational                | ← Row 1: Brand + Status
|----------------------------------------------------------------------------------|
| Architecture  Worktrees  Benchmarks  Security  Docs       [Sign In] [Deploy Now] | ← Row 2: Nav + CTAs
|==================================================================================|
|                                                                                  |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse

- Both rows collapse into single hamburger menu.
- Nav links stack vertically + dual CTAs side-by-side at bottom of menu.

---

## 3. Visual Tokens

| Token | Value |
| ------- | ------- |
| **Navbar BG** | `rgba(26, 26, 28, 0.85)` → `rgba(20, 20, 22, 0.95)` on scroll |
| **Backdrop** | `blur(14px)` |
| **Bottom Border** | `1px solid rgba(255, 255, 255, 0.08)` |
| **Row Divider** | `border-b border-white/5` between row 1 and row 2 |
| **Shadow (scrolled)** | `0 4px 24px rgba(0, 0, 0, 0.3)` |
| **Nav Link Font** | Inter, 13px, weight 500, tracking `0.01em` |
| **Nav Link Padding** | `8px 14px`, `rounded-[6px]` |
| **Active Indicator** | 20×2px green pip centered below link (`ship-green`) |
| **Status Dot** | 6×6px circle, `ship-green`, pulsing animation (2s ease-in-out infinite) |
| **Status Text** | 11px, `font-mono`, `text-2` color |
| **Badge** | `AGENTIC GIT` — 10px, `font-mono`, `bg-white/5`, `rounded` |
| **CTA Primary** | `ship-green`, `rounded-lg` — "Deploy Now" |
| **CTA Ghost** | Transparent + `border white/15` — "Sign In" |
| **Position** | `fixed top-0 left-0 right-0` — full-width |

---

## 4. Interaction Patterns

### Scroll Behavior

- `scrollY > 40` → `.scrolled` class → BG more opaque + shadow.

### Active Link Tracking

- **Click**: Syncs active across desktop + mobile.
- **Scroll**: `IntersectionObserver` (threshold 0.5).

### Status Indicator

- Pulsing green dot with `@keyframes pulse` — opacity 1 → 0.5 → 1 over 2s.
- Text: "All systems operational" — static, not dynamically connected.

### Mobile Menu

- Hamburger → X animation.
- Menu: `max-height` 0 → 350px (taller to fit dual CTAs).
- Dual CTAs stack side-by-side with `flex-1` at bottom of menu.

---

## 5. Navigation Structure

| Label | Href | Notes |
| ------- | ------ | ------- |
| Architecture | `#architecture` | Default active |
| Worktrees | `#worktrees` | |
| Benchmarks | `#benchmarks` | |
| Security | `#security` | |
| Docs | `#docs` | |

**CTAs**: Sign In (ghost) + Deploy Now (ship-green)

---

## 6. Key Differentiator

Only navbar pattern with **two horizontal rows** and a **live system status indicator**. The dual-CTA pattern (ghost + primary) is unique to this navbar — all others have single CTA.
