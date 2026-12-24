# Navbar Pattern: Mega Menu

> **Category**: Navigation / Landing Page Chrome
> **Classification**: Full-Width Navbar with Multi-Column Mega Dropdowns
> **Key Signature**: Full-width fixed navbar with hover-triggered mega dropdown panels containing icon-rich categorized link grids (3-column for Products, 2-column for Solutions).

---

## 1. Overview & When to Use

### When to Use

- Enterprise platforms, multi-product suites, complex SaaS with many features.
- When navigation depth exceeds what flat links can handle (9+ destinations).
- Products needing categorized feature discovery directly from the nav.

### When NOT to Use

- Simple landing pages with 3-4 nav items.
- Mobile-first products (mega dropdowns degrade to flat lists on mobile).

---

## 2. Layout Wireframe

### Desktop Layout

```text
+----------------------------------------------------------------------------------+
|                                                                                  |
|==================================================================================|
| TRYLLE [AGENTIC]    Products ▾    Solutions ▾    Pricing    Docs    [Get Started]|
|==================================================================================|
|                                                                                  |
|     ┌──────────────────────────────────────────────────────────────────────┐     |
|     | MEGA DROPDOWN (Products):                                           |     |
|     | ┌─────────────────┬──────────────────┬──────────────────┐           |     |
|     | | CORE PLATFORM   | DEVELOPER TOOLS  | ENTERPRISE       |           |     |
|     | | 🧠 Agent Engine | 💻 CLI           | 🛡 Security      |           |     |
|     | | 📊 Swarm Orch.  | 🧩 VS Code Ext   | 📜 Compliance    |           |     |
|     | | 🔀 Code Reviewer| 🔌 API           | 🎧 Support       |           |     |
|     | └─────────────────┴──────────────────┴──────────────────┘           |     |
|     └──────────────────────────────────────────────────────────────────────┘     |
|                                                                                  |
+----------------------------------------------------------------------------------+
```

### Solutions Dropdown (2-Column)

```text
| ┌──────────────────────┬──────────────────────┐                              |
| | BY TEAM SIZE         | BY USE CASE          |                              |
| | 🚀 Startups          | ⚡ Rapid Prototyping  |                              |
| | 📈 Scale-ups         | 🔄 Legacy Modernization|                            |
| | 🏢 Enterprise        | ♾️ Continuous Deployment|                           |
| └──────────────────────┴──────────────────────┘                              |
```

### Mobile Collapse

- Breakpoint: `lg` (wider than others — mega menu needs horizontal space).
- All dropdowns flatten to simple links: Products, Solutions, Pricing, Docs.
- No dropdown interaction on mobile.

---

## 3. Visual Tokens

| Token | Value |
| ------- | ------- |
| **Navbar BG** | `rgba(26, 26, 28, 0.85)` → `rgba(20, 20, 22, 0.95)` on scroll |
| **Backdrop** | `blur(16px)` |
| **Bottom Border** | `1px solid rgba(255, 255, 255, 0.08)` |
| **Shadow (scrolled)** | `0 4px 24px rgba(0, 0, 0, 0.3)` |
| **Nav Link Font** | Inter, 14px, weight 500 |
| **Nav Link Padding** | `8px 12px`, `rounded-[8px]` |
| **Dropdown Arrow** | CSS triangle (4px borders), rotates 180° on open |
| **Mega Panel BG** | `rgba(20, 20, 22, 0.98)`, `blur(20px)` |
| **Mega Panel Border** | `1px solid rgba(255,255,255,0.08)`, `rounded-[16px]` |
| **Mega Panel Padding** | `32px` |
| **Mega Panel Shadow** | `0 20px 60px rgba(0,0,0,0.5)` |
| **Mega Panel Width** | `100vw`, `max-width: 900px`, centered |
| **Dropdown Item** | `flex`, `gap: 12px`, `padding: 12px 16px`, `rounded-[10px]` |
| **Dropdown Icon** | 36×36px, `rounded-[8px]`, `bg rgba(255,255,255,0.08)` |
| **Dropdown Title** | 14px, weight 600, `text-1` |
| **Dropdown Desc** | 12px, `text-2`, `line-height: 1.4` |
| **Category Label** | 11px, `font-mono`, uppercase, tracking-wider, `text-2` |
| **Position** | `fixed top-0 left-0 right-0` — full-width |

---

## 4. Interaction Patterns

### Scroll Behavior

- `scrollY > 40` → `.scrolled` class → BG more opaque + shadow.

### Dropdown Behavior

- **Trigger**: `mouseenter` / `mouseleave` on parent `.relative` container.
- **Open**: `opacity 0→1`, `translateY(-10px→0)`, `visibility hidden→visible` (0.25s ease).
- **Close**: Reverse transition. Other dropdowns auto-close when new one opens.
- **Arrow**: CSS triangle rotates 180° on open.

### Mobile Menu

- Hamburger → X animation.
- Menu: `max-height` 0 → 600px (tallest among all navbars).
- Flat link list — no dropdown interaction.

### Icons

- Uses [Iconify](https://iconify.design/) CDN (`ph:*` Phosphor icons).
- Each dropdown item has a contextual icon.

---

## 5. Navigation Structure

### Top-Level Links

| Label | Type | Notes |
| ------- | ------ | ------- |
| Products | Dropdown trigger | 3-column mega panel |
| Solutions | Dropdown trigger | 2-column mega panel |
| Pricing | Direct link | `#pricing` |
| Docs | Direct link | `#docs` |

### Products Dropdown (3 columns)

| Core Platform | Developer Tools | Enterprise |
| -------------- | ---------------- | ------------ |
| Agent Engine | CLI | Security |
| Swarm Orchestrator | VS Code Extension | Compliance |
| Code Reviewer | API | Support |

### Solutions Dropdown (2 columns)

| By Team Size | By Use Case |
| ------------- | ------------- |
| Startups | Rapid Prototyping |
| Scale-ups | Legacy Modernization |
| Enterprise | Continuous Deployment |

**CTA**: Get Started (ship-green, `rounded-lg`)

---

## 6. Key Differentiator

Only navbar with **mega dropdown panels** containing categorized, icon-rich link grids. Uses hover (not click) to trigger. Has the widest mobile breakpoint (`lg`) due to horizontal space requirements. Iconify/Phosphor icons provide visual scanning aids for each feature.
