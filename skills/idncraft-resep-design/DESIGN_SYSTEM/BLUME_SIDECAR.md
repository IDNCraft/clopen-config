# Design System: BLUME_SIDECAR

> **Tagline**: Premium visual system for intelligent infrastructure products
> **Classification**: Cinematic cloud / agent platform marketing
> **Source Inspiration**: Supplied Blume reference screenshot; abstract visual grammar only, not copied brand assets or copy

---

## 1. Visual Theme & Atmosphere

### AI Analysis: Core Philosophy & Emotional Tone

- **Design Philosophy**: Cinematic editorial minimalism meets technical precision. A full-bleed visual subject establishes atmosphere first; oversized display type, restrained utility copy, and a tactile pill CTA create premium focus.
- **Emotional Tone**: Expansive, optimistic, intelligent, refined. It communicates scale and possibility before explaining system detail.
- **Core Visual Metaphors**:
  - **The Cloudscape Canvas**: Deep cobalt / midnight blue visual field with atmospheric depth and a concrete image subject.
  - **The Floating Control Plane**: Product evidence sits low in the hero as a soft, elevated visual rather than a generic card row.
  - **Light & Typeset Precision**: White serif display type and clean sans-serif utility copy create contrast without dashboard density.

---

## 2. Color Palette & Roles

### Primary Surfaces

- **Hero Canvas**: `#071a4f` *(deep cobalt / midnight blue)*
- **Secondary Surface**: `#f7f4ee` *(warm off-white for below-fold content)*
- **Lavender Surface**: `#eee7ff` *(soft contrast section)*

### Accent & Interactive

- **Primary Accent**: `#7c3aed` *(purple CTA / action layer)*
- **Accent Highlight**: `#a78bfa` *(lavender highlight in gradients and glows)*
- **Hero Text**: `#ffffff` *(white display and CTA text)*

### Text & Neutrals

- **Text Tier 1 (Light Display)**: `#ffffff` *(white on hero subject)*
- **Text Tier 2 (Light Body)**: `rgba(255,255,255,0.82)` *(hero supporting copy)*
- **Text Tier 3 (Dark Content)**: `#1a1a1a` *(below-fold headings and body)*
- **Text Tier 4 (Muted Content)**: `#746e80` *(below-fold metadata and descriptions)*

---

## 3. Typography Rules

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing |
| --- | --- | --- | --- | --- | --- |
| Hero Display (h2) | 'Gelica', Georgia, serif | 75.88px | 500 | 71.33px (0.94x) | `-0.02em` |
| Hero Display (h1) | 'Gelica', Georgia, serif | 60px | 500 | 60px (1.0x) | `-0.02em` |
| Hero Display (h2) | 'Gelica', Georgia, serif | 56px | 500 | 56px (1.0x) | `-0.02em` |
| Hero Display (h2) | 'Gelica', Georgia, serif | 54.2px | 500 | 53.12px (0.98x) | `-0.02em` |
| Card Title (h3) | 'SN Pro Variable', sans-serif | 22px | 700 | 28.6px (1.3x) | `-0.01em` |
| Card Title (p) | 'SN Pro Variable', sans-serif | 20px | 400 | 30px (1.5x) | `0` |
| Body (p) | 'SN Pro Variable', sans-serif | 19px | 400 | 27.55px (1.45x) | `0` |
| Body (p) | 'SN Pro Variable', sans-serif | 18px | 400 | 27px (1.5x) | `0` |
| Body (h3) | 'Gelica', Georgia, serif | 18px | 600 | 22.5px (1.25x) | `-0.01em` |
| Body (p) | 'SN Pro Variable', sans-serif | 17px | 400 | 25.5px (1.5x) | `0` |
| Link (a) | 'SN Pro Variable', sans-serif | 16px | 400 | 24px (1.5x) | `0` |
| Link (a) | 'Inter', sans-serif | 16px | 400 | 24px (1.5x) | `0` |
| Link (a) | 'SN Pro Variable', sans-serif | 15px | 600 | 15px (1.0x) | `+0.01em` |
| Link (a) | 'SN Pro Variable', sans-serif | 15px | 500 | 22.5px (1.5x) | `0` |
| Body (p) | 'Gelica', Georgia, serif | 13.5px | 500 | 17px (1.26x) | `0` |

### AI Analysis: Font Scale, Letter Spacing & Casing

- **Scale Dynamics**: Editorial scale with large display serifs (54-76px) for impact, transitioning to clean sans-serif body text (15-22px) for readability. The scale prioritizes hierarchy over density.
- **Letter Spacing Mechanics**: Display serifs use tight tracking (`-0.02em`) for elegance. Body sans-serifs use neutral or slight positive tracking for legibility. Small caps and labels use `+0.01em` for breathing room.
- **Casing Protocol**:
  - Headings & Body: Sentence case. Avoid title capitalization.
  - Navigation & Labels: UPPERCASE with tracking for editorial feel.
  - Data Labels: Mixed case with serif italic for annotation style.

