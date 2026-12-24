# Navbar Pattern: Floating Tabs

> **Category**: Navigation / Landing Page Chrome
> **Classification**: Floating Stadium Pill with Compact Dropdown Menus
> **Key Signature**: Floating stadium-shaped (rounded-full) navbar with tab-style active states and compact icon-enhanced dropdown menus (not mega panels).

---

## 1. Overview & When to Use

### When to Use

- Developer tools, API platforms, documentation-heavy products.
- When dropdown functionality is needed but mega menu is overkill.
- Products wanting a compact, tab-like navigation feel with occasional sub-navigation.

### When NOT to Use

- Many dropdown items (max ~4 per dropdown).
- When mega-panel categorized layouts are needed (use MEGA_MENU instead).

---

## 2. Layout Wireframe

### Desktop Layout

```text
+----------------------------------------------------------------------------------+
|                                                                                  |
|      +----------------------------------------------------------------------+    |
|      | TRYLLE    Overview  [Features ▾]  [Resources ▾]  Pricing  [Get Started]|   |
|      +----------------------------------------------------------------------+    |
|                                                                                  |
|         ↑ fixed top-5, w-[94%], max-w-4xl, rounded-full (stadium)              |
|                                                                                  |
|                    ┌─────────────────────┐                                      |
|                    | 🧠 Agent Engine     |  ← compact dropdown                 |
|                    | 📊 Swarm Mode       |    (icon + label rows)              |
|                    | 🔀 Code Review      |                                      |
|                    | 🌿 Git Worktrees    |                                      |
|                    └─────────────────────┘                                      |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse

- All tabs flatten to vertical stack.
- Dropdowns become simple links (no expand/collapse).
- CTA moves inside mobile menu.

---

## 3. Visual Tokens

| Token | Value |
| ------- | ------- |
| **Navbar BG** | `rgba(26, 26, 28, 0.75)` → `rgba(20, 20, 22, 0.92)` on scroll |
| **Backdrop** | `blur(16px)` |
| **Border** | `1px solid rgba(255, 255, 255, 0.1)` |
| **Inset Highlight** | `inset 0 1px 0 0 rgba(255, 255, 255, 0.1)` |
| **Outer Shadow** | `0 8px 32px rgba(0, 0, 0, 0.3)` |
| **Radius** | `rounded-full` (stadium) |
| **Tab Link Font** | Inter, 13px, weight 500 |
| **Tab Link Padding** | `8px 16px`, `rounded-[8px]` |
| **Active State** | `bg rgba(255,255,255,0.08)` — background highlight |
| **Dropdown BG** | `rgba(20, 20, 22, 0.98)`, `blur(20px)` |
| **Dropdown Border** | `1px solid rgba(255,255,255,0.1)`, `rounded-[12px]` |
| **Dropdown Padding** | `8px` (tight) |
| **Dropdown Shadow** | `0 12px 40px rgba(0,0,0,0.4)` |
| **Dropdown Min-Width** | `200px` |
| **Dropdown Link** | `flex`, `gap: 10px`, `padding: 10px 12px`, `rounded-[8px]` |
| **Dropdown Icon** | 28×28px, `rounded-[6px]`, `bg rgba(255,255,255,0.08)` |
| **Dropdown Arrow** | CSS triangle (4px borders), rotates 180° on open |
| **Logo** | `TRYLLE` — 14px, bold, tracking-tight |
| **CTA Button** | `ship-green`, `rounded-full` |

---

## 4. Interaction Patterns

### Scroll Behavior

- `scrollY > 40` → `.scrolled` class → BG more opaque.

### Dropdown Behavior

- **Trigger**: `mouseenter` / `mouseleave` on `.dropdown-container`.
- **Open**: `opacity 0→1`, `translateY(-10px→0)`, `translateX(-50%)` centered (0.2s ease).
- **Close**: Reverse. Other dropdowns auto-close.
- **Arrow**: CSS triangle rotates 180° on open.

### Mobile Menu

- Hamburger → X animation.
- Menu: `max-height` 0 → 400px.
- Flat link list — dropdowns become simple links.

### Icons

- Uses Iconify CDN (`ph:*` Phosphor icons, 16px).
- Smaller than MEGA_MENU icons (28px vs 36px).

---

## 5. Navigation Structure

### Top-Level Tabs

| Label | Type | Notes |
| ------- | ------ | ------- |
| Overview | Direct link | `#overview`, default active |
| Features | Dropdown trigger | 4 items |
| Resources | Dropdown trigger | 4 items |
| Pricing | Direct link | `#pricing` |

### Features Dropdown

| Icon | Label | Href |
| ------ | ------- | ------ |
| 🧠 Brain | Agent Engine | `#agent-engine` |
| 📊 Graph | Swarm Mode | `#swarm-mode` |
| 🔀 PR | Code Review | `#code-review` |
| 🌿 Branch | Git Worktrees | `#worktrees` |

### Resources Dropdown

| Icon | Label | Href |
| ------ | ------- | ------ |
| 📖 Book | Documentation | `#docs` |
| 🔌 Plugs | API Reference | `#api` |
| 📰 Newspaper | Blog | `#blog` |
| 👥 Users | Community | `#community` |

**CTA**: Get Started (ship-green, `rounded-full`)

---

## 6. Key Differentiator vs MEGA_MENU

| Aspect | MEGA_MENU | FLOATING_TABS |
| -------- | ----------- | --------------- |
| Shape | Full-width, flat top | Floating stadium pill |
| Dropdown | Mega panel (900px, 3-col grid) | Compact menu (200px, single column) |
| Icon Size | 36×36px | 28×28px |
| Items per Dropdown | 6-9 (categorized) | 4 (flat list) |
| Mobile Breakpoint | `lg` | `sm` |
| Position | `top-0` full-width | `top-5` floating centered |