---

## 4. Component Stylings

### Buttons

- **Variant 1 (Gradient Pill CTA)**
  - Background: `radial-gradient(120% 160%, rgb(189, 122, 255) 0%, rgb(136, 76, 240) 50%, rgb(66, 13, 242) 75%, rgb(33, 8, 196) 100%)`
  - Text: `rgb(61, 23, 184)`
  - Radius: `9999px` (Full pill)
  - Minimum width: `190px`
  - Minimum height: `44px`
  - Padding: `10px 12px 10px 24px`
  - Border: `1px solid rgb(181, 127, 245)`
  - Shadow: `rgba(255, 255, 255, 0.6) 0 1px 0 inset, rgba(0, 0, 0, 0.08) 0 1px 2px`
  - Hover: `brightness(1.04)`
  - Active: `scale(0.99)`
  - Usage: Primary CTA — label dinamis sesuai konteks (View Pricing, Get Started, Learn More, dll).
  - Inline Endcap (opsional): nested pill with `11px` text, `4px 8px` padding, dark-purple mixed background, light text, radius `9999px`, for plans/version/status.

- **Variant 2 (Ghost Pill Button)**
  - Background: `transparent`
  - Border: `1.5px solid rgba(255, 255, 255, 0.3)`
  - Text: `#ffffff`
  - Radius: `9999px` (Full pill)
  - Usage: Secondary actions on dark/colorful backgrounds.

- **Variant 3 (Solid Light Button)**
  - Background: `#ffffff`
  - Text: `#1a1a1a`
  - Radius: `9999px` (Full pill)
  - Usage: CTAs on dark backgrounds, high contrast actions.

- **Variant 4 (Inline Badge)**
  - Background: `linear-gradient(color-mix(in srgb, rgb(61, 23, 184) 18%, rgba(255, 255, 255, 0.08)), color-mix(in srgb, rgb(61, 23, 184) 22%, rgba(0, 0, 0, 0.08)))`
  - Text: `color-mix(in srgb, rgb(255, 255, 255) 78%, rgb(61, 23, 184))`
  - Radius: `9999px` (Full pill)
  - Padding: `4px 8px`
  - Font-size: `11px`
  - Border: `1px solid color-mix(in srgb, rgb(61, 23, 184) 28%, transparent)`
  - Usage: Nested inside Variant 1 for dynamic context labels (Plans, DMG, version, platform, etc.).

### Shape & Border Radius Scale

- `8px`: Inputs, small nested containers.
- `12px`: Content cards and feature surfaces.
- `14px`: Feature containers and modals.
- `999px` - `9999px`: All interactive pills, status indicators, tags, navigation controls.

### AI Analysis: Cards and Container Craft

- **Fills**: Soft white and lavender surfaces (`#ffffff`, `#f7f4ee`, `#eee7ff`) creating contrast below the cinematic hero. Cards support hierarchy; they do not replace the hero subject.
- **Borders & Edge Treatment**:
  - Outer border: Subtle 1px hairline `rgba(26, 20, 13, 0.08)` or omitted for clean layered look.
  - Hero controls use a 1px translucent white edge and inset highlight; content cards use subtle tinted borders.
- **Padding**:
  - Compact Cards: `p-4` to `p-5` (16px - 20px).
  - Standard Cards: `p-6` to `p-8` (24px - 32px).
  - Section Spacing: `py-16` to `py-24` desktop, `py-10` mobile.

---

## 5. Layout Principles

### AI Analysis: Containers, Grids & Whitespace

- **Max-Width Containers**:
  - Global Page Container: `max-w-6xl` (1152px) with `px-4 sm:px-6 lg:px-8`.
  - Focused Content / Article / Dashboard: `max-w-4xl` (896px) or `max-w-3xl` (768px).
- **Column Grid Patterns**:
  - 12-column responsive layout with 16px (mobile) / 24px (desktop) gutters.
  - Editorial Grid: Asymmetric layouts with sidebar annotations, pull quotes, and data callouts.
  - Dashboard Matrix: 3-4 column metric cards with editorial spacing.
- **Whitespace Philosophy**:
  - **Editorial Airy**: Generous breathing room (`gap-12` to `gap-16`) between sections, with moderate internal card spacing (8px base unit: 8px, 16px, 24px, 32px). Creates a research journal feel—organized, readable, intellectual.

---

## 6. Depth & Elevation

| Level | Treatment | Suggested Use |
| --- | --- | --- |
| Level 0 | Hero canvas (`#071a4f`) / content surface (`#f7f4ee`) | Base background |
| Level 1 | `rgba(26, 20, 13, 0.08) 0px 4px 16px 0px, rgba(26, 20, 13, 0.04) 0px 1px 2px 0px` | Popovers, dropdowns, floating cards |
| Level 2 | `rgba(255, 255, 255, 0.6) 0px 1px 0px 0px inset, rgba(0, 0, 0, 0.08) 0px 1px 2px 0px` | Standard cards, content containers |
| Level 3 | `rgba(8, 28, 57, 0.24) 0px 10px 32px 0px, rgba(8, 28, 57, 0.18) 0px 2px 6px 0px, rgba(255, 255, 255, 0.72) 0px 1px 0px 0px inset` | Active popovers, modals, elevated panels |
| Level 4 | `rgba(28, 25, 23, 0.04) 0px 1px 2px 0px, rgba(28, 25, 23, 0.06) 0px 8px 24px 0px` | Hovered cards, dropdown menus |

### AI Analysis: Elevation Strategy

- The design system uses **Soft Physical Shadows** rather than harsh drop shadows.
- Elevation is established through:
  - **Multi-layered contact shadows** (4px + 16px) creating natural depth.
  - **Inset specular highlights** (`inset 0 1px 0 rgba(255, 255, 255, 0.6-0.72)`) catching top light on raised surfaces.
  - **Tinted purple/blue shadows** (`rgba(76, 29, 149, ...)` and `rgba(8, 28, 57, ...)`) instead of pure black, maintaining the cinematic cloudscape aesthetic.

---

## 7. Do's and Don'ts

### AI Analysis: Rigid Design Constraints

1. **DO** use a concrete full-bleed visual subject in the hero; atmosphere must support the product thesis.
2. **DO** use mixed typography: serif (Gelica) for display/headings, sans-serif (SN Pro Variable) for body/UI.
3. **DO** maintain editorial whitespace—generous padding and breathing room between sections.
4. **DO** use purple only as the action accent; keep gradients restrained and material, not neon.
5. **DO** use full-pill controls with inset highlights, translucent edges, and tactile hover lift.
6. **DON'T** turn every section into a card grid; use image, whitespace, and one floating product subject for hierarchy.
7. **DON'T** copy reference brand name, logo, copy, or exact illustration; abstract the visual grammar.

---

## 8. Responsive Behavior

### AI Analysis: Breakpoint Strategy & Touch Targets

- **Breakpoints**:
  - Mobile: `< 640px` (`sm`)
  - Tablet: `640px` - `1024px` (`md` / `lg`)
  - Desktop: `> 1024px` (`xl` / `2xl`)
- **Collapsing Rules**:
  - Full-bleed hero keeps subject visible while content stacks in the center.
  - Editorial layouts collapse from asymmetric grids to single-column stacked on `< 768px`.
  - Hero display font scales dynamically: `75.88px` desktop, `56px` tablet, `40px` mobile.
  - Dashboard metric cards stack vertically on mobile with full-width.
  - Sidebar annotations move to bottom of content on mobile.
- **Touch Target Sizing**:
  - Minimum touch target `44px` x `44px` on mobile devices (`min-h-[44px]`).
  - Buttons maintain comfortable padding: `px-6 py-3` minimum.

---

## 9. Agent Prompt Guide

### Reference Tokens

- **Primary CTA**: `radial-gradient(120% 160%, rgb(189, 122, 255) 0%, rgb(136, 76, 240) 50%, rgb(66, 13, 242) 75%, rgb(33, 8, 196) 100%)`
- **Hero Canvas**: `#071a4f`
- **Hero Text**: `#ffffff`
- **Content Surface**: `#f7f4ee`
- **Action Accent**: `#7c3aed`

### Example Prompts

1. **Agent Metrics Card**:

  ```text
  Create a premium infrastructure card component. Use content surface #f7f4ee, card fill rgba(255,255,255,0.76), border-radius 12px, padding 24px. Display metric name in #1a1a1a Gelica 22px bold, value in #7c3aed SN Pro Variable 32px. Add a tinted shadow and subtle border.

  ```

1. **Dashboard Layout**:

  ```text
  Design a 3-column infrastructure grid on max-w-6xl container. Each card uses soft elevation with a subtle border. Cards have 12px radius, 24px padding. Section gap 48px. Hero uses a full-bleed #071a4f visual field with 60px Gelica heading in #ffffff. Body text uses rgba(255,255,255,0.82) SN Pro Variable 18px.

  ```

1. **Agent Status Indicator**:

  ```text
  Create a status pill component. Use white background #ffffff, text #4c1d95, border-radius 9999px (full pill), padding 8px 16px. Display status text in SN Pro Variable 14px font-weight 500. Add purple dot indicator #7c3aed for active state.

  ```
